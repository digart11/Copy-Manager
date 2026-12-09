<p align="center"><img src="copy-manager-logo.png" width="80" alt="digART Copy Manager logo"></p>
<h1 align="center">digART Copy Manager</h1>
<h3 align="center">Faster small-file transfers. Same Windows workflow.</h3>
<p align="center">Built for the transfers that add up: thousands of small files, nested project folders, and batches of assets.</p>
<p align="center"><strong>Windows 11 · x64</strong> &nbsp;·&nbsp; <a href="https://github.com/digart11/Copy-Manager/releases">Release updates</a></p>

Keep using File Explorer. Copy Manager handles eligible transfers directly from Explorer and leaves unsupported operations to Windows. Its main speed advantage is in batches of small files, where reducing per-file overhead and copying in parallel can make a difference.

<p align="center"><img src="copy-progress.png" width="570" alt="Copy Manager transfer window with circular progress and speed graph"></p>

## Where it helps most: thousands of small files

Copying a folder full of small files means preparing, opening, and processing each file. Copy Manager is built to reduce that work on supported transfers. A single large file is mostly limited by storage throughput, so don't expect the same benefit there.

![Historical performance measurements comparing Copy Manager, Windows baseline and Robocopy](copy-manager-performance.png)

**Historical development measurements, November 2026:** the 20,000-file workload recorded 3.109 seconds with Copy Manager versus 24.248 seconds with the Windows baseline — an elapsed-time ratio of about 7.8:1. The mixed-file workload recorded 61% less time. On the single 5 GiB file, Copy Manager was slightly slower (2.141 s vs. 2.015 s). These were single runs with different timing boundaries, not a controlled Explorer end-to-end comparison or a validated final 1.0 benchmark. Actual results vary with storage and workload.

## Seamless Windows integration

Enable Explorer integration from the system tray. Copy, cut, paste and use supported drag-and-drop operations exactly as you normally would.

![Automatic transfer routing: File Explorer to Copy Manager or standard Windows handling](copy-manager-integration.svg)

Copy Manager automatically handles eligible transfers. If an operation cannot be safely intercepted or is unsupported, standard Windows handling remains in control. No separate file manager. No manual switching. No command-line tools to learn.

## Why use Copy Manager?

| Benefit | What you gain |
| --- | --- |
| **Small-file efficiency** | Reduced preparation overhead and parallel transfers on supported paths. |
| **Efficient local moves** | Eligible same-volume moves use a native Windows rename instead of rewriting data. |
| **Verified Move** | Optional SHA-256 verification of source and destination data streams before removing originals on supported cross-volume moves. |
| **Intelligent conflict handling** | Replace, Skip or Keep Both, with the option to apply the decision to subsequent conflicts. |
| **More control** | Progress, speed graphs, estimates when available, supported pause and resume, and recent transfer activity. |

## Move with confidence

When files already exist at the destination, choose what to keep. For supported moves between drives, turn on Verified Move when you want the copied data checked before the originals are removed.

<p align="center"><img src="copy-conflict.png" width="400" alt="Replace, Skip and Keep Both conflict dialog"></p>
<p align="center"><img src="copy-activity.png" width="465" alt="System tray transfer activity dashboard"></p>
<sub>Actual application screenshots. The speed shown in the transfer window is from the pictured run, not a benchmark.</sub>

## Availability

The first verified Windows installer will be posted under [GitHub Releases](https://github.com/digart11/Copy-Manager/releases). It is not yet available.

**Move with confidence.**

© 2026 LW. All rights reserved. Copy Manager is a proprietary digART product.
