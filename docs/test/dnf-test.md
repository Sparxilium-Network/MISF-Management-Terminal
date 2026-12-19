# DNF Test List

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](../zh-tw/test/dnf-test.md)

All tests related to DNF (Enterprise Linux 9, such as Rocky Linux and AlmaLinux). For the selection arguments, see the [overview](README.md); for details on the images, the test suite and the gaps, see [`sshtest/dnf/README.md`](../../sshtest/dnf/README.md).

## How to run

```powershell
# Unit tests (8: 3 DNF-specific plus 5 shared)
cargo test -p misf-core --lib -- package_manager::dnf package_manager::rpm package_manager::tests package_manager::operation package_manager::detect
```

```powershell
# core integration tests (6, about 1 second)
$dnf = @(
  'sudo_dnf_upgrade_parses_wrapped_rows_and_reports_held_back_packages'
  'recorded_manager_mismatch_and_unsupported_systems_never_touch_packages'
  'batches_reject_mixed_or_undetected_package_managers'
  'chosen_package_manager_overrides_detection_only_when_installed'
  'dist_upgrade_runs_only_its_own_command_and_clears_kept_back_packages'
  'reboot_runs_one_fixed_command_and_only_on_apt_hosts'
)
cargo test -p misf-core --test workflow -- --exact @dnf
```

```powershell
# Real hosts (22, Docker required; about 45 seconds without slow tests)
cargo test -p misf-sshtest --test dnf -- --ignored
```

The base image defaults to `rockylinux/rockylinux:9`. To use AlmaLinux: `$env:MISF_SSHTEST_DNF_BASE = 'almalinux:9'`. Fedora (dnf5) cannot be used for now; see GAP 11 in the sshtest documentation for why.

## Unit tests

DNF list parsing is in `rpm.rs`; `dnf.rs` contains only the commands.

| File | Test | What it verifies |
| --- | --- | --- |
| `core/src/package_manager/dnf.rs` | `listings_print_the_marker_the_parser_splits_on` | Both list commands (root and sudo) print the installed-version marker the parser uses to split sections |
| `core/src/package_manager/rpm.rs` | `rows_survive_wrapping_and_obsoletes_and_pick_installed_versions` | Long names wrapped by `check-update` and the `Obsoleting Packages` section are parsed correctly, with the current version taken from the installed list; a missing marker or an `Error:` line makes the output unparseable |
| | `skipped_repositories_and_exit_codes` | `Ignoring repositories` and `Failed to download metadata` are judged as a failed index update; `check-update` exit codes 0 and 100 both count as a successful listing |

