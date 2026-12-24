# Meizu 20 Pro (`m2391`) 6.18.39 KernelSU LKM 编译与打包说明

本文档记录为 `baizhi958216` 2026-12-12 编译的第三方 Android 17 ROM（魅族 20 Pro / `m2391`）编译 ABI 100% 匹配的 `kernelsu.ko` 并正确分块打包 `init_boot.img` 的完整流程。

## 1. 目标内核与源码基准

- **ROM 内核版本**：`6.18.39-android17-6-gf521a9080f36`（`#3 SMP PREEMPT Sat Dec 12 19:47:41 CST 2026`）
- **核心符号 CRC 基准**：
  - `module_layout` = `0x94b1d637`
  - `init_task` = `0x7957868a`
  - `kmalloc_caches` = `0x84a9592a`
  - `__kmalloc_cache_noprof` = `0x9f407320`
- **对应内核源码**：`baizhi958216/android_kernel_meizu_m2391`，分支 `oss/lineage-24.0-6.18`
- **精确 Commit SHA**：`a87911bf0f9ce5e20de73d73e7c6e1dc9eee6f50`（2026-12-08，位于 12-18 `PTSHARE` 改动 `struct vm_area_struct` 之前）
- **原版内核配置**：同目录 `m2391_6.18.39_rom.config`（直接从 ROM 的 `boot.img` 内核 `IKCONFIG` 提取）
- **工具链**：AOSP `clang-r596125`（Clang 22.0.2 / LLVM `de03d430485c884861198b25459851f429cbdbad`）

---

## 2. 准备构建环境（Linux / WSL2）

建议在 Linux 原生文件系统（如 `/tmp` 或 `~/`，不要在 `/mnt/d`）下编译。

```bash
mkdir -p ~/m2391_ksu && cd ~/m2391_ksu

# 1. 基础依赖（Ubuntu/Debian，需要 libdw-dev 供 gendwarfksyms 计算 DWARF5 符号 CRC）
sudo apt-get update && sudo apt-get install -y \
  git make bc bison flex m4 perl python3 openssl \
  libssl-dev libelf-dev libdw-dev dwarves xz-utils

# 2. 拉取内核源码并切换到精确提交（或拉取你自己的 Fork 固定分支）
git clone --depth=100 -b oss/lineage-24.0-6.18 \
  https://github.com/baizhi958216/android_kernel_meizu_m2391.git kernel
git -C kernel checkout a87911bf0f9ce5e20de73d73e7c6e1dc9eee6f50

# 3. 拉取完整 KernelSU 源码（需完整历史以计算 KSU_VERSION）
git clone https://github.com/tiann/KernelSU.git KernelSU

# 4. 下载并解压 AOSP clang-r596125
mkdir -p clang-r596125
curl -sSL "https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+archive/refs/heads/main-kernel-2026/clang-r596125.tar.gz" \
  | tar -xz -C clang-r596125
```

---

## 3. 配置内核并生成 `Module.symvers`

### 3.1 关键补丁：关闭 `CC_HAVE_STACKPROTECTOR_SYSREG`
本 ROM 原内核关闭了 `CONFIG_STACKPROTECTOR_PER_TASK`，而较新构建号的 `clang-r596125` 默认探测为开启。必须将其关闭以与原内核保持一致：

```bash
python3 -c '
p = "kernel/arch/arm64/Kconfig"
s = open(p).read()
old = "config CC_HAVE_STACKPROTECTOR_SYSREG\n\tdef_bool $(cc-option,-mstack-protector-guard=sysreg -mstack-protector-guard-reg=tpidrro_el0 -mstack-protector-guard-offset=0)"
new = "config CC_HAVE_STACKPROTECTOR_SYSREG\n\tdef_bool n"
assert old in s
open(p, "w").write(s.replace(old, new, 1))
'
```

### 3.2 准备 `.config`
将归档的 `m2391_6.18.39_rom.config` 放到 `out/.config`，固定 `LOCALVERSION` 并关闭不涉及 C ABI 的 `CONFIG_RUST`（保留 `CONFIG_DEBUG_INFO_BTF=y` 以免丢掉 `CONFIG_SCHED_CLASS_EXT`）：

