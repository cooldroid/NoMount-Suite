**v1.3.220 — engine v36 · 1.36.11 ([engine]: rebuilt kernel or the 01_ zip)**

- [engine] openat2 RESOLVE_CACHED: hidden added names read as missing
- [engine] hidden apps map replaced overlay files (no ENOEXEC)
- [engine] handed fds: stock file only when regular; no shared writable map
- [engine] F_SETFL O_DIRECT as stock below 6.0
- [engine] dir SEEK_END locks: the caller's own size
- [LKM] loads on OPlus GKI kernels whose vendor modules used the per-CPU reserve
- [LKM] open guard on LTO GKI builds; hidden opens fail like absent names
- [LKM] guards hold under load (parked opens, lock waiters)
- [LKM] lock overflow as stock; FIONREAD written once
- [LKM] no uevent names the module
- [LKM] 6.18 module built with the KMI's clang (v1.3.219's could not load on a 6.18 GKI); no 6.18 GKI yet, verified against a source build only
- [LKM] kallsyms precheck works with kptr_restrict set
- [LKM] a pruned module is reported as pruned
- [Suite] check: OxygenOS OPEX overlays read as stock
- [Suite] check: conceal-only ghost lists measured
- [Suite] check: Suite-made folders with no stock sibling measured
- [Suite] ghost: conceal rows apply to app uids only
- [Suite] export works on FUSE /sdcard again
- [Suite] the planner skips the Suite's own module
- [Suite] metamodule warning only when ksud lacks support
- [Suite] guard: late hold follows the foreground; count synced
- [Suite] APK binds kept when the engine predates uid scopes
- [Suite] more app paths redacted in shared exports
- [WebUI] slow or torn rule dump no longer reads "Suite not running"
- [WebUI] copied reports redact /data/app

> `00_NoMount-Module` for a kernel with NoMount built in, `01_NoMount-Module-LKM` for one without.

```
651a929e835f438e01655b5e010261d922e65858189bff812b2af618cddeccb1  00_NoMount-Module-v1.3.220.zip
b8793579c3a5770fd00c71581dddf7924ee97778f9d9d6a6cbb3c61a2c6483f5  01_NoMount-Module-LKM-v1.3.220.zip
```
