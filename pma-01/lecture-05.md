# 恶意代码课 L5 讲义：动态分析进阶——API 监控、沙箱观察、网络行为与注册表/文件痕迹

> 对应 PMA 第 11–12 章（动态分析、行为观察）｜90 分钟｜投屏版
> 前置：L2 隔离环境与首次动态观察、L3 汇编与 IDA、L4 静态识别（下载/启动/持久化/注入）
> 样本政策：只运行**讲师自写、源码随讲义公开**的无害 PE，以及系统自带已签名程序的副本；全程**断网 + 快照**，不下载、不安装、不上传
> 产出：一张 API 时序表 + 一张痕迹清单 + 一张网络结论表（含阳性/阴性对照）

---

## 学习目标

学完本讲，你应当能：

1. 用「外部观察 + 样本自报告 + 环境痕迹」三层证据描述一次运行，并对每条结论标注它由哪一层支持、哪一层反对。
2. 在 ProcMon 中按进程、路径、操作三个维度过滤，导出 CSV，回答「它碰了什么、成功了没有、按什么顺序」，并指出至少三处 ProcMon 看不到的盲区。
3. 把「它联网了」拆成连接尝试、连接成功、应用层请求、响应、重试五个独立结论；用阳性对照与阴性对照各一次，说明「零外联」成立需要哪些前提。
4. 用导出/对比的方式给出注册表与文件系统的变化清单，按写点分类判断意图，并写出每条结论的反证与未解释项。

---

## 本讲定位与产出

L2 教你们「跑起来能看到什么」，L3 教你们「哪段代码造成的」，L4 讲了下载、启动、持久化、注入的静态识别。三讲都建立在一个隐含前提上：**观察是可信的**。L5 把这个前提拆开：观察会漏、会偏、会被环境改写，样本还可能主动让观察失真。

本讲有三个硬产出：

1. **API 时序表**：时间、进程、操作、对象、结果、参数摘要，至少 15 行，且与样本自报告日志对齐。
2. **痕迹清单**：注册表与文件系统各一组「运行前 / 运行后 / 差异」，每行标注写点分类。
3. **网络结论表**：把一次连接拆成五个结论，每个结论配一条证据与一次对照。

课堂上使用的样本全部由本讲附录 A 编译，配置由附录 C 给出；**不引入任何外部二进制**。

---

## 时间表（90 分钟）

| 分钟 | 内容 | 形式 | 对应页 |
|---|---|---|---|
| 0–08 | 回顾 L2–L4；为什么「看见」不等于「可信」 | 讲述 | S1–S3 |
| 08–22 | 三层证据模型；API 监控的粒度与盲区 | 讲述 + 演示 | S4–S8 |
| 22–34 | 沙箱观察：四类失真与五个前提 | 讲述 + 随堂问答 | S9–S10 |
| 34–50 | 网络行为：五个结论、两类对照、信标形状 | 现场演示 | S11–S13 |
| 50–64 | 注册表/文件痕迹：写点分类、diff、时序 | 现场演示 | S14–S16 |
| 64–78 | 实验：时序表 + 痕迹清单 + 网络结论表 | 分组实操 | S17–S18 |
| 78–90 | 证据链讲评、常见误判、作业 | 收尾 | S19–S20 |

> 若学员基础较弱，压缩 S13（信标形状）到 3 分钟，把时间让给 S5–S7（API 监控）与 S16（痕迹时序）。这两处决定实验能否做出可复核的结论。

---

## 讲稿

### 开场：一次运行，三类证据

**关键句｜动态分析不是「跑一遍看发生了什么」，是「设计一次能证伪的观察」。**

L2 你们看的是 ProcMon 的事件列表，那只是第一层。一次运行至少留下三类证据：**外部观察**（ProcMon、ETW、抓包、内存扫描）、**样本自报告**（日志、调试输出、自写埋点）、**环境痕迹**（注册表导出、文件系统快照、服务与计划任务列表）。外部观察不依赖样本配合，但会漏：内核里直接发起的系统调用、注入到别的进程之后的行为、只在内存里解密的数据、被过滤驱动忽略的操作。样本自报告时间精度高、语义清楚，但样本可以伪造，日志也可能因为缓冲而丢。环境痕迹稳定、可复核，却没有因果——你看到键被写了，不等于知道是谁写的、为什么写。

所以报告里每一句结论都要能回答：**这是哪一层证据，另外两层是支持还是反对？** 只能写「我看到它联网了」的人，还没有开始分析。

### API 监控：看到调用，不等于看到行为

**关键句｜API 是请求，不是结果；参数和返回值才是行为。**

ProcMon 记录的是「操作 + 对象 + 结果」：`CreateFile` 的路径与访问权限、`RegSetValue` 的键与数据、`TCP Connect` 的地址、`Process Create` 的命令行。它不记录调用者的意图，也不显示所有 API。三个字段必须一起看：Operation（做了什么）、Path（对谁做）、Result/Detail（成功没有、参数是什么）。只看 Operation，你会把「尝试写、被拒绝」当成「写了」。

**关键句｜盲区是方法的一部分，不是工具的缺陷。**

ProcMon 看不到：纯内存操作、直接或间接系统调用、跨进程注入后的调用、驱动层行为、被 hook 遮蔽的调用。补法是换视角：ETW 给内核事件，调试器给调用栈，自写埋点给语义与时间。三者与 ProcMon 对照，才能把「调用了 `connect`」推进到「在什么条件下、向谁、发了什么」。

还要看**序列**和**缺席**。`CreateFile → ReadFile → RegSetValue → connect` 是一条链，单独看任何一环都可能是正常软件；反过来，导入了却从不调用、调用了却总是失败，也是假设的一部分——「有能力但未使用」和「没有能力」是完全不同的结论。

### 沙箱观察：先问「在什么前提下没看到」

**关键句｜沙箱不是上帝视角，它是一个被设计过的、会失真的环境。**

四类失真必须记住。**时间**：休眠被跳过、时钟被加速，依赖延时的分支永远不走。**环境**：VM 与沙箱指纹让样本直接退出，你看到的是「空行为」。**交互**：需要点击、重启、登录、插入 U 盘才触发的分支，在无人值守的沙箱里不会出现。**网络**：仿真响应让样本以为成功，或者阻断让样本放弃重试。

