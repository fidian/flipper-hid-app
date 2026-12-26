# HID App for Flipper Zero

Turns a Flipper Zero into a remote control, keyboard and mouse for a computer, phone or tablet. It builds as two apps: **USB Remote** and **Bluetooth Remote**.

This is the HID app from [Momentum firmware](https://github.com/Next-Flip/Momentum-Firmware), itself based on the [official firmware's](https://github.com/flipperdevices/flipperzero-firmware) app, packaged to run on stock firmware.

## Install

Install [USB Remote](https://lab.flipper.net/apps/hid_usb) or [Bluetooth Remote](https://lab.flipper.net/apps/hid_ble) from the Flipper Apps Catalog, on the web or in the mobile app.

To install a file you built yourself, copy hid_usb.fap to apps/USB or hid_ble.fap to apps/Bluetooth on the SD card.

For Bluetooth, open Bluetooth Remote on the Flipper, then pair with "Remote" followed by your Flipper's name. "Bluetooth Unpairing" in the menu forgets every paired device.

Version 1.2 shows up as a new Bluetooth device: remove the old "Control" entry from your phone or computer and pair again.

## Controls

Hold Back to leave a screen; see the [screenshots](https://github.com/fidian/flipper-hid-app/tree/master/screenshots). A short press of Back leaves the clicker and jiggler screens.

- **Keynote, Keynote Vertical**: Left/Right previous/next slide, Up/Down volume, OK is Space, Back is Backspace and "back"
- **Reveal**: For [reveal.js](https://revealjs.com/). Arrow keys, including Up/Down for vertical slides; OK is Space; Back is Backspace and "back". Hold Up for full screen, Down for a black screen, Left for Esc (overview).
- **Keyboard, Numpad**: Arrows pick a key, OK types it, Back is Backspace. Shift, Ctrl, Alt and Cmd stay on until pressed again. A badge in the top-right corner shows the active keyboard layout (US by default).
- **Keyboard Layout**: Pick the keyboard layout the connected device uses, so the on-screen keys type the characters you expect on a non-US device. See below.
- **Media**: Up/Down volume, Left/Right track, OK play/pause
- **Media (Android)**: For Android apps that ignore the Media screen. Volume and Left/Right are sent as keyboard keys, so Left/Right are arrow keys.
- **Apple Music macOS**: Like Media, with Apple Music's own volume shortcuts
- **Movie**: Up/Down volume, Left/Right arrow keys to seek, OK play/pause
- **Mouse**: Arrows move, OK left click (hold to drag), Back right click
- **TikTok / YT Shorts**: Up/Down scroll, Left/Right volume, OK double tap to like, Back pause
- **Mouse Clicker**: OK start/stop, Up/Down click rate
- **Mouse Jiggler**: OK start/stop, Left/Right interval
- **Mouse Jiggler Stealth**: OK start/stop, Up/Down shortest wait, Left/Right longest wait; moves are random
- **PushToTalk**: Pick a system and meeting app, then hold OK to talk, Back toggles mute. Hold Left for help.

### Keyboard layout

The on-screen keyboard is laid out as US QWERTY. HID sends key *positions*, not characters, and the connected device maps each position using whatever layout it is set to. So on a device set to, say, German, pressing the US `z` position types `y`.

Use **Keyboard Layout** to tell the app which layout the device uses. It reads the same `.kl` layout files the Flipper's BadUSB uses, from `badusb/assets/layouts` on the SD card (`en-US.kl`, `de-DE.kl`, `fr-FR.kl`, and so on — about 30 ship with official firmware). Pick one and the app translates each character you type on the US on-screen keyboard into the key position and modifiers that produce that character on the chosen layout. The choice is remembered across restarts. With no layout chosen it uses the built-in US map, exactly as before.

The layout cannot be detected automatically: HID is one-way, so the device never tells the Flipper which layout it is using. You have to set it to match.

Limitation: only characters produced by a single key press (optionally with Shift or AltGr) are supported. Characters that need a dead key or a multi-key sequence on the target layout (for example accented letters typed as `´` then `e`) are out of scope for now. If a character on the US keyboard does not exist on the chosen layout, the app falls back to the US key position.

If you do not want to install layout files, the alternative is to set the device itself to a US layout so it matches the screen.

TikTok / YT Shorts works as a mouse, apart from volume. The phone has to accept a mouse. On an iPhone, turn on AssistiveTouch (Settings > Accessibility > Touch); without it only the volume works.

## Building

Install [ufbt](https://github.com/flipperdevices/flipperzero-ufbt), then run these in this folder:

- **ufbt update --channel=release** gets the SDK.
- **ufbt** writes hid_usb.fap and hid_ble.fap to the dist folder.
- **ufbt lint** checks formatting.
- **ufbt launch APPSRC=hid_usb** (or hid_ble) installs and starts one app on a connected Flipper.

## License

[GPL-3.0](https://github.com/fidian/flipper-hid-app/blob/master/LICENSE), the same as the firmware it comes from.
