# 第 4 讲：异常控制流与进程：fork/exec/wait、信号、非局部跳转（CS:APP 第 8 章）

> 90 分钟｜讲义版｜前置：第 1–3 讲
> 主线：进程怎么来、怎么换、怎么收、怎么被打断。

## 学习目标

- 能用 `fork` 的返回值与写时复制，解释父子进程共享什么、不共享什么。
- 能写出 `fork → execvp → waitpid` 的最小 shell，并正确解码 `status`。
- 能用 `sigaction` 安装处理器，说明 `SA_RESTART`、`EINTR` 与 async-signal-safe 的约束。
- 能说明 `setjmp/longjmp` 跳过了哪些清理，以及 `volatile`、`sigsetjmp` 为什么必要。

## 讲稿

### 0–8 分钟｜开场：控制流会「跳出去」

上一讲结束时，控制流还只有 `call/ret/jmp`。可真实程序会「无缘无故」跳到内核：Ctrl-C、除零、缺页、子进程退出，都会打断当前指令流。CS:APP 把这些统称异常控制流，分四类：中断是异步的，来自 I/O；陷阱是故意的，系统调用和断点都算；故障是当前指令出错但可能恢复，缺页最典型；终止不可恢复，除零和非法指令走到这里。

用户态能直接用的三套机制：`fork/exec/wait` 管进程生死，信号管异步通知，`setjmp/longjmp` 管栈内非局部跳转。本讲各跑一遍，最后拼一个 mini shell。

**关键句：异常控制流是「硬件和内核强行改变 rip」的机制；用户态看不见中断向量表，只能通过系统调用、信号、longjmp 三种接口使用它。**

### 8–28 分钟｜进程与 fork：复制的是壳

进程不是一份代码，而是地址空间、寄存器上下文、文件描述符表、信号处置和内核记账。`fork` 复制当前进程，返回值给两次：子进程得 0，父进程得子进程 pid，失败得 -1；判断写 `if (pid == 0)`，别写 `if (pid)`。

复制并不真的拷贝物理页，内核用写时复制：父子页表先指向同一批只读页，谁写谁触发缺页，才复制那一页。所以 fork 很快；fork 后立刻 exec 会浪费一次页表复制，`posix_spawn` 就是为这种场景准备的。

文件描述符表是复制的，但「打开文件描述」是共享的：父子对同一管道的读写偏移是同一份，会抢字节。标准输出也共享；fork 前 `printf` 的缓冲区没 flush，父子各有一份副本，退出时各 flush 一次，输出就重复。重定向到文件时是块缓冲，这个坑最明显。

fork 失败常见于进程数上限，`ulimit -u` 能看；fork bomb 只在虚拟机里试，并且先设好上限。

**关键句：fork 复制的是「进程的壳」，不是所有内核状态；页表 COW、fd 表复制、打开文件描述共享，这三句话决定父子到底共享什么。**

### 28–46 分钟｜exec 与 wait：换映像、收尸

`execve(path, argv, envp)` 把当前进程的代码、数据、堆栈整体换掉，pid 不变，fd 默认保留（设了 `FD_CLOEXEC` 的除外），被捕获的信号处置重置为默认，被忽略的信号仍保持忽略。`argv` 和 `envp` 都必须以 NULL 结尾；`argv[0]` 按约定写程序名。`execlp/execvp` 会走 `PATH`，`execve` 不会。

`exit` 会 flush 标准库缓冲、跑 `atexit`；`_exit` 直接进内核。子进程 exec 失败应该用 `_exit(127)`，不要用 `exit`，否则缓冲区可能被再 flush 一次。

`waitpid(pid, &status, options)` 的 status 不是退出码，是编码：`WIFEXITED` 判断正常退出，`WEXITSTATUS` 取 `(status >> 8) & 0xff`；`WIFSIGNALED` 判断被信号杀，`WTERMSIG` 取信号号；`WIFSTOPPED` 判断暂停。`WNOHANG` 是非阻塞轮询，没收到返回 0。子进程先退出、父进程还没 wait，它不会消失，而是变成僵尸；父进程先死，子进程被 init/systemd 收养。

