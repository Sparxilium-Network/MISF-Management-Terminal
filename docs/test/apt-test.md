# APT Test List

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](../zh-tw/test/apt-test.md)

All tests related to APT (Debian/Ubuntu). For the selection arguments, see the [overview](README.md); for details on the images, the test suite and the gaps, see [`sshtest/apt/README.md`](../../sshtest/apt/README.md).

## How to run

```powershell
# Unit tests (12: 7 APT-specific plus 5 shared)
cargo test -p misf-core --lib -- package_manager::apt reboot:: phased package_manager::tests package_manager::operation package_manager::detect
```

```powershell
# core integration tests (10, about 1 second)
$apt = @(
  'password_pty_sudo_and_packages_work_end_to_end'
  'sudo_upgrade_reports_installed_and_held_back_packages'
  'root_upgrade_runs_without_sudo'
  'root_check_executes_apt_without_sudo'
  'regular_accounts_read_restart_status_through_sudo'
  'dist_upgrade_runs_only_its_own_command_and_clears_kept_back_packages'
  'reboot_runs_one_fixed_command_and_only_on_apt_hosts'
  'failed_index_update_never_starts_an_upgrade'
  'apt_update_failure_never_lists_stale_packages'
  'malformed_store_is_preserved_and_unparseable_apt_output_is_not_success'
)
cargo test -p misf-core --test workflow -- --exact @apt
```

```powershell
# Real hosts (18, Docker required; about 45 seconds without slow tests)
cargo test -p misf-sshtest --test apt -- --ignored
```

The base image defaults to `debian:13`. To use Ubuntu: `$env:MISF_SSHTEST_APT_BASE = 'ubuntu:26.04'`.

## Unit tests

| File | Test | What it verifies |
| --- | --- | --- |
| `core/src/package_manager/apt.rs` | `listing_rows_split_into_versions_and_unknown_text_is_refused` | Each line of `apt list --upgradable` is split into name, current version and candidate version; unrecognized text is not treated as a package, and the whole list is judged unparseable |
| | `failed_repositories_are_seen_even_with_zero_exit` | When `apt-get update` exits with 0 but a repository could not be fetched, the index update is still judged failed |
| | `kept_back_packages_and_the_dist_upgrade_plan` | Reads the packages kept back after an upgrade, and the upgrade, install and remove plan from the dist-upgrade simulation |
| | `phased_upgrades_are_read_under_old_and_new_wording` | Phased updates are read under both the old and the new APT wording |
| | `restart_status_reads_reboot_required_and_needrestart_batch_output` | Reads kernel and service restart status from `/var/run/reboot-required` and `needrestart -b` |
| `core/src/reboot.rs` | `root_reboots_directly_and_others_answer_the_sudo_marker` | Reboot command: root runs it directly, regular accounts go through the sudo prompt marker |
| `core/src/sqlite.rs` | `a_check_reads_back_phased_packages_but_no_dist_upgrade_plan` | Phased packages in check results read back after being stored in SQLite; a check carries no dist-upgrade plan |

