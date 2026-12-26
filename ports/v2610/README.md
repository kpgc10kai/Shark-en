# vivo X500 Pro Max (V2610 / PD2602F) 6.18.21 CVE-2026-99491 chain

This port adds the PR #157-style wacom UHID CVE-2026-99491 chain for the
vivo X500 Pro Max (V2610, PD2602F / PD2608F) on OriginOS 7 / Android 17,
as `exploit/src/V2610_99491_plant.c` with Rust feature `v2610`.

No `.so`, `.ko`, kernel image, or manager module payload is bundled. The
plant extracts the selected manager's stock LKM from its installed APK
(Android 17 / 6.18 KMI assets) and resolves its undefined imports from
`/proc/kallsyms` after `kptr_restrict` is cleared. A future manager-module
handling PR can replace or extend this path.

## Target

- Device: vivo X500 Pro Max (V2610, PD2602F / PD2608F, `vext_k6995v1_64`)
- OTA: `PD2602F_EX_A_17.0.23.9.W30.V000L1`
  (`post-build-incremental=261203001355`, security patch 2026-11-01)
- Kernel release:
  `6.18.21-android17-5-gca332eba048a-ab16918267-4k`
- Kernel build:
  `#1 SMP PREEMPT Thu Nov 12 23:32:51 UTC 2026`
- KMI: `android17-6.18`

## Kernel image extraction

Source package:
`PD2602F_EX-update-full_17.0.23.9.W30.V000L1.zip` (full OTA, `payload.bin`).

- `boot` partition: 67,108,864 bytes
- boot image SHA-256:
  `be7b40f8193421cccd66df49a1693b0ed1d822e759bc40e0dbc608cb10f9d5cf`
- boot v4 header, `kernel_size=43,207,168`, `ramdisk_size=0`; kernel Image
  starts at `boot.img[0x1000:]`
- kernel Image SHA-256:
  `fc24d1dcafc125a8876d9a01b6defc1114d173ec07c57e765e2861ce5ea60e99`
- banner matches the release above

`vmlinux-to-elf` recovered 144,238 kallsyms symbols with link base
`0xffffffc080000000`.

## Per-build constants in `V2610_99491_plant.c`

| Symbol / field | Value |
| --- | --- |
| `uhid_device_add_worker` (`add_worker`) | `0xffffffc080f811ec` |
| `load_module` | `0xffffffc080566c6c` |
| `__arm64_sys_finit_module` | `0xffffffc080565d04` |
| `__arm64_sys_init_module` | `0xffffffc0805659f0` |
| `sysctl_bootid` | `0xffffffc0829adcb0` |
| `kptr_restrict` | `0xffffffc0826fd9c0` |
| `selinux_state` | `0xffffffc08299a630` |
| `kprobe_table` | `0xffffffc082971e00` |
| `modules` | `0xffffffc082798638` |
| `module_notify_list` | `0xffffffc082798648` |
| `__tracepoint_sys_enter + 0x38` | `0xffffffc0828a6290` |
| `__tracepoint_sys_exit + 0x38` | `0xffffffc0828a62d8` |
| `__tracepoint_module_load + 0x38` | `0xffffffc0828ab7c8` |
| `aggr_pre_handler` | `0xffffffc0805b055c` |

Layout adaptations from the 6.12 X300 Pro build:

- `input_dev.num_vals/max_vals/vals` are `0x5e8/0x5ec/0x5f0` (verified in
  the kernel BTF; `cred` is 184 bytes and `input_dev` 1600 bytes).
- The serial-read KASLR leak uses array indices `2286`/`2287`
  (`uhid_device.worker.func` at `9200 + 0x18`, serial read base `80`).
- `struct module` text base/size are read from `mod + 0x180` /
  `mod + 0x18c` (`module_memory` layout in 6.18).
- The vendor guard wipe clears the notifier head directly, wipes vendor
  kprobe handlers including aggregated child probes, and clears the
  `module_load` tracepoint slot.
- The kread kprobe targets `getname_flags`: on 6.18.21 `openat` is inlined in
  `__arm64_sys_openat` and no longer calls `do_sys_openat2`.

## Integration

- New kernel release is mapped in `MainActivity` to
  `ExploitKind.CVE99491_X500PROMAX`, runner `libv2610.so`, with a warning
  card and all stock managers selectable. If no packaged runner is present,
  the app falls back to `/data/local/tmp/libv2610.so`, so a locally built
  runner works through the wired-ADB Shizuku-compatible ShellServer
  (`tools/wired-adb.sh`).
- `exploit/rust-kplant` feature `v2610` -> `libv2610.so`; its staging only
  creates a fresh `/data/local/tmp/v2610-<pid>/` directory and an empty
  symbol table so the plant uses the `/proc/kallsyms` fallback.
- The parent grants CAP_DAC_OVERRIDE, CAP_DAC_READ_SEARCH, CAP_FOWNER,
  CAP_SYS_MODULE, CAP_SYS_CHROOT, CAP_MAC_ADMIN, CAP_SYSLOG and
  CAP_WAKE_ALARM while leaving uid/fsuid 2000, so the vendor `sys_exit`
  guard does not kill the agent. The agent then zeroes and verifies the
  `sys_enter`/`sys_exit` tracepoint handler slots, takes fsuid/uid 0, and
  continues with the gate wipe and module load.
- Each write holds the touch evdev fd open, waits for InputReader to drop
  its fd, then closes the held fd to free the touch `input_dev` on the
  pinned CPU. It sprays fake descriptors on that CPU and fires the pad
  report only after the `input_dev_release` kfree trace confirms the free
  happened in that task. A missed reclaim retries before reporting instead
  of leaving the stale pad pointer to reach a foreign kmalloc-2k object.
- Build with:
  `CARGO_TARGET_DIR=target/v2610 cargo build --release --target aarch64-linux-android --no-default-features --features v2610`

## Status

Verified on-device on V2610 (PD2602F) build `17.0.23.9.W30` with FinaSU
2.1.1: the direct runner and the app auto-root flow over the wired-ADB
ShellServer both load `kernelsu`, reach uid 0, and open the manager. In the
final app run root landed about 6 seconds after auto-root started and the
full module setup/manager handoff finished in about 10.5 seconds. No
`.so`, `.ko`, kernel image, or manager payload is bundled.
