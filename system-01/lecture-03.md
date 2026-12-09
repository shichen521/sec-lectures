# 第 3 讲：链接与加载：ELF、符号、GOT/PLT、动态链接（CS:APP 第 7 章）

> 90 分钟｜讲义版｜前置：第 1–2 讲
> 主线：名字 → 符号 → 地址；文件 → 段 → 内存；调用 → PLT → GOT → 真实地址。

## 学习目标

- 能用 `nm`/`readelf -s` 区分 `T/D/B/U/W`，并判断常见错误发生在链接期还是运行期。
- 能画出 `.o → .a/.so → 可执行文件` 的链接路径，说明静态库成员被拉取的条件与命令行顺序的影响。
- 能按 `call printf@plt → jmp *GOT → 解析 → 回填` 复述一次惰性绑定，并用 `LD_DEBUG=bindings` 或 gdb 验证。
- 能解释 PIE、`-fPIC`、`-z now`、full RELRO 各解决什么问题。

## 讲稿

### 0–8 分钟｜开场：两次地址不一样

先做一件小事：写一个只有 `main` 和 `printf` 的 hello，编译后跑 `nm hello | grep main`，再跑 `readelf -h hello | grep Entry`。前者给出 `main` 的地址，后者给出程序入口；两个数不一样，而且 `printf` 在 `nm` 里不是已定义符号，只是一条 `U`。这三个现象就是本讲的全部问题：源文件里的名字，如何变成文件里的符号，再变成内存里的地址；外部函数没有地址，调用又怎么落到 libc。

**关键句：链接不是把文件粘在一起，而是把「名字的引用」逐条兑现成「地址或偏移」；兑现不了的，链接器当场报错，兑现错了，运行期才炸。**

### 8–26 分钟｜链接器到底做什么

`gcc -c` 产出 `.o`，类型是 `ET_REL`，每个节都从地址 0 开始，所有外部符号先填 0，旁边挂一条重定位记录，意思是「这里现在不对，链接时按符号 X 补上」。链接器做三件事：符号解析把每个 `U` 绑到一个定义；重定位把占位改成最终地址或 PC 相对偏移；合并把同名节拼成段。

符号表里 binding 分 LOCAL、GLOBAL、WEAK。`static` 函数是 LOCAL，不参与跨文件；GLOBAL 是强符号，一个程序里只能有一个；WEAK 是弱符号，强弱共存取强，两个弱取任意一个。老教材常写「tentative definition 是 common 符号」，但 GCC 10 起默认 `-fno-common`，`int x;` 放头文件被两个 `.o` 包含就是两个强符号，链接直接 `multiple definition`。这不是链接器变严，是默认值变了。

**关键句：强符号是「只能有一个的定义」，弱符号是「没有强的时候才用我」；`-fno-common` 之后，头文件里写定义是最常见的 multiple definition 来源。**

### 26–46 分钟｜ELF：一张可执行文件的地图

`readelf -h` 看文件类型、机器、入口；`readelf -S` 看节；`readelf -s` 看符号表。符号表每行有 `Ndx`：`UND` 表示未定义，`ABS` 表示绝对值，数字是所在节索引。`nm` 是简版：`T` 代码、`D` 已初始化数据、`B` 未初始化数据、`R` 只读、`U` 未定义、`W` 弱符号。

节是链接单位，段是装载单位。`readelf -l` 看 `LOAD` 段，每个段有 `p_vaddr`、`p_offset`、`p_filesz`、`p_memsz`；含 `.bss` 的 `LOAD` 段 `memsz` 大于 `filesz`，因为零初始化不需要占文件，装载器直接清零。Ubuntu 22.04 的 gcc 默认生成 PIE，`file hello` 会说是 `pie executable`，`readelf -h` 是 `ET_DYN`，入口是相对偏移；加 `-no-pie` 才是 `ET_EXEC`，地址固定。PIE 让 ASLR 能随机化主程序基址，代价是代码必须位置无关。

可执行文件里还有 `.interp` 节，内容是动态链接器路径；`readelf -l | grep interpreter` 能看到。内核装载时先把控制权交给它，它再把 `libc.so.6` 等 `DT_NEEDED` 映射进来。

**关键句：节给链接器看，段给装载器看；`.bss` 不占文件、PIE 默认开启，这两件事决定了你看到的地址是「偏移」还是「绝对值」。**

### 46–62 分钟｜静态库与重定位

