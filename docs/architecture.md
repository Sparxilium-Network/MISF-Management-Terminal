# Architecture

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/architecture.md)

> [!WARNING]
> **This project is still under development. Do not use it in production.** Its security protections are not yet complete.
>
> Only **APT** (Debian/Ubuntu) has been tested on real hosts. DNF, pacman, apk and the other features have only passed automated tests against a loopback mock server and are not guaranteed to work or to be safe.

This document describes the current implementation. For what each `.rs` file does, see [Source File Reference](PROJECT-DEV-ARCH.md). For building, conventions and test commands, see [Developer Guide](PROJECT-DEV.md); for the trade-offs of the encrypted container, see [LUKSbox Encrypted Storage Design](luksbox-design.md).

## Goals

Let users handle most update work inside MISF without opening a separate shell:

- **Fixed commands for common tasks**: system detection, checking for updates, upgrading, APT dist-upgrade, restart hints and rebooting are all commands hard-coded in the program. Before running, a confirmation dialog shows the actual commands and risks; results are saved in the host store; they can run on one host or as a batch.
- **See what the remote side is doing**: the commands and output of these tasks appear live in the terminal panel at the bottom, one tab per host, with passwords masked first.
- **A built-in interactive shell for everything else**: for cases the fixed commands cannot handle (for example `dpkg --configure -a` after an interrupted dpkg, editing a config file with `nano`, checking service status), open an interactive shell to a single host in the terminal. It reuses the host fingerprint and credentials MISF already stores, so no separate SSH client or terminal program is needed.

