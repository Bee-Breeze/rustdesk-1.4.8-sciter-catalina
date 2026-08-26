# RustDesk 1.4.8 Flutter／Sciter for macOS Catalina 相容版結案報告

## 一、文件資訊

| 項目 | 內容 |
| --- | --- |
| 專案名稱 | RustDesk 1.4.8 for Intel macOS Catalina |
| 結案日期 | 2026-08-26（Asia/Taipei） |
| 專案狀態 | **已完成並公開發布（Pre-release）** |
| 目標平台 | MacBookPro8,1（Intel，2011）、macOS Catalina 10.15.7 |
| 最新發布版本 | `v1.4.8-catalina.2`（Flutter 最終版） |
| 歷史發布版本 | `v1.4.8-catalina.1`（Sciter 相容版） |
| 公開倉庫 | <https://github.com/Bee-Breeze/rustdesk-1.4.8-sciter-catalina> |
| GitHub Release | <https://github.com/Bee-Breeze/rustdesk-1.4.8-sciter-catalina/releases/tag/v1.4.8-catalina.2> |
| 發布性質 | 非官方、社群維護、x86_64、ad-hoc 簽章、未經 Apple 公證 |

## 二、執行摘要

本專案先完成 RustDesk 1.4.8 Sciter 相容版，後續再完成 Flutter 3.3.10／Dart 2.18.6 回移，使 2011 年 Intel MacBook Pro 與 macOS Catalina 10.15.7 可使用更貼近官方 1.4.8 的介面、輸入與觸控板操作路徑。工作範圍包含原始碼重建、App 封裝、實機操作驗證、隱私去識別化及 GitHub 公開發布。

最終 Flutter 成果不再出現「程式啟動但完全沒有介面」、子程序讀不到機器識別碼或記憶密碼解密失敗等問題。App 能經由自架 RustDesk 伺服器建立真實遠端桌面工作階段。2011 MacBook Pro 主動控制 Mac mini M1 時，使用者已親自確認：英文字母可正常輸入、繁體中文注音可正常組字與選字、遠端輸入法可正常切換，且觸控板滑動跟手。2012 MacBook Pro 連入 2011 MacBook Pro 時的遠端畫面、滑鼠與鍵盤也已完成實機驗證。

目前已提供「可直接解壓使用的 App ZIP」與「將 `.app` 拖到 `Applications` 的 Easy Install DMG」。DMG 已在目標 Catalina 10.15.7 實機完成掛載、簽章與 App 內容驗證；但仍未使用 Apple Developer ID 簽章或公證，系統權限也必須由使用者授予。

## 三、專案背景與目標

### 3.1 背景

舊款 Intel MacBook Pro 執行 macOS Catalina 時，RustDesk 1.4.8 受到 Flutter、VideoToolbox、系統 API 與建置工具鏈相容性限制。原始版本無法在目標電腦正常顯示可操作介面；開發過程亦曾遇到空白視窗、啟動失敗、Sciter 資源缺失、Flutter shim 污染子程序、自架伺服器路由跳動與金鑰不匹配等問題。

### 3.2 核心目標

1. 保留 RustDesk 1.4.8 功能，最終恢復 Flutter 介面及官方輸入／觸控板路徑，支援 Intel macOS Catalina。
2. 讓 App 可正常啟動並顯示完整操作介面。
3. 讓舊 Mac 可主動連線至另一台 Mac，而不只接受反向控制。
4. 穩定使用自架 RustDesk 伺服器，排除 key mismatch。
5. 不覆蓋既有官方 RustDesk，保留安全回復路徑。
6. 產出可重建的修補、腳本、版本固定資料與可直接使用的 App。
7. 完成公開發布前的去識別化、授權與完整性檢查。

## 四、完成範圍與交付成果

