# Relocatable emuMMC KIPM patch

Hekate FS Overlay prepends an overlay image before the existing FS process.
When emuMMC is enabled, that also moves the injected emuMMC image away from
the beginning of the process RX mapping. The accompanying patch makes emuMMC
derive its runtime base from its own `_start` symbol so it remains valid after
that relocation.

The patch also replaces the legacy Python 2.7 conversion step with a validated
Python 3 converter and adds a reproducible `kipm` build target.

## Upstream base

- Project: [m4xw/emummc](https://github.com/m4xw/emummc)
- Branch: `develop`
- Bundled source revision: `4852243f8a9f4c90d0a06b01a2be5606c79b4a60`

The bundled `bootloader/sys/emummc.kipm` corresponds to this emuMMC revision
with the relocation patch and includes the 23.6.0 FS tables. Its SHA-256
is `2b4a29a0c55705367924de9b35cd81027556ab7301c7a3807e341d8c956907ac`.
The KIPM requires hardware testing before release.

The upstream 23.6.0 FAT-only table assigns `0x1B5840` to both GC and NAND
accessors. This build retains the upstream table unchanged; FAT-only emuMMC
requires further verification before use. The exFAT table uses separate offsets.

The patch changes only these emuMMC files:

```text
Makefile
build.sh
source/main.c
tools/kip1converter.py
```

## Apply and build

The clone does not update itself: fetch `develop` before every build.
The following builds the fetched commit in a separate directory without
changing the clone or silently falling back to an older revision. Set
`EMUMMC_REPO` and `PATCH` to the absolute paths of the clone and this patch:

```sh
set -euo pipefail
git -C "$EMUMMC_REPO" fetch origin develop
commit="$(git -C "$EMUMMC_REPO" rev-parse --verify 'FETCH_HEAD^{commit}')"
printf 'Building emuMMC commit %s\n' "$commit"
build_dir="$(mktemp -d)"
git -C "$EMUMMC_REPO" archive "$commit" | tar -xf - -C "$build_dir"
git -C "$build_dir" apply --ignore-space-change --check -p2 "$PATCH"
git -C "$build_dir" apply --ignore-space-change -p2 "$PATCH"
make -C "$build_dir" -j4 kipm
printf 'Built KIPM: %s/emummc.kipm\n' "$build_dir"
```

If the patch no longer applies to a newer upstream revision, the build stops;
review and update the patch rather than omitting relocation. The temporary
directory remains available for inspection and manual cleanup.

Requirements are devkitPro with devkitA64 and libnx, `hactool`, GNU Make, and
Python 3. The build produces `emummc.kipm` in the temporary build directory.

Install the resulting file at:

```text
bootloader/sys/emummc.kipm
```

This KIPM is required by the current `fsoverlay=` implementation even for
sysMMC boots because its FS-compatible kernel capabilities are copied into the
merged KIP. It is an injection blob consumed by Hekate and must not be loaded
with the `kip1=` configuration key.

## License

The patched emuMMC source remains under its upstream GNU GPL version 2 license.
Upstream copyright and attribution notices are retained by the patch.
