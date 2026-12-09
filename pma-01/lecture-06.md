# 恶意代码课 L6 讲义：反分析对抗——反调试、反虚拟机、加壳与脱壳的识别思路

> 对应 PMA 第 15–18 章（反汇编对抗、反调试、反虚拟机、加壳与脱壳）｜90 分钟｜投屏版
> 前置：L3 汇编与 IDA、L4 静态识别、L5 动态观察与证据分层
> 样本政策：只使用**自写演示程序**（源码随讲义公开）与系统自带程序副本；本讲**只讲识别与检测**，不提供任何工具下载、不给真实样本、不教绕过具体产品或授权保护
> 产出：一张「检查点 → 证据 → 结论 → 置信度」表 + 一份加壳判定单（8 项投票）

---

## 学习目标

学完本讲，你应当能：

1. 列出反汇编对抗的至少四种手法，并在 IDA 或 `objdump` 输出中指出对应的异常形态，说明「为什么此处不能信静态图」。
2. 把反调试拆成 API、PEB、对象/线程、异常、时序五类检查点，对每个检查点写出静态证据、动态验证方法与「未触发」的含义。
3. 用 CPUID、固件表、注册表、设备名、MAC 前缀盘点一台机器的虚拟化指纹面，并解释为什么「hypervisor 位为 1」不能直接判为沙箱。
4. 用 8 项指标给一个 PE 打「加壳嫌疑分」，说明每一项的误报来源，并写出找 OEP 的四条线索与「已脱壳」的判定标志。

---

## 本讲定位与产出

L5 建立了一个乐观前提：观察是可信的。L6 把这个前提彻底拿掉：样本会检测观察者、伪装环境、隐藏代码。注意本讲的立场——**我们站在检测与取证一侧**，目标是认出「它在对抗」，而不是替它绕过对抗。

本讲有两个硬产出：

1. **检查点表**：检查点、类别、静态证据、动态验证、本次结论、置信度，至少 8 行。
2. **加壳判定单**：8 项指标逐项打分，附「误报来源」与「还需要什么证据」。

课堂上使用的程序全部由本讲附录编译；**不引入任何外部二进制、不下载任何工具**。

---

## 时间表（90 分钟）

| 分钟 | 内容 | 形式 | 对应页 |
|---|---|---|---|
| 0–08 | 回顾 L5；对抗改变的是「观察成本」 | 讲述 | S1–S3 |
| 08–24 | 反汇编对抗：手法与识别 | 讲述 + 演示 | S3–S4 |
| 24–44 | 反调试：五类检查点与识别 | 讲述 + 现场对照 | S5–S8 |
| 44–60 | 反虚拟机：指纹面与误报 | 讲述 + 环境盘点 | S9–S11 |
| 60–76 | 加壳：指标、判定单、OEP 线索 | 讲述 + 演示 | S12–S17 |
| 76–86 | 检测映射与误报边界；实验讲评 | 讨论 | S18–S19 |
| 86–90 | 作业与 L7 预告 | 收尾 | S20 |

> 若学员基础较弱，把 S6–S7（PEB 与异常/时序细节）压到 8 分钟，把时间让给 S13–S15（加壳指标）。加壳判定单是本讲最可迁移的技能。

---

## 讲稿

### 开场：对抗改变的是观察成本

**关键句｜反分析的目标不是「不被看见」，是「让你看见错的，或者看不见」。**

L5 结束时你们有一套观察方法：ProcMon、抓包、注册表 diff、样本日志。今天假设样本知道你在看。它会让静态工具读错——反汇编对抗；让调试器暴露自己——反调试；让环境不可信——反虚拟机；加壳则把「读哪里」变成第一个问题。

先定边界：本讲只讲**识别与检测**。给你检查点清单、证据来源、误报边界；不提供工具下载，不给真实样本，也不教绕过某个具体产品或授权保护。能把「它在对抗」写清楚，就已经是防御方最需要的能力。

### 反汇编对抗：让反汇编器读错

**关键句｜反汇编是「线性扫描 + 递归下降」的猜测，猜测就能被喂错。**

常见手法有五种：垃圾字节与永不执行的块；不透明谓词，条件永真或永假，把真正的分支藏在死代码后面；跳进指令中间，让同一串字节有两种解释；函数尾复用与调用约定混淆；把数据当代码，执行时再解密。

识别信号也很具体：IDA 图里出现无法解释的孤立块；`jmp` 目标落在一条指令的中间；函数极短却没有 `ret`；代码与数据混排；节内有大片空隙；工具对某段报 invalid instruction。看到这些，先把这段标成「反汇编不可信」，再用动态执行轨迹确认实际走到的地址。不要为了图好看强行 `P` 重建——静态图是假设，执行轨迹才是证据。

### 反调试：枚举检查点，而不是找开关

**关键句｜反调试不是「一个开关」，是一组检查点，每个有自己的触发条件。**

按数据来源分五类。**API 类**：`IsDebuggerPresent`、`CheckRemoteDebuggerPresent`、`NtQueryInformationProcess` 的 `ProcessDebugPort`/`ProcessDebugFlags`。**PEB 类**：`BeingDebugged`、`NtGlobalFlag`、堆标志——它们不经过 API，只读内存，所以导入表上看不到。**对象与线程类**：调试对象句柄、`ThreadHideFromDebugger`、在入口之前执行的 TLS 回调。**异常类**：`INT3`、`INT 2D`、VEH，以及「自己作为调试器启动子进程」的自调试。**时序类**：`rdtsc`、`QueryPerformanceCounter`、`GetTickCount` 差值，只有配合断点或单步才明显。

