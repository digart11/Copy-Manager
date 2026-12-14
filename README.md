<p align="center"><img src="copy-manager-logo.png" width="40" alt="digART Copy Manager logo"></p>
<h1 align="center">digART Copy Manager</h1>
<p align="center"><strong>Thousands of small files. Less time waiting.</strong></p>
<p align="center">Copy Manager uses parallel transfers on supported workloads to speed up batches of small files and nested folders. Copy and move files as usual in Windows Explorer.</p>
<p align="center"><a href="https://github.com/digart11/Copy-Manager/releases/latest"><strong>Download Copy Manager</strong></a> · Windows 11 x64</p>

## How to tell it’s working

Run Setup, launch **digART Copy Manager** from the Start menu, and enable **Explorer integration** from its tray menu. Then copy or move files as usual in Windows Explorer. **If you see the window below instead of the standard Windows dialog, Copy Manager is handling that transfer.** Unsupported operations still use standard Windows handling. Enable **Start with Windows** if you want Copy Manager ready at sign-in.

<p align="center"><img src="copy-progress.png" width="570" alt="Copy Manager transfer window showing circular progress, remaining data, transfer speed, and a live speed graph"></p>

## More control while files move

- **Know what’s happening.** See progress, transfer speed, remaining data and an estimated time when available. Pause, resume or cancel supported transfers.
- **Choose what happens to duplicates.** Replace, Skip or Keep Both, and apply your choice to later conflicts when appropriate.
- **Verify important moves.** Optional Verified Move checks SHA-256 hashes before removing the originals on supported cross-volume moves.
- **Handle big batches.** Copy Manager is built for large files and folder trees with thousands of small files. Eligible same-volume moves use a native Windows rename rather than copying the data again.
- **See your transfer history.** Open the tray dashboard to review recent activity and transfer totals. Totals are saved across restarts.

<p align="center"><img src="copy-conflict.png" width="400" alt="File conflict dialog with Replace, Skip and Keep Both choices"></p>
<p align="center"><img src="copy-activity.png" width="500" alt="Copy Manager tray dashboard with transfer totals and recent copy and move operations"></p>
<p align="center"><sub>Tray dashboard shown with illustrative transfer data.</sub></p>

<details>
<summary>How Explorer integration works</summary>

Copy, cut, paste, and use supported drag-and-drop operations as usual. Copy Manager handles eligible transfers automatically; operations it can’t safely handle stay with Windows.

![File Explorer routes eligible transfers to Copy Manager and leaves the rest to Windows](copy-manager-integration.svg)

</details>

<details>
<summary>Historical small-file benchmarks</summary>

The largest gains in these runs came from batches of small and mixed files, not from copying one large file.

![Historical completion times and files per second for Copy Manager, standard Windows handling, and Robocopy](copy-manager-performance.png)

<sub>Development-build measurements on fast NVMe storage. The runs used different timing methods and were not a controlled comparison of version 1.0. Actual results depend on the drive and workload.</sub>

</details>

**Move with confidence.**

© 2026 LW. All rights reserved. Copy Manager is a proprietary native Windows application by digART. This repository is for product information and downloads; application source is private.
