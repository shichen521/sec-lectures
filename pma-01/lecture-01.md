## 学习目标

见本讲开头「学习目标」小节。

# 恶意代码课 L1 讲义：静态分析的第一小时

> 对应 PMA 第 1 章（静态分析基础技术）｜90 分钟｜投屏版
> 前置：Windows 基本操作、命令行会用 `cd`/`dir`/`ls`；不需要汇编与逆向基础
> 样本政策：全程**不运行**任何样本；课上只读两类文件——系统自带已签名程序副本、讲师自写无害 PE
> 配套：`lecture-01-outline.md`（原始大纲）、`lecture-02.md`（下一讲）、`quiz.md`（12 题）

---

## 0. 本讲产出与投屏约定

学员离开教室时，手里应有一张写满字的 A4 纸：一个未知 PE 的「四问」答案、至少 5 条带证据强度的能力假设、2 条动态验证实验。这张纸就是本讲的唯一硬产出。

**截图/资产约定**：本目录下 `assets/l1/` 为截图目录，命名 `s<页码>-<主题>.png`（例：`s09-hash-win.png`）。首次开课现场截屏，课后按此命名归档；未归档前，slide 上用命令输出或占位框代替。讲义中所有「展示」均指投屏时切到该文件、该终端或该截图。

**命令标注**：`【Windows 分析机】` 指 Win10/11 分析 VM；`【Linux 分析机】` 指 Ubuntu 分析 VM；`【宿主机】` 指运行 VMware/VirtualBox 的物理机。同一件事给两套命令时，学员按自己机器选一套。

---

## 1. 学习目标（可验证）

1. 拿到一个未知 PE，**不运行**，在 10 分钟内回答：它是什么、可能能干什么、有哪些线索、下一步怎么验。
2. 能用「文件类型与哈希 → strings → PE 头 → 导入表」四件套，写出至少 5 条能力假设，并给每条标注证据强度（弱/中/强）。
3. 能区分「静态线索」与「需要动态验证的假设」，在报告里不把猜测写成结论。
4. 能说清分析机的四条入场纪律：快照、断网、只读共享、哈希留痕。

---

## 2. 时间表（90 分钟）

| 分钟 | 内容 | 形式 | 对应页 |
|---|---|---|---|
| 0–08 | 开场：为什么「先别双击」 | 讲述 + 提问 | S1–S3 |
| 08–20 | 分析螺旋、证据分级、安全四铁律 | 板书 | S4–S7 |
| 20–50 | 静态四件套：类型/哈希、strings、PE 头、导入表 | 现场演示 | S8–S14 |
| 50–65 | 导入表 → 能力反推（网络/持久化/注入/加密/反调试） | 互动填表 | S15–S17 |
| 65–80 | 练习：无害样本 10 分钟假设清单 | 分组实操 | S18–S19 |
| 80–90 | 讲评三个常见错误 + 作业 + L2 预告 | 收尾 | S20–S21 |

---

## 3. 讲稿

（开场，S1–S2）先讲一个真实的下午：一封「发票.zip」，里面是一个图标像 PDF 的 exe。同事说「我双击看看它干什么」。我说，这一双击，你就从分析员变成了受害者。恶意代码分析的第一课不是工具，是克制：在不知道它是什么之前，不要给它执行的机会。今天 90 分钟只做一件事——拿到一个未知 PE，不运行，回答四个问题：它是什么？可能能干什么？有哪些线索？下一步怎么验证？

（S3–S4）为什么先静态？因为静态分析成本最低、可回滚、不留副作用。运行样本，你得到的是「这一次、这台机器、这个配置下」的行为；不运行，你得到的是文件本身的结构与意图。PMA 第一章把分析定义成一个螺旋：提出问题、收集静态线索、形成假设、设计低成本验证、再回到问题。注意，假设不是结论。字符串里有一个网址，不等于它一定会联网；导入表里有下载函数，也不等于它这次会下载。我们要训练的是「证据等级」的意识。

（S5）我把证据分三级。弱证据：单个字符串、单个 API、文件属性，能提示方向但不能定性。中证据：一组相关 API，或者 API 与字符串互相印证。强证据：代码路径、解密后的配置，或者受控动态实验里可复现的行为。写报告时，每个判断后面都要跟一句「证据是什么、强度如何、还缺什么」。这句话会救你很多次。

