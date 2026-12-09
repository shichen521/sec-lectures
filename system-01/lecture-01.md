# 第 1 讲：从 C 到进程（CS:APP 第 1–2 章）

> 90 分钟｜讲义版｜幻灯片见文末「slide 大纲」
> 主线只有一条：源码 → 汇编 → 可执行文件 → 进程 → 系统调用。

## 学习目标

- 能说出一行 C 在 `-O0` 和 `-O2` 下各变成几条指令，并解释 `%rdi`、`%rax`、`8(%rbp)`。
- 能用 `strace` 指出 hello 程序真正进入内核的那一次调用。
- 能画出进程内存布局，并解释 `buf[16]` 到返回地址为什么是 24 字节。

## 讲稿

### 0–5 分钟｜开场：printf 不是一条指令

先问：屏幕上出现 hi，中间发生了什么？学员通常答「printf 打印」。追问：printf 是函数，函数最终要落到指令；指令只能读写内存和寄存器，谁去碰屏幕？

完整答案有四层：C 库把格式化结果放进缓冲区，缓冲区满、遇到换行（终端行缓冲）或程序退出时调 `write`，内核把字节交给终端驱动，驱动才让像素变化。

**关键句：printf 只负责把字节放进缓冲区，真正写屏幕的是内核里的驱动；用户态主动请求内核的唯一入口叫系统调用。**

本讲把这条链拆成四段，每段都给一条可复现的命令。

### 5–20 分钟｜数据表示：类型只是解释方式

从 bit 讲到 byte：8 个 bit 一个字节，内存按字节编号，地址就是编号。同一个 4 字节 `0x01020304`，小端机器低地址放 `04`。补码让减法变成加法：`-1` 就是全 1；8 位补码能表示 -128 到 127，超出就回绕，而 C 标准把有符号溢出定为未定义行为——这是后面很多漏洞的源头。指针不神秘，它就是一个 64 位无符号整数，类型只决定解引用时读几个字节。

**关键句：C 里每个值在机器里都是一串字节；类型系统只决定「怎么解释这串字节」，不改变字节本身。**

现场用几行 C 打印 `p[0]`，让学员亲眼看到 `04`，比讲十遍小端有用。

```c
#include <stdio.h>
int main(void) {
    int x = 0x01020304;
    unsigned char *p = (unsigned char *)&x;
    printf("%02x\n", p[0]);
    return 0;
}
```

### 20–40 分钟｜从 C 到汇编：编译器不神秘

`gcc -O0 -S` 生成 `.s`。以 `long inc(long x){return x+1;}` 为例：`-O0` 会老实 push rbp、把参数从 `%rdi` 存到 `-8(%rbp)`、再读回 `%rax`、`addq $1`、pop、ret，七八条；`-O2` 只留 `leaq 1(%rdi), %rax` 和 `ret` 两条。

```c
long inc(long x) { return x + 1; }
```

**关键句：-O0 是「逐句翻译」，-O2 是「先理解再重写」；读漏洞要看 -O0，看真实行为要看 -O2。**

编译时加 `-fverbose-asm` 能把变量名作为注释留在 `.s` 里，初学很省力；但 `objdump` 反汇编没有这些注释，最终要练到只看指令。

寄存器先记四个：`%rdi` 第一参数、`%rsi` 第二参数、`%rax` 返回值、`%rsp/%rbp` 栈顶与帧基。教材旧例常写 `%edi/%eax/%esp`，那是同名寄存器的 32 位版本，读到要会自动换算。

### 40–55 分钟｜链接与加载：文件怎么变成内存

`readelf -h` 看 ELF 头，`readelf -S` 看节：`.text` 代码、`.data` 已初始化全局变量、`.bss` 未初始化（文件里不占空间）、`.rodata` 常量。`ldd ./hello` 列出依赖的共享库和动态链接器。

`readelf -l` 看的是段（`LOAD` 等），`readelf -S` 看的是节；段是装载单位，节是链接单位，别混。

**关键句：可执行文件不是「正在运行的程序」，它只是一张交给装载器的地图；装载器按段映射，动态链接器再把库接上。**

所以同一份二进制换台机器可能跑不起来——不是代码错，是地图上的库找不到。静态链接把库拷进文件，体积大但自包含；动态链接省空间，代价是依赖环境；`file ./hello` 能一眼看出是 static 还是 dynamic。

### 55–70 分钟｜进程与系统调用：用户态只负责敲门

程序是静态文件，进程是运行实例。`fork` 复制一份地址空间，父子各有一份；`execve` 不创建新进程，只把当前进程的代码和数据整体换掉；`write` 才把字节交给内核。用 `strace -c ./hello` 看系统调用清单，用 `strace -T -e trace=write ./hello` 只看写。

```c
#include <stdio.h>
int main(void) { printf("hi\n"); return 0; }
```

**关键句：用户态不能直接碰硬件，所有「对外部世界的动作」都要翻译成系统调用；strace 就是这句翻译的字幕。**

提醒：`printf` 有缓冲，输出到终端和管道的 write 次数可能不同，别背数字，看现场。另：`strace` 看系统调用，`ltrace` 看库函数调用，两者都看不到 CPU 指令流，那是 gdb 的活。

### 70–85 分钟｜内存布局与最小溢出

从低到高画：text、data、bss、heap（向上长）、共享库、stack（向下长）。调用时 `call` 压返回地址，进函数 `push %rbp; mov %rsp,%rbp`，局部变量在 `%rbp` 下方。`char buf[16]` 在 `-16(%rbp)`，往上 8 字节是 saved rbp，再往上 8 字节才是返回地址，所以偏移 24。编译器可能插入对齐填充，若 `buf` 不在 `-16(%rbp)`，实际偏移以 `objdump` 为准。

