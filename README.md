<p align="center">
  <img src="assets/icons/efi-icon-256.png" width="160" alt="MSI Katana 15 B13VFK EFI logo">
</p>

# EFI — OpenCore for MSI Katana 15 B13VFK

OpenCore EFI for a macOS 26.7.3 Hackintosh on the **MSI Katana 15 B13VFK (MS-1585)**. The folder is
a copy of the working `EFI/` partition: `Boot/`, `Microsoft/` (Windows boot manager) and `OC/`
(OpenCore, ACPI tables, drivers, kexts, resources and `config.plist`). It contains **27 kexts**,
**11 ACPI tables** and **5 UEFI drivers**.

## Tested device

| | |
|---|---|
| Laptop | MSI Katana 15 B13VFK (MS-1585) |
| CPU | Intel Core i7-13620H — 6 P-cores + 4 E-cores, 10 cores / 16 threads |
| Memory | 16 GB DDR5-5200 |
| GPU | NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB (AD107) + Intel integrated graphics |
| Storage | 1 TB Samsung MZVL41T0HBLB NVMe SSD (Windows and macOS partitions) |
| Display | 1920 × 1080, 144 Hz |
| Audio | HDAUniversal speakers + TGLDmic internal microphone |
| Wi-Fi / Ethernet | Intel Wi-Fi (ForbiddenItlwm) + Realtek RTL8111 Ethernet |
| OS | macOS 26.7.3 (25G342), SMBIOS MacBookPro16,2, boot-args below |

## Security: sanitized config

`OC/config.plist` in this public repository has placeholder values for the device-specific fields:

```
SystemSerialNumber = YOUR_SERIAL_HERE
MLB                = YOUR_MLB_HERE
SystemUUID         = YOUR_UUID_HERE
```

Before using this EFI on a machine, generate or copy your own serial, MLB and UUID (for example with
GenSMBIOS or from your existing OpenCore config). Do not publish real serial numbers or UUIDs.

## Folder layout

```
EFI/
├── Boot/
│   ├── BOOTx64.efi                  OpenCore as the default boot entry
│   └── bootx64-windows-backup.efi   original Windows boot entry backup
├── Microsoft/                       Windows Boot Manager and resources (32 MB, not used by OpenCore)
└── OC/
    ├── ACPI/                        11 SSDT tables
    ├── Drivers/                     AudioDxe, OpenCanopy, OpenRuntime, ResetNvramEntry, apfs_aligned
    ├── Kexts/                       27 kexts (see the table below)
    ├── Resources/                   Audio, Font, Image (Acidanthera/GoldenGate), Label
    ├── Tools/                       NullMothSafe.efi
    ├── OpenCore.efi
    └── config.plist
```

## Boot-args

The full `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82 > boot-args` value:

```
alcid=11 -allow3d ctrsmt=off -ibtcompatbeta revpatch=sbvmm nvfb=1 nvaccel=1
nvfbheads=4 nvfbhidpi=1 nvrmacpibl=1 gfxrst=4 amfi_get_out_of_my_way=0x1 amfi=0x80
ipc_control_port_options=0 nvrmtgp=1 nvrmgps=1 nvrmnvpcf=1 -btleadv
-itlawdlcoexprobe -itlawdliface -itlawdlnativeup -itlawdlcoexrx -itlawdlcoextx
-itlawdlcoexmulti -itlawdlcoexdata -itlawdlmitx -itlawdlelicit -itlawdlcaps
-itlawdlsvcmerge -itlawdlawsync itlawdlintcoal=4 -itlawdlcoexbatx
-itlawdlcoexpeerpause -itlawdlcoexbatrace itlawdltxqueue=4096 -tgldmic
-hcresolve hcboost=2048 nmhdavol=1 amfipresence=0x2 hdauinputs=0 hdaubootargs=1
```

