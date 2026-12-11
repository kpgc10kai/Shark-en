# OP16 (PYB110) gbl-root-hawi BL Unlock Procedure

Status: procedure validated on one unit (2号機).
Target: OnePlus 16 PYB110, ColorOS 17.0.2.301, SM8975, physically locked,
DeepTest not available.
No EDL. Read the whole document before starting.

## 0. Terms and limits

```text
DeviceInfo unlock
  = gbl-root-hawi BL Tools writes is_unlocked / is_unlock_critical
  = the mechanism used here

DeepTest token
  = oplusreserve1 offset 0x45A000, 4 KiB
  = not used by this procedure

Stock ABL / DeepTest fastboot
  = not available while this procedure's hawi chain is installed
```

This procedure does **not**:

```text
- use DeepTest authorization
- write RPMB unlock state
- make stock ABL fastboot reachable
- guarantee data preservation
```

## 1. Prerequisites

```text
- OP16 PYB110, .301, SM8975
- stock OTA .301 images
- stock qmcs / persist backups
- oplusreserve1 backup from this same device
- Shark-en 2.6.0
- KernelSU manager 3.3.1
- gbl-root-hawi module 1.1.7
- USB cable and PC with adb/fastboot
```

## 2. Artifacts used

```text
OTA payload
  Downloads\6ea9429e7ba24119b5e83402c2bf92f6.zip
  extracted2\
    boot.img        EF143C10...
    init_boot.img   47289F1E...
    vendor_boot.img AB2537CB...
    vbmeta.img      9A69512F...
    vbmeta_system.img  D015A756...
    vbmeta_vendor.img  D0D95E26...

Stock non-OTA
  op16-gbl301-test-v2\rollback\
    uefisecapp-301-stock.img C751F54A...
    qmcs-stock.img           0FD4FEE0...
    persist-stock.img        144737AA...

oplusreserve1 approved backup
  op16-dump-20261207-unit2-3B16A400FJ000000\oplusreserve1.img
  24A7E0EF...

hawi
  gbl_root_hawi-official-1.1.7\magisk_module-1.1.7.zip

root
  Shark-en-2.6.0-stable.apk
  KernelSU_v3.3.1_32680-release.apk
```

## 3. Preflight: verify stock firmware

The device must boot stock .301 before installing hawi.

```text
adb shell getprop ro.build.version.incremental
  -> C.545fbdf-2d227cf-2d27968

adb shell getprop ro.soc.model
  -> SM8975

adb shell getprop ro.boot.slot_suffix
  -> _a or _b

adb shell getprop ro.boot.flash.locked
  -> 1
```

Check critical partitions:

```text
uefisecapp_<slot>  C751F54A...  stock
qmcs               0FD4FEE0...  stock
persist            144737AA...  stock baseline
vendor_boot_<slot> AB2537CB...  stock .301 OTA
```

Do not proceed if any of these is a hawi image.

## 4. Phase 1: root

Install both APKs:

```text
adb install -r Shark-en-2.6.0-stable.apk
adb install -r KernelSU_v3.3.1_32680-release.apk
```

On device:

```text
Shark-en
  Root manager: KernelSU
  One-click Root
```

Verify:

```text
adb shell su -c id
  -> uid=0(root) ... context=u:r:ksu:s0
```

Root must be available while the bootloader is locked.

## 5. Phase 2: install hawi module

Copy the module:

```text
adb push magisk_module-1.1.7.zip /sdcard/magisk_module-1.1.7.zip
```

Install on device:

```text
KernelSU
  -> Modules
  -> Install from storage
  -> /sdcard/magisk_module-1.1.7.zip
```

During install:

```text
Language          English
Optional patch    Skip (do not patch vendor_boot)
First install     prepare current-slot entry
```

The module writes:

```text
uefisecapp_<active slot>
qmcs
persist/efisp/
  boot.efi
  BOOTENTRIES
  MENU.ID
  settings.fat
  tools/
```

Check the log:

```text
adb shell su -c cat /data/adb/modules/gbl_root_hawi/tmp/flash.log
```

Expected lines:

```text
UefiSecApp input=stock ...
Hawi loader profile verified ...
Boot files verified; target=_a
status success
```

The WebUI `Current_x -> Target_y` label can be stale. Trust the log and the
actual partition hash.