| 交付項目 | 結果 | 說明 |
| --- | --- | --- |
| Catalina 相容版 App | 完成 | RustDesk 1.4.8、Flutter UI、x86_64 |
| 完整圖形介面 | 完成 | 主介面與遠端桌面視窗均可見 |
| 自架伺服器連線 | 完成 | 路由穩定，無 key mismatch |
| 主動遠端連線 | 完成 | 已從測試 Mac 建立真實遠端桌面工作階段 |
| 獨立設定空間 | 完成 | 不覆寫既有官方 RustDesk 設定 |
| App 封裝與驗證腳本 | 完成 | 可重建、封裝及執行靜態／UI 檢查 |
| 原始碼修補包 | 完成 | 包含 patches、overlays、triplet 與 scripts |
| 授權與第三方聲明 | 完成 | AGPL 及第三方聲明均已納入 |
| 公開去識別化檢查 | 完成 | 候選檔、展開後原始碼及 App 均通過掃描 |
| GitHub 公開倉庫 | 完成 | 倉庫已建立並公開 |
| GitHub Release | 完成 | `v1.4.8-catalina.2` 為 Flutter 最終版；`.1` 保留為歷史版 |
| Easy Install DMG | 完成 | 內含完整 App、`Applications` 拖放捷徑與繁中安裝說明 |
| PKG 自動安裝器 | 未納入 | 系統權限仍需由使用者在 macOS 介面授予 |

## 五、主要技術問題與解決方案

### 5.1 初期 Flutter／VideoToolbox 不相容與後續回移

原始 1.4.8 建置會帶入 Catalina 不提供的 `_VTRegisterSupplementalVideoDecoderIfAvailable`，導致程式在載入階段失敗。第一階段先採 Sciter UI，並在非硬體編解碼路徑排除不必要的 FFmpeg，解除不相容的 VideoToolbox 符號依賴。第二階段則固定 Flutter 3.3.10／Dart 2.18.6，加入 Catalina 所需的 registrar、OpenGL、AOT 與 API 相容層，最終恢復官方 1.4.8 Flutter 介面及操作路徑。

### 5.2 Catalina 螢幕擷取 API

`CGPreflightScreenCaptureAccess` 與 `CGRequestScreenCaptureAccess` 不再直接硬連結，改由 `dlsym` 動態解析。若舊執行環境沒有對應符號，程式會安全回傳，而不是在啟動時崩潰。

### 5.3 Sciter 視窗存在但內容空白

單純產出 Sciter binary 並不足夠。建置前必須執行：

```bash
python3 res/inline-sciter.py
```

並以以下 feature 建置：

```bash
cargo build --locked --release --features inline --bin rustdesk
```

這會將 UI 資源內嵌至 binary，避免程式嘗試讀取 App 內不存在的 `Contents/MacOS/src/ui/index.html`，也是解決空白介面的關鍵。

### 5.4 Sciter dylib 架構與簽章

新版 Sciter SDK 的 universal dylib 包含 arm64 slice。目標 App 為 Catalina x86_64；若直接封裝，Catalina 的嚴格 ad-hoc 驗證會失敗。最終流程先以 `lipo -thin x86_64` 縮減 dylib，再對完整 App 進行 ad-hoc 簽章。

### 5.5 Cargo 1.75 與 keepawake 建置卡住

`keepawake` 的巢狀 metadata 建置會使 Cargo 1.75 卡住。該 macOS library 路徑不需要此 metadata，因此採用最小 no-op `build.rs`，解除死鎖但不擴大修改範圍。

### 5.6 pkgconf 的 `O_DIRECTORY` 假設

pkgconf 2.5.1 假設 Linux 的 `O_DIRECTORY` 存在。專案提供 macOS overlay，在未定義時設為 `0`，使 vcpkg 相依套件可在 Catalina 完成建置。

### 5.7 伺服器路由與金鑰不匹配

僅看到 RustDesk 顯示 `Ready` 並不能證明連線正確。最終驗證同時檢查伺服器 TCP 路徑、持續取樣的程序與連線狀態、真實遠端桌面視窗，以及日誌中沒有 key mismatch。重新確認伺服器指紋並由使用者接受後，連線穩定。

### 5.8 發布 binary 洩漏建置路徑

第一次候選 binary 仍包含建置者絕對路徑。最終以 Rust `--remap-path-prefix`、C/C++ `-ffile-prefix-map` 及更新後的 vcpkg triplet 進行重映射；另強制重建 `magnum-opus`，避免 Cargo 重新連入含舊路徑的快取 rlib。

### 5.9 畫面正常但鍵盤與滑鼠無法操作

