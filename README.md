# 叮叮不停 / Ding Rush

原創的模擬通知畫面 App，由牛牛科技開發。所有通知都是畫面效果，人名和內容皆為虛構。

專案原始碼在 `project.zip`，支援頁面和隱私權政策在 `docs/`。

## 沒有 Mac：用 GitHub Actions 打包
1. 儲存庫的 Settings > Secrets and variables > Actions 加入 `ASC_KEY_ID`、`ASC_ISSUER_ID`、`ASC_KEY_P8`。不要把 .p8 放進儲存庫。
2. Actions > Release to App Store Connect > Run workflow。
3. 完成後等 Apple 處理，再用 TestFlight 測試。這個流程不會送審。