**关键句｜单点阴性不等于没有反调试。**

`IsDebuggerPresent` 返回 0，只能说明这一个检查点没触发。识别时要看组合：导入表「少而精」，只有一两个调试相关 API；字符串里出现 VM 或 debug 字样；异常处理结构异常复杂；父进程关系可疑；以及最重要的——**同一程序在「直接运行」与「调试运行」下行为不同**。这个差异本身就是强证据。

### 反虚拟机：数一数有多少处不像真的

**关键句｜VM 的问题不是「像不像」，是「有多少处不像真的」。**

指纹面可以分六层：CPUID 的 hypervisor 位与厂商串；固件表（ACPI、SMBIOS）；注册表（`Disk\Enum`、`Scsi`、`BIOS`）；设备与驱动名、进程与服务名；MAC 地址前缀；硬件规格与时序（核数、内存、磁盘型号、`rdtsc` 的虚拟化开销）。再加一层交互痕迹：鼠标移动、剪贴板、分辨率变化。

识别方法有两步：静态看字符串与导入（`GetSystemFirmwareTable`、WMI 相关调用）；动态做**环境盘点**——把「我们自己的 VM 有哪些指纹」列成表。这是防守方最该先做的功课，因为不知道自己的指纹，就不知道样本为什么在你的环境里装死。

**关键句｜hypervisor 位为 1，只说明「在虚拟化里」。**

云主机、WSL2、Hyper-V、甚至某些笔记本的虚拟化安全功能都会置位。把它当成「沙箱」是高误报。反过来用：如果样本在 VM 内不触发、在物理机触发，这个差异本身就是检测信号，可以拿去做蜜罐。

### 加壳：把「读哪里」变成问题

**关键句｜加壳不是加密文件，是改变「可执行代码在什么时候、以什么形式出现」。**

四类要分清：压缩壳（缩小体积，运行时解压）、加密壳（代码加密，运行时解密）、虚拟化保护（把指令翻译成自定义字节码）、资源/安装器壳（把真实程序藏在数据里）。类型不同，识别指标也不同。

指标要投票，不能单点：**节表**——名字异常、raw size 远小于 virtual size、可写可执行（W+X）、节数很少；**入口**——不在 `.text`、在最后一节、指向节尾；**导入**——极少（只有 `LoadLibrary`/`GetProcAddress`）或导入表被破坏；**熵**——节熵大于 7.0（0–8 标度），且代码节不可读；**overlay**——文件尾有大段附加数据；**其他**——TLS 回调、资源异常、字符串稀缺、调试目录为空。

**关键句｜每一项都有误报，所以必须写「还需要什么证据」。**

.NET、Go、静态链接、商业保护、安装器都会命中多条。系统自带程序也可能有奇怪的可执行节。判定单的价值不在「打分」，而在逼你写出「这一项为什么可能是误报」。

### 脱壳的识别思路：四个变化点

**关键句｜找 OEP 不是背步骤，是找「权限、栈、跳转、镜像」四个变化点。**

**栈平衡**：壳代码执行完、跳回原程序之前，`ESP` 会回到入口时的值；在栈上设访问断点是经典思路。**权限变化**：解密后的节从 `RW` 改成 `RX`，或先 `RWX` 再降权；监视 `VirtualProtect` 与段权限。**尾部跳转**：壳的最后一段常以远跳转进入 OEP，目标往往落在原 `.text`。**镜像差异**：内存中的代码与磁盘文件不一致；dump 之后要修 IAT，IAT 恢复完整才算脱壳成功。

「已脱壳」的标志：入口回到 `.text`、代码节可读、熵下降、导入表恢复、OEP 附近出现编译器序言。再说一次边界：这些是取证与检测思路，本讲不提供脱壳工具、不针对具体产品、不教绕过授权保护。

### 检测视角：把对抗点变成规则

**关键句｜最好的检测不是「认出某个壳」，是「认出这类变化」。**

映射关系很直接：静态特征（节表、熵、导入）进文件扫描；API 组合（`VirtualAlloc` RWX 加间接调用）进行为检测；环境差异（VM 内外行为不同）进蜜罐；调试检测（父进程、调试端口）进终端遥测。每条规则都要标注误报来源与处置成本，用「命中 → 提级 → 人工复核」，而不是「命中即恶意」。

### 收尾

**关键句｜你不需要跑赢对抗，只需要让对抗留下痕迹。**

下课前交两张表：检查点表与加壳判定单。检查点表里「未触发」也要写，并写清触发条件；判定单里每一项都要有「误报来源」。L7 我们把这些组合成完整报告与可执行的检测规则。

---

## Slide 大纲（20 页）

### S1 封面：反分析对抗的识别
- 恶意代码课 L6｜PMA 第 15–18 章｜90 分钟
- 副标题：当样本开始观察观察者
- 样本：自写演示程序；只讲识别与检测
- 角标：不下载 · 不给样本 · 不教绕过

**展示**：`assets/l6/s01-cover.png`（课程封面，含安全级别）

### S2 回顾：L5 的乐观前提
- L5 假设观察可信
- 对抗会让静态读错、动态暴露、环境失真
- 加壳把「读哪里」变成第一个问题
- 今天的目标：认出对抗，而不是绕过

