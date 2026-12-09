# 恶意代码课 L4 讲义：从代码到行为——下载器、启动器、持久化与注入的静态识别

> 对应教材：*Practical Malware Analysis* 第 11–12 章（行为识别与检测视角）｜90 分钟｜投屏版
>
> 前置：L1–L3 已能读 PE 结构、定位函数、重建结构体、做交叉引用。
>
> 样本政策：本讲**不提供任何真实恶意样本**。实验只使用 Windows 系统自带签名程序（只读复制、不运行）和学员自写无害样本；所有动态实验必须断网并从快照启动。

本讲把视角从「这段代码在干什么」抬到「这个程序在整条攻击链里扮演什么角色」。我们讲四类行为：下载、启动、持久化、注入。重点是**静态识别**：在不上机运行的前提下，用导入表、字符串、命令行、注册表路径和 PE 异常，拼出一条可复核的行为链。

---

## 学习目标

学完本讲，你应当能够：

1. 给定一个 PE 的导入表、字符串和节区特征，判定它更接近「下载器 / 启动器 / 持久化组件 / 注入器」中的哪一类，并写出支持与反对该判定的各两条证据。
2. 画出下载器「取地址 → 落地 → 执行」三段式，并从导入表中指出每一段对应的 API 组合，说明为什么单个 API 不能定论。
3. 列出至少 6 个持久化位置（注册表、服务、计划任务、启动目录、WMI 订阅、COM 劫持等），并说明各自的权限要求与静态线索。
4. 写出进程注入的最小 API 组合，区分「静态候选」与「动态确认」，并对一个误报场景给出替代解释和降级依据。

---

## 本讲定位与产出

L3 解决的是「函数是什么、结构体多大」；L4 解决的是「这些函数串起来要做什么」。两者用的是同一套证据，只是粒度不同：L3 看一条 `mov`，L4 看一组 API 和字符串构成的**行为模式**。

本讲产出两项：

- **行为矩阵**：每个场景一行，列「证据 → 行为类别 → 置信度 → 良性替代解释」；
- **一页检测设计**：把矩阵里置信度最高的一条，翻译成 Sysmon 事件 + Sigma 规则（或 Security 4688 的替代方案）。

注意：本讲不写任何可执行的恶意代码，也不提供样本下载。我们只做识别与检测；「怎么实现」不在课程范围内。

---

## 时间表（90 分钟）

| 时间 | 内容 | 形式 |
|---|---|---|
| 0–5 | 开场：名字会骗人，证据不会 | 讲授 |
| 5–20 | 下载器三段式与 API 组合 | 讲授 + 导入表示例 |
| 20–35 | 落地点、启动器、LOLBins | 讲授 + 字符串示例 |
| 35–52 | 持久化全景（注册表/服务/计划任务/启动目录/COM） | 讲授 + 路径表 |
| 52–68 | 注入五路径与静态指纹 | 讲授 + 伪代码片段（只读） |
| 68–78 | 误报对照与检测工程（Sysmon/Sigma） | 对照表 + 规则片段 |
| 78–86 | 实验讲解与行为矩阵填写 | 演示 |
| 86–90 | 小结、作业、红线 | 讲授 |

---

## 讲稿

### 开场：行为是证据的组合

**关键句｜行为分析先问：这个程序要完成一件事，必须调用哪些系统能力。**

字符串可以加密、拼接、换成无辜的词，但能力绕不开：要下载就得有网络 API，要落地就得写文件，要下次还活着就得碰持久化位置，要钻进别的进程就得内存写入和远程线程。所以本讲固定四类证据：导入表看能力，字符串看意图，命令行看参数，注册表与文件路径看落点。四类证据同向，才叫判定；只有一类，只能叫线索。

### 下载器与落地点

**关键句｜下载器只做三段：取地址、落地、执行。**

取地址常见三组：`URLDownloadToFileA/W` 一步到位；`InternetOpenUrlA`+`InternetReadFile` 走 WinINet；`WinHttpOpen`+`WinHttpConnect`+`WinHttpSendRequest` 走 WinHTTP，更底层、可配代理。落地用 `CreateFileA/W`+`WriteFile`，或让下载 API 直写目标路径。执行交给 `ShellExecuteA/W`、`CreateProcessA/W`、`WinExec`，或转给 `rundll32`、`regsvr32` 这类系统程序。三段缺一段，就要追问：复用、加密，还是混淆？

