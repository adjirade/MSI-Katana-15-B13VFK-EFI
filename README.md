# EFI — OpenCore for MSI Katana 15 B13VFK

A copy **as-is** of `EFI/` on the ESP (`disk0s1`, volume `NO NAME`) as of 27 November
2026, after the picker was restored to the correct theme. It contains about 480 files /
78 MB, including the `Microsoft/` folder (Windows boot) which OpenCore does not use.

```
EFI/
├── BOOT/
│   └── BOOTx64.efi              OpenCore as default boot entry
├── Microsoft/Boot/              Windows boot manager (left as-is)
└── OC/
    ├── ACPI/                    11 SSDT
    ├── Drivers/                 OpenCanopy, OpenRuntime, ResetNvramEntry, apfs_aligned
    ├── Kexts/                   26 kext
    ├── Resources/               Audio, Font, Image (Acidanthera + chris1111), Label
    ├── Tools/                   NullMothSafe.efi (UEFI utility)
    ├── OpenCore.efi
    └── config.plist
```

## `Misc > Boot` state

| Key | Value | Meaning |
|---|---|---|
| `PickerMode` | `External` | graphical picker (OpenCanopy), not text |
| `ShowPicker` | `true` | picker shown at boot |
| `Timeout` | `5` | 5 seconds then default entry |
| `HideAuxiliary` | `true` | helper entries (Recovery, Tools) hidden; press Space to show |
| `PickerVariant` | `chris1111\Flavours-IOSDark` | theme used |
| `PickerAttributes` | `145` | `1` volume icon + `16` pointer + `128` **flavour icon** |

`145` matters: bit `0x80` (`OC_ATTR_USE_FLAVOUR_ICON`) makes OpenCanopy pick a per-entry
icon (e.g. `Apple26.icns` for macOS 26) instead of a generic hard-disk icon. The
`Flavours-*` themes from chris1111 are designed for this value.

Files `EFI/OC/.contentFlavour` contains `OpenCore` and `.contentVisibility` contains
`Disabled`; both are created by OpenCanopy and do not affect the picker theme.

## Picker theme

The theme is in `OC/Resources/Image/chris1111/Flavours-IOSDark` (176 icons, 3.6 MB) and is
complete for OpenCanopy: `Left`, `Right`, `Enter`, `Cursor`, `Selected`, `HardDrive`,
`ShutDown`, `Restart`, `Shell`, `Tool`, `Lock`, `Password`, `Apple`, `Windows`,
`BtnFocus`, `Dot`. This theme has no `Background.icns`, so the picker background stays
the default black.

### If the theme reverts to default

Cause seen before on this machine: `config.plist` was rewritten from an old copy (while
changing boot-args), so `PickerVariant` went back to `Auto` and `PickerAttributes` to `17`.
The theme files are not lost. Fix:

```bash
diskutil mount disk0s1
sudo cp "/Volumes/NO NAME/EFI/OC/config.plist" ~/config.plist.bak-$(date +%Y%m%d-%H%M%S)

sudo /usr/libexec/PlistBuddy -c 'Set :Misc:Boot:PickerVariant chris1111\Flavours-IOSDark' \
    "/Volumes/NO NAME/EFI/OC/config.plist"
sudo /usr/libexec/PlistBuddy -c 'Set :Misc:Boot:PickerAttributes 145' \
    "/Volumes/NO NAME/EFI/OC/config.plist"
plutil -lint "/Volumes/NO NAME/EFI/OC/config.plist"
diskutil unmount "/Volumes/NO NAME"
```

or run `Tools/scripts/oc-theme.sh` again (it now also sets `PickerAttributes`). Reboot to
see the result.

## Kexts (26)

