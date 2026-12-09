539 Pro Ultimate V6.27.84｜雙碼共開排行新增版。新增最近一年與五年雙碼共開 TOP10、共開率、最近共開日期與雙榜交集。統計使用登入後已載入的歷史資料，缺期會警示；不修改既有紀錄。請先備份並在資料設定補齊五年歷史。


## V6.27.86 雲端同步穩定性修補
- 停用 Firestore IndexedDB 離線持久化，以避開畫面顯示的 INTERNAL ASSERTION FAILED 異常狀態。
- 使用 long polling 作為傳輸相容性設定。
- 保留既有 localStorage 備份與所有研究功能，未清除任何使用者資料。
- 注意：此修補不能取代 Firebase Console 權限規則檢查；若仍顯示 permission-denied，需確認 Firestore 規則及登入權限。
- 建議先備份資料再部署；需在實際 Firebase 專案登入測試同步。