**关键句｜落地点不是随机的：用户可写、路径不显眼、重启后还在。**

静态先看字符串里的路径模板：`%TEMP%`、`%APPDATA%`、`%LOCALAPPDATA%`、`ProgramData`、`Startup`。再看文件名：伪装系统组件、双扩展名、随机名。再看写入方式：覆盖、追加，还是 NTFS ADS。最后看时间戳：落地后把时间改回系统目录的时间，这种回填本身就是强线索。但落地点只说明「想活下来」，不说明「已经活了」，要结合持久化位置一起看。

**关键句｜启动器的核心不是启动，而是用什么参数、以什么窗口状态、把控制权交给谁。**

`CreateProcessA/W` 看 `lpCommandLine` 和 `dwCreationFlags`：`CREATE_NO_WINDOW`、`CREATE_SUSPENDED`、`DETACHED_PROCESS` 都透露意图。`ShellExecuteA/W` 走文件关联，常见于文档或 URL。`WinExec` 老但短，常出现在体积敏感的小样本里。还有一类把命令交给系统程序，即 LOLBins：`rundll32`、`regsvr32`、`mshta`、`powershell`、`wmic`、`certutil`。它们有签名、在系统目录，单独看完全正常；判断靠父进程、参数形态、落地文件、后续网络四件事的组合。

### 启动与持久化

**关键句｜持久化的本质是「下一次启动时自动回到执行流」。**

最经典的是注册表 `Run`/`RunOnce`：HKCU 不需要管理员，用户登录即触发，出现频率最高；HKLM 需要管理员，但对所有用户生效。服务是第二条：`CreateServiceA/W` 或直接写 `Services` 键，可配开机自启、失败重启。计划任务是第三条：`schtasks /Create`，按登录、时间或事件触发，还能用 SYSTEM 权限跑。启动目录是第四条：把快捷方式或 exe 放进 `Startup`，简单、无注册表痕迹，但容易被终端防护盯上。

**关键句｜进阶位置更隐蔽：WMI 订阅、COM 劫持、IFEO、`AppInit_DLLs`、`Winlogon`。**

WMI 订阅由 `__EventFilter`、`__EventConsumer`、`__FilterToConsumerBinding` 三部分组成，静态会看到 `root\subscription`。COM 劫持改 `HKCU\Software\Classes\CLSID\{...}\InprocServer32`。IFEO 通过 `Image File Execution Options` 下的 `Debugger` 值劫持指定程序。`AppInit_DLLs` 依赖 `LoadAppInit_DLLs`，把 DLL 注入所有加载 user32 的进程。`Winlogon` 的 `Shell`/`Userinit` 改动影响登录流程。这些位置正常软件极少写，出现即高价值线索，但仍要配「谁写的、写了什么」一起判断。

### 注入与检测

**关键句｜注入的目的只有三个：躲检测、借上下文、读内存。**

躲检测是把代码放进「看起来可信」的进程，绕过基于进程名的检查；借上下文是借用目标进程的权限或已建立的会话；读内存是取凭据或配置。常见路径五条：`CreateRemoteThread` 远程线程、`QueueUserAPC` 早鸟 APC、进程镂空、DLL 注入、线程劫持。镂空的步骤是：挂起创建、卸载目标映像、写入新映像、设置上下文、恢复线程。每条路径的 API 序列不同，但都绕不开「打开目标进程、分配或写入内存、改变执行流」这三步。

**关键句｜静态识别注入，看 API 组合与内存权限，不是某一个函数。**

最小组合是 `OpenProcess`（带 `PROCESS_VM_OPERATION`、`PROCESS_VM_WRITE`、`PROCESS_CREATE_THREAD`）+ `VirtualAllocEx`（`PAGE_EXECUTE_READWRITE`）+ `WriteProcessMemory` + `CreateRemoteThread`。镂空多出 `CreateProcess`（`CREATE_SUSPENDED`）、`NtUnmapViewOfSection`、`SetThreadContext`、`ResumeThread`。DLL 注入多出 `GetProcAddress("LoadLibraryA")` 与远程线程的组合。节区也能提示：RWX 节、怪节名、PE 头被抹、导入表极小但代码量很大。但调试器、注入式监控、反作弊、部分安装器也用同样 API；没有动态或内存证据，不能把「疑似」写成「确认」。

**关键句｜误报对照不是走过场。**

