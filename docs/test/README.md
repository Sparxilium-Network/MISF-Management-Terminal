# Test Lists Overview

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](../zh-tw/test/README.md)

This folder has one list per package manager. Each list covers every test related to that package manager: which file it is in, the test name, what it verifies, and how to run only those tests. For how the test layers divide the work, see the [development guide](../PROJECT-DEV.md#division-of-work). For full details on the `sshtest/` images, the shared framework and the GAP findings, see [`sshtest/README.md`](../../sshtest/README.md) and the `README.md` in each package manager's folder.

## Lists

| Package manager | List | Unit tests | core integration tests | Real hosts (sshtest) |
| --- | --- | --- | --- | --- |
| APT | [apt-test.md](apt-test.md) | 7 specific | 10 | 18 |
| DNF | [dnf-test.md](dnf-test.md) | 3 specific | 6 (3 shared with APT) | 22 |
| pacman | [pacman-test.md](pacman-test.md) | 3 specific | 2 | 23 |
| apk | [apk-test.md](apk-test.md) | 2 specific | 2 (1 shared with DNF) | 22 |

Each list's unit tests also include the 5 tests under "Shared tests" below that cover all four package managers. Tests that do not belong to any one package manager (authentication, storage, batches, interactive shell and so on) are listed only on this page.

## Running only a subset

How `cargo test` selects tests:

```text
cargo test -p <crate> [--lib | --test <target>] -- [filter…] [--exact] [--ignored] [--list]
```

| Argument | Effect |
| --- | --- |
| `-p <crate>` | Run only one crate: `misf-core`, `misf`, `misf-sshtest` |
| `--lib` | Run only the unit tests in the crate's modules |
| `--test <target>` | Run only one test target: `workflow` (core integration tests), or `apt`, `dnf`, `pacman`, `apk` (sshtest) |
| Filter strings | Written after `--`; you can give several, and a test runs if its name contains any of them. They match against the full name, including the module path, for example `package_manager::apt::tests::kept_back_packages_and_the_dist_upgrade_plan`, `connection::a_cut_connection_fails_the_run_while_the_host_finishes_the_upgrade` |
| `--exact` | The filter string must equal the full name exactly. Tests in `workflow.rs` have no module path, so the full name is the function name |
| `--ignored` | Run only tests marked `#[ignore]`, that is, the sshtest container tests (Docker required) |
| `--list` | Only list which tests would run, without running them |

Name rules for each layer:

| Layer | How to select | Example |
| --- | --- | --- |
| Unit tests | `-p misf-core --lib`, filter by module path | `package_manager::apt`, `package_manager::rpm` |
| core integration tests | `-p misf-core --test workflow`, filter by test name | `pacman`, or `--exact` plus the full name |
| UI tests | `-p misf`, filter by name | `batch` |
| Real hosts | `-p misf-sshtest --test <manager>`, plus `--ignored`; filter by file (module) or name | `connection`, `a_cut_connection` |

Test names in `workflow.rs` have no common package manager prefix (most APT test names do not contain `apt`), so each list gives the full names with `--exact`.

## Example: running only APT

One command per layer (PowerShell). For the names the commands use and a description of each test, see [apt-test.md](apt-test.md).

```powershell
# Unit tests: APT-specific plus those covering all package managers
cargo test -p misf-core --lib -- package_manager::apt reboot:: phased package_manager::tests package_manager::operation package_manager::detect
```

```powershell
# core integration tests: the 10 run against the APT mock host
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
# Real hosts: start Docker first
cargo test -p misf-sshtest --test apt -- --ignored
```

PowerShell passes each element of the array to `cargo` as a separate argument. In a Linux/macOS shell, put the names directly after `--exact`, separated by spaces.

The other package managers work the same way; the commands are in the "How to run" section of each list.

## Narrower scopes

| What to run | Command |
| --- | --- |
| One module of the unit tests | `cargo test -p misf-core --lib -- package_manager::pacman` |
| One category of scenarios for one manager in sshtest | `cargo test -p misf-sshtest --test dnf -- --ignored connection` |
| A single sshtest test | `cargo test -p misf-sshtest --test apk -- --ignored --exact failures::an_index_without_a_trusted_signature_is_refused` |
| A test with the same name across all four managers in sshtest | `cargo test -p misf-sshtest -- --ignored garbage_from_a_package_script` |
| Include slow tests (silent network drop, about 4 minutes per manager) | Set `$env:MISF_SSHTEST_SLOW = '1'` first, then run the commands above; afterwards run `Remove-Item Env:MISF_SSHTEST_SLOW` |
| See what would run first | Add `--list` to the end of any command |

The sshtest base image can be replaced with `MISF_SSHTEST_<MANAGER>_BASE`, for example `MISF_SSHTEST_APT_BASE=ubuntu:26.04`; see [`sshtest/README.md`](../../sshtest/README.md#執行).

## Shared tests

### Unit tests covering all package managers

These 5 tests check all four package managers at once; the "How to run" section of each list includes them.

| File | Test | What it verifies |
| --- | --- | --- |
| `core/src/package_manager/mod.rs` | `ids_round_trip` | Manager codes (`apt`, `dnf`, `pacman`, `apk`) convert to and from enum values; unknown codes and different capitalizations are rejected |
| | `root_never_uses_sudo_and_sudo_always_answers_the_prompt_marker` | root commands never contain sudo; regular account commands always go through the `sudo -S -p` prompt marker; restart status, dist-upgrade and simulation exist only for APT |
| `core/src/package_manager/operation.rs` | `upgrade_errors_are_failures_even_with_zero_exit` | An exit code of 0 with an error line in the manager's own format (APT `E:`, DNF `Error:`, pacman `error:`, apk `ERROR:`) counts as a failure; another manager's error prefix is just text |
| | `only_the_chosen_or_recorded_manager_may_run` | Only the manager the user chose, or the one in the detection record, is run; choosing one not on the host is refused |
| `core/src/package_manager/detect.rs` | `detection_names_the_distribution_and_prefers_the_native_manager` | System detection reads the distribution name and prefers the distribution's native manager |

### core integration tests not tied to a package manager

These tests are in `core/tests/workflow.rs`. They use the APT mock host but verify flows unrelated to the package manager.

| Test | What it verifies |
| --- | --- |
| `imported_private_key_authentication_works` | An imported private key can log in |
| `probe_never_submits_credentials_and_changed_key_blocks_authentication` | Fetching the fingerprint sends no credentials; authentication is refused when the host key has changed |
| `failed_authentication_is_reported_without_package_results` | A failed login reports an error with no package results |
| `repeated_sudo_prompt_fails_without_repeated_password_submission` | When sudo asks again, the run fails at once without resending the password |
| `root_output_printing_the_sudo_marker_gets_no_password_and_no_abort` | When the prompt marker appears in a root command's output, no password is sent and the run is not aborted |
| `batch_runs_each_host_and_saves_per_host_results` | A batch runs host by host and saves each host's results separately |
| `batch_reports_each_host_and_an_abort_skips_hosts_not_started` | A batch reports every host; stopping it skips hosts that have not started |
| `a_stopped_upgrade_is_saved_as_unknown_and_audited_as_cancelled` | A stopped upgrade is saved as "unknown" and recorded as cancelled in the audit log |
| `a_stopped_batch_keeps_finished_hosts_and_marks_running_upgrades_unknown` | A stopped batch keeps the hosts that finished and records running upgrades as unknown |
| `persistence_saves_check_and_resets_trust_when_endpoint_changes` | Check results are saved; the editor cannot overwrite detection results; fingerprint trust is reset when the address or port changes |
| `ssh_apt_results_roundtrip_inside_luksbox_and_remain_cli_compatible` | Check results stored in LUKSbox read back unchanged and remain usable from the CLI |
| `hosts_share_a_stored_key_that_cannot_be_deleted_while_in_use` | Several hosts share one stored key, which cannot be deleted while in use |
| `hosts_are_dragged_between_groups_and_survive_group_deletion` | Hosts are dragged between groups and remain after their group is deleted |
| `an_interactive_shell_echoes_keys_follows_resizes_and_ends` | The interactive shell echoes keys, follows window resizes and ends cleanly |
| `a_shell_stops_reading_while_the_screen_is_behind` | The shell pauses reading while the screen falls behind (flow control) |
| `hosts_saved_for_bsd_or_yum_come_back_linux_and_detected_automatically` | Hosts saved as BSD or YUM by older versions read back as Linux, with the package manager reset to automatic detection |

To run only these: `cargo test -p misf-core --test workflow`, then filter by name (see the argument table above).

### UI tests

`app/src/ui/tests.rs` tests UI state and screen interactions, independent of package manager: `cargo test -p misf`. See the [development guide](../PROJECT-DEV.md#running-all-tests).
