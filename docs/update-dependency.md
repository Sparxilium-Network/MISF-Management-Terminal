# Updating Dependencies

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/update-dependency.md)

This document is the hands-on checklist: follow these steps when you receive a Dependabot PR, want to upgrade a crate manually, or CI fails because of a security advisory. For the background of each dependency, upstream constraints and known exceptions, see [Dependency Updates and Security Advisories](dependency-updates.md).

## Required tools

```powershell
cargo install --locked cargo-deny
cargo install --locked cargo-about --features cli
```

`scripts/licenses.ps1` uses both tools.

## What Dependabot does and does not do

- `.github/dependabot.yml` checks Cargo and GitHub Actions every day. Compatible Cargo updates are combined into one `rust-compatible` group PR; upgrades beyond the current version requirement that need a `Cargo.toml` change get their own PR (for example rfd 0.17 → 0.18).
- No `target-branch` is set, so PRs only target the default branch `main`; `legacy-egui` receives no PRs.
- Dependabot does **not** run `./scripts/licenses.ps1`. Whenever `Cargo.lock` changes, the PR's CI is certain to fail the license list check (`licenses/THIRD_PARTY_LICENSES.html is out of date with Cargo.lock`), so the PR cannot be merged directly.
- Therefore Cargo Dependabot PRs (branches `dependabot/cargo/*`) **do not run CI**: the build job in `build-prerelease.yml` skips them by `github.head_ref`, and the PR only shows skipped checks. Tests and the license check run instead when the update is applied locally (see the steps below), and full CI runs after pushing `main`. PRs that update GitHub Actions versions (`dependabot/github_actions/*`) run CI as usual, to confirm the new Action versions work.

## Applying a Dependabot PR

1. **Check CI**: Cargo Dependabot PRs do not run CI, so go straight to the next step; compatibility is judged by the local checks instead. For other PRs, use `gh pr checks <number>`, then `gh run view --job <job-id> --log-failed` to see the actual error; if it is a build or test failure, deal with that first.
2. **See what changed**: `gh pr diff <number>`. Note every change to `Cargo.toml` and `Cargo.lock`; this is the reference to compare against later.
3. **Read the upstream changes**: for a 0.x minor or major version upgrade, read the release notes (for example `gh api repos/<owner>/<repo>/releases`) and confirm:
   - Whether APIs this project uses have breaking changes (find uses with `grep -rn "<crate>::" app/src core/src`).
   - Whether the MSRV is newer than the current stable toolchain. CI uses `rustup`'s stable.
   - Whether new default features, platform backends or new indirect dependencies were added, and their licenses.
4. **Apply on local `main`**:
   - If the PR changed `Cargo.toml`, first make the same version change by hand.
   - Run `cargo update -p <crate> --precise <version>`; for a group PR, run it once per crate.
5. **Compare the lockfile, the step most likely to go wrong**: `git diff Cargo.lock`. `cargo update -p` often re-resolves unrelated crates along the way; this has actually happened:
   - windows-sys/getrandom were replaced with older versions.
   - bindgen's `syn 3` was replaced with `syn 2`, breaking the bindgen build.
   
   The diff must match exactly what you noted in step 2; revert any extra changes by hand, or edit `Cargo.lock` directly to match the PR. If `git diff HEAD $(git merge-base HEAD <PR branch>) -- Cargo.lock` shows no difference, the local lockfile is the same as the PR's base, and you can take the PR's lockfile directly: `git fetch origin pull/<number>/head:refs/pr-tmp`, `git checkout refs/pr-tmp -- Cargo.lock`, and finally delete the temporary ref with `git update-ref -d refs/pr-tmp`. When done, run `cargo metadata --locked --format-version 1 > $null` to confirm the lockfile is consistent with `Cargo.toml`.
