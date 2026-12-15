---
name: daily-outreach-review
description: 專門為 Hermes Agent 與本地 LLM 設計的 24 小時外展任務健康檢查、地面數據核算、異常剖析與檢討報告產出技能。
triggers:
  - 檢查24h內外展任務進度與檢討
  - 24h外展檢查
  - 每日外展檢討
  - daily outreach review
  - 外展進度檢討
---

# 🩺 Daily Outreach Review & Audit (外展任務 24h 自動檢查與檢討技能)

本技能供 **Hermes Agent**、**本地 LLM（Ollama / Llama 3 / 35B）** 及自動化代理執行每日外展健康檢查與檢討報告。

---

## 🎯 執行原則（SOP）

當使用者要求「檢查 24h 內外展任務進度與檢討」或相關查詢時，**必須依循「證據先行、避免幻覺」原則**，禁止憑空推論發送數字。

### 步驟 1：執行自動化數據收集腳本 (Single-Command Ground Truth)
在專案根目錄執行專用稽核腳本：
```bash
python3 scripts/daily_outreach_review.py --json
```
此工具會在 0.5 秒內彙整 SQLite `clinics.db`、`ops_facts.py` 與 `logs/`，輸出乾淨 JSON，包含：
* `pools`：第一波、Verify-Resend、Messenger 候選池水位與退信數。
* `activity_24h`：24h 內 Email 首發、Verify-Resend、Messenger 處理量與狀態分佈。
* `feed_interceptor`：24h 攔截成功貼文數、過濾雜訊數、Self-Comment 硬閘門阻斷次數。

### 步驟 2：執行快速狀態檢查
確認系統目前有無正在運行的守護進程與風控斷路器狀態：
```bash
python3 ops_facts.py
```

### 步驟 3：產出結構化 4 區塊報告
依照以下標準格式輸出 Markdown 報告給使用者：
1. **執行總覽 (Executive Summary & Mermaid Flowchart)**：
   - 繪製 24h 觸達流程圖（Email 發送量、Messenger 處理量、首頁攔截數）。
   - 彙總三大管道之 24h 處理數、當前候選池水位與運作健康度燈號。
2. **數據交叉稽核 (Cross-Audit & Evidence)**：
   - **Email**：全庫有效信箱數（~3,000 間）、待發 Verify-Resend 水位、退信數（維持 <30 封）。
   - **FB Messenger**：成功私訊數、轉發 Email 數、無私訊 (`no_messenger`) 與關閉私訊 (`delivery_failed`) 之分流佔比。
   - **首頁即時攔截**：醫療關鍵字白名單過濾篇數、成功留言醫師/診所名單、Self-Comment Hard Guard 阻斷次數。
3. **異常分析与检讨 (Retrospective & Findings)**：
   - 評估當日是否有特定瓶頸（如：Messenger 關閉私訊率高、選擇器變異、行掃描誤判偽作者）。
   - **Messenger 波 = 0/N 時，先做失敗模式歸因再下結論**：`❌ 無法開啟 FB 粉專網址`（導航被封，session/tab 基礎設施問題，勿當候選品質問題）、`composer_not_found`/`no_messenger_entry`（頁已載入但無發送鈕，候選品質問題，需清洗名單）、`delivery_failed`（已發送但被拒，按 messenger-delivery-failed-triage 處理）。細項判定表與 session 漂移根因參閱 `references/messenger_wave_failure_modes.md`。
   - **Email 採集（`email_mine_worker.py`）寫入為 0 但報告「完成」、連續多輪零產出**：先以 `clinics.db` 地面數據（`emailed_at`/`website_email`）確認是否凍結，再查 `email_mine_cache.json` 內 `domain_stats` 的 `attempts/cs_hits/raw` 區分「隊首阻塞」與「真無可挖」；根因多為（A）SQL `ORDER BY id LIMIT N` 後端內過濾的隊首阻塞，或（B）死亡網域欄位「寫入與讀取分家」致過濾失效。**偵測、復現與兩個 Bug 的完整修復配方參閱 `references/email_mine_silent_failure.md`**。
4. **明確行動指引 (Action Items & Runnable Commands)**：
   - 具體列出下一波排程指令（如 Verify-Resend 200/日 推進語法）。

---

## ⚙️ 補當日電郵額度（Verify-Resend 發送實程）

填補當日未達 200 封上限時照此序。**勿只信 exit code**——批次中途停不代表發滿：

