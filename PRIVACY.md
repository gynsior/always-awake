# Privacy Policy — AA - Always Awake

_Last updated: 2026-12-17. Applies to AA - Always Awake version 2.7 and later._

AA - Always Awake ("AA") is a free, open-source Windows system tray utility
published by Piotr Gałęziok. This policy describes what the AA application
itself does with data. It does not cover any website.

## Summary

- AA has **no accounts, no telemetry, no analytics, no ads and no crash reporting**.
- AA does **not collect, sell or share** any personal data with the author or third parties.
- The only network connections AA makes on its own are **update checks and update
  downloads from GitHub**, and both can be turned off.
- Everything AA remembers is stored **locally on your computer**.

## Network connections

### Update checks (enabled by default)

When "Check for updates automatically" is enabled (the default), AA sends an HTTPS request to the
GitHub Releases API:

`https://api.github.com/repos/gynsior/always-awake/releases/latest`

This happens about 30 seconds after AA starts, then once every 24 hours while it is
running, and whenever you choose **Check for updates** from the tray menu.

### Automatic update downloads (enabled by default)

When a newer version is found and "Install updates automatically" is enabled (the
default), AA downloads the new `AA.exe` from the GitHub release assets
(`github.com` / GitHub's download servers), verifies its SHA-256 checksum against the
value published in the release notes, replaces the current executable (keeping the
previous one as `AA.exe.old` until it can be deleted) and restarts itself. If automatic
installation is turned off, AA only shows a notification and asks before downloading.

### What is sent

These requests contain only what any HTTPS request contains: your IP address, a
User-Agent header of the form `AA-AlwaysAwake/<version>` (for example
`AA-AlwaysAwake/2.7`) and standard HTTP headers. AA sends no identifiers, settings,
usage data or information about your computer or files.

These requests go to GitHub, Inc., not to the author. The author receives no data from
them. GitHub processes them under its own privacy statement:
<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.

### Links you open

The About window contains links (the project repository and the author's website).
AA opens them in your default browser only when you click them.

### Turning network access off

Open **Settings...** from the tray menu and:

- uncheck **Install updates automatically** to be asked before any download, or
- uncheck **Check for updates automatically** to stop all automatic network connections.

With update checks off, AA makes no network connections unless you choose
**Check for updates** yourself or click a link.

## Data stored on your computer

AA stores its settings in a plain text file:

- `%AppData%\AA\settings.ini`, or
- `settings.ini` next to `AA.exe` when portable mode is on.

The file contains only AA's options: mode, interval, idle and auto-off settings,
language, update options, hotkey, schedule, battery options and the list of program
names you chose for "Turn on with programs" (for example `POWERPNT;Teams`).

If you enable **Run at Windows startup**, AA creates a shortcut `AA.lnk` in your user
Startup folder. AA does not write to the Windows registry.

None of this data leaves your computer. You can delete it at any time by removing the
files above (or uninstalling AA and deleting `%AppData%\AA`).

## Data AA reads locally and does not store

To work, AA reads some information on your computer and keeps it only in memory:

- the time since your last keyboard or mouse input (idle-aware mode),
- the battery and power source status (battery pause),
- the names of running processes, only to check whether one of the programs you
  selected is running, and to let you pick programs from a list.

This information is not saved, logged or transmitted.

## Children

AA does not knowingly collect any data from anyone, including children.

## Changes

Changes to this policy are published in this file in the project repository, with
history visible in the repository's commit log.

## Contact

Questions about this policy: open an issue at
<https://github.com/gynsior/always-awake/issues>.
