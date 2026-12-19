# MISF Management Terminal 架構

> 最後修改：2026-12-19 ｜ 基於 commit：`8f5d6d6`

[English](../architecture.md) | 繁體中文

> [!WARNING]
> **本專案仍處於開發階段，請勿用於正式環境。** 相關安全保護機制尚未完善。
>
> 目前只有 **APT**（Debian／Ubuntu）在真實主機上測試過。DNF、pacman、apk 等其他功能只通過 loopback 模擬伺服器的自動測試，不保證可用或安全。

本文件描述目前的實作；每個 `.rs` 檔案的職責見 [原始碼檔案說明](PROJECT-DEV-ARCH.md)。建置、慣例與測試指令見 [開發說明](PROJECT-DEV.md)，加密容器的取捨見 [LUKSbox 加密儲存設計](luksbox-design.md)。

## 目標

讓使用者在 MISF 內就能處理大多數更新作業，不需要另外開 shell：

- **常見作業用固定命令**：系統偵測、檢查更新、升級、APT dist-upgrade、重啟提示與重新開機，都是寫死在程式裡的命令，執行前在確認視窗顯示實際命令與風險，結果存進主機庫，可單台或批次執行。
- **看得到遠端在做什麼**：這些作業的命令與輸出即時顯示在底部的終端機面板，每台主機一個分頁，密碼先遮蔽。
- **其餘情況用內建的互動 shell**：固定命令處理不了的情況（例如 dpkg 中斷後要 `dpkg --configure -a`、要用 `nano` 改設定檔、看服務狀態），在終端機對單一主機開互動 shell，沿用 MISF 已保存的主機指紋與憑證，不必另外開 SSH 用戶端或終端機程式。

