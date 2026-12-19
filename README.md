<div align="center">

<img src="assets/icons/misf-128.png" alt="MISF Management Terminal" width="128" height="128">

# MISF Management Terminal

English | [繁體中文](docs/zh-tw/README.md)

</div>

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

[GitHub repository](https://github.com/Sparxilium-Network/MISF-Management-Terminal)

> [!WARNING]
> **This project is still in development. Do not use it in production.**
> Security protections are not yet complete.
>
> Only **APT** (Debian/Ubuntu) has been tested on real hosts; DNF, pacman, apk and other features are not guaranteed to work or to be safe.

MISF is a desktop program for managing package updates on many Linux servers from one place: it connects to hosts over SSH, checks which packages can be updated, and upgrades them after you confirm. The goal is to let you do most update work inside MISF without opening a separate shell; when something needs manual handling, you can open an interactive shell on the host directly in the MISF terminal. No Java, browser or separate management server is required.

- [User Guide](docs/user-guide.md): advanced use such as the terminal and interactive shell, batch operations, organizing the host list, settings and unlock key management.
- [Developer documentation](docs/PROJECT-DEV.md): the entry point to build, architecture and test documentation for developers.

## Download and run

Download the matching archive from [Releases](https://github.com/Sparxilium-Network/MISF-Management-Terminal/releases) on GitHub:

- **Windows**: `MISF-Management-Terminal-windows-x86_64.zip`; extract it and run `misf.exe`.
- **Linux**: `MISF-Management-Terminal-linux-x86_64.tar.gz`; extract it and run `./misf`. A graphical desktop environment is required.

Only pre-releases are available for now. No installation is needed; extract the archive and run it.

## Getting started

1. On first launch, set an unlock password to create the encrypted host vault (see "Protecting your host data" below).
2. Select **+ Add host** on the left and enter the name, address, port and account.
3. Choose how to log in: a password, an imported private key file (Ed25519 or ECDSA; RSA is not supported), or a key already saved in **SSH keys**. For a regular account you can also enter a sudo password; if left blank, the SSH password is used.
4. Before the first connection, open **More** and choose **Host fingerprint** to check and confirm the server's fingerprint. If the fingerprint changes later, the program blocks the connection outright, so you do not connect to an impostor host.
5. Select **Test connection**. The program detects the operating system and package manager automatically, for example "Ubuntu 26.04 · APT". The encryption, host key and login method used for this connection are recorded in the **Connection** tab below the host; if the connection fails, the information obtained before the failure is kept as well.
6. Select **Detect & check updates** to get the list of packages that can be updated. A check never installs anything.
7. After reviewing the list, open **Advanced** and choose **Package upgrade…**, tick the box acknowledging the risk, and run it. The result lists the packages that were upgraded and the packages that still have updates.

Hover over a button that connects to a host or uses sudo for about 1.5 seconds to see the exact commands it will run and a description of the risk; right-click and choose "Copy the commands to run" to copy them.

During checks and upgrades, the **Terminal** at the bottom shows the commands run on the remote host and their output in real time. When you need to run commands on the host yourself (for example, editing a configuration file with `nano`), select **Open shell** in the terminal; see the [User Guide](docs/user-guide.md#interactive-shell) for details.

> [!CAUTION]
> Upgrades change the remote system directly and cannot be rolled back automatically; after a kernel update you must reboot the host yourself. Try upgrades on a test host first, and avoid upgrading every node of the same cluster at once.

### Supported systems

| System | Package manager | Support | Tested on real hosts |
| --- | --- | --- | --- |
| Debian, Ubuntu | APT | Check and upgrade | Tested |
| Fedora, RHEL 8 and later | DNF | Check and upgrade | Not tested; not guaranteed to work or to be safe |
| Arch Linux | pacman | Check and upgrade (the host needs pacman-contrib and fakeroot) | Not tested; not guaranteed to work or to be safe |
| Alpine Linux | apk | Check and upgrade (regular accounts need sudo installed) | Not tested; not guaranteed to work or to be safe |
| Other Linux | — | Connection test only | Not tested |

Only Linux hosts are supported; YUM (CentOS 7 and similar) and BSD are no longer supported. The program detects the package manager automatically; if a host has more than one installed, you can choose one manually in "More > Edit host".

To check or upgrade several hosts at once, organize the host list into groups, or change the appearance and default unlock method, see the [User Guide](docs/user-guide.md).

## Protecting your host data: LUKSbox encryption

Host addresses, accounts, passwords and private keys are **always encrypted** in the LUKSbox host vault. There is no unencrypted mode.

1. On first launch, the program asks you to create the encrypted host vault first; you cannot add or view any host until it exists.
2. The unlock password must be at least 8 characters and contain at least two of digits, letters and symbols (for example `abcd1234`; a symbol is not required). Spaces count toward the length but not as any of the kinds. Backup passwords added later follow the same rule; existing passwords still unlock as before.
3. If the folder contains an unencrypted `hosts.db` left by an older version (or the even older `hosts.json`), its hosts are moved into the encrypted host vault. After verifying that the vault unlocks, the program asks whether to delete the original plaintext file; plaintext backups `hosts.v<N>.bak.db` left when older versions upgraded the database schema are also listed one by one for you to decide.
4. From then on, you must unlock on every launch; select "Lock" to lock at any time. The vault locks automatically after 15 minutes of inactivity; you can change or turn this off in "Settings > Preferences > Security".
5. We recommend adding a backup password or Passkey and exporting an encrypted backup; see the [User Guide](docs/user-guide.md#unlock-keys-and-backups) for the steps.

> [!IMPORTANT]
> If you lose every password and Passkey, the data **cannot be recovered**. Keep a backup password you can retrieve. After revoking or changing keys, export the backup again; old backups can still be opened with the old keys.

Encryption only protects files that are "not unlocked"; it cannot protect a computer that has already been compromised.

## Where data is stored

All data is kept in the `.misf-management` folder in your user directory; the full path is shown in "Settings › About".

- Host vault: `hosts.lbx` (LUKSbox encrypted). An unencrypted `hosts.db` from an older version is read only once, when the encrypted host vault is created, to move its hosts over, and is not used after that.
- Preferences: `ui-settings.json`. It only stores language, appearance, window size and similar settings, contains no credentials, and is not encrypted even though the host vault is.
- Activity log: `logs/`. It records which operations you performed and their results, and contains only the hosts' display names: no IPs, accounts, passwords or remote output. The log is never cleaned up automatically. Do not put sensitive information in host names.

## License

This project is licensed under AGPL-3.0; see [`LICENSE`](LICENSE) for the full text. Third-party licenses are in `THIRD_PARTY_NOTICES.md` and `licenses/`.