（S6–S7）安全边界今天只讲「入场四条」，下一讲动手搭。第一，快照先行：任何运行前先拍快照，名字写进记录。第二，网络断开：Host-only，不给默认网关，不接 NAT 和桥接。第三，共享只读：能不给共享就不给，必须给就只读，剪贴板和拖放全关。第四，哈希留痕：样本进来先算 SHA-256，报告里写哈希不写样本本体。还有三条法律红线：只分析授权样本，不传播样本，不擅自上传第三方平台——上传等于公开，可能泄露客户数据，也可能违反授权。具体做法是：样本只在实验目录里以只读方式存在，报告里用编号引用；对外分享前先检查有没有客户名、内网 IP、账号。

（S8–S11）静态四件套，第一件是类型与哈希。Linux 上用 `file` 和 `sha256sum`，Windows 上用 `Get-FileHash` 或 `certutil`。先哈希再分析，原因有三个：身份唯一、报告可复现、样本可比对。不要相信扩展名，双扩展名和伪装图标是第一层欺骗。第二件是 strings：ASCII 用 `strings -n 6`，宽字符用 `strings -el`；Windows 用 Sysinternals 的 `strings64 -u`。重点看 URL、IP、注册表路径、文件路径、互斥量名、错误提示、PDB 路径和编译器版本。但 strings 会被骗：加壳、加密、编码之后，你看到的可能只是噪声。字符串少而乱，本身就是线索。

（S12–S13）第三件是 PE 头。看四个地方：Machine 判断 32/64 位；Subsystem 判断 GUI 还是控制台；入口点是否落在 `.text`；节区表是否正常。异常信号包括：入口不在代码节、节区名可疑、节区熵大于 7、时间戳明显不合理、没有签名。熵高不必然等于加壳，但「高熵 + 导入表极少 + 字符串很少」三个一起出现，就值得怀疑。还要看签名：无签名不必然是恶意，但签名与厂商不符、证书过期、或者签名后文件又被追加数据，都是需要解释的异常。

（S14–S17）第四件是导入表，也是今天最重要的能力来源。不要背 API，要按能力分组：网络、文件、注册表、服务、进程与内存、加密、反调试、动态加载。比如 `URLDownloadToFile` 加 `ShellExecute`，是「下载并执行」的强组合；`RegSetValueEx` 加上 `Run` 键字符串，是自启动；`CreateRemoteThread` 加 `VirtualAllocEx` 加 `WriteProcessMemory`，是注入的关键组合；`LoadLibrary` 加 `GetProcAddress` 提示它在运行时解析导入。但请记住：能力不等于行为。记事本也能写文件，写文件本身不是恶意。判断恶意要看组合、上下文和目的。

