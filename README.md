# 線上打卡

作者：坎離

員工上下班打卡網站：公司註冊申請、總管理開通、員工申請加入／老闆新增、GPS 範圍打卡（預設公司 30 公尺內）、補打卡與請假審核、本月出勤表匯出、忘記密碼重設。

- Node 內建 http、無外部套件
- 有 `DATABASE_URL`（Neon Postgres）存雲端資料表 `clockin_state`，重新部署不清空；沒有就存本機 `data.json`（僅測試）
- 總管理後台 `/admin`，密碼只認環境變數 `ADMIN_PASSWORD`
- 環境變數：`DATABASE_URL`、`ADMIN_PASSWORD`、`RESEND_API_KEY`、`NOTIFY_TO_EMAIL`、`MAINTENANCE_KEY`、`SITE_URL`
- 維修模式：後台按鈕，或 POST `/api/admin/maintenance` 帶 `x-maintenance-key` 標頭，15 分鐘自動關閉
- 客人頁面無銷售文案、無售價、無管理員入口
