# User Guide

> Last modified: 2026-12-19 | Base commit: `8f5d6d6`

English | [繁體中文](zh-tw/user-guide.md)

> [!WARNING]
> Only **APT** (Debian/Ubuntu) has been tested on real hosts; DNF, pacman, apk and other features are not guaranteed to work or to be safe.

This document covers advanced use of MISF. For downloading, first use and the basics of the encrypted host vault, see the [README](../README.md).

On the host page, the three operations that change the host (package upgrade, APT dist-upgrade, reboot) are in the **Advanced** menu; the **More** menu on the right holds Host fingerprint, Reload, Edit host and Delete host. A menu closes when you choose an item or click outside it. The card in the top-right corner of the host page shows Available updates, Phased, Check status and Last checked, and the line below it shows account@address, system, package manager and login method; choose which of these to show under "Host page" in "Settings > Preferences > Appearance & host list".

Above the tables in the "Packages" and "Upgraded packages" tabs is a magnifying glass. Selecting it shows a filter box for filtering by package name; selecting it again clears the filter and hides the box.

When you hover over a button or menu item that changes or reads the remote host (Test connection, check, upgrade, dist-upgrade, reboot and the matching batch buttons), it shows the commands that will run on the remote host, what they do and their risk. Right-click one of these buttons or menu items and choose "Copy the commands to run" (close the context menu with Esc or by clicking outside it) to copy the commands to the clipboard, so you can check them yourself or run them manually on the host. What is copied is the exact command text MISF sends; for a regular account the commands include `sudo -S`, so when you run them manually sudo asks for the password in the terminal. The context menu cannot be opened while a button is disabled.

**pacman and apk hosts**:

- On pacman (Arch Linux), the check uses `checkupdates` to sync a private copy of the package database in a temporary directory. It does not run `pacman -Sy` (Arch does not support syncing without upgrading) and needs no sudo; the host must have `pacman-contrib` and `fakeroot` installed, or the check fails with a hint. The upgrade runs `pacman -Syu`, which syncs and upgrades the whole system.
- apk (Alpine Linux) ships only doas by default, and doas cannot read a password from standard input; accounts other than root need sudo installed. When apk cannot fetch an index or does not trust its signature it only prints a warning, but MISF still treats it as a failed index update.

BSD hosts saved by older versions, and hosts set to YUM or detected as YUM/pkg, are switched back to Linux and "Detect automatically" when loaded, and are detected again on the next operation; if the host has no supported package manager, MISF says so.

**How the sudo password is sent**: for a regular account, commands run with `sudo -S`, and MISF writes the password to sudo only when sudo asks for it, at most once per command. MISF decides that sudo is asking for a password by looking for a fixed prompt string in the output, so:

- Commands for a **root account** do not go through sudo, and MISF sends no password at all; a prompt string in the output is ignored.
- **Accounts with passwordless sudo (`NOPASSWD`)**: sudo never asks for a password, but if a package's install script (already running as root) deliberately prints the same prompt string during an upgrade, MISF sends it the sudo password; if the sudo password field is blank, hosts that log in with a password send the SSH login password instead. For such accounts, we recommend logging in with a private key and leaving the sudo password field blank, so there is no password to send (in that case, if the prompt string appears in the output, the operation fails and explains that a sudo password is needed; if this happens during an upgrade, the upgrade is stopped).

The status bar at the bottom of the window shows the result of the most recent operation. Select the clock icon on the narrow strip at the far left of the window to open "Past operations" at the bottom of the page. It lists the results and errors of this run from newest to oldest (with times; results for a single host are marked with the host name). Select it again to collapse it. Progress messages are not listed. The list is kept only in memory (up to 200 entries) and is cleared when you close the program or lock the host vault; when you need the full record, export it from "LOG" in settings.

### Stopping a running operation

While a check, upgrade, dist-upgrade, batch operation or connection test is running, a red **Stop** appears on the right of the status bar. A reboot cannot be stopped: once the command is sent, the reboot is already scheduled.

