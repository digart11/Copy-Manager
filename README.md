<p align="center"><img src="copy-manager-logo.png" width="40" alt="digART Copy Manager logo"></p>
<h1 align="center">digART Copy Manager</h1>
<p align="center"><strong>Copy Manager 1.5.0 for Windows 11 x64</strong></p>
<p align="center">Copy and move files from Explorer, resolve conflicts and check what happened if a transfer stops.</p>
<p align="center"><a href="https://github.com/digart11/Copy-Manager/releases/download/v1.5.0/Copy.Manager.1.5.0.Setup.exe"><strong>Download Setup</strong></a> · <a href="https://github.com/digart11/Copy-Manager/releases/download/v1.5.0/Copy.Manager.1.5.0.SHA256.txt">SHA-256</a> · <a href="CHANGELOG.md">Changelog</a></p>

## What changed in 1.5.0

- New local folder copies are checked for missing entries before publication.
- Same-volume moves check that the selected folder is still the same one.
- Eligible cross-drive moves into sync folders verify data and user streams before removing originals.

## Installation

Copy Manager is proprietary, closed-source software distributed only through its Windows x64 installer.

1. Download Setup and the SHA-256 checksum.
2. Before running the unsigned installer, compare its SHA-256 with the published checksum.
3. If upgrading, finish active transfers and exit Copy Manager from the tray.
4. Run Setup to install Copy Manager, Explorer integration and the elevated worker.

## How to tell it’s working

Launch **digART Copy Manager** from the Start menu, and enable **Explorer integration** from its tray menu. Then copy or move files as usual in Windows Explorer. **If you see the window below instead of the standard Windows dialog, Copy Manager is handling that transfer.** Windows may handle operations declined before acceptance. Enable **Start with Windows** if you want Copy Manager ready at sign-in.

<p align="center"><img src="copy-progress.png" width="570" alt="Copy Manager transfer window showing circular progress, remaining data, transfer speed, and a live speed graph"></p>

## More control while files move

- **Know what’s happening.** See progress, transfer speed, remaining data and an estimated time when available. Pause, resume or cancel supported transfers.
- **Choose what happens to duplicates.** Replace, Skip or Keep Both, and apply your choice to later conflicts when appropriate.
- **Verify important moves.** Optional Verified Move checks SHA-256 hashes before removing the originals on supported cross-volume moves.
- **Handle big batches.** Copy Manager is built for large files and folder trees with thousands of small files. Eligible same-volume moves use a native Windows rename rather than copying the data again.
- **See your transfer history.** Open the tray dashboard to review recent activity and transfer totals. Totals are saved across restarts.

<p align="center"><img src="https://raw.githubusercontent.com/digart11/Copy-Manager/a8af40d7781b040cea3ebf3c637a6fbfc80971a8/copy-conflict.png" width="400" alt="File conflict dialog with Replace, Skip and Keep Both choices"></p>
<p align="center"><img src="copy-activity.png" width="500" alt="Copy Manager tray dashboard with transfer totals and recent copy and move operations"></p>
<p align="center"><sub>Tray dashboard shown with illustrative transfer data. Screenshots show earlier builds.</sub></p>


## If a transfer stops

Open **View details** or press **F1**. Check both locations before retrying. Keep temporary files, backups and the report. A staged file may show its full size even when incomplete. Some items may already have moved.

## Limits

Local folder checks compare structure and sizes without hashing every file. Some sync-folder merges and administrator-assisted cloud moves are unsupported. An earlier report of a missing 96-byte metadata stream after a Dropbox move remains unresolved.

© 2026 LW. All rights reserved. See the third-party notices in the distribution.