後續實機測試曾出現「2012 MacBook Pro 可看到 2011 MacBook Pro 畫面，但鍵盤與滑鼠均無效」。RustDesk 連線選項並未關閉鍵盤，設定檔也沒有將 `enable-keyboard` 設為 `N`。macOS TCC 資料庫表面上雖顯示已允許「輔助使用」，但系統日誌在真實輸入發生時明確記錄：

```text
kTCCServicePostEvent is denied
SecStaticCodeCheckValidity ... result: -67050
```

根因是 ad-hoc 簽章的 App 曾經重建，但「輔助使用」仍綁定舊簽章代碼要求。因此設定頁可能看似已勾選，實際上 WindowServer 仍拒絕 RustDesk 的 `PostEvent`。修復流程為：

1. 先保留已驗證可操作的 AnyDesk 作為救援通道。
2. 驗證目前 App 本體可通過 `codesign --verify --deep --strict`，並記錄當前 `CDHash`。
3. 使用 Apple 支援的 `tccutil reset Accessibility com.esistere.rustdesk-sciter-148-catalina-test`，只重置此 App 的輔助使用授權，不直接編輯 TCC 資料庫。
4. 完整結束所有該 App 的 RustDesk 程序，重新開啟目前已簽章的 App。
5. 由使用者在「系統偏好設定 → 安全性與隱私權 → 隱私權 → 輔助使用」重新勾選精確的 App。
6. 再次完整重開 RustDesk，並以真實遠端連線驗證滑鼠點擊與鍵盤輸入。

修復後的系統日誌明確改為 `kTCCServicePostEvent` 的 `Access: Allowed, reason: Recorded`，且 `kTCCServiceAccessibility` 顯示 `allowed: 1`。使用者隨後由 2012 MacBook Pro 重新連入，回報滑鼠與鍵盤均已成功。

### 5.10 2011 主動控制新版 Mac 時的繁體中文注音輸入

反向操作測試的實際拓撲是：2011 MacBook Pro 上的本相容版作為**控制端**，連線並操作 Mac mini M1。英文輸入原本正常，但將控制端切換為注音後，遠端仍可能輸出小寫英文；改用另一鍵盤模式時，遠端又只收到 `ㄘㄜˋㄕˋ` 這類已完成的 Unicode 注音符號，沒有進入 macOS 注音輸入法的組字與選字流程。

排查確認控制端與遠端的輸入法狀態彼此獨立：控制端顯示 ABC，不代表遠端也是 ABC；切換控制端本機輸入法，也不會同步切換遠端 Mac。三種 RustDesk 鍵盤模式的實測差異如下：

| 鍵盤模式 | 實測行為 | 判定 |
| --- | --- | --- |
| `legacy` | 中文按鍵退回為實體小寫英文字母 | 不適合此拓撲的遠端注音組字 |
| `translate` | 可送出 `ㄘㄜˋㄕˋ` 等 Unicode 注音，但繞過遠端 IME 組字 | 不適合需要遠端候選字的注音輸入 |
| `map` | 傳送實體按鍵位置，由遠端 Mac 的 ABC／注音輸入法自行處理 | 實機通過 |

最終修復是先備份 M1 對應的單一 peer 設定，再僅將該 peer 的 `keyboard_mode` 改為 `map`，並只重啟這一條對外 RustDesk 連線。快捷鍵分工維持：

- `Control + Space`：控制端 macOS 不攔截，透過 RustDesk 切換**遠端 M1**的 ABC／注音。
- `Control + Option + Space`：只切換**2011 控制端本機**輸入法。

重連後先將兩端校正為 ABC，再在 RustDesk 視窗內用 `Control + Space` 切換遠端 M1。使用者實際確認遠端 ABC 可正常輸入英文，遠端注音可完成真正的繁體中文組字與選字，不再輸出小寫英文或原始注音符號。鍵盤模式與快捷鍵屬於 per-peer／系統設定；其成功本身不會改變 App 雜湊，但最新版 App 同時納入下節的 Flutter 相容修復，因此新版發布物具有新的 SHA-256。

### 5.11 Flutter 最終版、記憶密碼與觸控板體驗

為改善 Sciter 版與官方 1.4.8 的介面及觸控板體驗差距，專案完成 Flutter 3.3.10／Dart 2.18.6 回移。測試過程曾發現：主程式啟動 Flutter registrar 相容 shim 後，`DYLD_INSERT_LIBRARIES` 被子程序繼承，連 `/usr/sbin/ioreg` 也載入 shim，因而讀不到 `IOPlatformUUID`。結果是已記憶的 peer 密碼無法解密，日誌出現 `Duplicate encryption!`，連線也無法完成。

