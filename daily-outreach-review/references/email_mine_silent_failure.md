# email_mine 採集管線靜默凍結：異常剖析與除錯

> 適用情境：cron 報告「🎉 本輪完成：處理 N」但寫入資料庫為 0，且連續多個排程週期都如此。
> 正常情況每輪應有 ~17% 寫入（每輪約 40 筆處理 → 約 7 筆寫入）。

「🎉 本輪完成」只表示「選取流程跑完」，不代表有產出。**不要信完成行**，改查實際寫入的地面數據。

## 步驟 1：以地面數據（DB Ground Truth）確認是「凍結」而非「空池」

```bash
# clinics.db：本月寫入趨勢（emailed_at / website_email 若歸零而 cron 仍在跑 → 靜默凍結）
python3 - <<'PY'
import sqlite3
con = sqlite3.connect('clinics.db')
print('emailed_at 分日：', con.execute(
    "SELECT substr(emailed_at,1,10), COUNT(*) FROM clinics "
    "WHERE emailed_at LIKE '2026-11%' GROUP BY 1").fetchall())
print('website_email 本月寫入：', con.execute(
    "SELECT COUNT(*) FROM clinics WHERE website_email LIKE '2026-11%'").fetchone())
PY
```
- `emailed_at` 與 `website_email` 在同一天後整段歸零、而 cron 仍報告「完成」→ 管線凍結，不是名單用盡。
- 再用 `grep -c '本輪完成' .log/email_mine_YYYYMM.log` 確認「完成」輪數仍在增加（排除排程本身停了）。

## 步驟 2：用 `domain_stats` 的 attempts/cs_hits 區分「頭阻塞」與「真無可挖」

`email_mine_cache.json` 的 `domain_stats[dom]` 每間網域記錄 `attempts`（重試次數）、`cs_hits`
（Firecrawl 快取命中）、`raw`（抽取原始結果）：

```bash
python3 - <<'PY'
import json
c = json.load(open('email_mine_cache.json'))
ds = c['domain_stats']
for dom, s in list(ds.items())[:8]:
    print(dom, 'attempts=', s.get('attempts'), 'cs_hits=', s.get('cs_hits'), 'raw=', s.get('raw'))
PY
```
解讀：
- `attempts` 高但 `cs_hits = 0`、`raw = 0`（`status` 為 HTTP 500 / dead_domain）→ 服務端吃不到內容，
  系統卻仍在重複選它 → 高度疑似**隊首阻塞**或**死網域過濾失效**。
- 全部候選都是這種 → 不是名單用盡，是選取邏輯沒推進（隊列停在頭）。

## 步驟 3：檢查兩個典型根因 Bug

### Bug A：資料結構欄位脫節（寫入與讀取分家 → 過濾 100% 失效）
判定死亡/失效網域時，寫入端寫到 `domain_stats[dom]["dead"]`，但所有讀取端卻查**另一個欄位**：
```python
# 寫入端
c["domain_stats"][dom]["dead"] = True
# 讀取端（永遠空 / 永遠 False → 永不過濾）
if c.get("dead_domains", {}).get(dom, {}).get("dead"):  # dead_domains 永遠 {}
```
後果：`dead_domains` 永遠空，死網域重試 140 次仍當正常網域。
修復與查證：
- `grep -n "dead_domains"` 找出**全部**讀取點；凡查 `dead_domains` 的，改成查
  `domain_stats[dom]["dead"]`，或斂成單一 accessor（如 `get_dead_domains(cache)`）後於每個讀點呼叫。
- 改完 `ast.parse(open('email_mine_worker.py').read())` 確認語法無誤。
- **教訓**：寫入端改了欄位結構卻沒同步所有讀取端，是無聲失敗的經典來源。改寫入結構前先
  `grep` 全部讀點。

### Bug B：SQL 「先 LIMIT 後過濾」隊首阻塞（Head-of-Line Blocking）
選取候選時 SQL 固定 `ORDER BY id LIMIT N`（例如 40），Python 端再剔死網域：
```sql
SELECT ... FROM clinics WHERE (email IS NULL ...) ORDER BY id LIMIT ?
```
`LIMIT N` 永遠只回 id 最小的 N 家；這 N 家若全是死站，Python 剔完剩 0，下一輪 cron 又回同 N 家
→ 隊列永久停在頭，採集池連續多日零產出。
修復（通用配方，適用於任何「ORDER BY id LIMIT N + 端內過濾」的選取）：
- SQL 改抓大緩衝區（`LIMIT ?` 傳 500），Python 端先剔死/失效網域，再取前 `N` 筆。
- `query_targets(county_code, limit, skip_dead, exclude_ids, buffer=500)`：先 `LIMIT buffer`、
  `con.close()`，`if skip_dead` 用 `get_dead_domains(load_cache())` 過濾，最後 `rows = rows[:limit]`。
- **教訓**：SQL 的 `LIMIT` 在過濾之前執行，永遠抓不到「過濾後」的資料。要推進隊列必須
  「放大抓取 → 端內過濾 → 再取前 N」，而非「抓 N → 過濾」。

## 步驟 4：驗證修復（dry-run，勿直接上生產）

```bash
python3 email_mine_worker.py --limit 10 --dry-run
```
合格標準：`處理 N`（N>0）、`失敗 0`、`共用跳過`/`死網域` 符合預期，且隊列已**推進到新 id**
（不同於修復前卡死的那批 id）。若仍全在死站頭 → 回頭重查 Bug A/B。

## 跨管線通用（不限 email_mine）
- **LIMIT-before-filter 的 HoL 阻塞**會出現在任何「`ORDER BY id LIMIT N` + 端內过滤」的選取函式，
  不只是 email_mine。凡見「固定抓 id 最小 N 家、剔選後常為 0、隊列不推進」的徵兆就套用本配方。
- **欄位脫節**同理：任何「寫入 `A[x][y]`、卻從 `B.get(...)` 讀」的組合都是無聲失效，
  `grep` 讀點、斂成單一 accessor 是標準療法。
