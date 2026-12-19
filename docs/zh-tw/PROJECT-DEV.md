# MISF Management Terminal 開發說明

> 最後修改：2026-12-19 ｜ 基於 commit：`8f5d6d6`

[English](../PROJECT-DEV.md) | 繁體中文

一般使用方式見 [README](README.md) 與 [使用指南](user-guide.md)。本文件是開發文件的入口，給開發者與維護者，記錄建置、儲存格式、安全設計細節與測試方式。

> [!WARNING]
> 目前只有 **APT**（Debian／Ubuntu）在真實主機上測試過；DNF、pacman、apk 等其他功能不保證可用或安全。

全 Rust 原生桌面客戶端，以 Slint 繪製畫面，內建 Rust SSH 核心。畫面與核心編譯成同一個執行檔，不需要 Java、瀏覽器或管理伺服器。

## 開發文件索引

| 文件 | 內容 |
| --- | --- |
| [架構](architecture.md) | 專案目標、目前實作架構、資料表與 JSON 協定 |
| [原始碼檔案說明](PROJECT-DEV-ARCH.md) | 每個 `.rs` 檔案負責什麼 |
| [依賴更新與安全公告](dependency-updates.md) | 依賴版本、上游限制與授權清單維護 |
| [更新依賴的步驟](update-dependency.md) | 套用 Dependabot PR、手動升級與處理安全公告的操作清單 |
| [LUKSbox 加密儲存設計](luksbox-design.md) | 加密主機庫的實作決定、限制與測試範圍 |
| [Passkey 實體測試](passkey-testing.md) | 以實體驗證器測試 Passkey 的程序 |
| [測試清單](test/README.md) | 每個套件管理器有哪些測試、在哪個檔案，以及怎麼只跑其中一部分 |

## 專案慣例

- 專案名稱統一為 **MISF Management Terminal**；程式、套件與環境變數使用 `misf`／`MISF` 命名。
- 遠端儲存庫：`https://github.com/Sparxilium-Network/MISF-Management-Terminal.git`。
- 完成一個功能（可以建置，相關測試與檢查通過）就建立本機 commit，不留下未提交的變更，也不把不相關的修改放在同一個 commit。
- 只以明確路徑 `git add` 相關檔案，不使用 `git add -A`／`git add .`；保留與任務無關的既有變更。建置產物依 `.gitignore` 排除。
- commit message 標題行寫英文，空一行後寫繁體中文說明。
- 禁止 `git push`（含 force push、推送 tag）或以其他工具、API 把本機變更送到遠端，也不發布套件、建立 release 或觸發部署用的 workflow；除非使用者明確要求，且該要求只對該次操作有效。
- 修改並提交後執行 `.\scripts\package.ps1`，確認 `dist\MISF\misf.exe` 為最新建置再交付。`scripts/package.ps1` 不會先清空 `dist\MISF\docs`，文件改名或刪除後需手動移除舊檔。
- 文件有英文與繁體中文兩版：英文版是根目錄的 `README.md` 與 `docs/`，繁體中文版在 `docs/zh-tw/` 的同名檔案。修改時兩版一起改，英文版的介面名稱以 `app/locales/en-us.json` 為準。
- AI Agent 的工作紀錄（已確認的決策、測試與檢查結果、推論過程）放在 [`.cowork/`](../../.cowork/INDEX.md)，不寫進 `docs/`。

## 結構

- `app/`：Slint 原生 UI（`app/ui/*.slint` 宣告畫面，`app/src/ui/` 處理狀態）；背景執行緒執行網路及磁碟作業。
- `core/`：主機資料、SSH 及套件管理核心；亦提供 stdin/stdout JSON CLI。
- `sshtest/`：以真實容器測試套件管理器故障情境的測試 crate（需要 Docker，預設不執行）；每個套件管理器一個資料夾，目前有 `sshtest/apt/`、`sshtest/dnf/`、`sshtest/pacman/`、`sshtest/apk/`。見 [`sshtest/README.md`](../../sshtest/README.md)。
- CLI 的加密工作階段只存在同一程序內；可透過 stdin 傳入 JSON 請求陣列，依序執行解鎖、操作與鎖定。不要把解鎖密碼放進命令列參數。

## 啟動與打包

開發需要 Rust 1.95 以上、Git 與該作業系統的原生建置工具（Windows 使用 MSVC）。

```powershell
.\scripts\run.ps1
```

建置與產生可攜式 Windows 執行檔：

```powershell
.\scripts\build.ps1
.\scripts\package.ps1
```

打包後直接執行 `dist/MISF/misf.exe`。

