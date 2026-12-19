# LUKSbox Encrypted Storage Design

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/luksbox-design.md)

Uses PentHertz/LUKSbox v0.6.1, pinned to Git commit
`69448f708f1328d672deb595e359579d630cb0b0`; it does not track a floating main.

## Scope

The host store is always kept in a LUKSbox container, with no unencrypted mode; a legacy plaintext host store is only imported when the encrypted host store is created. Containers are created, unlocked, read and written directly through the Rust library, with no mount driver needed, keeping the native Rust UI.

Uses upstream core/format/VFS/FIDO2; the container holds a single SQLite image `/hosts.db` (older containers hold `/hosts.json`, converted on the next save), and its contents, SSH credentials, package results and VFS metadata are all encrypted by upstream. No new container format of our own was designed. Up to 8 password/Passkey keyslots unlock independently of each other, and a specific slot can be revoked; the mount layer is not used. The Apache-2.0 LICENSE and NOTICE are distributed along with it.

## Implementation decisions

- AES-256-GCM-SIV; passwords use upstream Argon2id INTERACTIVE: 256 MiB, t=3, p=4. A new password must be at least 8 characters and contain at least two of digits, letters and symbols, so that an all-digit PIN is not treated as a password able to resist offline guessing.
- Uses the Container/Vfs APIs directly; decryption only goes into memory, no disk is mounted, and container contents are never extracted to plaintext temporary files.
- Upstream's default metadata area is 64 MiB, making the prototype about 64 MiB; MISF sets it to 1 MiB through the thread-local API upstream provides, because there is only one data file. Data contents are stored in encrypted chunks, with serialized data capped at 1024 MiB; on 2026-11-14 testing showed a 1 MiB metadata area can hold a single file of about 1.36 GiB (still writable after repeated rewrites), so existing containers do not need rebuilding.
- Each save creates a new VFS inode, then renames and flushes after writing; a failed session is barred from further reads and writes and must be locked and unlocked again to confirm its state.
- Encryption is mandatory: without a container the core rejects all host operations, and the GUI asks for one to be created at startup. A brand-new profile creates the container directly with an empty database and writes no plaintext file.
- When converting from a legacy plaintext database, the plaintext database is locked first, a temporary encrypted container is created, closed, unlocked again with the password and its data compared; only after verification is the container moved to the real path. The original plaintext file (`hosts.db` or the older `hosts.json`) is kept at first; after startup/unlock the GUI shows its full path and asks whether to delete it, and it is deleted only when the user explicitly confirms and the host store is unlocked.
- The presence of an `.lbx` or the persistent marker `hosts.lbx.enabled` selects encrypted mode; being locked, a wrong password, a damaged file or a missing container all forbid falling back to plaintext storage. The marker contains no host data or keys.
- Windows LockFileEx prevents reading an open container through a second handle. Backups copy the ciphertext through the existing Container handle and commit the new backup file only after syncing, never overwriting an existing file.
- Upstream environment variables that disable file locking, output decrypted metadata or tolerate data overwrites are rejected. Requests that carry passwords are passed through stdin/an in-memory queue, and passwords and serialized decrypted temporary buffers are cleared with zeroize; there is no claim that every temporary copy in the GUI, allocator or operating system has been wiped.

## Known limitations and issues to watch

Upstream is still pre-1.0, states that it has not yet completed a paid third-party audit, and recommends treating the container as a portable copy rather than the only master copy. So the "under development, do not use in production" warning stays, an encrypted backup entry point is provided, and existing data is never destroyed automatically. Upstream's internal audits and tests cannot replace independent security assurance.

There is currently no in-place password change, TPM or master key rotation. Idle auto-lock is timed by the UI, which sends an ordinary `vault_lock` when time is up; the container itself has no timeout mechanism. Create a new encrypted backup after adding or revoking a slot; an old backup holds the keyslot set of its time. Deleting a slot alone does not invalidate an old backup already in an attacker's hands; master key rotation and the backup lifecycle need separate planning. Revoking a slot also does not delete the credential on the authenticator or close an already unlocked session.

Passkey uses Windows WebAuthn/Linux libfido2, requires compatible PRF/hmac-secret, and follows upstream's wrapped slot, RP ID and salt conventions; registration first confirms the PRF is the same twice before writing the header, and at least one slot is always kept. An authenticator that only completed registration or does not support PRF is not treated as an unlock key. Windows uses the system user verification dialog; Linux asks for the PIN each time.

The original plaintext file, legacy directories and external backups may still contain passwords; keeping copies means the whole computer may still hold plaintext. Once unlocked, the data has to be available for SSH, and encryption cannot stop a compromised computer or process from accessing memory. LUKSbox's container recovery mirrors should also be stored safely.

## Testing

MISF's own tests cover rejecting host operations when no container exists, keeping the original file on conversion, rejecting when locked and on a wrong password, restarting, multiple keyslots, unlocking encrypted backups, leaving no old tail when data shrinks, failing on ciphertext tampering, blocking concurrent opening, and refusing to read a kept plaintext copy when the container is missing. Passkey is tested with a mock authenticator for two different keys, a wrong key, cancellation, invalid output, an overlong ID, unlocking after restart and revocation; physical devices are verified separately following [Passkey Hardware Testing](passkey-testing.md).

Low-cost Argon2id parameters are only used in test code; the GUI's real creation and slot additions use the INTERACTIVE parameters.

## Primary sources

- [Upstream pinned version and license](https://github.com/PentHertz/LUKSbox/tree/69448f708f1328d672deb595e359579d630cb0b0)
- [Upstream risk disclaimer](https://github.com/PentHertz/LUKSbox/blob/69448f708f1328d672deb595e359579d630cb0b0/DISCLAIMER.md)
- [Container API](https://github.com/PentHertz/LUKSbox/blob/69448f708f1328d672deb595e359579d630cb0b0/crates/luksbox-format/src/container.rs)
- [VFS and storage commits](https://github.com/PentHertz/LUKSbox/blob/69448f708f1328d672deb595e359579d630cb0b0/crates/luksbox-vfs/src/vfs.rs)
- [Password KDF parameters](https://github.com/PentHertz/LUKSbox/blob/69448f708f1328d672deb595e359579d630cb0b0/crates/luksbox-core/src/kdf.rs)