| Kext | Version | Bundle ID | Function |
|---|---|---|---|
| Lilu | 1.7.3 | `as.vit9696.Lilu` | base kernel patch for other kexts |
| VirtualSMC | 1.3.9 | `as.vit9696.VirtualSMC` | SMC emulation |
| SMCProcessor | 1.3.9 | `as.vit9696.SMCProcessor` | CPU sensors (temp, voltage) |
| SMCSuperIO | 1.3.9 | `ru.joedm.SMCSuperIO` | Super I/O sensors |
| SMCBatteryManager | 1.3.9 | `ru.usrsse2.SMCBatteryManager` | battery and adapter |
| SMCLightSensor | 1.3.9 | `ru.usrsse2.SMCLightSensor` | light sensor (SSDT-ALS0) |
| **SMCNvidiaGPU** | 2.1 | `org.nullmoth.SMCNvidiaGPU` | NVIDIA GPU sensor (repo `SMCNvidiaGPU/`) |
| **MSIFanSMC** | 1.0.0 | `org.hackintosh.MSIFanSMC` | fan from MSI EC (repo `MSI-EC-Fan/`) |
| **IntelHybridCores** | 0.7.0 | `io.github.rodgod-rr.IntelHybridCores` | P/E-core, HWP, profiles, telemetry (repo `IntelHybridCores/`) |
| **TGLDmic** | 0.9.0 | `com.labrouss.TGLDmic` | internal mic via DSP (repo `IntelSST-DMIC/`) |
| NMHDA | 1.0.0 | `com.nullmoth.NMHDA` | HDAUniversal: speaker, jack, HDMI codec (AppleALC not used) |
| AMFIPass | 1.4.1 | `com.dhinakg.AMFIPass` | allow kexts that need loose AMFI |
| RestrictEvents | 1.1.7 | `as.vit9696.RestrictEvents` | hide messages/CPU name (with `revpatch=sbvmm`) |
| CpuTopologyRebuild | 2.0.2 | `org.b00t0x.CpuTopologyRebuild` | rebuild CPU topology for the kernel |
| WhateverXe | 0.8.2 | `org.b00t0x.WhateverXe` | Intel Xe iGPU companion |
| VoodooPS2Controller | 2.3.8 | `as.acidanthera.voodoo.driver.PS2Controller` | PS/2 keyboard and touchpad |
| VoodooI2C | 2.9.1 | `com.alexandred.VoodooI2C` | I2C bus (touchpad) |
| VoodooI2CHID | 1 | `com.alexandred.VoodooI2CHID` | HID devices on I2C |
| BrightnessKeys | 1.0.4 | `as.acidanthera.BrightnessKeys` | brightness keys |
| ECEnabler | 1.0.6 | `com.1Revenger1.ECEnabler` | read EC fields wider than 8 bit |
| IntelBluetoothFirmware | 2.5.0 | `com.zxystd.IntelBluetoothFirmware` | Intel Bluetooth firmware |
| BlueToolFixup | 2.7.3 | `as.acidanthera.BlueToolFixup` | BT firmware upload fix on new macOS |
| BTLEAdvFixup | 0.9.4 | `org.forbiddenitlwm.BTLEAdvFixup` | BLE advertising fix |
| ForbiddenItlwm | 0.6.0 | `org.forbiddenitlwm.ForbiddenItlwm` | Intel Wi-Fi (itlwm 2.4.1_forbidden) |
| NVMeFix | 1.1.4 | `org.acidanthera.NVMeFix` | NVMe power management |
| RealtekRTL8111 | 2.4.2 | `com.insanelymac.RealtekRTL8111` | Ethernet |

Order in `Kernel > Add` matters for pairs: Lilu → VirtualSMC → SMC plugins,
VoodooI2C → VoodooI2CHID, IntelBluetoothFirmware → BlueToolFixup → BTLEAdvFixup,
and TGLDmic after the audio driver.

## ACPI (11 SSDT)

| File | Content |
|---|---|
| `SSDT-PLUG-ALT.aml` | `plugin-type=1` for CPU power management (XCPM) |
| `SSDT-PNLF.aml` | panel backlight (`PNLF`) for AppleBacklight |
| `SSDT-GPI0.aml` | GPIO for I2C touchpad |
| `SSDT-XOSI.aml` | extra `_OSI` so ACPI Windows paths stay active |
| `SSDT-RTCAWAC.aml` | RTC vs AWAC (clock keeps running after sleep) |
| `SSDT-USBX.aml` | USB power table (charging port) |
| `SSDT-XHUB.aml` | extra USB ports on the hub |
| `SSDT-MCHC.aml` | MCHC device (memory controller) |
| `SSDT-SBUS.aml` | SMBus |
| `SSDT-ALS0.aml` | ambient light sensor |
| `SSDT-MSI-FAN.aml` | read-only EC method for MSI fan (repo `MSI-EC-Fan/`) |

## UEFI drivers

| Driver | Function |
|---|---|
| `OpenRuntime.efi` | OpenCore runtime services (required) |
| `OpenCanopy.efi` | graphical picker |
| `ResetNvramEntry.efi` | "Reset NVRAM" entry in the picker |
| `apfs_aligned.efi` | APFS driver with special alignment (used for the macOS partition on this machine) |

`OC/Tools/` contains `NullMothSafe.efi`, a UEFI utility from the NullMoth NVIDIA driver
package (used to recover GPU state when the driver misbehaves).

## config.plist: things to know

- `PlatformInfo > Generic > SystemProductName` = `MacBookPro16,2`;
  `SecureBootModel` = `Disabled`.
- `NVRAM > csr-active-config` = `0x0A43` (SIP partly disabled, needed for the NVIDIA patch).
- `Kernel > Quirks` uses the set for Raptor Lake + IOHID patch (see
  `Tools/scripts/verify-iohid-patch.sh`).
- `Misc > Security > DmgLoading`, `Vault`, and `ScanPolicy` are left at defaults.
- `config.plist.before-1401-20261117-123854` and `oldConfig.plist` are copied from the ESP
  as a record of old changes; do not use them unless comparing.

## Install / restore

Install (careful: overwrites the whole EFI on the ESP):

```bash
diskutil mount disk0s1
sudo rsync -a --delete "/Users/adjira/Documents/Project Hackintosh/EFI/" "/Volumes/NO NAME/EFI/"
diskutil unmount "/Volumes/NO NAME"
```

Restore from a backup:

```bash
sudo rsync -a --delete "$HOME/Documents/EFI-backup-YYYYMMDD-HHMMSS/" "/Volumes/NO NAME/EFI/"
```

Always keep an `EFI-backup-*` before overwriting, and keep an emergency USB boot with the
same OpenCore.

## Data safety

`config.plist` holds **SystemSerialNumber, MLB, SystemUUID**. Do not upload this folder to a
public repo as-is. For publication, replace all three with empty/placeholder values, and
consider removing `Microsoft/` (32 MB, not needed by other readers).
