# RustDesk 1.4.8 Sciter Catalina compatibility build 1

第一個以 Intel macOS Catalina 10.15.7 實機完成驗證的非官方相容版。

## 已驗證

- Sciter 主介面完整顯示，不再是空白視窗
- x86_64 App 通過 Catalina 的嚴格 ad-hoc 簽章驗證
- binary 與 Sciter dylib 均不含 `_VTRegisterSupplementalVideoDecoderIfAvailable`
- 沒有 FFmpeg 動態相依
- 自架 RustDesk 伺服器可穩定路由
- 已由測試 Mac 主動建立真實遠端桌面工作階段
- 發布候選 App 再次通過可見視窗與無新增 crash report 測試
- Rust、C/C++ 與 Opus 的本機建置者路徑已從發布 binary 中移除

## 重要限制

- 非 RustDesk 官方發行版
- 未使用 Apple Developer ID、未經 Apple 公證
- 目前只在 MacBookPro8,1 / macOS Catalina 10.15.7 驗證
- 不包含任何伺服器位址、金鑰、裝置 ID、密碼或現成設定
- 使用者仍須自行設定伺服器，並授予 macOS 遠端控制所需權限

請同時下載 binary 與 source 壓縮檔，並使用 `SHA256SUMS` 驗證。