所以「沙箱报告说没有外联」至少有四种解释，不能直接写成「样本不联网」。本课**不把样本上传公共沙箱**——上传即公开，可能泄露客户数据与内网信息；我们把本地 VM 当沙箱用：快照、断网、只读共享、基线、回滚。公共沙箱报告只能当二手线索，回到本地用可控实验验证；验证不了的，标注「未验证」，不要写成结论。

### 网络行为：把「连了」拆成五件事

**关键句｜连接尝试、连接成功、应用层请求、响应、重试，是五个不同的结论。**

- **尝试**：有 `connect` 调用，未必有包——没有路由、被防火墙拦、目标不可达，都会让尝试停在本地。
- **成功**：三次握手完成，才有「可达」；这一步的证据在抓包里，不在样本日志里。
- **请求**：应用层字节出现，才有「协议」；HTTP、DNS、自定义二进制，处理方式完全不同。
- **响应**：对端回了什么，才有「是不是 C2」的边角；没有响应，只能写「单向发送」。
- **重试**：周期性、抖动、失败退避，才是「信标」的形状；单次连接不是信标。

证据要对齐：主机抓包（要能看到 VM 虚拟网卡）、Guest 侧连接表、样本日志、DNS 记录。**两个对照缺一不可**：阳性对照证明「这条链路看得见」——比如让样本连宿主机的监听端口，抓包与日志都能看到；阴性对照证明「目标确实没发出」——比如连一个不可路由的测试地址，抓包里应当没有出站包。

零外联结论的四个前提，L2 讲过，这里再钉一遍：样本真的会发、路由真的通、抓包点真的对、对照真的有效。缺一条，「没有流量」就只是「我没看见」。

### 注册表与文件痕迹：用 diff，不用「看一眼」

**关键句｜痕迹的价值在「变化」，不在「存在」。**

正确做法是三次快照：运行前、运行后、对比。注册表用 `reg export` 出 `.reg`，文件系统用 `Get-ChildItem` 出 CSV（路径、大小、创建时间、修改时间、属性），不要手抄——手抄会丢键名大小写、值类型和时间精度。

写点要分类，因为分类就是意图：临时目录（工作文件）、用户目录（配置与日志）、系统目录（依赖与劫持）、自启动面（Run 键、服务、计划任务、启动目录、IFEO、COM 劫持）。本讲只观察、不实现持久化，但你要能一眼说出「这个写点属于哪一类、需不需要管理员、下次开机还会不会生效」。

时序同样重要：先落文件再写注册表，和先写注册表再落文件，说明的意图不同；删除发生在写入之后还是之前，说明的是清理还是覆盖。**反取证痕迹**——时间戳异常、备用数据流、删除后残留、日志被清空——看到就记下来，不要替样本解释。

### 从痕迹到结论：证据链与反证

**关键句｜报告的说服力来自「我试过它不成立」。**

每条结论写三段：**观察**（可复现的命令与输出）、**解释**（机制上为什么）、**反证**（我做了什么排除了其他解释）。强度分四级：单事件 < 相关事件链 < 受控实验（有对照）< 代码级证据。能把一条结论推到「受控实验」级别，比堆十条单事件更有价值。

未解释项要单列。它不是耻辱，是下一步的入口；藏起来只会让复核的人追问。最后一条纪律：结论必须能被别人用同样的命令复现；不能复现的，降级为「观察」，不要写成「事实」。

### 收尾

**关键句｜让证据互相打架，结论才站得住。**

下课前交三张表：API 时序表、痕迹清单、网络结论表，每张都要有「反证 / 未解释」一列。L6 我们进入对抗：当样本开始检测「你在观察它」，今天这些证据会同时变得不可靠；那时我们要学的，是识别它如何让证据失真。

---

## Slide 大纲（20 页）

### S1 封面：动态分析进阶
- 恶意代码课 L5｜PMA 第 11–12 章｜90 分钟
- 副标题：从「看见了」到「可以复核」
- 样本：自写无害 PE；断网 + 快照
- 角标：不下载 · 不安装 · 不上传

**展示**：`assets/l5/s01-cover.png`（课程封面，含编号与安全级别）

### S2 回顾：L2–L4 的隐含前提
- L2 看了事件，没问「事件是否完整」
- L3 定位了代码，没问「代码是否被执行」
- L4 识别了能力，没问「能力是否被环境触发」
- 今天拆前提：观察会漏、会偏、会被改写

**展示**：`assets/l5/s02-recap.png`（三讲结论并列，各标一个问号）

### S3 三层证据模型
- 外部观察：ProcMon、ETW、抓包、内存扫描
- 样本自报告：日志、调试输出、自写埋点
- 环境痕迹：注册表、文件系统、服务与任务
- 每条结论标注：谁支持、谁反对、谁缺席

**展示**：`assets/l5/s03-evidence.svg`（三层同心圆，箭头互指）

### S4 本讲路线图与产出
- 一条主线：从「事件」到「可复核的结论」
- 三个产出：时序表、痕迹清单、网络结论表
- 一条纪律：每条结论配一条反证
- 工具：ProcMon + 抓包 + 自写埋点，互为对照

**展示**：`assets/l5/s04-roadmap.svg`（主线汇到三张表）

### S5 API 监控：请求 vs 结果
- API 是请求，参数是意图，返回值是事实
- `CreateFile` 成功与「被拒绝」是两种结论
- 同一 API 不同参数 = 不同能力
- 只看 Operation 会把「尝试」当「完成」

**展示**：`assets/l5/s05-api.png`（同一 API 两组参数对照）

### S6 ProcMon 的三个必看字段
- Operation：做了什么
- Path：对谁做（路径/键/地址）
- Result / Detail：成功没有、参数是什么
- 三者缺一，结论就会偏

**展示**：`assets/l5/s06-procmon.png`（事件属性面板，三处圈红）

### S7 ProcMon 的盲区与补法
- 看不到：纯内存操作、直接系统调用
- 看不到：注入后的跨进程行为、驱动层
- 补法一：ETW 看内核与用户态事件
- 补法二：调试器断点看栈与寄存器
- 补法三：自写埋点给语义与精确时间

**展示**：`assets/l5/s07-blindspots.svg`（盲区图 + 三条补法箭头）

