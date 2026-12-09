# 第 2 讲：汇编速读与函数调用（CS:APP 第 3 章）

> 90 分钟｜讲义版｜前置：第 1 讲
> 目标：拿到一段 `objdump`，5 分钟内说出它干什么、参数在哪、返回什么。

## 学习目标

- 认出常用 8 个寄存器，说清参数、返回值、栈各用谁。
- 能读 `mov/lea/cmp/jmp/call/ret`，把 10 行汇编翻回 C。
- 能画一次函数调用的栈帧，解释 `call` 与 `ret` 为什么能配对。

## 讲稿

### 0–8 分钟｜开场：先猜，再拆

投影一段 `objdump -d`，只问三个问题：几个参数？返回值放哪？有没有调用别的函数？让学员先猜，再逐行验证。本讲只讲整数参数与返回值；浮点参数走 `%xmm0`–`%xmm7`，是另一套规则，先不混进来。拿到反汇编先找 prologue（`push %rbp; mov %rsp,%rbp`）和 epilogue（`pop %rbp; ret`），中间就是函数体；再看 `ret` 前 `%rax` 被谁赋值，返回值就清楚了。

**关键句：读汇编不是背指令，是追数据流——值从哪来、到哪去、存在寄存器还是栈槽。**

### 8–25 分钟｜寄存器：16 个名字，四组用途

16 个通用寄存器：rax、rbx、rcx、rdx、rsi、rdi、rbp、rsp、r8–r15。参数顺序记死：rdi、rsi、rdx、rcx、r8、r9；返回值 rax；rbp 帧基，rsp 栈顶。调用约定把寄存器分两类：caller-saved（rax、rcx、rdx、rsi、rdi、r8–r11）调用后可能被改；callee-saved（rbx、rbp、r12–r15）被调函数要用就先存再恢复。

**关键句：寄存器是公共白板，调用约定是「谁擦白板」的合同；不遵守合同，函数一多就互相踩值。**

再说 32 位别名：`%eax` 是 `%rax` 的低 32 位，写 `%eax` 会自动把高 32 位清零，这个规则常被用来省一条 `mov`。`%rsp` 特殊：`push/pop/call/ret` 都会隐式改它，别拿它当普通寄存器做算术。写汇编时先问自己：哪些值跨过一次调用还要用？跨就放 callee-saved 或栈，别赌调用者帮你保留。名字里的 ax/bx/cx/dx 是历史遗留，今天只剩约定用途，不必背全称。

### 25–42 分钟｜操作数与 mov/lea

AT&T 语法源在前：`movq %rdi, %rax` 是 rax = rdi。操作数三型：立即数 `$8`、寄存器 `%rax`、内存 `8(%rbp)`；完整寻址 `disp(%base,%index,scale)`，地址 = base + index×scale + disp，scale 只能是 1/2/4/8。`movq 8(%rbp), %rax` 就是读返回地址；`(%rax)` 是读 rax 指向的 8 字节。读内存指令先算地址，再看宽度；地址算错和宽度写错是两类不同的 bug。后缀 b/w/l/q 对应 1/2/4/8 字节，写错后缀就是写错宽度。

mov 家族：`mov` 搬家，`movzbl` 零扩展，`movsbl` 符号扩展。`movl $1, %eax` 只写 4 字节，硬件却把 rax 高 32 位清零；想只改低 8 位用 `movb`，高 56 位保留。`lea` 只算地址、绝不访存：`leaq 8(%rdi,%rsi,4), %rax` 得 rdi + 4×rsi + 8。编译器爱用 lea 做乘加，`leaq (%rdi,%rdi,2), %rax` 就是 3x。

**关键句：看到 lea 先别找内存，它九成在算数；看到 mov 才要问「读还是写、读几个字节」。**

### 42–58 分钟｜比较、跳转、call/ret

`cmp %rsi, %rdi` 算 rdi−rsi 并设标志位，不保存结果；`je/jne/jg/jle` 读标志位。ZF 表示结果为零，SF 表示负数，OF 表示有符号溢出，`jg` 的条件就是 ZF=0 且 SF=OF。`test %rax, %rax` 判零最常用，等价于和 0 比较。

`call` 做两件事：把下一条指令地址压栈，再跳到目标；`ret` 从栈顶弹出地址写回 rip。`leave` 是 `mov %rbp,%rsp; pop %rbp` 的缩写。返回地址就是 `call` 的下一条指令；gdb 里 `x/gx $rsp` 看到的就是它，`bt` 也靠它回溯。递归就是同一套栈帧一层层叠上去，`bt` 里每多一行，就多一个返回地址。