圖示素材放在 [`assets/icons/`](../../assets/icons/)，已納入版本控制。Windows 執行檔與程式視窗均內嵌圖示；Linux 套件另附選單項目與各尺寸圖示，安裝方式見 [`assets/README.md`](../../assets/README.md)。

Linux／macOS 可使用 `cargo run --locked -p misf`，須在對應平台建置；Linux 建置需要 OpenGL／EGL、X11／Wayland、xkbcommon、fontconfig／FreeType 與 D-Bus 的開發套件，Passkey 另需 `clang libclang-dev libfido2-dev`；完整清單以 CI 的「Install Linux build dependencies」步驟為準。

## 自動建置與 Pre-release

[GitHub Actions](https://github.com/Sparxilium-Network/MISF-Management-Terminal/actions/workflows/build-prerelease.yml) 在 `main` 更新、推送 `v*` 標籤或手動執行時，自動測試並建置 **Linux x86_64** 與 **Windows x86_64**。兩個平台的格式、Clippy、測試與 release 建置全部通過，且 Linux 工作的 cargo-deny 授權與安全公告檢查也通過後，才上傳套件並公開 **Pre-release**，固定不標記為 Latest。PR 只驗證與產生 Actions artifacts，不發布；Dependabot 的 Cargo PR（`dependabot/cargo/*`）因為不會重產授權清單、一定失敗，所以完全不跑，改在本機套用時檢查（見 [更新依賴的步驟](update-dependency.md)）。

- Windows：`MISF-Management-Terminal-windows-x86_64.zip`。
- Linux：`MISF-Management-Terminal-linux-x86_64.tar.gz`。這是原生動態連結套件，需要圖形桌面及相容的 glibc、OpenGL、X11／Wayland、xkbcommon、fontconfig／FreeType 等系統函式庫，檔案對話框經由 XDG Desktop Portal；不是 AppImage，也不保證支援較舊發行版。
- 每個套件內附 README、`docs/`、本專案 AGPL-3.0 授權全文 `LICENSE`，以及第三方授權（`THIRD_PARTY_NOTICES.md`、`licenses/`：所有編入執行檔的 Rust 相依套件授權全文、LUKSbox 授權、Skia 授權與內嵌字型 Noto Sans TC 的 OFL 授權；Slint 依 GPL-3.0-only 使用）；另附 SHA-256 校驗檔。
- 相依套件授權清單 `licenses/THIRD_PARTY_LICENSES.html` 由 `./scripts/licenses.ps1` 以 cargo-about 依 `Cargo.lock` 產生，並先以 `cargo deny check licenses` 依 `deny.toml` 確認沒有與 AGPL 不相容的授權；更新相依後須重新執行並提交。清單與 `Cargo.lock` 不一致時，`scripts/package.ps1` 會拒絕打包。

`main`／手動執行（選 `main`）使用 `dev-<run_number>.<run_attempt>-<短 commit>` 作為版本標籤；推送 `v*` 標籤時沿用該標籤。`app/build.rs` 在 GitHub Actions 中以同一規則產生名稱並編進執行檔，所以設定頁「關於」與 LOG 匯出顯示的版本與 Release 名稱相同（例如 `dev-27.1-825ec3b`）；本機建置顯示 `v<Cargo 版本>`。只重跑失敗的發布工作時，`run_attempt` 會加一而沿用舊的執行檔，兩者會差一個重跑次數；本專案不採用這種重跑方式。即使標籤為 `v1.0.0`，本流程仍只發布 Pre-release。已公開的同名版本不會被重跑覆寫；上傳未完成的草稿可重跑補齊。

建置環境使用 GitHub 的 `ubuntu-latest`／`windows-latest` 和每次安裝的最新 **Rust stable**（不是 nightly）。Actions 使用目前最新穩定版的固定 commit；Dependabot 每日檢查 Actions 與 Cargo 依賴並提出更新 PR，通過驗證及合併後才進入發布。套件使用已提交的 `Cargo.lock` 與 `--locked`，不在發布時偷偷改變依賴；LUKSbox 仍固定在已驗證的版本。Linux 的 glibc 相容性下限會隨 `ubuntu-latest` 映像更新。

本機也可用 PowerShell 7 在對應平台執行 `./scripts/package.ps1 -Archive`，產生相同壓縮檔及校驗檔。GitHub Actions 僅發布套件，不會提交原始碼；本機操作仍遵循上方[專案慣例](#專案慣例)的禁止 push 規則。

## 資料儲存

預設資料目錄為使用者目錄下的 `.misf-management/`，可用 `MISF_DATA_DIR` 改變。

- 主機與憑證只存於 LUKSbox 容器 `hosts.lbx` 內的 SQLite 映像（檔頭 `user_version` 記錄結構版本，目前為 v6），不提供未加密模式；尚未建立容器時，所有主機請求都會被拒絕。舊版留下的未加密 `hosts.db` 只在 `vault_create` 時讀取並轉入，讀取時較舊版本會先在同目錄備份 `hosts.v<N>.bak.db`，再於單一交易內自動升級；較新版本、非 MISF、損壞或結構遭改動的資料庫一律拒絕開啟並保留原檔。每個版本的升級各自在 `core/src/db_upgrade/` 一個檔案。
- 更早的 JSON 版本 `hosts.json` 同樣只在建立容器時匯入，原 JSON 保持不變。
- 非敏感偏好存於未加密的 `ui-settings.json`（`version: 1`）：語言、外觀、主視窗大小與是否最大化、設定視窗大小，以及主機清單顯示 `host_list`（等級 `detail`、自訂 `fields`、密集度 `density`：`comfortable`／`compact`，以及「未分類」在分類間的位置 `ungrouped_at`，省略時排在最後；`ungrouped_collapsed` 為其收合狀態）、主機頁右上角顯示的項目 `host_page.stats`（`pending`／`phased`／`status`／`last_check`／`connection`；沒有這個鍵時全部顯示）、批次作業排序 `batch_order`（`sidebar`／`pending`／`recent`／`name`）、批次表格欄位 `batch_columns`（`shown` 為顯示的欄位代碼，主機欄一律顯示；`weights` 為各欄寬度比例，限制在 0.2–10；`order` 為全部欄位代碼由左到右的順序（含隱藏欄位），未知代碼忽略，缺少的欄位放回預設順序中它前一欄的後面；新增的 `restart` 欄在舊設定檔中預設顯示），預設解鎖方式 `unlock_method`（`password`／`security_key`；只在啟動時第一次遇到鎖定才自動開始；舊設定檔的 `windows_hello` 已不支援，讀取時視為 `password`）、批次同時處理的主機數 `batch_parallel`（1–32；沒有這個鍵或為 `null` 時為 8，隨每個批次請求以 `parallel` 送出）、自動鎖定分鐘數 `auto_lock_minutes`（1–1440；沒有這個鍵時為 15，`null` 為永不），以及底部工具視窗高度 `tool_height`。不保存憑證，主機庫鎖定時也能讀寫。
- 主機清單的分類、順序與收合狀態存於主機庫（`host_groups` 資料表與 `hosts.group_id`）。
- 主機資料序列化內容（SQLite 映像）上限 1024 MiB（`MAX_DATABASE_BYTES`）；單一遠端命令輸出上限 32 MiB（`ssh.rs` 的 `LIMIT`），超過時中止該命令。兩者都寫在使用指南。容器建立時 metadata 區固定為 1 MiB，2026-11-14 實測可容納約 1.36 GiB 的單一檔案，反覆改寫十次仍可寫入；接近 1 GiB 時一次讀取約 2 秒、一次寫入約 5.5 秒（release，未含 SQLite 檢查）。每個請求仍會解密並檢查整個映像；批次開始時，稽核用的主機資料以同一次讀取取得，每台結果仍在完成時各自寫入。
- 解鎖後，未加密的 `hosts.db`、`hosts.json` 與結構升級時留下的 `hosts.v<N>.bak.db` 依序逐一列出，每個檔案都要確認其完整路徑後才刪除。

## 介面文字

介面文字放在 [`app/locales/zh-tw.json`](../../app/locales/zh-tw.json) 與 [`app/locales/en-us.json`](../../app/locales/en-us.json)，以固定 key 與 `{name}` 等命名參數維護。語系檔編譯進執行檔，發行套件不需另外安裝語言檔；修改 JSON 後需重新編譯。新增語言時，在 `app/src/i18n.rs` 登記並提供相同 key 與參數。測試會檢查 key 與參數是否一致；缺少翻譯時回退繁體中文。遠端命令原始輸出不翻譯，核心／系統的詳細錯誤亦保留原文。

## SSH 與套件管理細節

- 使用 russh 自帶 SSH，不呼叫系統 ssh，也不讀取電腦的 SSH config、known_hosts、SSH agent 或系統私鑰。不支援 RSA 私鑰與 RSA 主機金鑰（russh 未啟用 `key-rsa` 功能）。首次連線先核對並保存 SHA-256 主機指紋，確認前不提交帳密；指紋變更立即阻擋認證。
- 系統偵測讀取 `uname` 與 `/etc/os-release`。偵測結果只來自主機本身，編輯主機不能改寫；位址或埠變更時清除。手動指定的套件管理器必須確實存在於主機上，否則在執行任何套件指令前停止。
- 檢查先更新索引（`apt-get update`／`dnf makecache --refresh`／pacman 的 `checkupdates`／`apk update`），停用動態下載進度。
- 升級：APT 執行 `apt-get -y upgrade`（`DEBIAN_FRONTEND=noninteractive`、`--force-confold`、`NEEDRESTART_MODE=l`），只升級既有套件；DNF 執行 `-y upgrade`（可能依相依關係安裝或移除套件，新設定檔另存為 `.rpmnew`）；pacman 執行 `pacman -Syu --noconfirm`（新設定檔另存為 `.pacnew`）；apk 執行 `apk upgrade`（新設定檔另存為 `.apk-new`）。索引更新上限 5 分鐘；升級沒有時間上限（逾時切斷連線會讓遠端 sudo／apt 沒人讀輸出而卡住）。任何遠端命令 10 分鐘沒有新輸出會在終端機與狀態列提醒（每再過 10 分鐘再提醒），APT 命令第一次提醒時另以同一條連線的另一個 channel 唯讀讀取程序樹、systemd 工作與 `dpkg --audit` 並列出狀況。
- APT 檢查與升級在偵測後先執行唯讀的 `apt_lock::SNAPSHOT`：有 apt／dpkg 程序在執行或 `dpkg --audit` 有回報時不執行任何套件命令，錯誤中說明是誰（MISF 先前留下且連線已斷、另一個 MISF 作業、系統自動更新或其他程序）與執行時間。主機頁「進階操作 › 診斷套件鎖…」（`apt_diagnose`）開啟診斷視窗；可處理的方式只有四種：取消套件腳本在等的 systemd 工作、結束 MISF 留下且 dpkg 已結束的程序（SIGTERM 指定 PID）、`dpkg --configure -a`（沒有程序在執行時），以及有 D 狀態程序時帶到既有的重新開機確認。每一項顯示原因、作用、風險與完整命令，需勾選了解後確認；`apt_fix` 執行前重新讀取主機狀態，只有同一個處理方式（相同工作編號或完全相同的 PID 集合）仍然存在才執行。
- 重啟提示只限 APT：檢查或升級後另外執行固定、唯讀的狀態命令（`/var/run/reboot-required` 與 `needrestart -r l -b`），一般帳號整段 `sh -c` 放在 sudo 裡執行，與 update／upgrade 相同；不解析升級輸出，讀取失敗不影響主結果。
- APT 升級若有 kept back 套件，記入 `kept_back` 並以唯讀的 `apt-get -s dist-upgrade` 模擬變動；操作結束時 UI 彈出報告。`dist-upgrade` 是另一個需確認的操作，只限 APT，可能安裝或移除套件。MISF 從不重啟服務。重新開機以固定命令 `shutdown -r +1` 執行，只限 APT 主機，UI 需兩次確認。
- APT 輸出中「Not upgrading yet due to phasing:」或舊版「The following upgrades have been deferred due to phasing:」之下縮排列出的套件，記為該次結果的 `phased`。升級時讀升級輸出；檢查時若有待更新套件，另外執行唯讀的 `apt-get -s -q=1 upgrade`（`apt::PREVIEW`，不取鎖、不需 sudo、不變更系統；失敗只讓 `phased` 為空）。它不另存欄位，載入時從保存的輸出重新解析，因此資料庫結構不變。檢查的模擬輸出中也有 kept back 與 `Inst` 行，但只有升級類結果才會解析成 kept back 與 dist-upgrade 計畫。
- pacman 的檢查不經 sudo：`checkupdates` 在暫存目錄同步私有資料庫，避免 `pacman -Sy` 造成的部分升級；它需要 pacman-contrib 與 fakeroot。只支援 Linux，BSD 與 YUM 已移除。
- sudo 密碼以 SSH channel 標準輸入傳送，不放在命令列。PTY 預設開啟（類似 `ssh -t`）。
- 只有 APT 經過實機測試；DNF 另有真實容器的自動測試（`sshtest/dnf/`，Rocky Linux／AlmaLinux 9 的 dnf 4；Fedora 的 dnf5 目前無法解析清單），pacman 與 apk 也各有真實容器的自動測試（`sshtest/pacman/`：Arch Linux；`sshtest/apk/`：Alpine 3.24 的 apk-tools 3），但都沒有在真實主機上試過。
- 批次作業同時處理的主機數由偏好設定決定（1–32，預設 8）、單次最多 256 台，每台完成就儲存；某台失敗時暫停開始新主機並詢問中斷或繼續（中斷不會停下已在執行的主機）；核心拒絕混合套件管理器的批次，執行時偵測到的套件管理器若與紀錄不同，該主機失敗而不執行。

## LUKSbox 加密儲存

使用 LUKSbox v0.6.1（固定 commit `69448f708f1328d672deb595e359579d630cb0b0`）的 core／format／VFS 函式庫；FIDO2 使用有修改紀錄的本機相容性副本，將 P-256 等依賴更新至新版。不掛載磁碟、不需要 WinFsp 或 TPM 整合。加密為 AES-256-GCM-SIV；密碼採 Argon2id（256 MiB、3 次、4 lanes）。這不是 LUKS2 磁碟格式。版本與移除 RSA 的原因見 [依賴更新與安全公告](dependency-updates.md)，設計與限制見 [LUKSbox 加密儲存設計](luksbox-design.md)。

- 第一次啟動即要求建立容器：將資料直接從記憶體寫入，再關閉並重新解鎖驗證。有舊版 `hosts.db` 時先保留，再詢問是否刪除；全新設定檔不會產生任何明文主機庫檔。
- 新解鎖密碼（建立與新增備援）至少 8 個字元，須含數字、字母、符號其中至少兩種，空白只計長度（`vault::passphrase_problem`）。既有金鑰槽照常解鎖。
- 建立後只讀寫 `hosts.lbx`；`hosts.lbx.enabled` 記錄已選擇加密模式。容器內保存 SQLite 資料庫映像 `/hosts.db`，只在記憶體中開啟，不寫出明文資料庫檔；舊容器內的 `/hosts.json` 會在下一次儲存時於同一次中繼資料提交轉成 `/hosts.db`。
- 解鎖後若容器內資料庫是舊結構版本，先詢問；同意才寫回新版本，取消則保持鎖定、檔案不變。鎖定、錯誤密碼或容器遺失時不會退回讀取明文主機庫。
- 密碼與 Passkey 合計最多 8 個槽。槽名稱存在加密容器內的主機資料庫。撤銷：核心禁止撤銷最後一個槽及不存在的槽；撤銷立即寫回目前容器，不刪除驗證器端憑證、不關閉已解鎖工作階段、不使舊備份失效。
- 明文副本刪除只處理該檔案（刪除 `hosts.db` 時一併刪除 `hosts.db-journal`），必須已成功解鎖，且不經資源回收筒；這不是安全抹除。
- `.lbx.header-bak`／`.lbx.meta-bak` 是上游的加密復原鏡像。
- 尚未提供原地改密碼、主金鑰輪替或 TPM。閒置自動鎖定由 UI 計時後送出 `vault_lock`，見[架構](architecture.md#介面與背景工作)。

### Passkey

Windows 使用 MISF 自身的 WebAuthn 請求介面，LUKSbox 繼續負責 PRF／容器金鑰包裝。每次註冊或驗證使用新的隨機 challenge 與合法 UTF-8 client JSON，不將固定 32-byte 零值當成 JSON。依 `WebAuthNGetApiVersionNumber` 選擇相容的 options 版本，保持必要的使用者驗證；較新 API 明確啟用 PRF。`0x80090027` 會顯示為原生參數錯誤，並附 API／options 版本。註冊後要求兩次驗證，取得相同的 PRF 結果後才保存 `Fido2HmacSecret` 槽。

憑證 ID 與公開 salt 儲存在 LUKSbox 槽內；PRF 結果參與包裝／解開容器主金鑰，不保存驗證器私鑰或 PIN。沿用上游 `luksbox.local` RP ID 與跨平台 salt 慣例，保留上游工具相容性。

Linux 使用系統 **libfido2** 與實體 CTAP2 安全金鑰；執行需對應的 libfido2 runtime（Ubuntu 通常為 `libfido2-1`）與 hidraw 存取權限。

實作來源：[LUKSbox FIDO2 說明](https://luksbox.penthertz.com/docs/keyslots/fido2)、[Microsoft WebAuthn API](https://learn.microsoft.com/en-us/windows/win32/api/webauthn/)。實體測試程序見 [Passkey 實體測試](passkey-testing.md)。

## 操作日誌

GUI 與 JSON CLI 都在資料目錄的 `logs/actions-YYYY-MM-DD.jsonl` 追加操作紀錄，依 **UTC 日期**分檔，每行一個 JSON。背景操作分別記錄開始與成功／失敗／阻擋；正常結束也有紀錄。日誌不進入加密容器。

允許欄位只有時間、程序 PID、固定動作代碼、結果、相關主機的顯示名稱與金鑰槽號；不保存 IP、埠、帳號、密碼、私鑰、指紋、Passkey 憑證 ID、PIN、檔案路徑、搜尋字串、表單值、遠端輸出或原始錯誤。若顯示名稱包含該主機已知的位址／憑證片段，會遮蔽並移除控制字元。背景操作在寫入開始紀錄失敗時不執行。日誌為明文且沒有防竄改保證，目前不自動清理。

工作階段 LOG（`app/src/session_log.rs`）是刻意完整的紀錄，只存在記憶體、關閉程式即消失，在「設定 > LOG」匯出成明文文字檔。每次遠端操作（批次、檢查、升級、測試連線、指紋、重新開機）先寫一段以 `********` 框起的標題，例如「使用者 進行批次 APT 升級（3 台）」；每台主機的結果是一個區塊，從主機名稱開始、到 `END OF <主機名稱>` 結束，內含主機 ID、帳號@位址:埠、主機指紋、系統、待更新／已升級套件、重啟狀態、錯誤與遠端原始輸出（核心只替換其中的密碼，並移除終端控制字元）。其餘請求與回應完整記錄。只有名為 `password`、`sudo_password`、`key_passphrase`、`passphrase`、`private_key`、`pin` 的欄位在任何層級一律遮蔽；回應中的 `output` 改記長度，避免與主機區塊重複。超過 16 MiB 時捨棄最舊的紀錄；匯出寫入 `log_export` 稽核紀錄。這份 LOG 與上述操作日誌分開，不受其欄位限制，所以只在使用者主動匯出時才寫到磁碟。

## 隔離測試目錄

GUI 與 JSON CLI 都支援 `--debug.dir`（也支援 `--debug.dir <目錄>` 或 `--debug.dir= <目錄>`）：

```powershell
.\misf.exe --debug.dir="C:\temp\misf-test"
cargo run --locked -p misf -- --debug.dir="C:\temp\misf-test"
.\scripts\run.ps1 --debug.dir="C:\temp\misf-test"
.\scripts\run-debug.ps1
```

`scripts/run-debug.ps1` 以 debug 模式從原始碼執行，預設使用專案內 git 忽略的 `.test-data/debug-profile`（不存在時自動建立）；`-Dir <目錄>` 改用其他目錄（相對路徑以專案根目錄為準），`-AllowPasskey` 加上 `--debug.allow-passkey`，其餘參數照樣傳給 MISF，例如 `.\scripts\run-debug.ps1 -Dir C:\temp\misf-test --help`。

```sh
./misf --debug.dir=/tmp/misf-test
```

指定後，主機庫、`ui-settings.json` 與 `logs/` 全部使用該目錄，優先於 `MISF_DATA_DIR`；不讀取或遷移預設使用者主機庫，指定失敗直接報錯，禁止回退正式資料，也禁止指定預設正式資料目錄。標題與介面持續顯示 DEBUG。

此模式只允許連線至明確的 loopback IP（`127.0.0.1`／`::1` 等），阻擋外部 SSH 和所有真實 Passkey 註冊／驗證；加密備份也只能匯出至測試目錄內。

實體測試可明確加上 **`--debug.allow-passkey`**，僅在同時提供 `--debug.dir` 時接受。這會允許在測試主機庫使用真實驗證器，可能於安全金鑰建立憑證；請使用測試金鑰。介面持續顯示已啟用硬體操作的 DEBUG 提示，日誌記錄 `debug_passkey_enabled`。

## 測試

### 分工

程式本體自己的行為由各 crate 的測試負責；SSH 連到真實主機時實際會遇到的狀況由 `sshtest/` 負責。兩者分開維護，不合併。

| 層級 | 位置 | 負責什麼 | 什麼時候跑 |
| --- | --- | --- | --- |
| 單元測試 | 各模組內的 `#[cfg(test)]` | 單一函式：命令字串、輸出解析、失敗判斷、驗證規則、資料轉換 | `cargo test --workspace`、CI |
| core 整合測試 | `core/tests/workflow.rs` | core 自己的流程：連線與驗證、指紋、sudo 提示的處理、命令順序、批次與中斷、儲存與主機庫、互動 shell。用 loopback 模擬 SSH 伺服器，回應是寫好的文字，所以能穩定做出拆包的提示、永不結束的命令這類情況 | `cargo test --workspace`、CI（Ubuntu、Windows），約 1 秒 |
| UI 測試 | `app/src/ui/tests.rs` | 介面狀態與畫面操作 | `cargo test --workspace`、CI |
| 真實主機狀況 | `sshtest/` | 真的 sshd、sudo 與套件管理器：升級半途失敗、斷線、套件腳本的輸出與提問、鎖、各發行版的實際輸出。斷言記錄 MISF 目前的行為，缺口以 GAP 標示 | 需要 Docker，`#[ignore]`，手動執行，不在 CI |

判斷新測試放哪裡：只要模擬伺服器的固定回應就能說清楚的，是程式本體的行為，放在前三層；要看真實主機或真實套件管理器怎麼反應的，放 `sshtest/`。`workflow.rs` 的模擬輸出不保證與真實輸出一致，真實格式以 `sshtest/` 為準。

每一項測試的名稱、所在檔案與驗證內容，依套件管理器整理在 [`docs/test/`](test/README.md)（[APT](test/apt-test.md)、[DNF](test/dnf-test.md)、[pacman](test/pacman-test.md)、[apk](test/apk-test.md)），總覽說明怎麼只跑其中一部分。

### 提交前的檢查

不需要 Docker，約 2 分鐘：

```powershell
cargo test --locked --workspace
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
```

### 執行所有測試

`cargo test --workspace` 會略過標為 `#[ignore]` 的測試；目前只有 `sshtest/` 的真實容器測試是這一類。要連它們一起跑，先啟動 Docker，再加上 `--include-ignored`（約 6 分鐘）：

```powershell
cargo test --locked --workspace -- --include-ignored
```

還有少數要等幾分鐘的測試（目前是每個套件管理器各一項「網路無聲中斷」，各約 4 分鐘，依序執行，合計約 15 分鐘），設了 `MISF_SSHTEST_SLOW=1` 才真的執行，否則直接通過並印出略過的說明。真正一項不漏：

```powershell
$env:MISF_SSHTEST_SLOW = '1'
cargo test --locked --workspace -- --include-ignored
Remove-Item Env:MISF_SSHTEST_SLOW
```

Linux／macOS 的 shell：`MISF_SSHTEST_SLOW=1 cargo test --locked --workspace -- --include-ignored`。

| 想跑什麼 | 指令 |
| --- | --- |
| 一般測試（不含容器） | `cargo test --locked --workspace` |
| 全部（含容器） | `cargo test --locked --workspace -- --include-ignored` |
| 只跑容器測試 | `cargo test --locked -p misf-sshtest -- --ignored` |
| 只跑某個套件管理器的容器測試 | `cargo test --locked -p misf-sshtest --test apt -- --ignored`（或 `--test dnf`、`--test pacman`、`--test apk`） |
| 只跑某個套件管理器在各層的測試 | 見各清單的「怎麼跑」：[APT](test/apt-test.md)、[DNF](test/dnf-test.md)、[pacman](test/pacman-test.md)、[apk](test/apk-test.md) |
| 只跑某一個 crate | `cargo test --locked -p misf-core`（或 `-p misf`） |
| 只跑名稱符合的測試 | 在指令最後加上名稱的一部分，例如 `cargo test --locked --workspace sudo` |

沒有啟動 Docker 時，容器測試會在建置映像那一步失敗，其餘測試不受影響。GitHub Actions 目前只跑一般測試。

UI 測試在 `app/src/ui/tests.rs`：狀態邏輯測試，加上以 `i-slint-backend-testing` 送出實際指標與鍵盤事件的畫面測試（需要 debug 建置保留元件名稱，`app/build.rs` 已設定）。這個測試後端由整個程序共用，所以畫面測試集中在同一個測試函式 `pages_respond_to_clicks`。

Rust 整合測試在 loopback 啟動測試 SSH 伺服器，驗證密碼／私鑰、指紋、PTY、sudo、系統偵測、APT、DNF、pacman 與 apk 的檢查／升級、套件管理器不符與混合批次阻擋，以及互動 shell（回顯、視窗大小、結束、輸出流量控制），不接觸真實遠端主機。

套件管理器的故障情境（升級半途失敗、斷線、不正常的輸出、套件腳本跳出畫面或等待回答、鎖被佔用）另有 `sshtest/`，每個套件管理器一個資料夾（映像、測試與說明各自獨立），共用框架在 `sshtest/src/`。目前有 APT（`sshtest/apt/`，Debian／Ubuntu）、DNF（`sshtest/dnf/`，Rocky Linux／AlmaLinux 9）、pacman（`sshtest/pacman/`，Arch Linux）與 apk（`sshtest/apk/`，Alpine 3.24）：每個測試啟動一個真的容器（sshd、sudo、套件管理器、本機套件庫），由 core 經 SSH 檢查與升級。需要 Docker，測試標為 `#[ignore]`，`cargo test --workspace` 只編譯不執行：

```powershell
cargo test -p misf-sshtest -- --ignored
```

做法、環境變數、接到 CI 與新增套件管理器的方式見 [`sshtest/README.md`](../../sshtest/README.md)；各套件管理器的測試項目與測試發現的缺口（斷言記錄的是目前行為）見各資料夾的 `README.md`（[APT](../../sshtest/apt/README.md)、[DNF](../../sshtest/dnf/README.md)、[pacman](../../sshtest/pacman/README.md)、[apk](../../sshtest/apk/README.md)）；pacman 與 apk 的說明另有「特殊行為」一節。目前沒有接進 GitHub Actions。

LUKSbox 測試使用暫存資料，涵蓋未建立容器時拒絕主機操作且不寫出明文檔、新密碼長度與字元種類規則、明文保留、確認刪除與路徑限制、鎖定後拒絕操作、錯誤密碼、多 keyslot、重新啟動、加密備份、縮短資料、密文損壞及並行開啟阻擋。Passkey 核心流程由模擬驗證器測試，未代替實體 USB 安全金鑰驗證。

## 畫面擷取

開發用畫面擷取可使用 `cargo build -p misf --features capture`，以 `MISF_SCREENSHOT_TO` 指定 PNG 路徑，並以 `--debug.dir` 指定測試資料。`MISF_OPEN_EDITOR=1`／`MISF_OPEN_SETTINGS=1`／`MISF_OPEN_PASSKEY=1`／`MISF_OPEN_BATCH=1`／`MISF_OPEN_KEYS=1` 可預先開啟對應畫面，`MISF_OPEN_MENU=1`（需同時 `MISF_FIXTURE=1`）開啟進階選單與其上的右鍵複製選單，`=more` 開啟「其他操作」選單，`=keys`（搭配 `MISF_OPEN_TERMINAL=shell`）開啟終端機扳手的傳送按鍵選單；`MISF_OPEN_APT_LOCK=1`／`confirm`（需同時 `MISF_FIXTURE=1`）以一次實際卡在 systemd 工作的程序樹開啟套件鎖診斷，或其第一個處理方式的確認步驟；`=add` 開啟側欄 + 的新增主機／分類選單；`MISF_OPEN_SEARCH=1` 展開套件表格的篩選框；`MISF_OPEN_REBOOT=1`／`final`（需同時 `MISF_FIXTURE=1`）開啟重新開機確認的第一步或最後確認；`MISF_OPEN_PACKAGES=1`（需同時 `MISF_FIXTURE=1`）開啟「套件明細」工具視窗；`MISF_OPEN_KEPT_BACK=1`（需同時 `MISF_FIXTURE=1`）以三台範例主機開啟 dist-upgrade 報告，`=details` 另開「詳細情況」視窗並截取該視窗；`MISF_OPEN_HISTORY=1`（需同時 `MISF_FIXTURE=1`）加入幾筆範例結果並開啟過往操作工具視窗；`MISF_OPEN_TERMINAL=1`（需同時 `MISF_FIXTURE=1`）在終端機面板放入一輪批次升級的範例輸出，`MISF_OPEN_TERMINAL=shell` 則放入一個顯示類似 nano 畫面的互動 shell 分頁，再加 `MISF_OPEN_SELECTION=1` 會在其中選取一段跨兩行的文字；旗標只有明確設為 `1` 才啟用；`MISF_OPEN_SETTINGS=about`／`preferences`／`security`／`batch` 直接開啟「關於」或「偏好設定」下的「外觀與主機清單」／「安全性」／「批次作業」頁（設定是獨立視窗，此時截取設定視窗）。`MISF_FIXTURE=1` 以幾台假主機取代主機庫內容，方便截取主機頁與批次頁。debug 模式的 Passkey 按鈕停用，擷取不操作硬體。正式 release 預設不啟用擷取功能。

畫面以 Slint 的 Skia 繪圖引擎繪製（文字比 femtovg 清楚）。建置時 `skia-bindings` 會從 rust-skia 的 GitHub 發行頁下載預先編譯的 Skia，第一次建置需要網路；Skia 授權全文在 `licenses/Skia/LICENSE`。

`.daybrake/` 保存 DayBrake 儲存安全測試的任務書、報告與已知安全問題（`.daybrake/Know.md`）。`.daybrake` 不是 daybreak 拼錯，是故意的。