### S8 序列与「缺席」
- 单事件是噪声，事件链才是行为
- `CreateFile → ReadFile → RegSetValue → connect`
- 导入了不调用：有能力未使用
- 调用了总失败：条件不满足或被拦

**展示**：`assets/l5/s08-sequence.png`（一条时间轴上的事件链）

### S9 沙箱观察：四类失真
- 时间：休眠被跳过、时钟被加速
- 环境：VM/沙箱指纹导致不触发
- 交互：需要点击/重启/登录才走的分支
- 网络：仿真成功，或阻断导致放弃

**展示**：`assets/l5/s09-sandbox.svg`（四象限：失真类型 / 表现 / 误判）

### S10 本地沙箱的五个前提
- 快照可回滚，且回滚后抽查
- 无默认网关、无 DNS（断网）
- 共享只读，剪贴板/拖放关闭
- 基线先采，样本后跑
- 对照先做，结论后写

**展示**：`assets/l5/s10-checklist.png`（五条检查清单）

### S11 网络行为：五个不同结论
- 尝试：有调用，未必有包
- 成功：握手完成才算可达
- 请求：应用层字节才有协议
- 响应：对端回了什么
- 重试：周期/抖动/退避才是信标

**展示**：`assets/l5/s11-five.svg`（五级阶梯，逐级标注证据）

### S12 对照：阳性与阴性
- 阳性：证明「这条链路看得见」
- 阴性：证明「目标确实没发出」
- 阳性失败 → 先修观察链路，别急着分析样本
- 阴性失败 → 「零外联」结论不成立

**展示**：`assets/l5/s12-controls.png`（两条链路，一条通一条断）

### S13 DNS 与信标形状
- DNS 是独立证据：有解析无连接、有连接无解析
- 信标：固定间隔 + 抖动 + 失败重试
- 单次连接不构成信标
- 域名/IP 只用文档保留段与 `.invalid`

**展示**：`assets/l5/s13-beacon.svg`（时间轴上的周期点与抖动）

### S14 注册表痕迹：写点分类
- 临时/用户/系统/自启动四类
- 自启动面：Run、服务、计划任务、启动目录、IFEO、COM
- 分类即意图：要不要管理员、下次开机是否生效
- 只观察，不在本讲实现持久化

**展示**：`assets/l5/s14-regclass.png`（四类写点对照表）

### S15 文件痕迹：diff 与时间戳
- 运行前/后各一次 CSV：路径、大小、时间、属性
- 差异比「看一眼目录」可靠
- 时间戳异常、ADS、删除残留都要记
- 导出用原生格式，不手抄

**展示**：`assets/l5/s15-fsdiff.png`（两次快照 diff 结果）

### S16 痕迹的时序
- 先落文件再写注册表 vs 反过来
- 删除在写入之后：清理还是覆盖
- 同一秒内的多次写入可能是循环
- 时序图比清单更能说明意图

**展示**：`assets/l5/s16-timeline.svg`（文件/注册表两条泳道）

### S17 证据链：观察—解释—反证
- 观察：命令 + 输出，可复现
- 解释：机制上为什么成立
- 反证：我排除了什么
- 强度：单事件 < 事件链 < 受控实验 < 代码级

**展示**：`assets/l5/s17-chain.svg`（四段式证据链）

### S18 现场演示：trace_demo 的 90 秒
- 运行前：注册表与文件快照
- 运行中：ProcMon 过滤 + 自报告日志
- 运行后：diff、连接状态、抓包
- 对照：阳性连宿主机，阴性连测试地址

**展示**：`assets/l5/s18-demo.png`（三张表并排，标出反证列）

### S19 常见误判
- 把「尝试」当「成功」
- 把「沙箱没看到」当「没有」
- 把单次连接当「信标」
- 把注册表写入当「持久化」
- 把样本日志当「事实」

**展示**：`assets/l5/s19-mistakes.png`（五栏：误判 / 为什么 / 怎么复核）

### S20 作业与 L6 预告
- 时序表 ≥15 行，含结果与参数摘要
- 痕迹清单：注册表 + 文件，各含差异
- 网络结论表：五个结论 + 两组对照
- L6：反调试、反虚拟机、加壳的识别思路

**展示**：`assets/l5/s20-homework.png`（作业卡 + L6 路线图）

---

## 实验

> **环境**：Windows 分析机（Win10 x64，`base-tools` 快照：Sysinternals、MinGW、Python 3、Wireshark/Npcap）与 Linux 分析机（Ubuntu 22.04：`gcc`、`strace`、`tshark`、`python3`、`pefile`）。**课上不下载、不安装**；缺工具走「替代路径」，不现场联网。
>
> **纪律**：动态实验必须**断网 + 快照**；样本只跑自写 PE；产物落 `C:\lab\l5`（Windows）与 `~/lab/l5`（Linux）；报告只写哈希与命令，不传样本。

### 实验 0：编译样本、写配置、采基线（Windows 分析机）

把附录 A 的 `trace_demo.c` 保存到 `C:\lab\l5\`，然后：

```powershell
# 【Windows 分析机】建目录、编译、算哈希
New-Item -ItemType Directory -Force C:\lab\l5\artifacts | Out-Null
Set-Location C:\lab\l5
gcc -O0 -g -Wall -Wextra -o trace_demo.exe trace_demo.c -lws2_32 -ladvapi32
Get-FileHash .\trace_demo.exe -Algorithm SHA256 | Format-List

# 配置：先指向宿主机 host-only 地址（阳性对照用）
@"
host=192.168.56.1
port=8080
path=ping
"@ | Set-Content -Encoding ASCII .\config.ini
```

采基线（注册表键此时**应当不存在**，这本身就是基线）：

```powershell
# 【Windows 分析机】注册表与文件系统基线
$regBefore = 'C:\lab\l5\reg-before.reg'
reg export HKCU\Software\PMALab $regBefore 2>$null
if (-not (Test-Path $regBefore)) {
  'BASELINE: HKCU\Software\PMALab 不存在' | Set-Content -Encoding UTF8 C:\lab\l5\reg-before.txt
}
Get-ChildItem C:\lab\l5 -Recurse -File |
  Select-Object FullName,Length,CreationTime,LastWriteTime |
  Export-Csv C:\lab\l5\fs-before.csv -NoTypeInformation
