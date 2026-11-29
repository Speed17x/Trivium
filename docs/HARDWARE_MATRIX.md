# Supported Devices & Compatibility — **Trivium**

Don't worry about chipsets or USB IDs — look up your headphone, cable, or DAC by **brand** below.

> **Status Legend:** ✅ **Tested on real hardware** · 🧪 **Ready for community testing** (implemented from verified protocol specs, awaiting user hardware confirmation)

---

## 1. Works with ANY Headphone (Bluetooth, 3.5mm, or Standard USB)

Even if your headphone or DAC does not have built-in hardware EQ, **Trivium includes full system-wide Parametric EQ** for every audio output:

| Operating System | Engine | What You Get | Status |
| :--- | :--- | :--- | :--- |
| **Linux** | PipeWire `filter-chain` + auto-profile daemon | 10-band PEQ · Auto Preamp · Output Gain/Attenuation (`-30.0` to `+12.0 dB`) | ✅ Verified on Arch Linux (Hyprland & KDE Plasma 6) |
| **Android 9+** | System-wide `DynamicsProcessing` (32B) | 32-band EQ · Preamp · **Volume/Output Attenuation (`-30.0` to `+12.0 dB`)** for sensitive IEMs | ✅ Signed APK + JUnit tests passing |
| **Windows 10/11** | Equalizer APO | 10-band PEQ · Auto Preamp · Output Gain/Attenuation (`-30.0` to `+12.0 dB`) | Functional Beta (`Trivium-Setup-x64.exe`) |
| **Offline Exporters** | File export | Equalizer APO `.txt`, EasyEffects `.json`, CamillaDSP `.yaml`, Wavelet 127-band `.txt` | ✅ Unit tested |

---

## 2. Direct Hardware DSP Support by Brand (No Proprietary App Needed)

Click a brand to see supported models:

<details open>
<summary><b>Moondrop</b> (USB-C DSP Cables, IEMs, Dongles & Wireless)</summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Moondrop Chu 2 DSP** | USB-C | 5 | Yes | ✅ Tested on real hardware |
| **May / Quark 2 / Jiu / CDSP** | USB-C | 5 | Yes | 🧪 Open for community testing |
| **FreeDSP / ECHO-B** | USB-C | 9 | Direct | 🧪 Open for community testing |
| **FreeDSP Pro / FreeDSP Mini** | USB-C | 8 | Yes | 🧪 Open for community testing |
| **Rays / AG Rays / Marigold** | USB-C | 8 | Yes | 🧪 Open for community testing |
| **DAWN PRO 2 / Echo A / MOONRIVER 3 / DHA15** | USB-C | 8 | Yes | 🧪 Open for community testing |
| **Golden Ages 2 / Space Travel 2 / Robin / Moca / Edge / Nekocake / BLOCK / Alice** | Bluetooth Classic (SPP) | 5 | Preset switch | 🧪 Open for community testing |

</details>

<details>
<summary><b>FiiO / JadeAudio / SNOWSKY</b> (USB-C Dongles, DACs & Wireless Headphones)</summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **FiiO EH11 / EH13** | Wireless (BLE GATT — Android) | 10 (±20 dB) | Yes | 🧪 Open for community testing |
| **JA11 / JIEZI** | USB-C | 5 | Yes | 🧪 Open for community testing |
| **KA15 / KA17 / BTR13 / BTR17 / QX13 / Q7 / BT11** | USB-C | 10 | Yes | 🧪 Open for community testing |
| **SNOWSKY Melody / TINY** | USB-C | 10 | Yes | 🧪 Open for community testing |

</details>

<details>
<summary><b>Tanchjim</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Zero DSP / One DSP / Tanya DSP** | USB-C | 5 | Yes | 🧪 Open for community testing |
| **Bunny DSP / Stargate II / Space Pro** | USB-C | 5–10 | Yes | 🧪 Open for community testing |

</details>

<details>
<summary><b>Qudelix</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Qudelix-5K / 5K+** | USB-C | 10 | Yes | 🧪 Open for community testing |

</details>

<details>
<summary><b>Topping</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **DX1 II / E50 II / D50 III / DX5 II** | USB-C | 11 | Preview / Sync | 🧪 Open for community testing |

</details>

