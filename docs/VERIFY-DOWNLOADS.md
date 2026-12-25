<img src="../assets/hdr-verify.png" alt="CHECK YOUR DOWNLOAD (SHA-256, optional)" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

**Optional.** This proves the file you downloaded is exactly the one we published: nothing broken, nothing swapped. It takes one minute.

Every release page lists a **fingerprint** (a SHA-256 checksum, 64 letters and numbers) for each file, and also has a `SHA256SUMS.txt` file. You make the fingerprint of your download and see if they match.

- PuntBrush 1.0.6: [release page](https://github.com/lightiberius/tiberius-claudius/releases/tag/puntbrush-v1.0.6)
- Video Utilitiberius 2.0.2: [release page](https://github.com/lightiberius/tiberius-claudius/releases/tag/vu-v2.0.2)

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

**PuntBrush 1.0.6**

```
b7ab59bd8ead854d5efff9080a1f3c789f4bce5ab85bf211c6f10b0b1e81d3d8  PuntBrush-Setup.exe
472a7fb77864f18382a10862ccb1772b66405b2e4602007ff12015cd69ce77ca  PuntBrush-linux-x86_64.tar.gz
48d975fa59e5582af42c9bea0e9d824afba8c5ac8dd1b5da94e3b1c8d6f6ae39  PuntBrush.apk
```

**Video Utilitiberius 2.0.2**

```
e45d3afea11190c4b4be89147f0d34f10d18614978133be77472356b06863a19  VideoUtilitiberius-Setup.exe
```

> [!NOTE]
> The example above is PuntBrush 1.0.0's Windows installer (1.0.6's fingerprints are listed above). Every version has its own fingerprints: always compare with the release page for the version you downloaded.