MISF 不打算取代通用的設定管理工具：不支援排程、滾動升級或 Ansible，見[測試與限制](#測試與限制)。

## 概觀

單一桌面執行檔：Slint（fluent 樣式、winit 視窗、Skia 繪製）顯示原生視窗，直接呼叫同一程序內的 Rust 核心。沒有管理伺服器、HTTP 服務、TOKEN 或遠端資料庫。SSH 使用內建的 russh，不執行系統 `ssh`，也不讀取本機 SSH config、known_hosts、agent 或系統私鑰。

```mermaid
flowchart LR
    UI[Slint UI<br/>app/] -->|工作佇列| Worker[背景執行緒 + Tokio]
    CLI[JSON CLI<br/>core/src/main.rs] --> Session
    Worker --> Session[Session<br/>稽核與 debug 政策]
    Session --> Storage[StorageSession<br/>LUKSbox 容器]
    Storage --> DB[(hosts.lbx 內的<br/>SQLite 映像)]
    Session -->|russh| Host[Linux 目標主機]
```

## 程式結構

| 位置 | 職責 |
| --- | --- |
| `app/ui/*.slint` | 畫面宣告：主視窗外框、側欄、主機頁、結果分頁、批次表格、設定視窗與各對話框；每頁以一個 Slint global 接收資料與送出操作 |
| `app/src/ui/` | 視窗狀態 `App` 與各頁模組：把狀態填入對應的 Slint global，並處理該頁的操作 |
| `app/src/session_log.rs` | 只存在記憶體的工作階段 LOG，可在設定中匯出 |
| `app/src/worker.rs` | 把請求交給背景執行緒與 Tokio runtime，回傳進度與結果；批次中轉送每台結果與失敗詢問 |
| `app/src/preferences.rs` | 未加密的 `ui-settings.json`（語言、外觀、介面字型、清單與批次表格偏好、自動鎖定分鐘數） |
| `app/src/i18n.rs`、`app/locales/` | 內嵌的 zh-tw／en-us 語系，以穩定 key 與命名參數取字 |
| `app/src/theme.rs` | 淺色／深色／跟隨系統的外觀選項（配色在 `app/ui/theme.slint`） |
| `app/src/ui/terminal.rs`、`app/src/ui/remote_shell.rs` | 底部終端機面板：操作輸出分頁、互動 shell 分頁與其終端機模擬（`vt100`） |
| `core/src/lib.rs` | 主機請求的分派（下表） |
| `core/src/batch.rs` | 批次作業：並行、逐台儲存與回報、失敗時暫停詢問 |
| `core/src/reboot.rs` | 重新開機：固定命令 `shutdown -r +1`，只限 APT 主機 |
| `core/src/session.rs` | GUI 與 CLI 共用的入口：寫稽核日誌、套用 debug 限制，再交給 StorageSession |
| `core/src/vault.rs` | `StorageSession`：容器建立、解鎖、金鑰槽、備份、舊版明文轉入與刪除 |
| `core/src/passkey.rs`、`core/src/windows_passkey.rs` | FIDO2／Windows WebAuthn 解鎖 |
| `core/src/store.rs`、`core/src/sqlite.rs`、`core/src/db_upgrade/` | 資料模型的讀寫、SQLite 強化與結構遷移 |
| `core/src/ssh.rs`、`core/src/transcript.rs` | SSH 傳輸：主機指紋、認證、執行單一命令（含 sudo 提示）、測試連線；輸出清理與 `heading` 區段標題框 |
| `core/src/console.rs` | 即時遠端輸出：把執行中命令的輸出切成行、遮蔽密碼後交給終端機面板 |
| `core/src/cancel.rs` | 使用者中斷進行中的遠端操作：UI 與 worker 共用的 `Cancel` 訊號 |
| `core/src/shell.rs` | 互動 shell：開 PTY 與 login shell，在背景雙向搬運位元組，含流量控制 |
| `core/src/package_manager/` | 套件管理：`mod.rs`（`Manager` 與分派）、`detect.rs`（系統偵測）、`operation.rs`（檢查／升級／dist-upgrade 流程）、`apt.rs`、`dnf.rs`、`pacman.rs`、`apk.rs`（各自的固定命令、失敗判斷與解析）、`rpm.rs`（DNF 的清單解析） |
| `core/src/model.rs` | `Host`、`SshKey`、`HostGroup`、`CheckResult`、`UpgradePlan`、`RestartStatus`、`ConnectionTest` |
| `core/src/audit.rs`、`core/src/runtime.rs` | 操作日誌；資料目錄與 `--debug.*` 參數 |

## 請求協定

UI 與 CLI 都送出 `{"action": …}` JSON 給 `Session::handle`。CLI 從 stdin 讀一個請求或請求陣列（上限 8 MiB，以 zeroize 緩衝），依序執行，輸出 `progress`／`result`／`error` 行；容器解鎖狀態只存在該程序內，密碼不放命令列。

- **儲存**：`storage_status`、`vault_create`、`vault_unlock`、`vault_unlock_passkey`、`vault_lock`、`vault_upgrade`、`vault_upgrade_cancel`、`vault_add_key`、`vault_add_passkey`、`vault_rename_key`、`vault_revoke_key`、`vault_backup`、`vault_delete_plaintext`。
- **主機資料**（需已解鎖）：`list`、`save`、`delete`、`convert_storage`、`key_add`、`key_delete`、`group_add`、`group_rename`、`group_collapse`、`group_delete`、`arrange`。
- **遠端**：`probe`、`trust`、`test`、`check`、`upgrade`、`dist_upgrade`、`batch`、`reboot`、`shell_open`（只有 GUI 使用；shell 開啟後的按鍵與輸出不經請求協定，見[終端機與互動 shell](#終端機與互動-shell)）。

## 主機、金鑰與分類

主機保存名稱、位址、埠、帳號、備註、認證方式與 sudo 密碼。認證為密碼，或 OpenSSH／PEM 私鑰加私鑰密語；只支援 Ed25519 與 ECDSA（nistp256／384／521），RSA 在匯入與連線時拒絕（原因見[依賴更新](dependency-updates.md#不支援-rsa)）。私鑰可存成共用金鑰（`ssh_keys`），主機以 `key_id` 引用，連線時由核心填入；UI 只收到名稱、演算法與指紋。仍被引用的金鑰不能刪除。

側欄分類由 `group_*` 動作管理；刪除分類只把主機改回未分類。拖曳後 UI 先即時顯示，再送出 `arrange`，帶齊全部分類 ID 與每台主機的 `{id, group_id}` 順序；兩份清單必須與主機庫完全一致，否則整筆拒絕並重新載入。

`save` 一律沿用伺服器端的偵測結果、信任指紋、檢查結果與連線資訊；位址或埠變更時清除這些資料。

## SSH 連線

- **主機指紋**：`probe` 只取 SHA-256 指紋，`trust` 由使用者確認後保存。未確認前不送出帳密；指紋不同立即中止，不嘗試認證。
- **錯誤**：沒有共同主機金鑰演算法時（例如只提供 RSA 主機金鑰），顯示需啟用 Ed25519／ECDSA 的說明。錯誤訊息經 `Host::redact` 遮蔽已知密碼與位址片段。
- **連線資訊**：`test` 每次產生一筆 `ConnectionTest`（成功、失敗都存，每台只留最後一次），來源為 `check_server_key`、`client::Handler::kex_done` 與認證結果：伺服器版本（移除控制字元、最多 255 字）、金鑰交換、主機金鑰演算法與指紋、加密演算法、雙向 MAC（AEAD 為 `none`）、是否啟用嚴格金鑰交換、登入方式與用戶端公鑰演算法／指紋，以及核心、發行版與可用套件管理器。不含密碼、私鑰或遠端輸出。UI 在結果卡片的「連線資訊」分頁顯示，失敗時重新載入清單以顯示部分結果。
- **sudo**：一般帳號以 `sudo -S -p '__MISF_SUDO_PROMPT__'` 執行，輸出出現這個提示字串時才把密碼經 channel stdin 送出，每個 channel 最多送一次，第二次出現即中止。只有命令本身帶有這個提示字串（也就是經過 sudo）時才會回應，root 的命令不帶 sudo，輸出中出現提示字串也不送密碼、不中止，root 也不傳入密碼。免密碼 sudo 的帳號無法用這個方式區分，使用指南建議改用私鑰登入並把 sudo 密碼欄留空。PTY 預設開啟。連線每 30 秒送 keepalive。

## 系統偵測與套件管理

每個套件管理器一個檔案，命令一律是 `&'static str` 常數，不把主機紀錄中的任何值插入命令；確認視窗顯示的就是實際執行的字串。`Manager` 以 `match` 分派，新增套件管理器時編譯器會要求補齊每個操作。測試確認 root 命令不含 sudo、一般帳號的命令都使用相同的 `sudo -S -p` 提示標記。

每次測試、檢查或升級先以 `sh -c` 執行 `uname -s`／`uname -r`、讀取 `/etc/os-release` 的 NAME／VERSION_ID（例如「Debian 13」「Ubuntu 26.04」），並列出可用的 apt、dnf、pacman 與 apk。只接受 Linux，依 APT → DNF → pacman → apk 選擇；沒有其中任何一種（例如只有 yum）時只支援連線測試。舊版存下的 BSD、YUM、pkg 設定在讀取主機庫時（`Host::forget_unsupported`）改回 Linux 與自動偵測，不另做資料庫升級，下次儲存時寫回。使用者可在主機上指定套件管理器（`manager_choice`），但它必須確實存在。主機已有偵測紀錄時，執行時偵測結果不同即失敗，不執行套件命令，因為確認視窗顯示的是紀錄中的命令。

| 管理器 | 檢查 | 升級 | 實機測試 |
| --- | --- | --- | --- |
| APT | `apt-get -q=1 update`，再以英文 locale 列出待更新套件；有待更新套件時以唯讀的 `apt-get -s -q=1 upgrade` 找出 phasing 延後的套件；模擬中有被保留的套件時，再以唯讀的 dist-upgrade 模擬確認哪些只是被分階段推送連帶保留，一併算成延後（方法見下方 kept back 一節） | `apt-get -y upgrade`（`DEBIAN_FRONTEND=noninteractive`、`NEEDRESTART_MODE=l`、`--force-confdef --force-confold`）；另有使用者明確選擇的 `dist-upgrade`（相同參數） | upgrade 已測試；dist-upgrade 未實機測試 |
| DNF | `makecache`，再 `check-update -C` 並輸出 `rpm -qa` 版本；退出碼 0／100 為成功 | `-y upgrade` | 未測試 |
| pacman | `checkupdates`（pacman-contrib，需 fakeroot）在 `/tmp/checkup-db-<UID>` 同步私有資料庫，再 `checkupdates --nosync`；退出碼 0／2 為成功；不經 sudo，不動系統資料庫 | `pacman -Syu --noconfirm --noprogressbar` | 未測試 |
| apk | `apk update`，再 `apk list --upgradable`（不經 sudo） | `apk upgrade --no-progress` | 未測試 |

- 索引更新失敗不讀套件清單，也不開始升級。APT 輸出含 `E:`、DNF 含 `Error:`／`Failed to download metadata`／`Ignoring repositories`、pacman 含 `==> ERROR:`（失敗時另提示需要 pacman-contrib 與 fakeroot）、apk 含 `ERROR:` 或打不開／抓不到／略過索引的 `WARNING:`（apk 此時仍以 0 結束），或非零退出碼，即為失敗。升級輸出中各管理器自己的錯誤行（APT `E:`、DNF `Error:`、pacman `error:`、apk `ERROR:`）即使退出碼為 0 也視為失敗，並提示遠端可能已部分升級。索引更新上限 5 分鐘；升級沒有時間上限，10 分鐘沒有新輸出時提醒並（APT）唯讀讀取主機狀況。APT 執行前以 `apt_lock::SNAPSHOT` 確認沒有 apt／dpkg 在執行、也沒有設定到一半的套件。
- 升級前後各讀一次待更新清單：`CheckResult.upgraded` 為升級後消失的套件，`packages` 為剩餘套件，`operation` 為 `check`／`upgrade`／`dist_upgrade`。APT 的 phasing 延後套件在載入時從保存的輸出解析（升級或檢查的模擬皆可），kept back 套件與 dist-upgrade 計畫只從升級類結果解析，皆不另存欄位。
- 輸出統一換行、移除 ANSI 與終端控制字串後保存，UI 以可選取的等寬文字顯示。每個步驟以 `transcript::heading` 產生的星號框標題分段（更新套件索引、待更新套件、APT upgrade、dist-upgrade 模擬、重新啟動狀態），框寬依標題的顯示寬度（中文算兩格）。每台主機只保存最近一次檢查或升級。

### Kept back 與 dist-upgrade（只限 APT）

- `apt-get upgrade` 不安裝新套件也不移除套件，所以需要新套件的更新（例如核心的 `linux-generic` 需要新的 `linux-image-*`）會被列在「The following packages have been kept back:」，退出碼仍為 0。MISF 解析這份清單存入 `CheckResult.kept_back`（扣除 phasing 延後的套件）。
- 有 kept back 時，接著執行唯讀的 `apt::SIMULATE`（`apt-get -s dist-upgrade`，不取鎖、不需 sudo、不變更系統），解析 `Inst`／`Remv` 行為 `UpgradePlan`：新安裝、升級（舊→新版本）與移除。模擬失敗只讓 `plan` 為空。
- 依賴分階段延後套件新版本的套件，APT 會列為 kept back 而不是延後，`apt-get -s dist-upgrade` 也一樣（2026-11-18 在 Ubuntu 26.04 實機確認：16 個 Plasma 套件在兩種模擬中都是 kept back）。所以 `SIMULATE` 仍不會升級某些被保留的套件時，再跑唯讀的 `apt::SIMULATE_PHASED`（`-o APT::Get::Always-Include-Phased-Updates=true`，假設所有分階段更新都已推送到這台主機）：它會升級、`SIMULATE` 不會的套件（`apt::phasing_freed`）只是在等推送，改記在 `phased`，不算 kept back；全部如此時沒有 `plan`，也不會彈出報告。檢查時的升級模擬有被保留的套件時也做同樣的確認。`SIMULATE_PHASED` 只在需要時執行，不列在確認視窗的命令清單中。
- 從保存的執行輸出讀回結果時套用同樣的規則（`apt::phased_in_transcript`，依 `transcript::section` 分開兩次模擬；`plan` 只從 `SIMULATE` 那一段解析）。
- 升級（`operation: "upgrade"`）結束時（單台，或整個批次結束後），UI 彈出報告：每台需要 dist-upgrade 的主機一個勾選框與一行模擬摘要；模擬沒有變動（`plan` 為空）的主機預設不勾選。報告本身就是 dist-upgrade 的確認（顯示風險與「我了解」勾選），只能以「執行」或「取消」關閉；勾選一台時以單台、多台時以批次執行。「詳細情況」開啟獨立視窗（`KeptBackWindow`），列出被保留的套件、模擬的每個變動、從保存的執行輸出取出的 `apt::SIMULATION_TITLE` 段落，以及 dist-upgrade 的命令。dist-upgrade 的結果不再彈出報告；仍有 kept back 時只在狀態列列出主機。
- `dist_upgrade` 請求（單台與批次 `operation: "dist_upgrade"`）只有 APT 有命令，其他套件管理器在任何套件命令前就失敗。確認視窗列出實際命令、較強的風險說明，以及各主機上次模擬的新裝／升級／移除數量與將移除的套件。稽核動作為 `dist_upgrade`、`batch_dist_upgrade`。

### 重啟提示與重新開機（只限 APT）

- **不解析升級輸出**：needrestart 在升級時印出的文字是給人看的，格式會隨版本與設定改變，也只在 MISF 升級時才出現。改為在檢查或升級成功讀完清單後，另外執行固定、唯讀的 `apt::STATUS`：讀 `/var/run/reboot-required`（與 `.pkgs`），再以 `needrestart -r l -b`（只列出、機器可讀格式）取得目前／預期核心（`KSTA` ≥ 2 視為需要重新開機）、需要重啟的服務、容器與使用者工作階段。沒有 needrestart 時只回報 reboot-required，服務清單標示為未知而不是「沒有」。
- **與 update／upgrade 相同的 sudo 機制**：root 直接執行 `apt::STATUS`；一般帳號執行 `apt::SUDO_STATUS`，整段 `sh -c` 放在 `sudo -S -p` 裡跑，sudo 密碼同樣經 channel stdin 傳送。needrestart 以 root 身分掃描所有行程，主機需保持更新（舊版有 CVE-2024-48990 等本機提權漏洞）。這條命令列在確認視窗的命令清單中。
- **不影響主結果**：讀取失敗或逾時（2 分鐘）只讓 `CheckResult.restart` 為空，檢查／升級仍算成功；原始輸出附在執行輸出的「重新啟動狀態」段落。
- **永不自動重啟服務**：升級命令固定帶 `NEEDRESTART_MODE=l`，MISF 不提供重啟個別服務的功能（那需要把服務名稱組進命令）。UI 只顯示需要重啟的項目：主機頁的警示列、結果卡片的「重啟提示」分頁與批次表格的「重啟提示」欄。
- **重新開機**：`{"action":"reboot","id":…}` 只接受已偵測為 APT 的主機，執行固定命令 `shutdown -r +1`（root 直接執行，一般帳號經 `sudo -S`），1 分鐘後才重開，主機上可用 `shutdown -c` 取消，SSH 命令也能正常結束。UI 需兩次確認：第一個視窗列出命令與風險並要求勾選，第二個視窗再問一次主機名稱與位址。稽核記錄 `reboot`、`reboot_prompt`、`reboot_cancel`；debug 模式只允許 loopback 主機。

## 批次作業

`{"action":"batch","operation":"check"|"upgrade"|"dist_upgrade","ids":[…],"parallel":n}` 去除重複 ID 後讀取主機快照，最多 256 台，以 Tokio JoinSet 同時執行 `parallel` 台（1–32，省略時 8；超出範圍整批拒絕）。任何 ID 不存在、套件管理器未偵測或彼此不同時整批拒絕。

每台主機一完成就寫回主機庫，再透過 `batch::Observer::finished` 回報；中途關閉程式也保留已完成的主機。某台結果不是 `success`（含工作異常結束，記為失敗）時呼叫 `Observer::failed`，在得到 `Decision` 之前不開始新主機，但已在執行的主機繼續跑完並照常儲存與回報；等待期間的其他失敗排隊依序詢問。`Abort` 後不再開始任何主機，已在執行的不會中途停止（可能正在安裝套件），回應的 `skipped` 列出未執行的主機 ID，稽核日誌記為 `cancelled`。某台結果無法儲存時同樣停止開始新主機，等執行中的跑完後回傳錯誤。

GUI 的 worker 把 `finished` 轉成即時更新表格列、把 `failed` 轉成無法略過的視窗（「中斷批次作業」／「繼續其他主機」）；視窗關閉或程式結束時視為中斷。CLI 與 `dispatch` 使用 `batch::Unattended`：不回報、遇到失敗一律繼續。UI 依套件管理器分組，只能勾選同一組中已確認指紋的主機；升級前顯示主機清單、實際命令與風險，並要求勾選確認。

## 終端機與互動 shell

### 操作輸出

檢查、升級、dist-upgrade 與重新開機執行時，`ssh::execute` 把每段輸出交給 `console::Echo`：

- `Lines` 收到行尾（`\n`，或進度列用的 `\r`；跨兩段的 `\r\n` 只算一次）才送出整行，所以 ANSI 序列、UTF-8 字元與密碼不會被切開。
- 送出前移除終端控制字元，並把該主機的密碼、sudo 密碼、私鑰密語與私鑰各行換成「[已隱藏]」。
- 單行上限 8 KiB（`LINE_LIMIT`）：超過時只顯示開頭並標示截斷，其餘丟棄到下一個行尾；截斷點附近的密碼片段一定一起丟掉。存進主機庫的完整輸出不受影響。
- sudo 提示以 `ssh::count_prompts` 增量計數，不重複掃描整個輸出緩衝區。

UI 每台主機一個分頁，最多保留約 10,000 行；終端機只保存在記憶體，鎖定時清除。

### 互動 shell

- **開啟**：`shell_open` 與其他遠端操作走相同的指紋核對、認證與 debug 限制，開 `xterm-256color` PTY 與 login shell，等到伺服器回覆兩個請求都成功才算開啟。開啟不另外確認。
- **輸入與輸出**：開啟後的按鍵、貼上、視窗大小與關閉經 `shell::Shells` 直接送進 shell，不經請求佇列；遠端輸出以 `Event::ShellOutput` 交給 UI，由 `vt100` 模擬畫面。MISF 不記錄輸入與輸出，稽核只記 `shell_open`、`shell_close`。
- **與固定命令的關係**：檢查、升級等操作執行中，shell 暫停輸入，避免與 MISF 的命令同時改動主機。在 shell 中的操作不會更新主機庫裡的結果，需要重新檢查。
- **流量控制**：每個 shell 未畫出的輸出超過 1 MiB（`WINDOW`）時 core 停止讀取 channel，讓 SSH 視窗擋住遠端；UI 每輪最多處理固定數量的事件，其餘以計時器接續。關閉要求可以中斷卡住的寫入。
- **結束**：遠端結束、使用者關閉分頁、鎖定（含自動鎖定）、關閉程式（先詢問）都會結束 shell。終端機模擬器解析或繪製出錯時，只讓該 shell 失敗並關閉遠端連線。
- **限制**：不支援中文輸入法與滑鼠選取；終端機內容不先 zeroize（`vt100` 的內部資料無法逐格抹除，與過往操作一致）。

## 本機儲存

資料目錄預設為使用者目錄的 `.misf-management/`，可用 `MISF_DATA_DIR` 或 `--debug.dir` 改變：

| 檔案 | 內容 | 加密 |
| --- | --- | --- |
| `hosts.lbx`（另有 `.header-bak`／`.meta-bak` 復原鏡像） | 主機庫 | 是 |
| `hosts.lbx.enabled` | 已建立容器的標記，不含資料 | 否 |
| `ui-settings.json` | 語言、外觀、字型、視窗與清單偏好，不含憑證 | 否 |
| `logs/actions-YYYY-MM-DD.jsonl` | 操作日誌 | 否 |

### StorageSession

主機庫一律為 LUKSbox 容器，沒有未加密模式。沒有 `hosts.lbx`／`hosts.lbx.enabled` 時狀態為未建立且鎖定，除儲存動作外一律拒絕；鎖定、錯誤密碼、容器損壞或遺失時也不會改讀明文。解鎖狀態與金鑰保存在背景 worker 的 `StorageSession`，不在每次請求重建。

- **建立**：`vault_create` 先檢查新密碼（至少 8 字元，含數字、字母、符號其中兩種，空白只計長度；`vault::passphrase_problem`，GUI 與核心各檢查一次）。資料直接從記憶體寫入暫存容器，關閉後以密碼重新解鎖並比對，通過才放到正式路徑。
- **舊版明文轉入**：同目錄有舊版 `hosts.db`（或更早的 `hosts.json`）時，以 `hosts.lock` 跨程序互斥讀出後轉入容器，原檔保留。全新設定檔不寫出任何明文檔。
- **刪除明文副本**：GUI 啟動與解鎖後若發現上述檔案，顯示完整路徑並詢問。`vault_delete_plaintext` 要求已解鎖、明確確認及完全相同的絕對路徑，先驗證容器、取得明文資料鎖，拒絕非一般檔案、symlink 與 Windows reparse point，只刪除該檔（`hosts.db` 連同 `-journal`）。這不是安全抹除。
- **儲存**：每次在記憶體建立全新 SQLite 資料庫並序列化（不殘留已刪除的列），寫入新 VFS inode 後 rename，於單一中繼資料提交取代 `/hosts.db`。容器內若仍是舊格式 `/hosts.json`，讀取時轉換，下一次儲存（或 `convert_storage`）在同一提交中換成 `/hosts.db`。

### SQLite

使用 rusqlite 的 bundled SQLite（靜態連結，未編入 load_extension）。容器內映像以 `sqlite3_deserialize` 在記憶體開啟；讀取舊版明文 `hosts.db` 時套用相同檢查：

1. 開檔前拒絕 WAL：旁邊有 `-wal`／`-shm`，或檔頭讀寫格式不是 rollback journal，就不交給 SQLite。
2. 強化連線：DEFENSIVE、關閉 trusted_schema、停用 trigger／view、ATTACH 上限 0、secure_delete、temp_store=MEMORY、mmap_size=0、cell_size_check。
3. `quick_check`，核對 `application_id`（`0x4D495346`，"MISF"）與 `user_version`，再把 `sqlite_schema` 與同版本遷移在記憶體重建的參考結構逐列比對；多出的 trigger、view、index 或改過的欄位定義都拒絕。

所有 SQL 為固定語句與綁定參數。資料表（皆為 STRICT，清單以 `position` 保留順序）：

| 資料表 | 內容 |
| --- | --- |
| `hosts` | 主機欄位，含 `manager_choice`、`key_id`、`group_id`（空字串表示自動偵測／主機自帶私鑰／未分類） |
| `check_results`、`packages` | 每台主機最近一次檢查或升級，及其套件清單 |
| `ssh_keys` | 共用 SSH 金鑰 |
| `host_groups` | 側欄分類名稱、順序與收合狀態 |
| `key_slots` | LUKSbox 金鑰槽名稱 |
| `connection_tests` | 每台主機最後一次測試連線（`package_managers` 以逗號分隔），隨主機刪除 |
| `restart_status`、`restart_items` | 最近一次檢查或升級讀到的重啟狀態；`restart_items.kind` 為 `package`／`service`／`container`／`session`，隨檢查結果刪除 |

目前結構版本為 v6。遷移每一步一個檔案（`core/src/db_upgrade/vN_vM.rs`），`MIGRATIONS[n]` 把 vN 升到 vN+1，依序串接；新增版本只追加檔案，已發布的步驟不得修改。版本較新時拒絕開啟，不降級寫入。明文 `hosts.db` 遷移前先複製為 `hosts.v<N>.bak.db`，再於單一交易執行。容器內資料庫較舊時主機庫維持鎖定（`pending_upgrade`）並詢問：`vault_upgrade` 寫回目前版本，`vault_upgrade_cancel` 關閉容器、檔案不變。

### LUKSbox 容器與 Passkey

使用 LUKSbox v0.6.1 固定 commit 的 core／format／VFS（AES-256-GCM-SIV、Argon2id 256 MiB／t=3／p=4），以函式庫直接讀寫，不掛載磁碟。密碼與 Passkey 合計最多 8 個金鑰槽，可命名、撤銷（不能撤銷最後一槽）與匯出加密備份；備份經現有 Container handle 複製密文，不覆寫既有檔案。

Passkey 只使用 `Fido2HmacSecret` 包裝槽。Windows 透過 `windows_passkey.rs` 呼叫 webauthn.dll，attachment 固定為 cross-platform，只接受外接安全金鑰、不提供 Windows Hello 等平台驗證器（一般權限的程式無法直接以 HID 存取 FIDO 裝置，因此 Windows 仍須經 webauthn.dll），每次使用新的 32-byte challenge 與合法 client JSON，依 API 版本選擇 options 並保持 UV Required；Linux 透過 libfido2 與當次 PIN 操作 CTAP2 裝置。註冊後兩次讀取 PRF 一致才寫入 header；credential ID 與 salt 隨槽保存，PIN 與 PRF 不落地，PRF 放入 zeroizing 容器。

## 操作日誌與 debug 模式

`core/src/audit.rs` 只接受固定的動作／結果列舉、可選的主機顯示名稱與槽號，不接受原始請求或錯誤字串；以程序內互斥與跨程序檔案鎖追加 UTC 每日 JSONL 並同步磁碟。開始紀錄寫入失敗時不執行操作；結果無法記錄時明確告知狀態可能已改變。日誌沒有防竄改或自動清理。

工作階段 LOG（`app/src/session_log.rs`）是刻意完整的紀錄，只存在記憶體、關閉程式即消失，在「設定 > LOG」匯出成明文文字檔。每次遠端操作（批次、檢查、升級、測試連線、指紋、重新開機）先寫一段以 `********` 框起的標題，例如「使用者 進行批次 APT 升級（3 台）」；每台主機的結果是一個區塊，從主機名稱開始、到 `END OF <主機名稱>` 結束，內含主機 ID、帳號@位址:埠、主機指紋、系統、待更新／已升級套件、重啟狀態、錯誤與遠端原始輸出（核心只替換其中的密碼，並移除終端控制字元）。其餘請求與回應完整記錄。只有名為 `password`、`sudo_password`、`key_passphrase`、`passphrase`、`private_key`、`pin` 的欄位在任何層級一律遮蔽；回應中的 `output` 改記長度，避免與主機區塊重複。超過 16 MiB 時捨棄最舊的紀錄；匯出寫入 `log_export` 稽核紀錄。

`RuntimePaths` 在啟動時解析 `--debug.dir`，以明確路徑注入偏好、日誌與 worker，不修改程序環境，失敗不回退正式資料。debug 模式只允許 loopback IP 的 SSH、禁止真實 Passkey 操作、備份限於測試目錄，UI 持續顯示 DEBUG。`--debug.allow-passkey` 須與 `--debug.dir` 同時使用，才開放實體驗證器，SSH 與備份限制不變。

## 中斷操作

`check`、`upgrade`、`dist_upgrade`、`batch`、`test`（`cancel::CANCELLABLE`）可以由使用者中斷；`reboot` 不行，命令一送出重新開機就已排定。

- **訊號**：`cancel::Cancel` 是 `AtomicBool` 加 `Notify`，由 worker 建立、交給 `Session::set_cancel`，UI 經 `Worker::cancel` 呼叫 `request`。worker 每處理一個請求前先 `reset`，所以上一個請求剛結束時才到的中斷不會影響下一個請求。
- **單台操作**：`Session::handle` 以 `select!`（`biased`，同時完成時以操作結果為準）同時等待 `StorageSession::handle` 與中斷訊號。中斷時丟棄操作的 future，SSH 連線隨之關閉；升級類操作以 `batch::stopped_upgrade` 把主機存為失敗、結果未知（錯誤訊息含 `sudo dpkg --configure -a`），檢查與測試連線不寫主機庫，回傳說明已中斷的錯誤。稽核記為 `cancelled`。
- **批次**：`batch::run` 自己監看中斷訊號，以便保留已完成的主機：中斷後 `abort_all` 執行中的工作，再收回每個工作。已完成的照常儲存與回報；被中斷的升級存為結果未知並回報，被中斷的檢查不寫主機庫；回應另含 `cancelled`（執行中被中斷的主機），`skipped` 為還沒開始的主機。稽核對 `cancelled` 與 `skipped` 的主機記為 `cancelled`。
- **UI**：可中斷的請求執行中，狀態列顯示「中斷」。升級類操作先以 `StopDialog` 確認並說明 dpkg 可能停在半途；檢查與測試連線直接中斷。中斷的錯誤顯示在狀態列，不當作錯誤視窗。操作進行中按「鎖定」時，可中斷的請求會詢問「操作結束後鎖定」或「中斷並鎖定」，其他請求直接等它結束後鎖定（`App::lock_after`）；閒置自動鎖定仍不中斷操作。
- **風險**：中斷與關閉程式相同，遠端命令會因連線關閉而終止（有 PTY 時收到 SIGHUP），所以升級可能停在半途。MISF 不在遠端脫離連線執行升級。

## 介面與背景工作

UI 把請求放入工作佇列，由背景執行緒與 Tokio runtime 執行 SSH 與磁碟操作，期間停用衝突操作。關閉程式會結束本機連線，但不能保證中止遠端已開始的套件程序。「設定」視窗以左側分類樹集中語言、外觀、偏好（再分為外觀與主機清單、安全性、批次作業）、LOG 匯出（主機庫鎖定時停用，`export_log` 也再檢查一次並記 `blocked`）與 LUKSbox 管理，並顯示程式版本（Cargo 套件版本）、主機庫格式與結構版本；容器內仍為 JSON 時提供「轉換為 SQLite 資料庫」（`convert_storage`）。偏好存在 `ui-settings.json`，以暫存檔原子替換，主機庫鎖定時也能讀寫。自動鎖定（`auto_lock_minutes`，1～1440；設定檔沒有這個鍵時預設 15 分鐘，選「永不」存為 null）由 UI 計算閒置時間：滑鼠、鍵盤、捲動、貼上等使用者輸入與互動 shell 的輸出會重新計時，worker 忙碌時也重新計時以免中斷作業；所以開著持續輸出的程式（`top`、`tail -f`）時不會自動鎖定，使用指南有說明。時間到時 UI 先結束互動 shell（記 `shell_close`）、清除主機快取、終端機與相關視窗，再送出 `vault_lock`（core 也會關閉所有 shell），稽核記為 `vault_auto_lock`。

主視窗不使用系統標題列（`no-frame`），最上方由 `app/ui/title_bar.slint` 自繪：選單式命令、最小化／最大化／關閉；拖曳移動與邊緣縮放交給 winit 的 `drag_window`／`drag_resize_window`，關閉按鈕送出與系統關閉相同的 `CloseRequested`。頁面下方的工具視窗（終端機、套件明細、過往操作）由左側細直條切換，共用高度；工具視窗開啟時主機頁與批次頁可捲動。

## 測試與限制

- 整合測試在 loopback 啟動測試 SSH 伺服器，涵蓋密碼／私鑰、指紋、連線資訊、PTY、拆包的 sudo 提示、系統偵測、APT、DNF、pacman 與 apk 的檢查／升級、套件管理器不符、混合批次、失敗處理、儲存流程，以及互動 shell 的回顯、視窗大小、結束與流量控制；不接觸真實主機。它負責程式本體的流程，真實主機上的狀況由 `sshtest/` 的容器測試負責，分工見 [開發說明](PROJECT-DEV.md#測試)。
- 互動 shell 只在 loopback 測試伺服器上測過，尚未在真實主機上實測 `nano`、`top` 等全螢幕程式。
- 儲存測試涵蓋未建立容器時拒絕、轉入保留原檔、鎖定與錯誤密碼、多金鑰槽、備份、密文篡改、並行開啟、WAL 與結構竄改拒絕。Passkey 以模擬驗證器測試，實體裝置依 [Passkey 實體測試](passkey-testing.md) 驗證。
- 實機只測試過 APT；pacman 與 apk 有輸出解析的單元測試與 loopback 模擬伺服器的整合測試。
- 除了需逐次確認的 APT `dist-upgrade` 外，不支援 full-upgrade 類操作；MISF 自己執行的仍只有固定命令，其餘交給互動 shell（使用者自行輸入，不經 MISF 確認，不記錄輸入與輸出，稽核只記開啟與結束）。
- 不支援排程、滾動升級或 Ansible；沒有原地改密碼、主金鑰輪替或 TPM。