**展示**：`assets/l6/s02-recap.png`（L5 证据链 + 三处断裂标记）

### S3 三条战线
- 反汇编对抗：让工具读错
- 反调试：让调试器暴露
- 反虚拟机：让环境不可信
- 加壳：让代码延迟出现

**展示**：`assets/l6/s03-lines.svg`（三条战线汇到「识别」）

### S4 反汇编对抗：手法与识别
- 垃圾字节、不透明谓词、跳进指令中间
- 函数尾复用、调用约定混淆、数据当代码
- 识别：孤立块、非法指令、`jmp` 落点不对齐
- 原则：静态图是假设，执行轨迹是证据

**展示**：`assets/l6/s04-disasm.png`（正常 CFG vs 被污染 CFG）

### S5 反调试：五类检查点
- API 类：IsDebuggerPresent、NtQueryInformationProcess
- PEB 类：BeingDebugged、NtGlobalFlag、堆标志
- 对象/线程：调试对象、ThreadHideFromDebugger、TLS
- 异常类：INT3/INT 2D、VEH、自调试
- 时序类：rdtsc、QPC、GetTickCount 差值

**展示**：`assets/l6/s05-checkpoints.svg`（五类分栏，各标数据源）

### S6 PEB 与 API：看不见的那一半
- API 只是包装，PEB 才是数据源
- x64：BeingDebugged 在 PEB+0x02
- NtGlobalFlag 在 PEB+0xBC（x64）
- 直接读内存的检查，导入表上看不到

**展示**：`assets/l6/s06-peb.png`（PEB 结构片段与字段偏移）

### S7 异常、时序与自调试
- INT3/INT 2D：靠异常处理器判断「有人在跟」
- VEH：把异常变成正常控制流
- 自调试：自己当 debugger 启动子进程
- 时序：只有断点/单步才明显

**展示**：`assets/l6/s07-exceptions.svg`（异常分发的三条路径）

### S8 反调试的识别与误判
- 导入「少而精」是弱信号
- 字符串与异常结构是旁证
- 强证据：直接跑 vs 调试跑的行为差异
- 单点阴性 ≠ 没有反调试

**展示**：`assets/l6/s08-diff.png`（两次运行输出对照表）

### S9 反虚拟机：六层指纹面
- CPUID：hypervisor 位与厂商串
- 固件表：ACPI、SMBIOS
- 注册表：Disk\Enum、Scsi、BIOS
- 设备/驱动/服务名、MAC 前缀
- 硬件规格与时序、交互痕迹

**展示**：`assets/l6/s09-fingerprint.svg`（六层同心圆）

### S10 CPUID 与固件表
- 叶子 1 ECX[31]：hypervisor 存在位
- 叶子 0x40000000：厂商串（注意寄存器次序）
- 固件表：ACPI/SMBIOS 的厂商与型号
- 单一指标误报高，要组合判断

**展示**：`assets/l6/s10-cpuid.png`（CPUID 输出与字段标注）

### S11 环境盘点与误报
- 先盘点自己的 VM：厂商、型号、驱动、MAC
- hypervisor=1 不等于沙箱（云/WSL2/Hyper-V）
- 样本「VM 内不触发」本身是检测信号
- 蜜罐思路：用差异做诱捕

**展示**：`assets/l6/s11-inventory.png`（指纹盘点表）

### S12 加壳：四类与目的
- 压缩壳：缩小体积，运行时解压
- 加密壳：代码加密，运行时解密
- 虚拟化保护：自定义字节码
- 资源/安装器壳：真实程序藏在数据里

**展示**：`assets/l6/s12-packer-types.svg`（四类对照）

### S13 加壳识别：节表与入口
- 节名异常、节数很少
- raw size 远小于 virtual size
- W+X 节、入口不在 `.text`
- 入口在最后一节或节尾

**展示**：`assets/l6/s13-sections.png`（节表截图，四处标注）

### S14 加壳识别：导入、熵、overlay
- 导入极少：只有 LoadLibrary/GetProcAddress
- 节熵 > 7.0，且代码节不可读
- overlay：文件尾大段附加数据
- TLS 回调、资源异常、字符串稀缺

**展示**：`assets/l6/s14-entropy.png`（熵分布图 + overlay 示意）

### S15 判定单：八项投票
- 每项打分，但不给「总分阈值」
- 每项写误报来源
- 每项写「还需要什么证据」
- 结论分：疑似 / 不像 / 无法判断

**展示**：`assets/l6/s15-scorecard.png`（八项判定单模板）

### S16 OEP 四条线索
- 栈平衡：ESP 回到入口值
- 权限变化：RW → RX，或 RWX 降权
- 尾部跳转：远跳转落到原 `.text`
- 镜像差异：内存代码 ≠ 磁盘代码

**展示**：`assets/l6/s16-oep.svg`（四条线索指向 OEP）

### S17 「已脱壳」的标志
- 入口回 `.text`、代码节可读
- 熵下降、导入表恢复
- OEP 附近出现编译器序言
- IAT 完整才算真正可分析

**展示**：`assets/l6/s17-unpacked.png`（脱壳前后对照）

### S18 检测映射：对抗点 → 数据源
- 静态特征 → 文件扫描
- API 组合 → 行为检测
- 环境差异 → 蜜罐
- 调试检测 → 终端遥测

**展示**：`assets/l6/s18-mapping.svg`（四列映射表）

