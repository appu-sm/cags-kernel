# CAGS Kernel - Poco X5 Pro 5G (redwood, SM7325)

Linux 5.4.304 (openELA) based on the Atom-X [Scarlet](https://github.com/Atom-X-Devs/scarlet_xiaomi_sm7325)
kernel for the Xiaomi Poco X5 Pro 5G (`redwood`), with Droidspaces and KernelSU enabled.

- Author: S.M.Aravinth
- Toolchain: clang/LLVM (built and tested with Ubuntu clang 18.1.3 + ld.lld)
- Monolithic kernel: `CONFIG_MODULES` is off

## What was changed

All changes are on top of the upstream Scarlet tree.

### 1. Droidspaces support (`arch/arm64/configs/vendor/xiaomi-qgki_defconfig`)

Options come from the [Droidspaces kernel configuration docs](https://www.droidspaces.org/docs/kernel-configuration.html)
(non-GKI list, plus the optional UFW/Fail2Ban set). Added or changed:

| Area | Options |
| --- | --- |
| IPC / namespaces | `SYSVIPC`, `POSIX_MQUEUE`, `USER_NS` (`PID_NS`, `IPC_NS`, `UTS_NS` are now on by default) |
| Cgroups | `CGROUP_DEVICE`, `CGROUP_PIDS`, `CFS_BANDWIDTH`, `CGROUP_NET_PRIO` |
| Devices / fs | `DEVTMPFS`, `TMPFS_POSIX_ACL` (selects `TMPFS_XATTR`), `FW_LOADER_COMPRESS` |
| Networking | `VETH`, `MACVLAN`, `BRIDGE_NETFILTER`, `NF_TABLES`, `IP6_NF_NAT`, `IP6_NF_TARGET_MASQUERADE`, `NETFILTER_XT_MATCH_ADDRTYPE` |
| Firewall (optional set) | `IP_SET`, `IP_SET_HASH_IP`, `IP_SET_HASH_NET`, `NETFILTER_XT_SET`, `NETFILTER_XT_TARGET_LOG`, `NETFILTER_XT_MATCH_RECENT` |

Notes:

- `CONFIG_MEMCG` (and `MEMCG_SWAP`) is intentionally **off**. `ANDROID_SIMPLE_LMK` depends on `!MEMCG`, so enabling
  MEMCG would silently remove Simple LMK. Droidspaces `--memory` limits are therefore unavailable; everything else works.
- The GKI kABI patches from the Droidspaces docs are not needed: this kernel has no loadable modules and no `ANDROID_KABI_RESERVE`.
- `ANDROID_PARANOID_NETWORK` and the legacy `NF_*_IPV4/IPV6` options do not exist in 5.4, so there was nothing to change.

### 2. `CFS_BANDWIDTH` build fix (`kernel/sched/fair.c`)

`CONFIG_CFS_BANDWIDTH` (needed for `--cpus`) did not compile because the code still used the old array accesses
`tg->cfs_rq[]` and `tg->se[]`. `throttled_lb_pair()` and `throttle_cfs_rq()` now use the per-CPU accessors
`tg_cfs_rq()` and `tg_se()` that the rest of this tree already uses.

### 3. KernelSU (`arch/arm64/configs/vendor/xiaomi-qgki_defconfig`)

The in-tree KernelSU (`drivers/kernelsu`) is disabled by default. Enabled with:

```
CONFIG_KSU=y
CONFIG_KSU_HACK_ARM64_BRANCH_LINK=y
```

`CONFIG_SECCOMP` is selected by `KSU`. Use the official KernelSU Manager (`me.weishu.kernelsu`, v3.x) on the phone;
this tree only accepts that package and signature.

## Build

### Requirements (Ubuntu 24.04 tested)

```bash
sudo apt install clang lld llvm make bc bison flex libelf-dev libssl-dev \
     python3 zip cpio xz-utils zstd git ccache openjdk-17-jre-headless
```

About 1 GB of disk for the build output and 16 GB of RAM are recommended. `openjdk` is only needed to sign the flashable zip.
No aarch64 GCC is required.

### Clone

```bash
git clone --depth=1 https://github.com/appu-sm/scarlet_xiaomi_sm7325.git
cd scarlet_xiaomi_sm7325
```

### Configure and compile

```bash
export ARGS="O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 \
             CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabi-"

make $ARGS vendor/xiaomi-qgki_defconfig
./scripts/kconfig/merge_config.sh -m -O out out/.config arch/arm64/configs/vendor/redwood.config
make $ARGS olddefconfig

make -j$(nproc) $ARGS 2>&1 | tee build.log
```

- `vendor/xiaomi-qgki_defconfig` is the base config (includes the Droidspaces and KernelSU options).
- `vendor/redwood.config` is the device fragment (`CONFIG_MACH_XIAOMI_REDWOOD=y`).
- `xiaomi_stock_defconfig` is not used for building; it only provides the `/proc/config.gz` content.
- A full build takes about 50 minutes on 14 cores; rebuilds after small changes take a few minutes.

Outputs:

```
out/arch/arm64/boot/Image
out/arch/arm64/boot/dts/vendor/qcom/yupik.dtb      (flashed as "dtb")
out/arch/arm64/boot/dts/vendor/qcom/dtbo.img
```

Verify the options landed in the final config:

```bash
grep -E "^CONFIG_(KSU|KSU_HACK_ARM64_BRANCH_LINK|SYSVIPC|PID_NS|IPC_NS|USER_NS|CGROUP_PIDS|CFS_BANDWIDTH|DEVTMPFS|MACH_XIAOMI_REDWOOD)=" out/.config
strings out/arch/arm64/boot/Image | grep -x /data/adb/ksud
```

### Changing options

```bash
make $ARGS vendor/xiaomi-qgki_defconfig
./scripts/config --file out/.config -e SOME_OPTION      # or: make $ARGS menuconfig
make $ARGS olddefconfig
make $ARGS savedefconfig
cp out/defconfig arch/arm64/configs/vendor/xiaomi-qgki_defconfig
```

Run `savedefconfig` on a config **without** `redwood.config` merged, otherwise the redwood options are copied into the base defconfig.

## Flashable zip (AnyKernel3)

Uses the [Atom-X AnyKernel3](https://github.com/Atom-X-Devs/AnyKernel3) template, which supports redwood.

```bash
git clone --depth=1 https://github.com/Atom-X-Devs/AnyKernel3.git anykernel3
cd anykernel3

B=/path/to/scarlet_xiaomi_sm7325/out/arch/arm64/boot
cp $B/Image Image
cp $B/dts/vendor/qcom/yupik.dtb dtb
cp $B/dts/vendor/qcom/dtbo.img dtbo.img
```

One-time edits in the AnyKernel3 tree:

- `anykernel.sh`: `kernel.string=CAGS Kernel`, `device.name1=redwood`, `device.name2=redwoodin` (remove `lisa`),
  and an empty `supported.versions=` so there is no Android version check (the phone runs Android 17).
- `banner`: CAGS Kernel art and `by S.M.Aravinth`.
- `META-INF/com/google/android/update-binary`: credit line changed to `CAGS Kernel by S.M.Aravinth`.

Build and sign the zip (requires `java`):

```bash
rm -f *.zip
make zip NAME=CAGS-Kernel CODENAME=redwood VERSION=-droidspaces-ksu
# -> CAGS-Kernel-redwood-droidspaces-ksu-<HHMM>-signed.zip
```

The zip flashes `boot` (Image) and `vendor_boot` (dtb).

## Build and release with GitHub Actions

`.github/workflows/build-kernel.yml` builds the kernel and the signed flashable zip on demand (manual trigger only).

1. Push the repo, then open **Actions → Build CAGS Kernel → Run workflow**.
2. Leave **release_tag** empty to get the zip as a workflow artifact (`CAGS-Kernel-redwood`), or enter a tag such as `v8.0`
   to also create (or update) a GitHub release with the zip attached.

Notes:

- A cold build takes about 3 hours on a 4-core runner. The ccache is saved after each run, so later runs are much faster.
- The workflow fails if KernelSU, the Droidspaces options or `MACH_XIAOMI_REDWOOD` are missing from the final config.
- The AnyKernel3 template is pinned to a commit (`AK3_REF` in the workflow). The CAGS banner lives in `.github/anykernel3/banner`;
  the name, author and device-check edits are applied by the packaging step.
- Creating a release needs `contents: write`, which the workflow requests. An organization policy that restricts
  workflow permissions can block it.

## Flash and verify

1. Back up `boot` and `vendor_boot`.
2. Flash the signed zip from a custom recovery or a kernel flasher app, then reboot.
3. Install the official KernelSU Manager and check that it reports KernelSU as working.
4. In the Droidspaces app run Settings, Requirements, Check Requirements.
5. If the device bootloops, restore the backups: `fastboot flash boot boot.img` and `fastboot flash vendor_boot vendor_boot.img`.

## Troubleshooting

- `Unsupported Android version` while flashing: `supported.versions` in `anykernel.sh` does not include your Android version; leave it empty.
- `No KernelSU support detected in kernel`: the Image was built without `CONFIG_KSU=y`.
- Root not working: `adb shell dmesg | grep -i kernelsu`.
- A different clang: put its `bin` directory first in `PATH` before running `make`.

## Credits

- [Atom-X-Devs/scarlet_xiaomi_sm7325](https://github.com/Atom-X-Devs/scarlet_xiaomi_sm7325): base kernel
- [Droidspaces](https://www.droidspaces.org): kernel configuration reference
- [KernelSU](https://github.com/tiann/KernelSU) and the in-tree XXKSU fork
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3) by osm0sis, via the Atom-X template
