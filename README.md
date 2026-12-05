# 災損回報 — 南投縣中小學天然災害災損回報系統

南投縣各中小學在天然災害發生後，線上填報災損狀況及經費需求，供教育處安排搶修搶險作業。

線上版（Lovable）：https://edu119.lovable.app

## 正式收件已啟用（2026-12-05）

表單現已連接 Google Apps Script 後端，送出後資料寫入教育處試算表、PDF 存入雲端硬碟，並產生通報編號。

- 填報表單：https://ntuc1167.github.io/edu119/ （GitHub Pages）
- 管理後台：https://ntuc1167.github.io/edu119/admin.html （統計、篩選、改狀態、刪除、匯出 CSV／JSON）
- 後端：https://script.google.com/macros/s/AKfycbyQbVYsmS9cdGU8yhuQlJyOI4TXkz9vJYz1GS9JB4pEyWWHvFvZiDzHUh06Ohmle-DkYQ/exec （Apps Script，專案「EDU119 災損回報後端」）
- 收件試算表：https://docs.google.com/spreadsheets/d/1jG4Dk6lynXUeCOq2Ppcq8SgpPogeBd9-75sVeQS5xM8/edit
- 附件資料夾：https://drive.google.com/drive/folders/18N-G3IbMRghPTFyuwICWiFYSczKJw3pj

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

## 注意事項（正式上線前）

- 目前這份 HTML 是可獨立部署的前端測試版，不是正式跨校收件系統；本機測試模式已標示在網頁上，避免學校誤以為已經正式通報成功。
- GitHub Pages 本身沒有後端資料庫；若要讓各校填報後由教育處統一接收資料及 PDF，建議架構為：GitHub Pages（前端）＋ Supabase Database（災損資料與經費）＋ Supabase Storage（非公開 PDF 附件）＋ 教育處管理後台（全縣統計、審查、退件、匯出）。
- 原站的正式通報表及優良範本未取得，目前以明確標示的自製參考表替代。
- 成果回報表製作子系統已保留入口與網址設定位置，但尚未連線。
- JavaScript 已通過語法檢查，但尚未完成實際互動測試。

## 相關連結

- 成果回報表製作子系統：https://sunnyreport-generator.lovable.app

## 技術

2.0 為單一 HTML 檔（HTML＋CSS＋JavaScript，IndexedDB 本機儲存），繁體中文介面；線上版另以 Lovable 建立（React + Vite）。
