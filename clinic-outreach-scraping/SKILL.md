---
name: clinic-outreach-scraping
category: marketing
description: 診所資料爬取與 Facebook 外展驗證流程，包含 FB 專頁名稱驗證防止 Messenger 收件人錯配
---

# 診所外展資料爬取與 FB 驗證

## 觸發條件
當需要爬取診所 Facebook 資料並準備進行 Messenger 外展時。

## 核心流程

### 1. 爬取階段 (`worker_scrape.py`)

**FB 專頁名稱驗證（2026-07-22 新增）**

爬取 FB 專頁時，必須驗證頁面名稱是否與診所名稱匹配，防止 Messenger 收件人錯配：

```python
# scrape_fb_page_details() 中的驗證邏輯
page_name = info.get('page_name', '')
if page_name:
    clean_clinic = re.sub(r'診所|醫院|聯合|股份有限公司', '', clinic_name)
    clean_page = re.sub(r'診所|醫院|聯合|股份有限公司', '', page_name)
    if len(clean_clinic) < 2:
        print(f"    ⚠️ 診所名稱太短，無法驗證頁面名稱: {clinic_name}")
    elif clean_clinic not in clean_page and clean_page not in clean_clinic:
        print(f"    ⚠️ FB 專頁名稱「{page_name}」與診所名稱「{clinic_name}」不匹配，跳過此診所")
        return {'email': '', 'messenger': '', 'intro': '', 'latest_post': '', 'page_name': '', 'mismatch': True}
    else:
        print(f"    ✅ FB 專頁名稱驗證通過: {page_name}")
```

**驗證規則：**
- 移除「診所」|「醫院」|「聯合」|「股份有限公司」關鍵字後比較
- 使用子字串匹配（ clinic_name in page_name OR page_name in clinic_name）
- 不匹配時標記 `mismatch: True` 並跳過該診所

### 2. 資料庫欄位

`clinics` 表新增 `fb_page_name` 欄位（TEXT, nullable）

更新函數：
```python
def update_clinic_fb(clinic_id, email, messenger, intro, latest_post, fb_url=None, page_name='', db_path=DB_PATH):
    # page_name 參數為新增
```

### 3. 外展階段 (`worker_facebook.py`)

**Messenger 建構邏輯：**
1. 從 `messenger` URL 提取 username（如 `https://m.me/kehsin250` → `kehsin250`）
2. 構造 `https://www.facebook.com/messages/t/{username}`
3. **驗證步驟**：打開 Messenger 頁面，檢查收件人名稱是否與診所名稱匹配
4. 不匹配時拒絕發送，記錄 `recipient_mismatch` 錯誤

**已知問題：**
- FB 專頁名稱與診所名稱經常不匹配（如「可欣復健科診所」的 FB 頁面可能叫「可欣復健科」或「Ke Hsin Physical Medicine」）
- 深層連結（如影片、貼文）不是專頁，無法作為 Messenger 目標

## 腳本路徑

- 爬蟲：`/home/hsuyungfeng/DevSoft/doctor-toolbox-post/worker_scrape.py`
- Facebook 外展：`/home/hsuyungfeng/DevSoft/doctor-toolbox-post/worker_facebook.py`
- 資料庫：`/home/hsuyungfeng/DevSoft/doctor-toolbox-post/db.py`

## 執行命令

```bash
# 爬取診所 FB 資料（含名稱驗證）
python3 worker_scrape.py --city 台中市 --limit 50 --browser-profile scrape

# Facebook 外展（私訊 + 留言）
python3 worker_facebook.py --city 台中市 --limit 50 --comment-limit 30 --auto-rotate
```

## 防呆機制

1. **爬蟲鎖**：`browser_profile_scrape/.worker_scrape.lock`
2. **FB 鎖**：`browser_profiles/profile_1_main/.worker_facebook.lock`
3. **名稱驗證**：爬取時立即驗證，避免儲存錯誤資料
4. **收件人驗證**：外展時再次驗證，防止已儲存的不匹配資料導致失敗

## 參考

- `references/fb-page-name-validation.md` — FB 專頁名稱驗證詳細說明
- `references/recipient-mismatch-debugging.md` — 收件人錯配問題除錯指南