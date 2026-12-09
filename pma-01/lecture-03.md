# 恶意代码课 L3 讲义：x86 汇编与 IDA 入门——函数、交叉引用、结构体

> 对应 PMA 第 4–5 章（x86 汇编基础、IDA Pro 入门）｜90 分钟｜投屏版
> 前置：L1 静态四件套、L2 隔离环境与首次动态观察
> 样本政策：只读**讲师自写、源码随讲义公开**的无害 PE，以及系统自带已签名程序的副本；本讲**不运行**、不联网、不安装新工具
> 产出：一张函数地图 + 一张结构体表，每个结论都带一条指令作证据

---

## 学习目标

学完本讲，你应当能：

1. 在 15 分钟内，对一个**去掉符号**的自写 PE 找出至少 6 个函数，写出每个函数的入口地址、参数、返回值与一句话职责。
2. 能沿着「入口 → CRT 启动 → `main`」「字符串 → 交叉引用 → 所在函数」「导入 → 调用点 → 调用者」三条路径中的任意两条，独立定位 `main`，并说明两条路径如何互证。
3. 能从 `[reg]`、`[reg+disp]`、`[reg+index*scale+disp]` 三类访问中，量出一个结构体的字段偏移、宽度与数组起点，并在 IDA 的 Local Types 中重建、应用该结构体。
4. 能解释 `-O0` 与 `-O2` 两种构建下函数数量、栈帧形态、常量位置为何不同，并说明「函数边界是编译产物，不是源码事实」。

---

## 本讲定位与产出

L1 教你们「不运行能问出什么」，L2 教你们「运行后能看到什么」。两讲都停在**行为**层面：它写了文件、它弹了窗、它没有联网。L3 往下走一层，回答「哪一段代码造成了这个行为」。

本讲只有两个硬产出：

1. **函数地图**：≥6 个函数，每个函数一行——入口、参数、返回值、职责、支持哪条假设。
2. **结构体表**：字段名（可后起）、偏移、宽度、类型、证据指令。

课堂上使用的样本全部由本讲附录 A 的源码编译，或在 L2 已经出现过。**不引入任何外部二进制。**

---

## 时间表（90 分钟）

| 分钟 | 内容 | 形式 | 对应页 |
|---|---|---|---|
| 0–08 | 回顾 L2；为什么还要读汇编 | 讲述 | S1–S3 |
| 08–25 | 寄存器、栈帧、调用约定 | 板书 + 单步 | S4–S7 |
| 25–40 | 指令意图、控制流形态、函数边界 | 讲述 + 随堂问答 | S8–S10 |
| 40–52 | 找 `main`、交叉引用、IDA 工作流 | 现场演示 | S11–S13 |
| 52–68 | 结构体：偏移、宽度、数组、对齐 | 现场演示 | S14–S17 |
| 68–80 | 实验：函数地图 + 结构体重建 | 分组实操 | S16–S18 |
| 80–90 | `-O0`/`-O2` 对照、讲评、作业 | 收尾 | S18–S20 |

> 若学员汇编基础薄弱，压缩 S9（控制流形态）到 5 分钟，把时间让给 S6（栈帧）与 S14–S15（结构体）。这两处是后面所有实验的地基。

---

## 讲稿

### 开场：从行为回到代码

**关键句｜动态分析告诉你「发生了什么」，汇编告诉你「为什么发生」。**

L2 结束时，你们能说出一个程序碰了哪个文件、弹了哪个窗、有没有外联，但说不清它凭什么这么做。今天往前走一层：打开它的代码，找到函数、找到调用关系、找到数据结构。这一层没有魔法，只有三件事——数据怎么流、栈怎么变、控制怎么走。把这三件事练熟，就能把 L1 的「能力假设」落到某条指令上。

**关键句｜寄存器是函数的「手」，栈是函数的「桌面」。**

先认八个 32 位寄存器：EAX 管返回值和累加，ECX 常当计数器，EDX 配合乘除，EBX、ESI、EDI 是被调用者要负责保存的，ESP 指栈顶，EBP 指栈帧，EIP 指下一条指令。x64 换了名字：前四个参数走 RCX、RDX、R8、R9，返回值在 RAX，调用前还要留 32 字节影子空间、保持 16 字节对齐。名字要熟，但更重要的是知道「谁负责保存」——它决定你能否相信寄存器里的值。

### 栈帧与调用约定

**关键句｜看到 `push ebp; mov ebp, esp`，就等于看到了函数的门。**