**关键句：call 的本质是「把回来的路存进栈」，ret 是「从栈里取回那条路」；栈被写坏，路就丢了。**

### 58–75 分钟｜栈帧、参数与对齐

进入函数：`push %rbp; mov %rsp,%rbp`。此时 `(%rbp)` 是旧的 rbp，`8(%rbp)` 是返回地址，局部变量在 rbp 下方。前 6 个整型参数走寄存器，第 7 个起由调用者在栈上分配；被调者入口处 `(%rsp)` 是返回地址，第一个栈参数在 `8(%rsp)`。

对齐规则：call 之前 rsp 必须是 16 的倍数，call 压入 8 字节，所以函数入口 rsp % 16 == 8。理解这条，才能看懂 prologue 里偶尔多出来的 `sub $8,%rsp`。另外，叶子函数可能不建完整帧，直接用 rsp 寻址，甚至用 rsp 下方 128 字节的 red zone 存临时值；看到没有 push 也不要奇怪。

**关键句：栈帧是「这次调用的全部家当」；rbp 是门牌，rsp 是当前堆到哪，返回地址永远在 rbp+8。**

参数和局部变量在 `-O0` 的帧里都会落到栈上，所以越界写局部变量，第一个遭殃的往往是 saved rbp 和返回地址；知道这张图，再看 canary、ASLR、ROP，都只是围绕它做攻防。

### 75–88 分钟｜逐行读 10 行

`long sum(long a, long b){ long t = a + b; return t; }` 与一个调用它的 `main`：

```c
long sum(long a, long b) {
    long t = a + b;
    return t;
}
int main(void) { return (int)sum(1, 2); }
```

其 `-O0` 典型输出如下（偏移与指令条数以现场 `objdump` 为准）：

```asm
sum:
    pushq   %rbp
    movq    %rsp, %rbp
    movq    %rdi, -24(%rbp)
    movq    %rsi, -16(%rbp)
    movq    -24(%rbp), %rax
    addq    -16(%rbp), %rax
    movq    %rax, -8(%rbp)
    movq    -8(%rbp), %rax
    popq    %rbp
    ret
```

逐行：建帧；a 存 -24，b 存 -16；a 读进 rax；加 b；t 存 -8；t 读回 rax；恢复 rbp；返回。每条都能指回一行 C。为什么 t 要存回栈再读出来？因为 `-O0` 把每个变量都当成内存对象，不跨语句留在寄存器里。对着 `gcc -S` 的 `.s` 和 `objdump` 的机器码看同一段，能同时学会语法和编码。`-O2` 只剩 `leaq (%rdi,%rsi), %rax; ret` 两条。

**关键句：-O0 的指令是「存参数—读参数—算—存结果」四步的展开；认出这四步，读多长的函数都不慌。**

### 88–90 分钟｜小结

寄存器、寻址、call/ret、栈帧四件事。作业：用 gdb 在 `call sum` 处停一次，打印 rsp 和栈顶 4 个 8 字节。下讲把控制流补全：if/while/switch 在汇编里长什么样。

---

## slide 大纲（20 页 / 90 分钟）

> 未标「演示」的页为纯讲授。命令按 Ubuntu 22.04 + gcc/binutils/gdb 编写，输出以现场为准。先把讲稿里的 `sum.c` 存盘；S13 会编译出 `./sum`，S9 的 lea 演示另编 `-O2` 版 `./sum2`。

### S1 封面：5 分钟读一个函数（0 min）

- 90 分钟，四个部件
- 先猜后拆
- 目标：objdump 不再是天书

### S2 路线图（3 min）

- 寄存器 → 寻址 → 控制流 → 栈帧
- 一条主线：数据流
- 最后逐行读 10 行

### S3 16 个通用寄存器（8 min）

- rax/rbx/rcx/rdx
- rsi/rdi/rbp/rsp
- r8–r15
- rip 不是通用寄存器

### S4 参数与返回值（12 min）

- rdi、rsi、rdx、rcx、r8、r9
- 返回值 rax
- 32 位别名 eax/edi
- 写 eax 清零高 32 位

### S5 caller / callee-saved（16 min）

- 调用者保存：rax、rcx、rdx、rsi、rdi、r8–r11
- 被调者保存：rbx、rbp、r12–r15
- 违约 = 互相踩值

### S6 AT&T 操作数（22 min）

- 源在前：`movq %rdi,%rax`
- 立即数 `$8`
- 内存 `8(%rbp)`
- 完整式 `disp(base,index,scale)`

### S7 宽度后缀（25 min）

- b/w/l/q = 1/2/4/8 字节
- `movb/movw/movl/movq`
- 写错后缀 = 写错宽度
- 例子：`movl $1,%eax`

