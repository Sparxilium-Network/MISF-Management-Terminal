# MISF Management Terminal Developer Guide

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/PROJECT-DEV.md)

For everyday use, see the [README](../README.md) and the [User Guide](user-guide.md). This document is the entry point to the developer documentation. It is for developers and maintainers and covers building, storage formats, security design details and testing.

> [!WARNING]
> Only **APT** (Debian / Ubuntu) has been tested on real hosts. DNF, pacman, apk and other features are not guaranteed to work or to be safe.

A native desktop client written entirely in Rust, with a Slint UI and a built-in Rust SSH core. The UI and the core compile into a single executable; no Java, browser or management server is needed.

## Developer documentation index

| Document | Contents |
| --- | --- |
| [Architecture](architecture.md) | Project goals, current implementation architecture, data tables and the JSON protocol |
| [Source File Reference](PROJECT-DEV-ARCH.md) | What each `.rs` file is responsible for |
| [Dependency Updates and Security Advisories](dependency-updates.md) | Dependency versions, upstream constraints and maintaining the license list |
| [Updating Dependencies](update-dependency.md) | Checklist for applying Dependabot PRs, manual upgrades and handling security advisories |
| [LUKSbox Encrypted Storage Design](luksbox-design.md) | Implementation decisions, limitations and test coverage for the encrypted host vault |
| [Passkey Hardware Testing](passkey-testing.md) | Procedure for testing Passkeys with a physical authenticator |
| [Test Lists](test/README.md) | Which tests exist for each package manager, which file they are in, and how to run only some of them |

## Project conventions

- The project name is always **MISF Management Terminal**. Code, packages and environment variables use the `misf` / `MISF` naming.
- Remote repository: `https://github.com/Sparxilium-Network/MISF-Management-Terminal.git`.
- When a feature is done (it builds, and the related tests and checks pass), make a local commit. Do not leave uncommitted changes, and do not put unrelated changes in the same commit.
- `git add` only the relevant files by explicit path; do not use `git add -A` / `git add .`. Leave existing changes unrelated to the task alone. Build output is excluded by `.gitignore`.
- The commit message subject line is in English, followed by a blank line and a description in Traditional Chinese.
- Do not `git push` (including force pushes and pushing tags) or send local changes to the remote with any other tool or API. Do not publish packages, create releases or trigger deployment workflows, unless the user explicitly asks; such a request applies only to that one operation.
- After making and committing changes, run `.\scripts\package.ps1` and confirm that `dist\MISF\misf.exe` is the latest build before delivering. `scripts/package.ps1` does not clear `dist\MISF\docs` first; after renaming or deleting a document, remove the old file by hand.
- The documentation comes in English and Traditional Chinese: the English version is the root `README.md` and `docs/`, and the Traditional Chinese version is the files with the same names in `docs/zh-tw/`. Change both versions together; UI names in the English version follow `app/locales/en-us.json`.
- AI agent working records (confirmed decisions, test and check results, reasoning) go in [`.cowork/`](../.cowork/INDEX.md), not in `docs/`.

## Structure

- `app/`: Slint native UI (`app/ui/*.slint` declares the screens, `app/src/ui/` handles state); background threads run network and disk work.
- `core/`: host data, SSH and package management core; also provides a stdin/stdout JSON CLI.
- `sshtest/`: a test crate that tests package manager failure scenarios against real containers (needs Docker, not run by default). There is one folder per package manager; currently `sshtest/apt/`, `sshtest/dnf/`, `sshtest/pacman/` and `sshtest/apk/`. See [`sshtest/README.md`](../sshtest/README.md).
- The CLI's encrypted session exists only within one process. You can pass a JSON array of requests on stdin to unlock, operate and lock in sequence. Do not put the unlock password in command-line arguments.

## Running and packaging

Development needs Rust 1.95 or later, Git and the operating system's native build tools (MSVC on Windows).

```powershell
.\scripts\run.ps1
```

Build and produce the portable Windows executable:

```powershell
.\scripts\build.ps1
.\scripts\package.ps1
```

After packaging, run `dist/MISF/misf.exe` directly.