### S19 误报边界
- .NET/Go/静态链接：少导入、高熵
- 商业保护与安装器：多指标命中
- 系统程序也可能有奇怪可执行节
- 规则用「提级 + 复核」，不用「即恶意」

**展示**：`assets/l6/s19-fp.png`（四类误报与复核方式）

### S20 作业与 L7 预告
- 检查点表 ≥8 行，含「未触发」与置信度
- 加壳判定单：8 项 + 误报来源
- 一段误报边界说明
- L7：完整报告与检测规则

**展示**：`assets/l6/s20-homework.png`（作业卡 + L7 路线图）

---

## 实验

> **环境**：Windows 分析机（Win10 x64，`base-tools` 快照：MinGW、Python 3、pefile、Sysinternals；可选 x64dbg/VMMap）与 Linux 分析机（Ubuntu 22.04：`gcc`、`binutils`、`python3`、`pefile`、`strace`）。**课上不下载、不安装**；缺工具走替代路径。
>
> **纪律**：只运行自写演示程序；不提供、不使用任何真实样本；加壳相关操作只对自己编译的产物做；报告只写命令与结论，不传二进制。

### 实验 0：编译五个演示程序（Windows 分析机）

把附录 A–D 的源码保存到 `C:\lab\l6\`，然后：

```powershell
# 【Windows 分析机】编译、算哈希
New-Item -ItemType Directory -Force C:\lab\l6 | Out-Null
Set-Location C:\lab\l6
gcc -O0 -g -Wall -Wextra -o antidebug_demo.exe antidebug_demo.c
gcc -O0 -g -Wall -Wextra -o dbg_launcher.exe   dbg_launcher.c
gcc -O0 -g -Wall -Wextra -o vmprobe.exe        vmprobe.c
gcc -O0 -g -Wall -Wextra -o packdemo.exe       packdemo.c
Get-FileHash .\*.exe -Algorithm SHA256 | Select-Object Hash,Path | Format-Table -AutoSize
```

> 以上四条编译命令已在本讲义编写机（gcc 16.2.0 / MSYS2 UCRT64）验证通过，`-Wall -Wextra` 无告警。不同 MinGW 版本若对 `__cpuid_count` 的声明不同，见附录 C 的条件编译分支。

### 实验 1：静态识别检查点（Windows + Linux 分析机）

```powershell
# 【Windows 分析机】字符串与导入表
strings64.exe -n 6 .\antidebug_demo.exe |
  Select-String -Pattern 'Debug|debug|VM|VBox|VMware|cpuid|QPC'
objdump -p .\antidebug_demo.exe |
  Select-String -Pattern 'DLL Name|IsDebuggerPresent|CheckRemoteDebuggerPresent|OutputDebugString|QueryPerformanceCounter'
objdump -p .\antidebug_demo.exe | Select-String -Pattern 'TLS|Exception'
```

```bash
# 【Linux 分析机】同一份 PE，用 binutils + pefile 复核
cd ~/lab/l6
file antidebug_demo.exe
objdump -p antidebug_demo.exe | grep -E 'DLL Name|IsDebuggerPresent|CheckRemoteDebuggerPresent|OutputDebugString'
python3 - <<'PY'
import pefile
pe = pefile.PE("antidebug_demo.exe")
print("TLS dir:", pe.OPTIONAL_HEADER.DATA_DIRECTORY[9].VirtualAddress)
print("Load config dir:", pe.OPTIONAL_HEADER.DATA_DIRECTORY[10].VirtualAddress)
PY
```

要回答的问题：

1. 导入表里有几个与调试直接相关的 API？它们在 `KERNEL32.dll` 还是别处？
2. TLS 目录与异常目录是否非空？非空说明什么、不能说明什么？
3. 如果只用导入表判断，会漏掉哪几类检查点？（提示：PEB、时序、异常）

### 实验 2：直接运行 vs 调试运行（Windows 分析机）

```powershell
# 【Windows 分析机】不装调试器，用自写 launcher 制造「被调试」状态
Set-Location C:\lab\l6
.\antidebug_demo.exe | Tee-Object .\normal.txt
.\dbg_launcher.exe .\antidebug_demo.exe | Tee-Object .\debugged.txt
Compare-Object (Get-Content .\normal.txt) (Get-Content .\debugged.txt)
```

**讲义编写机实测（gcc 16.2.0，仅供对照，你的机器以实测为准）**：

| 输出行 | 直接运行 | 经 launcher |
|---|---|---|
| `IsDebuggerPresent` | 0 | 1 |
| `CheckRemoteDebuggerPresent` | 0 | 1 |
| `OutputDebugString lastError` | `0x00001234` | `0x00001234` |
| `Sleep(50) 实测` | 61.4 ms | 51.3 ms |
| `GetTickCount 差值` | 63 ms | 63 ms |

这张表最重要的一行是第三行：**这个检查点在本机两种情形下没有差异**。它说明「某个反调试技巧」不等于「所有环境都可靠」，也说明你为什么必须做对照，而不是背结论。第四行的差异属于调度噪声，不能单独当证据。

要回答的问题：

1. 哪几行出现了稳定差异？哪几行没有？
2. 没有差异的行，是「检查不存在」还是「检查不可靠」？怎么区分？
3. 如果样本只在被调试时退出，你在 L5 的哪一层证据里能先发现它？

### 实验 3：虚拟化指纹盘点（Windows + Linux 分析机）

```powershell
# 【Windows 分析机】只读盘点，不改系统设置
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer,Model,TotalPhysicalMemory
Get-CimInstance Win32_BIOS         | Select-Object Manufacturer,SMBIOSBIOSVersion,SerialNumber
Get-CimInstance Win32_VideoController | Select-Object Name
Get-NetAdapter | Select-Object Name,MacAddress,InterfaceDescription
reg query "HKLM\SYSTEM\CurrentControlSet\Services\Disk\Enum"
Get-Service | Where-Object { $_.Name -match 'VBox|VMware|vmtools|vboxsf' } |
  Select-Object Name,Status