（S18–S19）现在做练习。实验目录 `C:\lab\` 里有两个文件：`notepad.exe` 的副本作为基线，另一个 `hello_gui.exe` 是讲师自写的无害样本，你们不知道它做什么。十分钟，三人一组，用四件套写出至少五条能力假设，每条标注证据和强度，再写两条「下一步怎么验证」。不要运行，不要上网查哈希。十分钟后讲评。

（S20–S21）讲评时我重点抓三个错误：把字符串当结论、把单个 API 当能力、把「没看到」当成「不存在」。最后留作业：一，对 `hello_gui.exe` 写五条「导入表 → 能力」推断并标强度；二，用 `strings -el` 找两条宽字符路径，解释为什么配置常藏在宽字符里；三，设计三条动态验证实验，写清风险和隔离要求。下一讲，我们才允许双击——而且只双击我们自己写的那个。

---

## 4. Slide 大纲（21 页）

### S1 封面：静态分析的第一小时
- 恶意代码课 · L1｜PMA 第 1 章｜90 分钟
- 副标题：不运行，也能回答四个问题
- 角标：授权样本 · 断网快照 · 不传播

**展示**：`assets/l1/s01-cover.png`（课程封面，含课程编号与安全级别）

### S2 三个下午：双击之前发生了什么
- 案例一：伪装成发票的压缩包，双击后开始加密共享盘
- 案例二：U 盘里的「简历.pdf.exe」，Autorun 已关但仍被手动运行
- 案例三：供应链安装包被替换，签名过期没人看
- 共同点：**执行即中招**；分析员的第一动作不是双击

**展示**：`assets/l1/s02-cases.png`（三张脱敏截图：邮件附件、双扩展名、过期签名；不使用真实家族名）

### S3 本讲四问与唯一产出
- 它是什么？（类型、架构、编译器、是否加壳）
- 可能能干什么？（导入表 + 字符串 → 能力假设）
- 有什么线索？（哈希、PDB、互斥量、配置残留）
- 下一步怎么验证？（受控动态实验，L2 起）
- 产出：一张 A4「假设清单」，不是一份「结论报告」

**展示**：`assets/l1/s03-four-questions.png`（四问卡片）

### S4 分析螺旋：问题 → 静态 → 假设 → 验证
- 先有问题，再找证据；不要「先跑一遍看看」
- 每轮只回答一个小问题，避免一次分析整个样本
- 静态与动态是互补，不是替代：静态给假设，动态给证据
- 报告里保留「已排除」的分支，方便复核

**展示**：`assets/l1/s04-loop.svg`（四步循环图；可现场用白板画）

### S5 证据分级：弱 / 中 / 强
- 弱：单个字符串、单个 API、文件属性 → 只能提示方向
- 中：相关 API 组合，或 API 与字符串互证 → 可写「很可能」
- 强：代码路径、解密配置、受控实验可复现 → 可写「确认」
- 铁律：结论后面必须跟「证据 + 强度 + 还缺什么」

**展示**：`assets/l1/s05-evidence.png`（三级证据表，含 3 个例子）

### S6 安全四铁律（入场版）
- 快照先行：运行前拍，名字进实验记录
- 网络断开：Host-only，无默认网关，不接 NAT/桥接
- 共享只读：能不给就不给；剪贴板、拖放全关
- 哈希留痕：先算 SHA-256，再谈分析
- 四件事缺一件，就不算「隔离环境」

**展示**：`assets/l1/s06-checklist.png`（四项勾选卡；详细搭建见 L2）

### S7 三条法律红线
- 只分析**授权**样本：书面授权或课程提供的样本
- 不传播样本本体：报告只写哈希、路径、行为
- 不擅自上传：第三方平台上传 = 公开样本，可能泄露客户数据
- 补充：不把样本带出实验室；不写入可执行附件发给他人

**展示**：无（口述 + 板书「授权 / 不传播 / 不上传」）

### S8 静态四件套：一条流水线
- ① 类型与哈希：先确认「它是什么文件」
- ② strings：快速捞配置、路径、提示语
- ③ PE 头：架构、入口、节区、异常信号
- ④ 导入表：把 API 翻译成能力假设
- 顺序有讲究：先低成本，再高成本；先全局，再局部

**展示**：`assets/l1/s08-pipeline.svg`（四步流水线，标注每步产出）

### S9 类型与哈希：给文件上「身份证」
- `file` 看 PE/ELF/脚本；`Get-FileHash`/`sha256sum` 算 SHA-256
- 先哈希的三个理由：身份唯一、报告可复现、样本可比对
- 不信扩展名：`发票.pdf.exe`、RLO 覆盖、图标伪装
- 记录：文件名、大小、哈希、来源、时间、分析机编号

**【Windows 分析机】**
```powershell
Get-FileHash .\hello_gui.exe -Algorithm SHA256
certutil -hashfile .\hello_gui.exe SHA256
```

**【Linux 分析机】**
```bash
file hello_gui.exe && ls -l hello_gui.exe
sha256sum hello_gui.exe
```

**展示**：`assets/l1/s09-hash-win.png`、`assets/l1/s09-hash-linux.png`（两终端各一张）

### S10 strings：先捞「人话」
- ASCII：`strings -n 6`；宽字符：`strings -el`（UTF-16LE）
- 优先看：URL/IP、注册表键、文件路径、互斥量、错误提示、PDB
- PDB 路径常泄露编译机用户名、项目名、构建目录
- 错误提示常暴露样本的「自我认知」：更新失败、授权过期、连接超时

**【Windows 分析机】**
```powershell
& 'C:\Tools\strings64.exe' -n 6 -u .\hello_gui.exe | Select-Object -First 40
```

**【Linux 分析机】**
```bash
strings -n 6 hello_gui.exe | head -40
strings -n 6 -el hello_gui.exe | head -40
```

**展示**：`assets/l1/s10-strings-ascii.png`、`assets/l1/s10-strings-unicode.png`

### S11 strings 的盲区：少、乱、假
- 加壳/加密后，字符串可能只剩一堆随机字节
- 字符串「很少 + 节区熵很高 + 导入表很少」= 优先怀疑加壳
- 字符串「很多但全是正常词」也可能是白利用/伪装
- 不要用一条字符串定性；把它当「线索」，不是「结论」

**展示**：`assets/l1/s11-packed-strings.png`（正常样本 vs 高熵样本的 strings 对比）

### S12 PE 头：四个必看字段
- `Machine`：0x14c = x86，0x8664 = x64
- `Subsystem`：GUI（2）还是控制台（3），影响运行方式
- `AddressOfEntryPoint`：是否落在 `.text` 内
- `TimeDateStamp`：是否晚于文件系统时间、是否未来时间
- 工具：`pe-info`（本仓库）、`pefile`、CFF Explorer、`objdump -x`

**【Windows 分析机】**
```powershell
pe-info .\hello_gui.exe
```

**【Linux 分析机】**
```bash
python3 - <<'PY'
import pefile
pe = pefile.PE("hello_gui.exe")
print("machine   ", hex(pe.FILE_HEADER.Machine))
print("subsystem ", pe.OPTIONAL_HEADER.Subsystem)
print("entry     ", hex(pe.OPTIONAL_HEADER.AddressOfEntryPoint))
print("imagebase ", hex(pe.OPTIONAL_HEADER.ImageBase))
for s in pe.sections:
    print(s.Name.rstrip(b"\x00").decode(), hex(s.VirtualAddress), round(s.get_entropy(), 2))