一次调用发生时，`call` 把返回地址压栈，被调函数通常先保存旧的 EBP，再把 EBP 固定到当前栈顶，然后 `sub esp, N` 给局部变量腾地方。于是参数在 `[ebp+8]`、`[ebp+0Ch]`，局部变量在 `[ebp-4]`、`[ebp-8]`。函数结束时 `mov esp, ebp; pop ebp; ret` 原路返回。这个「门」认熟了，函数边界就有了一半。但 `main` 这种局部变量多、又要对齐栈的函数，编译器可能把 EBP 指到帧内某个基准；这时帧大小要看 `sub rsp` 和最大 `[rbp-]` 偏移，不能只看序言两行。

**关键句｜调用约定错了，参数会全部读错，结论会全部反过来。**

cdecl 由调用者清栈，常见 `add esp, 8`；stdcall 由被调者清栈，常见 `ret 8`；fastcall 用 ECX、EDX 传前两个参数；x64 用寄存器加影子空间。判断约定不靠猜：看 `ret n`、看调用后的 `add esp`、看参数是从右往左压栈还是放进寄存器。写报告时把约定写进去，别人才能复核参数表。

### 指令与控制流

**关键句｜不要逐条翻译指令，要按「模式」读意图。**

`xor eax, eax` 是把 EAX 清零，不是加密；`test eax, eax` 是拿自己和零比较，后面通常跟 `jz`/`jnz`；`lea eax, [ebx+ecx*4]` 是算地址，也常被编译器拿来算乘法；`rep movs` 是整块复制，`rep stos` 是整块填充。把指令读成「它在维护什么数据」，比读成「它做了什么运算」更接近源码。读不懂的时候，问自己三个问题：这个值从哪来、要到哪里去、宽度是多少。

**关键句｜控制流只有三种骨架：分支、循环、跳转表。**

`if` 的骨架是 `cmp` 加条件跳转再加汇合点；循环的骨架是一条回跳边、一个计数器、一次边界比较；稠密 `switch` 的骨架是先做边界检查，再用 `jmp [table+eax*4]` 查表。优化后还会看到 `cmov`、位运算替代分支。形态会变，骨架不变：找到「决定去哪」的比较，控制流就清楚了。

**关键句｜IDA 的函数边界是算法猜的，你必须会复核。**

IDA 靠调用目标、序言字节、返回指令来切函数。多数时候很准，但遇到尾调用 `jmp`、多个函数共享尾声、把数据写进代码节、或者编译器把函数内联，它也会切错。复核的办法很土：看 `ret`/`retn` 是否落在边界内，看有没有指令跨过边界，看调用图里有没有「没有调用者的孤儿」。切错了就 `U` 取消、`P` 重建。不要因为 IDA 画了一条边界，就把它当事实。

### 找 main 与交叉引用

**关键句｜先找「人写的那段」，再往外扩。**

找 `main` 有三条路。第一条从入口走：`start` 进 CRT 启动代码，一路跟到 `__scrt_common_main_seh` 或 `mainCRTStartup`，最后调用 `main`。第二条从字符串走：Strings 窗口找到你自己的提示语，按 `X` 看谁引用了它，通常就在 `main` 或它调用的函数里。第三条从导入走：对 `MessageBoxA` 按 `X`，看调用点，再向上找调用者。三条路互相印证，比死记入口偏移可靠得多。

**关键句｜交叉引用是样本自己画出来的关系图。**

`X` 看「谁引用了我」，右键菜单看「我引用了谁」。代码引用告诉你调用与跳转关系，数据引用告诉你哪个函数碰了这个全局变量、这张表、这个字符串。分析导入表时，对每个可疑 API 按一次 `X`，你就得到一张「能力 → 调用点」的映射；这张映射就是报告的骨架。要特别留意通过函数指针的间接调用：导入表里看不到，`X` 也未必标得出来，但它常常是刻意隐藏的地方。

### 结构体重建

**关键句｜结构体不是猜名字，是量偏移。**

看到 `[ebx]`、`[ebx+4]`、`[ebx+14h]`，先别起名字，先量：每个字段被读写的宽度是 1、2、4 还是 8 字节？有没有 `[ebx+eax*4+1Ch]` 这种带缩放的访问？那是一个从 1Ch 开始的整数数组。把偏移、宽度、缩放三个信息凑齐，字段表就出来了；名字可以最后起，偏移不能错。IDA 的 Structures 窗口和 Local Types 就是干这个的：先把 C 声明粘进去，再把类型应用到指针上。

**关键句｜结构体的难点不在字段，在填充和对齐。**

`char name[16]` 后面跟一个 `int`，编译器可能插 0 到 3 字节填充；一个 44 字节的结构体，实际占的栈空间可能是 48。看到两个字段之间「没人用」的 4 字节，先怀疑对齐，不要马上编一个「隐藏字段」。验证方法有三个：看 `sizeof` 相关的常量、看数组相邻元素的步长、看 `memset`/`memcpy` 的长度。其中步长最诚实——它不会撒谎。

