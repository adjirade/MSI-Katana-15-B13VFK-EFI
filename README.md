# EFI — OpenCore untuk MSI Katana 15 B13VFK

Salinan **apa adanya** dari `EFI/` di ESP (`disk0s1`, volume `NO NAME`) per 27 November
2026, setelah picker dikembalikan ke tema yang benar. Isinya ±480 berkas / 78 MB, termasuk
folder `Microsoft/` (boot Windows) yang tidak dipakai OpenCore.

```
EFI/
├── BOOT/
│   └── BOOTx64.efi              OpenCore sebagai boot entry default
├── Microsoft/Boot/              boot manager Windows (dibiarkan apa adanya)
└── OC/
    ├── ACPI/                    11 SSDT
    ├── Drivers/                 OpenCanopy, OpenRuntime, ResetNvramEntry, apfs_aligned
    ├── Kexts/                   26 kext
    ├── Resources/               Audio, Font, Image (Acidanthera + chris1111), Label
    ├── Tools/                   NullMothSafe.efi (utilitas UEFI)
    ├── OpenCore.efi
    └── config.plist
```

## Keadaan `Misc > Boot`

| Kunci | Nilai | Arti |
|---|---|---|
| `PickerMode` | `External` | picker grafis (OpenCanopy), bukan teks |
| `ShowPicker` | `true` | picker tampil saat boot |
| `Timeout` | `5` | 5 detik lalu entri default |
| `HideAuxiliary` | `true` | entri bantu (Recovery, Tools) disembunyikan; tekan Space untuk menampilkan |
| `PickerVariant` | `chris1111\Flavours-IOSDark` | tema yang dipakai |
| `PickerAttributes` | `145` | `1` ikon volume + `16` pointer + `128` **ikon flavour** |

`145` penting: bit `0x80` (`OC_ATTR_USE_FLAVOUR_ICON`) membuat OpenCanopy memilih ikon
per entri (mis. `Apple26.icns` untuk macOS 26) alih-alih satu ikon hard disk generik.
Tema `Flavours-*` dari chris1111 memang dirancang untuk nilai ini.

Berkas `EFI/OC/.contentFlavour` berisi `OpenCore` dan `.contentVisibility` berisi
`Disabled`; keduanya dibuat OpenCanopy dan tidak memengaruhi tema picker.

## Tema picker

Tema ada di `OC/Resources/Image/chris1111/Flavours-IOSDark` (176 ikon, 3,6 MB) dan
lengkap untuk OpenCanopy: `Left`, `Right`, `Enter`, `Cursor`, `Selected`, `HardDrive`,
`ShutDown`, `Restart`, `Shell`, `Tool`, `Lock`, `Password`, `Apple`, `Windows`,
`BtnFocus`, `Dot`. Tema ini tidak membawa `Background.icns`, jadi latar picker tetap
hitam bawaan.

### Kalau tema kembali ke default

Penyebab yang sudah pernah terjadi di mesin ini: `config.plist` ditulis ulang dari
salinan lama (saat mengubah boot-args), sehingga `PickerVariant` kembali ke `Auto` dan
`PickerAttributes` ke `17`. Berkas tema tidak hilang. Perbaikan:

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

atau jalankan ulang `Tools/scripts/oc-theme.sh` (sekarang ikut menyetel
`PickerAttributes`). Reboot untuk melihat hasilnya.

## Kext (26)

| Kext | Versi | Bundle ID | Fungsi |
|---|---|---|---|
| Lilu | 1.7.3 | `as.vit9696.Lilu` | basis patch kernel untuk kext lain |
| VirtualSMC | 1.3.9 | `as.vit9696.VirtualSMC` | emulasi SMC |
| SMCProcessor | 1.3.9 | `as.vit9696.SMCProcessor` | sensor CPU (suhu, voltase) |
| SMCSuperIO | 1.3.9 | `ru.joedm.SMCSuperIO` | sensor Super I/O |
| SMCBatteryManager | 1.3.9 | `ru.usrsse2.SMCBatteryManager` | baterai & adaptor |
| SMCLightSensor | 1.3.9 | `ru.usrsse2.SMCLightSensor` | sensor cahaya (SSDT-ALS0) |
| **SMCNvidiaGPU** | 2.1 | `org.nullmoth.SMCNvidiaGPU` | sensor GPU NVIDIA (repo `SMCNvidiaGPU/`) |
| **MSIFanSMC** | 1.0.0 | `org.hackintosh.MSIFanSMC` | fan dari EC MSI (repo `MSI-EC-Fan/`) |
| **IntelHybridCores** | 0.7.0 | `io.github.rodgod-rr.IntelHybridCores` | P/E-core, HWP, profil, telemetri (repo `IntelHybridCores/`) |
| **TGLDmic** | 0.9.0 | `com.labrouss.TGLDmic` | mikrofon internal via DSP (repo `IntelSST-DMIC/`) |
| NMHDA | 1.0.0 | `com.nullmoth.NMHDA` | HDAUniversal: speaker, jack, HDMI codec (AppleALC tidak dipakai) |
| AMFIPass | 1.4.1 | `com.dhinakg.AMFIPass` | loloskan kext yang butuh AMFI longgar |
| RestrictEvents | 1.1.7 | `as.vit9696.RestrictEvents` | sembunyikan pesan/CPU name (dengan `revpatch=sbvmm`) |
| CpuTopologyRebuild | 2.0.2 | `org.b00t0x.CpuTopologyRebuild` | susun ulang topologi CPU untuk kernel |
| WhateverXe | 0.8.2 | `org.b00t0x.WhateverXe` | pendamping iGPU Intel Xe |
| VoodooPS2Controller | 2.3.8 | `as.acidanthera.voodoo.driver.PS2Controller` | keyboard & touchpad PS/2 |
| VoodooI2C | 2.9.1 | `com.alexandred.VoodooI2C` | bus I2C (touchpad) |
| VoodooI2CHID | 1 | `com.alexandred.VoodooI2CHID` | perangkat HID di I2C |
| BrightnessKeys | 1.0.4 | `as.acidanthera.BrightnessKeys` | tombol kecerahan |
| ECEnabler | 1.0.6 | `com.1Revenger1.ECEnabler` | baca field EC lebih dari 8 bit |
| IntelBluetoothFirmware | 2.5.0 | `com.zxystd.IntelBluetoothFirmware` | firmware Bluetooth Intel |
| BlueToolFixup | 2.7.3 | `as.acidanthera.BlueToolFixup` | perbaikan upload firmware BT di macOS baru |
| BTLEAdvFixup | 0.9.4 | `org.forbiddenitlwm.BTLEAdvFixup` | perbaikan BLE advertising |
| ForbiddenItlwm | 0.6.0 | `org.forbiddenitlwm.ForbiddenItlwm` | Wi-Fi Intel (itlwm 2.4.1_forbidden) |
| NVMeFix | 1.1.4 | `org.acidanthera.NVMeFix` | manajemen daya NVMe |
| RealtekRTL8111 | 2.4.2 | `com.insanelymac.RealtekRTL8111` | Ethernet |

