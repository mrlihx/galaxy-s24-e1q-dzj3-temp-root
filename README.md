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

## 漏洞：CVE-2026-98260

一句话：**`execve` 在销毁 POSIX CPU timer 之前就把地址空间换掉了，于是 timer 红黑树里
会留下指向已释放对象的节点，这个节点后来被重定向成任意地址写。**

### 根因

`begin_new_exec()` 负责把当前进程改造成新程序。它在同一个函数里做完两件互相冲突的事：
先把旧 mm 换掉（`exec_mmap`），再回过头清理属于旧线程的 POSIX CPU timer
（`posix_cpu_timers_exit` → `exit_itimers` → `flush_itimer_signals`）。

而在多线程进程 exec 时，`de_thread()` 会先把同组其它线程杀掉、接管它们的 PID。
这些线程名下的 `k_itimer` 此刻仍然挂在线程的 `timerqueue`（红黑树）里，
等清理走到 `exit_itimers`，`k_itimer` 被还回 `posix_timers_cache`，
**树节点却还在树上**——它指向的那块内存已经自由了。

这就是那个 UAF：不在于读到脏数据，而在于红黑树的 `rb_node` 留在了别人手里。

在这台机器的 6.1.145 上，`begin_new_exec` 的调用序列是：

```
exchange_tids → transfer_pid ×3 → release_task
  → unshare_files → set_mm_exe_file → exec_mmap
  → posix_cpu_timers_exit → exit_itimers → flush_itimer_signals
```

POSIX timer 清理排在 `exec_mmap` **之后**，即在被修复之前的顺序。

### 为什么能变成写原语

留下的 `timerqueue_node` 里带 `parent` / `rb_left` / `rb_right` 三个指针。
后续这个进程退出（或被回收）时，内核会走 `cleanup_timerqueue()` → `timerqueue_del()`
→ `rb_erase()`，对那个节点做标准的红黑树删除。而 `rb_erase` 会往 `parent` 指向的
位置写指针：

- `parent = 0`（清零版）→ 往目标地址写 **0**
- `parent = node`（伪造版）→ 往目标地址写 **节点自身的地址**

所以整条链的关键不是"泄漏"，而是**让那块已释放内存被我们控制**，把节点的 `parent`
摆成想要的值，剩下的事 `rb_erase` 自己完成。

具体的回收手法：

1. 一口气建 4096 个 POSIX CPU timer（`NTIMERS`），把 `posix_timers_cache` 的
   partial 链表灌满；
2. 多线程 exec 触发上面的顺序，带悬空节点的 slab 被释放；
3. 主动 churn 一遍（批量 alloc + free）清空 partial 链表，逼这块 slab 回 buddy；
4. `posix_timers_cache` 是 **order-1**，回 buddy 后裂成两个 order-0 页，
   用 pipe page / socket buffer 把这半页抢回来——现在节点内容归我们写。

`offsets.h` 里那一堆 `pipe_inode_info::bufs`、`pipe_buffer.page/len/ops`、
`k_itimer` 大小、`task_struct` 里 timerqueue 的偏移，全是为这一步服务的。

### 拿到 uid 0 之后

写原语指向 `task->cred`，两种收尾：

- **零写版**：一次写 0 清掉子进程真实 cred 的 uid/gid，`setuid(0)` + `exec sh`，
  得到 `u:r:shell:s0` 的 uid 0。够用，但只有 bounding set 里的 capability。
- **伪造 cred 版**：把 `task->cred` 指到回收页里一份手工拼的全 capability cred，
  再补两笔修 uid/gid（6.1 的 cred 是 4 字节 `usage`、uid 在 `+4`，跟 6.12 不一样）。
  `fork()` 时 `prepare_creds()` 会把 cred/real_cred 规范化并分配真实 SELinux blob，
  子进程就以这个身份去 exec `ksud late-load`。

APK 走的是第二条。

### 修复状态

上游修复 `acb03d3881818581052924a9bbbe92b8741ed448` 把清理提前到 `de_thread()` 之后，
6.1.191 起才进主线。三星 6.1.145 **没有回灌**：

| 固件 | 内核 | 安全补丁 | `begin_new_exec` 顺序 | 可触发 |
|---|---|---|---|---|
| `S9210ZCS6DZJ3` | 6.1.145-android14-11-3254743 | 2026-08-05 | 清理在 `exec_mmap` 之后 | 是 |
| `S9210ZCS6DZK2` | 同上（changelist 3254743） | 2026-10-05 | 同上，逐条反汇编确认 | 是 |

DZK2 的结论是拿 `vmlinux` 反汇编 `begin_new_exec`（`0xffffffc0083ad6f4`）核对的，
不是照搬 DZJ3——两个版本的安全补丁差了两个月，这一点必须自己验。

