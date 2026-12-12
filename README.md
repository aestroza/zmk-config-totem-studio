# TOTEM — ZMK Firmware Config

[![Build ZMK firmware](../../actions/workflows/build.yml/badge.svg)](../../actions/workflows/build.yml)

> Custom ZMK configuration for the [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) 38-key split keyboard. Features a clean QWERTY base, dedicated thumb modifiers, navigation & numeric keypad layers, symbol & function layers, media & mouse emulation, comprehensive combos, macros, real-time [ZMK Studio](https://zmk.studio/) support, and [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) integration.

> [!IMPORTANT]
> **After Flashing: Restore Stock Settings in ZMK Studio!**  
> When you flash a new firmware onto your keyboard, ZMK automatically loads any existing custom layout saved in the controller's internal flash memory (NVS / Non-Volatile Storage). To ensure your keyboard loads the newly compiled firmware layout without stale overrides:
> 1. Plug in your **left half** via USB.
> 2. Open **[zmk.studio](https://zmk.studio/)** in a WebUSB-compatible browser (Chrome, Edge, or Brave) and click **Connect**.
> 3. Click **"Reset Keymap" / "Restore Defaults"** (or discard changes). This clears previous NVS overrides so the keyboard immediately runs the exact keymap compiled in firmware.

> [!WARNING]
> **Keymap Editor's GitHub login is being shut down.** Its author plans to [turn off the server](https://github.com/nickcoutsos/keymap-editor/wiki/Discontinuing-GitHub-Integration), so saving straight to GitHub will stop working. The editor itself stays online. Edit the local file instead: see [Editing the keymap](#editing-the-keymap).

---

## Keymap

![Keymap](keymap-drawer/totem.svg)

*Auto-generated with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) on every push.*

---

## Layout Overview

This configuration is designed for maximum typing speed and ergonomics on a 38-key split columnar keyboard:

- **QWERTY base** with dedicated thumb modifiers and outer pinky keys (no home row mod-taps to prevent misfires during fast typing).
- **Navigation & number layer (NAVNUM)** on right middle thumb hold.
- **Symbol & function layer (SYMFN)** on left middle thumb hold.
- **AltGr on the right outer thumb**, for Spanish accents on both macOS and Windows.
- **Media & Bluetooth layer (MEDIA)** accessible via dual-thumb combo (`Left Thumb 2 + Right Thumb 2`).
- **Mouse emulation layer (MOUSE)** accessible via inner dual-thumb combo (`Left Thumb 3 + Right Thumb 1`).
- **Rich combo suite** for one-handed shortcuts (Tab, Enter, Backspace, Equal, Plus, Minus, Search, Tilde, Media & Mouse layers).
- **Custom macros** for macOS Hyper key (`Cmd+Alt+Ctrl+Shift`) and degree symbol (`°`).

### Thumb & Outer Keys

| Key Position | Tap | Hold |
|:---|:---|:---|
| **Left Outer Pinky** | `Escape` | `Left Ctrl` |
| **Left Thumb 1 (Outer)** | `Tab` | `Left Command` (Win key on Windows) |
| **Left Thumb 2 (Middle)** | `Backspace` | `SYMFN` (Layer 1) |
| **Left Thumb 3 (Inner)** | `Left Shift` | `Left Shift` |
| **Right Thumb 1 (Inner)** | `Space` | `Space` |
| **Right Thumb 2 (Middle)** | `Shift+Delete` | `NAVNUM` (Layer 2) |
| **Right Thumb 3 (Outer)** | `Shift+Tab` | `Right Alt` (AltGr) |
| **Right Outer Pinky** | `'` | none |

There is no Left Alt to hold on the base layer. For Alt+Tab and Alt+arrows on Windows, hold `NAVNUM` plus Left Thumb 2, which is `Left Alt` on that layer.

---

## Layers

### 0. BASE
Standard QWERTY layout with dedicated modifiers located on the thumb cluster and outer pinky keys for maximum typing speed without mod-tap misfires on alpha keys.

### 1. SYMFN (Symbol & Function)
*Hold Left Thumb 2.*

| | Left hand | Right hand |
|:---|:---|:---|
| Top | `\|` `@` `¿` `$` `%` | `#` `&` `?` `Backspace` `Delete` |
| Home | `¡` `{` `[` `(` `/` | `\` `)` `]` `}` `!` |
| Bottom | `F2` to `F6` | `F7` to `F11` |
| Outer / thumbs | `F1` | `Space`, `Right Alt`, `Right Command`, `F12` |

`¡` is sent as `Alt+1` and `¿` as `AltGr+Shift+/`. These are macOS shortcuts. On Windows use the base layer's AltGr + `/` for `¿`, with the custom layout.

### 2. NAVNUM (Navigation & Numbers)
*Hold Right Thumb 2.*

| | Left hand | Right hand |
|:---|:---|:---|
| Top | `Tab` `Home` `Up` `End` `Insert` | `^` `7` `8` `9` `+` |
| Home | `Caps Lock` `Left` `Down` `Right` `Caps Lock` | `*` `4` `5` `6` `-` |
| Bottom | `Insert` `Page Down` `Enter` `Page Up` `Enter` | `0` `1` `2` `3` `=` |
| Outer / thumbs | `Esc / Left Ctrl`, `Left Command`, `Left Alt`, `Left Shift` | `Num Lock` (outer thumb), `Hyper` |

### 3. MEDIA & Bluetooth
*Activated via dual-thumb combo (`Left Thumb 2 + Right Thumb 2`): Hold for MEDIA layer, Tap for Right Alt.*
- **App Launchers:** Messages (`C_AL_INSTANT_MESSAGING`), Calculator (`C_AL_CALC`), Calendar (`C_AL_CALENDAR`).
- **Media Controls:** Stop, Previous, Play/Pause, Next.
- **Volume & Screen:** Volume Up, Volume Down, Mute, Brightness Up, Brightness Down.
- **Bluetooth Management:** Select profiles 0–3 (`BT_SEL 0` to `BT_SEL 3`) on bottom row, clear the current profile (`BT_CLR`) on `P`, and clear **all** profiles (`BT_CLR_ALL`) on the right outer pinky.

### 4. MOUSE
*Activated via inner dual-thumb combo (`Left Thumb 3 + Right Thumb 1`): Hold for MOUSE layer, Tap for Left Alt.*
- **Mouse Movement:** `mmv MOVE_UP`, `mmv MOVE_DOWN`, `mmv MOVE_LEFT`, `mmv MOVE_RIGHT` with accelerated steps (`MOVE_X(±300)`, `MOVE_Y(±300)`).
- **Scrolling:** `msc SCRL_UP`, `msc SCRL_DOWN`, `msc SCRL_LEFT`, `msc SCRL_RIGHT`.
- **Mouse Buttons:** Left Click (`mkp LCLK`), Right Click (`mkp RCLK`), and Middle Click (`mkp MCLK`).

---

## Combos

All combos are configured with idle timeouts and prior-idle requirements to ensure they never accidentally trigger during fast typing.

| Combo | Physical Keys | Key Positions | Output |
|:---|:---|:---|:---|
| **Tab** | `Q + W` | `0 + 1` | `Tab` |
| **Quick Search** | `W + E + R` | `1 + 2 + 3` | `C_AC_SEARCH` |
| **Backspace** | `I + O` | `7 + 8` | `Backspace` |
| **Plus** | `O + P` | `8 + 9` | `+` |
| **Enter (left)** | `S + D + F` | `11 + 12 + 13` | `Enter` |
| **Enter (right)** | `J + K + L` | `16 + 17 + 18` | `Enter` |
| **Tilde** | `K + L` | `17 + 18` | `~` |
| **Minus** | `L + ;` | `18 + 19` | `-` |
| **Equal** | `. + /` | `28 + 29` | `=` |
| **Media Layer** | `L-Thumb 2 + R-Thumb 2` | `32 + 35` | Hold for MEDIA, tap for Right Alt |
| **Mouse Layer** | `L-Thumb 3 + R-Thumb 1` | `33 + 34` | Hold for MOUSE, tap for Left Alt |

---

## Custom Macros

- **`&hyper`**: Macro that presses `LGUI + LALT + LCTRL + LSHFT`. Perfect for application launcher and window management shortcuts (Raycast, Alfred, Rectangle, Aerospace) without shortcut collisions.
- **`&degree`**: Macro for macOS degree symbol `°` (`Shift + Option + 8`).

---

## Behavior Tuning

```dts
&mt {
    flavor = "hold-preferred";
    tapping-term-ms = <250>;
    quick-tap-ms = <210>;
    require-prior-idle-ms = <150>;
};

