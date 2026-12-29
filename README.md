# Keymote

Turns a Flipper Zero into a remote control, keyboard and mouse for a computer, phone or tablet. It comes as two apps: **Keymote USB** and **Keymote Bluetooth**.

Keymote started as the Remote app in the [official firmware](https://github.com/flipperdevices/flipperzero-firmware), written by the Flipper Zero team. The Unleashed and Momentum teams added more screens and features, and Keymote builds on their version, with changes by Tyler Akins, Florian Klien and whatshu. It runs on stock firmware, next to the built-in Remote app.

## Install

Install [Keymote USB](https://lab.flipper.net/apps/keymote_usb) or [Keymote Bluetooth](https://lab.flipper.net/apps/keymote_ble) from the Flipper Apps Catalog, on the web or in the mobile app.

To install a file you built yourself, copy keymote_usb.fap to apps/USB or keymote_ble.fap to apps/Bluetooth on the SD card.

For Bluetooth, open Keymote Bluetooth on the Flipper, then pair with "Remote" followed by your Flipper's name. "Bluetooth Unpairing" in the menu forgets every paired device.

## Coming from USB Remote or Bluetooth Remote

Up to version 1.2, these apps were called USB Remote and Bluetooth Remote. Keymote installs as new apps, so it does not take over their settings: choose your keyboard layout again. For Bluetooth, pair again. If you used version 1.2, first remove the old "Remote" entry from your phone or computer. You can also remove "Control", unless you still use the built-in Remote app.

## Controls

Hold Back to leave a screen; see the [screenshots](https://github.com/fidian/flipper-hid-app/tree/master/screenshots). A short press of Back leaves the clicker and jiggler screens.

- **Keynote, Keynote Vertical**: Left/Right previous/next slide, Up/Down volume, OK is Space, Back is Backspace and "back"
- **Reveal**: For [reveal.js](https://revealjs.com/). Arrow keys, including Up/Down for vertical slides; OK is Space; Back is Backspace and "back". Hold Up for full screen, Down for a black screen, Left for Esc (overview).
- **Keyboard, Numpad**: Arrows pick a key, OK types it, Back is Backspace. Ctrl, Alt and Cmd stay on until pressed again; so does Shift, which on some layouts has an AltGr step (see below). On the Keyboard screen, a badge in the top-right corner shows the active layout (US by default).
- **Keyboard Layout**: Pick the keyboard layout the connected device uses, so the on-screen keys show and type the right characters on a non-US device. See below.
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

TikTok / YT Shorts works as a mouse, apart from volume. The phone has to accept a mouse. On an iPhone, turn on AssistiveTouch (Settings > Accessibility > Touch); without it only the volume works.

## Keyboard layout

The Flipper sends key positions, not characters. The connected device turns them into characters with its own keyboard layout, so the two layouts have to match. With a US layout on the Flipper and a German one on the device, pressing z types y.

Choose the device's layout in **Keyboard Layout**, and the keys on the Flipper's screen move to where that layout has them. With de-DE.kl, z is between t and u. The device never tells the Flipper which layout it uses, so the app cannot choose it for you.

The app remembers your choice; Keymote USB and Keymote Bluetooth each have their own. Without one, the keyboard is US. To go back to US, choose en-US.kl.

The layouts are the files that Bad USB uses, in badusb/assets/layouts on the SD card. The firmware comes with them.

- The Shift key on the screen has a third step on layouts that use AltGr: press it once for Shift, twice for AltGr, and a third time to go back.
- An accent above a small dotted box is an accent key. Press it, then a letter: ´ and e type é. To type an accent such as ^ or ~ on its own, press Space after it. Windows, Mac and Linux differ a little here, so if ^, ~ or a backtick does not appear, press Space.
- The files only contain the characters of a US keyboard. For the layouts that come with the firmware, the app adds the others, such as ö and é. With your own layout file, those keys stay blank. Characters that have no key of their own are on the AltGr step. If you change one of the firmware's files, rename it so that the app does not add the wrong letters.
- Apple keyboards have some symbols in other places, so @ or { may not match on a Mac, iPhone or iPad. The layouts with mac in their name are for these.
- The layout only changes the Keyboard screen. Shortcuts on other screens, such as PushToTalk, still assume a US layout.
- A blank key types whatever the device has in that place.

## Building

Install [ufbt](https://github.com/flipperdevices/flipperzero-ufbt), then run these in this folder:

- **ufbt update --channel=release** gets the SDK.
- **ufbt** writes keymote_usb.fap and keymote_ble.fap to the dist folder.
- **ufbt lint** checks formatting.
- **ufbt launch APPID=keymote_usb** (or keymote_ble) installs and starts one app on a connected Flipper.

## License

[GPL-3.0](https://github.com/fidian/flipper-hid-app/blob/master/LICENSE), the same as the firmware it comes from.