| Flag | Purpose |
|---|---|
| `alcid=11` | audio layout for HDAUniversal / AppleALC-compatible codec |
| `-allow3d`, `nvfb=1`, `nvaccel=1`, `nvfbheads=4`, `nvfbhidpi=1`, `nvrmacpibl=1`, `gfxrst=4` | NVIDIA / NVK graphics stack and display |
| `nvrmtgp=1`, `nvrmgps=1`, `nvrmnvpcf=1` | NVIDIA laptop power budget and GPU power features |
| `amfi_get_out_of_my_way=0x1 amfi=0x80` | AMFI bypass required by the patched GPU/kext stack |
| `amfipresence=0x2` | AMFIPresence TCC hardening + iCloud mode |
| `ipc_control_port_options=0` | legacy 32-bit IPC port compatibility |
| `-btleadv` | BTLEAdvFixup Bluetooth LE advertising fix |
| `-itlawdl*`, `itlawdl*` | Intel Wi-Fi driver flags (ForbiddenItlwm); the `coexprobe` and `coexbatrace` flags are diagnostic |
| `-tgldmic` | Intel Smart Sound DMIC microphone driver |
| `nmhdavol=1`, `hdauinputs=0 hdaubootargs=1` | HDAUniversal output volume and TGLDmic-only input (hides HDAUniversal inputs) |
| `-hcresolve`, `hcboost=2048` | IntelHybridCores P/E-core scheduler and starvation guard |
| `ctrsmt=off`, `-ibtcompatbeta`, `revpatch=sbvmm` | CPU topology and RestrictEvents CPU/message patches |

## Kexts (27)

| Kext | Version | Enabled | Function |
|---|---|---|---|
| Lilu | 1.7.3 | yes | kernel patching base for other kexts |
| **AMFIPresence** | 1.9.4 | yes | TCC entitlement-hardening and library-validation patches for the AMFI bypass |
| **IntelHybridCores** | 0.8.0 | yes | real P/E-core scheduling, HWP, power profiles and telemetry |
| IntelBluetoothFirmware | 2.5.0 | yes | Intel Bluetooth firmware upload |
| BlueToolFixup | 2.7.3 | yes | Bluetooth firmware upload fix on newer macOS |
| BTLEAdvFixup | 0.9.12 | yes | Bluetooth LE advertising fix |
| ForbiddenItlwm | 0.7.0 | yes | Intel Wi-Fi (itlwm driver) |
| BrightnessKeys | 1.0.4 | yes | keyboard brightness keys |
| CpuTopologyRebuild | 2.0.2 | yes | rebuilds CPU topology for the kernel (used with `ctrsmt=off`) |
| ECEnabler | 1.0.6 | yes | reads Embedded Controller fields wider than 8 bits |
| NVMeFix | 1.1.4 | yes | NVMe power management |
| RealtekRTL8111 | 3.0.0 | yes | Realtek Ethernet |
| RestrictEvents | 1.1.7 | yes | hides unsupported CPU/message warnings (`revpatch=sbvmm`) |
| VirtualSMC | 1.3.9 | yes | SMC emulation and sensor key bus |
| SMCBatteryManager | 1.3.9 | yes | battery and AC adapter data |
| SMCLightSensor | 1.3.9 | yes | ambient light sensor (with `SSDT-ALS0`) |
| SMCProcessor | 1.3.9 | yes | CPU temperature, voltage and power sensors |
| SMCSuperIO | 1.3.9 | yes | Super I/O sensors |
| **SMCNvidiaGPU** | 2.6 | yes | NVIDIA GPU temperature, power, clocks, VRAM and PCIe sensors |
| **MSIFanSMC** | 1.0.0 | yes | MSI EC fan RPM sensors (read-only) |
| VoodooI2C | 2.9.1 | yes | I2C bus for the touchpad (plus VoodooGPIO, VoodooI2CServices, VoodooInput plugins) |
| VoodooI2CHID | 1.0 | yes | HID devices on I2C |
| VoodooPS2Controller | 2.3.8 | yes | PS/2 keyboard, mouse and trackpad (VoodooInput plugin disabled) |
| WhateverXe | 0.8.2 | yes | Intel Xe integrated graphics companion |
| NMHDA | 1.0.0 | yes | HDAUniversal audio: speakers, headphone jack and NVIDIA HDMI/DP codec |
| **TGLDmic** | 0.9.4 | yes | internal digital microphone through the Intel Smart Sound DSP |
| AMFIPass | 1.4.1 | **no** | unused; disabled and limited to older kernels (`MaxKernel=24.99.99`) |

