# 氣候資料實驗室（Climate Data Lab）

「用數據講述氣候故事」（改編自 Day of AI「Telling Climate Stories with Data」）第二～五課的資料分析活動網頁：用點選、拖拉、勾選分析氣候資料，不會寫程式也能做。每一課一個頁面，從首頁切換。簡報、學習單與教師指南另行提供。

## 使用方式

- **直接打開**：雙擊 `index.html` 就能用，不需要安裝 Node、Python 或任何伺服器。
- **放上網路**：把整個 `climate-data-lab` 資料夾上傳到任何靜態網站空間（GitHub Pages、Netlify、學校網站等）即可。
- 所有運算都在學生的瀏覽器中進行，資料不會上傳到伺服器。每一課的進度各自存在瀏覽器的 localStorage。
- **資料要學生自己下載**：第二課到 HDX 下載巴西的 `climate-change_bra.csv`，第五課下載自己選的國家，再上傳到網頁。網站不內建任何國家的資料，只有一個例外：**第五課（臺灣資料）**。世界銀行沒有臺灣，所以我們用臺灣官方開放資料整理成同格式的 `data/climate-change_twn.csv` 放在本站，學生一樣要先下載再上傳（見下方「臺灣資料」）。
- 第三、四課上傳的是第二課存下的 `my_brazil_climate_data.csv`。檔案不見的學生，可以在「匯入 CSV」下載範例檔 `ex_brazil_climate_data.csv` 再上傳。

## 各課步驟與投影片對照（給老師參考）

網頁上不出現程式碼，所有步驟都用點選、拖拉、勾選完成。下表的投影片頁碼是各課簡報的頁碼（正式版，第 1 張為「教材使用與授權說明」），也就是網頁討論卡上標示的頁碼。

### 第二課 `lesson2.html`：探索資料

| 網頁步驟 | 做的事 | 投影片 |
|---|---|---|
| 1 開始 | 輸入名字 | P10 |
| 2 什麼是 CSV | 先看 CSV 原始文字，再按鈕切成表格 | P12–P13 |
| 3 下載資料 | 到 HDX 下載 `climate-change_bra.csv`，再上傳 | P11 |
| 4 看資料表 | 按鈕切換看整張、前 5 列、某一欄、某幾列 | P14–P15 |
| 5 整理資料表 | 按兩個按鈕，一步一步看表格怎麼變成「一年一列」（舊版檔案有 `#country+name` 標籤列時才多一步「刪掉第一列」） | P16 |
| 6 處理缺失 | 刪除缺失 ≥ 60% 的欄位，並列出每一欄有資料的年份 | P17–P18 |
| 7 選一個欄位 | 列出欄位、看單一欄位，選「欄位 1」 | P19 |
| 8 再選兩個 | 參考相關係數排行與相關矩陣，選「欄位 2、3」 | P20–P26 |
| 9 只留需要的 | 只留三個欄位，刪掉有空白的年份 | P27 |
| 10 存檔 | 下載 `my_brazil_climate_data.csv` | P27 |

### 第三課 `lesson3.html`：將資料視覺化

| 網頁步驟 | 做的事 | 投影片 |
|---|---|---|
| 1 匯入 CSV | 上傳第二課存下的檔案（或下載範例檔） | P7–P8 |
| 2 折線圖 | 三欄各一張、兩欄同圖＋標題軸名、正規化兩欄、三欄正規化 | P9–P11 |
| 3 散布圖 | 三欄各一張、三欄正規化散布圖 | P12 |
| 4 自訂樣式 | 五種背景、挑顏色或輸入顏色英文名、標題與軸名稱、存圖 | — |
| 5 分享發現 | 討論問題、筆記 | P13 |

### 第四課 `lesson4.html`：用機器學習預測趨勢

| 網頁步驟 | 做的事 | 投影片 |
|---|---|---|
| 1 看散布圖 | 匯入資料、三欄散布圖 | P11–P12 |
| 2 線性迴歸 | 畫出最佳擬合線、預測未來 5 年（綠色虛線）、「試試看」讀出某年的預測值 | P13–P17 |
| 3 支援向量迴歸 | 標準化＋SVR、預測未來 5 年、評估問題 | P18–P23 |
| 4 儲存與分享 | 存圖、和夥伴討論的問題 | P24–P26 |