MISF does not aim to replace general-purpose configuration management tools: it does not support scheduling, rolling upgrades or Ansible; see [Testing and limitations](#testing-and-limitations).

## Overview

A single desktop executable: Slint (fluent style, winit windowing, Skia rendering) shows a native window and calls the Rust core in the same process directly. There is no management server, HTTP service, TOKEN or remote database. SSH uses the built-in russh; it does not run the system `ssh`, and does not read the local SSH config, known_hosts, agent or system private keys.

```mermaid
flowchart LR
    UI[Slint UI<br/>app/] -->|work queue| Worker[Background thread + Tokio]
    CLI[JSON CLI<br/>core/src/main.rs] --> Session
    Worker --> Session[Session<br/>audit and debug policy]
    Session --> Storage[StorageSession<br/>LUKSbox container]
    Storage --> DB[(SQLite image<br/>inside hosts.lbx)]
    Session -->|russh| Host[Linux target hosts]
```

## Code structure

| Location | Responsibility |
| --- | --- |
| `app/ui/*.slint` | Screen declarations: main window frame, sidebar, host page, result tabs, batch table, settings window and dialogs; each page receives data and sends actions through one Slint global |
| `app/src/ui/` | Window state `App` and per-page modules: fill state into the matching Slint global and handle that page's actions |
| `app/src/session_log.rs` | The in-memory-only session LOG, exportable from settings |
| `app/src/worker.rs` | Hands requests to the background thread and Tokio runtime, returns progress and results; relays each host's result and failure prompts during a batch |
| `app/src/preferences.rs` | Unencrypted `ui-settings.json` (language, appearance, UI font, list and batch table preferences, auto-lock minutes) |
| `app/src/i18n.rs`, `app/locales/` | Embedded zh-tw/en-us locales, looked up by stable keys with named parameters |
| `app/src/theme.rs` | Light/dark/follow-system appearance options (colors in `app/ui/theme.slint`) |
| `app/src/ui/terminal.rs`, `app/src/ui/remote_shell.rs` | Bottom terminal panel: operation output tabs, interactive shell tabs and their terminal emulation (`vt100`) |
| `core/src/lib.rs` | Dispatch of host requests (table below) |
| `core/src/batch.rs` | Batch operations: concurrency, per-host saving and reporting, pausing to ask on failure |
| `core/src/reboot.rs` | Reboot: fixed command `shutdown -r +1`, APT hosts only |
| `core/src/session.rs` | Entry point shared by GUI and CLI: writes the audit log, applies debug restrictions, then hands off to StorageSession |
| `core/src/vault.rs` | `StorageSession`: container creation, unlocking, key slots, backups, importing legacy plaintext and deleting it |
| `core/src/passkey.rs`, `core/src/windows_passkey.rs` | FIDO2/Windows WebAuthn unlocking |
| `core/src/store.rs`, `core/src/sqlite.rs`, `core/src/db_upgrade/` | Reading and writing the data model, SQLite hardening and schema migrations |
| `core/src/ssh.rs`, `core/src/transcript.rs` | SSH transport: host fingerprints, authentication, running a single command (including the sudo prompt), connection tests; output cleanup and `heading` section title boxes |
| `core/src/console.rs` | Live remote output: splits a running command's output into lines and masks passwords before handing it to the terminal panel |
| `core/src/cancel.rs` | User interruption of a running remote operation: the `Cancel` signal shared by UI and worker |
| `core/src/shell.rs` | Interactive shell: opens a PTY and login shell and moves bytes both ways in the background, with flow control |
| `core/src/package_manager/` | Package management: `mod.rs` (`Manager` and dispatch), `detect.rs` (system detection), `operation.rs` (check/upgrade/dist-upgrade flow), `apt.rs`, `dnf.rs`, `pacman.rs`, `apk.rs` (each one's fixed commands, failure detection and parsing), `rpm.rs` (list parsing for DNF) |
| `core/src/model.rs` | `Host`, `SshKey`, `HostGroup`, `CheckResult`, `UpgradePlan`, `RestartStatus`, `ConnectionTest` |
| `core/src/audit.rs`, `core/src/runtime.rs` | Audit log; data directory and `--debug.*` arguments |

## Request protocol

Both UI and CLI send `{"action": …}` JSON to `Session::handle`. The CLI reads one request or an array of requests from stdin (up to 8 MiB, in a zeroize buffer), runs them in order and prints `progress`/`result`/`error` lines. The container's unlocked state exists only within that process, and passwords are never put on the command line.

- **Storage**: `storage_status`, `vault_create`, `vault_unlock`, `vault_unlock_passkey`, `vault_lock`, `vault_upgrade`, `vault_upgrade_cancel`, `vault_add_key`, `vault_add_passkey`, `vault_rename_key`, `vault_revoke_key`, `vault_backup`, `vault_delete_plaintext`.
- **Host data** (requires unlocking): `list`, `save`, `delete`, `convert_storage`, `key_add`, `key_delete`, `group_add`, `group_rename`, `group_collapse`, `group_delete`, `arrange`.
- **Remote**: `probe`, `trust`, `test`, `check`, `upgrade`, `dist_upgrade`, `batch`, `reboot`, `shell_open` (GUI only; once the shell is open, keystrokes and output bypass the request protocol; see [Terminal and interactive shell](#terminal-and-interactive-shell)).

## Hosts, keys and groups

A host stores its name, address, port, account, notes, authentication method and sudo password. Authentication is a password, or an OpenSSH/PEM private key plus its passphrase. Only Ed25519 and ECDSA (nistp256/384/521) are supported; RSA is rejected on import and when connecting (for why, see [Dependency updates](dependency-updates.md#no-rsa-support)). A private key can be saved as a shared key (`ssh_keys`); hosts reference it by `key_id` and the core fills it in when connecting. The UI only receives the name, algorithm and fingerprint. A key that is still referenced cannot be deleted.

Sidebar groups are managed by the `group_*` actions; deleting a group only moves its hosts back to ungrouped. After a drag, the UI updates the display immediately, then sends `arrange` with every group ID and the `{id, group_id}` order of every host. Both lists must match the host store exactly; otherwise the whole request is rejected and the list reloads.

`save` always keeps the server-side detection result, trusted fingerprint, check result and connection details; changing the address or port clears them.

## SSH connections

- **Host fingerprint**: `probe` only fetches the SHA-256 fingerprint; `trust` saves it after the user confirms. No credentials are sent before confirmation; a different fingerprint aborts immediately without attempting authentication.
- **Errors**: when there is no common host key algorithm (for example the server only offers an RSA host key), a message explains that Ed25519/ECDSA must be enabled. Error messages pass through `Host::redact`, which masks known passwords and address fragments.
- **Connection details**: each `test` produces one `ConnectionTest` (saved on success and failure; only the latest one per host is kept), drawn from `check_server_key`, `client::Handler::kex_done` and the authentication result: server version (control characters removed, at most 255 characters), key exchange, host key algorithm and fingerprint, cipher, MAC in each direction (`none` for AEAD), whether strict key exchange is enabled, login method and client public key algorithm/fingerprint, plus kernel, distribution and available package managers. It contains no passwords, private keys or remote output. The UI shows it in the "Connection" tab of the result card; on failure the list reloads to show partial results.
- **sudo**: non-root accounts run commands with `sudo -S -p '__MISF_SUDO_PROMPT__'`. Only when this prompt string appears in the output is the password sent through the channel's stdin, at most once per channel; a second appearance aborts. It only responds when the command itself carries this prompt string (that is, goes through sudo). Root commands do not use sudo, so the prompt string appearing in their output neither sends a password nor aborts, and root is never given the password. Accounts with passwordless sudo cannot be told apart this way; the user guide recommends logging in with a private key and leaving the sudo password field empty. A PTY is on by default. Connections send a keepalive every 30 seconds.

## System detection and package management

Each package manager has one file, and every command is a `&'static str` constant; no value from the host record is inserted into a command. What the confirmation dialog shows is the exact string that runs. `Manager` dispatches with `match`, so when a package manager is added the compiler demands every operation be covered. Tests confirm that root commands do not contain sudo and that non-root commands all use the same `sudo -S -p` prompt marker.

Each test, check or upgrade first runs, via `sh -c`, `uname -s`/`uname -r`, reads NAME/VERSION_ID from `/etc/os-release` (for example "Debian 13", "Ubuntu 26.04"), and lists which of apt, dnf, pacman and apk are available. Only Linux is accepted, and the choice follows APT → DNF → pacman → apk; when none of them is present (for example only yum), only connection tests are supported. BSD, YUM and pkg settings saved by older versions are reset to Linux and auto-detect when the host store is read (`Host::forget_unsupported`), without a separate database upgrade, and are written back on the next save. Users can pick a package manager for a host (`manager_choice`), but it must actually exist. When a host already has a detection record and detection at run time gives a different result, the run fails without running any package command, because the confirmation dialog showed the commands from the record.

| Manager | Check | Upgrade | Tested on real hosts |
| --- | --- | --- | --- |
| APT | `apt-get -q=1 update`, then list pending packages under an English locale; when there are pending packages, a read-only `apt-get -s -q=1 upgrade` finds packages deferred by phasing; when the simulation has kept-back packages, a read-only dist-upgrade simulation confirms which are only held back as a side effect of a phased rollout, and those are also counted as deferred (method in the kept back section below) | `apt-get -y upgrade` (`DEBIAN_FRONTEND=noninteractive`, `NEEDRESTART_MODE=l`, `--force-confdef --force-confold`); plus `dist-upgrade` when the user explicitly chooses it (same parameters) | upgrade tested; dist-upgrade not tested on real hosts |
| DNF | `makecache`, then `check-update -C` and print `rpm -qa` versions; exit codes 0/100 mean success | `-y upgrade` | Not tested |
| pacman | `checkupdates` (pacman-contrib, needs fakeroot) syncs a private database in `/tmp/checkup-db-<UID>`, then `checkupdates --nosync`; exit codes 0/2 mean success; no sudo, the system database is not touched | `pacman -Syu --noconfirm --noprogressbar` | Not tested |
| apk | `apk update`, then `apk list --upgradable` (no sudo) | `apk upgrade --no-progress` | Not tested |

- If the index refresh fails, the package list is not read and no upgrade starts. It counts as failed when the output contains `E:` for APT; `Error:`/`Failed to download metadata`/`Ignoring repositories` for DNF; `==> ERROR:` for pacman (with an extra hint that pacman-contrib and fakeroot are needed); `ERROR:` or a `WARNING:` about an index that cannot be opened, fetched or was skipped for apk (apk still exits with 0 in that case); or when the exit code is non-zero. Each manager's own error lines in upgrade output (APT `E:`, DNF `Error:`, pacman `error:`, apk `ERROR:`) count as failure even with exit code 0, with a hint that the remote side may be partly upgraded. The index refresh is limited to 5 minutes; upgrades have no time limit, but after 10 minutes without new output the user is warned and (APT) the host's state is read read-only. Before running, APT uses `apt_lock::SNAPSHOT` to confirm that no apt/dpkg is running and no package is half-configured.
- The pending list is read once before and once after an upgrade: `CheckResult.upgraded` holds the packages that disappeared after the upgrade, `packages` holds the remaining ones, and `operation` is `check`/`upgrade`/`dist_upgrade`. APT's phasing-deferred packages are parsed from the saved output on load (from either the upgrade or the check simulation); kept-back packages and the dist-upgrade plan are parsed only from upgrade-type results. None of these are stored in separate fields.
- Output is saved after normalizing line endings and removing ANSI and terminal control sequences; the UI shows it as selectable monospace text. Each step is separated by an asterisk-boxed heading produced by `transcript::heading` (refreshing package indexes, pending packages, APT upgrade, dist-upgrade simulation, restart status); the box width follows the heading's display width (CJK characters count as two cells). Only the latest check or upgrade is kept per host.

### Kept back and dist-upgrade (APT only)

- `apt-get upgrade` neither installs new packages nor removes packages, so updates that need new packages (for example the kernel's `linux-generic` needing a new `linux-image-*`) are listed under "The following packages have been kept back:" and the exit code is still 0. MISF parses this list into `CheckResult.kept_back` (minus the phasing-deferred packages).
- When there are kept-back packages, MISF then runs the read-only `apt::SIMULATE` (`apt-get -s dist-upgrade`, takes no lock, needs no sudo, changes nothing) and parses its `Inst`/`Remv` lines into an `UpgradePlan`: new installs, upgrades (old → new version) and removals. A failed simulation only leaves `plan` empty.
- Packages that depend on a new version of a phased-deferred package are listed by APT as kept back rather than deferred, and `apt-get -s dist-upgrade` does the same (confirmed on a real Ubuntu 26.04 host on 2026-11-18: 16 Plasma packages were kept back in both simulations). So when `SIMULATE` still would not upgrade some kept-back packages, MISF runs the read-only `apt::SIMULATE_PHASED` (`-o APT::Get::Always-Include-Phased-Updates=true`, assuming every phased update has already rolled out to this host): packages it would upgrade but `SIMULATE` would not (`apt::phasing_freed`) are only waiting for the rollout; they are recorded in `phased` instead and do not count as kept back. When that applies to all of them there is no `plan` and no report pops up. The same check is done when the upgrade simulation during a check has kept-back packages. `SIMULATE_PHASED` only runs when needed and is not listed in the confirmation dialog's command list.
- The same rules apply when reading results back from saved output (`apt::phased_in_transcript`, which separates the two simulations by `transcript::section`; `plan` is parsed only from the `SIMULATE` section).
- When an upgrade (`operation: "upgrade"`) finishes (for a single host, or after a whole batch), the UI pops up a report: one checkbox and one line of simulation summary per host that needs a dist-upgrade; hosts whose simulation shows no changes (empty `plan`) are unchecked by default. The report itself is the dist-upgrade confirmation (it shows the risks and an "I understand" checkbox) and can only be closed with "Run dist-upgrade (N hosts)" or "Cancel"; with one host ticked it runs as a single operation, with several as a batch. "Details…" opens a separate window (`KeptBackWindow`) listing the kept-back packages, every change in the simulation, the `apt::SIMULATION_TITLE` section taken from the saved output, and the dist-upgrade commands. A dist-upgrade's result does not pop up the report again; if packages are still kept back, the hosts are only listed in the status bar.
- `dist_upgrade` requests (single host, and batch `operation: "dist_upgrade"`) only have commands for APT; other package managers fail before any package command runs. The confirmation dialog lists the actual commands, a stronger risk statement, and each host's new install/upgrade/removal counts from its last simulation along with the packages that will be removed. The audit actions are `dist_upgrade` and `batch_dist_upgrade`.

### Restart hints and rebooting (APT only)

- **Upgrade output is not parsed**: the text needrestart prints during an upgrade is meant for people; its format changes with versions and settings, and it only appears when MISF itself upgrades. Instead, after a check or upgrade successfully reads the list, MISF separately runs the fixed, read-only `apt::STATUS`: it reads `/var/run/reboot-required` (and `.pkgs`), then uses `needrestart -r l -b` (list only, machine-readable format) to get the current/expected kernel (`KSTA` ≥ 2 means a reboot is needed), services needing restart, containers and user sessions. Without needrestart only reboot-required is reported, and the service list is marked unknown rather than "none".
- **Same sudo mechanism as update/upgrade**: root runs `apt::STATUS` directly; non-root accounts run `apt::SUDO_STATUS`, which runs the whole `sh -c` inside `sudo -S -p`, with the sudo password likewise sent through the channel's stdin. needrestart scans every process as root, so hosts must be kept up to date (older versions have local privilege escalation vulnerabilities such as CVE-2024-48990). This command is listed in the confirmation dialog's command list.
- **Does not affect the main result**: a read failure or timeout (2 minutes) only leaves `CheckResult.restart` empty; the check/upgrade still counts as successful. The raw output is attached to the "Restart status" section of the run output.
- **Services are never restarted automatically**: upgrade commands always carry `NEEDRESTART_MODE=l`, and MISF offers no way to restart individual services (that would require putting service names into commands). The UI only shows what needs restarting: the warning bar on the host page, the "Restart" tab of the result card and the "Restart" column of the batch table.
- **Rebooting**: `{"action":"reboot","id":…}` only accepts hosts detected as APT and runs the fixed command `shutdown -r +1` (root runs it directly, non-root accounts through `sudo -S`). The reboot happens only after 1 minute, it can be cancelled on the host with `shutdown -c`, and the SSH command can finish normally. The UI requires two confirmations: the first dialog lists the command and risks and requires a checkbox; the second asks again with the host name and address. The audit log records `reboot`, `reboot_prompt` and `reboot_cancel`; debug mode only allows loopback hosts.

## Batch operations

`{"action":"batch","operation":"check"|"upgrade"|"dist_upgrade","ids":[…],"parallel":n}` removes duplicate IDs, reads a snapshot of the hosts (at most 256), and runs `parallel` hosts at once with a Tokio JoinSet (1–32, 8 when omitted; out of range rejects the whole batch). The whole batch is rejected if any ID does not exist, or if a package manager is undetected or the managers differ.

Each host is written back to the host store as soon as it finishes, then reported through `batch::Observer::finished`; closing the program midway keeps the finished hosts. When a host's result is not `success` (including a task that ended abnormally, recorded as failed), `Observer::failed` is called. No new host starts until a `Decision` is received, but hosts already running finish and are saved and reported as usual; other failures during the wait queue up and are asked about in order. After `Abort` no more hosts start; running ones are not stopped midway (they may be installing packages). The response's `skipped` lists the IDs of hosts that did not run, and the audit log records `cancelled`. When a host's result cannot be saved, new hosts likewise stop starting, and an error is returned once running hosts finish.

The GUI worker turns `finished` into live updates of table rows, and `failed` into a dialog that cannot be skipped ("Stop the batch"/"Continue with the others"); closing the dialog or exiting the program counts as stopping. The CLI and `dispatch` use `batch::Unattended`: no reporting, and always continue on failure. The UI groups hosts by package manager and only lets the user tick hosts with confirmed fingerprints within the same group. Before upgrading it shows the host list, the actual commands and the risks, and requires a confirmation checkbox.

## Terminal and interactive shell

### Operation output

While a check, upgrade, dist-upgrade or reboot runs, `ssh::execute` hands each chunk of output to `console::Echo`:

- `Lines` only emits a whole line once it receives a line ending (`\n`, or `\r` used by progress bars; a `\r\n` split across two chunks counts once), so ANSI sequences, UTF-8 characters and passwords are never cut apart.
- Before emitting, terminal control characters are removed, and the host's password, sudo password, key passphrase and each line of the private key are replaced with `[已隱藏]` ("hidden").
- A single line is limited to 8 KiB (`LINE_LIMIT`): beyond that, only the start is shown with a truncation mark, and the rest is discarded until the next line ending; password fragments near the cut are always discarded with it. The full output saved in the host store is unaffected.
- sudo prompts are counted incrementally with `ssh::count_prompts`, without rescanning the whole output buffer.

The UI has one tab per host and keeps about 10,000 lines at most; the terminal exists only in memory and is cleared on lock.

### Interactive shell

- **Opening**: `shell_open` goes through the same fingerprint check, authentication and debug restrictions as other remote operations, opens an `xterm-256color` PTY and a login shell, and counts as open only after the server acknowledges both requests. Opening needs no separate confirmation.
- **Input and output**: once open, keystrokes, pastes, window size and close are sent straight to the shell through `shell::Shells`, bypassing the request queue; remote output reaches the UI as `Event::ShellOutput`, and `vt100` emulates the screen. MISF does not record input or output; the audit log only records `shell_open` and `shell_close`.
- **Relation to fixed commands**: while a check, upgrade or similar operation runs, shell input is paused so it does not change the host at the same time as MISF's commands. Actions in the shell do not update the results in the host store; run a new check.
- **Flow control**: when a shell's undrawn output exceeds 1 MiB (`WINDOW`), the core stops reading the channel and lets the SSH window hold back the remote side; the UI handles at most a fixed number of events per round and continues the rest on a timer. A close request can interrupt a stuck write.
- **Ending**: the shell ends when the remote side exits, the user closes the tab, on lock (including auto-lock), or when the program closes (after asking). If the terminal emulator fails to parse or draw, only that shell fails and its remote connection is closed.
- **Limitations**: Chinese input methods and mouse selection are not supported; terminal contents are not zeroized (the internal data of `vt100` cannot be wiped cell by cell, consistent with past operations).

## Local storage

The data directory defaults to `.misf-management/` in the user's home directory and can be changed with `MISF_DATA_DIR` or `--debug.dir`:

| File | Contents | Encrypted |
| --- | --- | --- |
| `hosts.lbx` (plus `.header-bak`/`.meta-bak` recovery mirrors) | Host store | Yes |
| `hosts.lbx.enabled` | Marker that a container has been created; holds no data | No |
| `ui-settings.json` | Language, appearance, font, window and list preferences; no credentials | No |
| `logs/actions-YYYY-MM-DD.jsonl` | Audit log | No |

### StorageSession

The host store is always a LUKSbox container; there is no unencrypted mode. Without `hosts.lbx`/`hosts.lbx.enabled` the state is not-created and locked, and everything except storage actions is rejected; being locked, a wrong password, or a damaged or missing container never falls back to reading plaintext. The unlocked state and keys are held in the background worker's `StorageSession` and are not rebuilt per request.

- **Creation**: `vault_create` first checks the new password (at least 8 characters, containing two of digits, letters and symbols; spaces only count toward length; `vault::passphrase_problem`, checked once by the GUI and once by the core). Data is written from memory directly into a temporary container, which is closed, unlocked again with the password and compared; only if that passes is it moved to the real path.
- **Importing legacy plaintext**: when the same directory has a legacy `hosts.db` (or the older `hosts.json`), it is read under cross-process mutual exclusion via `hosts.lock` and imported into the container; the original file is kept. A brand-new profile never writes any plaintext file.
- **Deleting the plaintext copy**: if the GUI finds such files at startup or after unlocking, it shows the full path and asks. `vault_delete_plaintext` requires an unlocked store, explicit confirmation and an identical absolute path; it first verifies the container and takes the plaintext data lock, rejects non-regular files, symlinks and Windows reparse points, and deletes only that file (`hosts.db` along with its `-journal`). This is not secure erasure.
- **Saving**: each save builds a brand-new SQLite database in memory and serializes it (leaving no deleted rows behind), writes it to a new VFS inode, then renames it, replacing `/hosts.db` in a single metadata commit. If the container still holds the old-format `/hosts.json`, it is converted on read, and the next save (or `convert_storage`) replaces it with `/hosts.db` in the same commit.

### SQLite

Uses rusqlite's bundled SQLite (statically linked, without load_extension compiled in). The image inside the container is opened in memory with `sqlite3_deserialize`; reading a legacy plaintext `hosts.db` applies the same checks:

1. Reject WAL before opening: if there is a `-wal`/`-shm` next to it, or the header's read/write format is not rollback journal, it is not handed to SQLite.
2. Harden the connection: DEFENSIVE, trusted_schema off, triggers/views disabled, ATTACH limit 0, secure_delete, temp_store=MEMORY, mmap_size=0, cell_size_check.
3. `quick_check`, verify `application_id` (`0x4D495346`, "MISF") and `user_version`, then compare `sqlite_schema` row by row against a reference schema rebuilt in memory by the migrations of the same version; extra triggers, views, indexes or altered column definitions are all rejected.

All SQL uses fixed statements and bound parameters. Tables (all STRICT; lists keep their order with `position`):

| Table | Contents |
| --- | --- |
| `hosts` | Host fields, including `manager_choice`, `key_id`, `group_id` (empty string means auto-detect/host's own private key/ungrouped) |
| `check_results`, `packages` | Each host's latest check or upgrade, and its package list |
| `ssh_keys` | Shared SSH keys |
| `host_groups` | Sidebar group names, order and collapsed state |
| `key_slots` | LUKSbox key slot names |
| `connection_tests` | Each host's latest connection test (`package_managers` comma-separated), deleted with the host |
| `restart_status`, `restart_items` | Restart status read by the latest check or upgrade; `restart_items.kind` is `package`/`service`/`container`/`session`, deleted with the check result |

The current schema version is v6. Each migration step is one file (`core/src/db_upgrade/vN_vM.rs`); `MIGRATIONS[n]` upgrades vN to vN+1, and they chain in order. A new version only appends a file; released steps must not change. A newer version is refused, never downgraded and written. A plaintext `hosts.db` is first copied to `hosts.v<N>.bak.db` before migration, which then runs in a single transaction. When the database inside the container is older, the host store stays locked (`pending_upgrade`) and the user is asked: `vault_upgrade` writes it back at the current version; `vault_upgrade_cancel` closes the container and leaves the file unchanged.

### LUKSbox container and Passkey

Uses the core/format/VFS of a pinned commit of LUKSbox v0.6.1 (AES-256-GCM-SIV, Argon2id 256 MiB/t=3/p=4), reading and writing directly through the library without mounting a disk. Passwords and Passkeys together have at most 8 key slots, which can be named, revoked (the last slot cannot be revoked) and exported as encrypted backups; a backup copies the ciphertext through the existing Container handle and never overwrites an existing file.

Passkey only uses the `Fido2HmacSecret` wrapped slot. On Windows, `windows_passkey.rs` calls webauthn.dll with attachment fixed to cross-platform, accepting only external security keys and not offering platform authenticators such as Windows Hello (ordinary-privilege programs cannot access FIDO devices directly over HID, so Windows still has to go through webauthn.dll). Each use has a new 32-byte challenge and valid client JSON, options are chosen by API version, and UV stays Required. On Linux, CTAP2 devices are driven through libfido2 with a PIN entered for that operation. After registration the PRF must read the same twice before the header is written; the credential ID and salt are stored with the slot, the PIN and PRF never touch disk, and the PRF is held in a zeroizing container.

## Audit log and debug mode

`core/src/audit.rs` only accepts fixed action/result enums, an optional host display name and slot number, never raw requests or error strings. It appends to a daily UTC JSONL file under an in-process mutex and a cross-process file lock, and syncs to disk. If writing the start record fails, the operation does not run; if the result cannot be recorded, the user is told explicitly that the state may have changed. The log has no tamper protection or automatic cleanup.

The session LOG (`app/src/session_log.rs`) is a deliberately complete record that exists only in memory and disappears when the program closes; it is exported as a plaintext file from "Settings > LOG". Each remote operation (batch, check, upgrade, connection test, fingerprint, reboot) first writes a heading boxed in `********`, for example "User ran a batch APT upgrade (3 hosts)"; each host's result is a block that starts with the host name and ends with `END OF <host name>`, containing the host ID, account@address:port, host fingerprint, system, pending/upgraded packages, restart status, errors and raw remote output (the core only replaces passwords in it and removes terminal control characters). All other requests and responses are recorded in full. Only fields named `password`, `sudo_password`, `key_passphrase`, `passphrase`, `private_key` or `pin` are always masked, at any level; `output` in responses is recorded as its length to avoid duplicating the host blocks. Beyond 16 MiB the oldest records are dropped; exporting writes a `log_export` audit record.

`RuntimePaths` parses `--debug.dir` at startup and injects explicit paths into preferences, logs and the worker without modifying the process environment; on failure it does not fall back to production data. Debug mode only allows SSH to loopback IPs, forbids real Passkey operations and confines backups to the test directory; the UI shows DEBUG at all times. `--debug.allow-passkey` must be used together with `--debug.dir` to enable hardware authenticators; the SSH and backup restrictions stay the same.

## Stopping operations

`check`, `upgrade`, `dist_upgrade`, `batch` and `test` (`cancel::CANCELLABLE`) can be stopped by the user; `reboot` cannot, because the reboot is scheduled as soon as the command is sent.

- **Signal**: `cancel::Cancel` is an `AtomicBool` plus a `Notify`, created by the worker and passed to `Session::set_cancel`; the UI calls `request` through `Worker::cancel`. The worker calls `reset` before handling each request, so a stop that arrives just after the previous request ended does not affect the next one.
- **Single-host operations**: `Session::handle` uses `select!` (`biased`; when both complete, the operation's result wins) to wait on `StorageSession::handle` and the stop signal at the same time. On stop, the operation's future is dropped and the SSH connection closes with it. Upgrade-type operations use `batch::stopped_upgrade` to save the host as failed with an unknown result (the error message includes `sudo dpkg --configure -a`); checks and connection tests do not write to the host store and return an error saying they were stopped. The audit log records `cancelled`.
- **Batches**: `batch::run` watches the stop signal itself so it can keep finished hosts: after a stop it calls `abort_all` on running tasks, then collects every task. Finished hosts are saved and reported as usual; stopped upgrades are saved as unknown results and reported, and stopped checks do not write to the host store. The response also contains `cancelled` (hosts stopped while running), and `skipped` holds hosts that had not started. The audit log records `cancelled` for hosts in `cancelled` and `skipped`.
- **UI**: while a stoppable request runs, the status bar shows "Stop". Upgrade-type operations first confirm with `StopDialog`, explaining that dpkg may be left halfway; checks and connection tests stop directly. A stop's error is shown in the status bar, not as an error dialog. Pressing "Lock" during an operation asks, for stoppable requests, "Lock when it ends" or "Stop and lock"; other requests are simply waited for before locking (`App::lock_after`). Idle auto-lock still does not stop operations.
- **Risk**: stopping is the same as closing the program: remote commands end because the connection closes (with a PTY they receive SIGHUP), so an upgrade may be left halfway. MISF does not run upgrades detached from the connection on the remote side.

## UI and background work

The UI puts requests on a work queue; a background thread and Tokio runtime run SSH and disk operations, and conflicting actions are disabled meanwhile. Closing the program ends the local connections, but cannot guarantee that package processes already started on the remote side are stopped. The "Settings" window uses a category tree on the left to gather language, appearance, preferences (further split into Appearance & host list, Security, and Batch operations), LOG export (disabled while the host store is locked; `export_log` also checks again and records `blocked`) and LUKSbox management, and shows the program version (Cargo package version), host store format and schema version; when the container still holds JSON it offers "Convert to SQLite database" (`convert_storage`). Preferences are stored in `ui-settings.json`, atomically replaced via a temporary file, and can be read and written while the host store is locked. Auto-lock (`auto_lock_minutes`, 1–1440; 15 minutes by default when the settings file has no such key; "Never" is stored as null) is timed by the UI from idle time: user input such as mouse, keyboard, scrolling and pasting, as well as interactive shell output, restarts the timer, and so does a busy worker so that work is not interrupted. So a program with continuous output (`top`, `tail -f`) keeps auto-lock from triggering; the user guide explains this. When time is up, the UI first ends interactive shells (recording `shell_close`), clears the host cache, the terminal and related windows, then sends `vault_lock` (the core also closes all shells); the audit log records `vault_auto_lock`.

The main window does not use the system title bar (`no-frame`); the top is drawn by `app/ui/title_bar.slint`: menu-style commands and minimize/maximize/close. Dragging to move and resizing from the edges are handed to winit's `drag_window`/`drag_resize_window`, and the close button sends the same `CloseRequested` as a system close. The tool windows at the bottom of the page (Terminal, Packages, Past operations) are switched by a thin vertical strip on the left and share their height; while a tool window is open, the host page and batch page can scroll.

## Testing and limitations

- Integration tests start a test SSH server on loopback, covering password/private key, fingerprints, connection details, PTY, split sudo prompts, system detection, check/upgrade for APT, DNF, pacman and apk, package manager mismatch, mixed batches, failure handling, storage flows, and the interactive shell's echo, window size, exit and flow control; they never touch real hosts. They cover the program's own flows; behavior on real hosts is covered by the container tests in `sshtest/`. For the division of work, see [Development guide](PROJECT-DEV.md#testing).
- The interactive shell has only been tested against the loopback test server; full-screen programs such as `nano` and `top` have not yet been tested on real hosts.
- Storage tests cover rejection when no container exists, importing while keeping the original file, locking and wrong passwords, multiple key slots, backups, ciphertext tampering, concurrent opening, and rejection of WAL and schema tampering. Passkey is tested with a mock authenticator; physical devices are verified following [Passkey Hardware Testing](passkey-testing.md).
- Only APT has been tested on real hosts; pacman and apk have unit tests for output parsing and integration tests against the loopback mock server.
- Apart from APT `dist-upgrade`, which needs confirmation each time, full-upgrade-type operations are not supported. MISF itself still only runs fixed commands; everything else is left to the interactive shell (typed by the user, not confirmed by MISF, input and output not recorded, the audit log only records opening and closing).
- No scheduling, rolling upgrades or Ansible; no in-place password change, master key rotation or TPM.
