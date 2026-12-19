# Legion Kernel for Atoll (SM7125) platform

> [!NOTE]
> I'm not the original author of this nor did I make the BPF backports (until July 2026). This kernel's maintainer was [Simon1511](https://github.com/Simon1511) previously, and later [frostg-012](https://github.com/frostg-012) under the name Valeryn, I just added defconfig entries in order to make it compatible with the Tab S6 Lite 2022. Workflows were taken from [the LineageOS KernelSU Next kernel](https://github.com/IamKavy47/gta4xlve_kernel_ksun) by [IamKavy47](https://github.com/IamKavy47)

> [!NOTE]
> Feel free to FORK or create PR.

> [!NOTE]
> Make sure you have build tools/packages installed, else it won't compile properly.

## Looking for linux readme?
- [Click here](https://github.com/AlfCraft07/android_kernel_samsung_sm7125/blob/oneui/android17/README)

> [!CAUTION]
> ### NOTE ABOUT RETIREMENT
> This kernel will be retired in early 2028 following kernel 7.3's debut on gta4xlvewifi's stable ROManitas One UI 10 builds. The BPF backports from 6.1 will be the final ones to be implemented onto this kernel as major bugfixes and maintenance shift to the [new tree](https://github.com/AlfCraft07/android_kernel_samsung_sm7125-k73), after which the only work done on this kernel will be upstreams from LineageOS SM8150 kernel. This is expected to occur in late 2027.

### Features [To be added/Implemented] 
    [✅️ = Done | ❌️ = Not done yet]
- Bootable with OneUI7 ✅
- Bootable with OneUI8+ ✅
- Bootable with OneUI9/9.5 ✅️
- BPF backports from 6.1 ❌️
- BPF backports from 5.15 ✅️
- Upstreamed to 4.14.357 ✅️
- KernelSU Next ✅️
- Maybe more in future

### Supports:
- AOSP Android, versions 12 to 17 QPR3
- OneUI, 4.1 to 9.5
- maybe more

### Known issues
- a52q: FOD may not work on AOSP (reported)
- a72q: none so far
- gta4xlvewifi: none so far
- gta4xlve: none so far

### About this Repository:
- This kernel was compiled in late May 2026 from the kernel source used in the One UI 8 port for the Galaxy A52 4G (SM-A525F), using a defconfig containing entries for P613 drivers.