Urutan di `Kernel > Add` penting untuk pasangan: Lilu → VirtualSMC → plugin SMC,
VoodooI2C → VoodooI2CHID, IntelBluetoothFirmware → BlueToolFixup → BTLEAdvFixup,
dan TGLDmic setelah driver audio.

## ACPI (11 SSDT)

| Berkas | Isi |
|---|---|
| `SSDT-PLUG-ALT.aml` | `plugin-type=1` untuk manajemen daya CPU (XCPM) |
| `SSDT-PNLF.aml` | backlight panel (`PNLF`) untuk AppleBacklight |
| `SSDT-GPI0.aml` | GPIO untuk touchpad I2C |
| `SSDT-XOSI.aml` | `_OSI` tambahan supaya jalur Windows di ACPI aktif |
| `SSDT-RTCAWAC.aml` | RTC vs AWAC (jam tetap jalan setelah sleep) |
| `SSDT-USBX.aml` | tabel daya USB (charging port) |
| `SSDT-XHUB.aml` | port USB tambahan pada hub |
| `SSDT-MCHC.aml` | perangkat MCHC (memory controller) |
| `SSDT-SBUS.aml` | SMBus |
| `SSDT-ALS0.aml` | sensor cahaya ambient |
| `SSDT-MSI-FAN.aml` | method EC read-only untuk fan MSI (repo `MSI-EC-Fan/`) |

## Driver UEFI

| Driver | Fungsi |
|---|---|
| `OpenRuntime.efi` | runtime service OpenCore (wajib) |
| `OpenCanopy.efi` | picker grafis |
| `ResetNvramEntry.efi` | entri "Reset NVRAM" di picker |
| `apfs_aligned.efi` | driver APFS dengan alignment khusus (dipakai untuk partisi macOS di mesin ini) |

Di `OC/Tools/` ada `NullMothSafe.efi`, utilitas UEFI dari paket driver NVIDIA
NullMoth (dipakai untuk memulihkan keadaan GPU saat driver bermasalah).

## config.plist: hal yang perlu diketahui

- `PlatformInfo > Generic > SystemProductName` = `MacBookPro16,2`;
  `SecureBootModel` = `Disabled`.
- `NVRAM > csr-active-config` = `0x0A43` (SIP sebagian dimatikan, dibutuhkan patch NVIDIA).
- `Kernel > Quirks` memakai set untuk Raptor Lake + patch IOHID (lihat
  `Tools/scripts/verify-iohid-patch.sh`).
- `Misc > Security > DmgLoading`, `Vault`, dan `ScanPolicy` dibiarkan default.
- `config.plist.before-1401-20261117-123854` dan `oldConfig.plist` ikut tersalin dari
  ESP sebagai jejak perubahan lama; jangan dipakai kecuali untuk membandingkan.

## Memasang / memulihkan

Memasang (hati-hati: menimpa seluruh EFI di ESP):

```bash
diskutil mount disk0s1
sudo rsync -a --delete "/Users/adjira/Documents/Project Hackintosh/EFI/" "/Volumes/NO NAME/EFI/"
diskutil unmount "/Volumes/NO NAME"
```

Memulihkan dari cadangan:

```bash
sudo rsync -a --delete "$HOME/Documents/EFI-backup-YYYYMMDD-HHMMSS/" "/Volumes/NO NAME/EFI/"
```

Selalu simpan `EFI-backup-*` sebelum menimpa, dan siapkan USB boot darurat dengan
OpenCore yang sama.

## Keamanan data

`config.plist` memuat **SystemSerialNumber, MLB, SystemUUID**. Folder ini jangan
diunggah ke repo publik apa adanya. Untuk publikasi, ganti ketiganya dengan nilai
kosong/placeholder, dan pertimbangkan menghapus `Microsoft/` (32 MB, tidak diperlukan
pembaca lain).