**Load order matters:** Lilu first, then VirtualSMC and its SMC plugins, IntelBluetoothFirmware →
BlueToolFixup → BTLEAdvFixup, VoodooI2C → VoodooI2CHID, SMCNvidiaGPU and MSIFanSMC after the SMC
stack, NMHDA before TGLDmic, and AMFIPresence after Lilu. Keep the order in `Kernel > Add` when editing
the config.

## ACPI (11 SSDTs)

| File | Function |
|---|---|
| `SSDT-PLUG-ALT.aml` | `plugin-type=1` for CPU power management (XCPM) |
| `SSDT-PNLF.aml` | panel backlight (`PNLF`) for AppleBacklight |
| `SSDT-GPI0.aml` | GPIO for the I2C touchpad |
| `SSDT-XOSI.aml` | extra `_OSI` so ACPI Windows paths stay active |
| `SSDT-RTCAWAC.aml` | RTC vs AWAC (clock keeps running after sleep) |
| `SSDT-USBX.aml` | USB power table for charging ports |
| `SSDT-XHUB.aml` | extra USB ports on the hub |
| `SSDT-MCHC.aml` | MCHC memory-controller device |
| `SSDT-SBUS.aml` | SMBus |
| `SSDT-ALS0.aml` | ambient light sensor |
| `SSDT-MSI-FAN.aml` | read-only MSI EC methods for fan RPM and temperature |

## UEFI drivers and tools

| Driver | Function |
|---|---|
| `OpenRuntime.efi` | OpenCore runtime services (required) |
| `OpenCanopy.efi` | graphical boot picker |
| `ResetNvramEntry.efi` | "Reset NVRAM" entry in the picker |
| `apfs_aligned.efi` | APFS driver with the alignment used by the macOS partition |
| `AudioDxe.efi` | boots audio output (`--force-device=PciRoot(0x0)/Pci(0x1f,0x3) --force-codec=0`) for the Apple boot chime |

`OC/Tools/NullMothSafe.efi` is a UEFI recovery utility from the NullMoth NVIDIA driver package.
`OC/Resources/Audio/OCEFIAudio_VoiceOver_Boot.mp3` is the boot chime used by AudioDxe.

## Picker and theme

| Key | Value | Meaning |
|---|---|---|
| `PickerMode` | `External` | graphical OpenCanopy picker |
| `ShowPicker` | `true` | show the picker at boot |
| `Timeout` | `5` | 5 seconds before the default entry |
| `HideAuxiliary` | `true` | hide Recovery/Tools helpers; press Space to show them |
| `PickerVariant` | `chris1111\Flavours-IOSDark` | theme name requested by the config |
| `PickerAttributes` | `145` | `1` volume icon + `16` pointer + `128` flavour icon |

**Theme note:** `OC/Resources/Image` in this snapshot contains the **Acidanthera/GoldenGate** theme
(`Background.icns`, `Apple*`, `HardDrive`, `Enter`, `Left`, `Right`, `Selected`, `Lock`, `Password`,
etc.). If the `chris1111\Flavours-IOSDark` theme is not present on the target ESP, OpenCanopy falls
back to the default style. Either copy that theme into `OC/Resources/Image/chris1111/Flavours-IOSDark`
or change `PickerVariant` to `Acidanthera\GoldenGate`.

If the theme reverts to default after editing `config.plist`, restore the two picker keys (replace
`chris1111\Flavours-IOSDark` with `Acidanthera\GoldenGate` if using the bundled theme):

