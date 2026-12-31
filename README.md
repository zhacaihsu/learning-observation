# 學習觀察紀錄 V1.0

## GitHub Pages 部署
1. 建立 GitHub repository，將 ZIP 解壓後的檔案上傳至 main 分支根目錄。
2. Settings → Pages → Deploy from a branch → main / (root) → Save。
3. 開啟 GitHub 提供的 HTTPS 網址，等待離線功能就緒。
4. Android Chrome 使用選單的安裝應用程式／加入主畫面；iPad Safari 使用分享 → 加入主畫面。

## 使用
選擇活動類型，填寫時間及教材，依實際觀察勾選行為，記錄休息與恢復，再按儲存。未勾選不代表沒有異常。反應時間與疲勞訊號須與相近任務的平常表現比較；本工具不提供臨床診斷或疲勞評分。

歷史紀錄可刪除、匯出 CSV 供分析、匯出 JSON 供備份。還原備份採合併並略過相同內容。資料保留在瀏覽器及網站位置，清除網站資料可能遺失；請定期備份。備份未加密，勿上傳公開 GitHub。跨日活動分開記錄。

## 驗收與限制
JavaScript 語法及 Manifest JSON 檢查通過。瀏覽器測試因本機 HTTP 存取遭環境限制而未完成。部署後請以測試資料驗證新增、重新整理、刪除、CSV/JSON 匯出、JSON 還原及飛航模式重新開啟。尚未驗證 Android/iPad 安裝及離線實機效果。沒有跨裝置同步或自動統計圖表；可匯出資料另行分析。