四问：签名、路径、父进程、参数。签名看是否有效、签名者是谁；路径看系统目录还是用户可写目录；父进程看是 `explorer`、`services` 还是 `winlogon`；参数看是正常子命令，还是把编码内容塞进 `-enc`。典型对照：`certutil` 既能下载也能做证书管理，`rundll32` 既能加载正常 DLL 也能执行导出函数，`regsvr32` 既能注册控件也能远程加载脚本。它们都签名、都在系统目录，所以「签名等于清白」是错的，「签名等于恶意」也是错的。

**关键句｜检测工程把行为翻译成事件：Sysmon 采集，Sigma 表达，YARA 做文件静态匹配。**

Sysmon 常用事件：1 进程创建、3 网络连接、7 映像加载、8 远程线程、10 进程访问、11 文件创建、13 注册表设置、22 DNS 查询、25 进程篡改。行为矩阵每一行都能映射：下载到 3/22+11，启动到 1，持久化到 13/11，注入到 8/10/25。Sigma 用 `process_creation`、`registry_set`、`image_load` 这类 category，适合跨平台转换；YARA 只做已知字符串或结构的快速筛查。三者不是替代关系：Sysmon 没开的事件看不到，Sigma 写宽了淹没分析师，YARA 写窄了漏变种。

### 报告与边界

**关键句｜报告里每条行为写成「证据—解释—置信度—替代解释」。**

证据具体到哪个导入、哪个字符串、哪个注册表路径、哪条命令行，不写「疑似下载」。解释说明为什么支持该行为，例如 `URLDownloadToFileA`、`%TEMP%` 路径、`ShellExecuteA` 三者同现，构成下载-落地-执行的最小闭环。置信度分三档：确认（动态或内存证据）、高（多条独立静态证据互证）、中低（单一线索）。替代解释必须写：同样证据在正常软件里可能是什么。ATT&CK 技术号是索引，不是结论。

**关键句｜边界先讲清：本讲只做识别与检测，不实现、不传播、不提供样本。**

红线四条：不写可执行恶意代码，不提供真实样本、家族名、哈希或下载地址，不把系统程序改造成攻击工具，不在联网环境跑可疑文件。动态实验必须断网加快照，做完回滚；静态实验只用只读复制和哈希校验。系统程序只复制、不运行，避免 `certutil`、`rundll32` 真的产生副作用。今天带走的不是 API 名字，而是一个流程：导入表和字符串提能力，路径和命令行提意图，持久化位置和注入指纹提链路，误报四问和置信度把结论压稳。作业是行为矩阵加一页检测设计；目标不是「证明它是坏的」，而是「让结论可复核」。

---

## Slide 大纲（20 页）

### S1 课程地图：从「看懂函数」到「看懂行为」

- L1 静态基础、L2 首次运行、L3 函数/结构体、L4 行为链
- 本讲四类行为：下载、启动、持久化、注入
- 产出：行为矩阵 + 一页检测设计
- 方法：四类证据互证，单一线索不定论

### S2 行为分析的证据四件套

- 导入表：程序「能」调用什么
- 字符串：作者「想」做什么
- 命令行：运行时「怎么」传参
- 路径/注册表：落在「哪里」
- 判定 = 至少两类独立证据同向

### S3 下载器：三段式

- 取地址：URL / WinINet / WinHTTP
- 落地：`CreateFile` + `WriteFile` 或下载 API 直写
- 执行：`ShellExecute` / `CreateProcess` / `WinExec`
- 缺一段就要追问：复用、加密还是混淆

### S4 下载 API 组合

- `URLDownloadToFileA/W`：一步到位，最易识别
- `InternetOpenUrl` + `InternetReadFile`：可控请求头/分块
- `WinHttpOpen` → `WinHttpConnect` → `WinHttpSendRequest`：更底层、可配代理
- 单看导入表只能给「能力」，不给「意图」

### S5 落地点与伪装

- 用户可写：`%TEMP%`、`%APPDATA%`、`%LOCALAPPDATA%`、`ProgramData`
- 伪装：系统进程名、双扩展名、随机名、无扩展名
- 写入：覆盖 / 追加 / NTFS ADS
- 时间戳回填是强线索，不是结论

### S6 启动器与命令行

- `CreateProcessA/W`：看 `lpCommandLine` 与 `dwCreationFlags`
- `ShellExecuteA/W`：走文件关联，常见于文档/URL
- `WinExec`：短小，常见于体积敏感样本
- 隐藏窗口、挂起启动、分离进程都是意图信号