&lt {
    flavor = "balanced";
    tapping-term-ms = <300>;
    quick-tap-ms = <220>;
};
```

- **Mod-Tap (`&mt`):** pressing another key while holding gives the modifier at once, so quick `Ctrl+C` works. Within 150 ms of typing another key it counts as a tap.
- **Layer-Tap (`&lt`):** `balanced` switches layer when another key is pressed and released during the hold.

---

## Hardware

| Component | Details |
|:---|:---|
| **Keyboard** | [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) — 38-key columnar stagger split |
| **MCU** | Seeed Studio XIAO BLE (nRF52840) |
| **Firmware** | [ZMK Firmware](https://zmk.dev/) (Zephyr 4.1, main branch) |
| **Features** | ZMK Studio, Mouse keys, Bluetooth 5.0 |

---

## Editing the keymap

### 1. Keymap Editor, with the local file

[Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) stays online, but its GitHub login is going away. In Chrome, Edge or Brave:

1. Run `git pull` in this repo.
2. Open the editor and choose the **FileSystem** source, then this repo's keymap. In other browsers use **Clipboard**, and paste `config/totem.keymap` in and back out.
3. Save, then check `git diff`, commit and push. GitHub Actions builds the firmware.

`config/info.json` gives the editor the 38-key layout. If it adds brackets around a layer name, such as `&lt (NAVNUM)`, remove them: they break the keymap diagram job, though not the firmware.

### 2. ZMK Studio

[ZMK Studio](https://zmk.studio/) allows you to edit your keymap in real time over WebUSB — no reflashing or code commits required.

#### How to Connect

1. **Plug in the left half** via USB (Studio RPC is enabled on the left half).
2. Open [zmk.studio](https://zmk.studio/) in a WebUSB-compatible browser (Chrome, Edge, Brave).
3. Click **Connect** and select your TOTEM device.
4. Edit your keymap in real time!

#### Build Configuration

Studio support is configured in `build.yaml` for the left half:

```yaml
- board: xiao_ble//zmk
  shield: totem_left
  snippet: studio-rpc-usb-uart
  cmake-args: -DCONFIG_ZMK_STUDIO=y -DCONFIG_ZMK_STUDIO_LOCKING=n
