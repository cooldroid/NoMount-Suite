**v1.3.221 — engine v36 · 1.36.12 ([engine]: rebuilt kernel or the 01_ zip)**

- [engine] O_DIRECT and direct reads as stock (6.0+, OPlus overlays, past EOF, 6.18 erofs)
- [engine] taken-over dirs stat as fast as stock; injected files answer ioctls as stock
- [LKM] guards hold under thread floods; hidden names fail like absent ones on create, rename, unlink, connect
- [LKM] mountinfo, mincore, map_files, pagemap hides hold; TracerPid 0 for hidden apps
- [Suite] recorded binds taken over before zygote, dropped on park
- [Suite] check: no false ghost "verified"; busybox timeout and absorbed tmpfs hide fixed
- [WebUI] Simplified Chinese

> `00_NoMount-Module` for a kernel with NoMount built in, `01_NoMount-Module-LKM` for one without.

```
3dcb19ea972d749d52ac591bd410620953be92c3da179627fc542218153837e0  00_NoMount-Module-v1.3.221.zip
a020ec608816bc3999828d41f75e4bce84051c0cf96e34e77c686a7c6add1bcd  01_NoMount-Module-LKM-v1.3.221.zip
```
