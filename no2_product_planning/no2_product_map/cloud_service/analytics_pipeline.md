# AnalyticsPipeline — 分析資料管道

財務內容分析維持停用。下列鏡像、回填、分析服務及啟動條件屬未啟用的規劃。啟用前必須另行取得明確同意，限定用途及適用資料，未獲同意時不得處理財務內容。

使用行為事件獨立上線，需先取得同意，不含記帳內容。[財務備份](../app/cloud_sync.md)獨立運作。兩者均不授予財務內容分析權限。

---

## UsageTelemetry — 使用行為事件

- **功能：**
    - 使用 Firebase Analytics
    - 蒐集五個自訂事件
- **目的：**
    - 辨識首次記帳流失
    - 觀察定期交易採用
    - 觀察匯出功能採用
    - 觀察付費牆觸及
- **做法：**
    - 預設停用自動蒐集
    - 首次啟動顯示同意詢問
    - 同意後才啟用蒐集
    - 拒絕後維持停用
    - 已選擇後不重複詢問
    - 同意狀態只存本機
    - 不設定 Analytics User ID
    - 不使用廣告識別能力
    - 自訂事件不帶記帳內容
    - 蒐集 `first_entry_started`
    - 蒐集 `first_entry_completed`
    - 蒐集 `recurring_created`
    - 蒐集 `export_used`
    - 蒐集 `paywall_viewed`
    - 啟用時接受生命週期自動事件
    - 啟用時接受購買自動事件
- **排除：**
    - 記帳金額與幣別
    - 帳戶與類別
    - 備註與交易識別碼
    - Firebase uid
    - 廣告用途
- **利弊：**
    - 提供正式版使用證據
    - 同意範圍保持單純
    - 商店揭露需同步更新

---

## FirestoreToBigQueryMirror — Firestore 鏡像至 BigQuery

- **功能：**
    - 透過 firestore-bigquery-export Firebase Extension
    - 自動將 Firestore 寫入鏡像至 BigQuery
- **目的：**
    - 提供 OLAP analytics warehouse
    - 涵蓋 macro_data B2B 變現
    - 涵蓋 個人化分析
    - 涵蓋未來 LEVEL_3 AI 顧問
    - 使 App 端零改動即享有分析能力
    - App 端持續寫入 Firestore，extension 自動 stream 到 BigQuery
- **做法：**
    - 安裝 Firebase Extension firestore-bigquery-export
    - source collections 包含: `users/{uid}/transactions`、`users/{uid}/transfers`、`users/{uid}/accounts`、`users/{uid}/categories`、`users/{uid}/currency_rates`、`users/{uid}/schedules`
    - 不鏡像 `users/{uid}/preferences`，Preference 無分析價值
    - 設定 BigQuery dataset 與 table schema
    - **Filter 規則:**
        - 只鏡像使用者明確同意該用途的資料。既有 `analyticsConsent` 值不能取代新同意流程。
        - 從 `users/{uid}/preferences` 讀取 flag
    - 既有資料也須在同意範圍內才能執行一次性回填。
    - 使用 fs-bq-import-collection 工具
- **排除：**
    - 未選擇、拒絕或已撤回同意的使用者資料
    - Preference 資料
- **利弊：**
    - Extension 為 Google 託管
    - 零維運
    - Streaming insert 接近即時
    - 分析延遲低
    - Backfill 為一次性成本
    - 約三十美元加上數小時
    - 需規劃 Firestore quota 不被打爆

---

## ActivationTrigger — 啟動條件

- **功能：**
    - 定義 BigQuery extension 與 analytics API 的啟動時機
- **目的：**
    - 避免提前啟用造成的 BigQuery storage 與維運開銷
    - 將分析架構與功能 ship 時程綁定
- **做法：**
    - 出現下列任一需求時，才評估是否啟動。完成獨立的同意流程並驗證未授權資料已排除後，才能執行後續步驟。
        - 個人化分析功能要 ship
        - macro_data B2B 變現要啟動
        - LEVEL_3 AI 顧問要 ship
    - 啟動時執行步驟:
        - 安裝 extension
        - backfill
        - 驗證
        - analytics API 部署
- **排除：**
    - 提前啟用作為資料保險
    - 既有 TransactionBackup 已是雲端備份
- **利弊：**
    - 延後啟動省下啟動前的 BigQuery storage 月費
    - 月費本身極小
    - 延後期間條款 wording 須用 will 語氣而非 currently 語氣
    - 保持承諾與實作的誠信對齊

---

## AnalyticsAPI — 分析服務 API

- **功能：**
    - 後端 API 接收 App 的分析請求
    - 從 BigQuery 跑 SQL
    - 回傳結果給 App 端
- **目的：**
    - 個人化財務分析涵蓋單 user 範圍的提示
    - macro_data B2B 變現涵蓋跨 user 聚合
    - LEVEL_3 AI 顧問涵蓋複雜時序與 ML 預測
- **做法：**
    - 部署於 Cloud Functions 或 Cloud Run
    - 透過 Firebase Auth 驗證 user 身分
    - 個人化分析場景: 限制 user 只能查自己的資料
    - macro_data 場景: 走 service-account 級權限
    - 串接 Vertex AI 或 BQML
    - 給未來 AI 顧問場景使用
- **排除：**
    - App 直接連 BigQuery
    - 避免暴露 BigQuery client SDK 與計費邏輯
    - 即時推播屬同步層職責
- **利弊：**
    - 後端 API 提供統一抽象
    - App 不需感知底層分析架構
    - 增加後端維運成本
    - 對標未來變現規模可接受

---

## ConsentSync — analyticsConsent 同步

- **功能：**
    - 保留財務分析同意欄位
- **目的：**
    - 確保尚未啟用的管線不處理財務內容
- **做法：**
    - 預設值為 false
    - 既有本機值統一重設為 false
    - 偏好設定不顯示此開關
    - 欄位仍同步至 Firestore
    - 目前不以此欄位觸發鏡像、回填或分析。
    - 財務管線啟用前須另行詢問並取得明確同意。
- **排除：**
    - 目前不接受財務分析同意
- **利弊：**
    - 保留未來 filter 接口
    - 未來啟用時需要新增同意流程
