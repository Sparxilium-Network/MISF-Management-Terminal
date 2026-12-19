# Passkey Hardware Testing

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/passkey-testing.md)

Use an empty test data directory and a test authenticator. The flow below does not read the default host store; `--debug.allow-passkey` explicitly allows registering real credentials, while the external SSH and backup restrictions stay active. There is no need to reset the key, clear its PIN or delete existing Passkeys.

```powershell
.\misf.exe --debug.dir="C:\temp\misf-passkey-test" --debug.allow-passkey
```

1. Confirm the top of the window shows that real Passkey is enabled ("DEBUG: real Passkey enabled"). After starting with the empty data directory, create the encrypted host store and set a password used only for this test (at least 8 characters, containing two of digits, letters and symbols). Keep it as the fallback unlock method.
2. If you have several USB keys, plug in only the one for this test. Open "Manage unlock keys" → "Add Passkey…". MISF only accepts external FIDO2 security keys and does not support Windows Hello.
3. Complete registration and the two verifications that follow in the native Windows dialog. You may be asked to touch the key or enter the PIN several times; enter the PIN only in the Windows dialog and never send it to the developers. On success, note the slot number shown.
4. Press "Lock", then reopen the host store with "Unlock with Passkey…" and the same authenticator. Restart the test app and verify once more.
5. To test a backup key, unlock with the fallback password, plug in another key, register it to another slot, then verify unlocking with each.
6. After revoking a specific Passkey slot, lock and confirm that key can no longer unlock the current container, while the fallback password and other keys still work. Revoking a slot does not delete the credential on the authenticator, nor does it invalidate old backups.

If something fails, report the step where it happened (registration/first verification/second verification/unlocking again), the authenticator brand/model/firmware and the full error code. New errors include non-sensitive version information such as `WebAuthn API` and `options v`. Do not provide the PIN, private keys, PRF results, host data or the container. The audit log does not record this sensitive content either.

`0x80090027` means Windows rejected the call parameters; check that the client JSON is valid, that every call uses a new challenge, and that the options version and the way PRF is enabled are compatible.

Primary references:

- [Microsoft: WEBAUTHN_CLIENT_DATA](https://learn.microsoft.com/en-us/windows/win32/api/webauthn/ns-webauthn-webauthn_client_data)
- [Microsoft: API and struct versions, PRF parameters](https://github.com/microsoft/webauthn/blob/master/webauthn.h)