静态库就是 `ar` 打包的一堆 `.o`：`ar rcs libutil.a util.o`。链接器扫描命令行从左到右，维护一个「当前未定义集合」，只有能解决集合里某个符号的成员才会被拉进来；已经被拉进来的成员不会再扫第二遍。所以 `gcc -o app -L. -lutil main.o` 常报 `undefined reference`，把 `main.o` 放前面就好。循环依赖用 `-Wl,--start-group ... -Wl,--end-group` 强制多轮扫描。

重定位看 `objdump -r main.o`。常见类型：`R_X86_64_PC32` 是 PC 相对 32 位，结果 `S + A - P`；`R_X86_64_PLT32` 用于外部函数调用，链接器可以把它接到 PLT，也可以优化成直接 PC32；`R_X86_64_32S` 是绝对 32 位，非 PIE 的可执行文件才敢用；`R_X86_64_64` 是 64 位绝对地址，常见于指针表和 GOT。看懂 `S/A/P` 三个字母，重定位表就不是天书：S 是符号最终地址，A 是加数，P 是重定位处地址。

**关键句：静态库不是「全量拷贝」，是「按需拉取」；顺序错、组没加，都会让链接器在错误的时间看不见定义。**

### 62–82 分钟｜动态链接：GOT 与 PLT

共享库用 `gcc -shared -fPIC` 生成。`-fPIC` 不是可选项：库的加载地址在编译时未知，代码里不能出现绝对地址。访问外部全局变量走 GOT，调用外部函数走 PLT。

可执行文件里的 `call printf` 实际编成 `call printf@plt`。PLT 桩只有三条：`jmp *printf@GOTPCREL(%rip)`；如果 GOT 里还是初始值，就 `push $index`；再 `jmp plt0`。`plt0` 跳 `_dl_runtime_resolve`，解析出 libc 里 `printf` 的真实地址，写回 GOT，然后跳过去。第二次调用，第一条 `jmp` 就直接到真实地址，不再进解析器。这就是惰性绑定。

```asm
# 示意：地址、索引、GOT 偏移以现场 objdump 为准
add@plt:
    jmpq   *add@GOTPCREL(%rip)
    pushq  $index
    jmpq   plt0
```

初始 GOT 项不指向 0，而是指回 PLT 桩里 `push` 那条指令：传统布局是 `plt+6`；若编译器在桩首插了 `endbr64`，偏移会变成 `plt+10`，以现场 `objdump` 为准。这样第一次调用能回到桩里继续走。`.got.plt` 前三项是保留的：动态段地址、`link_map`、解析器地址。GOT 是数据段，可写；PLT 是代码段，只读。攻击者要劫持调用，通常打 GOT 的主意，所以有了 RELRO。

`-Wl,-z,now` 让动态链接器在启动时把所有函数都解析完，GOT 随即可以被标成只读；再配 `-Wl,-z,relro`，就是 full RELRO。`LD_BIND_NOW=1` 能在不重编的情况下达到同样效果。`-fno-plt` 则干脆不用 PLT，所有外部调用都走 GOT 间接跳转，少一次桩跳转，也少了惰性绑定的空间。

运行期找库的顺序记一条就够：旧的 `DT_RPATH` → `LD_LIBRARY_PATH` → 新的 `DT_RUNPATH` → `ld.so.cache` → 默认路径。实际项目优先用 `-Wl,-rpath,'$ORIGIN/../lib'`，把搜索路径写进二进制，`$ORIGIN` 是 ELF 所在目录。`ldd` 只是把加载器请来「空跑」一遍，不要对不可信二进制执行；`readelf -d` 看 `NEEDED/SONAME/RUNPATH` 更安全。`LD_DEBUG=bindings` 能逐条打印符号绑定，`LD_PRELOAD` 能抢在 libc 前插入同名符号，这两个是调试和插桩的常用手段。

**关键句：PLT 是跳板，GOT 是地址表；惰性绑定把「解析」推迟到第一次调用，`-z now` 把它拉回启动时，代价是启动慢一点，收益是 GOT 可以只读。**

### 82–90 分钟｜收尾

三条线收一下：名字线（源码名 → 符号表 → 地址）、文件线（`.o` → `.a/.so` → 可执行文件 → 段）、调用线（`call` → PLT → GOT → 真实地址）。四类典型错误也按「期」分：`undefined reference` 是链接期缺定义；`multiple definition` 是链接期强符号重复；`cannot open shared object file` 是运行期缺库；`symbol lookup error` 或 `version 'GLIBC_2.xx' not found` 是运行期符号或版本不匹配。

作业：用 `LD_DEBUG=bindings` 抓一次 `printf` 的首次绑定，再用 `-Wl,-z,now` 重编，比较两次输出的时机；把 `objdump -R` 里的 GOT 偏移和 gdb 里看到的值对上。