PY
```

**展示**：`assets/l1/s12-pe-headers.png`（`pe-info` 单行 JSON 输出，标出四个字段）

### S13 节区与熵：异常信号清单
- 正常：`.text/.rdata/.data/.rsrc`，熵大致 5–7
- 可疑：节区名怪（`.UPX0`、随机名）、可写可执行（W+X）
- 可疑：入口不在 `.text`、节区大小为 0 但虚拟大小很大
- 高熵 ≠ 一定加壳；高熵 + 少导入 + 少字符串才构成组合信号

**展示**：`assets/l1/s13-sections.png`（节区表截图，圈出熵与权限）

### S14 导入表：把 DLL 当「能力目录」
- 按 DLL 分组：`WS2_32`/`WININET`/`WINHTTP` = 网络
- `ADVAPI32` = 注册表/服务/令牌；`KERNEL32` = 文件/进程/内存
- `USER32`/`GDI32` = 界面；`CRYPT32`/`BCRYPT` = 加密
- 只有序号没有名字（ordinal-only）= 可能在藏导入
- `LoadLibrary` + `GetProcAddress` = 运行时解析，导入表会「骗人」

**【Linux 分析机】**
```bash
python3 - <<'PY'
import pefile
pe = pefile.PE("hello_gui.exe")
for e in pe.DIRECTORY_ENTRY_IMPORT:
    names = [i.name.decode() if i.name else f"ord{i.ordinal}" for i in e.imports]
    print(e.dll.decode(), names[:10])