.\vmprobe.exe
```

```bash
# 【Linux 分析机】同样只读
systemd-detect-virt || true
grep -m1 -o 'hypervisor' /proc/cpuinfo || echo 'no hypervisor flag'
lspci 2>/dev/null | grep -Ei 'vmware|virtualbox|qemu|virtio' || echo 'no match'
ip -o link show | awk '{print $2, $17}'
sudo dmidecode -s system-manufacturer 2>/dev/null || echo 'dmidecode 需要 root，跳过'
```

**本机实测（编写机，仅供对照）**：`vmprobe.exe` 输出 `CPUID.1 ECX[31] = 1`，HV 厂商串为 `Microsoft Hv`——说明编写机本身运行在 Hyper-V 系虚拟化上。这正好证明「hypervisor=1 只说明虚拟化」，不能推出「沙箱」。

要回答的问题：

1. 你的分析机在六层指纹里各命中什么？填进检查点表。
2. 哪些指纹是「厂商默认可改」的，哪些是「架构决定难改」的？
3. 如果样本检查 MAC 前缀，你会怎么在不改样本的前提下验证这个假设？

### 实验 4：加壳判定单（Windows + Linux 分析机）

先把两个对照文件准备好：一个是系统自带程序的副本，一个是自写程序。

```powershell
# 【Windows 分析机】系统程序副本 + 自写程序
Copy-Item C:\Windows\System32\notepad.exe C:\lab\l6\notepad_copy.exe
Set-Location C:\lab\l6
```

```bash
# 【Linux 分析机】节表、熵、导入数量（脚本见下）
cd ~/lab/l6
python3 pe_sections.py packdemo.exe notepad_copy.exe antidebug_demo.exe
```

`pe_sections.py`：

```python
#!/usr/bin/env python3
# pe_sections.py — 节表、熵、导入数量（只读文件）
import sys
import pefile

for path in sys.argv[1:]:
    pe = pefile.PE(path)
    print("==", path)
    print("  machine=0x%04x  ep=0x%08x  imagebase=0x%016x"
          % (pe.FILE_HEADER.Machine,
             pe.OPTIONAL_HEADER.AddressOfEntryPoint,
             pe.OPTIONAL_HEADER.ImageBase))
    for s in pe.sections:
        name = s.Name.rstrip(b"\x00").decode(errors="replace")
        flags = ""
        if s.Characteristics & 0x80000000: flags += "W"
        if s.Characteristics & 0x20000000: flags += "X"
        print("  %-8s va=%08x vs=%08x raw=%08x ent=%5.2f %s"
              % (name, s.VirtualAddress, s.Misc_VirtualSize,
                 s.SizeOfRawData, s.get_entropy(), flags or "R"))
    n = 0
    dlls = []
    if hasattr(pe, "DIRECTORY_ENTRY_IMPORT"):
        for e in pe.DIRECTORY_ENTRY_IMPORT:
            dlls.append(e.dll.decode(errors="replace"))
            n += len(e.imports)
    print("  imports=%d  dlls=%s" % (n, ",".join(dlls) or "(none)"))
    pe.close()
