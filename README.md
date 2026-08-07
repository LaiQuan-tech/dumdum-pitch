# dumdum-pitch

提案簡報站（Apple 風全螢幕 pitch deck）。骨架複製自 `LaiQuan-tech/nina-pitch`。

- 線上：<https://dumdum-pitch.vercel.app>
- 純靜態站（單一 `index.html`）。
- **push 到 `main` → Vercel 自動部署**（Vercel 專案 `dumdum-pitch`，framework=static，原生 GitHub 整合）。

## 目前狀態

⚠️ **內文尚未替換**。`index.html` 的版面、動效、配色、章節結構已就緒，但所有文案仍是 nina-pitch（美強光 AI 數位系統）的內容，作為填寫用的模板。待確認 dumdum 專案的客戶、痛點、功能範圍與報價後替換。

待替換清單：
- `<title>` 與 `<meta name="description">`
- 導覽列品牌名與外部連結（現指向 `nina-navy.vercel.app`）
- 封面標題／副標、章節文案、功能卡、實機 iframe 預覽網址
- 時程表（現為八週）、報價區塊金額

## 結構

封面 → 兩種經營成本 → 兩大目標 → 一套整合系統 → 六大重點功能 → 功能實機 → 運作流程 → 八週時程 → 報價 → 結尾。

單一捲動吸附（scroll-snap）全螢幕分頁，進場 `reveal` 動效，無建置流程、無相依套件。

## 品牌

色彩與字體取自公司官網 <https://laiquan.co>：亮黃 `#FFCE00` + 墨黑 `#1A1A1A`、Baloo 2 + Noto Sans TC 極粗圓體、⚡ 閃電識別、黑色膠囊按鈕。