**关键句｜工具只加速，判断仍要靠证据。**

IDA Free 够用：空格切图形/文本，回车跟进，Esc 返回，`X` 看引用，`N` 改名，`;` 写注释，`Y` 改类型，`Shift+F12` 开字符串窗口，`Shift+F4` 开名字窗口，`Shift+F9` 开结构体窗口。Free 版没有 Hex-Rays 反编译，这不是坏事——本讲就是要你读汇编。版本不同快捷键可能略有差异，以窗口名为准；快捷键记不住就用菜单，别在课上跟工具较劲。

### 收尾

**关键句｜能指出「哪一行支持哪条假设」，才算真的会逆向。**

下课前每人交一张函数地图：至少 6 个函数、每个函数的入口、参数、返回值、一句话职责，以及它支持 L1 的哪条能力假设。再交一张结构体表：字段偏移、宽度、类型、证据指令。L4 我们会用同一套方法看下载、启动、持久化和注入，但只讲识别，不给样本。今天先把「读代码」这件事练成手感——手感来自你自己在 `objdump` 和 IDA 里一行一行对出来的东西，不来自我讲的任何一句话。

---

## Slide 大纲（20 页）

### S1 封面：x86 汇编与 IDA 入门
- 恶意代码课 L3｜PMA 第 4–5 章｜90 分钟
- 副标题：从「它做了什么」到「它凭什么这么做」
- 样本：自写无害 PE + 系统副本；全程只读
- 角标：不运行 · 不联网 · 不装新工具

**展示**：`assets/l3/s01-cover.png`（课程封面，含课程编号与安全级别）

### S2 回顾：L2 留下的三个问题
- 知道它写了临时文件，不知道哪个函数写的
- 知道它弹了窗，不知道参数从哪来
- 知道它没联网，不知道代码里有没有网络路径
- 今天用汇编回答「哪一行」

**展示**：`assets/l3/s02-recap.png`（L2 事件表，三处圈红）

### S3 本讲路线图与产出
- 三条线：数据流、栈帧、控制流
- 两个产出：函数地图、结构体表
- 一条纪律：每个结论配一条指令作证据
- 工具：IDA Free + objdump + pefile，互为对照

**展示**：`assets/l3/s03-roadmap.svg`（三条线汇到两个产出）

### S4 读汇编的三条线
- 数据：这个值从哪来、到哪去、宽度多少
- 栈：谁压栈、谁清栈、局部变量多大
- 控制：条件在哪、循环在哪、`switch` 怎么跳
- 读不懂时回到这三条线，不要逐条翻译

**展示**：无（板书三列）

### S5 寄存器速查
- x86：EAX/ECX/EDX/EBX/ESI/EDI/EBP/ESP/EIP
- 调用者保存 vs 被调用者保存
- x64：RCX/RDX/R8/R9 传参，RAX 返回
- x64：32 字节影子空间，16 字节栈对齐

**展示**：`assets/l3/s05-registers.png`（两栏对照表）

### S6 栈帧：一次调用的快照
- `call` 压返回地址，`ret` 弹出
- `push ebp; mov ebp, esp; sub esp, N`
- 参数从 `[ebp+8]` 起，局部从 `[ebp-4]` 起
- 尾声 `mov esp, ebp; pop ebp; ret`

**展示**：`assets/l3/s06-stackframe.svg`（栈从高到低，标出返回地址/旧 EBP/局部）

### S7 调用约定
- cdecl：调用者清栈，`add esp, N`
- stdcall：被调者清栈，`ret N`
- fastcall：ECX/EDX 传前两参
- x64：寄存器 + 影子空间；浮点走 XMM

**展示**：`assets/l3/s07-callingconv.png`（四种约定对照）

### S8 指令的意图
- `xor eax, eax` 清零；`test` 与零比较
- `lea` 算地址，也常算乘法
- `cmp` + `jcc` 是 if/循环的骨架
- `rep movs`/`rep stos` 是内联 memcpy/memset

**展示**：`assets/l3/s08-instructions.png`（左边指令，右边意图）

### S9 控制流的三种形态
- 分支：`cmp` + 条件跳转 + 汇合
- 循环：回跳边 + 计数器 + 边界比较
- `switch`：边界检查 + 跳转表 `jmp [table+eax*4]`
- 优化后：`cmov`、位运算替代分支

**展示**：`assets/l3/s09-cfg.png`（三张小 CFG）

### S10 函数边界
- 序言：`push ebp` / `sub rsp`
- 尾声：`leave` / `pop rbp; ret`
- stdcall 的 `ret N` 是强信号
- 陷阱：尾调用、共享尾声、内联、数据混入代码

