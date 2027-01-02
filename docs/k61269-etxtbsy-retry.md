# K61269: retry transient su ETXTBSY after `ksud install`

Date: 2027-01-03. Status: source and binary fix built; not yet device-tested.

## Trigger

Owner-supplied OnePlus 15 logs for the K61269 runner (`KernelSU`,
`ksud 3.3.2 (uapi: 7)`) showed transient messages after
`KSUD_INSTALL_RC=0`:

- 00:41 log: `SU_ID_RC=-1` and `SCREENSHOT_STACK_ABSENT=com.oplus.exsystemservice`,
  each prefixed `Text file busy (os error 26)`; the run still ended
  `exploit exit=0` / `KernelSU module loaded`, but the final uid/SELinux
  state could not be confirmed.
- 00:44 log: the same error appeared only for
  `ANTIROOT_STATE=Text file busy (os error 26)` immediately after
  `ANTIROOT_STOP_RC=0`; the later `uid=0(root)`, `u:r:ksu:s0`, `Enforcing`,
  `kernelsu ... Live` and `SU_ID_RC=0` checks all succeeded.

## Cause

In `exploit/rust-kplant-legacy/src/main.rs`, `su_cmd()` returns
`(-1, format!("{e}"))` when `Command::new("su").arg("-c").output()` fails.
`finish_cmd()` prints that string verbatim. Thus the Text file busy text is
the spawn error from `execve("su")`, not stdout from `getprop`/`id`.

ETXTBSY means the executable file was open for writing. The runner calls
`wait_su()` before `finish_manager()`, but `finish_manager()` then invokes
`ksud install` and immediately runs su commands. The failure begins exactly
after `KSUD_INSTALL_RC=0`; the most likely writer is KernelSU updating its
su/ksud files. The command never started when execve failed, so retrying it
does not duplicate any side effect.

## Change

`su_cmd()` now, only under `#[cfg(feature = "k61269")]`, retries the su
spawn when `raw_os_error() == Some(26)` (ETXTBSY), up to 50 times at 100 ms
intervals (about 5 seconds total). It logs
`SU_ETXTBSY_RETRY: su executable was being replaced; retrying` once.
Successful execution and all other error conditions behave as before.
After the retry budget, the original `(-1, "<os error>")` result is
returned so existing failure handling still applies.

Other features in this legacy crate are unchanged. No extra device test or
retry of the exploit was attempted for this patch.

## Build reproducibility and pins

- Baseline (unmodified source) rebuilt with Rust 1.100.0 and Android NDK
  27.0.12077973, target `aarch64-linux-android`, feature `k61269`
  (API 31), produced the exact previous checked-in artifact:
  448,336 bytes, SHA-256
  `5283F6964399ADF575F8BD8B655804209800856837A8F3D4C2BF5D5D5488B9D1`.
- Patched rebuild: 448,912 bytes, SHA-256
  `2FCDF6C75BFA3915910FE405E4FE72CA002D6899ADACD2B329266F48C99CF2E3`.
  The binary contains `SU_ETXTBSY_RETRY`.
- Replaced `app/app/src/main/jniLibs/arm64-v8a/libk61269.so` and updated
  the SHA-256 pin in `.github/workflows/runner-build.yml`.

Next validation: the new binary still needs a fresh device run to confirm
the retry removes the post-install Text file busy gap. The 3/3
clean-boot-success requirement for the OnePlus 15 configuration is unchanged
and was not marked complete by this code change.