```

> 编译命令已在本讲义编写机（gcc 16.2.0 / MSYS2 UCRT64）验证通过；不同 MinGW 版本对 `-lws2_32 -ladvapi32` 的默认链接行为可能不同，若报未定义符号，按提示补库。

### 实验 1：ProcMon 抓 API 序列（Windows 分析机）

```powershell
# 【Windows 分析机】定位 ProcMon（不同实验室落点不同，按实际路径改）
$pm = @(
  'C:\Sysinternals\Procmon64.exe',
  'C:\Tools\Sysinternals\Procmon64.exe',
  'C:\lab\tools\Procmon64.exe'
) | Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $pm) { throw 'ProcMon 未找到：走实验 2 的替代路径，课上不安装' }
$pm
```

```powershell
# 【Windows 分析机】后台记录 → 运行样本 → 停止记录
& $pm /AcceptEula /Quiet /Minimized /BackingFile C:\lab\l5\api.pml
Start-Sleep -Seconds 2
& C:\lab\l5\trace_demo.exe
& $pm /Terminate
```

> `/BackingFile`、`/Terminate` 的具体行为随 ProcMon 版本变化（部分版本需要先有 GUI 实例），**待现场验证**。若命令无效，改用 GUI：`Capture` 开始 → 运行样本 → `Capture` 停止 → `File > Save As` 保存。

导出 CSV 与统计：

```powershell
# 【Windows 分析机】GUI 里：Filter > Process Name is trace_demo.exe > Apply；
# File > Save As... > CSV，保存为 C:\lab\l5\api.csv
$ev = Import-Csv C:\lab\l5\api.csv
$ev[0].PSObject.Properties.Name          # 先确认列名（版本/语言可能不同）
$ev | Group-Object Operation | Sort-Object Count -Descending |
      Select-Object -First 12 Count,Name
$ev | Where-Object { $_.Path -like '*PMALab*' } |
      Select-Object 'Time of Day',Operation,Path,Result,Detail |
      Format-Table -AutoSize
```

要回答的问题：

1. 注册表写入的**键路径**与**值类型**分别是什么？`Result` 是 `SUCCESS` 吗？
2. 文件写入发生在注册表写入之前还是之后？两条时间差多少？
3. 网络事件的 `Operation` 是 `TCP Connect` 还是别的？`Result` 是什么？有没有 `TCP Send`/`TCP Receive`？
4. 有哪些 API 是**导入了但没有出现**的？（对照 `pefile` 的导入表）

### 实验 2：注册表与文件痕迹（Windows 分析机）

```powershell
# 【Windows 分析机】运行后导出、对比
reg export HKCU\Software\PMALab C:\lab\l5\reg-after.reg
reg query HKCU\Software\PMALab\L5 /s

if (Test-Path C:\lab\l5\reg-before.reg) {
  Compare-Object (Get-Content C:\lab\l5\reg-before.reg) (Get-Content C:\lab\l5\reg-after.reg)
} else {
  '基线不存在：reg-after.reg 的全部内容即为新增' 
}

Get-ChildItem C:\lab\l5 -Recurse -File |
  Select-Object FullName,Length,CreationTime,LastWriteTime |
  Export-Csv C:\lab\l5\fs-after.csv -NoTypeInformation
Compare-Object (Import-Csv C:\lab\l5\fs-before.csv) (Import-Csv C:\lab\l5\fs-after.csv) -Property FullName
Get-Content C:\lab\l5\artifacts\trace_demo.log
```

要回答的问题：

1. `HKCU\Software\PMALab\L5` 下有几个值？各自的类型（`REG_SZ`/`REG_DWORD`）是什么？
2. 这个写点属于四类中的哪一类？**它会不会在下次登录时自动执行？**
3. 文件清单里哪些是样本产物，哪些是实验自身的产物（编译输出、CSV）？怎么区分？
4. 日志的时间戳与 ProcMon 的时间戳是否一致？差异来自哪里（时钟源、缓冲、时区）？

### 实验 3：网络行为与两组对照（Windows 分析机 + 宿主机）

**阳性对照**：宿主机在 host-only 网卡上起一次性 HTTP 响应器。

```powershell
# 【宿主机】监听 192.168.56.1:8080，收一次请求并回 200
$ip = '192.168.56.1'; $port = 8080
$l = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Parse($ip), $port)
$l.Start()
"listening on $ip`:$port"
$c = $l.AcceptTcpClient()
$ns = $c.GetStream()
$buf = New-Object byte[] 1024
$n = $ns.Read($buf, 0, $buf.Length)
[Text.Encoding]::ASCII.GetString($buf, 0, $n)
$resp = [Text.Encoding]::ASCII.GetBytes("HTTP/1.0 200 OK`r`nContent-Length: 2`r`n`r`nOK")
$ns.Write($resp, 0, $resp.Length); $ns.Flush()
$c.Close(); $l.Stop()
```

```powershell
# 【宿主机】抓 VMnet1 上 8080 的包（先用 -D 查接口编号）
& 'C:\Program Files\Wireshark\tshark.exe' -D
& 'C:\Program Files\Wireshark\tshark.exe' -i <接口编号> -f "tcp port 8080" -a duration:40 -w C:\lab\l5\pos.pcapng
```

```powershell
# 【Windows 分析机】运行样本，并在它保持连接的 3 秒内取样
$proc = Start-Process C:\lab\l5\trace_demo.exe -PassThru
1..12 | ForEach-Object {
  Get-NetTCPConnection -OwningProcess $proc.Id -ErrorAction SilentlyContinue |
    Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,State
  Start-Sleep -Milliseconds 400
}
```

**阴性对照**：把 `config.ini` 的 `host` 改为 `203.0.113.10`（RFC 5737 文档保留地址，不可路由），重跑，抓包应为 0 个出站包。

```powershell
# 【Windows 分析机】改配置后重跑；记录返回码与抓包结果
(Get-Content C:\lab\l5\config.ini) -replace '^host=.*', 'host=203.0.113.10' |
  Set-Content -Encoding ASCII C:\lab\l5\config.ini
& C:\lab\l5\trace_demo.exe
"exit=$LASTEXITCODE"
# 回到阳性配置
(Get-Content C:\lab\l5\config.ini) -replace '^host=.*', 'host=192.168.56.1' |
  Set-Content -Encoding ASCII C:\lab\l5\config.ini
