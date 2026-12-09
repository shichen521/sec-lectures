## 学习目标

见本讲开头「学习目标」小节。

# 恶意代码课 L2 讲义：隔离环境与无害样本的首次动态观察

> 对应 PMA 第 2 章（虚拟机的搭建与配置）+ 第 3 章（基础动态分析）｜90 分钟｜投屏版
> 前置：L1「静态分析的第一小时」｜本讲首次**运行**二进制
> 样本政策：只运行**讲师自写、源码公开**的无害 PE；不运行任何下载的、他人的、来源不明的二进制
> 网络政策：Guest **无互联网路由**；host-only 仅用于宿主抓包与文件传输

---

## 0. 先读：本讲的安全边界

这门课从 L1 到结课，样本只有两类：

1. **系统自带、已签名的程序副本**（如 `notepad.exe`），用于建立「正常长什么样」的基线；
2. **讲师自写、源码在本讲义里的无害 PE**（`hello_gui.exe` / `file_only.exe`），用于第一次动态观察。

**没有第三类。** 本讲义不包含、不链接、不提供任何真实恶意样本，也不提供任何真实家族的样本哈希。课堂上不下载样本，不安装来源不明的工具，不把实验机接入互联网。

本讲允许「双击」，但只允许双击 `C:\lab\hello_gui.exe`——一个弹 MessageBox、写一个临时文件、创建一个命名互斥量的程序。它没有网络代码、没有持久化、没有提权、没有注入。你要观察的，是「一个已知无害的程序在系统里留下什么痕迹」，从而学会在真正面对未知样本时，知道该看哪里、怎么留证据、怎么回滚。

> **与 PMA 原文的差异（重要）**：PMA 第 2 章会讲「让恶意代码连接互联网」，第 3 章会讲在线沙箱与样本上传。本课程**刻意不做这两件事**：不接外网、不上传样本、不用在线沙箱。替代方案是 host-only + 本地阳性对照 + 自写样本。原因：教学不需要真实 C2，任何一次真实外联都可能造成真实损害或数据泄露。

---

## 1. 学习目标（可验证）

学完本讲，你应当能：

1. 从零搭出一台「可回滚、无外网、共享只读」的 Windows 分析 VM，并通过 6 项连通性/隔离性检查。
2. 独立完成一次闭环：`快照 → 传样本 → 算哈希 → 抓基线 → 运行 → 观察 → 导出证据 → 回滚`。
3. 用 Process Monitor 回答「它碰了哪些文件/注册表」，用 Process Explorer 回答「它的进程树、模块、句柄是什么」，用 Wireshark 回答「它有没有外联」。
4. 说清「没有流量」要成立，必须满足哪四个条件（抓包点、阳性对照、覆盖窗口、流量归属）。
5. 产出 6 类证据：哈希记录、ProcMon 事件、ProcExp 截图、pcap、时间线、结论。

---

## 2. 时间表（90 分钟）

| 分钟 | 内容 | 形式 | 对应页 |
|---|---|---|---|
| 0–08 | 回顾 L1；今天为什么允许运行；安全边界 | 讲述 | P1–P2 |
| 08–20 | 威胁模型：分析机为什么会失守 | 讲述 + 讨论 | P3 |
| 20–40 | 搭环境：host-only、快照、隔离四件套、检查清单 | 现场配置 | P4–P7 |
| 40–52 | 自写样本：源码、编译、哈希、传入 Guest | 现场编译 | P8–P9 |
| 52–72 | 第一次观察：基线 → ProcMon → ProcExp | 现场运行 | P10–P12 |
| 72–82 | Wireshark：阳性对照与「零外联」结论 | 现场抓包 | P13 |
| 82–90 | 证据归档、回滚、讲评、作业 | 收尾 | P14 |

> 讲师可按学员基础压缩 P3（威胁模型）到 5 分钟，把时间让给 P11–P12 的工具实操。不要压缩 P7（隔离检查）和 P14（回滚）。

---

## 3. 威胁模型：分析机为什么会失守

运行样本前，先假设「它想逃出去」。逃逸路径不止一条：

| 路径 | 后果 | 本讲控制 |
|---|---|---|
| 样本直接执行 | 加密/窃密/改配置 | 只用自写无害样本；快照可回滚 |
| 共享目录可写 | 改写宿主文件、投递到宿主 | 默认关闭共享；必须用时只读；优先 ISO |
| 剪贴板/拖放 | 把可执行内容带到宿主 | Guest Isolation 两项全关 |
| USB/外设 | 跨机传播 | 关闭自动连接；课堂上不插 U 盘 |
| 网络 | 下载第二阶段、外传数据、被 C2 控制 | 只留 host-only，无网关、无 DNS |
| VM 逃逸漏洞 | 从 Guest 打到宿主 | 宿主补丁最新；不训练漏洞利用；实验后回滚 |
| 时间同步 | 样本检测「时间异常」；证据时间线错乱 | 关闭 VMware Tools 时间同步，记录真实时间 |
| 证据外带 | 日志本身带敏感信息 | 只导出文本/截图/pcap；导出前脱敏 |

