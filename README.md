<p align="center"><img src="assets/icon-180.png" width="96" alt="Connecta icon"></p>

# Connecta

Use a Windows laptop from your phone. The laptop's screen shows on the phone as live video. The phone is its trackpad, touch screen and keyboard, and the laptop's sound can play on the phone. It works at home on the same Wi-Fi and from any other network.

This repository describes the project. The source code is in a private repository, so this page is where you can see what Connecta does and how it is built. It describes version 0.9.2.

## What it does

- **Live screen.** The laptop's screen streams to the phone over WebRTC in H.264, or in H.265 where the graphics card and the phone both support it.
- **Trackpad, touch and keyboard.** Slide to move the pointer, tap to click, use two fingers to scroll. The phone's own keyboard types on the laptop in any language, with autocorrect and dictation. Tap a text box on the laptop and the phone's keyboard opens by itself.
- **Sound.** The laptop's sound can play on the phone. The laptop's speakers are muted meanwhile and come back when you disconnect.
- **Files and clipboard.** Share a file from any phone app to the laptop, or copy a file in Explorer and save it on the phone. Text copied on one is ready to paste on the other. Everything travels inside the connection the phone already has, and nothing is uploaded to a server.
- **Phone as webcam and microphone.** Discord, Zoom, OBS and browsers can pick "Connecta Phone Camera" from their camera list. It needs no driver and no administrator rights.
- **Game controller.** When a game comes to the front, the phone becomes its controller. A PlayStation or Xbox controller paired to the phone works through it too.
- **Dark screen.** The laptop's own screen can go dark while the phone keeps showing it and working it.
- **Nothing to install at home.** The phone scans a QR code and gets a web page. An Android app adds the camera, the microphone and use away from home. The laptop hands that app to the phone itself.

## Numbers

Measured on the test laptop.

| What | Result |
| --- | --- |
| The laptop program | one 3.7 MB exe |
| Encoding one frame | about 3 ms |
| Buffering on the phone | under 1 ms |
| Laptop screen to phone screen on the test rig, with no network between | 27 ms |
| A game drawing 60 frames a second | reaches the phone at 60 |

The pointer does not wait for the video. The phone draws it and tells the laptop where it is.

## How it works

```
                      set-up messages (sealed)
phone  <------------------------------------------------>  Connecta.exe
       <====== video, sound, control (WebRTC, direct) ====>
```

**Capture.** Windows Desktop Duplication hands over the desktop as a texture on the graphics card, and only when something changed. A still screen costs nothing.

**Encode.** The graphics card's own encoder compresses the picture (NVENC, Quick Sync or AMF, through Media Foundation). The picture never visits main memory. Machines without a hardware encoder fall back to a software one.

**Send.** Video, sound and input travel over one WebRTC connection straight between the two devices. Connecta paces the video itself. A desktop is still most of the time, and estimators made for video calls handle that badly, so it has its own.

**Type.** The laptop cannot see the phone's text box. The page compares the box before and after each change and sends one instruction, "press Backspace N times, then type this". Text goes out as Unicode key events, so it does not depend on the laptop's keyboard layout.

**Away from home.** The laptop keeps a line open to a small relay and listens on a channel named after the pairing. The phone posts its connection request there, and then the two connect to each other directly through both routers. The relay carries a few hundred bytes per connection and cannot read them. You can host the relay yourself.

## Security

Whoever connects can see the screen and use the laptop, so this part got the most care.

- A connection takes a pairing code of 16 random characters. The code never crosses the network. Both sides derive keys from it, and they encrypt and sign every set-up message with XChaCha20-Poly1305.
- Those messages carry the fingerprints of the WebRTC keys, so nobody can sit between the two devices. WebRTC then encrypts the video, sound and control channel (DTLS-SRTP).
- The pairing code alone lets nobody in. Each phone and each browser has its own X25519 key pair, and a device the laptop has not seen needs a click on the laptop's own screen. Laptop and phone both show four digits to compare. Neither side can steer those digits.
- The check goes both ways. The laptop signs what it says, so something that has the link cannot pass for the laptop and put its own screen on your phone.
- The tray menu lists every allowed device. One click cuts a device off.

## Built with

| Part | Technology |
| --- | --- |
| Laptop program | Rust, Win32, Direct3D 11, Media Foundation |
| Streaming | WebRTC through the `str0m` crate, H.264 and H.265, Opus audio |
| Encryption | XChaCha20-Poly1305, X25519, HKDF, SHA-2 |
| Phone page | plain JavaScript, HTML and CSS |
| Android app | Java |
| Virtual camera | a DirectShow source, written in Rust |

The page the phone's browser loads is public, in [connecta-page](https://github.com/IsmaielElShafey0/connecta-page).

## Testing

The tests start their own copy of Connecta with its own settings folder, so it can run beside the real one. There are Rust unit tests, Node scripts for the crypto, the relay and the server, test rigs that drive the phone page in a headless Chrome, and runs of the Android app in emulators on Android 16 and 17.

## Limits

- Windows 10 and 11 only on the laptop side.
- From another network, the phone gets through only if the home router lets it. No server carries the picture when that fails.
- The lock screen and "allow this app" prompts cannot be seen or used from the phone. Windows keeps them on a desktop that normal programs cannot reach.
- Protected video, such as some streaming services, shows as black.
- The phone's microphone needs a virtual audio cable driver on the laptop, such as VB-CABLE.

## Author

Ismaiel ElShafey. The source code is private.