```

要回答的问题：

1. 阳性对照中，抓包看到几次握手？样本日志的 `rc` 是多少？宿主机收到了什么请求行？
2. 阴性对照中，`rc` 是超时（`-1004`）还是不可达（`-1003`）？抓包有没有包？
3. 如果阳性对照失败，你先修哪一环？为什么不能直接写「样本不联网」？

### 实验 4：Linux 同构样本与 syscall 对照（Linux 分析机）

```bash
# 【Linux 分析机】编译与运行（路径固定在 $HOME/lab/l5）
mkdir -p ~/lab/l5/artifacts
cd ~/lab/l5
gcc -O0 -g -Wall -o trace_demo_linux trace_demo_linux.c
printf 'host=127.0.0.1\nport=8080\npath=ping\n' > config.ini

# 用 strace 看文件、网络、进程三类系统调用
strace -f -tt -T -e trace=%file,%network,%process ./trace_demo_linux 2>&1 | tee strace.log
```

要回答的问题：

1. `openat` 出现了几次？分别打开哪些路径？`O_WRONLY|O_CREAT|O_APPEND` 对应 Windows 的哪个 API？
2. `connect` 的返回值与 `errno` 是什么？与 Windows 版的 `rc=-1005` 是否同义？
3. 为什么这个样本没有 `clone`/`execve`？如果出现，说明行为发生了什么变化？

> Linux 版源码未在讲义编写机编译（编写机为 Windows），首次上课前需在 Ubuntu 上验证一遍；若 `strace` 未安装，用 `ltrace` 或 `perf trace` 替代，**不现场安装**。

### 实验 5：核验一份「沙箱摘要」（Windows 分析机，纸面 + 本地验证）

附录 C 给出了一份**虚构**的沙箱摘要（不含任何真实样本数据）。逐条判断：

| 摘要原话 | 可验证？ | 本地怎么验 | 结论强度 |
|---|---|---|---|
| 「未观察到网络行为」 | | | |
| 「创建了一个互斥量」 | | | |
| 「写入用户注册表」 | | | |
| 「进程存活 2 秒后退出」 | | | |
| 「未发现持久化」 | | | |

要求：每条填「可验证 / 不可验证 / 与本地矛盾」，并写一句「若要把它变成结论，还缺什么」。

### 实验验收与提交

- API 时序表 ≥15 行，含时间、操作、对象、结果、参数摘要，且与自报告日志对齐；
- 痕迹清单：注册表与文件各一组，含「运行前 / 运行后 / 差异」，每行标注写点分类；
- 网络结论表：五个结论 + 阳性/阴性两次对照 + 抓包文件哈希；
- 一段 200 字以内的「反证说明」：你原本以为什么，哪条证据推翻了它；
- 报告只写自写样本的 SHA-256，**不提交 exe、不提交 pcap 原始包**（可提交包内首行摘要）。

---

## 测验

1. ProcMon 显示一次 `RegSetValue` 结果为 `SUCCESS`，能否据此断定样本实现了持久化？为什么？
答案：不能。持久化取决于写点是否属于自启动面（Run、服务、计划任务等）以及是否被系统执行；普通配置键写入只是状态保存，需结合键路径、权限与重启后的行为验证。

2. 网络实验中，阳性对照与阴性对照各解决什么问题？只有其中一个会怎样？
答案：阳性对照证明观察链路（抓包点、过滤器、路由、权限）确实能看见流量；阴性对照证明目标地址确实没有发出流量。缺阳性会把「看不见」误判为「没发生」；缺阴性则无法排除「其实发了但没抓到」。

3. 一份沙箱报告写「未观察到网络行为」，请给出三种可能的解释，并说明如何在本地区分。
答案：①样本检测到沙箱环境未触发；②网络被仿真或阻断，样本放弃；③观察窗口太短或抓包点不对。本地区分：换真实交互/延长窗口、用阳性对照验证链路、用不可路由地址做阴性对照，并检查样本是否有环境指纹检查。

4. 样本自报告日志与 ProcMon 时间线冲突时，应以哪一方为主？冲突本身有什么价值？
答案：以外部观察为主，自报告可能被伪造或因缓冲失真；但要先排除时钟源、时区、日志缓冲等解释。冲突本身是线索：可能说明样本在遮蔽行为、日志被改写，或观察层存在盲区。

5. 同样写注册表，`HKCU\Software\...\Run` 与 `HKLM\SYSTEM\CurrentControlSet\Services\...` 在权限、影响面与检测数据源上有什么不同？
答案：前者是当前用户级、通常无需管理员、登录时执行，检测看用户注册表与登录事件；后者是系统级、需要管理员、开机由服务控制管理器加载，检测看服务创建（如 7045）与系统注册表。两者影响面与取证点都不同。

---

## 评分表

| 项 | 权重 | 评分点 | 不合格示例 |
|---|---|---|---|
| API 时序表 | 30% | ≥15 行；操作/对象/结果/参数齐全；与自报告对齐 | 只有 Operation 一列；把「尝试」写成「成功」 |
| 痕迹清单 | 25% | 注册表与文件各一组；差异明确；写点分类正确 | 只贴目录截图；把配置键当持久化 |
| 网络结论表 | 25% | 五个结论分开；阳性/阴性对照各一次；结论有边界 | 把单次连接叫「信标」；无对照就说「零外联」 |
| 反证与未解释项 | 10% | 每条结论有反证；未解释项单列 | 只写支持证据，冲突项被删掉 |
| 安全规范 | 10% | 断网、快照、只跑自写样本、不上传 | 联网运行、上传样本或哈希、开可写共享 |

**一票否决**：把样本或抓包上传第三方平台、在宿主机运行样本、为跑通实验关闭防火墙或接入外网。

---

## 常见坑与讲师备注

| 现象 | 原因 | 处理 |
|---|---|---|
| ProcMon 里没有样本事件 | 过滤器残留、进程名不符、记录未开始 | 先清空过滤器；确认 `Process Name` 精确匹配；用 GUI 复核 Capture 状态 |
| CSV 列名对不上 | ProcMon 版本/语言差异 | 先打印 `$ev[0].PSObject.Properties.Name`，再按实际列名取 |
| `reg export` 报「系统找不到指定的注册表项」 | 基线时键不存在 | 这是正常基线；用 `reg-before.txt` 记录「不存在」 |
| 阳性对照连不上 | 主机防火墙、host-only 网段不符、监听地址错 | 先 `ipconfig` 确认 VMnet1 地址；不要把「连不上」当样本结论 |
| 阴性对照仍有包 | 有默认网关或代理 | 回到断网检查；有出站就说明隔离不成立，先修环境 |
| 日志时间与 ProcMon 差几秒 | 时钟源不同、日志缓冲、时区 | 记录两者时基；不要用日志时间替代抓包时间 |
| 样本日志「看起来全对」 | 自报告可被伪造 | 必须与外部证据对齐；冲突项单列 |
| MinGW 产物的节名显示为 `/4`、`/19` | COFF 长节名，pefile 不解析 | 不要据此判壳；用 `objdump -h` 或 IDA 复核 |

**讲师备注**：

- 本讲的核心不是「工具更多」，而是「证据分层」。学员卡住时，让他回答「这条结论由哪一层支持、哪一层反对」，通常就能自己发现缺口。
- 演示时故意让阳性对照失败一次，再带学员修链路——这比一次成功更能建立「先证链路、再证样本」的习惯。
- 不展示任何真实恶意家族、样本哈希、下载地址；沙箱摘要为虚构样例。
- 若时间不足，实验 4（Linux）可改为演示；但实验 3（网络对照）不能砍，它是「零外联」结论的地基。

---

## 安全与合规

1. **断网 + 快照**：动态实验的 Guest 只保留 host-only，无默认网关、无 DNS；运行前拍快照，运行后回滚并抽查。
2. **只用两类文件**：本讲义附录 A/B 编译出的无害样本；`C:\Windows\System32` 下已签名程序的**副本**。不运行任何来源不明的二进制。
3. **不下载、不安装**：工具在 `base-tools` 快照中；缺工具走替代路径，课上不联网。
4. **不上传**：不把样本、抓包、哈希上传到多引擎平台、在线沙箱或公开情报库；公共沙箱报告只作二手线索，且不得由本课上传产生。
5. **不传播**：报告只写 SHA-256、路径、命令与行为；不提交 exe，不把样本作为附件或分享链接。
6. **最小权限**：实验只用普通用户；不关闭防火墙、不改系统安全设置来「跑通实验」。

---

## 附录 A：`trace_demo.c`（自写无害样本，完整源码）

```c
/* trace_demo.c — L5 课堂自写无害样本（源码随讲义公开）
 * 行为：建互斥量 → 读配置 → 写日志 → 写/读注册表 → 取主机信息
 *       → 一次 TCP 连接尝试 → 保持 8 秒退出。
 * 无持久化、无下载、无提权、无注入、无重试。
 */
