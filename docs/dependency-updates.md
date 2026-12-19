# Dependency Updates and Security Advisories

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/dependency-updates.md)

The committed `Cargo.lock` defines the actual dependency versions; builds and releases always use `--locked`, so dependencies never change during a build. Dependabot checks Actions and Cargo dependencies daily and opens update PRs, which reach a release only after they pass verification and are merged. For the steps to follow when actually updating, see [Updating Dependencies](update-dependency.md); this document records the background and limitations.

## LUKSbox and the FIDO2 compatibility copy

The latest LUKSbox release is still v0.6.1, and its main branch remains at the existing pinned commit. To upgrade
dependencies such as P-256 used by its FIDO2 code, the project added
[`third_party/LUKSbox/luksbox-fido2`](../third_party/LUKSbox/luksbox-fido2/), with its source and change history recorded.
This is a local compatibility modification, not a fixed version released upstream. The container core/format/VFS/PQ
stay on the original pinned source; the encrypted container and key slot formats are unchanged. See the
[change log](../third_party/LUKSbox/PATCHES.md) for details.

## No RSA support

`core/Cargo.toml` references russh with `default-features = false` and does not enable the `key-rsa` (formerly `rsa`) feature,
so the `rsa` crate is not in the dependency tree. Supported keys are Ed25519 and ECDSA
(nistp256/nistp384/nistp521); RSA private keys are rejected both on import and when connecting, and servers that only offer
an RSA host key cannot be connected to.

Since russh 0.66, optional algorithms are controlled by feature flags; `default-features = false` leaves only Ed25519,
Curve25519 and ChaCha20-Poly1305. To keep the algorithm coverage of 0.65, the project also enables
`cipher-aes-cbc`, `cipher-aes-ctr`, `cipher-aes-gcm`, `kex-dh`, `kex-ecdh`, `kex-mlkem`,
`key-ecdsa`, `key-encryption` (reading encrypted private keys) and `hash-sha1`. The
`kex-mlkem-nistp` and `key-mldsa` added in 0.66, and the optional `cipher-3des`, `kex-sntrup` and `key-dsa`, are not enabled.

The Marvin Attack advisory for the `rsa` crate,
[RUSTSEC-2023-0071](https://rustsec.org/advisories/RUSTSEC-2023-0071), has no patched version,
and russh pins its pre-release version exactly. Do not re-enable it for compatibility unless upstream releases a fix and russh allows using it.

Another example of an upstream constraint: `crypto-common 0.1.7` exactly requires
`generic-array =0.14.7`, which cannot be replaced by a lockfile update alone. The LUKSbox container still needs the
AES/Argon2 and other API generations it was built on; the upstream container source is kept as is and has not been rewritten to another cryptographic implementation.

## Known unmaintained advisories

The following advisories only mean the crates are no longer maintained; they are not security vulnerabilities. All of these crates are pulled in indirectly by Slint 1.19.1 and cannot be replaced by this project, so they are recorded as exceptions, with reasons, in `[advisories] ignore` in `deny.toml`. After upgrading Slint or winit, if `cargo tree --locked -i <crate>` no longer finds the crate, remove the corresponding exception.

| Advisory | Crate | Pulled in by | Scope |
|---|---|---|---|
| RUSTSEC-2026-0441 | `pin-utils` | Slint's `spin_on` | All platforms; a small utility for build time and Skia rendering |
| RUSTSEC-2026-0192 | `ttf-parser` | winit → `sctk-adwaita` | Only the window title bar on Linux Wayland |
| RUSTSEC-2026-0371/0370/0372 | `zbus_names`, `zvariant`, `zvariant_derive` | winit → AccessKit → AT-SPI | Only Linux accessibility; merged into zbus 6 |

### chrono (RUSTSEC-2026-0543, temporarily ignored)

[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543) says `chrono` is no longer maintained; all versions are affected and there is no patched version. It differs from the table above: besides being pulled in indirectly by Slint 1.19.1, `chrono` is also used directly for time handling by `misf` (`app/Cargo.toml`) and `misf-core` (`core/Cargo.toml`).

On 2026-11-18 the owner decided to temporarily ignore this advisory in `deny.toml` and deal with it once `chrono` is formally deprecated and the ecosystem has a clear replacement. This is only a temporary exception, not long-term acceptance:

- As long as Slint still pulls in `chrono`, switching this project to another time crate would not make the advisory go away, so the code is not changed for now.
- Later, if Slint drops `chrono`, or `chrono` is formally marked deprecated with a recommended replacement crate, evaluate replacing the time handling in `misf` and `misf-core`; once replaced and `cargo tree --locked -i chrono` confirms the crate is gone, remove the exception from `deny.toml`.
- If a security vulnerability advisory for `chrono` appears in the meantime (not just unmaintained), this exception does not apply and it must be evaluated separately.

## Maintenance checks

- You can run `cargo update --verbose`, `cargo tree --locked -i crypto-bigint`
  and `cargo audit`; `cargo tree --locked -i rsa` should find nothing.
- `cargo deny --locked check` should pass entirely. CI runs `check licenses` and `check advisories`; if either fails, nothing is released.
- The advisory check uses the current RustSec database, so new advisories can make CI fail even when the code has not changed. Evaluate first: if there is a patched version, upgrade; if not, confirm the impact before adding an exception with a reason to `deny.toml`. Do not add exceptions just to make CI pass.
- When updating a single crate with `cargo update -p <crate> --precise <version>`, cargo may re-resolve other unrelated crates along with it; before committing, check that the `Cargo.lock` diff contains only the expected changes.
- When updating the compatibility copy, keep the protocol test vectors and the legacy container unlock tests, so compatibility is not judged by security scan results alone; and test again with a hardware authenticator (see [Passkey Hardware Testing](passkey-testing.md)).

## License list

After updating `Cargo.lock`, run `./scripts/licenses.ps1`: it first uses `cargo deny check licenses`
to confirm, according to `deny.toml`, that all dependency licenses are compatible with AGPL-3.0, then regenerates
`licenses/THIRD_PARTY_LICENSES.html` with cargo-about; commit the generated file. The list records the hash of the
`Cargo.lock` it was built from; on a mismatch, `scripts/package.ps1` (including in CI) refuses to package. Dual-licensed crates follow the
order in `about.toml` and prefer MIT (with each crate's copyright lines, and no NOTICE obligation); crates currently taken only under
Apache-2.0 have no NOTICE files, and the LUKSbox NOTICE is included separately in `licenses/LUKSbox/`.
When upgrading Slint, confirm its license options still include GPL-3.0-only; the `min-height: self.preferred-height` on `Body`/`Notice`/`Heading`/`Mono` in `widgets.slint` works around the wrapped-text height regression in 1.18.1 (slint-ui/slint#13655) and can be removed once a newer version fixes it, after which the reboot dialog check in `pages_respond_to_clicks` must still pass; also confirm that the Windows/Linux builds do not embed Slint's own fonts as well (the Inter font in `i-slint-common` is currently embedded only on wasm/QNX); the UI font is the project's own Noto Sans TC. Skia is downloaded as prebuilt binaries by `skia-bindings`; when upgrading, update `licenses/Skia/LICENSE` (taken from `LICENSE_SKIA` in the build output), and, according to the versions pinned in the new Skia's `DEPS`, update the full license texts of each component in `licenses/Skia/third_party/` and the table in `THIRD_PARTY_NOTICES.md`. Which components are actually compiled in can be confirmed from symbols in `skia.lib` (for example `png_create_read_struct`, `jpeg_read_header`, `XML_ParserCreate`, `wuffs_gif`, `D3D12MA`).