最終 shim 在初始化後立即清除 `DYLD_INSERT_LIBRARIES`。修復後 `ioreg` 可正常取得機器識別資料，記憶密碼可用，日誌不再出現上述錯誤，且可建立到 M1 的真實遠端工作階段。

最終只部署一個 `RustDesk Flutter 1.4.8 Catalina.app`；開發期測試 App 已移除，舊 Sciter 部署移至垃圾桶保留可回復性。實際操作設定為：

- `keyboard_mode = map`
- `scroll_style = scrollauto`
- `trackpad-speed = 100`

2026-08-26 的最終使用者驗收結果：繁體中文輸入正常、英文輸入正常、遠端輸入法切換正常，觸控板滑動也已達到跟手狀態。這四項均為真實操作後的使用者確認，不是只根據程序、設定檔或日誌推定。

## 六、版本與建置基準

| 元件 | 固定版本／設定 |
| --- | --- |
| RustDesk | `1.4.8`，commit `3c574a41821170f89f38141a493e127145dbf82d` |
| hbb_common | `387603f47cbb15c0d3dc3d67ae3396d3eb707daf` |
| Flutter／Dart | Flutter `3.3.10`／Dart `2.18.6` |
| 歷史 Sciter 基準 | rust-sciter `5322f3a755a0e6bf999fbc60d1efc35246c0f821` |
| vcpkg | `120deac3062162151622ca4860575a33844ba10b` |
| Rust toolchain | `1.75.0-x86_64-apple-darwin` |
| NASM | `2.16.03` |
| 歷史 Sciter unified API | 9 |
| 最低部署目標 | `MACOSX_DEPLOYMENT_TARGET=10.14` |
| 最終 App bundle ID | `com.esistere.rustdesk-flutter-148-catalina-opengl-aot-poc` |
| 最終 App 名稱 | `RustDesk Flutter 1.4.8 Catalina.app` |

## 七、實機驗證結果

| 驗證項目 | 結果 | 結案證據摘要 |
| --- | --- | --- |
| App 可啟動 | 通過 | 無啟動崩潰，無新增 crash report |
| Flutter 主介面 | 通過 | 官方 1.4.8 Flutter 路徑可見且可操作 |
| 遠端桌面介面 | 通過 | 已建立並顯示真實 M1 遠端工作階段 |
| 目標架構 | 通過 | 最終 App 為 x86_64 |
| Catalina 簽章驗證 | 通過 | ad-hoc 簽章通過目標系統嚴格驗證 |
| 不相容 VT 符號 | 通過 | binary 與 dylib 均未包含指定符號 |
| FFmpeg 動態相依 | 通過 | 未發現 FFmpeg 動態相依 |
| 自架伺服器路由 | 通過 | 多次連續取樣保持穩定 |
| 真實遠端連線 | 通過 | 測試 Mac 主動連線至另一台 Mac 成功 |
| 2012 遠端滑鼠操作 2011 | 通過 | TCC `PostEvent` 為 `Access: Allowed`，使用者實機回報成功 |
| 2012 遠端鍵盤輸入 2011 | 通過 | 重置並重新授予輔助使用後，使用者實機回報成功 |
| 2011 主動控制 M1 的英文輸入 | 通過 | per-peer `map` 模式；遠端 ABC 實機輸入正常 |
| 2011 主動控制 M1 的繁體中文注音 | 通過 | 遠端注音可正常組字與選字，使用者實機確認成功 |
| 控制端／遠端輸入法快捷鍵分流 | 通過 | `Control + Space` 切遠端；`Control + Option + Space` 切本機 |
| 遠端輸入法切換 | 通過 | 使用者最終實際操作確認正常 |
| 觸控板滑動體驗 | 通過 | `scrollauto`、速度 `100`；使用者確認跟手 |
| 記憶 peer 密碼 | 通過 | shim 清除注入環境後，無 `Duplicate encryption!` |
| 單一部署 App | 通過 | 2011 僅保留一個最新 Flutter 部署版；舊版在垃圾桶可回復 |
| 金鑰一致性 | 通過 | 最終日誌 key mismatch 為 0 |
| 與官方版隔離 | 通過 | 獨立 bundle ID、設定、日誌與 IPC 路徑 |
| 建置者路徑清除 | 通過 | 最終 App 未包含建置者家目錄字串 |
| ZIP 完整性 | 通過 | source 與 App ZIP 均通過完整 `unzip -t` |