shell 的主循环就是：读一行、fork、子进程 `execvp`、父进程 `waitpid`。`cd` 必须自己做，因为子进程 chdir 不影响父进程；重定向和管道是在 fork 后、exec 前用 `dup2` 改 fd。

**关键句：exec 换的是「程序映像」，不是「进程身份」；wait 取的是「退出状态」，不是「退出码」——先宏解码，再谈值。**

### 46–66 分钟｜信号：异步插话

信号是内核给进程的异步通知。`kill(pid, sig)` 只是发信号，不代表杀进程；`raise(sig)` 发给自己；`alarm(n)` 在 n 秒后发 `SIGALRM`。信号产生后先处于待处理，若被阻塞就挂着，解除阻塞才递送；递送时内核改 rip，让进程去跑处理函数，返回时再恢复被中断的指令。

`signal()` 在不同 Unix 上语义不一致，统一用 `sigaction`：`sa_handler` 指定函数，`sa_mask` 指定处理期间额外阻塞哪些信号，`sa_flags` 里 `SA_RESTART` 决定被中断的系统调用是否自动重启。

处理函数运行在用户态，但随时可能打断主流程，所以只能调 async-signal-safe 的函数：`write`、`_exit`、`waitpid`、`kill` 等；`printf`、`malloc` 都不安全，因为可能重入锁。正确做法是用 `volatile sig_atomic_t` 置标志，主循环查询后再做重活。

`SIGCHLD` 默认被忽略，但子进程退出仍会产生它；父进程要 waitpid 回收，否则僵尸。`SIGPIPE` 在写已关闭管道时产生，默认终止进程；`SIGINT` 由终端发给前台进程组，所以 Ctrl-C 会同时打到整条管道。被信号打断的 `read` 可能返回 -1、`errno=EINTR`；设了 `SA_RESTART` 会自动重启，没设就要自己判断重试。

**关键句：信号处理器是「在别人家门口突然插话」，只能做最短、最安全的事；把复杂逻辑留给主循环，是信号编程的第一条纪律。**

### 66–84 分钟｜非局部跳转：把栈倒回去

`setjmp(env)` 把当前栈指针、指令指针和 callee-saved 寄存器存进 `jmp_buf`，首次返回 0；`longjmp(env, val)` 恢复这些寄存器，让 `setjmp` 再返回一次，返回值是 `val`（传 0 会被改成 1）。它不经过 `ret`，所以中间栈帧直接被跳过。

跳过栈帧的代价：中间函数里的局部资源不会释放，malloc 的内存泄漏，持有的锁不释放，C++ 对象的析构不执行。只能在同一线程、且 `setjmp` 所在的栈帧还活着时跳；跳到一个已经返回的函数，是未定义行为。

局部变量若在 `setjmp` 之后修改、又在 `longjmp` 之后使用，必须声明 `volatile`，否则编译器可能把它放在寄存器里，恢复后拿到旧值。

信号处理器里跳走要用 `sigsetjmp(env, 1)` / `siglongjmp`，第二个参数为 1 表示同时恢复信号掩码；否则处理期间的阻塞掩码会带出来，后续信号行为错乱。C++ 异常用 unwind 表和 `__cxa_throw`，不是 longjmp；在 C++ 栈帧间 longjmp 是未定义行为，别混用。

**关键句：longjmp 是「把栈强行倒回某个快照」，快照之后的所有清理都被跳过；它是最后手段，不是控制流的常规写法。**

### 84–90 分钟｜收尾

四件事：fork 复制、exec 替换、wait 回收、signal 通知；longjmp 只在必须从深层错误里跳回时用。作业：给 mini shell 补上 `cd` 和退出状态，再用 `sigaction` 处理 `SIGCHLD`，用 `strace -f -e trace=process` 对照 `clone/execve/wait4`。

**关键句：进程的一生可以压成四个动作：被 fork 出来、被 exec 换掉、被 signal 打断、被 wait 收尸；把这四个动作连起来，shell 就写出来了。**

---

## Slide 大纲（21 页 / 90 分钟）