6. **Regenerate the license list**: `./scripts/licenses.ps1`. It first runs `cargo deny check licenses`, then generates `licenses/THIRD_PARTY_LICENSES.html` with cargo-about and writes the hash of `Cargo.lock` to `licenses/THIRD_PARTY_LICENSES.lock-sha256`. If `Cargo.lock` changes again afterwards (for example from the fixes in step 5), run it again.
7. **Full checks**:
   ```powershell
   cargo deny --locked check
   cargo fmt --all -- --check
   cargo clippy --workspace --all-targets --all-features -- -D warnings
   cargo test --workspace
   ```
   The last line of `cargo deny` should be `advisories ok, bans ok, licenses ok, sources ok`.
8. **Record and commit**:
   - Add an entry at the top of `.cowork/verification/workspace-tests.md`: which PRs were applied, the lockfile diff, what was reverted by hand, check results and unverified items.
   - Only `git add` explicit paths, usually `Cargo.lock`, any changed `Cargo.toml`, `licenses/THIRD_PARTY_LICENSES.html`, `licenses/THIRD_PARTY_LICENSES.lock-sha256` and the verification record.
   - Commit messages follow the project convention: English subject, Traditional Chinese body.
9. **Package and try it out**: `.\scripts\package.ps1`, then compare the hash and modification time of `dist\MISF\misf.exe` and `target\release\misf.exe`. Tests only cover logic; for dependencies that involve the UI or system interaction, actually use them in the app, for example:
   - rfd: the file dialogs for import/export and LOG export.
   - russh: connecting to a real host.
   - Slint/winit: windows, fonts and input.
10. **Close the PR after pushing**: once the local commit is pushed to `main`, Dependabot detects that the dependency has been updated and usually closes the PR automatically; if it does not, close it by hand and note which commit applied it. Get the repository owner's approval before pushing.

## Upgrading a crate manually

The steps are the same as above, except there is no PR to compare against:

- After changing the version requirement in `Cargo.toml`, run `cargo update -p <crate> --precise <version>`.
- Use `git diff Cargo.lock` to confirm that only that crate and the dependencies it newly needs changed; revert any other crate that was downgraded or changed version.
- Adding a new dependency is a major decision: discuss it with the owner first, and confirm its license is in the allow list in `deny.toml`.

## Extra work for specific crates

| Crate | Extra work |
| --- | --- |
| Slint | Confirm the license still includes GPL-3.0-only; check whether slint-ui/slint#13655 has been fixed, and once fixed remove `min-height: self.preferred-height` from `widgets.slint`, and `pages_respond_to_clicks` must still pass; check each page's layout with a screenshot build. |
| skia-bindings (Skia) | Update `licenses/Skia/LICENSE` and `licenses/Skia/third_party/`, and update `THIRD_PARTY_NOTICES.md` according to the new Skia's `DEPS` (see [License list](dependency-updates.md#license-list)). |
| russh | Never enable the `key-rsa` (formerly `rsa`) feature; `cargo tree --locked -i rsa` should find nothing. Test by actually connecting to a host. |
| LUKSbox/FIDO2 copy | Keep the protocol test vectors and legacy container unlock tests, and test with a hardware authenticator (see [Passkey Hardware Testing](passkey-testing.md)). |
| winit/AccessKit and other indirect Slint dependencies | After upgrading, check whether the known unmaintained exceptions in `deny.toml` are still needed: if `cargo tree --locked -i <crate>` finds nothing, remove that exception. |

## CI fails because of a security advisory

CI's `check advisories` uses the current RustSec database, so it can fail even when the code has not changed.

1. Find the advisory ID and the affected crate in the CI log, or locally with `cargo deny --locked check advisories`.
2. Use `cargo tree --locked -i <crate>` to find what pulls it in.
3. If there is a patched version: upgrade following the steps above.
4. If there is no patched version: evaluate the impact (which platform, which feature, whether the affected code is actually used), **ask the owner first**, and only after approval add an exception with a reason to `[advisories] ignore` in `deny.toml`, and update the [Known unmaintained advisories](dependency-updates.md#known-unmaintained-advisories) table. Do not add exceptions just to make CI pass.