1. **先只讀計畫（Dry-run）**：發前跑 `python3 worker_email.py --verify-resend --print-plan --ignore-fb --limit 200`。輸出必須能答出三件事——候選總數、帳號剩餘額度、**將選取 id 數**。後者為 0＝今日已滿，跳過不發。
2. **發批次**：正式下 `python3 worker_email.py --verify-resend --ignore-fb --limit 200`。用 `background=true` 背景執行並輪詢 log，**勿 setsid/nohup/disown 包裝**（terminal 工具會拒，回 rc=-1）。
3. **rc=0 ≠ 發滿**：批次內建「一則寄送失敗即整批停止」守則（撞 SMTP `Connection unexpectedly closed` 即停），但行程仍 rc=0 正常結束。**以完成行「🛑 …批次完成（共處理 N 筆）」的 N 為準，勿以 rc 判定完成**。
4. **核算走 db、勿手寫時間**：發後用 `daily_limit_enforcer.count_email_account_total()` 取當日帳號總量（權威來源，見 runbook §5a）；已發者以 `verification_notes LIKE '%[VERIFY_RESEND] <日期>%'` 標記，故**重發冪等**——重複執行只補未發、不會重複寄送。
5. **瞬斷可重試**：`Connection unexpectedly closed` 多為瞬態。先用 TLS 握手/`smtp_status` 確認 SMTP 仍健康，再重跑同一指令補足剩餘額度。
6. **節奏預期**：每則發後 `sleep(60–120s)`（Gmail 頻率管制的抗拒冷卻），約 1 分鐘/封；200 封滿約需 1 小時，設計使然勿強行加速。

---

## 🛠️ 維護與修復指令速查表 (Decision Table)

| 情境 / 症狀 | 判定門檻 | 處置動作 | 常用指令 |
|---|---|---|---|
| **啟動今日 200 封 Verify-Resend** | 候選池 > 0 且 今日額度尚未用盡 | 啟動最新文案（含 3 連鎖示範）發送批次 | `python3 worker_email.py --verify-resend --ignore-fb --limit 200` |
| **首頁攔截器重啟或狀態確認** | 行程中斷或需檢查冷卻 | 檢查運行進程與最新 Orphan 日誌 | `ps aux \| grep worker_feed_interceptor`<br>`tail -n 25 logs/feed_interceptor_orphan_*.log` |
| **Messenger 關閉私訊過多** | delivery_failed / no_messenger 佔比 > 70% | 確認跨渠道導流正常運作，由 Email 自動承接 | 資料庫已自動動態排序，無需手動改庫 |
| **儲存當日報告存檔** | 需要產生持久化 Markdown 檔 | 自動產生當日報告並存入 reports/daily/ | `python3 scripts/daily_outreach_review.py --save` |

---

## 🕳️ 候選池為 0 的隱性 SQL 陷阱（Email / Messenger 名單）

`get_email_candidates()` 與 `_email_sendable_body()` 共用的 FB 排除謂詞形如
`NOT(fb_url SET AND (fb_page_name IN ('Facebook','None') OR fb_page_name LIKE '(1)%'))`。
當 `fb_page_name IS NULL` 時，`(NULL IN (...) OR NULL LIKE ...)` = `NULL`，
`NOT(True AND NULL)` = `NULL`，WHERE 把 NULL 當假 → **該列被靜默丟掉**（不是保留）。
這會讓「沒有 FB 頁」（`fb_page_name` 為 NULL）的純 Email 候選被錯誤排除，
導致 `--city` 推進 0 筆、候選池看似空無一物。

判定與修復：
- **只跑實際 SQL 的 COUNT，別用手重寫的謂詞模擬**（Python 的 `None in (...)` 評估為 `False`，不等於 SQL 的 `NULL`，兩路會得出相反結論）。
- 若 `fb_page_name` 常為 NULL，把_membership_ 測試包 `COALESCE(fb_page_name, '')` 再比對：`COALESCE(fb_page_name,'') IN (...)`。
- 注意 `--ignore-fb` 只改「已發送狀態」过滤（`blocked_statuses`），**不改**此 FB 排除謂詞 → 對 NULL `fb_page_name` 列無助。
- 排除 NULL 陷阱後，仍可能被「有意義」的過濾丟掉（例如 `fb_page_name` 確為 placeholder「Facebook」、`messenger_status` 為 `invalid_fb_url`）。逐列看原始 `fb_page_name` / `messenger_status` / `email_status` 再下結論，勿一口氣歸咎單一 bug。

## 🧠 通用原則：SQL NULL 三值邏輯陷阱與 COALESCE 防禦（適用所有候選／審計查詢）
上面 `fb_page_name` 案例只是表象，真正的陷阱是 SQL 的 NULL 三值邏輯（Kleene logic）：
`A AND NULL = NULL`、`NOT(NULL) = NULL`、`NULL IN (...) = NULL`。WHERE 把 `NULL` 當「不為真」
→ 該列被**靜默排除**（不是保留）。典型殺手句型：
`NOT(x IS NOT NULL AND (y IN (...) OR y LIKE ...)))`，當 `y` 為 NULL 時整段退化成 NULL。
防禦與查證：
- **一律把「可能為 NULL」的比較欄位包 `COALESCE(col, '')` 再比對**：`COALESCE(fb_page_name,'') IN (...)`。
  已在 `db.py` 的 `_email_sendable_body`（line 592）與 `get_followup_candidates`（line 657）
  套用同一修復，避免已成功送達的診所在第二波 follow-up 時因 NULL 再次靜默脫落。
