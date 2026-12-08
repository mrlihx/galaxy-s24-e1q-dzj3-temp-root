# Galaxy S24（SM-S9210 / e1q）临时 Root

> 用 CVE-2026-98260（`posix-cpu-timers` 的 UAF）拿到一次性的 uid 0，
> 再借这个身份把 KernelSU 的 LKM 挂进内核。重启即失效，不留任何持久化。

*A one-shot, non-persistent root for Galaxy S24 (SM-S9210 / e1q), built on
CVE-2026-98260 — a use-after-free in the POSIX CPU timer teardown path of
`execve`. Verified on One UI 8.5 / kernel 6.1.145. Reboot restores the device.*

---

## 这是什么

三星国行 S24（`e1q`）在 Android 16 / One UI 8.5 上没有任何公开的 bootloader 解锁途径，
所以拿不到 Magisk 那种刷 boot 分区的 root。这个仓库走的是另一条路：先用一个内核漏洞
把当前进程提成 uid 0，再用这个身份调用 `ksud late-load`，把 KernelSU 以可加载模块的
形式塞进运行中的内核。

结果是一个**活的 KernelSU**（`u:r:ksu:s0`、模块可加载、LSPosed 可用），
代价是它只活到下一次重启——所有状态都在内存里，`/data` 上不落任何东西。

它不是 Magisk 的替代品，也不解决 bootloader 锁。它只是让"我今天想装个 LSPosed 模块"
这种需求不必等官方解锁。


## 验证环境

| 项 | 值 |
|---|---|
| 机型 | Samsung Galaxy S24（SM-S9210，`device=e1q`，`product=e1qzcx`） |
| 系统 | Android 16 / One UI 8.5，编译编号 `BP4A.251205.006.S9210ZCS6DZK2` |
| 内核 | `6.1.145-android14-11-3254743-abS9210ZCS6DZK2` |
| 基带（CP） | `S9210ZCS6DZK1`（OTA 未同步更新，与 root 无关） |
| 安全补丁 | 2026-10-05 |
| 平台 | `pineapple`（sm8650） |

> 关键点：`S9280ZCS6DZK2` 与 `S9210ZCS6DZK2` 共用同一份内核镜像（内核串 `6.1.145-android14-11-3254743` 完全一致，changelist 3254743），`.data` 里的静态符号和 BTF 结构体布局与 DZJ3 逐字节相同，只有 `.text` 前段多出约 0xBC 字节。因此 `native/offsets.h` 中只改了 4 个代码地址，其余 55 个内核偏移常量一个都不需要改。

## 实测结果

```
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
kernelsu 212992 0 - Live 0x0000000000000000 (O)
```

- KernelSU 用户态 `ksud`：**3.2.5-JamXisu**（versionCode `32525`），KMI `android14-6.1`
- 模块形态：LKM，通过 `ksud late-load` 挂载
- 实测固件 `S9210ZCS6DZK2`：点「立即 Root」到模块 Live 约 30 秒，首次尝试即成功，无 panic
- 已知降级：RKP 拦下 `sys_call_table[42]` 直写后走 kprobe fallback，`syscall event hooks` 不可用
- 重启后失效（临时 root），需重新执行

## 适配新固件（DZK2）

`S9210ZCS6DZK2`（内核 `…-abS9210ZCS6DZK2`，安全补丁 2026-10-05）已重新定标。
`.data` 里的静态符号和 BTF 结构体布局与 DZJ3 **完全一致**（逐字节比对过），
只有 `.text` 前段新增约 0xBC 字节，导致 4 个代码地址整体位移：

| 常量 | DZJ3 | DZK2 |
|---|---|---|
| `STATIC_TIMER_SITE` / `TIMER_SITE_LOW21` | `0x193464` | `0x193520` |
| `CRED_SITE_STATIC` | `0xe509c` | `0xe5158` |
| `TASK_SITE_STATIC` / `TASK_ALLOC_LOW21` | `0xac204` | `0xac27c` |
| `UMH_EXEC_WORK_STATIC` | `0xd39cc` | `0xd3a88` |

这四个都是 KASLR 侧信道锚点（例如 `do_timer_create+0x9a` 那条 `kmem_cache_alloc`
的返回地址），用 `静态地址 + slide` 反推基址，再用 LOW21 做校验。

`ksud` 内嵌的 `kernelsu.ko` 不用改：它的 vermagic 虽然写着 `abS9260ZCS6DZF2`
（S24+ 的串），但内核 `same_magic()` 在模块带 `__versions` 段时只比对第一个空格之后的
尾段，两边都是 ` SMP preempt mod_unload modversions aarch64`，可以直接 late-load。

完整定标过程见 [docs/DZK2_CALIBRATION.md](docs/DZK2_CALIBRATION.md)，
DZJ3 的见 [docs/DZJ3_CALIBRATION.md](docs/DZJ3_CALIBRATION.md)。

> **注意：本分支的 App 现在只放行 DZK2。** `offsets.h` 里只有 DZK2 的锚点，
> 再放行 DZJ3 就意味着拿错地址写指针，所以界面和 UserService 各做了一次
> `uname -r` 整串比对，DZJ3 会被拦在提权之前并显示"系统版本不支持"。
> 想在 DZJ3 上跑，把这四个常量换回上表的 DZJ3 值重编即可，不要靠改校验绕过。

## 改动说明（相对上游）

### 1. `native/build.sh`：`-shared` → `-pie -fPIE`（最关键）

原脚本用 `-shared` 链接两个 payload，产出的是**共享库**：