```bash
PL="/Volumes/NO NAME/EFI/OC/config.plist"
sudo cp "$PL" "$HOME/config.plist.bak-$(date +%Y%m%d-%H%M%S)"
/usr/libexec/PlistBuddy -c 'Set :Misc:Boot:PickerVariant Acidanthera\GoldenGate' "$PL"
/usr/libexec/PlistBuddy -c 'Set :Misc:Boot:PickerAttributes 145' "$PL"
plutil -lint "$PL"
```

## config.plist highlights

- `PlatformInfo > Generic > SystemProductName` = `MacBookPro16,2`
- `PlatformInfo > Generic > SystemSerialNumber`, `MLB`, `SystemUUID` = placeholders in this repo;
  replace them before booting
- `Misc > Security > SecureBootModel` = `Disabled`
- `NVRAM > csr-active-config` = `0x0A43` (data `QwoAAA==`, SIP partly disabled for the NVIDIA patch stack)
- `Kernel > Quirks` has the settings for Raptor Lake and the IOHID patch
- `Misc > Security > DmgLoading`, `Vault` and `ScanPolicy` are left at defaults
- `OC/OpenCore.efi` is the OpenCore build that matches this config snapshot

## Install and restore

The repository is a copy of the ESP folder; installing overwrites the whole EFI partition. Make a
backup first and keep an emergency USB boot with the same EFI.

```bash
# 1. inspect and validate the repo copy
plutil -lint OC/config.plist

# 2. back up the current ESP (after mounting it)
diskutil mount disk0s1
sudo rsync -a "/Volumes/NO NAME/EFI/" "$HOME/EFI-backup-$(date +%Y%m%d-%H%M%S)/"

# 3. copy this EFI to the ESP
sudo rsync -a --delete "/path/to/MSI-Katana-15-B13VFK-EFI/" "/Volumes/NO NAME/EFI/"
sync
diskutil unmount "/Volumes/NO NAME"
```

On this machine the ESP can refuse to mount until it is checked; the working order is:

```bash
sudo /sbin/fsck_msdos -fn /dev/rdisk0s1 && diskutil mount disk0s1
```

After replacing the EFI, set your own serial/MLB/UUID in `OC/config.plist`, then reboot.

## Notes and limits

- `Microsoft/` holds the Windows Boot Manager files kept on the ESP; OpenCore does not use them.
- `oc-historical/` (old config backups from the workspace) is intentionally not included in this
  repository; use Git history and ESP backups for rollback.
- `OC/Resources/Image/Acidanthera/GoldenGate` is the theme stored in this snapshot; `PickerVariant`
  still names `chris1111\Flavours-IOSDark` (see the theme note above).
- Wi-Fi, Bluetooth, GPU acceleration, audio and sensors depend on the matching driver stack. Update
  the kext and its companion repo (`IntelHybridCores`, `SMCNvidiaGPU`, `IntelSST-DMIC`, `MSI-EC-Fan`,
  `FakeDAMFI`) together; do not mix kext versions blindly.
- Keep the kext order in `Kernel > Add` intact when editing with OpenCore Configurator or ProperTree.

## Credits and licenses

This repository collects kexts, drivers and resources from several open-source projects. Each
component keeps its own license in its bundle or source repository. Main projects used here:

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) and
  [OpenCanopy](https://github.com/acidanthera/OpenCorePkg) — bootloader and graphical picker
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC),
  [WhateverGreen](https://github.com/acidanthera/WhateverGreen) family and
  [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK)
- [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver) and its forks for the
  NVIDIA/NVK stack
- [ForbiddenItlwm](https://github.com/OpenIntelWireless/itlwm) for Intel Wi-Fi, IntelBluetoothFirmware
  and BlueToolFixup for Bluetooth
- VoodooI2C, VoodooPS2Controller, RealtekRTL8111, NVMeFix, ECEnabler, RestrictEvents,
  CpuTopologyRebuild, BrightnessKeys and WhateverXe by their respective authors
- Project-specific kexts and tools: **AMFIPresence / FakeDAMFI**, **IntelHybridCores**,
  **SMCNvidiaGPU**, **MSI-EC-Fan** and **IntelSST-DMIC (TGLDmic)**
- `chris1111` / Acidanthera themes and resources