#define WIN32_LEAN_AND_MEAN
#define _WIN32_WINNT 0x0601
#include <winsock2.h>
#include <ws2tcpip.h>
#include <windows.h>
#include <stdio.h>
#include <stdarg.h>
#include <string.h>
#include <stdlib.h>

#define LAB_DIR  "C:\\lab\\l5"
#define ART_DIR  LAB_DIR "\\artifacts"
#define LOG_PATH ART_DIR "\\trace_demo.log"
#define CFG_PATH LAB_DIR "\\config.ini"

static FILE *g_log;
static ULONGLONG g_t0;

static void mark(const char *fmt, ...) {
    char buf[512];
    va_list ap;
    va_start(ap, fmt);
    vsnprintf(buf, sizeof buf, fmt, ap);
    va_end(ap);
    printf("[%6llu ms] %s\n", (unsigned long long)(GetTickCount64() - g_t0), buf);
    if (g_log) {
        fprintf(g_log, "[%6llu ms] %s\n",
                (unsigned long long)(GetTickCount64() - g_t0), buf);
        fflush(g_log);
    }
}

/* 极简 key=value 配置读取；不引入任何第三方解析器 */
static void cfg_get(const char *key, char *out, size_t n, const char *def) {
    FILE *f;
    char line[256];
    snprintf(out, n, "%s", def);
    f = fopen(CFG_PATH, "r");
    if (!f) return;
    while (fgets(line, sizeof line, f)) {
        char *eq = strchr(line, '=');
        char *p, *e, *v;
        if (!eq) continue;
        *eq = 0;
        p = line;
        while (*p == ' ' || *p == '\t') p++;
        e = p + strlen(p);
        while (e > p && (e[-1] == ' ' || e[-1] == '\t' || e[-1] == '\r' || e[-1] == '\n')) *--e = 0;
        if (_stricmp(p, key) != 0) continue;
        v = eq + 1;
        while (*v == ' ' || *v == '\t') v++;
        e = v + strlen(v);
        while (e > v && (e[-1] == '\r' || e[-1] == '\n' || e[-1] == ' ' || e[-1] == '\t')) *--e = 0;
        snprintf(out, n, "%s", v);
        break;
    }
    fclose(f);
}

static void touch_registry(const char *logpath) {
    HKEY hk;
    DWORD disp = 0, run = 1;
    LONG r = RegCreateKeyExA(HKEY_CURRENT_USER, "Software\\PMALab\\L5", 0, NULL,
                             REG_OPTION_NON_VOLATILE, KEY_WRITE, NULL, &hk, &disp);
    if (r == ERROR_SUCCESS) {
        RegSetValueExA(hk, "RunCount", 0, REG_DWORD, (const BYTE *)&run, sizeof run);
        RegSetValueExA(hk, "Marker", 0, REG_SZ, (const BYTE *)"pma-l5", 7);
        RegSetValueExA(hk, "LastLog", 0, REG_SZ, (const BYTE *)logpath,
                       (DWORD)strlen(logpath) + 1);
        RegCloseKey(hk);
        mark("REG write HKCU\\Software\\PMALab\\L5 (RunCount/Marker/LastLog)");
    } else {
        mark("REG write failed: %ld", (long)r);
    }
}

