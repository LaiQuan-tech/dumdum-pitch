# dumdum-pitch

提案簡報站（Apple 風全螢幕 pitch deck）。骨架複製自 `LaiQuan-tech/nina-pitch`。

- 線上：<https://dumdum-pitch.vercel.app>
- 純靜態站（單一 `index.html`）。
- **push 到 `main` → Vercel 自動部署**（Vercel 專案 `dumdum-pitch`，framework=static，原生 GitHub 整合）。

## 目前狀態

✅ **客戶識別已清除**。原 nina-pitch 的「美強光」字眼共 11 處已全部移除，統一改為中性的「AI 數位系統」，可直接當空白模板使用。

⚠️ **其餘內文仍是 nina-pitch 的**。版面、動效、配色、章節結構已就緒，但文案內容尚未針對 dumdum 專案客製。

待替換清單：
- 導覽列外部連結「客戶收稿頁／管理後台」（仍指向 `nina-navy.vercel.app`）
- 功能實機章節的 iframe 預覽網址（同上）
- 章節文案、六大功能卡內容
- 時程表（現為八週）
- 報價頁的總計金額與付款條件（已清空，`.qgrand` / `.qnote` 樣式仍在 CSS，確認報價後填回）

## 結構

封面 → 兩種經營成本 → 兩大目標 → 一套整合系統 → 六大重點功能 → 功能實機 → 運作流程 → 八週時程 → 報價 → 結尾。

單一捲動吸附（scroll-snap）全螢幕分頁，進場 `reveal` 動效，無建置流程、無相依套件。

## 品牌

色彩與字體取自公司官網 <https://laiquan.co>：亮黃 `#FFCE00` + 墨黑 `#1A1A1A`、Baloo 2 + Noto Sans TC 極粗圓體、⚡ 閃電識別、黑色膠囊按鈕。