Icon assets are in [`assets/icons/`](../assets/icons/) and are under version control. The Windows executable and the app windows embed the icon; the Linux package also includes a menu entry and icons in each size. See [`assets/README.md`](../assets/README.md) for installation.

On Linux / macOS you can use `cargo run --locked -p misf`; build on the matching platform. Building on Linux needs the development packages for OpenGL / EGL, X11 / Wayland, xkbcommon, fontconfig / FreeType and D-Bus; Passkey also needs `clang libclang-dev libfido2-dev`. The authoritative full list is the "Install Linux build dependencies" step in CI.

## Automated builds and pre-releases

[GitHub Actions](https://github.com/Sparxilium-Network/MISF-Management-Terminal/actions/workflows/build-prerelease.yml) automatically tests and builds **Linux x86_64** and **Windows x86_64** when `main` is updated, when a `v*` tag is pushed, or when run manually. Only after formatting, Clippy, tests and the release build pass on both platforms, and the Linux job's cargo-deny license and security advisory checks also pass, are the packages uploaded and a **Pre-release** published; it is never marked Latest. PRs are only verified and produce Actions artifacts; nothing is published. Dependabot's Cargo PRs (`dependabot/cargo/*`) do not regenerate the license list and would always fail, so they do not run at all; they are checked when applied locally instead (see [Updating Dependencies](update-dependency.md)).

- Windows: `MISF-Management-Terminal-windows-x86_64.zip`.
- Linux: `MISF-Management-Terminal-linux-x86_64.tar.gz`. This is a native dynamically linked package. It needs a graphical desktop and compatible system libraries such as glibc, OpenGL, X11 / Wayland, xkbcommon and fontconfig / FreeType; file dialogs go through the XDG Desktop Portal. It is not an AppImage, and older distributions are not guaranteed to be supported.
- Each package includes the README, `docs/`, this project's full AGPL-3.0 license text `LICENSE`, and third-party licenses (`THIRD_PARTY_NOTICES.md` and `licenses/`: full license texts of every Rust dependency compiled into the executable, the LUKSbox license, the Skia license and the OFL license of the embedded Noto Sans TC font; Slint is used under GPL-3.0-only), plus a SHA-256 checksum file.
- The dependency license list `licenses/THIRD_PARTY_LICENSES.html` is generated from `Cargo.lock` by `./scripts/licenses.ps1` using cargo-about, after first confirming with `cargo deny check licenses` against `deny.toml` that there are no licenses incompatible with AGPL. After updating dependencies, rerun it and commit the result. `scripts/package.ps1` refuses to package when the list does not match `Cargo.lock`.

`main` / manual runs (with `main` selected) use `dev-<run_number>.<run_attempt>-<short commit>` as the version tag; pushing a `v*` tag uses that tag. In GitHub Actions, `app/build.rs` generates the name with the same rule and compiles it into the executable, so the version shown on the About page in Settings and in the LOG export matches the Release name (for example `dev-27.1-825ec3b`). Local builds show `v<Cargo version>`. Rerunning only the failed publish job increments `run_attempt` but reuses the old executable, so the two would differ by the rerun count; this project does not rerun that way. Even with a tag like `v1.0.0`, this workflow publishes only a Pre-release. A version already published under the same name is not overwritten by a rerun; a draft whose upload did not finish can be completed by rerunning.

The build environment uses GitHub's `ubuntu-latest` / `windows-latest` and the latest **Rust stable** (not nightly), installed on each run. Actions are pinned to the commit of their current latest stable version. Dependabot checks Actions and Cargo dependencies daily and opens update PRs; changes reach releases only after they pass verification and are merged. Packages use the committed `Cargo.lock` with `--locked`, so dependencies never change silently at release time; LUKSbox stays pinned to the verified version. The minimum glibc version supported on Linux moves with the `ubuntu-latest` image.

Locally you can also run `./scripts/package.ps1 -Archive` with PowerShell 7 on the matching platform to produce the same archive and checksum file. GitHub Actions only publishes packages and never commits source code; local work still follows the no-push rule in [Project conventions](#project-conventions) above.

## Data storage

The default data directory is `.misf-management/` in the user's home directory; `MISF_DATA_DIR` changes it.

- Hosts and credentials are stored only in a SQLite image inside the LUKSbox container `hosts.lbx` (the header field `user_version` records the schema version, currently v6). There is no unencrypted mode; until the container is created, every host request is refused. An unencrypted `hosts.db` left by an older version is read and imported only during `vault_create`. When an older schema version is read, it is first backed up as `hosts.v<N>.bak.db` in the same directory and then upgraded automatically in a single transaction. Newer versions, non-MISF databases, and damaged or structurally altered databases are always refused and the original file is kept. Each version's upgrade is in its own file under `core/src/db_upgrade/`.
- The even older JSON version `hosts.json` is likewise imported only when the container is created; the original JSON is left unchanged.
- Non-sensitive preferences are stored in the unencrypted `ui-settings.json` (`version: 1`): language, appearance, main window size and whether it is maximized, settings window size; the host list display `host_list` (level `detail`, custom `fields`, density `density`: `comfortable` / `compact`, and the position of "Ungrouped" among the groups `ungrouped_at`, last when omitted; `ungrouped_collapsed` is its collapsed state); the items shown at the top right of the host page `host_page.stats` (`pending` / `phased` / `status` / `last_check` / `connection`; all shown when the key is absent); batch order `batch_order` (`sidebar` / `pending` / `recent` / `name`); batch table columns `batch_columns` (`shown` is the codes of the visible columns, the host column is always shown; `weights` is each column's width ratio, limited to 0.2–10; `order` is the left-to-right order of all column codes, hidden ones included; unknown codes are ignored, and a missing column goes back after the column that precedes it in the default order; the new `restart` column is shown by default in old settings files); the default unlock method `unlock_method` (`password` / `security_key`; it starts automatically only the first time a lock is met at startup; `windows_hello` from old settings files is no longer supported and is read as `password`); the number of hosts a batch handles at once `batch_parallel` (1–32; 8 when the key is absent or `null`, sent as `parallel` with each batch request); the auto-lock minutes `auto_lock_minutes` (1–1440; 15 when the key is absent, `null` means never); and the bottom tool window height `tool_height`. No credentials are stored, and the file can be read and written while the host vault is locked.
- The host list's groups, order and collapsed state are stored in the host vault (the `host_groups` table and `hosts.group_id`).
- The serialized host data (the SQLite image) is limited to 1024 MiB (`MAX_DATABASE_BYTES`); a single remote command's output is limited to 32 MiB (`LIMIT` in `ssh.rs`), and the command is stopped when it exceeds that. Both limits are documented in the user guide. The metadata area is fixed at 1 MiB when the container is created; a test on 2026-11-14 showed it holds a single file of about 1.36 GiB and could still be written after ten rewrites. Near 1 GiB, one read takes about 2 seconds and one write about 5.5 seconds (release build, SQLite checks not included). Every request still decrypts and checks the whole image. When a batch starts, the host data for auditing is obtained with a single read, and each host's result is still written as it completes.
- After unlocking, the unencrypted `hosts.db`, `hosts.json` and the `hosts.v<N>.bak.db` left by schema upgrades are listed one at a time, and each file is deleted only after its full path is confirmed.

## UI text

UI text is in [`app/locales/zh-tw.json`](../app/locales/zh-tw.json) and [`app/locales/en-us.json`](../app/locales/en-us.json), maintained with fixed keys and named parameters such as `{name}`. The locale files are compiled into the executable, so release packages need no separate language files; rebuild after changing the JSON. To add a language, register it in `app/src/i18n.rs` and provide the same keys and parameters. Tests check that keys and parameters match; missing translations fall back to Traditional Chinese. Raw remote command output is not translated, and detailed core / system errors are kept in their original language.

## SSH and package management details

- Uses russh's built-in SSH. It does not call the system ssh and does not read the computer's SSH config, known_hosts, SSH agent or system private keys. RSA private keys and RSA host keys are not supported (russh's `key-rsa` feature is not enabled). On the first connection, the SHA-256 host fingerprint is verified and saved first, and no credentials are sent before confirmation; a changed fingerprint blocks authentication immediately.
- System detection reads `uname` and `/etc/os-release`. Detection results come only from the host itself and cannot be overwritten by editing the host; they are cleared when the address or port changes. A manually chosen package manager must actually exist on the host, or the operation stops before any package command runs.
- A check first refreshes the indexes (`apt-get update` / `dnf makecache --refresh` / pacman's `checkupdates` / `apk update`), with animated download progress turned off.
- Upgrade: APT runs `apt-get -y upgrade` (`DEBIAN_FRONTEND=noninteractive`, `--force-confold`, `NEEDRESTART_MODE=l`) and only upgrades installed packages; DNF runs `-y upgrade` (which may install or remove packages because of dependencies; new configuration files are saved as `.rpmnew`); pacman runs `pacman -Syu --noconfirm` (new configuration files are saved as `.pacnew`); apk runs `apk upgrade` (new configuration files are saved as `.apk-new`). Index refreshes are limited to 5 minutes; upgrades have no time limit (cutting the connection on a timeout would leave the remote sudo / apt with no one reading its output, so it would hang). When any remote command has produced no new output for 10 minutes, a reminder appears in the terminal and the status bar (and again every further 10 minutes). On the first reminder for an APT command, a read-only check also reads the process tree, systemd jobs and `dpkg --audit` over another channel on the same connection and lists the situation.
- APT checks and upgrades run the read-only `apt_lock::SNAPSHOT` after detection. If an apt / dpkg process is running or `dpkg --audit` reports anything, no package command runs, and the error says who it is (left by an earlier MISF run whose connection dropped, another MISF operation, automatic system updates, or another process) and how long it has been running. Advanced › Diagnose package lock… (`apt_diagnose`) on the host page opens a diagnosis window. There are only four possible fixes: cancel the systemd job a package script is waiting for; end processes MISF left behind whose dpkg has already exited (SIGTERM to the given PIDs); `dpkg --configure -a` (when no process is running); and, when there are processes in D state, go to the existing reboot confirmation. Each shows its reason, effect, risk and full command, and requires ticking the "I understand" box before confirming. `apt_fix` reads the host's state again before running, and runs only if the same fix (the same job number or exactly the same set of PIDs) still applies.
- Restart status is APT only: after a check or upgrade, a fixed read-only status command (`/var/run/reboot-required` and `needrestart -r l -b`) runs separately. For a regular account, the whole `sh -c` runs inside sudo, the same as update / upgrade. Upgrade output is not parsed, and a read failure does not affect the main result.
- If an APT upgrade leaves kept back packages, they are recorded in `kept_back`, and the changes are simulated with the read-only `apt-get -s dist-upgrade`; the UI shows a report when the operation ends. `dist-upgrade` is a separate operation that needs confirmation, is APT only, and may install or remove packages. MISF never restarts services. Reboot runs the fixed command `shutdown -r +1`, is APT hosts only, and the UI asks for confirmation twice.
- Packages listed indented under "Not upgrading yet due to phasing:", or the older "The following upgrades have been deferred due to phasing:", in APT output are recorded as that result's `phased`. During an upgrade, the upgrade output is read; during a check, if there are pending updates, the read-only `apt-get -s -q=1 upgrade` (`apt::PREVIEW`; takes no lock, needs no sudo and does not change the system; a failure only leaves `phased` empty) runs separately. It has no column of its own and is parsed again from the saved output on load, so the database schema does not change. The simulated output of a check also contains kept back and `Inst` lines, but only upgrade-type results are parsed into kept back packages and a dist-upgrade plan.
- pacman checks do not use sudo: `checkupdates` syncs a private database in a temporary directory, which avoids the partial upgrades `pacman -Sy` causes. It needs pacman-contrib and fakeroot. Only Linux is supported; BSD and YUM have been removed.
- The sudo password is sent on the SSH channel's standard input, never on the command line. A PTY is on by default (like `ssh -t`).
- Only APT has been tested on real machines. DNF also has automated tests against real containers (`sshtest/dnf/`, dnf 4 on Rocky Linux / AlmaLinux 9; Fedora's dnf5 lists cannot be parsed yet), and pacman and apk each have automated tests against real containers too (`sshtest/pacman/`: Arch Linux; `sshtest/apk/`: apk-tools 3 on Alpine 3.24), but none of them have been tried on real hosts.
- The number of hosts a batch handles at once comes from the preferences (1–32, default 8), with at most 256 hosts per batch, and each host is saved as soon as it finishes. When a host fails, starting new hosts pauses and the user is asked to stop or continue (stopping does not halt hosts already running). The core refuses batches that mix package managers; if the package manager detected at run time differs from the recorded one, that host fails without running.

## LUKSbox encrypted storage

Uses the core / format / VFS libraries of LUKSbox v0.6.1 (pinned to commit `69448f708f1328d672deb595e359579d630cb0b0`); FIDO2 uses a local compatibility copy with a change log that updates dependencies such as P-256 to newer versions. Nothing is mounted as a disk, and no WinFsp or TPM integration is needed. Encryption is AES-256-GCM-SIV; passwords use Argon2id (256 MiB, 3 iterations, 4 lanes). This is not the LUKS2 disk format. See [Dependency Updates and Security Advisories](dependency-updates.md) for versions and why RSA was removed, and [LUKSbox Encrypted Storage Design](luksbox-design.md) for the design and limitations.

- The first launch asks you to create the container: data is written directly from memory, then the container is closed and unlocked again to verify it. If an old `hosts.db` exists, it is kept first and you are then asked whether to delete it; a brand-new profile never produces any plaintext host database file.
- New unlock passwords (when creating and when adding a backup) need at least 8 characters, including at least two of digits, letters and symbols; spaces count only toward length (`vault::passphrase_problem`). Existing keyslots unlock as before.
- After creation, only `hosts.lbx` is read and written; `hosts.lbx.enabled` records that encrypted mode was chosen. The container holds the SQLite database image `/hosts.db`, which is opened only in memory; no plaintext database file is written out. `/hosts.json` inside an old container is converted to `/hosts.db` on the next save, in the same metadata commit.
- If, after unlocking, the database in the container uses an older schema version, you are asked first. Only if you agree is it written back in the new version; cancelling keeps the vault locked and the file unchanged. When locked, on a wrong password or when the container is missing, MISF never falls back to reading a plaintext host database.
- Passwords and Passkeys together have at most 8 slots. Slot names are stored in the host database inside the encrypted container. Revocation: the core forbids revoking the last slot or a slot that does not exist. A revocation is written back to the current container immediately; it does not delete the credential on the authenticator, does not close an unlocked session, and does not invalidate old backups.
- Deleting a plaintext copy handles only that file (deleting `hosts.db` also deletes `hosts.db-journal`), requires a successful unlock, and bypasses the Recycle Bin. This is not a secure wipe.
- `.lbx.header-bak` / `.lbx.meta-bak` are upstream's encrypted recovery mirrors.
- In-place password changes, master key rotation and TPM are not available yet. Idle auto-lock is timed by the UI, which then sends `vault_lock`; see [Architecture](architecture.md#ui-and-background-work).

### Passkey

On Windows, MISF uses its own WebAuthn request interface, and LUKSbox remains responsible for PRF / container key wrapping. Every registration or verification uses a new random challenge and valid UTF-8 client JSON; a fixed 32-byte zero value is never used as JSON. A compatible options version is chosen from `WebAuthNGetApiVersionNumber`, keeping the required user verification; newer APIs enable PRF explicitly. `0x80090027` is shown as a native parameter error, with the API / options versions. After registration, two verifications are required, and the `Fido2HmacSecret` slot is saved only after both return the same PRF result.

The credential ID and the public salt are stored in the LUKSbox slot. The PRF result takes part in wrapping / unwrapping the container master key; the authenticator's private key and the PIN are not stored. The upstream `luksbox.local` RP ID and cross-platform salt conventions are kept, for compatibility with upstream tools.

On Linux, MISF uses the system **libfido2** and a physical CTAP2 security key. Running it needs the matching libfido2 runtime (usually `libfido2-1` on Ubuntu) and hidraw access permissions.

Implementation sources: [LUKSbox FIDO2 documentation](https://luksbox.penthertz.com/docs/keyslots/fido2), [Microsoft WebAuthn API](https://learn.microsoft.com/en-us/windows/win32/api/webauthn/). For the physical testing procedure, see [Passkey Hardware Testing](passkey-testing.md).

## Audit log

Both the GUI and the JSON CLI append operation records to `logs/actions-YYYY-MM-DD.jsonl` in the data directory, one file per **UTC date**, one JSON object per line. Background operations record the start and the success / failure / block separately; a normal exit is recorded too. The log is not kept in the encrypted container.

The only allowed fields are the time, the process PID, a fixed action code, the outcome, the display names of the hosts involved and keyslot numbers. IPs, ports, accounts, passwords, private keys, fingerprints, Passkey credential IDs, PINs, file paths, search strings, form values, remote output and raw errors are not stored. If a display name contains a fragment of that host's known address / credentials, it is masked, and control characters are removed. A background operation does not run if writing its start record fails. The log is plaintext with no tamper protection, and it is not cleaned up automatically yet.

The session LOG (`app/src/session_log.rs`) is a deliberately complete record. It exists only in memory, is gone when the app closes, and is exported as a plaintext file from Settings > LOG. Every remote operation (batch, check, upgrade, connection test, fingerprint, reboot) first writes a title framed by `********`, for example "User ran a batch APT upgrade (3 hosts)". Each host's result is one block, starting with the host name and ending with `END OF <host name>`, containing the host ID, account@address:port, host fingerprint, system, pending / upgraded packages, restart status, errors and raw remote output (the core only replaces passwords in it and removes terminal control characters). Other requests and responses are recorded in full. Only fields named `password`, `sudo_password`, `key_passphrase`, `passphrase`, `private_key` and `pin` are always masked, at any level; `output` in responses is recorded as its length, to avoid duplicating the host blocks. Past 16 MiB, the oldest records are dropped; an export writes a `log_export` audit record. This LOG is separate from the audit log above and not bound by its field limits, so it is written to disk only when the user exports it.

## Isolated test directory

Both the GUI and the JSON CLI support `--debug.dir` (also `--debug.dir <directory>` or `--debug.dir= <directory>`):

```powershell
.\misf.exe --debug.dir="C:\temp\misf-test"
cargo run --locked -p misf -- --debug.dir="C:\temp\misf-test"
.\scripts\run.ps1 --debug.dir="C:\temp\misf-test"
.\scripts\run-debug.ps1
```

`scripts/run-debug.ps1` runs from source in debug mode and by default uses `.test-data/debug-profile` in the project, which git ignores (created automatically if missing). `-Dir <directory>` uses another directory (relative paths are relative to the project root), `-AllowPasskey` adds `--debug.allow-passkey`, and other arguments are passed through to MISF, for example `.\scripts\run-debug.ps1 -Dir C:\temp\misf-test --help`.

```sh
./misf --debug.dir=/tmp/misf-test
```

When set, the host vault, `ui-settings.json` and `logs/` all use that directory, which takes precedence over `MISF_DATA_DIR`. The default user host vault is not read or migrated; if the directory cannot be used, MISF reports an error and never falls back to production data, and the default production data directory cannot be specified. The title and UI keep showing DEBUG.

This mode only allows connections to explicit loopback IPs (`127.0.0.1` / `::1` and so on), and blocks external SSH and all real Passkey registration / verification; encrypted backups can only be exported into the test directory.

For physical testing you can explicitly add **`--debug.allow-passkey`**, which is accepted only together with `--debug.dir`. It allows a real authenticator to be used with the test host vault and may create a credential on the security key; use a test key. The UI keeps showing a DEBUG notice that hardware operations are enabled, and the log records `debug_passkey_enabled`.

## Testing

### Division of work

The program's own behavior is covered by each crate's tests; what actually happens when SSH connects to real hosts is covered by `sshtest/`. The two are maintained separately and not merged.

| Level | Location | Covers | When it runs |
| --- | --- | --- | --- |
| Unit tests | `#[cfg(test)]` in each module | Single functions: command strings, output parsing, failure detection, validation rules, data conversion | `cargo test --workspace`, CI |
| core integration tests | `core/tests/workflow.rs` | core's own flows: connection and authentication, fingerprints, handling sudo prompts, command order, batches and stopping, storage and the host vault, the interactive shell. A loopback mock SSH server returns scripted text, so cases such as split prompts and commands that never finish can be reproduced reliably | `cargo test --workspace`, CI (Ubuntu, Windows), about 1 second |
| UI tests | `app/src/ui/tests.rs` | UI state and screen interaction | `cargo test --workspace`, CI |
| Real host behavior | `sshtest/` | Real sshd, sudo and package managers: upgrades failing partway, dropped connections, package script output and questions, locks, each distribution's actual output. Assertions record MISF's current behavior; gaps are marked GAP | Needs Docker, `#[ignore]`, run manually, not in CI |

Deciding where a new test goes: anything that can be expressed with fixed responses from a mock server is the program's own behavior and belongs in the first three levels; anything that depends on how a real host or a real package manager reacts belongs in `sshtest/`. The mock output in `workflow.rs` is not guaranteed to match real output; `sshtest/` is the reference for real formats.

The name, file and purpose of every test are listed per package manager in [`docs/test/`](test/README.md) ([APT](test/apt-test.md), [DNF](test/dnf-test.md), [pacman](test/pacman-test.md), [apk](test/apk-test.md)); the overview explains how to run only some of them.

### Pre-commit checks

No Docker needed, about 2 minutes:

```powershell
cargo test --locked --workspace
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
```

### Running all tests

`cargo test --workspace` skips tests marked `#[ignore]`; currently only the real container tests in `sshtest/` are of this kind. To include them, start Docker first and add `--include-ignored` (about 6 minutes):

```powershell
cargo test --locked --workspace -- --include-ignored
```

A few tests take several minutes (currently one "silent network drop" test per package manager, about 4 minutes each, run one after another, about 15 minutes in total). They only really run when `MISF_SSHTEST_SLOW=1` is set; otherwise they pass immediately and print a note that they were skipped. To run absolutely everything:

```powershell
$env:MISF_SSHTEST_SLOW = '1'
cargo test --locked --workspace -- --include-ignored
Remove-Item Env:MISF_SSHTEST_SLOW
```

In a Linux / macOS shell: `MISF_SSHTEST_SLOW=1 cargo test --locked --workspace -- --include-ignored`.

| What to run | Command |
| --- | --- |
| Regular tests (no containers) | `cargo test --locked --workspace` |
| Everything (with containers) | `cargo test --locked --workspace -- --include-ignored` |
| Only the container tests | `cargo test --locked -p misf-sshtest -- --ignored` |
| Only one package manager's container tests | `cargo test --locked -p misf-sshtest --test apt -- --ignored` (or `--test dnf`, `--test pacman`, `--test apk`) |
| Only one package manager's tests across all levels | See "How to run" in each list: [APT](test/apt-test.md), [DNF](test/dnf-test.md), [pacman](test/pacman-test.md), [apk](test/apk-test.md) |
| Only one crate | `cargo test --locked -p misf-core` (or `-p misf`) |
| Only tests whose names match | Add part of the name at the end of the command, for example `cargo test --locked --workspace sudo` |

Without Docker running, the container tests fail at the image build step; the other tests are not affected. GitHub Actions currently runs only the regular tests.

UI tests are in `app/src/ui/tests.rs`: state logic tests, plus screen tests that send real pointer and keyboard events through `i-slint-backend-testing` (they need a debug build to keep element names, which `app/build.rs` sets up). This test backend is shared by the whole process, so the screen tests are gathered in a single test function, `pages_respond_to_clicks`.

The Rust integration tests start a test SSH server on loopback and verify password / private key login, fingerprints, PTY, sudo, system detection, APT, DNF, pacman and apk checks / upgrades, blocking of package manager mismatches and mixed batches, and the interactive shell (echo, window size, exit, output flow control), without touching real remote hosts.

Package manager failure scenarios (upgrades failing partway, dropped connections, abnormal output, package scripts that draw a screen or wait for an answer, locks held by others) are covered separately by `sshtest/`, with one folder per package manager (each with its own images, tests and documentation) and a shared framework in `sshtest/src/`. Currently there are APT (`sshtest/apt/`, Debian / Ubuntu), DNF (`sshtest/dnf/`, Rocky Linux / AlmaLinux 9), pacman (`sshtest/pacman/`, Arch Linux) and apk (`sshtest/apk/`, Alpine 3.24). Each test starts a real container (sshd, sudo, the package manager, a local package repository), and core checks and upgrades it over SSH. They need Docker and are marked `#[ignore]`; `cargo test --workspace` only compiles them without running them:

```powershell
cargo test -p misf-sshtest -- --ignored
```

For the approach, environment variables, hooking into CI and adding a package manager, see [`sshtest/README.md`](../sshtest/README.md). For each package manager's test items and the gaps the tests found (assertions record current behavior), see the `README.md` in each folder ([APT](../sshtest/apt/README.md), [DNF](../sshtest/dnf/README.md), [pacman](../sshtest/pacman/README.md), [apk](../sshtest/apk/README.md)); the pacman and apk documents also have a "Special behavior" section. These tests are not wired into GitHub Actions yet.

LUKSbox tests use temporary data and cover: refusing host operations without writing plaintext files when no container exists, the length and character-class rules for new passwords, keeping plaintext, confirmed deletion and path restrictions, refusing operations after locking, wrong passwords, multiple keyslots, restarts, encrypted backups, truncated data, corrupted ciphertext and blocking concurrent opens. The Passkey core flow is tested with a mock authenticator, which does not replace verification with a physical USB security key.

## Screen capture

For development screenshots, use `cargo build -p misf --features capture`, set the PNG path with `MISF_SCREENSHOT_TO`, and point to test data with `--debug.dir`. `MISF_OPEN_EDITOR=1` / `MISF_OPEN_SETTINGS=1` / `MISF_OPEN_PASSKEY=1` / `MISF_OPEN_BATCH=1` / `MISF_OPEN_KEYS=1` open the corresponding screen in advance. `MISF_OPEN_MENU=1` (needs `MISF_FIXTURE=1` too) opens the Advanced menu and the right-click copy menu on top of it, `=more` opens the More menu, and `=keys` (with `MISF_OPEN_TERMINAL=shell`) opens the Send keys menu of the terminal's wrench button. `MISF_OPEN_APT_LOCK=1` / `confirm` (needs `MISF_FIXTURE=1` too) opens the package lock diagnosis with a process tree that was actually stuck on a systemd job, or the confirmation step of its first fix; `=add` opens the sidebar + menu for adding a host or group. `MISF_OPEN_SEARCH=1` expands the package table's filter box. `MISF_OPEN_REBOOT=1` / `final` (needs `MISF_FIXTURE=1` too) opens the first step or the final confirmation of the reboot confirmation. `MISF_OPEN_PACKAGES=1` (needs `MISF_FIXTURE=1` too) opens the Packages tool window. `MISF_OPEN_KEPT_BACK=1` (needs `MISF_FIXTURE=1` too) opens the dist-upgrade report with three sample hosts, and `=details` also opens the "dist-upgrade details" window and captures that window. `MISF_OPEN_HISTORY=1` (needs `MISF_FIXTURE=1` too) adds a few sample results and opens the Past operations tool window. `MISF_OPEN_TERMINAL=1` (needs `MISF_FIXTURE=1` too) puts sample output of one round of batch upgrades in the terminal panel, while `MISF_OPEN_TERMINAL=shell` puts in an interactive shell tab showing a nano-like screen; adding `MISF_OPEN_SELECTION=1` selects text spanning two lines in it. A flag is enabled only when explicitly set to `1`. `MISF_OPEN_SETTINGS=about` / `preferences` / `security` / `batch` opens About, or the Appearance & host list / Security / Batch operations page under Preferences, directly (Settings is a separate window, so in this case the Settings window is captured). `MISF_FIXTURE=1` replaces the host vault contents with a few fake hosts, which makes it easier to capture the host page and the batch page. In debug mode the Passkey buttons are disabled, and capture does not operate hardware. Release builds do not enable capture by default.

The UI is drawn with Slint's Skia renderer (text is clearer than with femtovg). At build time, `skia-bindings` downloads prebuilt Skia from rust-skia's GitHub releases page, so the first build needs network access; the full Skia license text is in `licenses/Skia/LICENSE`.

`.daybrake/` holds the briefs, reports and known security issues (`.daybrake/Know.md`) of the DayBrake storage security tests. `.daybrake` is not a misspelling of daybreak; it is intentional.