PY
```

**展示**：`assets/l1/s14-imports.png`（按 DLL 分组的导入表）

### S15 能力反推（上）：网络与持久化
| 导入/字符串 | 能力假设 | 典型强度 |
|---|---|---|
| `InternetOpen` + `InternetReadFile` + URL | 下载器/C2 | 中–强（有 URL 时） |
| `WSAStartup` + `connect` + `send` | 自建 socket 通信 | 中 |
| `RegSetValueEx` + `...\CurrentVersion\Run` | 开机自启动 | 强（键路径互证） |
| `CreateService` + `StartService` | 服务持久化 | 强 |
| `CopyFile` + `FindFirstFile` | 自我复制/遍历 | 弱–中 |

**展示**：`assets/l1/s15-capability-1.png`（表格 + 每条右侧「还缺什么」）

### S16 能力反推（下）：注入、加密、反调试
| 导入组合 | 能力假设 | 典型强度 |
|---|---|---|
| `OpenProcess` + `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` | 进程注入 | 强（四件套齐全） |
| `CryptEncrypt`/`BCryptEncrypt` + 文件遍历 | 勒索/批量加密 | 中（需看密钥来源） |
| `IsDebuggerPresent` + `CheckRemoteDebuggerPresent` | 反调试 | 中 |
| `GetTickCount` + `Sleep` 大数值 | 沙箱延时/反自动化 | 弱 |
| `LoadLibrary` + `GetProcAddress` | 隐藏导入/插件化 | 中 |

**展示**：`assets/l1/s16-capability-2.png`（同上）

### S17 「假设」怎么写：一句话模板
- 模板：`该样本很可能具备【能力】，证据是【API/字符串组合】，强度【弱/中/强】，还需【验证实验】排除【替代解释】。`
- 反例：「它是下载器」——没有证据、没有强度、没有验证
- 正例：「很可能具备下载并执行能力：导入 `URLDownloadToFileA` 与 `ShellExecuteA`，字符串含 `http://` 与 `.exe`；强度中；需在断网 VM 观察是否发起 DNS/HTTP，以及落盘路径。」
- 每条假设都要能被一个实验证伪

**展示**：`assets/l1/s17-template.png`（模板 + 正反例对照）

### S18 现场演示：基线 vs 未知
- 先看 `notepad.exe`：正常 PE 的导入表、字符串、节区长什么样
- 再看 `hello_gui.exe`：同一套命令，记录差异
- 只读，不运行；所有命令在分析机执行
- 演示节奏：每件套 3 分钟，边跑边让学员猜下一步

**【Windows 分析机】**
```powershell
Get-FileHash .\notepad.exe, .\hello_gui.exe -Algorithm SHA256
pe-info .\notepad.exe
pe-info .\hello_gui.exe
```

**展示**：`assets/l1/s18-notepad.png`、`assets/l1/s18-hello.png`（两段输出并排）

### S19 练习：10 分钟假设清单
- 分组：3 人/组；角色：记录、命令、质疑
- 任务：≥5 条能力假设，每条带证据与强度；≥2 条动态验证实验
- 禁止：运行、联网查哈希、把「strings 有 URL」直接写成「会联网」
- 交付：A4 纸拍照上传，或填 `assets/l1/worksheet.md` 模板

**展示**：`assets/l1/s19-worksheet.png`（练习纸模板：假设/证据/强度/验证四列）

### S20 讲评：三个高频错误
- 错误一：把字符串当结论（「有 IP 就是 C2」）
- 错误二：把单个 API 当能力（「有 `CreateFile` 就是勒索」）
- 错误三：把「没看到」当「不存在」（没字符串 ≠ 没配置，可能加密了）
- 纠偏：回到证据分级；每条结论配一个「反证条件」
- 优秀作业展示：假设可证伪、证据可复核、验证有隔离方案

**展示**：`assets/l1/s20-errors.png`（三栏：错误说法 / 问题 / 改法）

### S21 作业与 L2 预告
- 作业 1：`hello_gui.exe` 的「导入表 → 能力」≥5 条，标强度
- 作业 2：`strings -el` 找 ≥2 条宽字符路径，解释为何配置常藏宽字符
- 作业 3：写 3 条动态验证实验，含风险与隔离要求（只写方案，不执行）
- L2：搭隔离环境，第一次运行——只运行我们自己写的 `hello_gui.exe`
- 提交：PDF/Markdown + 哈希记录；不提交样本本体

**展示**：`assets/l1/s21-homework.png`（作业卡 + L2 路线图）

---

## 5. 现场演示脚本（讲师用）

### 5.1 演示前检查（5 分钟）

```powershell
# 【Windows 分析机】确认样本与工具就位，全程只读
Get-ChildItem C:\lab\ | Select-Object Name,Length,LastWriteTime
Get-FileHash C:\lab\notepad.exe, C:\lab\hello_gui.exe -Algorithm SHA256
pe-info C:\lab\notepad.exe
```

```bash
# 【Linux 分析机】确认 pefile 可用；不可用时改用 objdump -x
python3 -c "import pefile, sys; print('pefile', pefile.__version__)"
```