```

**判定单（8 项，逐项打分，不给总分阈值）**：

| # | 指标 | 参考阈值 | packdemo | notepad_copy | 误报来源 |
|---|---|---|---|---|---|
| 1 | 节名异常/节数很少 | 非标准名，≤4 节 | | | 编译器/链接器自定义节 |
| 2 | raw ≪ virtual | raw < 50% virtual | | | 未初始化数据（.bss） |
| 3 | 可写可执行节 | W+X | | | JIT、旧版链接器 |
| 4 | 入口不在 `.text` | EP 落在最后一节 | | | 驱动、加壳安装器 |
| 5 | 导入极少 | < 10 个函数 | | | 静态链接、Go、.NET |
| 6 | 节熵 > 7.0 | 0–8 标度 | | | 压缩资源、图标、测试数据 |
| 7 | overlay | 尾部附加 > 1 KB | | | 安装器、自解压包 |
| 8 | TLS/资源/字符串异常 | 任一命中 | | | 正常 TLS 回调、资源本地化 |

> 课堂结论大概率是「两者都不像壳」——这本身就是教学点：**判定单用来排除，不是用来定罪**。`notepad_copy.exe` 在 Windows 11 上有一个名字奇怪的可执行节（`fothk`，熵接近 0），按第 1、3 项会被误伤；`packdemo.exe` 导入偏少、体积小，按第 5 项也会被误伤。若实验室有**已授权的**加壳安装器副本，可加做一列，但**不要为上课去下载**。

要回答的问题：

1. 两个文件各命中几项？哪几项是误报？依据是什么？
2. 如果只能保留三项指标，你保留哪三项？为什么？
3. 判定单里为什么没有「总分 ≥ N 即恶意」？

### 实验 5：运行时自解密与 RWX（Windows 分析机，可选）

```powershell
# 【Windows 分析机】运行自写演示；它会在 RWX 区域停留 10 秒
Set-Location C:\lab\l6
$proc = Start-Process .\packdemo.exe -PassThru
Start-Sleep -Seconds 2
# 若有 VMMap / x64dbg：查看该 pid 的内存区域，找 RWX
# vmmap64 -p $proc.Id        # 命令行参数随版本不同，待现场验证
# 否则记录 packdemo 的自报告输出（属于「样本自述」，不是外部证据）
Wait-Process -Id $proc.Id
```

**讲义编写机实测（gcc 16.2.0）**：

```text
blob 地址 = 00007FF696CB3000, 长度 = 6
解密后字节: B8 2A 00 00 00 C3
RWX 区域 = 0000027302020000（保持 10 秒，供外部观察）
已改为 RX，原权限 = 0x00000040
调用非映像内存，返回值 = 42
```

要回答的问题：

1. `B8 2A 00 00 00 C3` 对应哪两条 x64 指令？返回值为什么是 42？
2. 「RWX → RX」对应 OEP 四条线索里的哪一条？
3. 如果没有 VMMap/x64dbg，这段输出属于哪一层证据？它能支持什么、不能支持什么？

### 实验验收与提交

- 检查点表 ≥8 行：检查点、类别、静态证据、动态验证、结论、置信度；
- 加壳判定单：8 项逐项填写，含误报来源与「还需要什么证据」；
- 一段 200 字以内的「误报边界」说明：你差点误判了什么，为什么；
- 报告只写自写程序的 SHA-256 与命令，**不提交 exe**、不提交任何真实样本信息。

---

## 测验

1. `IsDebuggerPresent` 返回 0，能否说明样本没有反调试？请给出理由与至少两类遗漏。
答案：不能。它只说明这一个检查点未触发；遗漏包括直接读 PEB（BeingDebugged、NtGlobalFlag、堆标志）、时序检查（rdtsc/QPC）、异常类检查（INT3/INT 2D/VEH）、调试对象句柄与 TLS 回调等。

2. 一个 PE 的节熵为 7.6、导入表只有两个函数，能否判定它加壳？还需要哪些证据？
答案：不能。高熵与少导入也见于 .NET、Go、静态链接、压缩资源与安装器。还需要节表（raw vs virtual、W+X）、入口位置、overlay、TLS 回调、字符串稀缺度，以及来源、签名与动态行为互证。

3. CPUID 叶子 1 的 ECX 第 31 位为 1 意味着什么？能否据此判断「在沙箱里」？
答案：意味着检测到 hypervisor（虚拟化层存在）。不能据此判断沙箱：云主机、WSL2、Hyper-V、部分终端虚拟化都会置位；还需结合厂商串、固件表、设备与行为差异。

4. 找 OEP 的四条线索是什么？「已脱壳」的判定标志有哪些？
答案：栈平衡（ESP 回到入口值）、段权限变化（RW→RX 或 RWX 降权）、尾部远跳转落到原 .text、内存镜像与磁盘文件不一致（dump 后修 IAT）。已脱壳标志：入口回 .text、代码节可读、熵下降、导入表恢复、OEP 附近出现编译器序言。

5. 为什么「反 VM 检查命中」不能直接判定样本恶意？请给出两类合法解释。
答案：合法软件也会做环境检查：兼容性/功能降级（虚拟化环境禁用某些加速）、授权与反盗版/反作弊、安装器防止在测试环境重复试用。判定恶意要结合行为、来源、签名与上下文，不能单凭检查命中。

---

## 评分表

| 项 | 权重 | 评分点 | 不合格示例 |
|---|---|---|---|
| 检查点表 | 35% | ≥8 行；五类覆盖；静态/动态证据分开；「未触发」写清条件 | 只列 API 名；把「未触发」写成「不存在」 |
| 加壳判定单 | 30% | 8 项逐项打分；每项写误报来源；结论分三档 | 只给总分；把高熵直接判壳 |
| 运行时观察 | 15% | 能解释 RWX→RX 与返回值；区分自报告与外部证据 | 把样本自述当外部证据 |
| 误报边界说明 | 10% | 举出具体误判并说明复核方法 | 空泛写「注意误报」 |
| 安全规范 | 10% | 只用自写程序；不下载；不传样本；不教绕过 | 下载工具/样本、上传哈希、演示绕过产品 |

**一票否决**：引入真实恶意样本、下载或安装未授权工具、把「绕过某产品」作为课堂演示、上传任何样本或哈希。

---

## 常见坑与讲师备注

| 现象 | 原因 | 处理 |
|---|---|---|
| `__cpuid_count` 未定义 | 头文件/编译器分支不对 | 用附录 C 的 `_MSC_VER` 条件编译；MinGW 用 `<cpuid.h>` |
| CPUID 厂商串乱序 | 叶子 0 与 0x40000000 的寄存器次序不同 | 叶子 0 用 EBX/EDX/ECX；0x40000000 用 EBX/ECX/EDX |
| launcher 输出顺序乱 | 子进程 stdout 缓冲 | launcher 里 `setvbuf(stdout, NULL, _IONBF, 0)` |
| `OutputDebugString` 检查无差异 | 该技巧依赖系统/调试器行为 | 记录实测，不背结论；作为「单点不可靠」的例证 |
| `Sleep(50)` 实测波动大 | 调度噪声、VM 负载 | 多次取样取中位数；不要用单次值下结论 |
| 把 hypervisor=1 当沙箱 | 云主机/WSL2/Hyper-V 都置位 | 结合厂商串与固件表；写「虚拟化」而非「沙箱」 |
| 把高熵当加壳 | 资源/图标/压缩数据也高熵 | 看代码节是否可读、导入是否恢复、入口在哪 |
| notepad 的 `fothk` 节被判可疑 | 名字怪、可执行、熵低 | 这是误报样例；记录「系统程序也有异常节」 |
| 没有 x64dbg/VMMap | 实验环境未装 | 走自报告路径，并明确标注证据层级；不现场安装 |

**讲师备注**：

- 本讲最容易讲成「对抗技巧大全」。每讲一个手法，必须紧跟「识别信号 + 误报来源」，否则就变成另一门课。
- 实验 2 的第三行（无差异）比第一行更有教学价值：它让「单点阴性不等于没有」落地。
- 加壳判定单不要给总分阈值；一旦给了，学员就会拿它当判决书。
- 不展示任何真实恶意家族、样本哈希、下载地址；不演示绕过任何具体安全产品。

---

## 安全与合规

1. **只用自写程序**：本讲全部演示程序由附录源码编译，行为限于打印、读 CPUID、申请内存、调用一段返回常数的存根。
2. **不提供工具与样本**：不提供任何调试器、脱壳器、加壳器的下载地址；不提供真实恶意样本或哈希。
3. **只讲识别与检测**：不演示绕过具体产品、不提供可直接用于规避的步骤；OEP 内容限定在取证与检测语境。
4. **不下载、不安装**：工具在 `base-tools` 快照中；缺工具走替代路径，课上不联网。
5. **隔离**：动态实验在断网 + 快照的 VM 内进行；`packdemo.exe` 只在本机运行，不复制到宿主。
6. **不传播**：报告只写 SHA-256、命令与结论；不提交 exe，不上传任何平台。

---

## 附录 A：`antidebug_demo.c`（自写演示，完整源码）

```c
/* antidebug_demo.c — L6 课堂自写无害样本（源码随讲义公开）
 * 只做四类「检查点」并把结果打印出来；不做任何隐藏、不做任何危险动作。
 * 用途：对照「直接运行」与「以调试方式启动」两种情形，理解检查点的触发条件。
 */