### S7 LOLBins：能力与意图

- `rundll32` / `regsvr32` / `mshta` / `powershell` / `wmic` / `certutil`
- 有签名、在系统目录、单看正常
- 判断四问：父进程、参数、落地文件、后续网络
- 本讲只讲识别，不给可执行命令

### S8 持久化全景（一）

- `Run`/`RunOnce`：HKCU 无需管理员，最常见
- 服务：`CreateService` 或直接写 `Services` 键，权限最高
- 计划任务：`schtasks /Create`，登录/时间/事件触发
- 启动目录：简单、无注册表痕迹、易被盯上

### S9 持久化全景（二）

- WMI 订阅：`__EventFilter` + `__EventConsumer` + `Binding`
- COM 劫持：`CLSID\{...}\InprocServer32`
- IFEO：`Image File Execution Options` + `Debugger`
- `AppInit_DLLs` / `Winlogon Shell` / `Userinit`

### S10 注入：目的与五条路径

- 目的：躲检测、借上下文、读内存
- 远程线程：`CreateRemoteThread`
- 早鸟 APC：`QueueUserAPC`
- 镂空：挂起创建 → 卸载映像 → 写入 → 设上下文 → 恢复
- DLL 注入 / 线程劫持：改执行流的两种变体

### S11 注入静态指纹

- 最小组合：`OpenProcess` + `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread`
- 镂空追加：`NtUnmapViewOfSection`、`SetThreadContext`、`ResumeThread`
- 节区异常：RWX、怪节名、PE 头被抹、导入表极小
- 组合只是「疑似」，确认靠动态/内存取证

### S12 误报对照：谁「看起来像」

- 调试器、注入式监控、反作弊、安装器都用相似 API
- 四问：签名、路径、父进程、参数
- 签名 ≠ 清白，签名 ≠ 恶意
- 系统程序被滥用，是「组合」不是「单个文件」

### S13 检测工程：IOC → 行为 → 规则

- IOC 易变，行为较稳，规则要可维护
- 行为矩阵的每一行映射到事件
- 先写「能落地」的规则，再谈覆盖率
- 规则要带 `falsepositives` 与 `level`

### S14 Sysmon 事件映射

- 1 进程创建 / 3 网络连接 / 7 映像加载
- 8 远程线程 / 10 进程访问 / 11 文件创建
- 13 注册表设置 / 22 DNS 查询 / 25 进程篡改
- 下载→3/22+11；启动→1；持久化→13/11；注入→8/10/25

### S15 Sigma / YARA 的边界

- Sigma：跨平台表达检测逻辑，依赖日志源
- YARA：文件/内存静态模式，适合已知结构
- 写宽了淹没，写窄了漏变种
- 本课只在自写样本上写规则

### S16 证据链与置信度

- 每条行为：证据—解释—置信度—替代解释
- 三档：确认 / 高 / 中低
- ATT&CK 是索引，不是结论
- 报告不贴完整可执行命令

### S17 行为矩阵：怎么打分

- 行：场景；列：证据、类别、置信度、替代解释
- 同向证据 ≥2 才升档
- 单一线索一律标「中/低」
- 矩阵是报告骨架，不是装饰

### S18 实验流程

- 只读复制系统程序，不运行
- Linux 侧跑 `inspect_pe.py`、`find_embedded.py`、`strings`
- 有 Sysmon 才查事件，没有就用 4688 或作业纸
- 动态必须断网 + 快照

### S19 报告模板

- 一句话结论 + 置信度
- 证据表（导入/字符串/路径/命令行）
- 行为链图（下载→落地→启动→持久化→注入，按实际裁剪）
- 检测设计一页 + 局限

### S20 红线与复盘

- 不实现、不传播、不提供样本/家族名/哈希/链接
- 系统程序只读复制、不运行
- 动态断网 + 快照 + 回滚
- 复盘：哪条证据最强，哪条是误报

---

## 实验

本讲实验全部**静态**，不运行任何被测程序。系统程序只做只读复制与哈希；若课程安排动态环节，必须断网并从快照启动。

### 实验 0：准备（Windows 分析机）