**展示**：`assets/l3/s10-boundary.png`（正确边界 vs 被尾调用骗到的边界）

### S11 找 main 的三条路
- 入口 → CRT 启动 → `main`
- 字符串 → `X` 引用 → 所在函数
- 导入 → `X` 调用点 → 向上找调用者
- 三条路互证，别只信一条

**展示**：`assets/l3/s11-findmain.svg`（三条箭头指向 `main`）

### S12 交叉引用
- `X`：谁引用了我；右键：我引用了谁
- 代码引用 = 调用/跳转；数据引用 = 全局/字符串/表
- 对每个可疑 API 做一次 `X`，得到「能力 → 调用点」
- 间接调用（函数指针）是刻意隐藏的高发区

**展示**：`assets/l3/s12-xrefs.png`（对 `MessageBoxA` 按 `X` 的结果）

### S13 IDA Free 工作流
- 空格图形/文本；回车跟进；Esc 返回
- `N` 改名、`;` 注释、`Y` 改类型
- `Shift+F12` 字符串、`Shift+F4` 名字、`Shift+F9` 结构体
- Free 无 Hex-Rays：本讲就是要读汇编

**展示**：`assets/l3/s13-ida.png`（IDA 主界面，标出五个窗口）

### S14 结构体：从偏移到字段
- 先量宽度：1/2/4/8 字节
- 再量偏移：`[ebx]`、`[ebx+4]`、`[ebx+14h]`
- 看到 `[ebx+eax*4+1Ch]`：数组，基址 1Ch
- 名字最后起，偏移不能错

**展示**：`assets/l3/s14-struct.png`（访问列表 → 字段表）

### S15 结构体：数组、字符串、对齐
- 内联 `char[16]`：连续字节 + 传长度 `0x10`
- 数组步长 = 元素大小，用相邻元素验证
- 字段间「没人用」的字节，先怀疑对齐
- `sizeof` 常量、`memset` 长度是旁证

**展示**：`assets/l3/s15-layout.png`（带填充的内存布局）

### S16 现场演示：hello_gui 的函数地图
- 入口 → CRT → `main`
- 字符串 `PMA Lab L2` 的 `X`
- `CreateMutexA`/`MessageBoxA` 调用点
- 画出 5 个函数的调用图

**展示**：`assets/l3/s16-hello-map.png`（调用图 + 函数列表）

### S17 现场演示：struct_demo 的结构体
- `fill_player` 的常量写入 → 字段偏移
- `op_sum` 的 `[rax+rdx*4+0Ch]` → history 数组
- `main` 的 `wsprintfA` 参数 → 整体布局
- Local Types 定义后 `Y` 应用

**展示**：`assets/l3/s17-struct-demo.png`（IDA 结构体窗口 + 反汇编并排）

### S18 优化等级对照
- `-O0`：函数齐全、帧清晰、常量在指令里
- `-O2`：内联、常量折叠、函数符号消失
- 同一份源码，函数数量从 7 降到 1
- 结论：函数边界是编译产物，不是源码事实

**展示**：`assets/l3/s18-opt.png`（两次 `objdump -t` 对比）

### S19 常见误判与复核
- 把填充当隐藏字段
- 把 `xor` 当加密
- 把 thunk 当独立函数
- 把 IDA 的自动命名当事实

**展示**：`assets/l3/s19-mistakes.png`（四栏：误判 / 为什么 / 怎么复核）

### S20 作业与 L4 预告
- 函数地图 ≥6 个函数，含参数/返回/职责
- 结构体表：偏移/宽度/类型/证据
- 一页 `-O0` vs `-O2` 对比
- L4：下载、启动、持久化、注入的静态识别

**展示**：`assets/l3/s20-homework.png`（作业卡 + L4 路线图）

---

## 实验

> **环境**：Windows 分析机（Win10 x64，已装 MinGW 或 MSVC、IDA Free）与 Linux 分析机（Ubuntu，已装 binutils、python3、pefile）都在 L2 的 `base-tools` 快照里。**课上不下载、不安装**；缺工具就跳到「替代路径」，不要现场联网。
>
> **纪律**：本讲只读不运行；所有产物落 `C:\lab\l3`（Windows）与 `~/lab/l3`（Linux）；报告只写哈希，不传样本。

### 实验 0：重建样本与基线（Windows 分析机）

源码见附录 A。把 `struct_demo.c` 保存到 `C:\lab\l3\`，然后编译三个版本：

```powershell
# 【Windows 分析机】建目录、编译、去符号、算哈希
New-Item -ItemType Directory -Force C:\lab\l3 | Out-Null
Set-Location C:\lab\l3