私人實機驗證截圖僅保留於內部工作區，未納入 GitHub 倉庫或 Release。

## 八、公開發布結果

歷史 Sciter Release `v1.4.8-catalina.1` 已保留。Flutter 最終版以新的 `v1.4.8-catalina.2` 發布，不覆寫舊版資產。

| 發布資產 | 大小 | SHA-256 | 用途 |
| --- | ---: | --- | --- |
| `RustDesk-1.4.8-Flutter-Catalina-x86_64-adhoc.zip` | 32,674,248 bytes | `5b15eff10e5706c54a0b0c63d94743d399fd7a8678eccfb2ac0aa0b6564b618e` | 完整可用的 x86_64 `.app` |
| `RustDesk-1.4.8-Flutter-Catalina-Easy-Install.dmg` | 37,378,566 bytes | `2fb5303be194b91b3d17a6bf12eb33422d6355f1a35d1da03185c3cef79a1ab1` | 掛載後將 `.app` 拖入 `Applications` 的簡易安裝包 |
| `RustDesk-1.4.8-Flutter-Catalina-source.zip` | 106,015 bytes | `71838da5bbbf5d0a82aa1ba24a74817e4864d5c40e31276151d2542446d6e1c3` | 相容 patches、shim、triplet、腳本與重建材料 |

GitHub 自動產生的 `Source code (zip)` 與 `Source code (tar.gz)` 是倉庫快照；實際可安裝 App 位於名稱包含 `x86_64-adhoc.zip` 的資產中。

## 九、使用者安裝方式

1. 從最新 GitHub Release 下載 `RustDesk-1.4.8-Flutter-Catalina-Easy-Install.dmg`。
2. 依本報告列出的 SHA-256 驗證下載檔。
3. 開啟 DMG，將 `RustDesk Flutter 1.4.8 Catalina.app` 拖到旁邊的 `Applications` 捷徑。
4. 退出 DMG，並到「應用程式」資料夾開啟 App。
5. 第一次執行時以右鍵選擇「打開」，並依 macOS 提示允許啟動。
6. 在「系統偏好設定 → 安全性與隱私權」授予必要的輔助使用、螢幕錄製及視提示需要的輸入監控權限。「輔助使用」必須勾選實際使用的 `RustDesk Flutter 1.4.8 Catalina.app`。
7. 完全結束並重新開啟 App，再設定自己的 RustDesk 伺服器資料。
8. 完成設定後，務必實測「畫面、滑鼠點擊、鍵盤輸入」三者；僅看到畫面不代表輔助使用授權有效。

不建議為安裝本 App 而永久停用整台 Mac 的 Gatekeeper。

## 十、安全、隱私與授權

公開候選檔共 4 個檔案、70,159,168 bytes；詳細雜湊、掃描結果、人工視覺檢查、誤報處置與審查模式均已記錄於本次私有去識別化驗收紀錄，判定為 `passed_after_redaction`。

- 發布根目錄、展開後 source ZIP 與展開後 App ZIP 均完成自動化敏感資料掃描，結果為零發現。
- 三個範圍均經 Gitleaks 掃描，未發現密鑰。
- binary 字串檢查未發現建置者家目錄、私人端點、裝置 ID 或伺服器金鑰前綴。
- Flutter AOT 與 shader 曾各有一處本機建置路徑；已等長重映射為中性路徑、重新簽章與重建發布物，最終掃描為零。
- App 內 8 個 raster 圖像已逐一以原始像素人工檢視，均為通用 UI／上游素材，不含私人截圖或身分內容。
- 不公開執行階段截圖、日誌、設定檔、裝置 ID、密碼、私人伺服器位址或伺服器金鑰。
- RustDesk 修補與對應原始碼依 GNU AGPL v3 提供。
- 第三方元件依個別授權使用，授權檔與第三方聲明已納入倉庫或對應原始碼包。

## 十一、已知限制與風險