```powershell
# 只读复制系统程序，不运行
$lab = 'C:\lab\l4'
New-Item -ItemType Directory -Force -Path "$lab\bin" | Out-Null
$bins = 'notepad.exe','certutil.exe','schtasks.exe','rundll32.exe','regsvr32.exe'
foreach ($b in $bins) { Copy-Item "C:\Windows\System32\$b" "$lab\bin\$b" -Force }
Get-FileHash "$lab\bin\*.exe" -Algorithm SHA256 | Format-Table -AutoSize

# 断网声明：以下命令仅用于确认状态，不启动任何被测程序
Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object Name,Status
```

```bash
# 【Linux 分析机】建立工作目录；若与 Windows 不共享目录，用 scp 复制
mkdir -p /lab/l4/bin /lab/l4/out
cd /lab/l4/bin
# scp analyst@windows:/c/lab/l4/bin/*.exe .
ls -l
```

### 实验 A：导入表能力基线（Linux 分析机）

```bash
cd /lab/l4/bin
for f in notepad.exe certutil.exe schtasks.exe rundll32.exe regsvr32.exe; do
  echo "===== $f ====="
  python3 /lab/l4/tools/inspect_pe.py "$f" | sed -n '1,45p'
done
```

要回答：每个程序的导入里，哪些属于「下载/启动/持久化/注入」相关能力？哪些是它的正常职责？把结果填进行为矩阵的「证据」列。

```bash
# 【Linux 分析机】用 objdump 交叉核对节表与导入（不依赖 pefile）
objdump -h /lab/l4/bin/notepad.exe | sed -n '1,14p'
objdump -p /lab/l4/bin/certutil.exe | sed -n '/The Import Tables/,/^$/p' | head -30
```

```text
# 【Windows 分析机｜可选，IDA Free】把 L3 的静态技能接到行为上
# 打开 C:\lab\l3\struct_demo.exe → 切到 Imports → 选中 MessageBoxA → 按 X
# 预期：只有 main 一处调用；再对字符串 "pma-l3-demo" 按 X，应落在 fill_player（未内联时）
```

### 实验 B：字符串线索与误报（Linux 分析机）

```bash
cd /lab/l4/bin
for f in certutil.exe rundll32.exe regsvr32.exe; do
  echo "===== $f ====="
  strings -n 6 "$f" | grep -Ei 'url|download|temp|appdata|programdata|schtask|service|powershell|rundll32|regsvr32' | head -20
done
```

注意：命中越多不等于越可疑。`certutil` 正常就有证书/URL 相关字符串；关键是看「字符串 + 导入 + 命令行」是否指向同一条链路。

### 实验 C：overlay 与嵌入 PE（Windows + Linux）

```powershell
# 【Windows 分析机】造一个阳性对照：把 notepad 追加到自写样本后面
cmd /c copy /b C:\lab\l3\struct_demo.exe+C:\lab\l4\bin\notepad.exe C:\lab\l4\out\overlay_demo.exe
Get-Item C:\lab\l4\out\overlay_demo.exe | Select-Object Length
```

```bash
# 【Linux 分析机】检测 overlay 和嵌入的 PE 头
cd /lab/l4/out
python3 /lab/l4/tools/find_embedded.py overlay_demo.exe
# 预期：overlay 约 360448 字节，并在 offset 0x4000 报一个 overlay 内的 PE 候选
```

```powershell
# 清理阳性对照，不留在实验目录
Remove-Item C:\lab\l4\out\overlay_demo.exe -Force
```

### 实验 D：Sysmon / Sigma（Windows 分析机，条件执行）

```powershell
# 有 Sysmon 才查；没有就跳过，改用 Security 4688 或作业纸
Get-Service Sysmon64 -ErrorAction SilentlyContinue | Select-Object Name,Status
if (Get-Service Sysmon64 -ErrorAction SilentlyContinue) {
  Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 50 |
    Where-Object Id -in 1,3,8,10,11,13,22 |
    Select-Object TimeCreated,Id,@{n='Msg';e={$_.Message.Substring(0,[Math]::Min(160,$_.Message.Length))}}
} else {
  '未安装 Sysmon：本实验改用 4688 或作业纸，不安装新组件。'
}
```

Sigma 规则只写「检测表达」，不写可执行命令；示例（教学用，`level: low`，必须写误报）：

```yaml
title: 可疑启动器命令行（教学示例）
status: experimental
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith:
      - '\rundll32.exe'
      - '\regsvr32.exe'
    CommandLine|contains:
      - '/i:'
  condition: selection
falsepositives:
  - 软件安装与控件注册
level: low
```