```bash
mkdir -p out
cp /path/to/m2391_6.18.39_rom.config out/.config
sed -i \
  -e 's/^CONFIG_LOCALVERSION=.*/CONFIG_LOCALVERSION="-android17-6-gf521a9080f36"/' \
  -e 's/^CONFIG_LOCALVERSION_AUTO=y/# CONFIG_LOCALVERSION_AUTO is not set/' \
  -e 's/^CONFIG_RUST=y/# CONFIG_RUST is not set/' \
  out/.config
```

### 3.3 构建内核符号表与 UAPI 头文件
```bash
export PATH="$PWD/clang-r596125/bin:$PATH"

make -C kernel O="$PWD/out" ARCH=arm64 LLVM=1 LOCALVERSION="" \
  -j"$(nproc)" olddefconfig modules_prepare headers_install

# 生成 vmlinux.symvers（若最后一步 pahole 生成 BTF 报 per-CPU limit 可忽略，vmlinux.symvers 已先一步生成）
make -C kernel O="$PWD/out" ARCH=arm64 LLVM=1 LOCALVERSION="" \
  -j"$(nproc)" vmlinux || true

cp out/vmlinux.symvers out/Module.symvers

# 校验核心符号 CRC（必须与第 1 节基准完全一致！）
grep -E $'\t(module_layout|init_task|kmalloc_caches|__kmalloc_cache_noprof)\t' out/Module.symvers
```

---

## 4. 编译新版 `kernelsu.ko`

> 若之前已经生成过 `out/Module.symvers`，以后升级 KernelSU 只需要在 `KernelSU` 目录 `git pull`，然后直接执行下面这一步（约 10 秒完成）：

```bash
export PATH="$PWD/clang-r596125/bin:$PATH"

make -C kernel O="$PWD/out" M="$PWD/KernelSU/kernel" \
  ARCH=arm64 LLVM=1 LOCALVERSION="" \
  CONFIG_KSU=m CONFIG_DEBUG_INFO_BTF_MODULES=n KBUILD_MODPOST_WARN=1 \
  -j"$(nproc)" modules

# 只剥离 DWARF 调试段（切勿用普通 strip，否则会破坏符号表与 modinfo）
llvm-strip --strip-debug -o kernelsu.ko KernelSU/kernel/kernelsu.ko

# 验证 vermagic（必须无多余 + 号且精确一致）
strings kernelsu.ko | grep "^vermagic="
# 预期输出：
# vermagic=6.18.39-android17-6-gf521a9080f36 SMP preempt mod_unload modversions aarch64
```

---

## 5. 使用 `magiskboot` 正确分块打包 `init_boot.img`

> **重要避坑**：本 ROM 原版 `init_boot.img` 解压后的 `ramdisk.cpio` 已有 7.39 MiB，注入 `ksuinit` + `kernelsu.ko` 后会超过 8 MiB。必须使用 `magiskboot` 重打包，它会自动拆分为 2 个 `lz4_legacy` 块并保留 `AVBf` 校验尾；不要使用会生成单块 > 8 MiB 的工具，否则内核解压失败会直接卡第一屏无限重启。

```bash
mkdir -p repack && cd repack
# 准备：原版 init_boot.img、对应版本 ksuinit（aarch64）、上一步编好的 kernelsu.ko、magiskboot
printf 'bundled=1' > ksu_config

./magiskboot unpack init_boot.img
./magiskboot cpio ramdisk.cpio \
  "mv init init.real" \
  "add 0755 init ksuinit" \
  "add 0755 kernelsu.ko kernelsu.ko" \
  "add 0644 ksu_config ksu_config"
./magiskboot repack init_boot.img init_boot_kernelsu_new.img

# 刷前必做：回读验证能无报错解包！
mkdir -p verify && cd verify
../magiskboot unpack ../init_boot_kernelsu_new.img
```

确认回读解包无任何 `Decompression failed` 报错且文件大小为精确 `8,388,608` 字节后，即可刷入：

```bash
fastboot flash init_boot init_boot_kernelsu_new.img
fastboot reboot
```
