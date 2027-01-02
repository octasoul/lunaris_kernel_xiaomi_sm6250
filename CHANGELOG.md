# Changelog & Release Notes — Xiaomi `miatoll` Lunaris Nexus Kernel (`4.14.357-Nexus`)

- **Repository / Branch**: `octasoul/lunaris_kernel_xiaomi_sm6250` (`16.2`)
- **Base Tree**: `nexus` (`d3d6fe9d4332`, Linux `4.14.357`)
- **Supported Devices (`miatoll`)**: `curtana` (`<0x20022 1>`), `excalibur` (`<0x40022 1>`), `gram` (`<0x60022 1>`), `joyeuse` (`<0x50022 1>`)
- **Toolchain & Optimizations**: AOSP `clang-r547379` (`clang 20.0.0`, `LLVM=1 LLVM_IAS=1`), Full LTO (`CONFIG_LTO_CLANG=y`, `# CONFIG_THINLTO is not set`), Clang CFI (`CONFIG_CFI_CLANG=y`), Shadow Call Stack (`CONFIG_SHADOW_CALL_STACK=y`), Cortex-A76 tuning, hot-cold splitting, and MLGO regalloc/inliner (`-mllvm -regalloc-enable-advisor=release`, `-mllvm -enable-ml-inliner=release`).

### Changelog (`nexus` -> `16.2`)

#### Memory Management, ZRAM & MGLRU
- **ZRAM Writeback & Swappiness Tuning** (`a097b3cab867`, `6d211a9ba147`): Enabled `CONFIG_ZRAM_WRITEBACK=y` alongside `CONFIG_ZRAM=y` and raised the `vm.swappiness` sysctl limit up to `200` for optimal ZRAM/MGLRU behavior on 4 GB / 6 GB RAM variants.
- **Multi-Gen LRU (MGLRU) & Memcg**: Enabled `CONFIG_LRU_GEN=y` / `CONFIG_LRU_GEN_ENABLED=y` with `age_lruvec()` `mem_cgroup_protected()` update (`01ca2b47eb91`), enabled `CONFIG_MEMCG=y` + `CONFIG_MEMCG_SWAP=y` + `CONFIG_MEMCG_SWAP_ENABLED=y`, and backported recursive `memory.low` and `memory.min` protection (`ff587ad0f064`, `e5edc9737365`, `1d212a87a8c8`).
- **LMK & Initrd LZ4**: Disabled `CONFIG_ANDROID_SIMPLE_LMK` (`e492231cdc60`) in favor of `CONFIG_PSI=y` + userspace `lmkd` with MGLRU/ZRAM; enabled `CONFIG_RD_LZ4=y` (`18a881c0517c`).

#### Android 16 QPR2 / VINTF Compliance & Hardening
- **QPR2 Runtime & Filesystems** (`e492231cdc60`, `1117ebfc431a`): Enabled `CONFIG_PSI=y`, `CONFIG_HIDRAW=y`, `CONFIG_EROFS_FS_PCPU_KTHREAD=y`, `CONFIG_EROFS_FS_PCPU_KTHREAD_HIPRI=y`, `CONFIG_MODULES=y`, `CONFIG_MODULE_UNLOAD=y`, and `CONFIG_MODVERSIONS=y`.
- **Control-Flow & Kernel Hardening** (`0b36223916a5`, `8bdd747a0f98`, `394564782d8f`, `abf8d74c1748`, `89c87129f116`, `4db87642b0e4`, `7340d21194fc`, `93fa173776e4`): Enabled `CONFIG_CFI_CLANG=y`, `CONFIG_SHADOW_CALL_STACK=y`, `CONFIG_ARM64_SW_TTBR0_PAN=y`, `CONFIG_CC_STACKPROTECTOR_STRONG=y`, `CONFIG_UTS_NS=y`, `CONFIG_AUDIT=y`, `CONFIG_PROFILING=y`, `CONFIG_SCHED_DEBUG=y`, and `CONFIG_DEBUG_LIST=y`.
- **KFENCE** (`9a8ee2bdffb7` + 34 backports): Backported Kernel Electric-Fence memory safety infrastructure (`CONFIG_KFENCE=y`, `CONFIG_KFENCE_SAMPLE_INTERVAL=500`, `CONFIG_KFENCE_NUM_OBJECTS=63`) with SLUB/KASAN hooks.

#### eBPF, BTF & Networking Backports
- **eBPF & BTF Stack** (~429 backports): Backported Linux 5.x–5.10 eBPF verifier, BTF and split module BTF (`7a124e17ab17`, `80d33709588b`), BPF ringbuffer (`b2a1897d185e`), task/inode/socket local storage, `dmabuf` iterator (`fc84d08e38cc`), sleepable LSM hooks, memcg-based BPF memory accounting, XDP helpers, and `BPF_AUDIT_UNLOAD` (`72f907209621`).

#### Toolchain, Kbuild & Compile Fixes
- **Build System & OpenSSL 3** (~166 backports + fixes): Backported Kbuild/Kconfig macro language, `CONFIG_LD_IS_LLD`, `CC_IS_CLANG`/`CLANG_VERSION` detection, `dtc`/`genksyms` build-time parser generation, `techpack/audio` `wcd_cpe` Clang enum cast fix (`1a4e03323c0e`), `arm64/lse` include cleanup (`447895403fa7`), and OpenSSL 3 CMS/PKCS#11 fixes for `sign-file`/`extract-cert` (`c1bb2d92446f`, `d5fae2feabbb`).
- **WALT Tracepoint Fix** (`021b22e23d8c`): Fixed `sched_load_cfs_rq` and `sched_load_se` in `include/trace/events/sched.h` when `CONFIG_FAIR_GROUP_SCHED` is disabled (exposed once `CONFIG_PROFILING`/`CONFIG_KFENCE` enabled `CONFIG_TRACEPOINTS`).
- **Built-in Core Drivers** (`37277cbff44c`): Explicitly pinned `CONFIG_HW_RANDOM=y`, `CONFIG_BACKLIGHT_CLASS_DEVICE=y`, `CONFIG_RMNET_PERF=y`, and `CONFIG_RMNET_SHS=y` in `miatoll_defconfig` so enabling `CONFIG_MODULES=y` does not modularize WLED backlight (`wled_flash_led_prepare` redefinition), hardware RNG, or RmNet drivers.
- **GitHub Actions CI (`.github/workflows/release.yml`)**: Automated Full-LTO (`clang-r547379`) kernel compilation, AnyKernel3 zip packaging (`Image.gz` + `dtb` + `dtbo.img`), checksums, and release notes publishing.

#### Inherited `nexus` Base Highlights
- Includes `CONFIG_LOCALVERSION="-Nexus"`, KernelSU `path_umount` backport (`bc049f6ad8e4`), DDR bus boost on zygote fork (`158949f29020`), `devfreq` boost driver (`970b26d5fd0f`), `CPUSET_ASSIST` (`15e1d19f7520`) & `SCHED_TUNE` assist (`4e7ab23fa1e6`), `IRQ_SBALANCE`, and `libperfmgr` spoofing/logd spam filters (`287a85432aff`, `414308c21317`).

### Flashing Notes
- Flash via recovery or KernelSU/Magisk AnyKernel3 (`Lunaris-Nexus-4.14.357-miatoll-*-AnyKernel3.zip`).
- Packages `Image.gz`, `dtb` (`cust-atoll-ab.dtb`), and `dtbo.img` (overlays for `curtana`, `excalibur`, `gram`, `joyeuse`) with `do.modules=0` (all drivers built into `Image.gz`).
