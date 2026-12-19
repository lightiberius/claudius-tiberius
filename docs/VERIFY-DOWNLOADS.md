<img src="../assets/hdr-verify.png" alt="CHECK YOUR DOWNLOAD (SHA-256, optional)" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

**Optional.** This proves the file you downloaded is exactly the one we published: nothing broken, nothing swapped. It takes one minute.

Every release page lists a **fingerprint** (a SHA-256 checksum, 64 letters and numbers) for each file, and also has a `SHA256SUMS.txt` file. You make the fingerprint of your download and see if they match.

- PuntBrush 1.0.1: [release page](https://github.com/lightiberius/claudius-tiberius/releases/tag/puntbrush-v1.0.1)
- Video Utilitiberius 2.0.0: [release page](https://github.com/lightiberius/claudius-tiberius/releases/tag/vu-v2.0.0)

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

**PuntBrush 1.0.1**

```
b00b4fec5b0e2130b8c3e9252f0829e72fa5df8c1808252e76a296262b935b0f  PuntBrush-Setup.exe
a15ab2bae87a687c05693eadffcb87c9ca60fdec42712a63337cf96ef3ae5b12  PuntBrush-linux-x86_64.tar.gz
a4df844583134cf886c0fa8a48152e9be0afdbaf0457e348d023de3792f168a7  PuntBrush.apk
```

**Video Utilitiberius 2.0.0**

```
30d751653598ad386bc773fce7a056cb4f1a74f5c119430c3454ca917892f757  VideoUtilitiberius-Setup.exe
```

> [!NOTE]
> The example above is PuntBrush 1.0.0's Windows installer (1.0.1's fingerprints are listed above). Every version has its own fingerprints: always compare with the release page for the version you downloaded.