### 实验 E：YARA / strings 在自写样本上（Linux 分析机）

```bash
# 只用 L3 自写样本，不碰真实恶意文件
cat > /lab/l4/out/struct_demo.yar <<'EOF'
rule PMA_L4_StructDemo_String
{
    strings:
        $a = "pma-l3-demo" ascii
    condition:
        $a
}
EOF

if command -v yara >/dev/null 2>&1; then
  yara -r /lab/l4/out/struct_demo.yar /lab/l3/struct_demo.exe
else
  echo "未安装 yara，用等价静态检查代替（不安装新工具）："
  grep -a -c 'pma-l3-demo' /lab/l3/struct_demo.exe
fi
```

### 实验 F：行为矩阵（作业纸，不跑命令）

| 场景 | 关键证据 | 行为类别 | 置信度 | 良性替代解释 |
|---|---|---|---|---|
| 1. `certutil.exe` 出现 `urlcache` 字样 | 字符串 + 签名 + 系统路径 | 下载（候选） | 中 | 证书/CRL 管理 |
| 2. `rundll32.exe` 带一个导出函数名 | 命令行 + 父进程未知 | 启动（候选） | 中 | 正常 DLL 调用 |
| 3. 自写样本写 `HKCU\...\Run` | 注册表路径字符串 | 持久化（高） | 高 | 用户自启软件 |
| 4. 导入 `OpenProcess`+`VirtualAllocEx`+`CreateRemoteThread` | 导入组合 | 注入（疑似） | 中 | 调试器/监控/反作弊 |
| 5. PE 末尾有 overlay 且含 PE 头 | 文件结构 | 打包/释放（高） | 高 | 安装器/自解压 |
| 6. 字符串含 `%TEMP%` + `WinHttp` + `ShellExecute` | 三类证据同向 | 下载-落地-执行 | 高 | 更新器 |

### 实验验收

- 行为矩阵 6 行填满，每行至少 2 条证据、1 条替代解释；
- 一页检测设计：1 条 Sigma 规则（含 `falsepositives`、`level`）+ 对应 Sysmon 事件 ID；
- 一段 200 字以内说明：你差点误判的一个场景，是什么证据把你拉回来的；
- 报告只写自写样本与系统程序的 SHA-256，**不提交 exe，不贴完整可执行命令**。

---

## 测验

1. 下载器的三段式是什么？各举一组对应 API。
答案：取地址（`URLDownloadToFile` 或 `WinHttpOpen`+`WinHttpSendRequest`）→ 落地（`CreateFile`+`WriteFile`）→ 执行（`ShellExecute` 或 `CreateProcess`）。

2. 为什么 `HKCU\...\Run` 比 HKLM 下的服务更常被用作持久化位置？
答案：不需要管理员权限、用户登录即触发、失败不影响系统启动，成本最低。

3. 进程注入的最小 API 组合是哪四个？静态看到这四个能否直接定论？
答案：`OpenProcess` + `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread`；不能定论，调试器、注入式监控、反作弊也会用，需动态或内存证据。

4. 一个签名有效、位于 `System32` 的 `rundll32.exe` 收到一条陌生命令行，你应该用哪四问判断？
答案：签名（是否有效、签名者）、路径（系统目录还是用户可写）、父进程（谁启动）、参数（正常导出函数还是异常内容）；再看落地文件与后续网络。

5. 把行为映射到 Sysmon：进程创建、网络连接、远程线程、注册表设置分别是哪个事件 ID？
答案：1、3、8、13。

---

## 评分表

| 维度 | 权重 | 优秀（90–100） | 合格（70–89） | 不合格（<70） |
|---|---|---|---|---|
| 学习目标达成 | 20% | 四类行为均能给出证据链与置信度 | 三类清楚，一类含糊 | 只会背 API 名 |
| 行为矩阵 | 25% | 6 行完整，证据 ≥2 条/行，替代解释合理 | 4–5 行完整 | 少于 4 行或只有结论 |
| 实验执行 | 20% | 命令可复现，结果与预期一致，清理干净 | 基本可复现，个别步骤需提示 | 跑不通或残留阳性对照 |
| 检测设计 | 20% | Sigma 可落地，误报与事件 ID 对应准确 | 规则可用但误报未写 | 规则写死或无可执行逻辑 |
| 安全与规范 | 15% | 全程只读/断网/快照，无样本外传 | 有小瑕疵但可纠正 | 运行可疑文件或贴可执行命令 |

