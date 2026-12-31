# 每日重點新聞摘要（GitHub Pages 靜態站）

單頁靜態晨報站：繁體中文、手機優先、深色預設（可切換淺色，選擇以 `localStorage` 記住），漲跌採台灣慣例紅漲綠跌，附歷史日期選單。

## 檔案結構

```
index.html            # 單頁版面（讀取 data/editions.json 渲染）
data/editions.json    # 期數陣列，每個元素為一期完整晨報
README.md             # 本說明
```

## 資料格式

`data/editions.json` 為 JSON 陣列，每期欄位：

| 欄位 | 說明 |
| --- | --- |
| `date` | 期數日期 `YYYY-MM-DD`（Asia/Taipei） |
| `headline` | 今日核心焦點 |
| `dataCutoff` | 資料截止說明 |
| `analysis` | 今日判讀 |
| `checkpoints` | 檢驗點（字串陣列） |
| `practiceNotes` | 金融實務觀察（字串陣列） |
| `marketTables` | 市場表格：`[{title, rows:[{label, value, change, tone, asOf}]}]`，`tone` 為 `up`（紅）／`down`（綠）／`flat`，`asOf` 為行情日期 |
| `articles` | 五則新聞：`category`、`title`、`summary`、`importance`、`judgmentShort`、`judgmentLong`、`flipCondition`、`sources:[{publisher, url, date}]` |
| `watchlist` | 今日觀察（字串陣列） |
| `updatedAt` | 期數更新時間（ISO 8601 UTC） |

## 圖表（自動生成）

圖表已合併進市場表格，不另設圖表區：指數／匯率／商品表的漲跌欄以列內迷你長條（in-cell bar）依同表漲跌幅比例顯示，債券表卡片頂部有美債殖利率曲線小圖（＋USD CMS 第二線含圖例/數值/公開值日期、台債10Y標註）；USD CMS 不列市場表格，每日產出仍須蒐集 CMS 數據寫入期數供繪圖，台股籌碼數字（三大法人／外資買超、台指期淨空、成交值、夜盤點數，自新聞文字擷取，有數字才顯示）併入台灣市場新聞卡。股價指數卡不顯示多日走勢圖（2026-12-31 使用者要求移除），每日產出不需為走勢圖蒐集多日序列；指數僅保留表格與列內迷你長條。圖表由前端依當日期數資料以純 SVG/CSS 自動渲染，不需每日手畫、無外部圖表庫；每日新期數只要照下方格式附加即自動更新。

## 每日同步方式

1. 取得當日新期數（與晨報 Space `mei-ri-zhong-dian-xin-wen-zhai-yao` 的 `getEdition` 回傳之 `edition` 相同結構）。
2. 將新期數物件**附加**到 `data/editions.json` 陣列（同日期已存在則取代該筆，避免重複日期）。順序不限，頁面會自動依日期新到舊排序並預設顯示最新一期；也可用 `?date=YYYY-MM-DD` 直接開啟指定期數。
3. 檢查 JSON 合法：`python3 -m json.tool data/editions.json > /dev/null`
4. 將 `index.html`、`data/editions.json`（及本 README）推送到 GitHub Pages 來源分支／目錄，等待 Pages 部署完成後開啟站台確認最新一期與日期選單。

## 本地預覽

```bash
cd github-pages
python3 -m http.server 8000
# 開啟 http://localhost:8000/
```

（直接以 `file://` 開啟 `index.html` 會因瀏覽器限制無法 `fetch` JSON，請用上面的本地伺服器或 GitHub Pages。）

## 注意

- 本站只放公開新聞整理與市場資料，不得放入私人資訊（帳號、信箱、個人檔案等）。
- 頁面含非投資建議聲明；判讀屬研究判斷，非價格預測或交易建議。
