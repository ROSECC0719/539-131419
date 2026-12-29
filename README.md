539 Pro Ultimate V6.27.95 — 研究庫儲存容量修正版

修正：長期研究庫不再將全部期數寫入 localStorage，避免 QuotaExceededError。完整資料使用 Firebase researchHistoryChunks；保留既有舊快取與正式 history，不自動刪除。新研究庫使用固定分段文件名稱，避免每次重建都新增一批重複文件。

注意：需要 Firebase 已授權且網路可用；尚未執行實際 Firebase/手機/電腦跨裝置整合測試。
