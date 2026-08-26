# RustDesk 1.4.8 Flutter Catalina compatibility build 2

這是針對 MacBookPro8,1（2011）與 macOS Catalina 10.15.7 的非官方 x86_64、ad-hoc 簽章相容版。

一般使用者請下載 `RustDesk-1.4.8-Flutter-Catalina-Easy-Install.dmg`，開啟後將 `RustDesk Flutter 1.4.8 Catalina.app` 拖到 `Applications`。若偏好 ZIP，可下載 `RustDesk-1.4.8-Flutter-Catalina-x86_64-adhoc.zip` 後解壓並移入 `Applications`。

## 本版成果

- 回移 Flutter 3.3.10／Dart 2.18.6，相較歷史 Sciter 版更接近官方 1.4.8 介面與操作路徑
- 修復 Flutter registrar、OpenGL、AOT 與 Catalina API 相容問題
- shim 初始化後清除 `DYLD_INSERT_LIBRARIES`，避免子程序 `ioreg` 失效及記憶密碼解密錯誤
- 真實遠端工作階段已完成，沒有 `Duplicate encryption!`
- 使用者實機確認英文輸入正常
- 使用者實機確認繁體中文注音可正常組字與選字
- 使用者實機確認遠端輸入法切換正常
- 使用者實機確認觸控板滑動跟手
- 最終 peer 設定為 `keyboard_mode = map`、`scroll_style = scrollauto`、`trackpad-speed = 100`

## 重要說明

- 本版不含任何伺服器、金鑰、裝置 ID、密碼、peer 設定或日誌；安裝後請自行設定。
- App 未使用 Apple Developer ID，亦未經 Apple 公證；第一次請以右鍵選擇「打開」。
- 螢幕錄製與輔助使用權限必須由使用者在 macOS 系統偏好設定中授予，完成後請完全結束再重開 App。
- `v1.4.8-catalina.1` 是歷史 Sciter 相容版，仍保留供查考；本版才是目前建議下載的 Flutter 最終版。

精確雜湊請見同一 Release 的 `SHA256SUMS` 與倉庫根目錄。
