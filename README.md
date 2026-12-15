# Lertaro diagnostics for Windows

English · [简体中文](README.zh-CN.md)

If Lertaro crashes, freezes or shows the wrong search results, run `get_dump_full.exe` to put the logs and other details a developer needs into one ZIP.

**The ZIP stays on your computer until you share it.** Settings files and their backups are left out by default.

## Create a report

1. Reproduce the problem. For a search issue, middle-click the Lertaro icon in the search box to keep the results on top. If Lertaro has already closed, you can still collect logs and crash reports.
2. Double-click `get_dump_full.exe` and approve the Windows administrator prompt. The tool needs this access to read service logs and capture process memory. Choose **OK** to continue or **Cancel** to exit before collection starts.
3. If search results are missing or out of order, choose **Yes** when asked about ranking. For a crash, freeze or other problem, choose **No**.
4. Decide whether to include settings. **No** is the default. Choose **Yes** only if you're comfortable sharing the full settings files and their backups.
5. If asked about memory, choose **No** for a small memory snapshot (a minidump). Choose **Yes** for a full dump if memory usage keeps climbing or the developer requested one. Your computer may be slow for 3–5 minutes during a full dump.

The tool opens the folder containing the ZIP and prints its path. By default, it saves `<timestamp>-<pid>.zip` in the current working directory, usually next to the executable when you double-click it.

## Before you share

Open the ZIP and check `manifest.json` for the file list. If something is missing, check `run.log` for collection errors.

| What's in the ZIP | When it's included |
| --- | --- |
| Lertaro logs, search ranking records, system and hardware details, account and folder permissions, and .NET versions | Every report, when available |
| User, plugin and machine settings, including backups and older versions | Only when you choose **Yes** at the settings prompt |
| Lertaro error events from the last 24 hours, Windows error reports and existing crash dumps | All reports except ranking reports |
| A new memory dump | Only when Lertaro is running and you haven't selected ranking mode or `--no-dump` |

The settings prompt covers `user-settings.json`, `plugin-settings.json`, `machine-settings.json` and their backups. These files can reveal folder paths, search rules and plugin configuration. Your choice applies to the installed version and to every account in the `Data` folder of each running portable copy.

Even without settings, logs and system reports can show your Windows username and file paths. Memory dumps may contain private text, clipboard contents or sign-in tokens. **Share the ZIP only with someone you trust.**

The release build also leaves an uncompressed copy of the collected files in `%TEMP%\get_dump_full\<timestamp>-<pid>\`.

To send it, choose **Yes** when asked to open the transfer site. Drag the ZIP onto the page and send the developer the one-time ticket. Keep the tab open until the transfer finishes. Choose **No** to keep the ZIP for later.

## Command line

Run these commands in PowerShell from the folder containing the executable. The settings prompt appears before collection in every mode.

| Command | What it does |
| --- | --- |
| `.\get_dump_full.exe --ranking` | Selects ranking mode and skips error events, crash reports and all dumps. |
| `.\get_dump_full.exe --no-dump` | Skips the memory question and new dumps. Existing crash dumps can still be included. |
| `.\get_dump_full.exe --no-dump --zip .\reports` | Skips new dumps and saves the timestamped ZIP in the `reports` folder. |
| `.\get_dump_full.exe --zip .\report.zip` | Uses the exact file name you specify. |
| `.\get_dump_full.exe --help` or `-h` | Shows usage and exits. |

## Build from source

On Windows with the Rust MSVC toolchain, run `cargo build --release`. The executable is `target\release\get_dump_full.exe`.

The collector is [MIT licensed](LICENSE). It bundles 7-Zip, fastfetch and ProcDump and uses `win_msgbox_timeout` for dialogs. See [res](res/) for the bundled tools and available license files.