> 若 `pe-info` 未安装：`npm i -g @wonzt/pe-info`（仅在分析机；本仓库 `tools/npm/pe-info` 可本地 `npm link`）。不能联网时改用 `python3` + `pefile` 或 `objdump -x`。

### 5.2 演示顺序（25 分钟）

1. `file` + 哈希：让学员记下两个哈希，强调「报告只写哈希」。
2. `strings`：先 ASCII 后宽字符；让学员圈出「像配置」的行。
3. PE 头：`pe-info` 一行 JSON，逐字段解释；再打开 CFF Explorer 看节区。
4. 导入表：按 DLL 分组念 3 组，让学员猜能力；先不公布答案。
5. 回到 S15–S16 表格对照，公布「猜对/猜错」，讲证据强度。

### 5.3 演示失败的回退

| 故障 | 回退 |
|---|---|
| `pe-info` 未安装/Node 不可用 | `python3` + `pefile`；再不行 `objdump -x` |
| `strings64.exe` 不存在 | Linux `strings`；或 PowerShell 读字节粗筛 |
| CFF Explorer 打不开 | 只用 `pe-info` + `objdump -x`，不依赖 GUI |
| 样本被 AV 删除（自写样本误报） | 从 `C:\lab\src` 重新编译；不要关闭宿主 AV |

---

## 6. 板书与互动设计

- **板书一**（S5）：画三级台阶「弱/中/强」，每级写一个例子，学员补充。
- **板书二**（S15–S16）：左列 API，右列能力，中间画箭头；让学员上黑板连线。
- **互动一**（S10）：投屏 strings 输出，学员举手说「这行值得追」，讲师追问「为什么」。
- **互动二**（S18）：先给 `hello_gui.exe` 的导入表，遮住字符串，让学员猜；再揭晓，制造「组合证据」的体感。
- **计时**：练习 10 分钟用可视化倒计时；超时组只展示一条最好的假设。

---

## 7. 作业（3 题，下次课交）

1. **导入表 → 能力**：对 `hello_gui.exe` 写 ≥5 条推断，每条格式为「能力 + 证据 + 强度 + 还缺什么」。至少包含 1 条「弱证据」并说明为什么弱。
2. **宽字符线索**：用 `strings -el`（Windows 用 `strings64 -u`）找出 ≥2 条 Unicode 路径或提示语，解释为什么恶意代码常把配置放在宽字符里（提示：API 的 `W` 版本、资源节、编码混淆）。
3. **动态验证设计**：写 3 条实验，每条包含「验证哪个假设、在哪台机器、用什么工具、看什么事件、风险、隔离要求」。**只写方案，不执行**；执行放到 L2 实验课。

**提交格式**：Markdown/PDF，含姓名、日期、样本哈希（`hello_gui.exe` 的 SHA-256）、分析机编号。**不提交样本本体**。

---

## 8. 讲师备注

- 本讲不运行任何样本；若学员问「为什么不直接跑」，用 S4 的成本/可回滚回答，并预告 L2 的受控运行。
- `hello_gui.exe` 由 L2 讲义 2.3 节源码编译，讲师课前自行构建；**不要**从网络下载任何「练习样本」。
- 不展示真实恶意家族名称、下载链接、样本哈希；案例全部脱敏，只讲行为模式。
- 若课堂时间不足，压缩 S13（节区与熵）为 2 分钟，保留 S15–S17 的能力反推与练习。
- 对零基础学员，`pefile` 脚本可只讲「输入是什么、输出哪三行」，不逐行解释 Python。
- 课后把学员的高频错误补进 `quiz.md` 的解析，形成下一轮的教学证据。

---

## 9. 本讲检查表（讲师自检）

- [ ] 投屏能显示终端字号 ≥ 18pt，学员后排可读
- [ ] 两个样本哈希已提前算好，写在 slide 备注里
- [ ] `pe-info`/`pefile`/`objdump` 三条路径至少一条可用
- [ ] 练习纸打印 30 份，或共享 `worksheet.md`
- [ ] 全程未运行样本；演示机无外网
- [ ] 未出现真实恶意家族名/链接/哈希
- [ ] 作业与 L2 的衔接已口述（下一讲只运行自写样本）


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
