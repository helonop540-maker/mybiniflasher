# Mybini Flasher

A modern, browser-based **WebUSB Fastboot & ADB Utility** styled with **Windows 11 Fluent Design (Mica/Acrylic)** and an interactive **Three.js 3D** backdrop. Flash Generic System Images (GSI) directly from your desktop browser or **phone-to-phone via USB OTG**—without installing platform-tools or command-line binaries.

---

## 💬 Community & Support

* **Telegram Community:** [@nopsgsi on Telegram Web](https://web.telegram.org/k/#@nopsgsi)

---

## ✨ Key Features

* **Zero-Install WebUSB Engine:** Communicates directly with Android devices over USB in **Bootloader Fastboot**, **Userspace Fastbootd**, and **ADB** modes using the browser's native `navigator.usb` API.
* **Desktop & Mobile OTG Responsive UI:** Adaptive layout engineered for both wide desktop monitors and smartphone viewports—enabling **phone-to-phone GSI flashing** using a USB OTG adapter and Chrome for Android.
* **Smart `.img` Validation:** Automatically inspects magic headers (`0xED26FF3A`) to distinguish between **Android Sparse Images** and **Raw Ext4/EROFS Images** before streaming.
* **Automated GSI Preparation Workflow:**
  * Auto-detects active A/B slots (`_a` / `_b`) or allows manual slot selection.
  * Optional logical `product` partition deletion (`delete-logical-partition:product`) to free up `super` partition space on dynamic-partition devices.
  * Optional `userdata` wipe (factory reset) and automatic post-flash reboot.
* **Real-Time Telemetry:** Displays live transfer speed (`MB/s`), estimated time remaining (`ETA`), percentage progress bar, and timestamped Fastboot/ADB logs.
* **Integrated Power & Reboot Menu:** One-click reboot into **System**, **Bootloader**, **Fastbootd (Userspace)**, or **Recovery**.
* **Interactive Dual-Mode CLI Terminal:** Built-in terminal supporting both `adb` commands (`adb devices`, `adb reboot fastboot`, `adb shell ...`) and raw `fastboot` commands (`getvar:all`, `erase`, `flash`, `reboot-bootloader`).
* **Windows 11 Fluent UI + 3D Backdrop:** Features frosted Mica glass panels, Light/Dark theme switcher, 3D Focus toggle, and cursor-reactive Three.js particle/ring rendering.

---

## 🖥️ Interface Layout Overview (Text Diagram)

```text
+-----------------------------------------------------------------------------------+
| [Logo] GSI Flasher Pro v2.4 (WebUSB Fastboot & ADB)                               |
|        [ ● Bootloader Fastboot | codename ]  [ Connect USB ]  [ Reboot ▾ ]  [@tg] |
+-----------------------------------------------------------------------------------+
|  [ Flash GSI ]   [ Device & Partitions ]   [ Terminal CLI ]   WebUSB / OTG Ready  |
+-----------------------------------------+-----------------------------------------+
|  1. SELECT OR DRAG GSI IMAGE (.img)     |  FLASHING PROGRESS                84%   |
|  +-----------------------------------+  |  [==========================>    ]      |
|  |  system-gsi-arm64-ab.img          |  |  Speed: 38.4 MB/s         ETA: 00:12    |
|  |  2.85 GB • Android Sparse Image   |  +-----------------------------------------+
|  +-----------------------------------+  |  LIVE FASTBOOT / ADB LOG                |
|                                         |  [FASTBOOT] Connected        |
|  2. PARTITION & FLASHING OPTIONS        |  [OKAY] delete product_a     |
|  [ Auto Slot ] [ Slot A ] [ Slot B ]    |  [FLASH] Streaming system_a  |
|  [x] Disable Verity & Verification      |  ...                                    |
|  [x] Delete Logical Product             |                                         |
|  [ ] Wipe Userdata (Factory Reset)      |                                         |
|  [x] Auto Reboot After Completion       |                                         |
|                                         |                                         |
|  [        ⚡ START FLASHING GSI        ] |                                         |
+-----------------------------------------+-----------------------------------------+