> 未标「演示」的页为纯讲授。命令按 Ubuntu 22.04 + gcc/binutils/gdb 编写；PID、地址、时序均以现场为准。

### S1 封面：进程的四件事（0 min）

- 90 分钟，一条主线
- fork 来、exec 换、wait 收、signal 打断
- 产出：一个能跑的 mini shell
- 前置：第 1–3 讲的栈与链接

### S2 异常控制流四类（3 min）

- 中断：异步，I/O
- 陷阱：故意，syscall/断点
- 故障：可恢复，缺页
- 终止：不可恢复，除零/非法指令
- 用户态接口：syscall、signal、longjmp

### S3 进程是什么（7 min）

- 地址空间
- 寄存器上下文
- 文件描述符表
- 信号处置与内核记账
- 思考：同一程序开两个窗口，共享什么

### S4 fork 返回两次（11 min）

- 子进程得 0
- 父进程得子 pid
- 失败得 -1
- 判断写 `if (pid == 0)`
- 演示：`./fork_demo`

### S5 写时复制（15 min）

- 页表先共享只读页
- 写触发缺页才复制
- fork 很快
- fork 后立刻 exec 是浪费
- `posix_spawn` 的动机

### S6 fd 表与打开文件描述（19 min）

- fd 表复制
- 打开文件描述共享
- 管道偏移共享，父子抢字节
- 标准输出也共享
- 结论：共享的是「文件对象」

### S7 fork 前的缓冲（23 min）

- stdio 缓冲区被复制
- 未 flush 的数据父子各一份
- 退出时各 flush 一次
- 重定向到文件是块缓冲，更明显
- 演示：`./buf_demo`、`./buf_demo | cat`

### S8 fork 失败与上限（27 min）

- `ulimit -u` 看进程数
- fork bomb 的递归形态
- 只在虚拟机里试
- 失败也要 perror
- 资源耗尽不是「代码 bug」

### S9 execve 换映像（31 min）

- 代码/数据/栈整体替换
- pid 不变
- fd 默认保留，CLOEXEC 除外
- 捕获的信号重置，忽略的保留
- argv/envp 以 NULL 结尾

### S10 exec 家族与 PATH（35 min）

- `execl/execv/execle/execve`
- `execlp/execvp` 走 PATH
- `execve` 不走 PATH
- `argv[0]` 是约定
- 失败一定返回，要 `_exit(127)`

### S11 exit 与 _exit（39 min）

- `exit`：flush + atexit
- `_exit`：直接进内核
- 子进程失败用 `_exit`
- 避免缓冲区二次 flush
- 思考：printf 没换行时去哪了

### S12 waitpid 与状态宏（43 min）

- status 是编码，不是退出码
- `WIFEXITED` / `WEXITSTATUS`
- `WIFSIGNALED` / `WTERMSIG`
- `WIFSTOPPED`
- `WNOHANG` 非阻塞

### S13 僵尸与孤儿（47 min）

- 子先退、父未 wait → 僵尸
- 僵尸保留退出状态
- 父先死 → 子被 init/systemd 收养
- `ps` 的 `Z` 状态
- 演示：`./zombie_demo &` + `ps`

### S14 mini shell 骨架（51 min）

- 读一行
- fork
- 子进程 execvp
- 父进程 waitpid
- `cd` 必须内建

### S15 信号：产生与递送（55 min）

- `kill/raise/alarm`
- 待处理 + 阻塞掩码
- 递送时改 rip
- 处理完恢复原指令
- 信号不是「立即执行」

### S16 阻塞与待处理（59 min）

- `sigprocmask` 改掩码
- `sigpending` 看待处理
- 解除阻塞才递送
- 处理期间 `sa_mask` 额外阻塞
- 思考：为什么需要原子地解除阻塞

### S17 sigaction 与安全函数（63 min）

- `sa_handler`
- `sa_mask`
- `sa_flags`
- 只用 async-signal-safe 函数
- `volatile sig_atomic_t` 标志

### S18 EINTR 与 SA_RESTART（67 min）

- 慢系统调用会被打断
- 返回 -1，`errno=EINTR`
- `SA_RESTART` 自动重启
- 没设就自己重试
- 演示：`./eintr_demo` 两种模式