- Stopping immediately drops this operation's SSH connection, and commands still running on the remote host are ended with it.
- **Checks and connection tests**: they stop as soon as you select it, without asking. Packages on the host do not change, and the last results are kept.
- **Upgrades and dist-upgrades (including batches)**: a confirmation dialog appears first. When an upgrade is stopped, the remote apt/dpkg may be left half-way, and you then need to log in to the host and run `sudo dpkg --configure -a` to repair it. Stopped hosts are marked "result unknown" and saved, so you can still see this after a restart.
- **Batch operations**: results for hosts that have finished are already saved; hosts that are running are stopped; hosts that have not started do not run. The status bar lists how many succeeded, failed, were stopped while running, and were not run.
- Stopping carries the same risk as closing the program; it just does not require closing the whole program. For a stuck upgrade, we recommend logging in to the host to check its state first, then deciding whether to stop.

If you select **Lock** in the title bar while an operation is running: if the operation can be stopped, you are asked to choose "Lock when it ends" or "Stop and lock"; other operations (such as reboot) are short, so the vault locks automatically once they end. Idle auto-lock still never stops an operation; see [Settings](#settings).

If you close the main window while an operation is running (the status bar shows "Working…"), you are asked first whether to close anyway. Closing immediately drops the SSH connections: if an upgrade is running, the remote apt/dpkg may be left half-way and you will need to log in to the host and run `sudo dpkg --configure -a` to repair it, so we recommend waiting for the operation to finish before closing. Results for hosts that have finished in a batch are already saved.

If a background worker ends unexpectedly (a program error), the status bar does not stay stuck at "Working…": it shows an error, hosts that were being upgraded are marked "result unknown" (the remote side may have partly run; log in to check), and the error message lists these hosts' names. This mark is saved to the host vault, so you can still see it after a restart; if saving fails, the error message says so, so note the names first. Then restart MISF before continuing.

### Toolbar and terminal

The main window has no system title bar; the top row is the title bar. On the left are commands such as "Settings", "Lock" and "SSH keys" (like an IDE menu bar, they highlight only when the mouse is over them); on the right are minimize, maximize/restore and close. The host vault's encryption and file location are in "Settings › About". Drag an empty part of the title bar to move the window, and double-click it to maximize or restore; drag the window's edges or corners to resize it. Selecting close while an operation is running also asks first.

At the far left of the window is a narrow strip; the three icons at its bottom open the tool windows at the bottom of the page: **Terminal**, **Packages** (box) and **Past operations** (clock). Select an icon to open its window; the icon of the open window is blue. Select it again, or select **-** in the top-right corner of the tool window, to collapse it. They share the same place at the bottom of the page, only one is open at a time, and they share the same height.

**Packages** shows the selected host's package list, upgraded packages, restart status, command output and connection information; its title is "Packages on host name". Selecting another host (in the sidebar or the batch table) switches its content.

When a check, upgrade, dist-upgrade or reboot (single host or batch) starts, the view switches to the **Terminal** automatically. It shows, in real time, the commands MISF runs on the remote host (blue bold lines starting with `$`) and their output, with one tab per host. The dot before a tab shows its status: gray waiting, blue running, green done, red failed; a light gray name means the batch was stopped before that host started. When each host finishes, a line "[Done]" or "[Failed] reason" is added.

- Operation tabs are read-only; you cannot type commands in them. Passwords, sudo passwords and private keys are masked as `[已隱藏]` before they are shown.
- Output is shown line by line, and each redraw of a progress bar (`\r`) is shown immediately as a new line. Lines too wide for the screen are shortened with "…"; to see everything, select **Copy** (copies all the text in the current tab), or look at the "Command output" tab of the result after the operation finishes.
- When a single line is longer than 8 KiB (about 8,000 characters), only its beginning is shown, marked `（此行過長，已截斷）`, and the rest is not shown; the result's "Command output" still keeps the full content.
- When scrolled to the bottom, the view follows new output; scroll up to stop and read, and scroll back to the bottom to follow again.
- Drag with the mouse to select whole lines (double-click selects one line), and press **Ctrl+C** or right-click to copy the selected lines.
- Drag the top edge of the tool window to change its height; the height is remembered. While the tool window is open, if the host details or batch operations page above it does not fit, a scroll bar appears on the right side of the page so you can scroll. Before any operation has run, the terminal shows "No check, upgrade or reboot has run yet."
- The content is kept until the next check, upgrade or reboot; each host keeps up to about 10,000 lines, and the oldest part is dropped beyond that. Connection tests are not shown in the terminal.

### Interactive shell

After choosing a host on the left, select **Open shell** in the terminal's title bar. A **>_ host name** tab is added to the terminal, which logs in to that host and opens an interactive shell. This is full terminal emulation: you can use full-screen programs such as `nano`, `top` and `less`, arrow keys, Tab completion and colors.

- Click the screen once to start typing.
- **Select and copy**: drag with the mouse to select text; double-click selects a word, triple-click a whole line. With a selection, **Ctrl+C**, **Ctrl+Shift+C** or a right-click copies it, and the selection disappears after copying.
- **Paste**: **Ctrl+V**, **Ctrl+Shift+V**, **Shift+Insert**, or a right-click when nothing is selected. Line breaks in multi-line content are kept.
- With no selection, Ctrl+C is sent to the remote program as usual to interrupt it; Ctrl+X and other key combinations are also sent to the remote side (for example, ^X to exit nano).
- **Keys MISF intercepts and does not send to the remote side**: Ctrl+V and Ctrl+Shift+V (paste), Shift+Insert (paste), and Ctrl+C and Ctrl+Shift+C when there is a selection (copy). When you need to send these keys to the remote program (for example, bash's ^V to insert the next character literally), select the **wrench** icon to the right of "Open shell" in the title bar and choose "Send Ctrl+C (interrupt)", "Send Ctrl+V" or "Send Shift+Insert". The wrench can only be selected when the current tab is a shell you can type in.
- On a normal screen, the selection disappears when new output arrives, when you scroll the history, type text or resize, because the text may have moved; on full-screen programs such as `nano` and `top`, the selection is kept when the screen updates.
- The mouse wheel scrolls back through the history (there is no history while a full-screen program is running); typing returns to the current screen.
- When you resize the tool window or the main window, the remote side receives the new window size.
- **While a check, upgrade, reboot or other operation is running, shell input is paused**, with a note at the bottom of the screen; you can continue when the operation ends. When an operation starts, the terminal switches to that operation's tab, and the shell tab stays behind it.
- Typing `exit` in the shell, selecting **×** on the tab, or locking the host vault (including auto-lock) ends the shell. Locking clears every terminal tab (including operation output); otherwise, the tab stays after the shell ends until you select × again.
- Closing MISF while a shell is open asks first, because programs still running in the shell would be interrupted.
- A shell that is still producing output (for example, a running `apt` or `top`) counts as activity and does not trigger auto-lock; with no output and no input at all, the vault locks after the configured time.
  - **Note: while programs that keep producing output, such as `top`, `htop`, `tail -f` and `watch`, are open, the host vault never auto-locks**, and an open shell is exactly the state in which any command can be run on the host. Before leaving your desk, end these programs, close the shell, or lock the host vault manually.
- With large amounts of output (for example, `yes`), MISF processes it in chunks and makes the remote side pause sending, so the window does not freeze and Ctrl+C can still be sent.
- Actions in the shell do not go through MISF's confirmation dialogs, and what you type and the screen output are not recorded; the audit log only records "open" and "end". If you change packages or settings in the shell, the information MISF shows, such as available updates, is not updated automatically; check that host again.
- Chinese input methods are not supported in the shell yet, and screen text cannot be selected with the mouse; "Copy" copies the text of the whole screen.

### Size limits

- **Output of a single remote command**: up to 32 MiB. Beyond that, the command is stopped and an error is reported (an upgrade may be left half-way as a result); normal upgrades are far below this.
- **Host vault**: up to 1024 MiB. Each host keeps the full output of its most recent operation, so with many hosts and large output the host vault grows; beyond the limit nothing more can be saved, and you need to delete some hosts. The larger the host vault, the slower each operation (decrypting, checking and saving the whole host vault); near the limit each save takes several seconds, and memory use also rises noticeably.

## Working with several hosts at once

Each package manager has its own batch tab, such as **APT batch operations** and **DNF batch operations**, listing only the hosts that use that package manager; when a host is detected with a new package manager, a matching tab is added. Switch to one of these tabs and tick several hosts to check or upgrade them together. Each host is saved and shown in the table as soon as it finishes, without waiting for all of them. If a host fails, a dialog appears where you can choose "Stop the batch" or "Continue with the others"; no new host starts until you decide, and hosts already running continue to completion. After stopping, hosts already running are not stopped partway either (they may be installing packages); only the remaining hosts are not started. Switching tabs clears the existing selection. Hosts whose package manager has not been detected yet do not belong to any batch tab; select "Test connection" on the host page first. When no host can be used in a batch yet, there is only a single "Batch operations" tab that explains why and lists these hosts. Set how many hosts are processed at the same time with "Hosts at once" in "Settings > Preferences > Batch operations" (1 to 32 hosts, default 8); the remaining hosts queue, and the next one starts when a host finishes.

Change the order with "Batch table order" in "Settings > Preferences > Batch operations": Sidebar order and groups, Most pending updates first, Most recent operation first, or Host name. With "Sidebar order and groups", each group has a header row; ticking the header selects every host in that group that can run. The sort order is remembered. Hosts whose fingerprint has not been confirmed or whose system has not been detected cannot be ticked.

The table fills the full width. Drag the dividers between header columns to change the proportions (for example, to widen the host name), and double-click a divider to restore the default proportions; the proportions are remembered. Hold a column name and drag it left or right to change the column order (a blue line marks where it will land when released); the host column can be moved too, and the order is remembered. Choose which columns to show (for example User, IP / port) under "Batch columns" in "Settings > Preferences > Batch operations"; there you can also change the order with ↑/↓ (top to bottom is the table's left to right), or select "Reset column order" to restore it.

**Double-click a host name** to switch to the "Host details" tab and show that host. Right-click a host name for three options:

- **Open host page**: same as double-clicking.
- **Open in the packages panel**: selects this host and opens the "Packages" tool window at the bottom.
- **Show packages in a window**: opens a window above the table with the same content, plus "Previous/Next" to switch hosts in table order; close it with Esc, by clicking outside the window, or with "Close".

**Phased updates**: Ubuntu rolls out some updates in stages (phasing), and during an APT upgrade it shows "Not upgrading yet due to phasing" and holds them back for now. These packages are not failed upgrades, so "Available updates" may still show a number after an upgrade finishes; the "Phased" column shows how many of them are in this situation, and hovering over the number shows the package names. The batch "Upgradable now" column is "Available updates" minus "Phased", that is, the number an upgrade would actually install now; packages that are kept back and need a dist-upgrade are only known after an actual upgrade, so a check does not subtract them here. A check also first runs a simulated upgrade (which does not change the host) to find these packages, so you can see them before upgrading; packages in the same set of updates that depend on these phased packages, and so cannot be installed yet either, are also confirmed by that simulation and counted in. "Phased" on the card in the top-right corner of the host page shows the same number, and hovering over it shows the package names.

## Kept-back packages and dist-upgrade (APT only)

`apt-get upgrade` never installs new packages or removes packages. So when an update needs a new package installed, such as a kernel update (for example, `linux-generic` needs to install the new `linux-image-7.0.0-43-generic`), the package is "kept back" after the upgrade and the number of available updates does not go down.

During an Ubuntu phased rollout, when some packages in a set of updates are phased, packages that depend on them are also listed as kept back. A dist-upgrade does not install these packages either. MISF also simulates a dist-upgrade "as if every phased update had been rolled out" (simulation only, the host is not changed): packages that could be upgraded then are just waiting for the rollout, so they are counted in "Phased", not treated as kept back, and no report is shown for them.

For other kept-back cases, the **Hosts that need a dist-upgrade** report appears after the upgrade (or the whole batch) finishes. Each host has a checkbox, and the line below it summarizes a simulated `dist-upgrade`: how many packages are kept back, and how many packages would be newly installed, upgraded and **removed**. This simulation does not change the host. The host page also shows a reminder line.

- Tick the hosts to dist-upgrade. Hosts whose simulation lists no changes are not ticked by default: this usually means a dist-upgrade would not upgrade those packages either (for example, an Ubuntu phased rollout or a dependency problem), or the simulation may have failed.
- **Details…** opens a separate window listing, for each host, the kept-back packages, each package the simulation would install/upgrade/remove (with versions), the raw simulation output, and the commands a dist-upgrade would run on the remote host. You can keep referring to this window while the report is open.
- Tick "I understand…" and select **Run dist-upgrade (N hosts)** to start right away, with no further confirmation dialog; when several hosts are ticked, they run as a batch. Select **Cancel** to close the report. The report can only be closed with these two buttons; Esc or clicking outside the report does not close it.
- No report appears after a dist-upgrade finishes; if packages are still kept back, the status bar lists those hosts. See the command output for the reason.

You can also use "APT dist-upgrade…" in the **Advanced** menu on the host page, or the "Batch dist-upgrade" button on the batch operations page. A dist-upgrade may remove packages or install a new kernel, so check which packages would be removed before running it.

## Restart status and reboot (APT only)

After each check or upgrade on an APT host, MISF also reads the host's restart status (a regular account reads it through sudo, as with upgrades):

- **Reboot needed**: for example, when a new kernel is installed but not yet loaded, MISF shows the running kernel and the expected kernel, and the packages that request a reboot.
- **Services needing a restart**: services, containers and user sessions still using old versions of libraries. These are only visible if the host has needrestart installed; without it, only whether a reboot is needed is shown.

When something needs attention, a warning line appears on the host page, with the details in the **Restart** tab of the result card; the batch operations table also has a "Restart" column.

MISF **never restarts any service automatically** during an upgrade; handle services that need a restart on the host yourself.

**An upgrade with no output for a long time, or APT held by something else**: upgrades have no time limit, to avoid cutting the connection partway and leaving stuck processes on the remote host. When any command produces no new output for 10 minutes, the terminal and the status bar show a reminder with the last line of output; for APT hosts MISF also lists the current situation (for example, a package script waiting for a systemd job, or a process stuck in the D state). You can keep waiting, or select "Stop".

Before a check or upgrade, MISF makes sure no other apt/dpkg is running on an APT host. If APT is held, no package command is run; instead MISF explains who is holding it (a process MISF left earlier, another MISF operation, the system's automatic updates or some other process) and for how long. You can then use "Advanced › Diagnose package lock…" on the host page:

- The window lists the host's current situation and the fixes MISF can apply safely: cancel a stuck systemd job, end processes an earlier MISF run left behind after dpkg has finished, finish half-configured packages (`dpkg --configure -a`), or, when a process is stuck in the D state, go to "Reboot…".
- Each item states its reason, effect, risk and the full command; after selecting "Run…" you must also tick "I understand what this command does and its risk" and then select "Run it". Before running, MISF reads the host state again, and if the situation has changed, no command is sent.
- While the system's automatic updates are running, no fix is offered; wait for them to finish and select "Diagnose again".

**Reboot**: "Reboot…" in the **Advanced** menu on the host page is only available for APT hosts whose fingerprint has been confirmed, and needs two confirmations: first tick the box acknowledging the risk, then confirm the host name and address. Once sent, the host reboots **in 1 minute**; during that time you can run `shutdown -c` on the host to cancel.

## Organizing the host list

- **Add a host or group**: select **+** to the right of "HOSTS", then choose "Add host" or "New group".
- **Drag**: drag a host to another position or group, and drag a group header to change the group order; the "Ungrouped" header can be dragged too, and comes last by default. Hosts in a group are shown indented. Dragging is paused while searching.
- **Collapse**: click a group name (including "Ungrouped") to collapse or expand it; right-click a group header to rename or delete it. Deleting a group does not delete its hosts; they move to "Ungrouped".
- **Search**: the search box at the top filters by name, address or notes.

## Settings

Select **Settings** in the top-left corner to open the settings window. It is a separate window that you can move aside or to another screen, and its size is remembered; close it with the window's ✕ or by selecting "Settings" again. Closing the main window also closes the settings window. On the left is a category tree, with "Preferences" split into several pages; click "Preferences" to collapse or expand it. The title on the right shows where you are (for example, "Preferences › Security"), and each page's settings are divided into sections by separator lines. Changes take effect immediately and are saved automatically.

- **LUKSbox**: manage unlock keys and export encrypted backups (see [Unlock keys and backups](#unlock-keys-and-backups)).
- **Preferences**:
  - **Appearance & host list**:
    - Appearance: System, Light or Dark.
    - Font: Noto Sans TC (default, embedded in the program), Noto Sans TC Bold (all text in bold, for when text looks too thin on screen), or System font (the operating system's default interface font).
    - Host list density: "Comfortable (cards)" or "Compact (one-line tree)". In compact mode each host takes one line, with details following the name; hover to see the full content.
    - Host list: "Full", "Names only" (fits more hosts on a page), or "Custom", where you choose which information to show from the status dot, user@address:port, operating system version and the first line of notes.
    - Host page: tick the items the top-right card shows (Available updates, Phased, Check status, Last checked) and the connection line below it; when none of the four items is ticked, the card is not shown.
  - **Security**:
    - Default unlock method: "Password" or "FIDO2 security key". With the security key selected, when the program starts with a locked host vault it goes straight to the verification screen, without first choosing Passkey in the unlock dialog and confirming (Linux still requires the key's PIN). "Use password" on the verification screen switches back to the password field.
    - Auto-lock: "Never" or "After idle" (default, 15 minutes); the latter can be set from 1 to 1440 minutes. Settings that previously chose "Never" are not changed. While the host vault is unlocked, it locks automatically when there has been no mouse or keyboard input for longer than the set time, and host data and terminal content on screen are cleared immediately. It does not lock while a check, upgrade or other operation is running; the timer restarts after the operation ends. Output in an interactive shell also counts as activity. Locking closes any host edit dialog with unsaved changes and ends all interactive shells.
  - **Batch operations**: batch table order, packages panel position, which columns to show and their order, plus "Reset column widths" and "Reset column order".
- **Language & text**: `繁體中文（台灣）` or English.
- **LOG**: the full log of this run, kept only in memory and gone when the program closes. Select "Export LOG…" to save it as a text file. Each operation has a heading framed with `********` (for example, "User ran a batch APT upgrade (3 hosts)"), and each host has a block from its host name to "END OF host name", containing the host ID, account and address, fingerprint, package changes and raw remote output. The exported file **contains sensitive information and is not encrypted**; only passwords, sudo passwords, private keys, key passphrases, unlock passwords and PINs are masked, so check it before sharing. It cannot be exported while the host vault is locked (locking does not clear this log, so you can still export it after unlocking).
- **About**: version, database format, the host vault's encryption and file location, and a note on the development status.

The window size is also remembered, and the window opens at the same size next time.

## Unlock keys and backups

In "Settings → LUKSbox" you can manage unlock methods and backups.

- **Manage unlock keys**: add backup passwords or **Passkeys** (FIDO2 security keys), up to 8 in total. Each one can unlock on its own, and can be named or revoked. A new password must be at least 8 characters and contain at least two of digits, letters and symbols. Revoking the last password shows a special warning: after that only Passkeys remain, and if the security key is lost or damaged, the host vault can never be opened again.
- **Export encrypted backup…**: after saving an encrypted backup, actually try unlocking it once. After revoking or changing keys, export again; old backups can still be opened with the old keys.
- **Lock**: lock the host vault at any time; you then need to unlock it again.

Passkeys only support physical FIDO2 security keys (Windows Hello is not supported), and the device must support PRF/hmac-secret. On Linux you must enter the key's PIN every time; on Windows a system dialog asks for the PIN or a touch.

> [!IMPORTANT]
> If you lose every password and Passkey, the data **cannot be recovered**. Keep a backup password you can retrieve.
