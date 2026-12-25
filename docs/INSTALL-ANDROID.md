<img src="../assets/hdr-install-android.png" alt="INSTALL ON ANDROID" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

For **PuntBrush** on an Android tablet. PuntBrush isn't in the Play Store, so you install the APK file yourself. About two minutes.

> [!IMPORTANT]
> **Updating from PuntBrush 1.0.5 or older?** Since 1.0.6 the app is signed with a new key, so Android won't install it over the old app. Uninstall PuntBrush first (its shows and settings on this tablet go with it; to keep a show, send it off the tablet first), then install the new one. From 1.0.6 on, each version installs over the last as usual.

## STEP BY STEP

<table>
<tr><td width="56"><img src="../assets/step-1.png" alt="1" width="48"></td><td><b>ON THE TABLET, DOWNLOAD</b> <a href="https://github.com/lightiberius/tiberius-claudius/releases/download/puntbrush-v1.0.8/PuntBrush.apk"><code>PuntBrush.apk</code></a> in Chrome (or your browser). If it warns that the file could be harmful, tap <b>Download anyway</b>.</td></tr>
<tr><td><img src="../assets/step-2.png" alt="2" width="48"></td><td><b>TAP THE FILE</b> when the download finishes (or open <b>Files → Downloads</b> and tap <code>PuntBrush.apk</code>).</td></tr>
<tr><td><img src="../assets/step-3.png" alt="3" width="48"></td><td><b>ALLOW THE SOURCE.</b> The first time, Android says it isn't allowed to install unknown apps from this source. Tap <b>Settings</b>, switch on <b>Allow from this source</b>, then press <b>Back</b>.</td></tr>
<tr><td><img src="../assets/step-4.png" alt="4" width="48"></td><td><b>TAP INSTALL</b>, then <b>Open</b>. PuntBrush is now in your apps.</td></tr>
</table>

<img src="../assets/mock-android-install.png" alt="Illustration: 1 tap Settings, 2 switch on Allow from this source, 3 tap Install" width="100%">

> [!TIP]
> Once PuntBrush is installed you can switch **Allow from this source** back off: Settings → Apps → Special app access → *Install unknown apps* → your browser or Files → off.

> [!NOTE]
> Google Play Protect may ask to scan the app, or say it doesn't recognise the developer. Choose **Scan app** or **Install anyway**. Wording differs between tablet makers.

## PERMISSIONS

- **Microphone:** asked for **only when you switch on LISTEN** (AUDIO IN, for tempo from the music). Say no and everything else works; the line shows MICROPHONE NOT ALLOWED.
- **Network:** used for NDI®, Art-Net, sACN and OSC on your show network. Put the tablet on the same Wi-Fi or network as your console.

## WHERE THINGS GO

Everything (shows, presets, reports, videos and images) is in:

```
Android/data/work.tiberius.puntbrush/files
```

To copy videos or images on and off, plug the tablet into a computer with a USB cable and open that folder.

## GOOD TO KNOW

- **MIDI** is Windows-only for now. On the tablet, use **OSC**.
- **Update:** download the new `PuntBrush.apk` and install it over the old one. Your shows stay.
- **Uninstall** removes the app *and* its data folder, so copy your shows off first.
- **Help** is inside the app: **SETTINGS → HELP**.

<sub>NDI® is a registered trademark of Vizrt NDI AB · <a href="https://ndi.video">ndi.video</a> · Screens marked ILLUSTRATION show what to expect; yours may look slightly different.</sub>
