# RustDesk 1.4.8 Sciter for Intel macOS Catalina

這是一份**非官方、社群維護、未經 Apple 公證**的 RustDesk 1.4.8 Sciter 相容版，目標是讓舊款 Intel Mac 在 macOS Catalina 10.15.7 上仍能顯示完整介面，並連線至自架 RustDesk 伺服器。

本專案沒有取代或修改既有的官方 RustDesk 安裝；測試版使用獨立 bundle identifier、設定、日誌與 IPC 路徑。發布包不包含任何裝置 ID、密碼、私人伺服器位址、伺服器金鑰或使用者設定。

## 實測範圍

- 硬體：MacBookPro8,1（Intel，2011）
- 系統：macOS Catalina 10.15.7
- RustDesk：1.4.8，Sciter UI，x86_64
- 簽章：ad-hoc（未使用 Apple Developer ID、未公證）
- 實機驗證：主介面可見、無啟動崩潰、自架伺服器路由穩定、可由 2012 MacBook Pro 連入 2011 MacBook Pro 並操作滑鼠與鍵盤

這不是通用相容性保證。請保留原本可用的遠端連線工具作為回復路徑。

## 最簡單的安裝方式

1. 到 [GitHub Release](https://github.com/Bee-Breeze/rustdesk-1.4.8-sciter-catalina/releases/tag/v1.4.8-catalina.1) 下載 `RustDesk-1.4.8-Sciter-Catalina-Easy-Install.dmg`。
2. 開啟 DMG。
3. 將 `RustDesk Sciter 1.4.8 Catalina Test.app` 拖到旁邊的 `Applications` 捷徑。
4. 到「應用程式」資料夾，第一次以右鍵選擇「打開」。
5. 依 macOS 提示授予螢幕錄製與輔助使用權限，完整結束後再重開 App。

DMG 已在 MacBookPro8,1 / macOS Catalina 10.15.7 實機完成掛載、App 簽章與內容驗證。

## 過程與主要發現

1. **Flutter 版 1.4.8 並不適合這個 Catalina 目標。** 原始建置會帶入 Catalina 不提供的 `_VTRegisterSupplementalVideoDecoderIfAvailable`，造成程式無法載入。
2. **非硬體編解碼的 Sciter 路徑不需要 FFmpeg。** 在 macOS 的這個 build profile 排除 FFmpeg 後，RustDesk 仍直接使用 AOM、VPX、YUV 與 Opus，並移除了上述 VideoToolbox 相依。
3. **Catalina 的螢幕擷取權限 API 必須動態解析。** `CGPreflightScreenCaptureAccess` 與 `CGRequestScreenCaptureAccess` 改用 `dlsym`，在舊執行環境沒有符號時安全回傳。
4. **必須先執行 `res/inline-sciter.py`，再加上 `--features inline`。** 未內嵌 UI 資源的 binary 雖然會產生視窗，卻只顯示空白畫面，並嘗試讀取不存在的 `Contents/MacOS/src/ui/index.html`。
5. **Sciter 動態函式庫必須縮成 x86_64。** 新版 SDK 的 universal dylib 含 arm64 slice；Catalina 的嚴格 ad-hoc 驗證會失敗。先用 `lipo -thin x86_64` 再簽章即可。
6. **Cargo 1.75 會卡在 keepawake 的巢狀 metadata 建置。** 這條 macOS library 路徑不使用該 metadata，因此以最小 no-op build script 避免死鎖。
7. **pkgconf 2.5.1 假設存在 Linux 的 `O_DIRECTORY`。** macOS overlay 在未定義時設為 `0`，即可完成 vcpkg 建置。
8. **遠端桌面能不能連線，不能只看「Ready」。** 驗證同時包含伺服器 TCP 路徑、穩定取樣、實際開啟遠端桌面，以及確認沒有 key mismatch。
9. **release binary 仍可能洩漏建置者路徑。** Rust 使用 `--remap-path-prefix`；vcpkg triplet 使用 `-ffile-prefix-map`。此外必須在重建 Opus 後清除 `magnum-opus` 的舊 rlib，否則 Cargo 仍會把帶有舊絕對路徑的靜態物件重新連入成品。
10. **輔助使用勾選狀態不一定代表實際可注入鍵鼠。** ad-hoc 簽章的 App 重建後，macOS TCC 可能仍顯示舊授權，但 `PostEvent` 已因代碼要求不符而被拒絕。應只重置此 bundle ID 的 Accessibility 授權，由使用者重新勾選，完整重開 App 後再實測畫面、滑鼠與鍵盤。

## 固定版本

- RustDesk `1.4.8`: `3c574a41821170f89f38141a493e127145dbf82d`
- `hbb_common`: `387603f47cbb15c0d3dc3d67ae3396d3eb707daf`
- `rust-sciter`: `5322f3a755a0e6bf999fbc60d1efc35246c0f821`
- vcpkg: `120deac3062162151622ca4860575a33844ba10b`
- Rust: `1.75.0-x86_64-apple-darwin`
- NASM: `2.16.03`
- Sciter unified API: 9
- `MACOSX_DEPLOYMENT_TARGET`: `10.14`

## 重建方式

先取得上列固定版本，套用 `patches/`，並把 overlay port 與 triplet 放到對應位置。接著在 Catalina x86_64 環境執行：

```bash
export PATH="$BUILD_ROOT/tools/bin:$HOME/.cargo/bin:$PATH"
export VCPKG_ROOT="$BUILD_ROOT/vcpkg"
export VCPKG_INSTALLED_ROOT="$BUILD_ROOT/vcpkg-installed"
export VCPKGRS_TRIPLET=x64-osx-catalina
export MACOSX_DEPLOYMENT_TARGET=10.14
export CARGO_BUILD_JOBS=2
export RUSTFLAGS="--remap-path-prefix=$HOME=/build-user"
export CFLAGS="-ffile-prefix-map=$HOME=/build-user"
export CXXFLAGS="-ffile-prefix-map=$HOME=/build-user"

python3 res/inline-sciter.py
cargo build --locked --release --features inline --bin rustdesk
```

封裝與靜態驗證：

```bash
bash scripts/package-catalina-test-app.sh "$SOURCE_ROOT" "$OUTPUT_PARENT"
bash scripts/verify-catalina-test-app.sh \
  "$OUTPUT_PARENT/RustDesk Sciter 1.4.8 Catalina Test.app"
```

## 安裝與權限

解壓縮後將 App 放入使用者的 `Applications` 資料夾。由於成品只有 ad-hoc 簽章且未公證，macOS 可能要求使用者在「系統偏好設定 → 安全性與隱私權」明確允許開啟。不要為此永久停用整台 Mac 的 Gatekeeper。

遠端控制需要依 macOS 提示授予至少以下權限，授權後通常需完全結束並重新開啟 App：

- 輔助使用
- 螢幕錄製
- 輸入監控（視系統提示）

如果畫面正常，但滑鼠與鍵盤均無效，可在保留另一個已驗證遠端救援通道的前提下執行：

```bash
tccutil reset Accessibility com.esistere.rustdesk-sciter-148-catalina-test
```

接著由使用者在「系統偏好設定 → 安全性與隱私權 → 隱私權 → 輔助使用」重新勾選此 App，再完整重開 RustDesk。不要直接編輯 TCC 資料庫。

完整開發、相容性修復、實機驗證與已知限制，詳見 [繁體中文結案報告](PROJECT-CLOSURE-REPORT.zh-TW.md)。

## 安全與隱私

- App 使用獨立識別：`com.esistere.rustdesk-sciter-148-catalina-test`
- 設定名稱：`RustDesk-Sciter-148-Catalina-Test`
- 發布物不含自架伺服器設定、金鑰、裝置 ID、密碼、日誌或螢幕截圖
- binary 內的本機建置者家目錄已重映射為中性路徑
- `SHA256SUMS` 對應本次精確發布檔
- 使用前應自行驗證雜湊與原始碼；高敏感度環境建議自行重建

## 授權與歸屬

本專案依 RustDesk 上游的 GNU AGPL v3 授權提供修補與對應原始碼。Sciter Engine 依其個別授權使用，詳見 `THIRD_PARTY_NOTICES.md` 與 `SCITER-LICENSE.html`。

RustDesk 是 RustDesk 團隊的專案；本倉庫不是官方 RustDesk 發行版，也不代表 RustDesk 或 Sciter 原作者背書。
