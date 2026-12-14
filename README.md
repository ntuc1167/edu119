# 災損回報 — 南投縣中小學天然災害災損回報系統 (EDU119)

> **English summary:** EDU119 is a disaster-damage reporting system for elementary and junior high schools in Nantou County, Taiwan. After a natural disaster, schools report damage and repair-funding needs online so the county education department can arrange emergency repairs. Live form: https://ntuc1167.github.io/edu119/ — the frontend is a single self-contained HTML file (HTML/CSS/JavaScript, IndexedDB) hosted on GitHub Pages; the backend is Google Apps Script + Google Sheets + Google Drive (production endpoints are not published). Built and maintained by A CHA, an education administrator in Nantou County building practical open-source tools for schools.

南投縣各中小學在天然災害發生後，線上填報災損狀況及經費需求，供教育處安排搶修搶險作業。

線上版（Lovable）：https://edu119.lovable.app

> Codex for Open Source application notes: [CODEX_FOR_OSS.md](CODEX_FOR_OSS.md)

## 正式收件已啟用（2026-12-05）

表單現已連接 Google Apps Script 後端，送出後資料寫入教育處試算表、PDF 存入雲端硬碟，並產生通報編號。

- 填報表單：https://ntuc1167.github.io/edu119/ （GitHub Pages）
- 後端為 Google Apps Script＋試算表＋雲端硬碟，正式網址與管理後台不公開

後端原始碼見 `Code.gs`。若後端未連接（網址未設定），表單會退回本機儲存模式。

## EDU119 2.0（本 repo 內含單檔重建版）

`index.html` 是依原站截圖重建的 2.0 版，HTML、CSS、JavaScript、學校名冊及表單全部整合在同一檔案內（約 38KB），可直接部署到 GitHub Pages。

### 功能

- 鄉鎮市選單：南投縣全部 13 鄉鎮市；學校選單依鄉鎮市連動，未列名學校可手動填寫
- 災損類別：保留原站 16 種類型，另增其他
- 災損描述：詳述位置、程度及影響範圍；搶修需求區分處理急迫程度
- 經費明細：可動態新增、移除項目；自動計算數量 × 單價及合計；單價不得低於 10,000 元
- 備註檢核：特定計量單位須填寫備註
- 手機號碼檢核 09 開頭及 10 碼格式；Email 格式驗證
- PDF 附件：檔名、格式及 20MB 上限檢查
- 填報進度：即時顯示五階段完成情形；送出前可預覽確認完整內容
- 回報統計：件數、學校數及經費總額；資料匯出 CSV、JSON 及原始 PDF
- 本機資料庫：IndexedDB

### 部署

將 `index.html` 上傳至 GitHub 專案根目錄，再至 Settings → Pages → Deploy from a branch → main → / (root) 啟用即可。

## 相關連結

- 成果回報表製作子系統：https://sunnyreport-generator.lovable.app

## 技術

2.0 為單一 HTML 檔（HTML＋CSS＋JavaScript，IndexedDB 本機儲存），繁體中文介面；後端為 Google Apps Script＋試算表＋雲端硬碟；線上版另以 Lovable 建立（React + Vite）。
