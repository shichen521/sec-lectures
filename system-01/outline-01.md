# 系统课 L1 讲义大纲：从 C 到进程（CS:APP 第1–2章）

> 定位：九维教学 · 系统课第一讲（90 分钟）。目标不是讲完教材，而是让学员第一次把
> **「源码 → 汇编 → 进程 → 系统调用」** 串成一条可执行的链。

## 学习目标（可验证）

1. 能画出一行 C 赋值语句编译后的 3 条汇编指令，并说明 `%eax/%edi/0x4(%esp)` 的含义。
2. 能用 `strace` 解释一个 hello 程序真正发生了几次系统调用。
3. 能说清进程内存布局（text/data/bss/heap/stack）与「栈溢出为什么能改返回地址」。

## 时间表

| 分钟 | 内容 | 形式 |
|---|---|---|
| 0–5 | 开场：一个 `printf("hi")` 到底经过多少层？ | 提问 |
| 5–20 | 数据表示：字节、大小端、补码、指针 | 板书 |
| 20–40 | 从 C 到汇编：`gcc -S`、mov/lea、寄存器约定 | 现场编译 |
| 40–55 | 链接与加载：ELF 三段、动态链接器、`ldd` | 演示 |
| 55–70 | 进程与系统调用：`fork/execve/write`，`strace` 实跑 | 现场 |
| 70–85 | 内存布局与一次最小溢出实验（关闭 canary） | 实验 |
| 85–90 | 小结：本课三条链 + 作业 | 收尾 |

## 现场演示命令（预先验证）

```bash
gcc -O0 -S demo.c -o demo.s && grep -A6 'main:' demo.s
gcc -o hello hello.c && strace -c ./hello
readelf -h hello && ldd hello
```

## 最小溢出实验（容器内）

```c
void win(void){ puts("win"); }
void vuln(void){ char buf[16]; gets(buf); }
int main(void){ vuln(); }
```

```bash
gcc -fno-stack-protector -no-pie -o ov ov.c
python3 -c "print('A'*24 + '\\x<TBD>')" | ./ov
```

> 讲者注意：地址必须在现场用 `nm` 取，讲义里不写死；先演示崩溃，再由学员改偏移。

## 作业（3 题）

1. 用 `objdump -d` 找到 `vuln` 的 `ret` 地址偏移，并解释 `buf` 到返回地址为什么是 16+8。
2. 用 `strace -T` 找出 hello 最慢的一次系统调用，说明原因。
3. 关闭 ASLR 后重复实验，记录 `win` 地址变化；再打开 ASLR，解释为什么偏移不变而绝对地址变。

## 常见坑

- `gets` 在 glibc ≥2.34 被移除 → 用 `read(0, buf, 64)` 或在旧镜像里演示。
- 学员机器上 `-no-pie` 失效 → 检查 `gcc -v` 是否默认 PIE，必要时 `-fno-pie`。
- 容器未装 gdb → 实验用 `nm` + 崩溃地址足够，gdb 留给 L3。
