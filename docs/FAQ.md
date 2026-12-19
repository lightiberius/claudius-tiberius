<img src="../assets/hdr-faq.png" alt="QUESTIONS AND ANSWERS" width="100%">

[← BACK TO THE FRONT PAGE](../README.md)

**Jump to:**
[Is it really free?](#is-it-really-free) ·
[Windows warned me](#windows-warned-me-is-it-safe) ·
[NDI missing in VU](#vu-says-ndi-is-missing) ·
[Nothing on the network](#my-console-cant-see-anything) ·
[MIDI](#does-midi-work-everywhere) ·
[Where are my shows?](#where-are-my-shows) ·
[Report a problem](#how-do-i-report-a-problem)

---

### IS IT REALLY FREE?

Yes. Both apps are free under the [MIT License](../LICENSE). No account, no subscription, no adverts. Use them on your shows, at work, wherever.

### DO I NEED A GITHUB ACCOUNT?

No. The download buttons on the [front page](../README.md#how-to-download) work for anyone.

### WINDOWS WARNED ME. IS IT SAFE?

The "Windows protected your PC" box appears because the installers aren't signed with a paid certificate, not because anything was found. Click **More info → Run anyway** ([pictures](INSTALL-WINDOWS.md#if-windows-says-windows-protected-your-pc)). To be extra sure, [check the download's fingerprint](VERIFY-DOWNLOADS.md).

### VU SAYS NDI IS MISSING

VU's NDI® features (the NDI test card, NDI inputs) need the free **NDI Runtime** on the computer. Install **NDI Tools** from [ndi.video](https://ndi.video), then restart VU. Everything else in VU works without it.

**PuntBrush doesn't need this:** NDI comes built in.

### MY CONSOLE CAN'T SEE ANYTHING

Work down this list:

1. **Firewall:** did you click *Allow access* with **Private networks** ticked? ([how to fix it](INSTALL-WINDOWS.md#the-firewall-question))
2. **Same network:** the computer and the console (or media server) must be on the same network. Wi-Fi to a wired show network often isn't.
3. **Network type:** Windows must call your show network **Private**, not Public.
4. **NDI:** in PuntBrush, **I/O → NDI** must say **NDI ON**. Look for the PuntBrush source in your receiver.
5. **Pixels:** in PuntBrush, **I/O → PIXEL OUT** must be on, with the right protocol (Art-Net or sACN), universe and start address.

VU can help: **NETWORK → ART-NET / SACN** shows what is really arriving (it only listens, it never sends).

### DOES MIDI WORK EVERYWHERE?

MIDI (with LEARN, PROFILES and FEEDBACK) works on **Windows only** for now. On the **Steam Deck, Linux and Android**, control PuntBrush with **OSC**. Tempo can also come from the music (USE BPM) or from your lighting desk (DESK TEMPO).

### WHERE ARE MY SHOWS?

**PuntBrush**

| Machine | Your shows, presets and reports | Your videos and images |
|---|---|---|
| Windows | `Documents\PuntBrush` | `Documents\PuntBrush` |
| Steam Deck / Linux | `~/.config/unity3d/PuntBrush/PuntBrush` | `~/PuntBrush` |
| Android tablet | `Android/data/work.tiberius.puntbrush/files` | same folder |

Shows save themselves every 10 minutes and keep backups: **SETTINGS → SHOW → RESTORE** brings an older copy back. Updating or uninstalling never deletes your Windows or Linux shows (on Android, uninstalling removes the app's folder, so copy it off first).

**VU** keeps its settings, setlists, rig profiles and snapshots in one settings file (SETTINGS shows where). **RIG CHECK → PROFILES → EXPORT APP BACKUP** saves it all to one file.

### CAN I MOVE A SHOW TO ANOTHER MACHINE?

Yes: copy the show file from one machine's shows folder to the other's. Settings that belong to the machine (outputs, MIDI profiles) stay with each machine.

### WHICH CONSOLES WORK?

Anything that takes **NDI®** video (media servers, consoles and processors with NDI input) or **Art-Net / sACN** pixels. PuntBrush was built for pixel mapping into a grandMA3.

### HOW DO I REPORT A PROBLEM?

The quickest way is from inside the app. It fills in the details for you (app version, machine, what was on screen). PuntBrush's reports never include your computer's name or your user name. VU's bug reports and support bundles **mask** the computer and user names, and by default leave out the unlock word, Binder notes and app and folder paths.

- **PuntBrush:** **SETTINGS → TESTING → REPORT**. Choose ISSUE or FEATURE, write a short note, and send it with **EMAIL** (mail app, Gmail or Outlook), or **COPY** it into any message. **SUPPORT** writes us a plain email.
- **VU:** **SETUP → RIG CHECK → HEALTH → BUG REPORT** (or **SUPPORT BUNDLE (ZIP)** for everything), then attach it to an email.

**The support address is `lightiberius@gmail.com`.** (PuntBrush 1.0.0's SUPPORT and REPORT keys use an older address of mine that reaches me too; the next version switches to this one. You can change the address on the SUPPORT key: hold it.)

Please say which app and version (PuntBrush: SETTINGS → APP; VU: bottom of the left rail), which machine, and what you were doing.

### CAN I USE IT FOR SAFETY SYSTEMS?

**No.** Not for safety-critical or life-safety use (rigging, automation, pyrotechnics, special effects, emergency lighting, evacuation or public-address systems). Check your rig yourself before a show.

### WHO MADE THIS?

**Made by Claudius Tiberius — designed and directed by Tiberius and coded by Claude.**

<sub>NDI® is a registered trademark of Vizrt NDI AB · <a href="https://ndi.video">ndi.video</a></sub>