static int tcp_probe(const char *host, int port, const char *path,
                     char *resp, size_t rn) {
    WSADATA wsa;
    SOCKET s;
    struct sockaddr_in sa;
    u_long nb = 1;
    fd_set wf, rf;
    struct timeval tv;
    int soerr = 0, slen = sizeof soerr, n;
    char req[512];
    int rc = 0;

    if (resp && rn) resp[0] = 0;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return -1000;
    s = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    if (s == INVALID_SOCKET) { WSACleanup(); return -1001; }

    memset(&sa, 0, sizeof sa);
    sa.sin_family = AF_INET;
    sa.sin_port = htons((u_short)port);
    if (InetPtonA(AF_INET, host, &sa.sin_addr) != 1) {
        rc = -1002;
        goto done;
    }

    ioctlsocket(s, FIONBIO, &nb);
    if (connect(s, (struct sockaddr *)&sa, sizeof sa) == SOCKET_ERROR) {
        if (WSAGetLastError() != WSAEWOULDBLOCK) { rc = -1003; goto done; }
        FD_ZERO(&wf); FD_SET(s, &wf);
        tv.tv_sec = 2; tv.tv_usec = 0;
        if (select(0, NULL, &wf, NULL, &tv) <= 0) { rc = -1004; goto done; }
        if (getsockopt(s, SOL_SOCKET, SO_ERROR, (char *)&soerr, &slen) != 0 || soerr != 0) {
            rc = -1005;
            goto done;
        }
    }

    snprintf(req, sizeof req,
             "GET /%s HTTP/1.0\r\nHost: %s\r\nUser-Agent: pma-l5-trace\r\n\r\n",
             path, host);
    if (send(s, req, (int)strlen(req), 0) <= 0) { rc = -1006; goto done; }

    FD_ZERO(&rf); FD_SET(s, &rf);
    tv.tv_sec = 2; tv.tv_usec = 0;
    if (select(0, &rf, NULL, NULL, &tv) > 0) {
        n = recv(s, resp, (int)rn - 1, 0);
        if (n > 0) resp[n] = 0;
    }
    rc = 1;
    /* 保持连接 3 秒：便于外部工具在 ESTABLISHED 状态下取样 */
    Sleep(3000);

done:
    closesocket(s);
    WSACleanup();
    return rc;
}

int main(void) {
    char host[64], ps[16], path[64], resp[512];
    char comp[256] = {0}, user[256] = {0}, prod[128] = {0}, exe[MAX_PATH] = {0};
    DWORD cch = sizeof comp, ucb = sizeof user, cb = sizeof prod;
    DWORD type = 0, exelen;
    HANDLE mtx;
    int port, rc;

    g_t0 = GetTickCount64();
    CreateDirectoryA("C:\\lab", NULL);
    CreateDirectoryA(LAB_DIR, NULL);
    CreateDirectoryA(ART_DIR, NULL);
    g_log = fopen(LOG_PATH, "a");
    mark("== trace_demo start pid=%lu ==", (unsigned long)GetCurrentProcessId());
    mark("log = %s", LOG_PATH);

    mtx = CreateMutexA(NULL, FALSE, "PMALabL5TraceDemo");
    mark("CreateMutexA handle=%p lastErr=%lu", (void *)mtx,
         (unsigned long)GetLastError());

    cfg_get("host", host, sizeof host, "192.168.56.1");
    cfg_get("port", ps, sizeof ps, "8080");
    cfg_get("path", path, sizeof path, "ping");
    port = atoi(ps);
    mark("config host=%s port=%d path=%s", host, port, path);

    touch_registry(LOG_PATH);

    if (RegGetValueA(HKEY_LOCAL_MACHINE,
                     "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion",
                     "ProductName", RRF_RT_REG_SZ, &type, prod, &cb) == ERROR_SUCCESS)
        mark("REG read HKLM ProductName=%s", prod);
    else
        mark("REG read HKLM ProductName failed");

    exelen = GetModuleFileNameA(NULL, exe, MAX_PATH);
    if (exelen > 0) mark("module = %s", exe);
    if (GetComputerNameA(comp, &cch)) mark("computer = %s", comp);
    if (GetUserNameA(user, &ucb)) mark("user = %s", user);

    mark("tcp connect -> %s:%d (timeout 2s)", host, port);
    rc = tcp_probe(host, port, path, resp, sizeof resp);
    mark("tcp result rc=%d%s%s", rc, resp[0] ? " resp=" : "",
         resp[0] ? resp : "");

    mark("sleep 8000 ms 供外部观察；随后退出");
    Sleep(8000);
    mark("== trace_demo exit rc=%d ==", rc > 0 ? 0 : 1);
    if (g_log) fclose(g_log);
    return rc > 0 ? 0 : 1;
}
```

> 程序只做五件事：建一个互斥量、写一个用户级配置键、读一次系统版本、发一次 HTTP 请求、把过程写进日志。没有持久化、没有提权、没有注入、没有重试。注册表写点刻意选在 `HKCU\Software\PMALab`——它**不在自启动面**，正好用来练「写入 ≠ 持久化」。

---

## 附录 B：`trace_demo_linux.c`（同构样本，完整源码）

```c
/* trace_demo_linux.c — L5 同构样本（Linux ELF，源码随讲义公开）
 * 与 Windows 版行为同构：读配置 → 写日志 → 取环境信息 → 一次 TCP 连接尝试 → 保持 8 秒。
 * 路径固定在 $HOME/lab/l5，不写系统目录、不改变系统配置、无重试、无持久化。
 */
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <strings.h>
#include <stdarg.h>
#include <unistd.h>
#include <fcntl.h>
#include <errno.h>
#include <time.h>
#include <sys/socket.h>
#include <sys/select.h>
#include <sys/stat.h>
#include <netinet/in.h>
#include <arpa/inet.h>

static FILE *g_log;
static struct timespec g_t0;
static char g_dir[512];
static char g_logpath[600];
static char g_cfgpath[600];

static long long ms_since(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return (long long)(t.tv_sec - g_t0.tv_sec) * 1000LL
         + (t.tv_nsec - g_t0.tv_nsec) / 1000000LL;
}

static void mark(const char *fmt, ...) {
    char buf[512];
    va_list ap;
    va_start(ap, fmt);
    vsnprintf(buf, sizeof buf, fmt, ap);
    va_end(ap);
    printf("[%6lld ms] %s\n", ms_since(), buf);
    if (g_log) {
        fprintf(g_log, "[%6lld ms] %s\n", ms_since(), buf);
        fflush(g_log);
    }
}

