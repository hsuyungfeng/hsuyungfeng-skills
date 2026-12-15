# FB 專頁名稱驗證詳細說明

## 問題背景

`worker_scrape.py` 爬取診所 FB 專頁時，只會提取 `m.me/` 連結和 `facebook.com/username`，但**不會驗證這個 FB 專頁是否真的屬於該診所**。

這導致 `worker_facebook.py` 發送 Messenger 時，收件人名稱跟診所名稱對不上（`recipient_mismatch`），所有 Messenger 嘗試全部失敗。

## 驗證邏輯

### 1. 抓取頁面標題

```javascript
// scrape_fb_page_details() 中的 JavaScript
const pageTitle = document.title || '';
// FB 頁面標題格式："頁面的名稱 | Facebook" 或 "頁面的名稱 - Facebook"
const nameMatch = pageTitle.match(/^(.+?)(?:\s*[|｜-]\s*Facebook)?$/);
if (nameMatch && nameMatch[1]) {
    results.page_name = nameMatch[1].trim();
}
```

### 2. 名稱比對

```python
# Python 端驗證
page_name = info.get('page_name', '')
if page_name:
    clean_clinic = re.sub(r'診所|醫院|聯合|股份有限公司', '', clinic_name)
    clean_page = re.sub(r'診所|醫院|聯合|股份有限公司', '', page_name)
    
    if len(clean_clinic) < 2:
        print(f"    ⚠️ 診所名稱太短，無法驗證頁面名稱: {clinic_name}")
    elif clean_clinic not in clean_page and clean_page not in clean_clinic:
        print(f"    ⚠️ FB 專頁名稱「{page_name}」與診所名稱「{clinic_name}」不匹配，跳過此診所")
        return {..., 'mismatch': True}
    else:
        print(f"    ✅ FB 專頁名稱驗證通過: {page_name}")
```

### 3. 清除規則

移除以下關鍵字後比較：
- `診所`
- `醫院`
- `聯合`
- `股份有限公司`

比對方式：子字串包含（clinic_name in page_name OR page_name in clinic_name）

## 已知不匹配案例

| 診所名稱 | FB 頁面名稱 | 原因 |
|---------|-----------|------|
| 可欣復健科診所 | Ke Hsin Physical Medicine | 英文名稱 |
| 范振杰耳鼻喉科診所 | PLT.SSLAB | FB username 而非頁面名稱 |
| 江吉育診所 | （影片深層連結） | 不是專頁 |

## 資料庫欄位

`fb_page_name` (TEXT, nullable) — 存儲爬取到的 FB 專頁顯示名稱

## 參考

- `references/recipient-mismatch-debugging.md` — 收件人錯配問題除錯指南