# MinGW（推荐：与讲义实测输出一致）
gcc -O0 -g -Wall -o struct_demo_dbg.exe struct_demo.c -luser32
gcc -O0 -g -Wall -o struct_demo.exe     struct_demo.c -luser32
strip .\struct_demo.exe
gcc -O2    -Wall -o struct_demo_o2.exe  struct_demo.c -luser32

# 若用 MSVC（Developer Command Prompt），替代写法：
# cl /nologo /Od /Zi struct_demo.c user32.lib /Fe:struct_demo_dbg.exe
# cl /nologo /Od     struct_demo.c user32.lib /Fe:struct_demo.exe
# cl /nologo /O2     struct_demo.c user32.lib /Fe:struct_demo_o2.exe

Get-FileHash .\struct_demo*.exe -Algorithm SHA256 |
  Select-Object Hash,Path | Format-Table -AutoSize
```

> `strip` 在 MinGW 的 `bin` 下；MSVC 没有 `strip`，用 `/Od` 不加 `/Zi` 的产物即可，符号仍会比 MinGW 少。**不要**用 `-s` 编译 `struct_demo_dbg.exe`，否则实验 1 的符号表就没了。

### 实验 1：用 objdump 建函数地图（Linux 分析机）

把三个 exe 传到 Linux 分析机的 `~/lab/l3`（用 L2 的 `vmrun copyFileFromHostToGuest` 或只读共享，不要开可写共享）。

```bash
# 【Linux 分析机】
cd ~/lab/l3
file struct_demo*.exe
sha256sum struct_demo*.exe

# 带符号版本：先拿到函数清单（地址因构建而异，差几个字节正常）
objdump -t struct_demo_dbg.exe | grep -E ' (main|op_sum|op_max|op_xor|dispatch|grade_of|fill_player)$'

# 逐个看序言与尾声
objdump -d -M intel --disassemble=main        struct_demo_dbg.exe | head -70
objdump -d -M intel --disassemble=dispatch    struct_demo_dbg.exe | head -50
objdump -d -M intel --disassemble=op_sum      struct_demo_dbg.exe | head -40
```

**本机实测（MinGW 16.2.0，`-O0`）的参考值**：

| 函数 | 入口（VA） | 序言形态 | 说明 |
|---|---|---|---|
| `op_sum` | `0x1400014e0` | `push rbp; mov rbp,rsp; sub rsp,0x10` | 经典帧 |
| `op_max` | `0x140001531` | `push rbp; mov rbp,rsp; sub rsp,0x10` | 循环 + 比较 |
| `op_xor` | `0x14000158f` | `push rbp; mov rbp,rsp`（无 `sub rsp`） | 三条算术指令，叶子函数 |
| `dispatch` | `0x1400015b3` | `push rbp; mov rbp,rsp; sub rsp,0x20` | `-O0` 下是比较链 |
| `grade_of` | `0x140001631` | `push rbp; mov rbp,rsp`（无 `sub rsp`） | 字符表地址 + 比较 |
| `fill_player` | `0x14000166e` | `push rbp; mov rbp,rsp; sub rsp,0x20` | 常量写入 → 结构体偏移 |
| `main` | `0x1400016ee` | `push rbp; push rbx; sub rsp,0x128; lea rbp,[rsp+0x80]` | 非经典帧，见下 |

`main` 的序言值得单独讲：它没有 `mov rbp, rsp`，而是先 `sub rsp, 0x128`，再 `lea rbp, [rsp+0x80]`。这不是 IDA 切错，是编译器为了栈对齐和 varargs 把 EBP 放到了帧内某个基准。**判断帧大小要看 `sub rsp` 与所有 `[rbp-]` 访问的最大偏移**，不能只背两行序言。

再看去掉符号的版本，练习「没有名字也能找函数」：

```bash
# 【Linux 分析机】没有符号表，只剩地址与指令
objdump -d -M intel struct_demo.exe | grep -n 'push   rbp' | head -20
objdump -d -M intel --start-address=0x140001490 --stop-address=0x1400014b0 struct_demo.exe
```

第一条命令会列出所有「像函数开头」的位置；第二条看入口：它是一条 `jmp`，跳进 CRT 启动代码。**入口不是 `main`**，这是第一个要建立的直觉。

### 实验 2：用 pefile 做静态体检（Linux 分析机）

把下面的脚本保存为 `inspect_pe.py`：

```python
# 【Linux 分析机】inspect_pe.py：节区、入口、导入表
import sys
import pefile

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
    if s.Characteristics & 0x80000000:
        flags.append("W")
    if s.Characteristics & 0x20000000:
        flags.append("X")
    print("  %-8s va=%08x vs=%08x raw=%08x ent=%.2f %s" % (
        name, s.VirtualAddress, s.Misc_VirtualSize, s.SizeOfRawData,
        s.get_entropy(), "".join(flags) or "R"))