**关键句：链接解决「名字到地址」，加载解决「文件到内存」，动态链接解决「地址晚一点才确定」；三件事都围绕同一张符号表。**

---

## Slide 大纲（20 页 / 90 分钟）

> 未标「演示」的页为纯讲授。命令按 Ubuntu 22.04 + gcc/binutils/gdb 编写；地址、偏移、PLT 桩数量、库路径均以现场为准。

### S1 封面：从名字到地址（0 min）

- 90 分钟，一条主线
- 三个问题：名字怎么变地址？库怎么接上？调用怎么落地？
- 产出：能读 `nm/readelf/objdump` 的三张表
- 现场环境：Ubuntu 22.04 + gcc/binutils/gdb

### S2 路线图（2 min）

- 名字 → 符号 → 地址
- 文件 → 节/段 → 内存
- 调用 → PLT → GOT → libc
- 先跑通，再讲原理

### S3 三个现象（5 min）

- `nm hello | grep main` 给出 `T main`
- `readelf -h` 的 `Entry` 不是 `main`
- `printf` 在 `nm` 里是 `U`
- 三个现象对应三个问题
- 演示：`gcc -o hello hello.c && nm hello | grep -E ' main$| printf'`

### S4 编译单元与 .o（9 min）

- `gcc -c` 产出 `ET_REL`
- 每个节从 0 开始
- 外部符号先填 0 + 重定位
- 重定位 = 「这里待补」的欠条

### S5 链接器三件事（13 min）

- 符号解析：`U` 找定义
- 重定位：占位改地址/偏移
- 合并：同名节拼成段
- 顺序：先解析，再重定位

### S6 符号表与强弱符号（17 min）

- LOCAL：`static`，文件内
- GLOBAL：强符号，全程序唯一
- WEAK：没强才用
- `-fno-common`：GCC 10 起默认
- 典型报错：`multiple definition`

### S7 ELF 头、节、符号（21 min）

- `readelf -h`：类型、机器、入口
- `readelf -S`：节表
- `readelf -s`：符号表，`Ndx=UND`
- `nm`：T/D/B/R/U/W
- 演示：`readelf -s main.o | grep -E ' add$| counter$'`

### S8 节与段（25 min）

- 节是链接单位，段是装载单位
- `LOAD` 段：vaddr/offset/filesz/memsz
- `.bss`：所在段 memsz > filesz
- `readelf -l` 看段
- 思考：为什么 `.bss` 不占文件

### S9 PIE 与入口（29 min）

- Ubuntu 默认 PIE：`ET_DYN`
- `-no-pie`：`ET_EXEC`
- PIE 入口是偏移
- ASLR 随机化基址
- 代价：代码必须位置无关

### S10 静态库 ar（33 min）

- `ar rcs libutil.a util.o`
- 链接器按需拉取成员
- 从左到右扫描，只扫一遍
- 顺序：`main.o` 在前，`-lutil` 在后
- 循环依赖：`--start-group`

### S11 重定位表（37 min）

- `objdump -r` 看重定位
- `PC32`：`S + A - P`
- `PLT32`：外部调用
- `32S/64`：绝对地址
- S/A/P 三个字母要背

### S12 四类典型错误（41 min）

- `undefined reference`：链接期缺定义
- `multiple definition`：强符号重复
- `cannot open shared object`：运行期缺库
- `symbol lookup error`：运行期缺符号
- 先判「期」，再找「因」

### S13 共享库与 -fPIC（45 min）

- `-shared -fPIC`
- 加载地址未知 → 不能写死绝对地址
- 全局变量走 GOT
- 外部函数走 PLT
- PIC 是可重定位，不是「加密」

### S14 动态链接器（49 min）

- `.interp`：动态链接器路径
- `DT_NEEDED`：依赖库
- `SONAME`：库的身份证
- `ldd` 是空跑，不可信二进制别用
- `readelf -d` 更安全

### S15 PLT 桩（53 min）

- `call add@plt`
- 桩 1：`jmp *GOT(%rip)`
- 桩 2：`push $index`
- 桩 3：`jmp plt0`
- `plt0` → `_dl_runtime_resolve`

### S16 GOT 与惰性绑定（57 min）

- GOT 初始指回桩内 `push`（传统 `plt+6`，有 `endbr64` 则更后）
- 第一次：解析 → 回填
- 第二次：直接跳
- `.got.plt` 前三项保留
- GOT 可写，PLT 只读

### S17 立即绑定与 RELRO（61 min）