```

- `CONFIG_ZMK_STUDIO=y` — enables the Studio RPC endpoint.
- `CONFIG_ZMK_STUDIO_LOCKING=n` — disables security lock for frictionless editing.
- `snippet: studio-rpc-usb-uart` — routes Studio communication over USB serial.

---

## Firmware Configuration

Key settings in `config/totem.conf`:

| Setting | Value | Purpose |
|:---|:---|:---|
| `CONFIG_ZMK_MOUSE` | `y` | Enable mouse key emulation (movement, scroll, click) |
| `CONFIG_ZMK_USB_LOGGING` | `n` | Disable USB logging for production performance |

---

## Getting the Firmware

Firmware builds automatically via GitHub Actions on every push.

1. Go to the [Actions](../../actions) tab in your GitHub repository.
2. Open the latest successful **Build ZMK firmware** run.
3. Download the `firmware` artifact. It contains a `.uf2` file for each half.

### Flashing

1. Double-tap the reset button on the XIAO BLE controller to enter bootloader mode.
2. A USB storage volume will appear (e.g. `XIAO-BLE`). Drag the corresponding `.uf2` file onto it.
3. Flash the **left half first** (`totem_left`), then the **right half** (`totem_right`).
4. **Important:** After flashing, open [zmk.studio](https://zmk.studio/) and click **"Reset Keymap"** to ensure previous NVS overrides are cleared.

---

## Repository Structure

```
├── config/
│   ├── totem.keymap        # Keymap definition (layers, combos, macros, behaviors)
│   ├── totem.conf          # Firmware features (mouse keys, logging)
│   ├── info.json           # Keymap Editor (Nick Coutsos) physical layout mapping
│   └── west.yml            # ZMK module manifest (main branch)
├── boards/shields/totem/   # Board shield definition (matrix, pins, layout)
├── keymap-drawer/          # Auto-generated keymap diagrams
│   ├── config.yaml         # Diagram styling + mouse key labels
│   ├── totem.yaml          # Parsed keymap data
│   └── totem.svg           # Visual keymap diagram
├── build.yaml              # GitHub Actions build matrix (ZMK Studio config)
└── .github/workflows/
    ├── build.yml           # Firmware build workflow
    └── draw-keymaps.yml    # Keymap diagram generator workflow
```

---

## Credits

- [TOTEM Keyboard](https://github.com/GEIGEIGEIST/TOTEM) by GEIGEIGEIST
- [ZMK Firmware](https://zmk.dev/)
- [Keymap Editor](https://github.com/nickcoutsos/keymap-editor) by Nick Coutsos
- [keymap-drawer](https://github.com/caksoylar/keymap-drawer) by caksoylar
- [urob/zmk-config](https://github.com/urob/zmk-config) — combo and behavior tuning reference