print("imports:")
if hasattr(pe, "DIRECTORY_ENTRY_IMPORT"):
    for e in pe.DIRECTORY_ENTRY_IMPORT:
        names = [i.name.decode(errors="replace") if i.name else "ord%d" % i.ordinal
                 for i in e.imports]
        print("  %-24s %s" % (e.dll.decode(errors="replace"), ", ".join(names[:12])))
else:
    print("  (none)")
```

```bash
# 【Linux 分析机】三个版本各跑一次，重点看入口与导入表差异
cd ~/lab/l3
python3 inspect_pe.py struct_demo.exe
python3 inspect_pe.py struct_demo_o2.exe
```

**预期**：`machine=0x8664`、`subsystem=3`（控制台）、入口在 `.text`；导入表里除了 `KERNEL32.dll`、`USER32.dll`，还有一组 `api-ms-win-crt-*` 转发 DLL——这是 MinGW 运行时的正常现象，不是可疑信号。`-O2` 版本入口与节区大小会变，导入表基本不变；**优化改变代码，不改变程序依赖**。

### 实验 3：在 IDA Free 里找 `main`（Windows 分析机）

```powershell
# 【Windows 分析机】定位 IDA Free；找不到就用实验 1 的 objdump 路径，不现场安装
$candidates = @(
  'C:\Program Files\IDA Free 9.0\ida64.exe',
  'C:\Program Files\IDA Free 8.4\ida64.exe',
  'C:\Program Files\IDA Free 8.3\ida64.exe',
  'C:\Program Files\IDA Freeware 7.7\ida64.exe'
)
$ida = $candidates | Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $ida) { throw 'IDA Free 未安装：改用 objdump/pefile 路径，课上不安装' }
& $ida 'C:\lab\l3\struct_demo.exe'
```

载入后按下面的顺序做，**每一步都记下地址**：

| 步骤 | 操作 | 你要回答的问题 |
|---|---|---|
| 1 | 打开后停在 `start`，按回车跟进 `jmp` | 入口跳到哪？是 `main` 吗？ |
| 2 | 一路跟进 CRT 初始化，直到出现 `call` 到某个「像业务代码」的函数 | 谁调用了 `main`？ |
| 3 | `Shift+F12` 打开字符串窗口，找 `PMA L3 struct demo` | 这条字符串在哪个节？ |
| 4 | 选中字符串按 `X` | 谁引用了它？函数边界是否合理？ |
| 5 | 在函数开头按 `N` 改名为 `main` | 改名后 `Shift+F3` 的函数列表多了谁？ |
| 6 | 在反汇编里选中 `MessageBoxA` 的导入，按 `X` | 调用点参数从哪来？ |

> 三条路径（入口、字符串、导入）至少走两条，并把两条路径得到的地址写在一起；一致才算定位成功。若 IDA 把某个函数切错，按 `U` 取消定义、`P` 重建，把这次「切错」记进实验记录——S19 要讲。

### 实验 4：结构体重建（Windows IDA + Linux 对照）

**Linux 侧先量偏移**：

```bash
# 【Linux 分析机】从常量写入量字段
objdump -d -M intel --disassemble=fill_player struct_demo_dbg.exe | head -45

# 从数组访问量基址与步长
objdump -d -M intel --disassemble=op_sum struct_demo_dbg.exe | sed -n '1,45p'
```

`fill_player` 里会看到一连串 `mov DWORD PTR [rax+disp], imm`；`op_sum` 里会看到 `mov eax, DWORD PTR [rax+rdx*4+0xc]`，而 `rdx` 在这之前被 `add rdx, 4` 调过。把这两个信息合起来，填下表：

| 字段 | 偏移 | 宽度 | 证据（写指令，不写猜测） |
|---|---|---|---|
| `id` | `0x00` | 4 | `mov dword ptr [rax], 0x3e9` |
| `name` | `0x04` | 16 | `add rax, 4` 后调 `lstrcpynA(..., 0x10)` |
| `flags` | `0x14` | 4 | `mov dword ptr [rax+0x14], 0x20` |
| `score` | `0x18` | 4 | `mov dword ptr [rax+0x18], 0x58` |
| `history[4]` | `0x1C` | 16 | `[rax+rdx*4+0xc]`，其中 `rdx=i+4`，等价于 `[rax+i*4+0x1c]` |
| `sizeof(Player)` | `0x2C` | 44 | 数组步长 4、栈上相邻变量间距 |

**Windows 侧在 IDA 里重建**：

1. `Shift+F1` 打开 Local Types，按 `Ins`，粘贴附录 A 的 `Player` 声明，确定；
2. 回到反汇编，双击 `fill_player` 的指针参数（IDA 显示为 `arg_0` 或 `[rbp+10h]`），把类型设为 `Player *`；
3. 对 `main` 里的结构体变量做同样的事；成功的话，`[rax+14h]` 会显示成 `p->flags`；
4. 对照 Linux 侧的表，检查每个偏移是否一致；不一致就回到指令，不要改表去迁就 IDA。

### 实验 5：`-O0` 与 `-O2` 对照（Linux 分析机）

```bash
# 【Linux 分析机】函数清单对比
objdump -t struct_demo_dbg.exe | grep -E ' (main|op_sum|op_max|op_xor|dispatch|grade_of|fill_player)$'
objdump -t struct_demo_o2.exe  | grep -E ' (main|op_sum|op_max|op_xor|dispatch|grade_of|fill_player)$' || true

