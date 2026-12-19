# apk Test List

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](../zh-tw/test/apk-test.md)

All tests related to apk (Alpine Linux). For the selection arguments, see the [overview](README.md); for details on the images, the test suite, special behavior and the gaps, see [`sshtest/apk/README.md`](../../sshtest/apk/README.md).

## How to run

```powershell
# Unit tests (7: 2 apk-specific plus 5 shared)
cargo test -p misf-core --lib -- package_manager::apk package_manager::tests package_manager::operation package_manager::detect
```

```powershell
# core integration tests (2, about 1 second)
$apk = @(
  'apk_upgrades_as_root_and_an_unfetched_index_fails_despite_exit_zero'
  'chosen_package_manager_overrides_detection_only_when_installed'
)
cargo test -p misf-core --test workflow -- --exact @apk
```

```powershell
# Real hosts (22, Docker required; about 70 seconds without slow tests)
cargo test -p misf-sshtest --test apk -- --ignored
```

The base image defaults to `alpine:3.24` (apk-tools 3). apk-tools 2 has not been tested.

## Unit tests

| File | Test | What it verifies |
| --- | --- | --- |
| `core/src/package_manager/apk.rs` | `listing_rows_split_into_versions_and_unknown_text_is_refused` | Each line of `apk list --upgradable` is split into name, architecture, current version and candidate version, skipping `WARNING:` lines; empty output means no available updates; `ERROR:` or a line missing `[upgradable from: …]` is judged unparseable |
| | `unreadable_indexes_are_failures_even_with_zero_exit` | An index that cannot be opened, a failed fetch and `N errors;` are all judged as a failed index update (even when `apk update` exits with 0); an `ERROR:` line in upgrade output is judged as a failed upgrade |

There are also 5 tests covering all package managers; see [the overview's shared tests](README.md#unit-tests-covering-all-package-managers).

## core integration tests (`core/tests/workflow.rs`)

These use a loopback mock SSH server and an Alpine 3.24 host (`APK_HOST`). This mock host has both apt and apk installed.

| Test | What it verifies |
| --- | --- |
| `apk_upgrades_as_root_and_an_unfetched_index_fails_despite_exit_zero` | A root upgrade does not use sudo and reports upgraded and remaining packages; when the index cannot be fetched, a failure is saved even with exit code 0, and nothing is listed or upgraded |
| `chosen_package_manager_overrides_detection_only_when_installed` | First half: detection prefers apt, but when the user chooses apk, apk's commands run; the detection result is still recorded as apt (the second half is DNF; see the [DNF list](dnf-test.md)) |

## Real hosts (`sshtest/apk/`)

Real sshd, sudo and apk. Account column: `Admin` goes through sudo with a password, `Root` runs directly, `Deploy` goes through passwordless sudo. The GAP column lists gaps asserted in the tests; the numbers are valid only within apk, and their details are in [`sshtest/apk/README.md`](../../sshtest/apk/README.md#測試發現的缺口).

### `upgrade.rs`: normal upgrades

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_clean_upgrade_through_sudo_reports_packages_and_keeps_changed_config` | Baseline: check, upgrade, installing dependencies along the way; config files changed by the administrator are kept, and the new version is saved as `.apk-new` | Admin | |
| `root_upgrades_without_sudo_or_a_terminal_and_has_no_dist_upgrade` | root does not use sudo or a PTY; there is no dist-upgrade | Root | |
| `passwordless_sudo_lists_without_sudo_and_upgrades_through_it` | Passwordless sudo: the index update and upgrade go through sudo, the listing does not | Deploy | |

### `failures.rs`: failing midway or not starting

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_failing_script_fails_the_run_though_every_package_went_in` | `post-upgrade`/`pre-upgrade` fails: the whole run is saved as failed, but every package was installed | Admin, Root | |
| `one_package_that_cannot_be_installed_blocks_every_upgrade` | One package has unmet dependencies, so none of the upgrade is done | Admin | |
| `a_missing_index_stops_before_anything_is_listed_or_installed` | The repository index cannot be opened (`apk update` exits with 0); both the check and the upgrade are saved as failed | Admin | |
| `an_index_without_a_trusted_signature_is_refused` | An index without a trusted signature is saved as failed, and nothing is installed | Root | |
| `apk_killed_half_way_fails_the_run_and_the_next_upgrade_finishes` | apk is killed during the upgrade: nothing from this run is recorded, and the next upgrade redoes everything | Admin | 6 |
| `while_another_apk_holds_the_lock_not_even_a_check_can_run` | While another apk holds the lock, even a check fails; the lock is released with the process, and the upgrade works afterwards | Admin | |
| `a_package_file_that_cannot_be_read_fails_the_upgrade_after_the_others_went_in` | A package file is missing: the packages before the missing file are installed, and the rest are listed as available updates again; a truncated package file changes nothing | Admin, Root | |

### `output.rs`: output that cannot be trusted as-is

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `garbage_from_a_package_script_is_cleaned_and_does_not_fail_the_upgrade` | Abnormal output such as control characters, non-UTF-8 and unterminated escape sequences | Admin, Root | 2 |
| `a_script_line_that_looks_like_an_apk_error_is_only_text` | A package script prints an `ERROR:` line; apk prefixes script output with `* `, so it is not misjudged | Root | |
| `root_ignores_a_package_script_that_prints_the_sudo_prompt_marker` | root: the sudo prompt marker appears in the output, and no password is sent | Root | |
| `the_marker_after_sudo_took_the_password_reads_as_a_wrong_password` | sudo with a password: the marker appears during the upgrade, is treated as a wrong password, and the connection is closed | Admin | 1 |
| `with_passwordless_sudo_the_marker_is_answered_but_no_script_can_read_it` | Passwordless sudo: MISF answers the marker, but apk gives scripts no input, so the password cannot reach the script | Deploy | |
| `a_question_on_the_scripts_input_gets_end_of_input_at_once` | A script that runs `read` on standard input gets end of input at once and does not hang | Admin, Root | |

### `prompts.rs`: package scripts that want an answer

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_dialog_cannot_open_without_a_terminal_type_and_the_upgrade_goes_on` | Without `TERM`, `whiptail` cannot open, and the upgrade continues | Admin, Root | |
| `a_dialog_drawn_on_the_terminal_keeps_the_upgrade_waiting_and_is_asked_again` | A script draws a dialog on `/dev/tty`, and the upgrade keeps waiting; after a stop, the next upgrade gets stuck at the same place again | Admin, Root | 4 |
| `a_question_asked_on_the_terminal_keeps_the_upgrade_waiting` | A script waits for an answer on `/dev/tty`, and the upgrade keeps waiting | Admin, Root | 4 |

### `connection.rs`: connection lost during an upgrade

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_cut_connection_fails_the_run_while_root_s_apk_finishes_the_upgrade` | The connection drops without a PTY: MISF saves a failure, while apk on the remote side finishes | Root | 5 |
| `a_cut_connection_with_a_pty_ends_apk_and_the_whole_upgrade_is_offered_again` | The connection drops with a PTY: apk ends at once without recording anything, and the whole upgrade is listed as available again | Admin, Root | 3 |
| `a_silently_dead_link_is_given_up_on_after_minutes_of_keepalives` (slow, about 4 minutes) | The network drops silently, and the run gives up only after about 210 seconds; requires `MISF_SSHTEST_SLOW=1` | Root | 5 |
