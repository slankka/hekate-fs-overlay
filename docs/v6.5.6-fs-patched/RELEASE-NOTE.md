# hekate-fs-overlay v6.5.6-fs-patched

> **Test candidate / 测试候选版:** HOS 23.6.0 changes, including the bundled
> FS Overlay and emuMMC KIPM, have not been verified on hardware.

An unofficial [CTCaer/hekate](https://github.com/CTCaer/hekate) fork with
`fsoverlay=` support. This release reports hekate **6.5.6** and Nyx **1.9.5**.
The version number is a fork version bump, not a rebase to an upstream 6.5.6
release; the unmodified components in the full package are from hekate 6.5.5.

这是带 `fsoverlay=` 功能的非官方 hekate fork。版本号为 **6.5.6**，Nyx
为 **1.9.5**；本次并非基于上游 6.5.6 重新合并，完整包中未修改的组件来自
上游 6.5.5。

## Changes / 更新

- Add 23.6.0 FAT-only and exFAT-capable FS identification and `nogc` entries.
  These entries are experimental and have not been hardware tested.
- Bundle a relocatable emuMMC KIPM corresponding to upstream
  [m4xw/emummc](https://github.com/m4xw/emummc) revision `4852243f`, with
  23.6.0 offset tables and the fork's relocation patch.
- Bundle the experimental nx-fs-utf8 23.6.0 Overlay candidate. Its 23.6.0
  profile targets the **exFAT-capable FS driver** and has not been tested on
  hardware; it does not match the FAT-only FS driver. This candidate was built
  from local, uncommitted nx-fs-utf8 changes, not an official release.

- 新增 23.6.0 FAT-only 和 exFAT-capable FS 识别及 `nogc` 条目，尚未实机验证。
- 附带基于独立 emuMMC 上游、含 23.6.0 偏移表的可重定位 KIPM。
- 附带实验性 23.6.0 Overlay：固件需安装 **FAT32+exFAT 驱动**；不适配
  FAT-only 驱动。这里指固件驱动类型，**不是 SD 卡格式**：安装了
  exFAT-capable 驱动的设备仍可使用 FAT32 格式 SD 卡。该候选版基于本地尚未
  提交的 nx-fs-utf8 源码，并非正式发行版。

### Important limitations / 重要限制

- The upstream 23.6.0 FAT-only emuMMC table assigns `0x1B5840` to both GC
  and NAND accessors. It is included unchanged and requires further verification;
  do not rely on FAT-only emuMMC for 23.6.0.
- The candidate Overlay and KIPM have **not** passed a 23.6.0 hardware boot or
  filesystem regression test. Back up your SD card and emuMMC before testing.
- The 8 GB payload is only for consoles physically upgraded to 8 GB RAM; do not
  use it on a standard 4 GB console.

23.6.0 FAT-only emuMMC 的上游偏移表中 GC/NAND 地址重复，尚待验证；
请勿依赖该组合。8 GB payload 仅用于实际改装了 8 GB 内存的设备。

## Assets / 产物

| File | Contents |
|---|---|
| `hekate-fs-overlay-v6.5.6-fs-patched.zip` | Full SD layout, with upstream 6.5.5 unmodified components |
| `hekate-fs-overlay-v6.5.6-fs-patched-minimal.zip` | Fork payload, relocatable emuMMC KIPM and FS Overlay |
| `hekate-fs-overlay-v6.5.6-fs-patched.bin` | Standard 4 GB payload |
| `hekate-fs-overlay-v6.5.6-fs-patched__ram8GB.bin` | 8 GB RAM payload |
| `SHA256SUMS-v6.5.6-fs-patched.txt` | SHA-256 checksums for the above files |

Both ZIPs install the Overlay as `bootloader/fsoverlays/fs_codecvt_dual_unpacked.kip`
and the relocatable KIPM as `bootloader/sys/emummc.kipm`. The KIPM is required
even for sysMMC when using `fsoverlay=` because it supplies the FS capabilities.

## Installation / 安装

Extract the full package to the SD root, or apply the minimal package to an
existing compatible hekate installation. Preserve your existing configuration.
Example boot entry:

```ini
[CFW - FS UTF-8]
pkg3=atmosphere/package3
fsoverlay=bootloader/fsoverlays/fs_codecvt_dual_unpacked.kip
emummcforce=1
```

For sysMMC use `emummc_force_disable=1` instead of `emummcforce=1`.
`fsoverlay=` cannot be used with `stock=1`. For HOS 23.6.0, use a compatible
CFW `package3` and the matching 23.6.0 KIPM.

Hekate compares payload versions when loading `bootloader/update.bin`: a newer
installed update may be loaded instead, and equal versions do not replace each
other. Update all payload copies, including `payload.bin`,
`bootloader/update.bin`, `atmosphere/reboot_payload.bin`, and any USB injector.

安装前请备份；保留现有配置，并同步更新所有 payload 副本，防止因版本比较
继续加载旧文件或其他 fork。

## SHA-256

```text
595c39c9146370ada2cbf6a19b39e6ae9c80cc510f5cfc2590c776618ac619af  hekate-fs-overlay-v6.5.6-fs-patched.zip
3f8aa968cc55e74488e17bf20728e0de12184fed25fbdd472f4c74bdd11d435b  hekate-fs-overlay-v6.5.6-fs-patched-minimal.zip
b1c29e86e154d0dac1433a14e961ad20482a93074aafe6b3ddbb5c3a420afad7  hekate-fs-overlay-v6.5.6-fs-patched.bin
526fb21e63dc52f308511261cba0560f63ea848757c1d886c254fc6ca5bb5532  hekate-fs-overlay-v6.5.6-fs-patched__ram8GB.bin
```

Bundled KIPM: `2b4a29a0c55705367924de9b35cd81027556ab7301c7a3807e341d8c956907ac`

Bundled Overlay: `06e2c04fb57db0a9faafdfc1a2b50c5fd157619586f6618fd768f0df3a936d72`

## Verification / 验证

The packages were checked against their inputs and checksum manifest. The two
payloads differ only in the 8 GB RAM flag. These are static checks, not hardware
validation.

The Hekate fork and relocatable emuMMC source patch retain their upstream GPLv2
licenses and attribution.