# 看 main 里被内联后的常量与 XMM 复制
objdump -d -M intel --disassemble=main struct_demo_o2.exe | head -55
```

**要回答的三个问题**：

1. `-O2` 下还剩几个函数？其余去哪了？
2. `-O2` 的 `main` 里，`0x3e9`、`0x20`、`0x58`、`0x78` 分别对应源码里的什么？为什么 `dispatch` 的三个调用不见了？
3. 如果只按「函数个数」判断程序复杂度，会得出什么错误结论？

### 实验验收与提交

- 函数地图：≥6 个函数，含入口、参数、返回、职责、支持的假设；
- 结构体表：6 行（含 `sizeof`），每行有指令证据；
- 两张截图：IDA 的函数列表、结构体应用后的反汇编；
- 一段 200 字以内的说明：你遇到的**一次** IDA 切错或内联，怎么发现的，怎么复核的；
- 报告只写自写样本的 SHA-256，**不提交 exe**。

---

## 测验

1. 32 位 cdecl 函数中，第一个参数通常位于哪个地址？函数返回时由谁清理栈？
答案：`[ebp+8]`；由调用者清理（常见 `add esp, N`）。

2. `xor eax, eax` 与 `sub eax, eax` 在语义上是什么？为什么编译器爱用前者？
答案：都是把 EAX 置零；`xor` 编码更短、不依赖旧值、部分 CPU 上可打破依赖链。

3. IDA 把一个尾调用 `jmp` 的目标切成了独立函数，可能造成什么错误？怎么复核？
答案：可能把同一函数的尾部或共享尾声切成「孤儿函数」，导致调用图多出节点、参数错位；复核看 `ret`/`retn` 是否在边界内、有无指令跨边界、`X` 的调用来源是否合理，必要时 `U` 后 `P` 重建。

4. 看到 `mov eax, [rbx+rcx*4+1Ch]`，你能推出什么？还需要什么信息才能确定字段类型？
答案：`rbx` 指向一个结构体，`1Ch` 起是一个 4 字节元素数组，`rcx` 是索引；还需知道数组长度、`rcx` 的范围（边界检查）以及该偏移处是否被按 4 字节写入，才能确定是 `int[]` 还是指针数组。

5. 同一份源码 `-O0` 与 `-O2` 编译后，函数数量从 7 降到 1，最合理的解释是什么？
答案：`-O2` 把静态小函数内联进 `main` 并做常量折叠，符号被消除；这不是源码里少了函数，而是优化改变了函数边界。

---

## 评分表

| 项 | 权重 | 评分点 | 不合格示例 |
|---|---|---|---|
| 函数地图 | 30% | ≥6 个函数；入口/参数/返回/职责齐全；每条有指令证据 | 只抄 IDA 自动命名，无地址、无证据 |
| 结构体表 | 30% | 偏移、宽度、数组基址、`sizeof` 全对；填充有解释 | 字段名对但偏移错；把填充当隐藏字段 |
| `-O0`/`-O2` 对照 | 15% | 能解释内联、常量折叠、符号消失 | 只说「优化后变短了」 |
| 实验记录 | 15% | 命令可复制、地址可复核、失败有记录 | 只贴截图，无命令、无地址 |
| 安全规范 | 10% | 只读、不运行、不传样本、不上传平台 | 运行样本、上传哈希、开可写共享 |

**一票否决**：运行本讲样本、把样本或哈希上传第三方平台、把系统副本带出实验室。

---

## 常见坑与讲师备注

| 现象 | 原因 | 处理 |
|---|---|---|
| `objdump` 说 `file format not recognized` | binutils 未编入 PE 支持 | 改用 `pefile`；Windows 侧用 `dumpbin /disasm` 或 IDA |
| `--disassemble=main` 无输出 | 样本被 strip，符号没了 | 用 `struct_demo_dbg.exe`；或在 stripped 版按地址范围反汇编 |
| IDA 打开后停在 `start`，跟进就迷路 | CRT 启动代码长且多分支 | 改用字符串 `X` 路径；入口路径只用来确认「不是 main」 |
| 结构体偏移与讲义差 4 字节 | 编译器/版本不同，或对齐规则不同 | 以本机指令为准；先量 `sizeof` 与数组步长，再对表 |
| `main` 没有 `mov rbp, rsp` | 编译器把 EBP 指到帧内基准 | 看 `sub rsp` 与最大 `[rbp-]` 偏移；不要硬套两行序言 |
| `-O2` 下函数全消失 | 内联 + 常量折叠 | 这是教学点，不是失败；用 `-O0` 做结构体，用 `-O2` 讲边界 |
| IDA Free 没有 `F5` | Free 版不含 Hex-Rays | 本讲只读汇编；不要现场装插件或换工具 |
| 把 `api-ms-win-crt-*` 当可疑导入 | MinGW/UCRT 的正常转发 | 在报告里注明「运行时依赖」，不要写成能力 |

**讲师备注**：

- 本讲的核心不是「记住更多指令」，而是「用三条线把代码读成数据流」。学员卡住时，让他回答「这个寄存器现在指向什么、这个偏移是谁的字段」，通常就能自己走出来。
- 结构体实验要用**同一份源码的两个构建**对照，才能让「偏移是编译产物」这句话落地；不要只讲一张静态表。
- 不展示任何真实恶意家族、样本哈希、下载地址；案例只用本讲义的自写样本。
- 若时间不足，实验 5 可改为演示；但实验 4（结构体）不能砍，它是 L4 识别配置结构的基础。

---

## 安全与合规

1. **只读**：本讲不运行任何样本；`objdump`、`strings`、`pefile`、IDA 都只读文件。
2. **只用两类文件**：本讲义附录 A 编译出的无害 PE；`C:\Windows\System32` 下已签名程序的**副本**。
3. **不下载、不安装**：工具在 `base-tools` 快照中；缺工具走替代路径，课上不联网。
4. **不传播**：报告只写 SHA-256、路径、指令地址；不提交 exe，不上传任何平台。
5. **动态实验的门槛**：若课后要运行自写样本，必须复用 L2 的「断网 + 快照 + 只读共享 + 哈希留痕」四件套；本讲不要求运行。

---

## 附录 A：`struct_demo.c`（自写无害样本，完整源码）

```c
#include <windows.h>