#define WIN32_LEAN_AND_MEAN
#define _WIN32_WINNT 0x0601
#include <windows.h>
#include <stdio.h>

int main(void) {
    BOOL remote = FALSE;
    LARGE_INTEGER freq, t1, t2;
    DWORD t0, t3;
    int last;

    printf("pid = %lu\n", (unsigned long)GetCurrentProcessId());

    /* 检查点 1：PEB->BeingDebugged（由 IsDebuggerPresent 读取） */
    printf("IsDebuggerPresent           = %d\n", IsDebuggerPresent());

    /* 检查点 2：内核记录的调试端口 */
    CheckRemoteDebuggerPresent(GetCurrentProcess(), &remote);
    printf("CheckRemoteDebuggerPresent  = %d\n", remote);

    /* 检查点 3：OutputDebugString + LastError 组合 */
    SetLastError(0x1234);
    OutputDebugStringA("pma-l6-probe");
    last = (int)GetLastError();
    printf("OutputDebugString lastError = 0x%08X\n", (unsigned)last);

    /* 检查点 4：时序。单次 Sleep 的实测值受系统负载影响，只作对照 */
    QueryPerformanceFrequency(&freq);
    QueryPerformanceCounter(&t1);
    Sleep(50);
    QueryPerformanceCounter(&t2);
    printf("Sleep(50) 实测              = %.1f ms\n",
           (double)(t2.QuadPart - t1.QuadPart) * 1000.0 / (double)freq.QuadPart);

    t0 = GetTickCount();
    Sleep(50);
    t3 = GetTickCount();
    printf("GetTickCount 差值           = %lu ms\n", (unsigned long)(t3 - t0));

    return 0;
}
```

---

## 附录 B：`dbg_launcher.c`（自写 launcher，完整源码）

```c
/* dbg_launcher.c — L6 课堂工具（源码随讲义公开）
 * 用 DEBUG_PROCESS 启动一个子进程并转发调试事件，从而在「不安装调试器」的前提下
 * 让子进程处于被调试状态。只用于观察自写无害样本的检查点，不做任何修改。
 */
#define WIN32_LEAN_AND_MEAN
#define _WIN32_WINNT 0x0601
#include <windows.h>
#include <stdio.h>

