---
name: daily-schedule-patrol
description: 每日唯讀巡查 doctor-toolbox-post、clinicbrain、TWstock 三個專案的排程（系統 crontab + Prefect 部署），比對各專案 AGENTS.md 的預期排程，找出真正的錯誤並寫出巡查報告。
triggers:
  - 每日排程巡查
  - 排程巡查
  - daily schedule patrol
  - 檢查排程有沒有錯
  - 巡查排程
---

# 每日排程巡查（唯讀）

本技能供 **Hermes Agent** 執行。目標是找出排程 **真正的錯誤**，而不是列出所有差異。

## 紀律（不可違反）

1. **唯讀**：不得修改任何檔案、crontab、Prefect 部署、資料庫或 git 狀態。只寫報告。
2. **證據先行**：報告中每一個「錯誤」都必須附上可重現的證據（快照欄位、AGENTS.md 行號、或指令輸出）。沒有證據的項目不得列為錯誤，改列為「無法判定」。
3. **不得自我更正式推論**：不得在沒有實際讀到資料的情況下宣稱某筆資料「不存在」或「只有 N 筆」。計數前先實際計算。
4. **事實來源優先序**：即時 Prefect API > 快照檔 > AGENTS.md 文字。若快照與即時 API 不一致，以即時 API 為準並註明。
5. **落檔目錄**：報告與快照一律寫上層共享巡查目錄 `/home/hsuyungfeng/DevSoft/notes/patrol/`（非 `doctor-toolbox-post/notes/patrol`，該目錄不存在）。

## 步驟

### 1. 產生快照（確定性、唯讀）
```bash
cd /home/hsuyungfeng/DevSoft/doctor-toolbox-post
python3 scripts/schedule_patrol_snapshot.py /home/hsuyungfeng/DevSoft/notes/patrol/$(date +%F)-snapshot.json
```
快照包含：系統 crontab（含行號）、Prefect 全部部署（名稱、paused、cron）、三個專案的 git 狀態與 log 最新檔案。

### 2. 取得即時 Prefect 狀態（若快照可疑時必做）
```bash
curl -s -m 10 -X POST http://127.0.0.1:4200/api/deployments/filter \
  -H 'Content-Type: application/json' -d '{"limit":200}'
```
以此計算部署總數與 paused 數量，不可憑快照文字推論。

**Prefect 存取規則（避免環境錯誤）**：
- **優先使用 HTTP API**（上列 curl 與 `/api/flow_runs/filter`），不需任何 Python 套件。
- **不得**在 `doctor-toolbox-post/.venv` 內呼叫 `prefect` 指令：該 venv 未安裝 Prefect，會直接失敗。
- 若必須使用 CLI，只能用完整路徑：`/home/hsuyungfeng/DevSoft/infra/prefect/.venv/bin/prefect`。
- **不得**為了巡查而安裝或升級任何 venv 內的 Prefect。
- DB（`clinics.db`）只能用來核對外展發送紀錄，**不可**作為 Prefect 執行歷史的來源。
- 若 API 無法連線（`curl` 失敗），報告「無法判定」並記錄錯誤訊息，不得改用快照數字充當即時結果。

### 3. 讀取預期排程
- `doctor-toolbox-post/AGENTS.md`：「唯一權威排程器」表格（約第 23–46 行）。
- `clinicbrain/AGENTS.md`：Prefect 擁有的 nightly 部署與 systemd 停用範本。
- `TWstock/AGENTS.md`：「排程來源」章節（crontab 與 Prefect 雙層）。

### 4. 比對
每個預期排程對應到 crontab 或 Prefect 的一筆實際項目，判定：
- `正常`：存在、啟用、cron 與文件一致。
- `暫停（政策）`：已依政策暫停，不算錯誤。
- `缺項`：文件有、實際沒有，且不在下方「已知正常」清單。
- `時間不符` / `指令不符`：兩者都要引用原文。
- `文件缺漏`：實際有執行、但 AGENTS.md 未收錄。這屬於文件落差，**不是排程錯誤**。

### 5. 寫報告
輸出到 `/home/hsuyungfeng/DevSoft/notes/patrol/YYYY-MM-DD-report.md`，格式：
- **摘要**：各專案 正常 / 文件缺漏 / 缺項 / 錯誤 的數量。
- **排程比對表**：每列附實際來源（Prefect 部署名或 crontab 行號）。
- **錯誤**：只列有證據的缺項、時間不符、指令不符。
- **文件缺漏**：實際在跑但文件未列的項目。
- **無法判定**：列出缺少什麼資料。
- **證據**：每個結論對應的命令與輸出摘要。

## 已知正常（不得列為錯誤）

- `drtoolbox-fb-comment-evening`（留言波）：**政策暫停**，依 AGENTS.md 維持關閉。
- `clinicbrain` 與 `TWstock` 的多數排程在 Prefect，**不在 crontab**，缺席於 crontab 不代表錯誤。
- `feed_interceptor` 由 Prefect `drtoolbox-fb-feed-interceptor` 執行。
- `STATE.md` 生成併入 `drtoolbox-daily-report`（20:20），不是獨立 20:40 排程。
- `src/reporting/schedule_drift_check.py` 會對 comment 誤報缺項，報告中忽略此項。
- `clinicbrain-api` systemd 為 inactive 屬預期（API 刻意手動啟動）。

## 不做的事

- 不重新啟用任何已暫停的部署。
- 不修改 AGENTS.md（只提出建議，由 Claude 或使用者決定）。
- 不以 `--wait` 等待 Claude 或其他代理。
- 不因為一個差異就宣告系統故障；先分類為錯誤、文件缺漏或無法判定。
