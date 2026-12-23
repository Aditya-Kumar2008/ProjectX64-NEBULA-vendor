# ProjectX64 NEBULA â€” Vendor (ruan / dizi)

Full `vendor_a` partition trees for **ProjectX64 NEBULA** (formerly StockX64 NEBULA / Project Stock64Bit) â€” pure 64-bit HyperOS 3 (Android 16).

## Branches

| Branch | Device | Base ROM | Files | Vendor image | Vendor image SHA256 |
|---|---|---|---|---|---|
| `ruan` | POCO Pad 5G / Redmi Pad Pro 5G (ruan) | OS3.0.306.0.WFSINXM | 2,682 | 594,432,000 B (EROFS raw) | `f7b81c439a76aa2bd131be85edc1a140d634e8f50508289f827ae4d37b82a71c` |
| `dizi` | Redmi Pad Pro 5G (dizi) | OS3.0.304.0.WNSINXM | 2,571 | 560,508,928 B (EROFS raw) | `a84f7691e3958dfd96631d504a46c128c2a474edcee1817c9fcc294fc3bd3352` |

Each device branch is a full, unmodified-layout `vendor_a` tree at the repository root (`app/ bin/ etc/ firmware/ lib64/ odm/ overlay/ rfs/ ...`) including symlinks and executable bits.

## What is included (pure-64 fixes)

- 64-bit `android.hardware.media.omx@1.0-service` stub (IOmx / IOmxStore)
- 64-bit `android.hardware.cas@1.2-service` (IMediaCasService 1.0/1.1/1.2)
- 64-bit `dolbycodec2` stub (IComponentStore/dolby) + `vendor.dolby.media.c2`
- Stock Adreno GPU libraries (wallpaper / Personalisation fix): `lib64/egl/libGLESv2_adreno.so`, `lib64/libllvm-qgl.so`, `lib64/hw/vulkan.adreno.so`, `lib64/libadreno_app_profiles.so`
- 48 arm64 JNI symlinks restored, vendor `abilist32` removed, `ro.zygote=zygote64`
- Fixed ownership + SELinux labels


## Clean pure-64 tree note

Unused empty stock placeholder directories under `lib/` (`mediacas`, `vndk`, `egl`, `hw`, `soundfx`, `mediadrm`, `camera/components`) are removed from the `ruan`/`dizi` branches. `lib/rfsa/adsp/` (Hexagon DSP skels/models) and `lib/camera/` (camera tuning .bin data) are kept — required for camera/audio/NPU and not ARM userspace code. All Android ARM libraries remain only in `lib64/`. Rebuilding `vendor.img` from the cleaned tree is functionally identical to the released image (sha256 may differ due to the removed empty dirs).

## Metadata

Git does not store extended attributes or ownership. `metadata/ruan_xattrs.tsv` and `metadata/dizi_xattrs.tsv` (on `main`) list type, mode, uid, gid, `security.selinux` label, path and link target for every entry.

Empty directories contain a `.gitkeep` placeholder (ignored by Android builds).

## Rebuilding the vendor image

```
mkfs.erofs -zlz4hc,level=12 \
  -U <UUID> -T 1230768000 --all-time vendor.img <tree>
```
- ruan UUID: `054eb7d3-cbe3-55f3-9818-490a95402937`
- dizi UUID: `9d3b8836-d31b-5676-9d28-feb7dec47a5d`

Apply the ownership / SELinux labels from `metadata/<dev>_xattrs.tsv` before packing.

## Flashing

```
adb reboot fastboot
fastboot flash vendor vendor.img
fastboot reboot
```

Requires an existing ProjectX64 NEBULA super and unlocked bootloader.

## Copyright

Copyright (c) 2026 Aditya (NotYoursAditya) â€” ProjectX64 NEBULA (Project Stock64Bit). All rights reserved.
Closed-source / proprietary release: do not repack, modify or redistribute without permission.
