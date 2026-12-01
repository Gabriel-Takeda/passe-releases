# Passe

**Send photos, files and notes between your phone, tablet and computer. Works over Wi-Fi or with no Wi-Fi at all.**

Passe is like AirDrop, but it works across platforms: iPhone, Android, Windows, Linux and macOS.
Nothing goes through the internet. Files travel straight from one device to the other.

| Desktop, light | Desktop, dark |
|---|---|
| ![Passe on the desktop showing nearby devices](screenshots/desktop-light.png) | ![Passe on the desktop receiving a file](screenshots/desktop-dark.png) |

| Android tablet |
|---|
| ![Passe on an Android tablet](screenshots/tablet.png) |

| Android phone | iPhone |
|---|---|
| <img src="screenshots/android-phone.png" alt="Passe on an Android phone" width="300"> | <img src="screenshots/iphone.png" alt="Passe on an iPhone" width="300"> |

## Download

Get the latest version from the **[Releases page](../../releases/latest)**.

| System | File |
|---|---|
| Windows 10 / 11 | `Passe-x.y.z.msi` (or `.exe`) |
| Ubuntu, Debian, Mint | `passe_x.y.z-1_amd64.deb` |
| Fedora, openSUSE | `passe-x.y.z-1.x86_64.rpm` |
| macOS on Apple Silicon (M1 or later) | `Passe-x.y.z.dmg` |
| Android 10 or later | `Passe-x.y.z.apk`, when attached to the release |

The iPhone app isn't available for download yet.

## Install

### Windows
1. Run the `.msi`.
2. Windows may say *"Windows protected your PC"*, because the installer isn't signed yet. Click
   **More info → Run anyway**.
3. The first time Passe opens, Windows asks whether to allow it through the firewall. Allow it on
   **private networks**. Without this, other devices can't find your computer.

### Linux
```bash
sudo apt install ./passe_*.deb      # Ubuntu, Debian, Mint
sudo dnf install ./passe-*.rpm      # Fedora
```
If you use a firewall, allow TCP port `47820` and mDNS (UDP `5353`). With ufw, for example:
```bash
sudo ufw allow 47820/tcp && sudo ufw allow mdns
```

### macOS
1. Open the `.dmg` and drag **Passe** to **Applications**.
2. The app isn't notarized yet, so the first time you open it, **right-click → Open**. You can also
   use **System Settings → Privacy & Security → Open Anyway**.
3. Allow incoming connections when macOS asks.

### Android
1. Download the `.apk` on the tablet or phone and open it.
2. Allow your browser or file manager to **install unknown apps** when Android asks.
3. Allow notifications if you want to receive files while Passe is closed.

## Getting started

1. Open Passe on both devices.
2. **Pair them once.** Tap the devices icon and choose **Pair a New Device**. One device shows a
   6-digit code and a QR code; type the code or scan the QR on the other one.
3. Paired devices show up on the radar. To send, drag files onto a device on the computer, or tap
   it on the phone or tablet. The other side accepts, and the transfer starts.

Received files go to **Downloads/Passe** on the computer.

### No shared Wi-Fi?
The Android tablet can create a private hotspot and show a QR code. Scan it with the iPhone's
Camera to join, then send as usual. No router and no mobile data needed.

### Receiving in the background
- **Computer:** closing the window keeps Passe in the tray (the menu bar on macOS), so it can still
  receive. To quit, use the tray icon. You can change this in Settings.
- **Android:** turn on **Receive with Passe closed** in the devices panel. A small notification
  keeps Passe reachable, and you can accept files right from it.
- **iPhone:** iOS gives a transfer that's already running about 30 seconds to finish after you leave
  the app.

## Privacy and security

- **No account, no cloud, no tracking.** Passe only talks to devices on your local network.
- **Only paired devices can see each other.** Pairing uses a one-time code and a key exchange
  (ECDH).
- **Everything is encrypted.** File names, notes and file contents are encrypted with
  AES-256-GCM, and every request is signed. Someone on the same Wi-Fi can't see or read what you
  send.
- **Nothing arrives without your OK.** Either side can cancel a transfer at any time.
- Pairing keys are stored in the Keychain (macOS, iOS), Windows DPAPI, the Linux Secret Service or
  the Android Keystore.

## Troubleshooting

**The other device doesn't show up.**
- Make sure both devices are paired, on the same network and have Passe open.
- **iPhone:** allow **Local Network** in Settings → Passe.
- **Computer:** allow Passe through the firewall (see *Install*).
- Some guest or office networks block devices from seeing each other. Use the tablet's hotspot
  instead.

**macOS says the app "is damaged" or "can't be opened".**
Use **right-click → Open**, or **Open Anyway** in Privacy & Security.

## Feedback

Found a bug or have an idea? [Open an issue](../../issues/new). Please include your system,
the Passe version and what happened.