**一句话**：隔离不是「装个虚拟机」，而是「每一条能进出的通道都被点名，并且有对应的关闭动作」。

---

## 4. 搭环境（20 分钟）

### 4.1 硬件与软件

| 项 | 最低 | 建议 | 说明 |
|---|---|---|---|
| 宿主内存 | 8 GB | 16 GB+ | 同时跑 VM、Wireshark、投屏 |
| 磁盘 | 80 GB 空闲 | 120 GB+ | 快照很占空间 |
| CPU | 4 核 | 8 核 | 开启 VT-x/AMD-V |
| Hypervisor | VMware Workstation Player | Workstation Pro / VirtualBox 7 | 需要快照与 `vmrun` 时选 Pro |
| Guest | Windows 10 x64 | Win10 22H2 评估版 | 授权镜像；不要用生产机 |
| Guest 规格 | 2 vCPU / 4 GB / 60 GB | 4 vCPU / 8 GB / 80 GB | 磁盘用「单个文件」便于快照 |

> 本讲义以 **VMware Workstation** 为主；VirtualBox 用户在 4.5 节看替代命令。所有「宿主」命令都在物理机的 PowerShell 里执行，不在 Guest 里执行。

### 4.2 Guest 基线配置

装好 Guest 后，先做一次「基线镜像」，再做实验：

1. 安装 VMware Tools；安装 Sysinternals Suite、Wireshark（含 Npcap）、Python 3、7-Zip、CFF Explorer（可选）、MinGW 或 Visual Studio Build Tools（用于现场编译）。
2. **暂停** Windows Update（设置 → 暂停 7 天），关闭睡眠/休眠，关闭 OneDrive 同步。
3. Defender：**不要整机关闭**。只给实验目录加排除：`Add-MpPreference -ExclusionPath 'C:\lab'`；并说明「这是为了减少误报与扫描噪声，不是为了让样本免检」。
4. 关闭「同步 guest 时间」：VM 设置 → Options → VMware Tools → 取消勾选；或在 Guest 执行：
   ```powershell
   & 'C:\Program Files\VMware\VMware Tools\VMwareToolboxCmd.exe' timesync disable
   ```
5. 建实验目录 `C:\lab\`、证据目录 `C:\lab\evidence\`、构建目录 `C:\lab\build\`。
6. 拍第一个快照 `base-clean`（关机状态拍，体积小）。

### 4.3 网络：只留 host-only

**VM 设置 → Network Adapter → 选 Host-only（VMnet1）**；删除 NAT、Bridged、仅主机的第二块网卡。

Guest 内设置静态地址（`ncpa.cpl` → IPv4 属性）：

| 项 | 值 |
|---|---|
| IP | `192.168.56.10` |
| 掩码 | `255.255.255.0` |
| 网关 | **留空** |
| DNS | **留空**（或 `127.0.0.1`） |

宿主侧确认 VMnet1 是 `192.168.56.1/24`：

```powershell
# 【宿主机】
Get-NetIPAddress -AddressFamily IPv4 | Where-Object InterfaceAlias -like '*VMnet1*'
```

Guest 侧六项检查：

```powershell
# 【Windows 分析机（Guest）】
ipconfig /all
Get-NetRoute -DestinationPrefix '0.0.0.0/0' -ErrorAction SilentlyContinue   # 应无默认路由
Test-NetConnection 8.8.8.8 -Port 443 -InformationLevel Quiet                # 应为 False
Resolve-DnsName example.com -ErrorAction SilentlyContinue                   # 应无结果
Test-NetConnection 192.168.56.1 -InformationLevel Quiet                     # 宿主可达（可能被防火墙拦）
Get-NetFirewallProfile | Select-Object Name,Enabled                         # 记录状态
```

> 第 5 项失败不一定是网络没通，可能是宿主防火墙拦了 ICMP。用 4.4 的 HTTP 阳性对照做最终确认。

### 4.4 隔离四件套

1. **共享目录**：VM 设置 → Options → Shared Folders → **Disabled**。必须传文件时，优先用 `vmrun copyFileFromHostToGuest`（4.6 节）；如果非要用共享目录，勾选 **Read-only**，并且不要在共享目录里双击任何东西。
2. **剪贴板与拖放**：Options → Guest Isolation → 取消 `Enable copy and paste` 与 `Enable drag and drop`。
3. **USB**：VM 设置 → USB Controller → 取消 `Automatically connect new USB devices`；课堂上不插 U 盘。
4. **时间同步**：见 4.2 第 4 条；证据时间线以宿主时钟为准，Guest 时钟只作参考。

### 4.5 快照策略（VMware）

| 快照名 | 时机 | 用途 |
|---|---|---|
| `base-clean` | 装完 OS、未装工具 | 最干净的回落点 |
| `base-tools` | 装完工具、未放样本 | **每次实验的起点** |
| `run-<日期>-<序号>` | 运行前可选 | 单次实验的中间点 |

```powershell
# 【宿主机】快照与回滚（路径按实际改）
$vmrun = 'C:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe'
$vmx   = 'C:\VMs\Win10-Analysis\Win10-Analysis.vmx'

