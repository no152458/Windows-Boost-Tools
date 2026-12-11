# Windows-Boost-Tools

A collection of Windows batch utilities. This repository currently contains the legacy `boost.bat` cleanup script.

## ⚠️ Important safety warning

**Do not run `boost.bat` on a daily-use or production computer in its current form.** It requests Administrator privileges and performs destructive cleanup operations, including:

- Deleting files from `C:\Windows\Temp` and then recreating that directory.
- Deleting files from the current user's `%TEMP%` directory and then recreating it. Running applications may rely on files in this location.
- Attempting to delete Prefetch contents.
- Calling an external `deltree.bat` helper against several Windows directories, including temporary, browser-history/cookie, printer-spool and recent-item paths. **That helper is not included in this repository**, so its behavior cannot be verified.
- Attempting to delete `C:\WIN386.SWP`, a legacy Windows swap-file path.

The script contains legacy Windows paths and commands. Its behavior and compatibility on modern Windows versions are not validated. It may fail, disrupt running applications, or remove data you intended to keep.

## Files

| File | Description |
|---|---|
| `boost.bat` | Original batch script, published as supplied; not security-reviewed or modernized. |

## Before experimenting

1. Do not execute the script on your main PC.
2. If you are evaluating it, use a disposable virtual machine with a snapshot and no important data.
3. Inspect every command and obtain/review any required helper script before use.
4. Keep backups of anything important.

## Status

This is an archival/publication of the supplied script, **not a recommendation to run it**. No claim is made that it improves Windows performance. A safer, modern cleanup utility should use narrowly scoped temporary-file cleanup, avoid deleting user history or printer queues, and never rely on an unverified external helper.

## License

No license has been specified yet. Unless a license is added, normal copyright restrictions apply; reuse and redistribution permissions are not granted by this repository.