**关键句：栈溢出不是「写坏数据」，是「用写数据的权利改了控制流」——返回地址和 buf 在同一块连续内存里。**

实验用 `read(0, buf, 64)` 读 64 字节进 16 字节缓冲区，覆盖返回地址跳到 `win`。注意 Ubuntu 22.04 的 glibc 2.35 已移除 `gets`，统一用 `read`；`win` 地址必须现场 `nm` 取，不写死。

```c
#include <unistd.h>
void win(void)  { write(1, "win\n", 4); }
void vuln(void) { char buf[16]; read(0, buf, 64); }
int main(void)  { vuln(); return 0; }
```

### 85–90 分钟｜收尾

三条链：表示链（bit → 类型）、编译链（C → asm → ELF）、运行链（进程 → syscall）。作业见 README；下讲先不碰漏洞，先把汇编读顺。

---

## slide 大纲（18 页 / 90 分钟）

> 未标「演示」的页为纯讲授。所有命令在 Ubuntu 22.04 的 `gcc`/`binutils` 环境执行，输出以现场为准。演示源码见讲稿：`endian.c`、`inc.c`、`hello.c`、`ov.c`。

### S1 封面：从 C 到进程（0 min）

- 90 分钟，一条主线
- 三个问题：谁在跑？跑在哪？怎么碰屏幕？
- 本讲产出：三条链 + 一次真实溢出

### S2 路线图（2 min）

- 表示 → 编译 → 加载 → 运行
- 每段一条命令
- 先跑通，再讲原理

### S3 一个 printf 的旅程（5 min）

- 用户态：缓冲、格式化
- 内核态：write、驱动
- 关键：唯一入口是系统调用
- 演示：`gcc -o hello hello.c && strace -e trace=write ./hello`

### S4 bit / byte / 地址（8 min）

- 1 字节 = 8 bit
- 内存按字节编号
- 地址 = 编号，不是「变量名」
- 演示：`gcc -O0 -o endian endian.c && ./endian`

### S5 小端与补码（11 min）

- 低地址放低位
- `0x01020304` 首字节 `04`
- `-1` 是全 1
- 演示：`printf '\004\003\002\001' > endian.bin && od -An -tx1 endian.bin`

### S6 指针就是地址（14 min）

- 64 位无符号整数
- 类型决定读几个字节
- `*p` = 按类型解释内存
- 思考：`char*` 加 1 为什么只走 1 字节

### S7 编译四阶段（17 min）

- 预处理 → 编译 → 汇编 → 链接
- `gcc -E/-S/-c`
- `.s` 是可读产物
- 演示：`gcc -O0 -S inc.c -o inc.s && sed -n '/inc:/,/ret/p' inc.s`

### S8 -O0 与 -O2（22 min）

- `-O0`：七八条，逐句翻译
- `-O2`：两条，`leaq 1(%rdi), %rax`
- 读漏洞用 -O0，看行为用 -O2
- 演示：`gcc -O0 -o inc inc.c && objdump -d --no-show-raw-insn inc`

### S9 寄存器四件套（27 min）

- `%rdi/%rsi`：前两个参数
- `%rax`：返回值
- `%rsp/%rbp`：栈顶与帧基
- 32 位别名：`%edi/%eax/%esp`

### S10 mov 与 lea（32 min）

- AT&T：源在前
- `movq %rdi, %rax` = rax←rdi
- `8(%rbp)`：基址 + 偏移
- `lea` 只算地址
- 演示：`gcc -O2 -o inc2 inc.c && objdump -d --no-show-raw-insn inc2 | sed -n '/<inc>:/,/^$/p'`

### S11 ELF 头与节（38 min）

- ELF 头：入口、架构
- `.text/.data/.bss/.rodata`
- `.bss` 不占文件空间
- 演示：`readelf -h ./hello && readelf -S ./hello | head -20`

### S12 段映射与动态链接（43 min）

- 装载器按段映射
- 动态链接器路径
- `ldd` 看依赖
- 演示：`readelf -l ./hello | grep interpreter && ldd ./hello`

### S13 程序 vs 进程（48 min）

- 程序是文件
- 进程是运行实例
- 各有独立地址空间
- 思考：同一程序开两个窗口，变量会共享吗

### S14 fork / execve / write（52 min）

- `fork`：复制地址空间
- `execve`：换掉程序映像
- `write`：把字节交给内核
- 三者顺序决定 shell 的行为

### S15 strace 实跑（58 min）

- `-c`：按调用汇总
- `-T`：每调用耗时
- `-e trace=`：只看一类
- 演示：`gcc -o hello hello.c && strace -c ./hello`、`strace -T -e trace=write ./hello`

### S16 内存布局（66 min）

- 低 → 高：text/data/bss/heap
- 共享库在中间
- stack 向下长
- `%rsp` 指当前栈顶

### S17 栈帧与返回地址（72 min）

- `call` 压返回地址
- `push %rbp; mov %rsp,%rbp`
- 返回地址在 `8(%rbp)`
- buf 到返回地址 = 16 + 8
- 演示：`gcc -fno-stack-protector -no-pie -o ov ov.c && objdump -d --no-show-raw-insn ov | sed -n '/<vuln>:/,/^$/p'`

### S18 最小溢出 + 收尾（78 min）

- 关 canary、关 PIE
- 24 字节 + 8 字节目标地址
- 先崩溃，再改偏移
- 演示：`gcc -fno-stack-protector -no-pie -o ov ov.c && nm ov | grep win`
- 作业：见 README

> 覆盖地址的 payload 需现场用 `nm` 取 `win` 地址后拼接，**（待现场验证）**，讲义不写死字节。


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