& $vmrun -T ws list
& $vmrun -T ws snapshot        $vmx base-tools
& $vmrun -T ws revertToSnapshot $vmx base-tools
& $vmrun -T ws start           $vmx nogui
```

> VirtualBox 替代：`VBoxManage snapshot "<vm>" take base-tools`、`VBoxManage snapshot "<vm>" restore base-tools`。VirtualBox 的 host-only 网卡默认是 `192.168.56.1/24`，与本讲义一致。

**纪律**：每轮实验结束，先导出证据，再 `revertToSnapshot base-tools`。不要在一个「跑过样本」的 Guest 上继续第二轮。

### 4.6 传文件：进来与出去

```powershell
# 【宿主机】把编译好的样本传进 Guest（需 VMware Tools 与 Guest 账号）
& $vmrun -T ws -gu lab -gp '<Guest密码>' copyFileFromHostToGuest $vmx `
  'C:\lab\build\hello_gui.exe' 'C:\lab\hello_gui.exe'

# 【宿主机】实验后把证据从 Guest 取出（先取证据，再回滚）
& $vmrun -T ws -gu lab -gp '<Guest密码>' copyFileFromGuestToHost $vmx `
  'C:\lab\evidence\run1.pml' 'C:\evidence\20261209-2120_run1.pml'
```

> 密码不要写进讲义、脚本或截图；课堂用一次性口令，课后改掉。`copyFileFromGuestToHost` 只复制指定文件，不是共享目录，不会给样本一个可写的宿主通道。

### 4.7 环境验收清单（6 项，全过才开跑）

- [ ] Guest 只有 Host-only 网卡，无默认网关、无 DNS
- [ ] `ping 8.8.8.8` / `Resolve-DnsName` 失败；宿主 `192.168.56.1` 可达（或 HTTP 阳性对照可通）
- [ ] 共享目录关闭（或只读）；剪贴板、拖放关闭；USB 自动连接关闭
- [ ] 时间同步关闭；Guest 时间与宿主误差 < 2 分钟（手动校准一次）
- [ ] `base-tools` 快照存在，`vmrun list` 能看到 VM 状态
- [ ] 证据目录 `C:\lab\evidence\` 可写；样本哈希已记录

---

## 5. 样本：自写无害 PE（40–52 分钟）

### 5.1 设计意图

这个程序只做三件可观察、无害的事：

1. 弹一个 MessageBox（UI 行为，便于确认「它真的运行了」）；
2. 往 `%TEMP%` 写一个文本文件（文件行为，ProcMon 可精确捕获）；
3. 创建一个命名互斥量 `PMA_L2_DEMO_MUTEX`（对象行为，Process Explorer 可查句柄）。

它**没有**：网络、注册表写入、服务、计划任务、提权、注入、持久化、自删除。源码全部公开，编译产物可复现（哈希可能因时间戳不同而变化，见 5.4）。

### 5.2 源码 `hello_gui.c`

```c
#include <windows.h>

