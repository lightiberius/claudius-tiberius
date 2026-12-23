<img src="../assets/hdr-install-linux.png" alt="INSTALL ON STEAM DECK AND LINUX" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

For **PuntBrush** on a Steam Deck or a 64-bit Linux PC (x86-64, Vulkan graphics). About three minutes. No password or root needed.

## ON A STEAM DECK

<table>
<tr><td width="56"><img src="../assets/step-1.png" alt="1" width="48"></td><td><b>SWITCH TO DESKTOP MODE.</b> Press the <b>STEAM</b> button → <b>Power</b> → <b>Switch to Desktop</b>.</td></tr>
<tr><td><img src="../assets/step-2.png" alt="2" width="48"></td><td><b>DOWNLOAD</b> <a href="https://github.com/lightiberius/claudius-tiberius/releases/download/puntbrush-v1.0.4/PuntBrush-linux-x86_64.tar.gz"><code>PuntBrush-linux-x86_64.tar.gz</code></a> (1.0.4, beta) with the web browser. It lands in <b>Downloads</b>.</td></tr>
<tr><td><img src="../assets/step-3.png" alt="3" width="48"></td><td><b>EXTRACT IT.</b> Open <b>Dolphin</b> (the file manager) → Downloads → right-click the file → <b>Extract → Extract archive here</b>. You get a folder called <code>PuntBrush-1.0.4-linux-x86_64</code>.</td></tr>
<tr><td><img src="../assets/step-4.png" alt="4" width="48"></td><td><b>INSTALL IT.</b> Open that folder and double-click <b>Install PuntBrush</b>. If it asks, choose <b>Execute</b>. A window opens and shows the install.</td></tr>
<tr><td><img src="../assets/step-5.png" alt="5" width="48"></td><td><b>ADD TO STEAM?</b> It asks <i>"Add PuntBrush to Steam, so it starts from Game Mode?"</i>. Type <code>y</code> and press Enter. When it says <b>Done</b>, press Enter to close the window.</td></tr>
<tr><td><img src="../assets/step-6.png" alt="6" width="48"></td><td><b>BACK TO GAME MODE</b> (the <i>Return to Gaming Mode</i> icon on the desktop). PuntBrush is in your Library under <b>Non-Steam</b>.</td></tr>
</table>

<img src="../assets/mock-steamdeck-konsole.png" alt="Illustration: the Install PuntBrush window, adding PuntBrush to Steam" width="100%">

> [!TIP]
> Said no to Steam? Double-click **Install PuntBrush** again, or in Steam (Desktop Mode): **Games → Add a Non-Steam Game to My Library…** → tick PuntBrush.

## ON ANOTHER LINUX PC

Extract the file and double-click **Install PuntBrush**, as above. If your desktop opens it as text instead, use a terminal:

```bash
cd ~/Downloads
tar -xzf PuntBrush-linux-x86_64.tar.gz
cd PuntBrush-1.0.4-linux-x86_64
./install.sh
```

PuntBrush then shows up in your applications menu. You can also start it with `~/Applications/PuntBrush/PuntBrush.x86_64`.

## WHERE THINGS GO

| What | Where |
|---|---|
| The app | `~/Applications/PuntBrush` |
| Your shows and settings | `~/.config/unity3d/PuntBrush/PuntBrush` |
| Your videos and images | `~/PuntBrush/Videos` and `~/PuntBrush/Images` |
| Help | inside the app: **SETTINGS → HELP** |

## GOOD TO KNOW

- **Network:** NDI®, Art-Net and sACN work as on Windows. Put the Deck on your show network (a USB-C dock with Ethernet is best).
- **MIDI** is Windows-only for now. On the Steam Deck and Linux, use **OSC** to control PuntBrush.
- **Update:** quit PuntBrush, extract the new version and double-click its **Install PuntBrush**. The app is replaced; your work isn't touched.
- **Uninstall:** run `~/Applications/PuntBrush/uninstall.sh`. It never removes your shows, videos or images.

<sub>NDI® is a registered trademark of Vizrt NDI AB · <a href="https://ndi.video">ndi.video</a> · Screens marked ILLUSTRATION show what to expect; yours may look slightly different.</sub>
