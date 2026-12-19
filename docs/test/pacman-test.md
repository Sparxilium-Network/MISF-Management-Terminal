# pacman Test List

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](../zh-tw/test/pacman-test.md)

All tests related to pacman (Arch Linux). For the selection arguments, see the [overview](README.md); for details on the images, the test suite, special behavior and the gaps, see [`sshtest/pacman/README.md`](../../sshtest/pacman/README.md).

## How to run

```powershell
# Unit tests (8: 3 pacman-specific plus 5 shared)
cargo test -p misf-core --lib -- package_manager::pacman package_manager::tests package_manager::operation package_manager::detect
```

```powershell
# core integration tests (2, about 1 second); both names contain pacman, so filter on it directly
cargo test -p misf-core --test workflow -- pacman
```

```powershell
# Real hosts (23, Docker required; about 40 seconds without slow tests)
cargo test -p misf-sshtest --test pacman -- --ignored
```

The base image defaults to `archlinux:latest`. Arch is a rolling release; when the image is rebuilt after a while, pacman's version and output may change.

## Unit tests

| File | Test | What it verifies |
| --- | --- | --- |
| `core/src/package_manager/pacman.rs` | `listing_rows_split_into_versions_and_unknown_text_is_refused` | `checkupdates` lines of the form `name old -> new` are split into three columns, including epochs and the `[ignored]` marker; empty output means no available updates; text such as `==> ERROR:` is judged unparseable |
| | `failures_the_exit_code_hides_are_seen` | `==> ERROR: Cannot fetch updates` is judged as a failed index update; `checkupdates` exit codes 0 and 2 (no available updates) both count as a successful listing; an `error:` line in upgrade output is judged as a failed upgrade |
| | `checks_never_sync_the_system_databases` | Neither of the two commands used for checks contains `pacman -S` or sudo |

There are also 5 tests covering all package managers; see [the overview's shared tests](README.md#unit-tests-covering-all-package-managers).

## core integration tests (`core/tests/workflow.rs`)

These use a loopback mock SSH server and an Arch Linux host (`PACMAN_HOST`).

| Test | What it verifies |
| --- | --- |
| `pacman_checks_without_sudo_or_a_system_sync_and_upgrades_through_sudo` | Checks do not use sudo or sync the system databases (the index update uses a PTY depending on the host settings; the listing does not); the upgrade goes through sudo with a password; upgraded and remaining packages are reported |
| `a_failed_pacman_sync_says_what_the_host_needs_and_lists_nothing` | When the `checkupdates` sync fails, a failure is saved and no packages are listed; the error message mentions that pacman-contrib is needed |

## Real hosts (`sshtest/pacman/`)

Real sshd, sudo, pacman, `checkupdates` and fakeroot. Account column: `Admin` goes through sudo with a password, `Root` runs directly, `Deploy` goes through passwordless sudo. The GAP column lists gaps asserted in the tests; the numbers are valid only within pacman, and their details are in [`sshtest/pacman/README.md`](../../sshtest/pacman/README.md#測試發現的缺口).

### `upgrade.rs`: normal upgrades

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_check_leaves_the_system_databases_alone_and_the_upgrade_goes_through_sudo` | Baseline: the check does not use sudo or touch the system databases; the upgrade goes through sudo and installs dependencies along the way; `backup` config files are kept and a `.pacnew` is created | Admin | |
| `root_upgrades_without_sudo_or_a_terminal_and_has_no_dist_upgrade` | root does not use sudo or a PTY; there is no dist-upgrade | Root | |
| `passwordless_sudo_upgrades_without_a_terminal` | Passwordless sudo can upgrade without a PTY | Deploy | |

### `failures.rs`: failing midway or not starting

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_failing_script_fails_the_run_though_every_package_went_in` | `post_upgrade`/`pre_upgrade` fails: the whole run is saved as failed, but every package was installed | Admin, Root | |
| `one_package_that_cannot_be_installed_blocks_every_upgrade` | One package has unmet dependencies, so none of the upgrade is done | Admin | |
| `a_broken_repository_stops_before_anything_is_listed_or_installed` | The repository database cannot be fetched; nothing is listed or installed; the error does not show the cause | Admin | 1 |
| `a_host_without_checkupdates_or_fakeroot_cannot_be_checked_and_is_told_why` | Without fakeroot or without `checkupdates` the host cannot be checked, and the error explains what to install | Admin | |
| `a_package_file_that_cannot_be_read_fails_the_upgrade_and_changes_nothing` | A package file is missing or truncated; the upgrade fails and no package is changed | Admin, Root | |
| `pacman_killed_half_way_leaves_its_lock_and_later_upgrades_cannot_start` | pacman is killed during the upgrade, leaving `db.lck` behind, and later upgrades cannot start | Admin | 2, 3 |
| `an_upgrade_while_another_pacman_holds_the_lock_fails_and_works_afterwards` | Fails while another pacman holds the lock; the upgrade works after the lock is released | Admin | |

### `output.rs`: output that cannot be trusted as-is

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `garbage_from_a_package_script_is_cleaned_and_does_not_fail_the_upgrade` | Abnormal output such as control characters, non-UTF-8 and unterminated escape sequences | Admin, Root | 4 |
| `a_script_line_that_looks_like_a_pacman_error_fails_an_upgrade_that_worked` | A package script prints a line starting with `error:`, and a successful upgrade is saved as failed | Root | 5 |
| `root_ignores_a_package_script_that_prints_the_sudo_prompt_marker` | root: the sudo prompt marker appears in the output, and no password is sent | Root | |
| `the_marker_after_sudo_took_the_password_reads_as_a_wrong_password` | sudo with a password: the marker appears during the upgrade, is treated as a wrong password, and the connection is closed | Admin | 6 |
| `with_passwordless_sudo_the_marker_is_answered_but_no_script_can_read_it` | Passwordless sudo: MISF answers the marker, but the password cannot reach the package script | Deploy | |

### `prompts.rs`: package scripts that want an answer

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_dialog_cannot_open_on_the_dumb_terminal_and_the_upgrade_goes_on` | `whiptail` cannot open under `TERM=dumb`, and the upgrade continues | Admin, Root | |
| `a_question_on_the_scripts_input_gets_end_of_input_at_once` | A script that runs `read` on standard input gets end of input at once and does not hang | Admin, Root | |
| `a_dialog_drawn_on_the_terminal_keeps_the_upgrade_waiting` | A script draws a dialog on `/dev/tty`, and the upgrade keeps waiting | Admin, Root | 7 |
| `a_question_asked_on_the_terminal_keeps_the_upgrade_waiting` | A script waits for an answer on `/dev/tty`, and the upgrade keeps waiting | Admin, Root | 7 |

### `connection.rs`: connection lost during an upgrade

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_cut_connection_with_a_pty_fails_the_run_while_root_s_pacman_finishes` | The connection drops for root with a PTY: MISF saves a failure, while pacman on the remote side finishes | Root | 8 |
| `a_cut_connection_without_a_pty_leaves_pacman_s_lock_behind` | The connection drops without a PTY: pacman has no time to delete its lock file, leaving `db.lck` behind | Admin, Root | 3 |
| `a_cut_connection_under_sudo_with_a_pty_cuts_the_running_script_short` | The connection drops under sudo with a PTY: the running script is ended, and the package still counts as installed | Admin | 9 |
| `a_silently_dead_link_is_given_up_on_after_minutes_of_keepalives` (slow, about 4 minutes) | The network drops silently, and the run gives up only after about 210 seconds; requires `MISF_SSHTEST_SLOW=1` | Root | 8 |