### S19 SIGCHLD 回收（71 min）

- 默认忽略但仍产生
- 处理器里 `waitpid(-1, ..., WNOHANG)`
- 循环回收到没有为止
- 注意 check-then-pause 竞态
- 生产代码用 `sigsuspend` 或 self-pipe

### S20 setjmp/longjmp（75 min）

- `setjmp` 存 rsp/rip/callee-saved
- 首次返回 0
- `longjmp` 恢复，第二次返回非零
- 跳过栈帧 = 跳过清理
- `volatile` 与 `sigsetjmp`

### S21 收尾与作业（79 min）

- 四件事：fork/exec/wait/signal
- longjmp 是最后手段
- 作业：shell + SIGCHLD + 超时 read
- 下讲：虚拟内存

---

## 实验

> 环境：Ubuntu 22.04，`gcc`、`binutils`、`gdb`。PID、地址、信号时序、`ps` 输出因机器而异；下文只写「应看到什么形态」。

```bash
# 1) 工作目录与九个演示程序
mkdir -p ~/sys-l4 && cd ~/sys-l4
ulimit -c 0          # 防止 abort() 产生 core 文件

cat > fork_demo.c <<'EOF'
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    printf("before: pid=%d\n", getpid());
    fflush(stdout);
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {
        printf("child: pid=%d ppid=%d\n", getpid(), getppid());
        _exit(0);
    }
    printf("parent: pid=%d child=%d\n", getpid(), pid);
    waitpid(pid, NULL, 0);
    return 0;
}
EOF

cat > buf_demo.c <<'EOF'
#include <stdio.h>
#include <unistd.h>
int main(void) {
    printf("A");              /* no newline, no flush */
    pid_t pid = fork();
    (void)pid;
    return 0;
}
EOF

cat > exec_demo.c <<'EOF'
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {
        execlp("ls", "ls", "-l", (char *)NULL);
        perror("execlp");
        _exit(127);
    }
    int st;
    waitpid(pid, &st, 0);
    printf("child status=%d\n", WIFEXITED(st) ? WEXITSTATUS(st) : -1);
    return 0;
}
EOF

cat > wait_demo.c <<'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    pid_t p1 = fork();
    if (p1 < 0) { perror("fork"); return 1; }
    if (p1 == 0) _exit(3);
    int st1;
    waitpid(p1, &st1, 0);
    printf("exit: exited=%d code=%d\n", WIFEXITED(st1), WEXITSTATUS(st1));

    pid_t p2 = fork();
    if (p2 < 0) { perror("fork"); return 1; }
    if (p2 == 0) abort();
    int st2;
    waitpid(p2, &st2, 0);
    printf("signal: signaled=%d sig=%d\n", WIFSIGNALED(st2), WTERMSIG(st2));
    return 0;
}
EOF

cat > sig_demo.c <<'EOF'
#include <stdio.h>
#include <string.h>
#include <signal.h>
#include <unistd.h>
static volatile sig_atomic_t got = 0;
static void handler(int sig) { (void)sig; got = 1; }
int main(void) {
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;                 /* no SA_RESTART */
    sigaction(SIGINT, &sa, NULL);
    printf("pid=%d, waiting for SIGINT\n", getpid());
    fflush(stdout);
    while (!got) pause();
    printf("got SIGINT\n");
    return 0;
}
EOF

cat > eintr_demo.c <<'EOF'
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>
#include <errno.h>
static void h(int s) { (void)s; }
int main(int argc, char **argv) {
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = h;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = (argc > 1) ? SA_RESTART : 0;
    sigaction(SIGALRM, &sa, NULL);
    alarm(2);
    char buf[64];
    ssize_t n = read(0, buf, sizeof buf);
    if (n < 0) printf("read failed: %s\n", strerror(errno));
    else printf("read %zd bytes\n", n);
    return 0;
}
EOF

cat > sigchld_demo.c <<'EOF'
#include <stdio.h>
#include <string.h>
#include <signal.h>
#include <unistd.h>
#include <sys/wait.h>
static volatile sig_atomic_t reaped = 0;
static void chld(int s) {
    (void)s;
    int st;
    while (waitpid(-1, &st, WNOHANG) > 0) reaped++;
}
int main(void) {
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = chld;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART | SA_NOCLDSTOP;
    sigaction(SIGCHLD, &sa, NULL);
    for (int i = 0; i < 3; i++)
        if (fork() == 0) { usleep(100000); _exit(0); }
    while (reaped < 3) pause();      /* teaching demo; see race note below */
    printf("reaped=%d\n", (int)reaped);
    return 0;
}
EOF

cat > jmp_demo.c <<'EOF'
#include <stdio.h>
#include <setjmp.h>
static jmp_buf env;
static void deep(int n) { if (n == 0) longjmp(env, 42); deep(n - 1); }
int main(void) {
    volatile int marker = 1;         /* must be volatile */
    int r = setjmp(env);
    if (r == 0) {
        printf("first pass\n");
        marker = 2;
        deep(5);
        printf("unreachable\n");
    } else {
        printf("jumped back: r=%d marker=%d\n", r, marker);
    }
    return 0;
}
EOF

cat > zombie_demo.c <<'EOF'
#include <unistd.h>
int main(void) {
    if (fork() == 0) _exit(0);
    sleep(30);
    return 0;
}
EOF

gcc -O0 -g -Wall -Wextra -o fork_demo  fork_demo.c
gcc -O0 -g -Wall -Wextra -o buf_demo   buf_demo.c
gcc -O0 -g -Wall -Wextra -o exec_demo  exec_demo.c
gcc -O0 -g -Wall -Wextra -o wait_demo  wait_demo.c
gcc -O0 -g -Wall -Wextra -o sig_demo   sig_demo.c
gcc -O0 -g -Wall -Wextra -o eintr_demo eintr_demo.c
gcc -O0 -g -Wall -Wextra -o sigchld_demo sigchld_demo.c
gcc -O0 -g -Wall -Wextra -o jmp_demo   jmp_demo.c
gcc -O0 -g -Wall -Wextra -o zombie_demo zombie_demo.c
```