<details>
<summary><b>Fosi Audio</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **DS3 / ZH3 / K7** | USB-C | 8 | Yes | 🧪 Open for community testing |

</details>

<details>
<summary><b>JDS Labs</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Element IV** | USB-C (CDC Serial) | 12 | Immediate | 🧪 Open for community testing |

</details>

<details>
<summary><b>Audeze</b></summary>

| Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Audeze Maxwell** | Wireless (BLE GATT — Android) | 10 (4 slots) | Yes | 🧪 Open for community testing |

</details>

<details>
<summary><b>Kiwi Ears, CrinEar, JCALLY, Truthear, NiceHCK, LETSHUOER & ddHifi</b></summary>

| Brand & Model | Connection | EQ Bands | Flash Save | Status |
| :--- | :--- | :---: | :---: | :--- |
| **CrinEar Protocol Max** | USB-C | 10 | Yes | 🧪 Open for community testing |
| **Kiwi Ears Allegro Mini / PRO** | USB-C | 5 | Yes | 🧪 Open for community testing |
| **JCALLY JM12** | USB-C | 5 | Yes | 🧪 Open for community testing |
| **Truthear / NiceHCK / LETSHUOER / ddHifi DSP** | USB-C | 5–10 | Yes | 🧪 Open for community testing |

</details>

---

## 3. Don't see your DAC or DSP cable here?

Plug your device in via USB-C and run:
```bash
trivium-cli hid-scan --dump-descriptors --json
```
Open an issue at [Speed17x/Trivium](https://github.com/Speed17x/Trivium/issues) and paste the output — it reads only your device's public USB ID and HID descriptor without modifying anything.

---

## 4. Technical Chipset & Protocol Reference (For Developers)

<details>
<summary>Expand developer table (Chipsets, VIDs, Filter Types, Binary Protocols)</summary>

| Chipset / Protocol Family | Primary VID(s) | Bands | Filters | Gain Range | Transport |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **KTMicro** | `0x31B2` | 5 | PK / LS / HS | ±12 dB | USB HID (`0x4B`, 11B registers) |
| **Moondrop 8-Band** | `0x2FC6`, `0x35D8` | 8 | PK / LS / HS | ±6 / ±12 dB | USB HID (96 kHz Q2.30 biquads) |
| **Conexant Freeman** | `0x35D8` (`0x1496`, `0x149B`) | 9 (fixed) | PK / LS / HS | ±12 dB | USB HID (62B, 44.1/48/96/192 kHz) |
| **WalkPlay** | 19 vendor IDs | 5–10 | PK / LS / HS | ±10 / ±12 dB | USB HID (slot `101` + global gain) |
| **FiiO / JadeAudio / SNOWSKY** | `0x2972`, `0x0A12` | 5–10 | PK / LS / HS | ±12 dB | USB HID (`AA 0A` / `BB 0B` big-endian) |
| **Qudelix-5K** | `0x0A12` | 10 | PK / LS / HS | ±12 dB | USB HID (`0x070F` + V3 88B bitstream) |
| **Topping PEQ** | `0x152A` | 11 | PK / LS / HS | ±12 dB | USB HID (16B frame + CRC-16/MODBUS) |
| **Fosi Audio DS3** | `0x152A` | 8 | PK / LS / HS | ±12 dB | USB HID (`0x77` `float32 LE`) |
| **JDS Labs USB-CDC** | `0x152A:0x88FA` | 12 | 2 LS + 8 PK + 2 HS | ±12 dB | USB-CDC Serial JSON (`Describe`/`Update`) |
| **FiiO BLE GATT** | Service `00001100-...` | 10 | PK / LS / HS | ±20 dB | Android `BluetoothGatt` + Rust codec |
| **Airoha BLE GATT** | Service `5052494d-...` | 10 | PK / LS / HS | ±12 dB | Android `BluetoothGatt` (`05 5A BD`, 193B) |
| **Moondrop Bluetooth SPP** | RFCOMM UUID | 5 | PK | ±12 dB | Linux `AF_BLUETOOTH` + Android `BluetoothSocket` |
| **macOS ARM64** (*Experimental*) | — | — | — | — | Native `aarch64-apple-darwin` via `hidapi` (`macos-shared-device`), unsigned |

</details>