### 第五課（其他國家）`lesson5.html`：獨立資料分析專題

| 網頁步驟 | 做的事 | 投影片 |
|---|---|---|
| 1 選國家 | 選國家、到 HDX 下載（網頁會依國名產生連結）、上傳 | P7 |
| 2 整理資料 | 整理成一年一列、刪除缺失 ≥ 60% 的欄位 | — |
| 3 選欄位 | 列出欄位、看單一欄位或某幾年、相關係數，選三個欄位 | P8 |
| 4 清理 | 只留三欄、刪掉有空白的年份 | P9–P10 |
| 5 自由探索 | 看資料框；折線圖、散布圖、正規化、配色 | P11 |
| 6 延伸：預測 | 三欄都做線性迴歸、SVR | P12 |
| 7 分享成果 | 討論問題、下載整理好的 CSV 與筆記 | P13 |

### 第五課（臺灣資料）`lesson5tw.html`

和 `lesson5.html` 完全相同的七個步驟與元件，差別只在步驟 1：不是輸入國名到 HDX 下載，而是按連結下載本站整理的 `data/climate-change_twn.csv`（年）或 `data/climate-change_twn_monthly.csv`（月，上傳後自動進入逐月模式），並列出幾個臺灣在地的探究起點（颱風×菜價、高溫×用電、能源轉型×排碳、雨量×農業、暖化×作物、海平面）。進度另外存在 `cdl-lesson5tw`，和第五課（其他國家）互不影響。

## 標為「延伸」的進階功能

- 散布圖的 X 軸換成另一個欄位（加趨勢線）
- 處理缺失時換門檻（預設 60%）
- SVR 調整 γ、C、ε；考試模式（藏起最後幾年看過度擬合）；預測超過 5 年

## 實作細節

- 線性迴歸與 scikit-learn 相同；SVR 先用 StandardScaler 的方式標準化，預設 γ=1、C=1、ε=0.1（等同 `SVR()`），結果與 scikit-learn 相差不到 1%。
- 正規化用 min-max（0～1）。
- 時間鍵：年資料用西元年（2024），逐月資料用「年×100＋月」（202407）；畫圖和迴歸時逐月的 x 換成「年＋(月−1)/12」，所以斜率的單位一樣是「每年」。相關程式在 `core.js` 的 `tLabel`、`tX`、`tKey`、`tNext`。
- HDX 新版檔案（2025 年起）沒有 `#country+name` 標籤列，也沒有 CO2、甲烷、溫室氣體總排放量欄位；網頁會偵測標籤列，沒有就不刪。

## 臺灣資料（第五課臺灣版用）