---

## 常见坑与讲师备注

- **把导入表当结论**：`URLDownloadToFile` 只说明「能下载」，不说明「下载了恶意内容」。必须配字符串、路径、命令行。
- **把签名当清白**：系统签名程序被滥用是常态；签名只回答「谁编译的」，不回答「用来干什么」。
- **把 strings 命中当 IOC**：字符串可以加密、拼接、误导；命中多不等于恶意，命中少不等于干净。
- **忽略位数与运行时**：32/64 位、.NET/Go/Rust 的导入表形态差异很大；先确认运行时，再谈 API 组合。
- **静态当动态**：注入的「疑似」不能写成「确认」；没有内存/动态证据就降档。
- **规则写太宽**：`rundll32` 单命中会淹没分析师；至少加参数或父进程条件，并写 `falsepositives`。
- **讲师备注**：L4 全程不运行系统程序，避免 `certutil`/`rundll32` 产生真实副作用；若学员问「怎么实现」，明确拒绝并转回识别方法。

---

## 安全与合规

- 本讲不提供真实恶意样本、家族名、样本哈希或可下载地址；示例只用系统签名程序和自写无害 PE。
- 系统程序只做只读复制与哈希，不执行；实验目录实验后清理，阳性对照不留在机器上。
- 任何动态环节必须断网（禁用虚拟网卡或物理断网）并从干净快照启动，结束回滚。
- 不实现注入、下载、持久化等攻击代码；不把系统程序改造成攻击工具；报告不贴完整可执行命令。
- 分析产物不上传第三方、不发公开仓库；提交前复查无密钥、无内网信息、无样本。

---

## 附录 A：两个辅助脚本

`pefile` 在 L3 环境已装（2024.8.26），本讲不新装；若某台机器没有，实验 A/C 改用 `objdump -x` 与 `python3 -c` 的等价检查。

```python
# inspect_pe.py —— 放在 /lab/l4/tools/inspect_pe.py
import sys, pefile

path = sys.argv[1]
pe = pefile.PE(path)
print("machine   ", hex(pe.FILE_HEADER.Machine))
print("subsystem ", pe.OPTIONAL_HEADER.Subsystem)
print("imagebase ", hex(pe.OPTIONAL_HEADER.ImageBase))
print("entry     ", hex(pe.OPTIONAL_HEADER.AddressOfEntryPoint))
print("sections:")
for s in pe.sections:
    name = s.Name.rstrip(b"\x00").decode(errors="replace")
    flags = []
    if s.Characteristics & 0x80000000: flags.append("W")
    if s.Characteristics & 0x20000000: flags.append("X")
    print("  %-8s va=%08x vs=%08x raw=%08x ent=%.2f %s" % (
        name, s.VirtualAddress, s.Misc_VirtualSize, s.SizeOfRawData,
        s.get_entropy(), "".join(flags) or "R"))
print("imports:")
if hasattr(pe, "DIRECTORY_ENTRY_IMPORT"):
    for e in pe.DIRECTORY_ENTRY_IMPORT:
        names = [i.name.decode(errors="replace") if i.name else "ord%d" % i.ordinal for i in e.imports]
        print("  %-16s %s" % (e.dll.decode(errors="replace"), ", ".join(names[:12])))
else:
    print("  (none)")
```

```python
# find_embedded.py —— 放在 /lab/l4/tools/find_embedded.py
import sys, struct, os, pefile

path = sys.argv[1]
size = os.path.getsize(path)
data = open(path, "rb").read()
pe = pefile.PE(path, fast_load=True)
last = 0
for s in pe.sections:
    last = max(last, s.PointerToRawData + s.SizeOfRawData)

print("file      :", path)
print("size      :", size)
print("sect end  :", last)
print("overlay   :", max(0, size - last))
print("PE candidates:")
for i in range(0, len(data) - 0x40):
    if data[i:i+2] != b"MZ":
        continue
    e = struct.unpack_from("<I", data, i + 0x3c)[0]
    if 0 < e < 0x1000 and i + e + 4 <= len(data) and data[i+e:i+e+4] == b"PE\x00\x00":
        where = "header" if i == 0 else ("overlay" if i >= last else "section")
        print("  offset 0x%x  (%s)" % (i, where))
```

两个脚本都只读取文件，不执行、不写目标文件；实验 C 的阳性对照只在 `/lab/l4/out` 生成，实验结束删除。