## 为什么还要 KernelSU

`u:r:shell:s0` 的 uid 0 是个"残废 root"：SELinux 域还是 shell，能碰的东西比 Magisk
的 `u:r:magisk:s0` 少一个数量级，系统属性、`/data/adb`、模块挂载全都不行。

所以真正的目标不是那个 uid 0，而是**用它当跳板去 `init_module`**。`ksud late-load`
就是干这个的：把内嵌的 `kernelsu.ko`（KMI `android14-6.1`）加载进内核，
之后 KernelSU 自己接管权限模型，域切到 `u:r:ksu:s0`。

三星这边还多一层：KDP（Kernel Data Protection）会保护 cred 的引用计数和 syscall 表，
官方 GKI 的 `kernelsu.ko` 直接加载会在 `put_cred()` 里同步 abort。仓库里的 `ksud`
是 RMG 那份打过 `samsung-kdp-rkp-defex` 的版本，运行时用 kallsyms 解析
`kdp_assign_pgd` / `kdp_usecount_dec_and_test` 绕开保护。

**版本**：`3.2.5-JamXisu`，versionCode `32525`。3.3.1（`32680`）需要把上述 KDP 补丁
重基到新源码再编译，尚未做。

## 验证环境

| 项 | 值 |
|---|---|
| 机型 | Samsung Galaxy S24（SM-S9210，`device=e1q`，`product=e1qzcx`） |
| 系统 | Android 16 / One UI 8.5，编译编号 `BP4A.251205.006.S9210ZCS6DZK2` |
| 内核 | `6.1.145-android14-11-3254743-abS9210ZCS6DZK2` |
| 基带（CP） | `S9210ZCS6DZK1`（OTA 未同步更新，与 root 无关） |
| 安全补丁 | 2026-10-05 |
| 平台 | `pineapple`（sm8650） |

> S9280 / S9210 的 DZK2 用的是同一份内核镜像（内核串 `6.1.145-android14-11-3254743`
> 一致，changelist 3254743），所以 e3q 的定标能按同一套方法搬到 e1q 上。
> 注意本分支只定标了 e1q 的 DZK2，见下文的内核校验。

## 实测结果

2026-12-08 在 `S9210ZCS6DZK2` 上一次跑通，以下是当场抓的原始输出：

```
$ su -c id
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0

$ grep kernelsu /proc/modules
kernelsu 212992 0 - Live 0x0000000000000000 (O)

$ su -c /data/adb/ksud -V
ksud 3.3.0 (uapi: 2)
```

内核侧（`dmesg`，时间戳即开机秒数）：

```
[  869.497595] kernelsu: no symbol version for module_layout
[  869.499882] KernelSU: shell is allowed at init!
[  869.499884] KernelSU: Samsung KDP credential reference handling enabled
[  869.499946] KernelSU: Samsung KDP task-scoped credential and native PGD path enabled
[  869.500664] KernelSU: Samsung DEFEX credential synchronization and KSU-task bypass enabled
[  869.500676] KernelSU: sys_call_table=0xffffffc0092b0cc0
[  869.500690] KernelSU: Samsung RKP: direct syscall table patch 42 blocked; using kprobe fallback
[  869.500691] KernelSU: dispatcher unavailable at slot 42; syscall event hooks disabled
[  917.494301] KernelSU: Samsung KDP task-scoped credential install pid=26763 uid=0 euid=0
```

- 点「立即 Root」到 `/proc/modules` 出现 `kernelsu`，**约 30 秒**，首次尝试即成功；
  期间没有 panic，`/sys/fs/pstore` 为空
- 内嵌 `ksud` 仍是 **3.2.5-JamXisu**（`32525`，KMI `android14-6.1`）；
  `/data/adb/ksud` 是管理器装的 **3.3.0**（uapi `2`），两者 uapi 对得上，`su` 正常
- `su` 走的是 KDP 路径：每授权一次内核就打一行 `task-scoped credential install`，
  说明 cred 的引用计数确实被 KDP 接管，没有触发 external abort
- **已知降级**：三星 RKP 挡掉了 `sys_call_table[42]` 的直接改写，模块退到 kprobe
  fallback，于是 `dispatcher unavailable at slot 42; syscall event hooks disabled`。
  依赖 syscall 派发的功能（sulog 那类）在本固件上不可用，root 本身不受影响
- `no symbol version for module_layout` 是 `__versions` 为空的告警，不是错误，
  与第 4 节的 `same_magic()` 结论一致，模块照常加载
- 已装模块：`WorkSettingPro`、`kp_enhancer`、`zygisk_lsposed`、`zygisksu`；
  SELinux 为 `Enforcing`。LSPosed 要 zygote 重启才挂上，本次没做
- 重启后失效，需重新执行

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