1. 本版本不是 RustDesk 官方發行版，亦不代表 RustDesk 或第三方元件作者背書。
2. App 只有 ad-hoc 簽章，未使用 Apple Developer ID，亦未經 Apple 公證。
3. 目前只在 MacBookPro8,1 與 macOS Catalina 10.15.7 完成實機驗證；不構成其他 Intel Mac 或 macOS 版本的通用相容性保證。
4. 發布包刻意不含伺服器位址、金鑰、裝置 ID、密碼或預先完成的私人設定。
5. 已有拖放安裝 DMG，但沒有 `.pkg` 自動安裝器；macOS 安全與隱私權授權仍不能由安裝包代替使用者完成。
6. macOS 的輔助使用、螢幕錄製與輸入監控屬系統安全邊界，仍須由使用者親自授權。
7. ad-hoc 簽章的 App 每次重建後可能產生新的代碼要求；舊的 TCC 勾選狀態可能看似保留，但實際已無法注入鍵鼠事件。
8. 未來若變更 App、source ZIP、文件、截圖、日誌或 Release 內容，必須重新執行完整性、簽章、介面、連線與去識別化驗證。

## 十二、維護與回復建議

- 保留既有可用的官方 RustDesk 或其他遠端管理工具，作為相容版失效時的回復路徑。
- 更新任何上游 commit、Flutter SDK、Sciter SDK、Rust toolchain 或 vcpkg 版本時，應視為新的相容性版本，不應直接覆蓋本次已驗證候選檔。
- 每次重建都應重新執行 `package-catalina-test-app.sh`、`verify-catalina-test-app.sh` 與 `verify-catalina-test-ui.sh`。
- 每次重建或重新 ad-hoc 簽章後，都應將「輔助使用授權重新確認」與 `kTCCServicePostEvent` 真實輸入測試列為必要驗收項目。
- 當發生「畫面正常但鍵鼠均無效」時，先查看 `tccd` 對 `kTCCServicePostEvent` 的判定與簽章要求，不要只依賴系統設定頁的勾選外觀。
- 當控制端可輸入英文但遠端注音失效時，先確認控制方向、遠端實際輸入法及該 peer 的鍵盤模式。`legacy` 的小寫英文與 `translate` 的原始注音符號是不同故障特徵；需要遠端 macOS IME 組字時使用 `map`，並保留修改前的 peer 設定備份。
- 保留 AnyDesk 或其他已驗證的救援通道，直到新版 RustDesk 的畫面、滑鼠與鍵盤三項均完成實機驗證。
- 發布前應重新計算 SHA-256、展開並測試 ZIP、掃描敏感資料，並在目標 Catalina 實機建立一次真實遠端桌面工作階段。
- 如發現公開資料外洩，應先取消發布或將倉庫改為私人，保存問題檔案的雜湊供內部追查，完成移除與重新掃描後再以新候選版本發布。

## 十三、結案判定

| 結案條件 | 判定 |
| --- | --- |
| 目標舊 Mac 可啟動 RustDesk 1.4.8 | 達成 |
| 不再出現空白或不可見介面 | 達成 |
| 可透過自架伺服器穩定建立遠端桌面 | 達成 |
| 2012 MacBook Pro 可以滑鼠與鍵盤操作 2011 MacBook Pro | 達成 |
| 2011 MacBook Pro 可控制 M1 並輸入英文與繁體中文注音 | 達成 |
| 2011 MacBook Pro 可正常切換遠端輸入法 | 達成 |
| 觸控板滑動跟手 | 達成 |
| 無伺服器 key mismatch | 達成 |
| 保留官方版本與回復路徑 | 達成 |
| 有可重建的技術材料 | 達成 |
| 有完整可用的 App 發布檔 | 達成 |
| 公開內容通過隱私與完整性檢查 | 達成 |
| GitHub 公開倉庫與 Release 已發布 | 達成 |

**最終結論：本專案核心目標已全部達成，符合結案條件。**

最新 GitHub Release 提供可直接下載、解壓縮並放入 `Applications` 使用的完整 Flutter App ZIP，以及掛載後可將 App 拖到 `Applications` 捷徑的 Easy Install DMG。若要達成低警示的正式散布，仍需另行取得 Apple Developer ID、完成正式簽章與 Apple 公證。上述項目屬於後續產品化，不影響本次 Catalina 相容性修復專案結案。