- `-Wl,-z,now`：启动即解析
- `LD_BIND_NOW=1`：不重编也生效
- `-z relro`：GOT 只读
- full RELRO = relro + now
- 代价：启动慢；收益：防 GOT 劫持

### S18 运行期找库（65 min）

- `DT_RPATH` → `LD_LIBRARY_PATH` → `DT_RUNPATH`
- `-Wl,-rpath,'$ORIGIN/../lib'`
- `$ORIGIN` = ELF 所在目录
- `ldconfig` 管缓存
- `LD_DEBUG=bindings` 看绑定

### S19 符号插入与版本（69 min）

- `LD_PRELOAD` 抢符号
- 符号插入：先到先得
- 版本：`GLIBC_2.xx not found`
- ABI 不匹配的运行期症状
- 演示：`LD_PRELOAD=./libhook.so ./app_dyn`

### S20 收尾与作业（73 min）

- 三条线：名字/文件/调用
- 工具：`nm/readelf/objdump/gdb`
- 作业：抓两次绑定 + 对 GOT
- 下讲：异常控制流与进程

> 页码时间按 90 分钟排到 S20 的 73 min，余下 17 分钟用于 S15–S19 的现场演示与提问；若演示超时，压缩 S18。

---

## 实验

> 环境：Ubuntu 22.04，`gcc`、`binutils`、`gdb`。所有地址、偏移、节索引、PLT 桩数量、库路径因机器和编译器小版本而异；下文只写「应看到什么形态」，不写死输出。

```bash
# 1) 建工作目录与三个源文件
mkdir -p ~/sys-l3 && cd ~/sys-l3

cat > util.h <<'EOF'
#ifndef UTIL_H
#define UTIL_H
extern int counter;
int add(int a, int b);
#endif
EOF

cat > util.c <<'EOF'
#include "util.h"
int counter = 1;
int add(int a, int b) { return a + b + counter; }
EOF

cat > main.c <<'EOF'
#include <stdio.h>
#include "util.h"
int main(void) {
    printf("add=%d\n", add(2, 3));
    return 0;
}
EOF

# 2) 编译成 .o，看符号与重定位
gcc -c -O0 -g -Wall main.c util.c
nm main.o
nm util.o
readelf -s main.o | grep -E ' add$| counter$| main$'
objdump -r main.o
```

**观察点（形态，非固定输出）**：`main.o` 里 `add`、`counter` 应为 `U`，`main` 为 `T`；`util.o` 里 `add` 为 `T`、`counter` 为 `D`（已初始化；若改成未初始化才是 `B`）。`main.o` 的重定位表应出现 `R_X86_64_PLT32`（调用 `add`、`printf`）与 `PC32`（取 `.rodata` 地址等）；条数与类型随 gcc 版本变化，**以现场为准**。

```bash
# 3) 静态库、链接顺序、按需拉取
ar rcs libutil.a util.o
gcc -o app_static main.o ./libutil.a
./app_static                      # 预期 add=6

nm app_static | grep -E ' (add|counter)$'
# 再故意把库放前面，观察链接错误
gcc -o app_bad ./libutil.a main.o
# 预期：undefined reference to `add`（引号形态随 binutils 版本而异）

# 4) 共享库与运行期依赖
gcc -c -O0 -g -Wall -fPIC util.c -o util.pic.o
gcc -shared -fPIC -o libutil.so util.pic.o
gcc -o app_dyn main.c -L. -lutil -Wl,-rpath,'$ORIGIN'
./app_dyn
readelf -d app_dyn | grep -E 'NEEDED|RPATH|RUNPATH'
ldd app_dyn
```

**观察点**：这里用显式 `./libutil.a` 而不是 `-lutil`，避免目录里已有 `libutil.so` 时链接器优先选 `.so`，把「静态链接实验」悄悄变成动态链接。`app_bad` 的失败是「扫描 `libutil.a` 时还没有 `add` 的未定义引用」，把 `main.o` 挪到 `libutil.a` 前面即可；`app_dyn` 的 `NEEDED` 应含 `libutil.so`，`RPATH` 或 `RUNPATH` 应含 `$ORIGIN`。`util.c` 访问全局 `counter`，做 `.so` 必须用 `-fPIC` 单独编成 `util.pic.o`；直接拿非 PIC 的 `util.o` 去 `-shared` 会被链接器拒绝（报错文本随 binutils 版本而异）。`ldd` 打出的 libc 路径因发行版/架构而异。