static void write_note(void) {
    char path[MAX_PATH];
    DWORD n = GetTempPathA(MAX_PATH, path);
    const char *name = "pma_l2_note.txt";

    if (n == 0 || n + lstrlenA(name) + 1 >= MAX_PATH) {
        return;
    }
    lstrcatA(path, name);

    HANDLE h = CreateFileA(path, GENERIC_WRITE, 0, NULL,
                           CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (h != INVALID_HANDLE_VALUE) {
        const char *msg = "written by pma-l2 harmless sample\r\n";
        DWORD written = 0;
        WriteFile(h, msg, (DWORD)lstrlenA(msg), &written, NULL);
        CloseHandle(h);
    }
}

int main(void) {
    HANDLE mutex = CreateMutexA(NULL, FALSE, "PMA_L2_DEMO_MUTEX");

    MessageBoxA(NULL,
        "Harmless sample built in class.\nNo network. No persistence.",
        "PMA Lab L2", MB_OK | MB_ICONINFORMATION);

    write_note();

    if (mutex != NULL) {
        CloseHandle(mutex);
    }
    return 0;
}
```

### 5.3 变体 `file_only.c`（用于无人值守抓包）

去掉 MessageBox，加 `Sleep(20000)`，让进程存活足够长，方便 ProcMon/ProcExp 观察：

```c
#include <windows.h>

int main(void) {
    HANDLE mutex = CreateMutexA(NULL, FALSE, "PMA_L2_DEMO_MUTEX");
    char path[MAX_PATH];
    DWORD n = GetTempPathA(MAX_PATH, path);
    const char *name = "pma_l2_note.txt";

    if (n > 0 && n + lstrlenA(name) + 1 < MAX_PATH) {
        lstrcatA(path, name);
        HANDLE h = CreateFileA(path, GENERIC_WRITE, 0, NULL,
                               CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
        if (h != INVALID_HANDLE_VALUE) {
            const char *msg = "written by pma-l2 harmless sample\r\n";
            DWORD written = 0;
            WriteFile(h, msg, (DWORD)lstrlenA(msg), &written, NULL);
            CloseHandle(h);
        }
    }

    Sleep(20000);

    if (mutex != NULL) {
        CloseHandle(mutex);
    }
    return 0;
}
```

### 5.4 编译（两套机器，任选其一）

```powershell
# 【Windows 分析机】MSVC（Developer Command Prompt）
cl /nologo /W3 hello_gui.c user32.lib
cl /nologo /W3 file_only.c user32.lib

# 【Windows 分析机】MinGW
gcc -O0 -Wall -o hello_gui.exe hello_gui.c -luser32
gcc -O0 -Wall -o file_only.exe file_only.c -luser32
```

```bash
# 【Linux 分析机】交叉编译（产物给 Windows 跑）
sudo apt install gcc-mingw-w64-x86-64        # 仅分析机，首次准备
x86_64-w64-mingw32-gcc -O0 -Wall -o hello_gui.exe hello_gui.c -luser32
x86_64-w64-mingw32-gcc -O0 -Wall -o file_only.exe file_only.c -luser32
file hello_gui.exe
```

> 不要加 `-s`（strip），否则 `strings` 看不到提示语，教学效果减半。可以额外编译一个 `-O2 -s` 版本做对比，说明「strip 后字符串少，但导入表仍在」。

### 5.5 哈希与静态预检（运行前必做）

```powershell
# 【Windows 分析机】
Get-FileHash .\hello_gui.exe -Algorithm SHA256
pe-info .\hello_gui.exe
```

```bash
# 【Linux 分析机】
sha256sum hello_gui.exe
strings -n 6 hello_gui.exe | grep -E 'PMA|Temp|mutex'
```

**静态预检要确认两件事**：

1. 导入表只有 `KERNEL32.dll`、`USER32.dll`（可能还有 `api-ms-win-*` 转发），**没有** `WS2_32`/`WININET`/`WINHTTP`；
2. 字符串里只有我们写的那几条，没有 URL、IP、注册表 `Run` 键。

这一步是「运行前的反证」：如果导入表出现网络 DLL，就说明编译进了不该有的东西，停止运行，先查源码与构建参数。

### 5.6 哈希留痕与传入 Guest

`lab-log.csv` 建议字段：

```csv
timestamp,sample,sha256,size,source,snapshot,operator,notes
2026-12-09T21:10:00+08:00,hello_gui.exe,<运行Get-FileHash后填入>,<字节数>,self-built,base-tools,<姓名>,first run
```

流程：

1. 在构建机算一次 SHA-256，记入 `lab-log.csv`；
2. 传入 Guest 后，在 Guest 再算一次，**两次一致才继续**；
3. 不一致就停止：可能传输出错、被 AV 改写、或传错文件。

```powershell
# 【Windows 分析机（Guest）】
Get-FileHash C:\lab\hello_gui.exe -Algorithm SHA256
Get-Item C:\lab\hello_gui.exe | Select-Object Length,LastWriteTime
```

---

## 6. 第一次动态观察（52–82 分钟）

### 6.1 先抓基线，再跑样本

**基线**：不运行样本，让系统空转 2 分钟，用同一套工具记录「正常噪声」。没有基线，你无法区分「样本行为」和「Windows 自己在干活」。

```powershell
# 【Windows 分析机（Guest）】ProcMon 基线，2 分钟后自动停止
& 'C:\Tools\Procmon64.exe' /AcceptEula /Quiet /Minimized /BackingFile C:\lab\evidence\baseline.pml
Start-Sleep -Seconds 120
& 'C:\Tools\Procmon64.exe' /Terminate
```

```powershell
# 【宿主机】Wireshark 基线，抓 60 秒
& 'C:\Program Files\Wireshark\dumpcap.exe' -D
& 'C:\Program Files\Wireshark\dumpcap.exe' -i <VMnet1编号> -w C:\lab\evidence\baseline.pcapng -a duration:60
```

基线要记录三件事：哪些进程在写文件、哪些注册表键被反复读、有没有广播/ARP 噪声。讲课时把基线投屏，让学员先习惯「噪声长什么样」。

### 6.2 Process Monitor：回答「碰了什么」

启动捕获 → 运行样本 → 停止 → 保存。推荐用命令行固定捕获窗口：

```powershell
# 【Windows 分析机（Guest）】
& 'C:\Tools\Procmon64.exe' /AcceptEula /Quiet /Minimized /BackingFile C:\lab\evidence\run1.pml
Start-Process C:\lab\hello_gui.exe
Start-Sleep -Seconds 30          # MessageBox 未点时进程仍存活；点掉后继续观察
& 'C:\Tools\Procmon64.exe' /Terminate
```

**过滤器**（GUI）：

1. `Filter → Filter...`；
2. 第一行：`Process Name` `is` `hello_gui.exe` → `Include`；
3. 勾选 `Drop Filtered Events`，减少噪声；
4. 需要看子进程时，再加 `Process Name` `is` `conhost.exe`（控制台窗口）。

**看什么**（按优先级）：

| 观察点 | 预期事件 | 说明 |
|---|---|---|
| 进程启动 | `Process Start`，Path 为 `C:\lab\hello_gui.exe` | 记录父进程（explorer / cmd / powershell） |
| 模块加载 | `Load Image`：`ntdll.dll`、`kernel32.dll`、`user32.dll`、`gdi32.dll` | 异常路径/异常 DLL 是信号 |
| 互斥量 | ProcMon **通常不记录**命名对象；不要在这里找 | 用 ProcExp 的 `Find Handle`（Ctrl+F）确认 |
| 临时文件 | `CreateFile` / `WriteFile` / `CloseFile`，Path 为 `%TEMP%\pma_l2_note.txt`，Result `SUCCESS` | 本讲最确定的「信号」 |
| 注册表 | 可能读到 `HKCU\Control Panel\Desktop` 等 UI 相关键 | 属正常 UI 初始化，不要过度解读 |
| 进程退出 | `Process Exit` | 与开始时间配对，算存活时长 |

**保存证据**：`File → Save`，先存 `.pml`（可复查），再导出 `.csv`（可 grep）。CSV 建议只保留 `Time of Day, Process Name, PID, Operation, Path, Result, Detail` 七列。

### 6.3 Process Explorer：回答「它是谁、拿了什么」

```powershell
# 【Windows 分析机（Guest）】
& 'C:\Tools\procexp64.exe' /accepteula
```

| 视图/动作 | 看什么 | 结论示例 |
|---|---|---|
| 进程树 | 父进程是谁；有没有异常子进程 | 父进程 `explorer.exe`，无子进程 |
| `Properties → Image` | 完整路径、命令行、版本信息、签名 | 自写样本无签名，路径在 `C:\lab` |
| `Properties → Strings` | 内嵌字符串（与 `strings` 对照） | 看到 `PMA Lab L2` 与提示语 |
| `Properties → TCP/IP` | 是否有监听/连接 | **应无任何条目** |
| `Lower Pane → DLLs` | 加载了哪些模块 | `user32`/`gdi32` 符合 UI 行为 |
| `Lower Pane → Handles` | 文件、互斥量、事件 | 找到 `pma_l2_note.txt` 与 `PMA_L2_DEMO_MUTEX` |
| `Find → Find Handle`（Ctrl+F） | 按名字搜句柄 | 搜 `PMA_L2_DEMO_MUTEX` 应命中该进程 |

> **不要点** `Check VirusTotal.com`：离线 VM 上会失败；更重要的是，未经授权把样本或哈希上传第三方平台，违反本课程的安全政策。想看多引擎结果，用「讲师事先准备的、已脱敏的离线报告」代替。

### 6.4 Wireshark：回答「有没有外联」

**抓包点**：宿主机的 VMnet1 网卡（推荐），或 Guest 内装 Npcap 后抓「本地连接」。宿主抓包不污染 Guest，也不需要给 Guest 装驱动。

```powershell
# 【宿主机】列出网卡，找到 VMnet1 的编号
& 'C:\Program Files\Wireshark\dumpcap.exe' -D

# 抓 60 秒
& 'C:\Program Files\Wireshark\dumpcap.exe' -i <VMnet1编号> -w C:\lab\evidence\run1.pcapng -a duration:60
```

**先做阳性对照（关键教学点）**：在宣布「样本没有外联」之前，必须证明「这条链路本来能看见流量」。

```powershell
# 【宿主机】起一个只绑定 host-only 地址的静态文件服务（不接互联网）
python -m http.server 8000 --bind 192.168.56.1
# 若宿主没有 Python：npx http-server -a 192.168.56.1 -p 8000

# 如被防火墙拦截，临时放行（先看网卡属于 Private 还是 Public；课后删除）
Get-NetConnectionProfile
New-NetFirewallRule -DisplayName 'PMA-L2-HTTP-8000' -Direction Inbound -Protocol TCP -LocalPort 8000 -Action Allow -Profile Private,Public
```

```powershell
# 【Windows 分析机（Guest）】人工发起一次 HTTP 请求，制造「已知流量」
Invoke-WebRequest http://192.168.56.1:8000/ -UseBasicParsing | Select-Object StatusCode
```

在 Wireshark 里应看到 `192.168.56.10 → 192.168.56.1:8000` 的 TCP 三次握手与 HTTP GET。**看到这条，才说明抓包点、路由、防火墙都正确。** 然后把服务停掉、防火墙规则删掉：

```powershell
# 【宿主机】
Remove-NetFirewallRule -DisplayName 'PMA-L2-HTTP-8000'
```

**再做样本抓包**：重新开始捕获，运行 `hello_gui.exe`（或 `file_only.exe`），保持 60 秒。分析：

```powershell
# 【宿主机】或【Linux 分析机】均可读 pcap
tshark -r C:\lab\evidence\run1.pcapng -q -z io,phs
tshark -r C:\lab\evidence\run1.pcapng -q -z conv,ip
tshark -r C:\lab\evidence\run1.pcapng -Y "ip.addr == 192.168.56.10"
```

**预期结果**：样本自身产生的包为 **0**；可能看到 ARP/广播等背景噪声。把「0」写成结论时，必须同时写四个前提：

1. 抓包点在 VMnet1（正确链路）；
2. 阳性对照成功（链路可见）；
3. 捕获覆盖了样本完整生命周期（启动到退出 + 余留 10 秒）；
4. 过滤条件按 Guest IP/进程时间窗归属（背景流量已排除）。

四条缺一条，「零外联」就只能写成「本次捕获未见外联」，不能写成「样本没有网络能力」。后者要靠静态导入表 + 代码/字符串共同支持。

### 6.5 证据表（课堂填写模板）

| 时间 | 来源 | 事件 | 归属 | 支持/否定哪条假设 |
|---|---|---|---|---|
| 21:20:03 | ProcMon | Process Start `C:\lab\hello_gui.exe` | PID 3120 | 确认已运行 |
| 21:20:03 | ProcMon | Load Image `user32.dll` | PID 3120 | 支持 UI 能力 |
| 21:20:05 | ProcMon | CreateFile `%TEMP%\pma_l2_note.txt` | PID 3120 | 支持写文件 |
| 21:20:05 | ProcMon | WriteFile 35 bytes, SUCCESS | PID 3120 | 支持写文件 |
| 21:20:06 | ProcExp | Handle `PMA_L2_DEMO_MUTEX` | PID 3120 | 支持命名对象 |
| 21:20:06 | ProcExp | TCP/IP 页无条目 | PID 3120 | 支持无网络行为 |
| 21:20:00–21:21:00 | Wireshark | 无来自 192.168.56.10 的包 | Guest | 支持无外联（有前提） |
| 21:20:30 | ProcMon | Process Exit | PID 3120 | 记录存活时长 |

> 行数不是目的；目的是每一行都能回答「它支持或否定了哪条假设」。没有归属（PID/时间/路径）的事件，不进证据表。

---

## 7. 证据归档与回滚（82–90 分钟）

### 7.1 命名规范

```
C:\evidence\
  20261209-2110_hello-gui_sha256.txt
  20261209-2115_baseline.pml
  20261209-2120_run1.pml
  20261209-2120_run1.csv
  20261209-2125_procexp.png
  20261209-2130_run1.pcapng
  20261209-2135_notes.md
```

规则：`日期-时间_样本_工具.扩展名`；时间用 24 小时制；截图里不要出现密码、内网拓扑、客户名。

### 7.2 导出顺序

1. ProcMon：`.pml` + `.csv`；
2. ProcExp：进程树/句柄/属性页截图（各 1 张，够用即可）；
3. Wireshark：`.pcapng` + `tshark` 汇总文本；
4. 哈希记录与 `lab-log.csv`；
5. `notes.md`：时间线、假设、结论、未解问题。

### 7.3 回滚

```powershell
# 【宿主机】先确认证据已复制出来，再回滚
& $vmrun -T ws revertToSnapshot $vmx base-tools
& $vmrun -T ws start $vmx nogui
```

回滚后做一次「干净性抽查」：Guest 内 `C:\lab\pma_l2_note.txt` 应不存在，`hello_gui.exe` 应不存在，`Get-Process hello_gui` 应无结果。抽查通过，才算这一轮结束。

---

## 8. 从事件到结论：四步法

1. **去噪**：与 `baseline.pml` 对比，删掉两边都有的系统行为（Defender 扫描、索引、时间服务）。
2. **归类**：文件 / 注册表 / 进程与线程 / 网络 / 命名对象，五类各写一行。
3. **归属**：每条事件必须有 PID、路径、时间三要素；跨进程的事件要写清「谁对谁」。
4. **结论**：写成「支持/否定哪条假设」，并标注证据强度。不要写「样本是恶意的」——本讲样本是无害的，结论应类似「该样本具备 UI + 写临时文件能力，未观察到网络与持久化行为」。

**示例结论**：

> 在 host-only、无外网的 Win10 Guest 中运行 `hello_gui.exe`（SHA-256 见 `lab-log.csv`），ProcMon 捕获到进程启动、`user32.dll` 加载、`%TEMP%\pma_l2_note.txt` 创建与写入（SUCCESS）、进程退出；ProcExp 捕获到命名互斥量 `PMA_L2_DEMO_MUTEX` 的句柄，TCP/IP 页为空；Wireshark 在阳性对照成功的前提下，未捕获到来自 `192.168.56.10` 的流量。综合静态导入表（仅 KERNEL32/USER32）与上述动态证据，支持「UI + 文件写入、无网络、无持久化」的假设。

---

## 9. 常见坑（讲师版）

| 现象 | 原因 | 处理 |
|---|---|---|
| 双击后弹「Windows 已保护你的电脑」 | 自写样本无签名，SmartScreen 拦截 | 点「更多信息 → 仍要运行」；或 `Unblock-File .\hello_gui.exe`；不要关闭系统级 SmartScreen |
| 样本刚启动就被删 | Defender 启发式误报 | 仅给 `C:\lab` 加排除；不要关闭整机 AV；从源码重编 |
| ProcMon 事件太多，找不到样本 | 未设过滤/Drop Filtered | 先 `Process Name is hello_gui.exe`，再勾 `Drop Filtered Events` |
| ProcMon 启动就报错 | 未接受 EULA 或权限不足 | 加 `/AcceptEula`；以管理员运行 |
| MessageBox 不出现 | 编译成 GUI 子系统但入口不对，或 Session 0 | 用默认控制台编译；确认在交互式桌面运行 |
| 进程一闪而过，来不及看 | 控制台程序执行完即退 | 用 `file_only.exe`（`Sleep(20000)`）或在 `cmd /k` 里启动 |
| Wireshark 看不到任何包 | 抓错网卡/VMnet1 未启用 | `dumpcap -D` 核对；先做 HTTP 阳性对照 |
| 阳性对照失败 | 宿主防火墙拦 8000 | 临时放行 Private 配置；课后删除规则 |
| Guest 时间漂移 | VMware Tools 同步未关 | 关闭时间同步；实验前手动校准并记录 |
| `copyFileFromGuestToHost` 失败 | 未装 VMware Tools/密码错/路径不存在 | 先在 Guest 内确认路径；用 `-gu/-gp`；必要时改用只读共享临时取证据 |
| 回滚后样本还在 | 回滚到了错误的快照 | `vmrun list` + 快照名核对；回到 `base-tools` 再抽查 |

---

## 10. 作业（4 题，下次课交）

1. **事件表**：提交 ≥10 行 ProcMon 事件，按「文件/注册表/进程/网络/命名对象」分类，每行写「支持或否定哪条假设」。
2. **基线对比**：从 `baseline.pml` 与 `run1.pml` 各选 3 条事件，说明哪些是噪声、哪些是信号，判断依据是什么。
3. **安全评审（只写不做）**：如果要把样本改成「读取 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion` 下一个键」，请写出实验前的 5 项控制措施、预期证据、以及为什么「读注册表」仍然需要隔离环境。**不要实现，不要运行。**
4. **可复现性**：用 `-O0` 与 `-O2 -s` 各编译一次 `hello_gui.exe`，比较两次的 SHA-256、`strings` 输出、导入表；解释「为什么哈希不能跨构建复用」，以及报告里应记录哪些构建信息。

**提交**：Markdown/PDF + 证据文件（pml/csv/pcap 可打包，但**不得包含任何真实恶意样本**）。报告里只写自写样本的哈希。

---

## 11. 安全复盘检查表（每轮实验后勾）

- [ ] 样本只来自 `C:\lab\build`（自写）或系统副本，无外部来源
- [ ] 运行前快照存在，运行后已回滚并抽查
- [ ] Guest 无默认网关、无 DNS；阳性对照证明链路可见
- [ ] 共享目录关闭/只读；剪贴板、拖放、USB 自动连接关闭
- [ ] 样本哈希在构建机与 Guest 一致，已写入 `lab-log.csv`
- [ ] 证据已导出到宿主，文件名含时间与样本名
- [ ] 未上传样本/哈希到任何第三方平台
- [ ] 报告与截图中无密码、无客户名、无内网拓扑
- [ ] 本轮未使用任何真实恶意样本

---

## 12. 投屏页序（14 页，供 PPT 制作）

| 页 | 标题 | 展示 |
|---|---|---|
| P1 | 封面：第一次允许双击 | 课程名 + 安全级别「黄」 |
| P2 | 回顾 L1 + 今天的前提 | 四问卡片；「只运行自写样本」红框 |
| P3 | 威胁模型：八条逃逸路径 | 表格（本讲义第 3 节） |
| P4 | 环境总图 | `assets/l2/p04-architecture.svg`：宿主 / VMnet1 / Guest / 证据目录 |
| P5 | Host-only 网络 | `assets/l2/p05-network.png`：VM 设置 + `ipconfig` |
| P6 | 快照与回滚 | `assets/l2/p06-snapshot.png`：`vmrun` 输出 |
| P7 | 隔离四件套 | `assets/l2/p07-isolation.png`：共享/剪贴板/USB/时间四项 |
| P8 | 样本源码：只做三件事 | `hello_gui.c` 高亮三处 |
| P9 | 编译与哈希 | `assets/l2/p09-build.png`：编译输出 + `Get-FileHash` |
| P10 | 基线先行 | `assets/l2/p10-baseline.png`：基线 ProcMon 噪声 |
| P11 | ProcMon：碰了什么 | `assets/l2/p11-procmon.png`：过滤后的文件/模块加载事件 |
| P12 | ProcExp：它是谁 | `assets/l2/p12-procexp.png`：进程树 + 句柄搜索 |
| P13 | Wireshark：阳性对照与零外联 | `assets/l2/p13-wireshark.png`：HTTP 对照 + 样本 0 包 |
| P14 | 证据归档、回滚、作业 | `assets/l2/p14-evidence.png`：目录树 + 检查表 |

**截图约定**：`assets/l2/`，命名 `p<页码>-<主题>.png`；首次开课现场截屏，课后归档。P13 必须同时有「阳性对照成功」和「样本 0 包」两张图，否则不能讲「零外联」。

---

## 13. 讲师备注

- 本讲的「运行」是教学特许，不是日常习惯。开场明确：**离开这门课，遇到未知样本仍然默认不运行**。
- 如果时间紧，`file_only.exe` 是主力：它不阻塞、可无人值守、事件稳定；MessageBox 版本只用于「确认它真的在跑」的开场。
- 不要用在线沙箱演示。PMA 第 3 章的沙箱适合「已授权、可公开」的样本；本课程一律不传。
- Wireshark 的「零外联」是本讲最容易讲过头的点。反复强调：**没有看到 ≠ 不存在**；结论必须带四个前提。
- 学员若问「怎么分析真的恶意样本」，回答：先完成 L1–L2 的静态+动态基本功，后续课程在**授权、隔离、可回滚**的前提下，用课程提供的样本；本课程不分发真实样本。
- 课后统计：每组的事件表行数、噪声误判数、阳性对照是否成功；把高频错误补进 `quiz.md` 与下一轮 slide。


## 实验

```bash
# 本讲配套实验见 docs/teaching/2026-12-09-pma-01；命令块可直接复制到分析机执行
pwd && ls -la
```

实验要求：按讲义时间表完成现场演示，记录实际输出（地址、偏移、系统调用次数），与讲义预期差异写进课堂记录。

## 测验

1. 静态分析前必须先做的三件事？
答案：记录哈希与来源、隔离环境（快照/断网/只读共享）、明确授权与样本处理规则。

2. strings -el 与 strings 的区别与用途？
答案：-el 提取 UTF-16LE 宽字符串，常用于 Windows 配置/路径；默认提取 ASCII/UTF-8。

3. 导入表出现 WinInet 能推出什么？证据强度如何？
答案：可能具备 HTTP 下载/C2 能力；属中等强度线索，需字符串或动态观察确认。

4. 为什么分析机要断网并使用快照？
答案：断网防外联与横向；快照保证可回滚、每次实验环境一致。

5. 命名互斥量用什么工具观察，为什么不用 ProcMon？
答案：Process Explorer 的 Find Handle；ProcMon 通常不记录命名互斥量句柄。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂练习 | 30% | 实验记录完整、差异有解释 |
| 作业 | 40% | 3 题全做，证据可复现 |
| 课堂参与 | 30% | 能复述本讲要点 |
