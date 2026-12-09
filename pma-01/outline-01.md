# 恶意代码课 L1 讲义大纲：静态分析的第一小时（PMA 第1章）

> 定位：九维教学 · 恶意代码分析第一讲（90 分钟）。目标：学员拿到一个未知 PE，
> 能在**不运行**的前提下回答四个问题——是什么、能干什么、有什么线索、下一步怎么验。

## 学习目标（可验证）

1. 能安全搭建隔离分析环境（快照、断网、共享目录只读）。
2. 能用 `strings` + PE 头 + 导入表在 10 分钟内写出「功能假设」。
3. 能区分「静态线索」与「需要动态验证的假设」，不把猜测当结论。

## 时间表

| 分钟 | 内容 | 形式 |
|---|---|---|
| 0–10 | 恶意代码分析是什么、为什么先静态 | 讲述 |
| 10–25 | 安全环境：VM 快照、Host-only、共享目录、哈希留痕 | 演示 |
| 25–50 | 静态四件套：文件类型/哈希、strings、PE 头、导入表 | 现场跑 |
| 50–65 | 用导入表反推能力（网络/注册表/进程/加密） | 互动 |
| 65–80 | 练习：给定样本（无害 PE），10 分钟写假设清单 | 学员做 |
| 80–90 | 讲评 + 作业 | 收尾 |

## 现场命令（Linux 分析机）

```bash
file sample.exe && sha256sum sample.exe
strings -n 6 -el sample.exe | head -40
python3 - <<'PY'
import pefile
pe = pefile.PE("sample.exe")
print(hex(pe.OPTIONAL_HEADER.ImageBase), pe.FILE_HEADER.Machine)
for e in pe.DIRECTORY_ENTRY_IMPORT:
    print(e.dll, [i.name.decode() for i in e.imports][:8])
PY
```

> 没有 pefile 时用 `objdump -x` 或我们自研 `pe-info`（本仓库 tools/npm/pe-info，0.1.0 已发布）。

## 能力反推表（板书）

| 导入/字符串 | 可能能力 |
|---|---|
| `WinInet`/`WSAStartup`/URL | 下载器、C2 |
| `RegSetValue`/`Run` | 持久化 |
| `CreateRemoteThread`/`VirtualAllocEx` | 注入 |
| `CryptEncrypt`/`bcrypt` | 勒索/加密载荷 |
| `IsDebuggerPresent`/`rdtsc` | 反调试 |

## 作业（3 题）

1. 对一个无害样本列出「导入表 → 能力」≥5 条，并标注证据强度。
2. 用 `strings -el` 找出至少 2 条 Unicode 路径，说明为什么宽字符常被用来藏配置。
3. 写出该样本「下一步动态验证」的三条实验，并说明每条的风险与隔离要求。

## 合规与安全

- 只分析授权样本；样本哈希与来源写入报告，不传播样本本体。
- 分析机断网、快照可回滚；共享目录只读，防止样本逃逸。
- 不运行未知样本（本讲全程静态）；动态分析放到第 5 讲之后的隔离环境。
