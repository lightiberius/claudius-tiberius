<img src="../assets/hdr-install-windows.png" alt="INSTALL ON WINDOWS" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

For **PuntBrush** and **Video Utilitiberius (VU)**. Windows 10 or 11, 64-bit. About two minutes.

## THE SHORT VERSION

<table>
<tr><td width="56"><img src="../assets/step-1.png" alt="1" width="48"></td><td><b>DOWNLOAD</b> the installer: <a href="https://github.com/lightiberius/tiberius-claudius/releases/download/puntbrush-v1.0.8/PuntBrush-Setup.exe"><code>PuntBrush-Setup.exe</code></a> or <a href="https://github.com/lightiberius/tiberius-claudius/releases/download/vu-v2.0.4/VideoUtilitiberius-Setup.exe"><code>VideoUtilitiberius-Setup.exe</code></a>.</td></tr>
<tr><td><img src="../assets/step-2.png" alt="2" width="48"></td><td><b>DOUBLE-CLICK IT</b> in your Downloads folder.</td></tr>
<tr><td><img src="../assets/step-3.png" alt="3" width="48"></td><td>If Windows says <b>"Windows protected your PC"</b>: <b>More info → Run anyway</b> (pictures below).</td></tr>
<tr><td><img src="../assets/step-4.png" alt="4" width="48"></td><td><b>CHOOSE</b> "Install for me only" (no admin needed) or "for all users". Click <b>Next</b> until <b>Finish</b>.</td></tr>
<tr><td><img src="../assets/step-5.png" alt="5" width="48"></td><td><b>START IT</b> from the Start menu. On first start, if Windows asks about the firewall, tick <b>Private networks</b> and click <b>Allow access</b>.</td></tr>
</table>

## IF WINDOWS SAYS "WINDOWS PROTECTED YOUR PC"

Small free apps aren't signed with an expensive certificate, so Windows SmartScreen doesn't know them yet. It's a warning, not a virus alert.

<img src="../assets/mock-smartscreen.png" alt="Illustration: SmartScreen. Step 1: click More info. Step 2: click Run anyway." width="100%">

1. Click **More info** (small underlined text).
2. Check the app name is `PuntBrush-Setup.exe` or `VideoUtilitiberius-Setup.exe`, then click **Run anyway**.

> [!TIP]
> Only do this for files you downloaded from this page. Want to be extra sure? [Check the download](VERIFY-DOWNLOADS.md) first.

## THE FIREWALL QUESTION

PuntBrush sends NDI®, Art-Net and sACN over the network; VU listens for Art-Net / sACN and can send an NDI test card. The first time they use the network, Windows may ask:

<img src="../assets/mock-firewall.png" alt="Illustration: Windows Security Alert. Tick Private networks, then click Allow access." width="80%">

- Tick **Private networks** (your show network should be set as Private).
- Leave **Public networks** unticked.
- Click **Allow access**.

> [!IMPORTANT]
> If you click Cancel, **NDI, Art-Net and sACN won't reach the network.** To fix it later: Start → *Windows Security* → *Firewall & network protection* → *Allow an app through firewall* → tick **Private** for PuntBrush or VU.
> An "all users" PuntBrush install adds this firewall rule for you (local network only).

## WHERE THINGS GO

| | PuntBrush | VU |
|---|---|---|
| **Start it** | Start menu → **PuntBrush** | Start menu → **VIDEO UTILITIBERIUS** |
| **Your work** | `Documents\PuntBrush` (shows, presets, reports, videos, images) | Settings file beside the app (SETTINGS shows where) |
| **Help** | SETTINGS → **HELP** | SETTINGS → **FIELD MANUAL · HELP** |

## UPDATE OR UNINSTALL

- **Update:** download the new installer and run it. Your shows and settings stay.
- **Uninstall:** Windows Settings → *Apps* → *Installed apps* → PuntBrush or VIDEO UTILITIBERIUS → *Uninstall*. PuntBrush's uninstaller **never deletes** `Documents\PuntBrush`.

<sub>NDI® is a registered trademark of Vizrt NDI AB · <a href="https://ndi.video">ndi.video</a> · Screens marked ILLUSTRATION are drawings to show where to click; yours may look slightly different.</sub>