```bash
# 2) fork 返回值与父子关系
./fork_demo
# 预期：child 的 ppid == parent 的 pid；child 的 pid == parent 打印的 child 值

# 3) fork 前不 flush 的重复输出
./buf_demo
./buf_demo | cat
# 预期：两种情况都出现两个 A；改成 printf("A\n") 并 fflush 后只剩一个

# 4) exec 与 wait 状态
./exec_demo
./wait_demo
# 预期：exited=1 code=3；signaled=1 sig=6（Linux 上 SIGABRT=6）

# 5) 僵尸：父进程睡 30 秒，子进程已退出
./zombie_demo &
sleep 1
ps -o pid,ppid,stat,comm -C zombie_demo
kill %1
# 预期：父进程 S，子进程 Z（僵尸）；PID 因机器而异
```

```bash
# 6) 信号：2 秒后给自己发 SIGINT
LC_ALL=C timeout --preserve-status -s INT 2 ./sig_demo
# 预期：先打印 pid，再打印 got SIGINT

# 7) EINTR：read 被 SIGALRM 打断
LC_ALL=C bash -c 'sleep 5 | ./eintr_demo'
LC_ALL=C bash -c 'sleep 5 | ./eintr_demo restart'
# 预期：第一条约 2 秒后打印 read failed: Interrupted system call；
#       第二条因 SA_RESTART 约 5 秒后打印 read 0 bytes

# 8) SIGCHLD 回收
./sigchld_demo
# 预期：reaped=3；若卡住，说明撞上了 check-then-pause 竞态，见下
```