There are also 5 tests covering all package managers; see [the overview's shared tests](README.md#unit-tests-covering-all-package-managers).

## core integration tests (`core/tests/workflow.rs`)

These use a loopback mock SSH server and a Debian 13 host (`APT_HOST`) that replies with scripted APT output.

| Test | What it verifies |
| --- | --- |
| `password_pty_sudo_and_packages_work_end_to_end` | The system, algorithms and fingerprint reported by the connection test; the check lists available updates and phased packages; index update and restart status go through sudo with a PTY; the output contains no password, prompt marker or control characters; the commands run match those listed on the confirmation screen |
| `sudo_upgrade_reports_installed_and_held_back_packages` | Upgrade through sudo: reports upgraded and kept-back packages, and simulates a dist-upgrade plan (without making changes) |
| `root_upgrade_runs_without_sudo` | A root upgrade does not use sudo |
| `root_check_executes_apt_without_sudo` | A root check does not use sudo |
| `regular_accounts_read_restart_status_through_sudo` | Regular accounts read restart status through sudo |
| `dist_upgrade_runs_only_its_own_command_and_clears_kept_back_packages` | dist-upgrade runs only its own command, and nothing is kept back afterwards; with nothing kept back, no simulation runs; on a DNF host it is not supported and stops before touching packages |
| `reboot_runs_one_fixed_command_and_only_on_apt_hosts` | Reboot runs only one fixed command; root does not use sudo; DNF hosts are refused |
| `failed_index_update_never_starts_an_upgrade` | No upgrade runs when the index update fails |
| `apt_update_failure_never_lists_stale_packages` | A stale list of available updates is not shown when the index update fails |
| `malformed_store_is_preserved_and_unparseable_apt_output_is_not_success` | A corrupted host store keeps the original file; unparseable APT output does not count as success |

`batches_reject_mixed_or_undetected_package_managers` also uses an APT host; it is listed in the [DNF list](dnf-test.md).

## Real hosts (`sshtest/apt/`)

Real sshd, sudo, apt, dpkg, debconf and needrestart. Account column: `Admin` goes through sudo with a password, `Root` runs directly, `Deploy` goes through passwordless sudo. The GAP column lists gaps asserted in the tests; the numbers are valid only within APT, and their details are in [`sshtest/apt/README.md`](../../sshtest/apt/README.md#測試發現的缺口).

### `upgrade.rs`: normal upgrades

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_clean_upgrade_through_sudo_reports_packages_and_the_reboot_request` | Baseline: check, upgrade, real needrestart output, `reboot-required` | Admin | |
| `questions_apt_would_ask_are_answered_without_anyone_there` | Critical debconf questions take their defaults and conffiles changed by the administrator are kept, with no prompts shown | Admin | |
| `kept_back_packages_get_a_simulated_plan_and_a_dist_upgrade_installs_them` | `upgrade` keeps packages back, a dist-upgrade plan is simulated, then dist-upgrade installs them | Admin | |

### `failures.rs`: failing midway or not starting

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_failing_package_script_fails_the_upgrade_and_leaves_it_half_configured` | postinst fails: one package completes, one stays half-configured; a later check makes it look up to date | Admin, Root | 1 |
| `a_broken_repository_stops_before_anything_is_listed_or_installed` | The repository index cannot be fetched; nothing is listed or installed | Admin | |
| `a_package_file_that_cannot_be_fetched_fails_the_upgrade_and_changes_nothing` | A package file is missing or truncated; the upgrade fails and no package is changed | Admin, Root | |
| `dpkg_killed_half_way_fails_the_upgrade_and_the_damage_is_not_seen_again` | dpkg is killed during the upgrade; a later check does not show the damage | Admin | 1 |
| `an_upgrade_while_another_apt_holds_the_lock_fails_and_works_afterwards` | Fails while another apt holds the lock; the upgrade works after the lock is released | Admin | |

### `output.rs`: output that cannot be trusted as-is

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `garbage_from_a_package_script_is_cleaned_and_does_not_fail_the_upgrade` | ANSI colors, window titles, `\r` progress, non-UTF-8, NUL, backspace, a 100,000-character line, unterminated escape sequences | Admin, Root | 2 |
| `a_script_line_that_looks_like_an_apt_error_fails_an_upgrade_that_worked` | A package script prints a line starting with `E:`, and a successful upgrade is saved as failed | Root | 3 |
| `root_ignores_a_package_script_that_prints_the_sudo_prompt_marker` | root: the sudo prompt marker appears in the output, and no password is sent | Root | |
| `the_marker_after_sudo_took_the_password_reads_as_a_wrong_password` | sudo with a password: the marker appears during the upgrade, is treated as a wrong password, and the connection is closed | Admin | 4 |
| `with_passwordless_sudo_the_marker_gets_the_password_typed_into_the_script` | Passwordless sudo: the marker is taken as a sudo prompt and the password is sent into the package script (with and without a PTY) | Deploy | 5 |

### `prompts.rs`: package scripts that want an answer

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_dialog_cannot_open_on_the_dumb_terminal_and_fails_at_once` | `whiptail` cannot open under `TERM=dumb` and fails at once | Admin, Root | |
| `a_drawn_dialog_keeps_the_upgrade_waiting_and_outlives_the_stop` | Forcing `TERM=xterm` draws a dialog, and the upgrade keeps waiting; after a stop the remote side is still stuck and holds the lock | Admin, Root | 1, 6, 7 |
| `a_script_waiting_for_an_answer_blocks_until_the_connection_goes` | A script waits on `read` for an answer until the connection ends | Admin, Root | 6, 7 |

### `connection.rs`: connection lost during an upgrade

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_cut_connection_fails_the_run_while_the_host_finishes_the_upgrade` | The connection is cut during the upgrade: MISF saves a failure, while the remote side finishes the upgrade as usual | Admin, Root | 8 |
| `a_silently_dead_link_is_given_up_on_after_minutes_of_keepalives` (slow, about 4 minutes) | The network drops silently, and the run gives up only after about 210 seconds; requires `MISF_SSHTEST_SLOW=1` | Admin | 8 |