typedef struct {
    unsigned int id;
    char         name[16];
    unsigned int flags;
    int          score;
    int          history[4];
} Player;

static int op_sum(const Player *p) {
    int s = (int)p->id + (int)p->flags;
    int i;
    for (i = 0; i < 4; i++) s += p->history[i];
    return s;
}

static int op_max(const Player *p) {
    int m = p->history[0];
    int i;
    for (i = 1; i < 4; i++) {
        if (p->history[i] > m) m = p->history[i];
    }
    return m;
}

static int op_xor(const Player *p) {
    return (int)(p->id ^ p->flags) ^ p->score;
}

static int dispatch(const Player *p, int op) {
    switch (op) {
    case 0: return op_sum(p);
    case 1: return op_max(p);
    case 2: return op_xor(p);
    case 3: return p->score - p->history[0];
    default: return -1;
    }
}

static const char *grade_of(int score) {
    if (score >= 90) return "A";
    if (score >= 75) return "B";
    if (score >= 60) return "C";
    return "D";
}

static void fill_player(Player *p) {
    p->id = 1001u;
    lstrcpynA(p->name, "pma-l3-demo", 16);
    p->flags = 0x20u;
    p->score = 88;
    p->history[0] = 10;
    p->history[1] = 20;
    p->history[2] = 30;
    p->history[3] = 40;
}

int main(void) {
    Player p;
    char line[160];
    int total;
    const char *g;

    fill_player(&p);
    total = dispatch(&p, 0) + dispatch(&p, 1) + dispatch(&p, 2);
    g = grade_of(p.score);

    wsprintfA(line, "id=%u name=%s score=%d grade=%s total=%d",
              p.id, p.name, p.score, g, total);
    MessageBoxA(NULL, line, "PMA L3 struct demo", MB_OK | MB_ICONINFORMATION);
    return 0;
}
```

> 程序只做三件事：填一个栈上的结构体、做几次整数运算、弹一个消息框。没有网络、没有注册表写入、没有持久化、没有注入。编译产物仅用于课堂静态阅读。