Verify the active slot was patched:

```text
adb shell su -c \
  'dd if=/dev/block/by-name/uefisecapp_a bs=192512 count=1 2>/dev/null | sha256sum'
```

Expected hawi hash:

```text
B0EB9E9AFE3FF15CF519F14F265B32E0D27062FF33708F195517BF8DD473A33B
```

## 6. Phase 3: boot BDS

The validated sequence was:

```text
1. Tap the circular-arrow soft-reboot button in KernelSU
2. Then do a full reboot
3. Hold Volume Up during the full reboot
```

The KernelSU soft reboot was performed first on the validated unit. A soft
reboot alone does not reload UefiSecApp, so it is not expected to show BDS by
itself. The full reboot is what activates the hawi chain.

Untested variant:

```text
module install -> full reboot directly, without the soft reboot
```

This may work, but it was not the sequence validated here.

If Android boots instead, repeat the full reboot and press Volume Up earlier.
If stock fastboot appears, reboot and try Volume Up again.


## 7. Phase 4: BL Tools unlock

In BDS:

```text
Android Tools
  -> BL Tools
```

Read the top line:

```text
BL Tools  Unlock:off  Crit:off
```

Select:

```text
Unlock Device
```

Confirm with Power.

Expected result:

```text
Done. Reboot for the change to take effect.
```

Then exit in this order:

```text
BL Tools      -> Back
Android Tools -> Back
BDS main menu -> Restart
```

Source confirmation:

```text
BLTools.c:289
  Items[2] = L"Back";

SuperFbEntries.c:747
  SfbAppendBuiltIn (Menu, SfbEntryBack, L"Back");

SuperFbEntries.c:706
  SfbAppendBuiltIn (Menu, SfbEntryRestart, L"Restart");
```

So the observed `Back`, `Back`, `Restart` sequence is expected: BL Tools
returns to Android Tools, Android Tools returns to the BDS main menu, and the
main menu offers Restart.

## 8. Phase 5: verification

At the next boot, enter BDS again with Volume Up:

```text
Android Tools -> BL Tools
```

Expected:

```text
BL Tools  Unlock:on  Crit:on
```

This is the actual DeviceInfo state.

Android properties are **not** a reliable check here:

```text
ro.boot.verifiedbootstate = green
ro.boot.flash.locked       = 1
```

are expected because hawi's boot.efi presents a locked state.

Optional integrity check:

```text
Play Integrity
  MEETS_BASIC_INTEGRITY
  MEETS_DEVICE_INTEGRITY
  MEETS_STRONG_INTEGRITY
```

Observed on the validated unit.

## 9. Data

BL Tools writes DeviceInfo only; it does not perform the stock wipe.

If Android data fails to decrypt:

```text
stock recovery -> format data
```

Do not format before confirming BDS / BL Tools.

## 10. oplusreserve1

The DeepTest / fastboot token block is at:

```text
offset 0x45A000
4 KiB
```

Observed on the validated unit:

```text
approved backup : 313 nonzero bytes
after lock      : 4096 bytes all 0x00
```

So the DeepTest token is erased. This is not required for the DeviceInfo
unlock, but it means stock fastboot authorization is not available.

To restore stock fastboot authorization on the same device:

```text
temp root
dd the approved oplusreserve1 backup back
reboot
```

This is a recovery measure, not part of the unlock procedure.

## 11. Recovery

If the hawi chain fails to boot:

```text
1. Boot stock fastboot if still reachable
2. Flash stock uefisecapp_<slot>, qmcs, persist
3. Reboot
```

If stock fastboot is not reachable:

```text
- use temp root if Android boots
- use Skyward recovery if installed
- no EDL fallback is assumed
```

Never run `fastboot flashing lock` while the hawi chain is installed.

## 12. Known observations

```text
- module 1.1.7 identifies SM8950 / SM8975
- module README recommends an unlocked BL; locked use is not documented upstream
- BL Tools read/write worked on this unit
- hawi boot.efi makes Android report green / locked
- oplusreserve1 token block was zero after lock
- Play Integrity STRONG passed on the validated unit
- no RPMB unlock was performed
```

## 13. Open items

```text
- long-term OTA behavior
- Wallet / NFC field test
- recovery without Skyward
- behavior after restoring the approved oplusreserve1 token
```
