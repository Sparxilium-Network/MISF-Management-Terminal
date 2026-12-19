# 依賴更新與安全公告

> 最後修改：2026-12-19 ｜ 基於 commit：`8f5d6d6`

[English](../dependency-updates.md) | 繁體中文

依賴的實際版本以已提交的 `Cargo.lock` 為準；建置與發布一律使用 `--locked`，不在建置時改變依賴。Dependabot 每日檢查 Actions 與 Cargo 依賴並提出更新 PR，通過驗證及合併後才進入發布。實際更新時的操作步驟見 [更新依賴的步驟](update-dependency.md)；本文件記錄背景與限制。

## LUKSbox 與 FIDO2 相容性副本

LUKSbox 最新發布仍為 v0.6.1，主分支也停在既有固定 commit。為了升級其 FIDO2
使用的 P-256 等依賴，專案加入有來源與修改紀錄的
[`third_party/LUKSbox/luksbox-fido2`](../../third_party/LUKSbox/luksbox-fido2/)。
這是本機相容性修改，不是上游發布的修正版。容器 core／format／VFS／PQ
維持原固定來源，沒有變更加密容器或金鑰槽格式。詳見
[修改紀錄](../../third_party/LUKSbox/PATCHES.md)。

## 不支援 RSA

`core/Cargo.toml` 以 `default-features = false` 引用 russh，不啟用 `key-rsa`（舊名 `rsa`）功能，
`rsa` 套件不在依賴樹中。支援的金鑰為 Ed25519 與 ECDSA
（nistp256／nistp384／nistp521）；RSA 私鑰在匯入與連線時都會被拒絕，只提供
RSA 主機金鑰的伺服器無法連線。

russh 0.66 起，選用演算法改由功能開關控制；`default-features = false` 只剩 Ed25519、
Curve25519 與 ChaCha20-Poly1305。為維持 0.65 時的演算法範圍，另外啟用
`cipher-aes-cbc`、`cipher-aes-ctr`、`cipher-aes-gcm`、`kex-dh`、`kex-ecdh`、`kex-mlkem`、
`key-ecdsa`、`key-encryption`（讀取加密的私鑰）與 `hash-sha1`。0.66 新增的
`kex-mlkem-nistp`、`key-mldsa` 與選用的 `cipher-3des`、`kex-sntrup`、`key-dsa` 都未啟用。