```bash
# 9) setjmp/longjmp
./jmp_demo
# 预期：first pass，然后 jumped back: r=42 marker=2

# 10) mini shell
cat > shell.c <<'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>
#define MAXLINE 1024
int main(void) {
    char line[MAXLINE];
    while (1) {
        printf("sh> ");
        fflush(stdout);
        if (!fgets(line, sizeof line, stdin)) break;
        line[strcspn(line, "\n")] = 0;
        if (!strcmp(line, "exit")) break;
        if (!strncmp(line, "cd ", 3)) {
            if (chdir(line + 3) < 0) perror("cd");
            continue;
        }
        pid_t pid = fork();
        if (pid < 0) { perror("fork"); continue; }
        if (pid == 0) {
            char *argv[64];
            int argc = 0;
            char *tok = strtok(line, " ");
            while (tok && argc < 63) { argv[argc++] = tok; tok = strtok(NULL, " "); }
            argv[argc] = NULL;
            if (argc == 0) _exit(0);
            execvp(argv[0], argv);
            perror("execvp");
            _exit(127);
        }
        int st;
        waitpid(pid, &st, 0);
        printf("[status %d]\n", WIFEXITED(st) ? WEXITSTATUS(st) : 128 + WTERMSIG(st));
    }
    return 0;
}
EOF
gcc -O0 -g -Wall -Wextra -o shell shell.c
printf 'echo hi\npwd\ncd /tmp\npwd\nexit\n' | ./shell

# 11) 用 strace 看进程三件事（可选；未安装就跳过，不要现场安装）
if command -v strace >/dev/null; then
    printf 'echo hi\nexit\n' | strace -f -e trace=process ./shell
else
    echo "strace not installed; skip this step"
fi
# 预期：能看到 clone/clone3、execve、wait4 三类调用；具体名字随内核/glibc 版本变化
```

> SIGCHLD 演示中 `while (reaped < 3) pause();` 存在经典竞态：信号可能在「检查条件」和「pause」之间到达，导致永久睡眠。教学演示靠子进程 `usleep(100000)` 把窗口拉大；生产代码应阻塞 SIGCHLD 后用 `sigsuspend`，或用 self-pipe。若现场卡住，Ctrl-C 结束即可，**不作为实验失败**。`sigchld_demo` 的稳定版本**待现场验证**。

实验要求：记录每个程序的真实 PID、`ps` 状态、`wait` 宏的返回值与 `strace` 调用序列；与讲义预期不同的地方写进课堂记录。

## 测验

1. `fork` 的返回值有哪三种？父进程和子进程分别怎么写判断？
答案：子进程得 0，父进程得子进程 pid，失败得 -1；用 `if (pid == 0)` 走子进程，`else if (pid > 0)` 走父进程，`else` 处理错误。

2. fork 前为什么最好 `fflush`？重定向到文件时为什么更明显？
答案：fork 会复制用户态 stdio 缓冲区，未 flush 的数据在父子各存一份，退出时各写一次；重定向到文件是块缓冲，数据更可能滞留在缓冲区，重复更明显。

3. `waitpid` 的 `status` 与退出码有什么区别？怎么取退出码和信号号？
答案：`status` 是编码，不是退出码；`WIFEXITED` 为真后用 `WEXITSTATUS` 取 `(status >> 8) & 0xff`，`WIFSIGNALED` 为真后用 `WTERMSIG` 取信号号。

4. 信号处理器里为什么不能 `printf`？应该怎么做？
答案：处理器可能打断 stdio/malloc 的临界区，这些函数不是 async-signal-safe，重入会死锁或破坏状态；应只调 `write/_exit/waitpid` 等安全函数，用 `volatile sig_atomic_t` 置标志，交给主循环处理。

5. `longjmp` 跳回 `setjmp` 会跳过什么？局部变量为什么要 `volatile`？
答案：跳过中间栈帧的清理，包括堆内存释放、锁释放、C++ 析构、atexit 等；`setjmp` 后修改、`longjmp` 后还要用的局部变量若不加 `volatile`，可能留在寄存器里，恢复后读到旧值。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂实验 | 30% | fork/exec/wait 三条链路跑通，能正确解码 `status` 与僵尸状态 |
| 作业 | 40% | 三题：① mini shell 补 `cd` 与退出状态；② `sigaction` 处理 `SIGCHLD` 并说明竞态；③ 用 `setjmp` 写一个带超时的 `read` |
| 课堂参与 | 30% | 能画出进程状态转换与信号递送路径 |