### S8 mov 家族（28 min）

- `mov` 搬家
- `movzbl` 零扩展
- `movsbl` 符号扩展
- 扩展是为了放进更宽的寄存器

### S9 lea 是什么（32 min）

- 只算地址，不访存
- `leaq 8(%rdi,%rsi,4),%rax`
- 结果 = rdi+4×rsi+8
- 演示：`gcc -O2 -o sum2 sum.c && objdump -d --no-show-raw-insn sum2 | sed -n '/<sum>:/,/^$/p'`

### S10 lea 做乘加（35 min）

- `leaq (%rdi,%rdi,2),%rax` = 3x
- 一条指令代替 imul
- 编译器高频使用
- 看到 lea 先算数，别找内存

### S11 算术与 cmp/test（40 min）

- add/sub/imul/neg
- `cmp %rsi,%rdi` 算 rdi−rsi
- `test %rax,%rax` 判零
- 都不保存结果，只设标志

### S12 条件跳转（44 min）

- `je/jne` 看 ZF
- `jg/jl` 看 ZF/SF/OF
- cmp 后紧跟 jcc
- 读法：先 cmp，再问跳不跳

### S13 call 做了什么（48 min）

- 压返回地址
- 跳到目标
- 栈顶变成返回地址
- 演示：`gcc -O0 -g -o sum sum.c && gdb -q -batch -ex 'break sum' -ex run -ex 'x/4gx $rsp' ./sum`

### S14 ret 与 leave（52 min）

- ret 弹地址进 rip
- call/ret 必须配对
- `leave` = `mov %rbp,%rsp; pop %rbp`
- 栈坏了，ret 就飞

### S15 栈帧布局（58 min）

- `(%rbp)`：旧 rbp
- `8(%rbp)`：返回地址
- 局部变量在 rbp 下方
- rsp 向下长

### S16 参数与对齐（63 min）

- 前 6 个走寄存器
- 第 7 个起在栈上
- 入口 `8(%rsp)` 是第一个栈参数
- call 前 rsp % 16 == 0，入口 == 8

### S17 逐行读（上）（68 min）

- 1–2：push/mov 建帧
- 3–4：a、b 存栈
- 5–6：读 a，加 b
- 对应 C 的 `a+b`

### S18 逐行读（下）（73 min）

- 7–8：t 存栈再读回
- 9–10：pop/ret
- 每条指回一行 C
- 演示：`objdump -d --no-show-raw-insn sum | sed -n '/<sum>:/,/^$/p'`

### S19 -O2 对比（78 min）

- 只剩 `leaq (%rdi,%rsi),%rax`
- 加 `ret`，共 2 条
- 参数没进内存
- 演示：`gcc -O2 -S sum.c -o sum.s && sed -n '/sum:/,/ret/p' sum.s`

### S20 gdb 现场 + 作业（83 min）

- `break sum`、`run`
- `info registers rdi rsi rsp rbp`
- `x/4gx $rsp`、`bt`
- 演示：`gdb -q -batch -ex 'break sum' -ex run -ex 'info registers rdi rsi rsp rbp' -ex 'x/4gx $rsp' -ex bt ./sum`
- 作业：见 README


## 实验

```bash
# 本讲配套实验见 docs/teaching/2026-12-09-system-01；命令块可直接复制到分析机执行
pwd && ls -la
```

实验要求：按讲义时间表完成现场演示，记录实际输出（地址、偏移、系统调用次数），与讲义预期差异写进课堂记录。

## 测验

1. 栈帧中返回地址相对 buf 的偏移由什么决定？
答案：由编译器分配的栈槽大小决定；-O0 下通常 16 字节填充 + 8 字节 saved rbp。

2. -fno-stack-protector 与 -no-pie 各关闭什么？
答案：-fno-stack-protector 关闭 canary 校验；-no-pie 关闭地址随机化基址，代码绝对地址固定。

3. 为什么 strace -c 能看到 write 而看不到 printf？
答案：printf 是 libc 用户态缓冲函数，最终才调用 write；strace 只跟踪系统调用。

4. 动态链接的符号解析发生在什么时候？
答案：默认惰性绑定：首次调用 PLT 时解析；也可启动时立即解析（-z now / LD_BIND_NOW）。

5. 关闭 ASLR 后重复实验，win 的绝对地址如何变化？
答案：不变；但 buf 偏移不变时返回地址目标固定，才能稳定跳转。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂练习 | 30% | 实验记录完整、差异有解释 |
| 作业 | 40% | 3 题全做，证据可复现 |
| 课堂参与 | 30% | 能复述本讲要点 |