There are also 5 tests covering all package managers; see [the overview's shared tests](README.md#unit-tests-covering-all-package-managers).

## core integration tests (`core/tests/workflow.rs`)

These use a loopback mock SSH server and a Rocky Linux 9.5 host (`DNF_HOST`). The last three also test APT or apk and are listed in the corresponding lists too.

| Test | What it verifies |
| --- | --- |
| `sudo_dnf_upgrade_parses_wrapped_rows_and_reports_held_back_packages` | Upgrade through sudo: parses wrapped package rows and reports upgraded and remaining packages; the index update, both listings and the upgrade go through sudo with a PTY; no apt command runs at all |
| `recorded_manager_mismatch_and_unsupported_systems_never_touch_packages` | When the record says apt but dnf is detected, the run is refused and asks for the connection to be tested again; CentOS 7 with only yum is reported as unsupported; both run detection only |
| `batches_reject_mixed_or_undetected_package_managers` | A batch mixing APT and DNF hosts, or containing a host not yet detected, is refused; a batch of only DNF hosts can be checked and its results saved |
| `chosen_package_manager_overrides_detection_only_when_installed` | Choosing apt on a DNF host where it is not installed is refused, and only detection runs (the first half is apk; see the [apk list](apk-test.md)) |
| `dist_upgrade_runs_only_its_own_command_and_clears_kept_back_packages` | Second half: a DNF host has no dist-upgrade and stops before touching packages (the first half is APT) |
| `reboot_runs_one_fixed_command_and_only_on_apt_hosts` | Second half: a DNF host cannot be rebooted from MISF (the first half is APT) |

## Real hosts (`sshtest/dnf/`)

Real sshd, sudo, dnf and rpm. Account column: `Admin` goes through sudo with a password, `Root` runs directly, `Deploy` goes through passwordless sudo. The GAP column lists gaps asserted in the tests; the numbers are valid only within DNF, and their details are in [`sshtest/dnf/README.md`](../../sshtest/dnf/README.md#測試發現的缺口).

### `upgrade.rs`: normal upgrades

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_clean_upgrade_through_sudo_reports_packages_and_keeps_changed_config` | Baseline: check, upgrade, installing dependencies along the way; config files changed by the administrator are kept, and the new version is saved as `.rpmnew` | Admin | |
| `root_upgrades_without_sudo_or_a_terminal_and_has_no_dist_upgrade` | root does not use sudo or a PTY; DNF has no dist-upgrade | Root | |

### `failures.rs`: failing midway or not starting

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_failing_post_script_is_only_a_line_in_the_output` | A `%post` failure is still saved as success, leaving only a line in the output | Admin | 1 |
| `a_failing_pre_script_fails_the_upgrade_and_the_package_is_offered_again` | `%pre` fails: the transaction is half done, and the failed package is still listed as an available update on the next check | Admin, Root | |
| `one_package_that_cannot_be_installed_blocks_every_upgrade` | One package has unmet dependencies, so none of the upgrade is done | Admin | |
| `a_broken_repository_stops_before_anything_is_listed_or_installed` | Repository metadata cannot be fetched; nothing is listed or installed | Admin | |
| `a_repository_dnf_may_skip_is_missed_by_the_check_and_fails_a_good_upgrade` | A repository with `skip_if_unavailable` set cannot be fetched: the check does not notice, and a successful upgrade is saved as failed | Admin | 2, 3 |
| `a_package_file_that_cannot_be_read_fails_the_upgrade_and_changes_nothing` | A package file is missing or truncated; the upgrade fails and no package is changed | Admin, Root | |
| `dnf_killed_half_way_leaves_a_duplicate_that_is_not_seen_again` | dnf is killed during the upgrade, leaving old and new versions side by side, which is not seen afterwards | Admin | 4, 5 |
| `an_upgrade_waits_for_another_dnf_to_release_the_lock` | While another dnf holds the lock, the upgrade queues and waits, then completes | Admin | |

### `output.rs`: output that cannot be trusted as-is

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `garbage_from_a_package_script_is_cleaned_and_does_not_fail_the_upgrade` | Abnormal output such as control characters, non-UTF-8 and unterminated escape sequences | Admin, Root | 6 |
| `a_script_line_that_looks_like_a_dnf_error_fails_an_upgrade_that_worked` | A package script prints a line starting with `Error:`, and a successful upgrade is saved as failed | Root | 3 |
| `root_ignores_a_package_script_that_prints_the_sudo_prompt_marker` | root: the sudo prompt marker appears in the output, and no password is sent | Root | |
| `the_marker_after_sudo_took_the_password_reads_as_a_wrong_password` | sudo with a password: the marker appears during the upgrade, is treated as a wrong password, and the connection is closed | Admin | 7 |
| `with_passwordless_sudo_the_marker_is_answered_but_no_script_can_read_it` | Passwordless sudo: MISF answers the marker, but rpm gives scripts no standard input, so the password cannot reach the script | Deploy | |

### `prompts.rs`: package scripts that want an answer

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_dialog_cannot_open_on_the_dumb_terminal_and_the_upgrade_goes_on` | `whiptail` cannot open under `TERM=dumb`, and the upgrade continues (the `%post` failure leaves only a line) | Admin, Root | 1 |
| `a_question_on_the_scripts_input_gets_end_of_input_at_once` | A script that runs `read` on standard input gets end of input at once and does not hang | Admin, Root | |
| `a_dialog_drawn_on_the_terminal_keeps_the_upgrade_waiting` | A script draws a dialog on `/dev/tty`, and the upgrade keeps waiting | Admin, Root | 8 |
| `a_question_asked_on_the_terminal_keeps_the_upgrade_waiting` | A script waits for an answer on `/dev/tty`, and the upgrade keeps waiting | Admin, Root | 8 |

### `connection.rs`: connection lost during an upgrade

| Test | Scenario and verification | Account | GAP |
| --- | --- | --- | --- |
| `a_cut_connection_fails_the_run_while_root_s_dnf_finishes_the_upgrade` | The connection drops during a root upgrade: MISF saves a failure, while dnf on the remote side finishes | Root | 9 |
| `a_cut_connection_under_sudo_with_a_pty_cuts_the_running_script_short` | The connection drops under sudo with a PTY: the running script is ended, and the package still counts as installed | Admin | 10 |
| `a_silently_dead_link_is_given_up_on_after_minutes_of_keepalives` (slow, about 4 minutes) | The network drops silently, and the run gives up only after about 210 seconds; requires `MISF_SSHTEST_SLOW=1` | Root | 9 |
