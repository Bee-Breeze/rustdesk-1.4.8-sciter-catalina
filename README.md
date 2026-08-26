# RustDesk 1.4.8 Flutter for Intel macOS Catalina

這是一份**非官方、社群維護、未經 Apple 公證**的 RustDesk 1.4.8 相容版，目標是在 MacBookPro8,1（2011）與 macOS Catalina 10.15.7 上保留官方 1.4.8 的 Flutter 介面、輸入處理與觸控板操作路徑。

最新版為 `v1.4.8-catalina.2`。先前的 Sciter 版 `v1.4.8-catalina.1` 仍保留為歷史相容版本，但不再是建議安裝版本。

發布包不包含裝置 ID、密碼、私人伺服器位址、伺服器金鑰、peer 設定、日誌或使用者設定。

## 實機驗證

- 硬體：MacBookPro8,1（Intel，2011）
- 系統：macOS Catalina 10.15.7
- RustDesk：1.4.8、Flutter UI、x86_64
- Flutter：3.3.10；Dart：2.18.6
- 簽章：ad-hoc（未使用 Apple Developer ID、未公證）
- 2011 MacBook Pro 主動控制 Mac mini M1：真實遠端工作階段通過
- 英文輸入：正常
- 繁體中文注音輸入：可正常組字與選字
- 遠端輸入法切換：正常
- 觸控板滑動：使用者實際確認跟手
- 最終 peer 設定：`keyboard_mode = map`、`scroll_style = scrollauto`、`trackpad-speed = 100`

這是特定舊硬體與系統的相容性成果，不構成所有 Intel Mac 或 macOS 版本的通用保證。安裝前請保留另一個可用的遠端救援通道。

## 最簡單的安裝方式

1. 到 [最新版 GitHub Release](https://github.com/Bee-Breeze/rustdesk-1.4.8-sciter-catalina/releases/tag/v1.4.8-catalina.2) 下載 `RustDesk-1.4.8-Flutter-Catalina-Easy-Install.dmg`。
2. 開啟 DMG。
3. 將 `RustDesk Flutter 1.4.8 Catalina.app` 拖到旁邊的 `Applications` 捷徑。
4. 到「應用程式」資料夾，第一次以右鍵選擇「打開」。
5. 依 macOS 提示授予螢幕錄製與輔助使用權限，完全結束後再重開 App。

也可下載 `RustDesk-1.4.8-Flutter-Catalina-x86_64-adhoc.zip`，解壓縮後自行將 App 移入 `Applications`。

## 最新版主要修復

1. **恢復官方 1.4.8 Flutter 體驗。** 最終版不再以 Sciter 當主要介面，改為在 Catalina 上回移 Flutter 3.3.10／Dart 2.18.6 所需的相容層，保留官方 1.4.8 的介面與觸控板事件路徑。
2. **Catalina API 相容。** 對新版 macOS／Flutter API、選單 registrar、螢幕擷取與圖形初始化加入最小相容修補，並維持 x86_64。
3. **修復子程序被 Flutter 相容 shim 污染。** 啟動時需要注入 shim，但子程序若繼承 `DYLD_INSERT_LIBRARIES`，`ioreg` 會無法讀取 `IOPlatformUUID`，造成已記憶的 peer 密碼無法解密並出現 `Duplicate encryption!`。最新版在 shim 初始化後立即清除此環境變數，使子程序恢復正常。
4. **遠端中文由遠端 IME 組字。** `keyboard_mode = map` 會將實體按鍵位置交給遠端 macOS 的 ABC／注音輸入法處理；`legacy` 可能退回小寫英文，`translate` 則可能只送出原始注音符號。
5. **控制端與遠端輸入法快捷鍵分流。** `Control + Space` 保留給 RustDesk 送往遠端；`Control + Option + Space` 切換 2011 控制端本機輸入法。
6. **觸控板採官方 Flutter 路徑。** 最終實測設定為 `scrollauto` 與速度 `100`，使用者確認滑動操作跟手。

Sciter `v1.4.8-catalina.1` 所解決的 VideoToolbox、內嵌 UI、舊版 Cargo、pkgconf、x86_64 dylib 與 TCC 經驗仍完整保留在[結案報告](PROJECT-CLOSURE-REPORT.zh-TW.md)中。

## 安裝後權限

遠端控制需要依 macOS 提示授予以下權限，授權後通常要完全結束並重新開啟 App：

- 輔助使用
- 螢幕錄製
- 輸入監控（若系統有顯示此項）

不要直接編輯 TCC 資料庫，也不建議為安裝本 App 而永久停用整台 Mac 的 Gatekeeper。若 App 重建後出現「畫面正常但鍵鼠無效」，先確認目前實際執行的 App、簽章與「輔助使用」授權是否一致。

## 重建材料

Release 內的 `RustDesk-1.4.8-Flutter-Catalina-source.zip` 包含：

- RustDesk 1.4.8 固定上游版本與相容 patches
- Flutter 3.3.10 registrar／OpenGL／AOT 相容層
- 清除子程序注入環境的 shim 修復
- Catalina x86_64 建置、封裝與驗證腳本
- 授權及第三方聲明

固定上游 RustDesk commit：`3c574a41821170f89f38141a493e127145dbf82d`。

## 安全與隱私

- App bundle ID：`com.esistere.rustdesk-flutter-148-catalina-opengl-aot-poc`
- 公開物不含私人 RustDesk 設定或實機驗證截圖
- `SHA256SUMS` 對應最新版的精確發布檔
- 使用前可自行比對雜湊；高敏感度環境建議檢查 patches 並自行重建

## 授權與歸屬

本專案依 RustDesk 上游的 GNU AGPL v3 授權提供修補與對應原始碼。第三方元件依其各自授權使用，詳見 `THIRD_PARTY_NOTICES.md`。

RustDesk 是 RustDesk 團隊的專案；本倉庫不是官方 RustDesk 發行版，也不代表 RustDesk 或第三方元件作者背書。