static void cfg_get(const char *key, char *out, size_t n, const char *def) {
    FILE *f;
    char line[256];
    snprintf(out, n, "%s", def);
    f = fopen(g_cfgpath, "r");
    if (!f) return;
    while (fgets(line, sizeof line, f)) {
        char *eq = strchr(line, '=');
        char *p, *e, *v;
        if (!eq) continue;
        *eq = 0;
        p = line;
        while (*p == ' ' || *p == '\t') p++;
        e = p + strlen(p);
        while (e > p && (e[-1] == ' ' || e[-1] == '\t' || e[-1] == '\r' || e[-1] == '\n')) *--e = 0;
        if (strcasecmp(p, key) != 0) continue;
        v = eq + 1;
        while (*v == ' ' || *v == '\t') v++;
        e = v + strlen(v);
        while (e > v && (e[-1] == '\r' || e[-1] == '\n' || e[-1] == ' ' || e[-1] == '\t')) *--e = 0;
        snprintf(out, n, "%s", v);
        break;
    }
    fclose(f);
}

static int tcp_probe(const char *host, int port, const char *path,
                     char *resp, size_t rn) {
    int s, rc = 0, n, soerr = 0;
    socklen_t slen = sizeof soerr;
    struct sockaddr_in sa;
    struct timeval tv;
    fd_set wf, rf;
    char req[512];

    if (resp && rn) resp[0] = 0;
    s = socket(AF_INET, SOCK_STREAM, 0);
    if (s < 0) return -1001;
    memset(&sa, 0, sizeof sa);
    sa.sin_family = AF_INET;
    sa.sin_port = htons((unsigned short)port);
    if (inet_pton(AF_INET, host, &sa.sin_addr) != 1) { rc = -1002; goto done; }

    fcntl(s, F_SETFL, fcntl(s, F_GETFL, 0) | O_NONBLOCK);
    if (connect(s, (struct sockaddr *)&sa, sizeof sa) < 0 && errno != EINPROGRESS) {
        rc = -1003;
        goto done;
    }
    FD_ZERO(&wf); FD_SET(s, &wf);
    tv.tv_sec = 2; tv.tv_usec = 0;
    if (select(s + 1, NULL, &wf, NULL, &tv) <= 0) { rc = -1004; goto done; }
    if (getsockopt(s, SOL_SOCKET, SO_ERROR, &soerr, &slen) < 0 || soerr != 0) {
        rc = -1005;
        goto done;
    }

    snprintf(req, sizeof req,
             "GET /%s HTTP/1.0\r\nHost: %s\r\nUser-Agent: pma-l5-trace\r\n\r\n",
             path, host);
    if (send(s, req, strlen(req), 0) <= 0) { rc = -1006; goto done; }
    FD_ZERO(&rf); FD_SET(s, &rf);
    tv.tv_sec = 2; tv.tv_usec = 0;
    if (select(s + 1, &rf, NULL, NULL, &tv) > 0) {
        n = (int)recv(s, resp, rn - 1, 0);
        if (n > 0) resp[n] = 0;
    }
    rc = 1;
    mark("holding connection 3000 ms");
    sleep(3);

done:
    close(s);
    return rc;
}

int main(void) {
    char host[64], ps[16], path[64], resp[512], buf[256];
    const char *home = getenv("HOME");
    int port, rc;
    char tmp[600];

    clock_gettime(CLOCK_MONOTONIC, &g_t0);
    snprintf(g_dir, sizeof g_dir, "%s/lab/l5", home ? home : ".");
    snprintf(g_logpath, sizeof g_logpath, "%s/artifacts/trace_demo.log", g_dir);
    snprintf(g_cfgpath, sizeof g_cfgpath, "%s/config.ini", g_dir);

    snprintf(tmp, sizeof tmp, "%s/lab", home ? home : ".");
    mkdir(tmp, 0755);
    mkdir(g_dir, 0755);
    snprintf(tmp, sizeof tmp, "%s/artifacts", g_dir);
    mkdir(tmp, 0755);

    g_log = fopen(g_logpath, "a");
    mark("== trace_demo_linux start pid=%d ==", (int)getpid());

    cfg_get("host", host, sizeof host, "127.0.0.1");
    cfg_get("port", ps, sizeof ps, "8080");
    cfg_get("path", path, sizeof path, "ping");
    port = atoi(ps);
    mark("config host=%s port=%d path=%s", host, port, path);

    {
        FILE *f = fopen("/etc/os-release", "r");
        if (f) {
            while (fgets(buf, sizeof buf, f)) {
                if (strncmp(buf, "PRETTY_NAME=", 12) == 0) {
                    printf("os = %s", buf + 12);
                    break;
                }
            }
            fclose(f);
        }
    }

    mark("tcp connect -> %s:%d (timeout 2s)", host, port);
    rc = tcp_probe(host, port, path, resp, sizeof resp);
    mark("tcp result rc=%d%s%s", rc, resp[0] ? " resp=" : "", resp[0] ? resp : "");

    mark("sleep 8000 ms");
    sleep(8);
    mark("== trace_demo_linux exit ==");
    if (g_log) fclose(g_log);
    return rc > 0 ? 0 : 1;
}
```

---

## 附录 C：虚构沙箱摘要（仅用于课堂核验）

> **声明**：以下内容是**为教学虚构**的摘要，不含任何真实样本、真实哈希、真实域名或 IP；所有地址均取自 RFC 2606/5737 保留段。

```text
样本名: sample-demo.bin
SHA-256: （课堂不提供；本表不填）
运行时长: 2.1 s
网络: 未观察到网络行为
进程: 创建 1 个子进程；创建互斥量 "demo-mutex"
文件: 写入 %TEMP%\demo.tmp（128 字节）
注册表: 写入 HKCU\Software\Demo\Settings
持久化: 未发现
```

核验提示：

1. 「未观察到网络行为」需要问：窗口多长？抓包点在哪？有没有做阳性对照？
2. 「创建互斥量」在 ProcMon 里通常**看不到**，需要 API 级观察或自报告；这条属于「无法用现有证据确认」。
3. 「未发现持久化」是**否定性结论**，必须说明检查了哪些自启动面、用什么数据源。