- **用實際 SQL 的 COUNT 驗證，別用 Python `None` 模擬**：Python 的 `None in (...)` 是 `False`，
  但 SQL 的 `NULL` 比較是 `NULL`，兩路會得出相反結論（見上節「判定與修復」）。
- **注意 flag 不等於修復**：`--ignore-fb` 只改「已發送狀態」過濾，不改 FB 排除謂詞 → 對 NULL 欄位無助。
- **NULL 陷阱之外仍可能有「有意義」的過濾**：確認該列是被 NULL 退化丟掉，
  還是被真實條件（如 `messenger_status='invalid_fb_url'`）丟掉，逐列看原始值再下結論，勿一口氣歸咎單一 bug。

## 🔧 FB 首頁攔截器「找不到留言按鈕」除錯（DOM 變異響應）

攔截器回報「找不到留言按鈕」時，**先假設是 FB 重命名 `aria-label` 的關鍵字失配，而非選擇器結構壞掉**。

1. **先追實際匹配路徑到單一真源**：`find_comment_button` 的 `isCommentBtn` 走 `get_comment_button_keywords()`（讀 `selectors_config.json`），備援是 `worker_feed_interceptor.DEFAULT_HEURISTICS`，自愈是 `auto_refine_selectors.py` 的 Propose 種子。改錯副本（實際已不走的硬编码清單）不會有任何效果。
2. **抓真實 DOM 證據再改，勿猜 markup**：用已登入的持久 profile、**非 headless**（headless 撞 CAPTCHA / 鎖號），在**專案 venv**（唯此 interpreter 能顺利 import 瀏覽器用戶端）啟動瀏覽器，dump 候選元素的 `aria-label`。FB 常只改文字（例：留言鈕 `aria-label` 由「留言/發表留言/Comment」變成「回應{作者}的貼文」），關鍵字列表加新文字即可，通常不必動選擇器。
3. **改齊所有副本**：`selectors_config.json`（實戰路徑）、`DEFAULT_HEURISTICS`（fallback）、`auto_refine` 的 Propose 與預設種子。Compose 階段會保留 `existing_btns`，故已登入的關鍵字不會被自愈流程冲掉。
4. **確認點擊後編輯框仍在**：新標籤匹配後，驗證點擊會露出 composer（`contenteditable`、`aria-label` 含「留言/撰寫」）；輸入框偵測關鍵字若未跟著變就維持原狀。

完整命令與除錯範例參閱 `references/feed-interceptor-selector-maintenance.md`。

## 🛡️ 風控安全守則

1. **Email 帳號每日總上限**：嚴格鎖定 200 封/日 (`EMAIL_ACCOUNT_DAILY_CAP = 200`)，不可隨意調高。
2. **間隔抖動 (Jitter)**：Verify-Resend 須維持 60~120 秒發送間隔，防止觸發 Gmail 頻率管制。
3. **自身留言硬防線 (Self-Comment Hard Guard)**：動態首頁攔截器必須永遠保持啟用，避免對同一目標重複推廣。

## 🔒 Repo 提交潔淨守則（密鑰與噪音不入版控）
本工作區會持續累積大量 untracked 產物：`graphify-out/`（成千上萬檔案）、`logs/`、`reports/`、
runtime state（`.adaptive_*.json`、`*.lock`）、以及 FB／Email 的 cookie 憑證 JSON。
**絕不要對整工作區做 `git add -A` 或 `git add .`**——它會把「所有」未跟蹤檔一次寫進 index，
含密鑰與產出檔，產出一個超大且洩露憑證的 commit，事後得 `git reset` 重來。

正確序：
1. **精確 staging**：只 `git add <具體路徑>`，把要提交的檔案一一列出（如 `git add scripts/archive/x.py .gitignore`）。
2. **提交前核對暂存區**：`git diff --cached --name-only`，清單只該有預期檔；見密鑰／噪音（`*.cookies*`、`.lock`、`graphify-out/`、`logs/`）即 `git reset <檔>` 撤掉。
3. **防禦 .gitignore 先行**：`*cookies*.json`、`*_cookies`、`.adaptive_*.json`、`*.lock`、`graphify-out/` 等加進 .gitignore，讓它們永不進版控；改動前先 `git ls-files | grep -i cookie` 確認沒有任何 cookie 檔已受控（已受控的密鑰是 history 洩露，非此守則能救）。
4. **只交任務範圍**：與本次無關的改動（例如其他人在同一 repo 的 Phase 產出）留在工作區，勿併入本 commit。