`rsa` 套件的 Marvin Attack 公告
[RUSTSEC-2023-0071](https://rustsec.org/advisories/RUSTSEC-2023-0071) 沒有已修補版本，
russh 又精確鎖定其 pre-release 版本。除非上游發布修補且 russh 允許使用，否則不可為了相容性重新啟用。

其他受上游限制的例子：`crypto-common 0.1.7` 精確要求
`generic-array =0.14.7`，不能僅靠 lockfile 更新取代。LUKSbox 容器仍需要它原本的
AES／Argon2 等 API 世代，上游容器原始碼維持原樣，沒有改寫成另一個密碼實作。

## 已知的停止維護公告

以下公告只表示套件不再維護，不是安全漏洞。這些套件都經由 Slint 1.19.1 間接引入，無法由本專案替換，所以在 `deny.toml` 的 `[advisories] ignore` 記為例外，並附原因。Slint 或 winit 升級後，若 `cargo tree --locked -i <套件>` 已找不到該套件，就移除對應的例外。

| 公告 | 套件 | 引入路徑 | 影響範圍 |
|---|---|---|---|
| RUSTSEC-2026-0441 | `pin-utils` | Slint 的 `spin_on` | 所有平台；建置期與 Skia 繪圖的小工具 |
| RUSTSEC-2026-0192 | `ttf-parser` | winit → `sctk-adwaita` | 只有 Linux Wayland 的視窗標題列 |
| RUSTSEC-2026-0371／0370／0372 | `zbus_names`、`zvariant`、`zvariant_derive` | winit → AccessKit → AT-SPI | 只有 Linux 輔助功能；已併入 zbus 6 |

### chrono（RUSTSEC-2026-0543，暫時忽略）

[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543) 表示 `chrono` 不再維護，所有版本都受影響，沒有修補版本。它和上表不同：除了 Slint 1.19.1 間接引入，`misf`（`app/Cargo.toml`）與 `misf-core`（`core/Cargo.toml`）也直接使用 `chrono` 處理時間。

擁有者於 2026-11-18 決定在 `deny.toml` 暫時忽略這則公告，等待 `chrono` 正式棄用、生態系出現明確的替代方案後再處理。這只是暫時例外，不是長期接受：

- 只要 Slint 還引入 `chrono`，本專案自己改用其他時間套件也無法讓這則公告消失，所以先不改程式。
- 之後若 Slint 移除 `chrono`，或 `chrono` 被正式標記棄用並有建議的替代套件，就評估把 `misf` 與 `misf-core` 的時間處理換掉；換掉並確認 `cargo tree --locked -i chrono` 已找不到套件後，移除 `deny.toml` 的例外。
- 若期間出現 `chrono` 的安全漏洞公告（不只是停止維護），不適用這個例外，要另外評估。

## 維護檢查

- 可執行 `cargo update --verbose`、`cargo tree --locked -i crypto-bigint`
  及 `cargo audit`；`cargo tree --locked -i rsa` 應找不到套件。
- `cargo deny --locked check` 應全部通過。CI 會執行 `check licenses` 與 `check advisories`，兩者任一失敗就不會發布。
- 安全公告檢查使用當下的 RustSec 資料庫，所以即使程式沒改，新公告也可能讓 CI 失敗。先評估：有修補版本就升級；沒有修補版本時，確認影響範圍後才在 `deny.toml` 加入附原因的例外，不要為了讓 CI 通過直接加入例外。
- 以 `cargo update -p <套件> --precise <版本>` 更新單一套件時，cargo 可能連帶重新解析其他無關套件；提交前先檢查 `Cargo.lock` 的差異只包含預期的改動。
- 更新相容性副本時，應保留協定測試向量與舊容器解鎖測試，避免只以安全掃描結果判斷相容性；並重新以實體驗證器測試（見 [Passkey 實體測試](passkey-testing.md)）。

## 授權清單

更新 `Cargo.lock` 後須執行 `./scripts/licenses.ps1`：先以 `cargo deny check licenses`
依 `deny.toml` 確認所有相依授權與 AGPL-3.0 相容，再以 cargo-about 重新產生
`licenses/THIRD_PARTY_LICENSES.html`，並提交產生的檔案。清單記錄所依據的
`Cargo.lock` 雜湊；不一致時 `scripts/package.ps1`（含 CI）拒絕打包。雙授權套件依
`about.toml` 的順序優先採用 MIT（附各套件版權行、無 NOTICE 義務）；目前只採
Apache-2.0 的套件皆無 NOTICE 檔，LUKSbox 的 NOTICE 另附於 `licenses/LUKSbox/`。
Slint 升級時，須確認其授權選項仍含 GPL-3.0-only；`widgets.slint` 中 `Body`／`Notice`／`Heading`／`Mono` 的 `min-height: self.preferred-height` 是為了繞過 1.18.1 的換行文字高度回歸（slint-ui/slint#13655），新版修正後可移除，移除後 `pages_respond_to_clicks` 的重新開機對話框檢查仍須通過；並確認 Windows／Linux 版沒有另外內嵌 Slint 自帶的字型（`i-slint-common` 的 Inter 字型目前只在 wasm／QNX 內嵌）；介面字型是專案自帶的 Noto Sans TC。Skia 由 `skia-bindings` 下載預先編譯檔，升級時需更新 `licenses/Skia/LICENSE`（取自建置輸出的 `LICENSE_SKIA`）；並依新版 Skia `DEPS` 釘選的版本，更新 `licenses/Skia/third_party/` 內各元件的授權全文與 `THIRD_PARTY_NOTICES.md` 的表格。實際編入的元件可用 `skia.lib` 的符號確認（例如 `png_create_read_struct`、`jpeg_read_header`、`XML_ParserCreate`、`wuffs_gif`、`D3D12MA`）。