```
e_type = ET_DYN,  e_entry = 0x0,  无 PT_INTERP
```

而 `RootService` 是 `ProcessBuilder(timerBin.absolutePath, "umhpipe")` 直接 exec 它，
进程一跳进入口 0 就 `SIGSEGV`（`rc=139`），标准输出一条都没有。App 侧只是在
300 秒里轮询 `/proc/modules`，最后报「结束码=4」。

改成 PIE 后入口由 `crt1` 正常调用 `main()`：

```
ELF 64-bit LSB pie executable, ARM aarch64, interpreter /system/bin/linker64
```

### 2. 机型闸门：按内核构建号放行

`MainActivity.kt` / `RootService.kt` 里的判定：

```kotlin
// 原：只认 e3q + SM-S9280 + INCREMENTAL 含 DZJ3
if (Build.DEVICE != "e3q" || !Build.MODEL.contains("S9280") || target == null) …

// 改：按内核构建号 + e1q/e2q/e3q，且同时接受 DZJ3 / DZK2
private const val KERNEL_BUILD = "6.1.145-android14-11-3254743"
private val SUPPORTED_DEVICES = setOf("e3q", "e1q", "e2q")
```

`System.getProperty("os.version")` 拿到的就是 `uname -r`，比 `INCREMENTAL` 可靠。

### 3. 补齐运行时资产

源码包里**不含** `ksud-s25u-kdp`、`uhexec`、`umh_action.sh`，staging 会直接
`failed to stage embedded files`（结束码=1）。本仓库已把它们放进 `app/src/main/assets/`：

| 资产 | 来源 | 校验 |
|---|---|---|
| `ksud-s25u-kdp` | [BuSung-dev/Root-My-Galaxy-Payloads](https://github.com/BuSung-dev/Root-My-Galaxy-Payloads) 的 `kernelsu/ksud-e3q-S9280ZCS6DZF2-kdp` | SHA-256 `1b92611de62035263f129636270deb9002de42e1d2329460342856243975015b`（与其 README 一致） |
| `uhexec` | [NanoTurtle1145/root-my-s24](https://github.com/NanoTurtle1145/root-my-s24) `app/src/main/assets/samtimer/uhexec` | SHA-256 `0a9db96c…c5be0` |
| `umh_action.sh` | 同上 | SHA-256 `32575e1e…2e99` |

### 4. `timer-dzj3-apk.c`：umh publish 竞态重试

`system_unbound_wq` 上经常有短命后台 work（tty hangup 之类）排队。原代码只采样一次：

```c
if (old_prev != worklist)
    park_forever("umh worklist busy before publish");
```

真机上 3 秒内跑完前面所有阶段、SELinux 已写成 permissive，然后**几乎必撞**这一下，
只能驻留等死。改成轮询等空窗：

```c
/* 每次最多 1000 次 × 200 µs（约 200 ms），最多 3 轮；
   next 校验失败则回滚 prev，再来一次 */
```

改完第一次就打通了。补丁见 `patches/umh-publish-retry.diff`。

## 构建

```bash
export ANDROID_NDK_HOME=$HOME/Library/Android/sdk/ndk/28.2.13676358
(cd native && ./build.sh)                 # 生成 PIE 可执行 payload
cp native/libtimer_std.so native/libtimer_lspd.so app/src/main/jniLibs/arm64-v8a/
./gradlew :app:assembleDebug
```

提醒两点：源码仓库里的 `build.sh` 没有执行位，先 `chmod +x`；
Gradle 8.13 不认 JDK 25（Android Studio 自带的 JBR），需要 JDK 17/21。

产物：`app/build/outputs/apk/debug/app-debug.apk`（debug 签名，需自行重签或用
`adb install -r` 覆盖同名包）。

## 使用

1. `adb install -r app-debug.apk`
2. 打开 App，确认已连上 Shizuku（shell uid 2000）
3. 点「开始」，等内核模块出现（通常 10–60 秒）
4. 若要 LSPosed，点「手动软重启」

## 代价与边界

这个方案的设计里，"稳"和"能用"是冲突的，理解下面几条再决定要不要跑：

- **触发后无法回收**。那个 stale timerqueue 节点一直在，任何一次正常 reap 都会让
  `timerqueue_del` 作用到已被复用的内存上，直接 panic。所以代码在成功之后主动 park，
  失败也不回收。**唯一清场手段是重启。**
- **一次成功就够，不要连续重试**。失败后接着重试会叠加未知状态的节点。
- **不要强杀 App 进程**。源码有意驻留以保住 zombie 链和 socket buffer，杀了等于放弃
  现场，且可能留下脏页面。
- **失败可能 panic**，重启即可恢复，但请自行承担。
- 这是**临时 root**：重启失效、无持久化、不能卸载模块。

## 上游与致谢

- 原仓库：[Reallyliked21/galaxy-s24u-dzj3-temp-root](https://github.com/Reallyliked21/galaxy-s24u-dzj3-temp-root)（`v3.1-source`）
- 漏洞研究：Hyunwoo Kim (@v4bel) / V4bel/InfinityCore — CVE-2026-98260 `posix-cpu-timers` UAF
- 利用引擎：yoro1836/SamTimer — `timer.c` / `offsets.h`（MIT）
- UMH 流程 / Shizuku UserService：RiosWesley/SamTimer（MIT）
- KernelSU：KernelSU / JamXisu fork
- LSPosed：LSPosed 团队

原始许可证见 `LICENSE`、`LICENSES/`、`NOTICE`、`THIRD_PARTY_NOTICES.md`，本分支沿用上游授权。