```bash
# 5) 看 PLT 桩与调用点
objdump -d --no-show-raw-insn app_dyn | sed -n '/<add@plt>:/,/^$/p'
objdump -d --no-show-raw-insn app_dyn | sed -n '/<main>:/,/^$/p'
# 预期：main 里是 call ... <add@plt>；桩里是 jmp *...(%rip)，后面跟 push/jmp

# 6) 惰性绑定 vs 立即绑定（输出走 stderr，路径与顺序因机器而异）
LD_DEBUG=bindings ./app_dyn 2>&1 | grep -E 'binding file.*(add|libutil)' | head
LD_BIND_NOW=1 LD_DEBUG=bindings ./app_dyn 2>&1 | grep -E 'binding file.*(add|libutil)' | head
```

```bash
# 7) 用 -no-pie 固定 GOT 地址，前后各看一次 GOT
gcc -g -no-pie -o app_nopie main.c -L. -lutil -Wl,-rpath,'$ORIGIN'
GOT=$(objdump -R app_nopie | awk '/ add /{print "0x"$1; exit}')
echo "GOT slot: $GOT"          # 地址因链接器版本而异
gdb -q -batch -ex 'break main' -ex run \
    -ex "x/gx $GOT" -ex next -ex "x/gx $GOT" ./app_nopie
# 第一次应指向 app_nopie 自己的代码区（PLT 附近）；next 执行完 add 后应指向 libc
```

> 若 gdb 的 `next` 没有跨过整行，改用 `until` 或先 `break add` 再 `continue`；GOT 地址一律以 `objdump -R` 现场取，**不要抄讲义**。此步的符号名与地址**待现场验证**。

```bash
# 8) RELRO 与符号插入
gcc -no-pie -Wl,-z,relro,-z,now -o app_relro main.c -L. -lutil -Wl,-rpath,'$ORIGIN'
readelf -l app_relro | grep GNU_RELRO
readelf -d app_relro | grep -E 'BIND_NOW|FLAGS'

cat > hook.c <<'EOF'
int add(int a, int b) { (void)a; (void)b; return 999; }
EOF
gcc -shared -fPIC -o libhook.so hook.c
LD_PRELOAD=$PWD/libhook.so ./app_dyn    # 预期 add=999
```

实验要求：记录每步的实际命令与关键字段（符号类型、重定位类型、`NEEDED`、GOT 前后值），与讲义预期不同的地方写进课堂记录；`LD_PRELOAD` 只在本机实验目录使用，不写入全局配置。

## 测验

1. `ET_REL`、`ET_EXEC`、`ET_DYN` 分别是什么？Ubuntu 22.04 的 gcc 默认生成哪种？
答案：`ET_REL` 是可重定位目标文件（`.o`）；`ET_EXEC` 是固定地址可执行文件；`ET_DYN` 是共享对象，PIE 也用它。Ubuntu 22.04 默认 PIE，即 `ET_DYN`。

2. 为什么 `gcc -o app -L. -lutil main.o` 可能报 `undefined reference to 'add'`？
答案：链接器从左到右扫描，扫 `libutil.a` 时 `main.o` 尚未引入 `add` 的未定义引用，归档成员不会被拉取；把 `main.o` 放到 `-lutil` 前面，或用 `--start-group` 多轮扫描。

3. 强符号、弱符号与 `-fno-common` 是什么关系？
答案：GLOBAL 是强符号，全程序只能有一个定义；WEAK 在没有强符号时才生效。GCC 10 起默认 `-fno-common`，头文件里的 `int x;` 成为强符号，被多个 `.o` 包含就会 `multiple definition`。

4. 描述一次惰性绑定的完整路径。
答案：`call add@plt` → 桩第一条 `jmp *add@GOTPCREL(%rip)`；首次 GOT 指回桩内 `push`（传统是 `plt+6`），执行 `push $index; jmp plt0` → `_dl_runtime_resolve` 找到真实地址并回填 GOT → 跳到 `add`；之后同一调用直接经 GOT 跳转。

5. `-z now` 与 full RELRO 各做什么？为什么能防 GOT 覆写？
答案：`-z now` 让动态链接器启动时解析全部函数符号；`-z relro` 在重定位完成后把 GOT 所在段设为只读；两者合用即 full RELRO，GOT 不再可写，覆写 GOT 的劫持失效，代价是启动变慢。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂实验 | 30% | 能独立跑出 `nm` 的 `U/T/B` 与 `objdump -r` 的重定位类型，并解释静态库顺序错误 |
| 作业 | 40% | 三题：① `LD_DEBUG=bindings` 对比惰性与立即绑定；② gdb 对 GOT 前后取值；③ 复现并修复一个 `multiple definition` |
| 课堂参与 | 30% | 能复述 PLT/GOT 路径，说明 `-fPIC` 与 PIE 的必要性 |
