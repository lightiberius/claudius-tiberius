<img src="../assets/hdr-verify.png" alt="CHECK YOUR DOWNLOAD (SHA-256, optional)" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

**Optional.** This proves the file you downloaded is exactly the one we published: nothing broken, nothing swapped. It takes one minute.

Every release page lists a **fingerprint** (a SHA-256 checksum, 64 letters and numbers) for each file, and also has a `SHA256SUMS.txt` file. You make the fingerprint of your download and see if they match.

- PuntBrush 1.0.8: [release page](https://github.com/lightiberius/tiberius-claudius/releases/tag/puntbrush-v1.0.8)
- Video Utilitiberius 2.0.4: [release page](https://github.com/lightiberius/tiberius-claudius/releases/tag/vu-v2.0.4)

## ON WINDOWS (POWERSHELL)

<table>
<tr><td width="56"><img src="../assets/step-1.png" alt="1" width="48"></td><td>Open <b>File Explorer → Downloads</b>. Click an empty spot, then in the address bar type <code>powershell</code> and press Enter. A blue or black window opens in that folder.</td></tr>
<tr><td><img src="../assets/step-2.png" alt="2" width="48"></td><td>Type this (use your file's name) and press Enter:</td></tr>
</table>

```powershell
Get-FileHash .\PuntBrush-Setup.exe
```

<table>
<tr><td width="56"><img src="../assets/step-3.png" alt="3" width="48"></td><td>Look at the long <b>Hash</b> line. Compare it with the fingerprint on the release page. Capitals don't matter.</td></tr>
</table>

```
Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          55465F7D6F815C6BB3950D5CDCC0E47E41C9D504082E1DEACFE90A861A7394C3       ...\PuntBrush-Setup.exe
```

## ON STEAM DECK OR LINUX

Open a terminal in your Downloads folder (in Dolphin: right-click → **Open Terminal Here**) and type:

```bash
sha256sum PuntBrush-linux-x86_64.tar.gz
```

It prints the fingerprint followed by the file name. Compare it with the release page.

**Shortcut:** download `SHA256SUMS.txt` into the same folder and run

```bash
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Each file you have says **OK**.

## ON ANDROID

The easiest way is to check the APK on a computer (above) before copying it to the tablet. Android also checks the app's signature itself when you install an update over an older version.

## WHAT THE ANSWER MEANS

| Result | What to do |
|---|---|
| ✅ **They match** | Perfect. Install away. |
| ❌ **They don't match** | Delete the file and download it again. If it still doesn't match, **don't install it**: [tell us](FAQ.md#how-do-i-report-a-problem). |

## THE FINGERPRINTS FOR THESE VERSIONS

**PuntBrush 1.0.8**

```
0a878ce8e440e3542d3962c2bd1d263e3b4066c8fe37282cb3d6ea448fb515fe  PuntBrush-Setup.exe
7d3819fe0e23e7180cec610ebff9cad3d0ddfc05bcfce5f6acf318badbea7413  PuntBrush-linux-x86_64.tar.gz
403c8b68109ce3f4dd0f4aabedd14b845bb51fe3e2a4ae0c3d92fe473273b589  PuntBrush.apk
```

**Video Utilitiberius 2.0.4**

```
0c52e06a00d9e5c326ddcd935855af5eef4e398caa0657cddde95127893b0d07  VideoUtilitiberius-Setup.exe
```

> [!NOTE]
> The example above is PuntBrush 1.0.0's Windows installer (1.0.8's fingerprints are listed above). Every version has its own fingerprints: always compare with the release page for the version you downloaded.