- `data/climate-change_twn.csv`：長格式年資料，1980–2025，欄位和 HDX 的世界銀行檔一樣（`Country Name,Country ISO3,Year,Indicator Name,Indicator Code,Value`，含 `#country+name…` 標籤列），國名 `Taiwan`、代碼 `TWN`。沿用世界銀行名稱的指標（如 `CO2 emissions (kt)`、`Population, total`）用原名，臺灣特有的用 `TW.` 開頭的代碼。
- `data/climate-change_twn_monthly.csv`：逐月資料（1998-01 到 2025-12，29 個指標），和年檔同樣的長格式，只多一個 `Month` 欄。網站讀到 Month 欄會自動切成**逐月模式**：整理、刪缺失、選欄位、清理、畫圖、迴歸全部一樣，只是「一年一列」變「一個月一列」，時間軸顯示 `2024-07`；存檔叫 `my_taiwan_climate_data_monthly.csv`，第三、四課的上傳也認得。年檔（或任何 HDX 檔）走原本的流程，完全不受影響。
- `data/SOURCES-taiwan.md`：**每一個欄位的來源機關、資料集網址、原始檔、計算方式**，由程式自動產生。數字只做三種處理：直接搬值、註明的單位換算、註明的彙總（例如六個氣象站取平均、12 個月加總、交易量加權）；沒有估算或補值。
- `tools/taiwan/fetch.py`：從各機關下載原始檔到 `tools/taiwan/raw/`，原樣保留，並在 `raw/manifest.json` 記錄每個檔的網址、下載時間、大小與 SHA-256。`tools/taiwan/build.py`：只讀 `raw/` 組合出上面三個檔。重新產生：`python3 tools/taiwan/fetch.py && python3 tools/taiwan/build.py`（CODiS 與批發市場要幾百次請求，約 20 分鐘）。
- 來源一覽：中央氣象署 CODiS（六個百年測站的氣溫、雨量、高溫日數…）、維基百科整理的氣象署警報颱風列表、經濟部能源署與台電（發電、用電、尖峰負載、天然氣、太陽光電）、環境部溫室氣體清冊、Our World in Data（CO₂、人口、GDP、1985 年起的發電結構）、農業部（農耕土地與林地面積、產地價格、批發市場行情、漁業產量）、FAOSTAT（稻米、蔬菜、芒果、茶、香蕉產量）、水利署（農業用水）、國健署（熱傷害急診）、氣象署潮位統計（基隆、高雄海平面）。
- 注意：「六站平均」不是全臺面平均；颱風統計是二手整理；尖峰負載是全年最高負載，當夏季用電的代理指標；2005 年以後才有的欄位在 1980 年起的年檔裡會被網站「缺失 ≥60%」規則刪掉，這是刻意保留的，讓學生經歷和其他國家一樣的整理步驟。

## 檔案

```
index.html              首頁（選課）
lesson2.html … lesson5.html   各課頁面
lesson5tw.html          第五課（臺灣資料）
style.css               樣式（配色取自投影片）
js/core.js              共用：CSV 解析、樞紐、統計與模型、圖表、拖曳、步驟導覽
js/explore.js           資料探索元件（第二、五課）
js/wide.js              上傳整理好的 CSV、筆記框（第三、四、五課）
js/viz.js               畫圖元件（第三、五課）
js/ml.js                預測元件（第四、五課）
js/lessonN.js           各課的步驟與任務清單
js/example-data.js      範例檔 ex_brazil_climate_data.csv
data/climate-change_twn.csv, climate-change_twn_monthly.csv, SOURCES-taiwan.md   臺灣資料（年、月）與來源說明
tools/taiwan/           產生臺灣資料的程式（fetch.py、build.py）與原始檔（raw/）
lib/chart.umd.min.js    Chart.js 4.4.1（MIT 授權）
data/indicators-zh.js   指標中英對照
assets/                 Day of AI 標誌、STOP 標誌、說明用圖片
```

## 線上版與共同編輯（給組員）

- 網址：https://letranger.github.io/climate-data-lab/
- 原始碼：https://github.com/letranger/climate-data-lab （推送到 `main` 後，GitHub Pages 約 1～2 分鐘自動更新）
- **小改文字**：在 GitHub 網頁上打開檔案，按鉛筆圖示直接編輯、Commit 即可。學生看到的文字大多在 `lesson2.html`～`lesson5.html`；整理資料、選欄位、畫圖、預測這些共用元件的文字在 `js/explore.js`、`js/viz.js`、`js/ml.js`。
- **在自己電腦上改**：`git clone` 下來，雙擊 `index.html` 就能測試，改好再 `git push`。
- **改了 js 或 css 之後**：把各 html 裡 `?v=` 後面的數字改大（例如改成當天日期時間），學生的瀏覽器才會讀到新版，不會卡在舊的快取。

## 授權

本網站改編自麻省理工學院 Day of AI™ 課程。Day of AI 課程教材採用[創用 CC 姓名標示-非商業性-相同方式分享 4.0 國際授權條款（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/)進行授權。

本授權不包含使用以下商標、服務標誌或其他智慧財產權：

- DAY OF AI LOGO 與其設計
- MASSACHUSETTS INSTITUTE OF TECHNOLOGY (MIT) LOGO
- MIT RAISE, RAISE
- 其他麻省理工學院擁有或相關的商標與智財權。

DAY OF AI 及其相關標誌為麻省理工學院之商標。版權所有。

完整使用條款請參閱：https://www.dayofai.org/privacy-and-terms-of-use