int main(int argc, char **argv) {
    STARTUPINFOA si;
    PROCESS_INFORMATION pi;
    DEBUG_EVENT de;
    char cmd[1024];
    setvbuf(stdout, NULL, _IONBF, 0);

    if (argc < 2) {
        printf("usage: dbg_launcher.exe <program>\n");
        return 2;
    }
    /* 演示用：只拼接一个路径，不处理复杂引号与多参数 */
    snprintf(cmd, sizeof cmd, "\"%s\"", argv[1]);

    ZeroMemory(&si, sizeof si);
    si.cb = sizeof si;
    ZeroMemory(&pi, sizeof pi);

    if (!CreateProcessA(NULL, cmd, NULL, NULL, TRUE,
                        DEBUG_PROCESS | DEBUG_ONLY_THIS_PROCESS,
                        NULL, NULL, &si, &pi)) {
        printf("[launcher] CreateProcess failed: %lu\n", (unsigned long)GetLastError());
        return 3;
    }
    printf("[launcher] started pid=%lu as debuggee\n", (unsigned long)pi.dwProcessId);

    for (;;) {
        if (!WaitForDebugEvent(&de, 30000)) {
            printf("[launcher] WaitForDebugEvent timeout\n");
            break;
        }
        if (de.dwDebugEventCode == EXIT_PROCESS_DEBUG_EVENT) {
            printf("[launcher] child exit code = %lu\n",
                   (unsigned long)de.u.ExitProcess.dwExitCode);
        }
        ContinueDebugEvent(de.dwProcessId, de.dwThreadId, DBG_CONTINUE);
        if (de.dwDebugEventCode == EXIT_PROCESS_DEBUG_EVENT) break;
    }

    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    return 0;
}
```

---

## 附录 C：`vmprobe.c`（CPUID 只读探测，完整源码）

```c
/* vmprobe.c — L6 课堂自写无害样本（源码随讲义公开）
 * 读取 CPUID：厂商标识、hypervisor 存在位、hypervisor 厂商串。
 * 只读寄存器，不修改系统、不访问网络。
 */
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <stdio.h>
#include <string.h>

#if defined(_MSC_VER)
#include <intrin.h>
static void cpuid_ex(unsigned leaf, unsigned sub, unsigned r[4]) {
    __cpuidex((int *)r, (int)leaf, (int)sub);
}
#else
#include <cpuid.h>
static void cpuid_ex(unsigned leaf, unsigned sub, unsigned r[4]) {
    __cpuid_count(leaf, sub, r[0], r[1], r[2], r[3]);
}
#endif

int main(void) {
    unsigned r[4];
    char vendor[13] = {0};

    cpuid_ex(0, 0, r);
    memcpy(vendor + 0, &r[1], 4);
    memcpy(vendor + 4, &r[3], 4);
    memcpy(vendor + 8, &r[2], 4);
    printf("CPUID.0  vendor      = %s\n", vendor);
    printf("CPUID.0  max leaf    = 0x%08X\n", r[0]);

    cpuid_ex(1, 0, r);
    printf("CPUID.1  ECX        = 0x%08X\n", r[2]);
    printf("CPUID.1  ECX[31]    = %u  (1 = 检测到 hypervisor)\n", (r[2] >> 31) & 1u);

    if ((r[2] >> 31) & 1u) {
        char hv[13] = {0};
        cpuid_ex(0x40000000u, 0, r);
        /* 叶子 0x40000000 的次序是 EBX、ECX、EDX（与叶子 0 不同） */
        memcpy(hv + 0, &r[1], 4);
        memcpy(hv + 4, &r[2], 4);
        memcpy(hv + 8, &r[3], 4);
        printf("HV       vendor      = %s\n", hv);
        printf("HV       max leaf    = 0x%08X\n", r[0]);
    } else {
        printf("HV       vendor      = (n/a)\n");
    }
    return 0;
}
```

---

## 附录 D：`packdemo.c`（运行时解密 + RWX 演示，完整源码）

```c
/* packdemo.c — L6 课堂自写「迷你壳」演示（源码随讲义公开）
 * 演示三件事：运行时解密一段数据、申请 RWX 内存、把控制流交给非映像内存。
 * 被解密的字节只对应 x64 机器码 "mov eax, 42; ret"，不含任何其他逻辑。
 * 不写文件、不访问网络、不修改系统设置。
 */
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <stdio.h>
#include <string.h>

#define KEY 0x5A
static unsigned char blob[] = { 0xE2, 0x70, 0x5A, 0x5A, 0x5A, 0x99 };
typedef int (*stub_fn)(void);

int main(void) {
    unsigned i;
    DWORD old = 0;
    unsigned char *mem;
    stub_fn fn;

    printf("blob 地址 = %p, 长度 = %u\n", (void *)blob, (unsigned)sizeof blob);
    printf("解密后字节: ");
    for (i = 0; i < sizeof blob; i++) {
        blob[i] ^= KEY;
        printf("%02X ", blob[i]);
    }
    printf("\n");

    mem = (unsigned char *)VirtualAlloc(NULL, 0x1000,
                                        MEM_COMMIT | MEM_RESERVE,
                                        PAGE_EXECUTE_READWRITE);
    if (!mem) {
        printf("VirtualAlloc failed: %lu\n", (unsigned long)GetLastError());
        return 1;
    }
    printf("RWX 区域 = %p（保持 10 秒，供外部观察）\n", (void *)mem);
    Sleep(10000);

    memcpy(mem, blob, sizeof blob);
    if (!VirtualProtect(mem, 0x1000, PAGE_EXECUTE_READ, &old)) {
        printf("VirtualProtect failed: %lu\n", (unsigned long)GetLastError());
        VirtualFree(mem, 0, MEM_RELEASE);
        return 1;
    }
    printf("已改为 RX，原权限 = 0x%08lX\n", (unsigned long)old);

    fn = (stub_fn)(void *)mem;
    printf("调用非映像内存，返回值 = %d\n", fn());

    VirtualFree(mem, 0, MEM_RELEASE);
    return 0;
}
```

> 这段存根只有一个动作：返回 42。它足以演示「运行时解密 → 改权限 → 间接调用」的形状，而不携带任何可复用的攻击逻辑。课堂上请把 `packdemo.exe` 与 `notepad_copy.exe` 对照，理解「行为可疑」与「文件加壳」是两件不同的事。
