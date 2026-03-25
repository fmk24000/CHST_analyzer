# CHST_analyzer

Chiller Plant 出水溫度及冷水機狀態分析工具。

呢個專案係一個純前端 HTML 工具，用嚟匯入 CSV 數據，分析冷凍水出水溫度走勢，並配合冷水機開關狀態做篩選、統計同圖表檢視。

## 主要功能

- 匯入主數據 CSV：`CH. WTR HEADER SUPPLY TEMP`
- 匯入冷水機狀態 CSV：`ALL CH. ON OFF STATUS`
- 按日期範圍篩選數據
- 顯示平均、最高、最低溫度及有效數據點數量
- 顯示溫度與冷水機狀態趨勢圖
- 支援圖表縮放、平移與重置縮放
- 支援深色 / 淺色模式
- `v1.3` 支援快速日期範圍選擇、PNG 匯出，以及更完善的數據處理

## 檔案說明

- `CH_Analyzer.html`：基礎版本
- `CH_Analyzer_1.1.html`：v1.1 版本
- `CH_Analyzer_1.2.html`：v1.2 版本
- `CH_Analyzer_1.3.html`：最新建議使用版本

## 使用方法

1. 直接用瀏覽器打開 `CH_Analyzer_1.3.html`
2. 上傳主數據 CSV
3. 上傳冷水機狀態 CSV
4. 設定日期範圍，或者使用快速範圍按鈕
5. 於畫面查看統計結果與圖表
6. 如有需要，可將圖表匯出為 PNG

## 技術說明

本工具為單一 HTML 檔案，透過 CDN 載入以下前端套件：

- Tailwind CSS
- PapaParse
- Chart.js
- date-fns
- chartjs-adapter-date-fns
- hammer.js
- chartjs-plugin-zoom

## Release 建議

- GitHub Pages / 一般檔案瀏覽：可直接使用 `CH_Analyzer_1.3.html`
- GitHub Release：建議以 `v1.3` 發佈，並附上 `CH_Analyzer_1.3.html`

## 備註

由於專案依賴 CDN，使用時需要可連線到相關外部資源。
