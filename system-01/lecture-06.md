# 第 6 讲：并发与线程：pthread、数据竞争、锁、无锁初步（CS:APP 第 12 章）

> 90 分钟｜讲义版｜前置：第 1–5 讲
> 主线：控制流 → 线程 → 共享数据 → 竞争 → 同步 → 原子与内存序。

## 学习目标

- 能创建、join、detach 一个 pthread，并说清线程之间共享什么、各自私有什么。
- 能构造一个数据竞争，用 ThreadSanitizer 定位到两条冲突栈，并说明 `count++` 为什么不是原子操作。
- 能用互斥锁、条件变量（`while` 等待）或信号量写出正确的有界缓冲区，并解释丢失唤醒与死锁的成因。
- 能说明 `_Atomic` 与 `memory_order` 各保证什么，以及无锁结构里 ABA 与节点回收为什么难。

## 讲稿

### 0–8 分钟｜开场：一行 `i++` 不是一步

把 `count++` 编出来看，是三条：从内存 load 到寄存器、寄存器加一、写回内存。两个线程同时跑，交错可能是：A load 到 0，B load 到 0，A store 1，B store 1。两次自增，结果只加了一次。这不是「概率小所以偶尔错」，而是没有同步时语言和硬件都允许这种交错。

本讲按顺序拆五件事：线程怎么建、共享什么；竞争怎么被工具抓到；锁和条件变量怎么写对；原子操作与内存序能买到什么；无锁为什么难。最后给一条可执行的判断标准。

**关键句：数据竞争不是偶发 bug，而是「没有 happens-before 关系时被允许的交错」；修它要靠同步，不靠加 `sleep` 或重试。**

### 8–26 分钟｜线程与 pthread：共享的壳，私有的栈

`pthread_create(&tid, NULL, fn, arg)` 起一个线程，`fn` 的签名是 `void *(*)(void *)`，返回值由 `pthread_join` 收走。join 阻塞到目标线程结束，并回收它的栈和线程控制块；既不 join 也不 detach，就是僵尸线程，资源泄漏。`pthread_detach` 表示结束后自动回收，detach 之后不能再 join。`pthread_self` 取自身 id，`pthread_equal` 比较两个 id。

线程与进程的差别集中在共享范围：同一进程的线程共享代码段、数据段、堆、文件描述符表、当前工作目录、信号处置；各自私有栈、寄存器、线程局部存储、`errno`、信号屏蔽字。所以线程之间传指针合法，进程之间传指针没有意义。每个线程栈默认 8 MiB 虚拟地址（`ulimit -s`），只在触碰时驻留，开几百个线程虚拟占用很大、RSS 未必高。

pthread 函数用返回值报错，不设 `errno`：写 `int rc = pthread_create(...); if (rc) ...`，不要写 `perror` 然后指望它给出正确原因。

**关键句：线程是「共享地址空间的控制流」；共享让通信便宜，也让竞争成为默认状态，私有栈只保护局部变量。**

### 26–46 分钟｜竞争、互斥锁与死锁

数据竞争要同时满足三条：两个线程访问同一内存位置、至少一个写、没有同步。`count++` 的读改写不原子；`if (p) free(p)` 也有检查与使用之间的窗口。

互斥锁把临界区串行化：`pthread_mutex_lock/unlock` 成对出现，所有返回路径都要解锁。锁保护的是数据的不变量，不是「某几行代码」；先约定「哪把锁保护哪些字段」，再写函数，比事后补锁可靠。锁粒度太粗，并发退化；太细，死锁与维护成本上升。

死锁的四个必要条件：互斥、持有并等待、不可抢占、循环等待。实践中最常见的是锁顺序不一致：线程 A 先 a 后 b，线程 B 先 b 后 a。修法是全局锁序，或 `pthread_mutex_trylock` 失败就释放已持有的锁重来；`pthread_mutex_timedlock` 可以加超时兜底。递归锁只允许同一线程重入，不解决跨线程顺序。

**关键句：锁不是「让程序变慢的开关」，而是「给共享数据规定唯一入口」；死锁几乎总是顺序问题，不是锁本身的问题。**

### 46–62 分钟｜条件变量与信号量

条件变量解决「等某个条件成立」：`pthread_cond_wait(&cv, &m)` 原子地释放锁并睡眠，被唤醒后重新加锁返回。它必须放在 `while` 里：唤醒可能是虚假的，也可能条件被第三个线程抢走。写成 `if` 是经典错误，单生产者单消费者时可能侥幸通过，一加线程就错。

`pthread_cond_signal` 唤醒至少一个等待者，`broadcast` 唤醒全部。signal 时若没有等待者，信号直接丢失，所以「检查条件」和「进入 wait」必须在同一把锁里完成。有界缓冲区用一把锁加两个条件变量就够：生产者等 `count < CAP`，消费者等 `count > 0`，改完 `count` 后 signal 对方。用两把锁容易把检查与等待拆开，产生丢失唤醒。

信号量是计数版同步：`sem_wait` 减一，为 0 则阻塞；`sem_post` 加一。有界缓冲区可以用 `empty=CAP`、`full=0` 两个信号量表达「空位数」与「产品数」，但缓冲区本身的互斥仍要一把锁，除非用单生产者单消费者的无锁队列。

**关键句：条件变量管「等」，互斥锁管「改」；等待必须包在 `while` 里，因为唤醒只保证「可能变了」，不保证「你要的条件成立」。**

### 62–82 分钟｜原子、内存序与无锁

`_Atomic long c;` 配 `atomic_fetch_add(&c, 1)` 把读改写做成不可分割的一步，硬件用 `lock xadd` 或 LL/SC 实现。C11 的 `atomic_*` 默认 `memory_order_seq_cst`，最强也最贵；`relaxed` 只保证原子性，不保证周围访存的顺序；`acquire` 与 `release` 配对建立 happens-before，是锁、引用计数、发布对象的常用组合。

`volatile` 不是同步原语：它只阻止编译器把访问优化掉，不提供原子性，也不建立线程间顺序。用 `volatile` 当标志位，在 x86 上「有时能跑」，换到 ARM 就会挂。

无锁不等于快。CAS 循环在竞争下自旋、烧 CPU；ABA 问题会让 CAS 把「已经变过又变回来」误判成没变；节点回收更难，一个线程 `free` 之后另一个线程可能还在读，需要 hazard pointer、epoch 或 RCU。正确的工程顺序是：先 mutex，测量确认锁是瓶颈，再考虑原子计数、读写锁、无锁队列。

**关键句：原子操作解决「不可分割」，内存序解决「可见顺序」；无锁的难点不在 push，而在「什么时候能安全 free」。**

### 82–90 分钟｜收尾

四条线：生命周期（create/join/detach）、正确性（mutex/condvar/while）、性能（锁粒度、争用、假共享）、工具（TSan、helgrind、`strace -f -e futex`）。假共享补一句：两个线程各写自己的变量，但两个变量落在同一条 64 字节缓存行上，缓存行在两个核之间来回弹，可能比加锁还慢；`alignas(64)` 或填充能分开。

作业：用 TSan 抓一次 `race.c`，再用 mutex 和 `_Atomic` 各修一版，比较三者；把有界缓冲区的 `while` 改成 `if`，观察是否出现错误结果或挂起。

**关键句：并发正确性的底线是「每条共享访问要么有锁、要么是原子、要么有明确的 happens-before」；三条都不满足，就是竞争。**

---

## Slide 大纲（20 页 / 90 分钟）

> 未标「演示」的页为纯讲授。命令按 Ubuntu 22.04 + gcc 11 编写；线程调度、计数结果、耗时均以现场为准。

### S1 封面：并发从一行自增开始（0 min）

- 90 分钟，一条主线：共享数据怎么被安全地改
- 三个问题：竞争怎么发生？锁怎么写对？无锁难在哪？
- 产出：能用 TSan 定位并修复一次竞争
- 环境：Ubuntu 22.04 + gcc + pthread

### S2 路线图（2 min）

- 线程：共享与私有
- 竞争：定义与工具
- 同步：mutex、condvar、semaphore
- 原子与内存序
- 无锁的边界

### S3 一行 `i++` 的三步（5 min）

- load → add → store
- 两个线程的交错示例
- 两次自增只得一次
- 演示：`./race` 的计数小于期望

### S4 线程 vs 进程（9 min）

- 进程：独立地址空间
- 线程：共享代码/数据/堆/fd
- 私有：栈、寄存器、TLS、`errno`
- 切换成本：线程不换 CR3
- 结论：通信便宜，隔离消失

### S5 pthread 生命周期（13 min）

- `pthread_create` 的参数与返回值
- `join`：阻塞 + 回收
- `detach`：自动回收，不能再 join
- 不 join 不 detach = 僵尸线程
- 错误码在返回值，不在 `errno`

### S6 共享与私有（17 min）

- 共享：全局、堆、文件描述符
- 私有：栈上局部变量
- 传指针给线程是合法的
- 生命周期：栈变量不能活过线程
- 演示：传局部变量地址的坑

### S7 数据竞争的定义（21 min）

- 同一内存位置
- 至少一个写
- 没有同步（无 happens-before）
- 三条同时满足才是竞争
- 竞争 ≠ 必然出错，但结果不可依赖

### S8 临界区三条件（25 min）

- 互斥：一次一个
- 前进：没人用时能进
- 有界等待：不能无限饿死
- 锁是实现手段，不是定义
- 保护的是不变量

### S9 互斥锁（29 min）

- `lock/unlock` 成对
- 所有返回路径都要解锁
- 先定「锁保护哪些字段」
- 粒度：粗则慢，细则险
- 演示：mutex 版计数正确

### S10 死锁（33 min）

- 四条件：互斥/持有等待/不可抢占/循环等待
- 最常见：锁顺序相反
- 修法：全局锁序
- 兜底：`trylock`、`timedlock`
- 递归锁不解决跨线程顺序

### S11 锁粒度与争用（37 min）

- 争用：线程排队等锁
- 临界区越短越好
- 但别把不变量拆散
- 读写锁适合读多写少
- `strace -f -e futex` 看等待

### S12 条件变量（41 min）

- 等「条件成立」，不是等时间
- `cond_wait` 原子释放锁
- 返回时重新持锁
- `signal` 至少唤醒一个
- `broadcast` 唤醒全部

### S13 为什么必须 `while`（45 min）

- 虚假唤醒
- 条件被第三个线程抢走
- `if` 只检查一次
- 检查与 wait 必须同锁
- 演示：`if` 版本在压力下出错

### S14 有界缓冲区（49 min）

- 一把锁 + 两个条件变量
- 生产者等「不满」
- 消费者等「不空」
- 改完 `count` 后 signal 对方
- 两把锁容易丢唤醒

### S15 信号量（53 min）

- 计数同步：`sem_wait/sem_post`
- `empty=CAP`、`full=0`
- 只表达数量，不表达互斥
- 缓冲区互斥仍需锁
- 与条件变量的取舍

### S16 原子操作（57 min）

- `_Atomic` 与 `atomic_fetch_add`
- 读改写不可分割
- 硬件：`lock xadd` 或 LL/SC
- 默认 `seq_cst`
- 原子 ≠ 无锁

### S17 内存序（61 min）

- `relaxed`：只保证原子
- `acquire/release`：配对建立顺序
- `seq_cst`：全局单一顺序
- `volatile` 不是同步
- x86 能跑不代表 ARM 能跑

### S18 无锁栈与 CAS（65 min）

- CAS 循环：读、算、尝试替换
- 失败重试，竞争下自旋
- 无锁不等于快
- 计数、标志位适合原子
- 复杂结构优先用锁

### S19 ABA 与回收（69 min）

- ABA：A→B→A，CAS 误判
-  tagged pointer / 版本号
- `free` 后仍可能被读
- hazard pointer / epoch / RCU
- 回收才是无锁的真正难点

### S20 收尾与作业（73 min）

- 四条线：生命周期/正确性/性能/工具
- 底线：锁、原子、happens-before 三选一
- 作业：TSan 抓 race + 两种修法
- 下讲：网络编程与并发服务器

> 页码按 90 分钟排到 S20 的 73 min，余下 17 分钟用于 S3、S9、S13 的现场演示与提问；演示超时则压缩 S17。

---

## 实验

> 环境：Ubuntu 22.04，`gcc` 11、pthread、ThreadSanitizer（gcc 自带）。计数结果与耗时受调度影响，下文只写「应看到什么形态」，具体数值**待现场验证**。TSan 只用于课堂定位，不要带进生产构建。

```bash
# 0) 环境确认（不安装任何东西）
nproc
gcc --version | head -1
mkdir -p ~/sys-l6 && cd ~/sys-l6
```

```bash
# 1) 制造竞争：4 线程各加 100 万次
cat > race.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

#ifndef NTHREADS
#define NTHREADS 4
#endif
#ifndef NITER
#define NITER 1000000L
#endif

static long counter = 0;

static void *worker(void *arg) {
    (void)arg;
    for (long i = 0; i < NITER; i++) counter++;
    return NULL;
}

int main(void) {
    pthread_t t[NTHREADS];
    for (int i = 0; i < NTHREADS; i++) {
        int rc = pthread_create(&t[i], NULL, worker, NULL);
        if (rc) { fprintf(stderr, "pthread_create: %d\n", rc); return 1; }
    }
    for (int i = 0; i < NTHREADS; i++) pthread_join(t[i], NULL);
    printf("counter=%ld expected=%ld\n", counter, (long)NTHREADS * NITER);
    return 0;
}
EOF
gcc -O1 -g -Wall -pthread -o race race.c
for i in 1 2 3; do ./race; done
```

**观察点**：`expected` 应为 4000000；实际 `counter` 通常小于它，且三次结果不一定相同。机器核数多、`-O1` 把自增优化得更紧时，也可能碰巧接近期望值，所以「跑对一次」不能证明没有竞争。具体数值**待现场验证**。

```bash
# 2) ThreadSanitizer：让工具指出两条冲突栈
gcc -O1 -g -fsanitize=thread -pthread -o race_tsan race.c
./race_tsan 2>&1 | head -40
# 预期形态：WARNING: ThreadSanitizer: data race
# 下面给出 Write/Read 两条栈，定位到 race.c 的 counter++ 行
```

**观察点**：输出里应出现 `data race`，并指出同一地址上的写与读分别发生在哪个线程、哪一行；行号应落在 `worker` 的 `counter++`。TSan 会放大内存与拖慢速度，`NITER` 大时跑得久，可改 `-DNITER=200000` 重编，**耗时待现场验证**。

```bash
# 3) 两种修法：互斥锁 与 原子加
cat > fixed_mutex.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>

#ifndef NTHREADS
#define NTHREADS 4
#endif
#ifndef NITER
#define NITER 1000000L
#endif

static long counter = 0;
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

static void *worker(void *arg) {
    (void)arg;
    for (long i = 0; i < NITER; i++) {
        pthread_mutex_lock(&m);
        counter++;
        pthread_mutex_unlock(&m);
    }
    return NULL;
}

int main(void) {
    pthread_t t[NTHREADS];
    for (int i = 0; i < NTHREADS; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < NTHREADS; i++) pthread_join(t[i], NULL);
    printf("mutex counter=%ld expected=%ld\n", counter, (long)NTHREADS * NITER);
    return 0;
}
EOF

cat > fixed_atomic.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

#ifndef NTHREADS
#define NTHREADS 4
#endif
#ifndef NITER
#define NITER 1000000L
#endif

static atomic_long counter = 0;

static void *worker(void *arg) {
    (void)arg;
    for (long i = 0; i < NITER; i++)
        atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed);
    return NULL;
}

int main(void) {
    pthread_t t[NTHREADS];
    for (int i = 0; i < NTHREADS; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < NTHREADS; i++) pthread_join(t[i], NULL);
    printf("atomic counter=%ld expected=%ld\n", (long)counter, (long)NTHREADS * NITER);
    return 0;
}
EOF

gcc -O1 -g -Wall -pthread -o fixed_mutex fixed_mutex.c
gcc -O1 -g -Wall -pthread -o fixed_atomic fixed_atomic.c
./fixed_mutex
./fixed_atomic
gcc -O1 -g -fsanitize=thread -pthread -o fixed_atomic_tsan fixed_atomic.c && ./fixed_atomic_tsan
```

**观察点**：两个修法都应打印 `4000000`，TSan 版应无 `data race` 警告。耗时上，低争用时 atomic 往往快于 mutex，核多、争用重时结论可能反转，**待现场验证**；不要在课堂上把「atomic 一定更快」当结论。

```bash
# 4) 有界缓冲区：一把锁 + 两个条件变量
cat > pc.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>

#define CAP 8
#ifndef TOTAL
#define TOTAL 200000
#endif

static int buf[CAP];
static int head, tail, count;
static long sum_in, sum_out;
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t not_full  = PTHREAD_COND_INITIALIZER;
static pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

static void *producer(void *arg) {
    (void)arg;
    for (int i = 1; i <= TOTAL; i++) {
        pthread_mutex_lock(&m);
        while (count == CAP) pthread_cond_wait(&not_full, &m);
        buf[tail] = i;
        tail = (tail + 1) % CAP;
        count++;
        sum_in += i;
        pthread_cond_signal(&not_empty);
        pthread_mutex_unlock(&m);
    }
    return NULL;
}

static void *consumer(void *arg) {
    (void)arg;
    for (int i = 1; i <= TOTAL; i++) {
        pthread_mutex_lock(&m);
        while (count == 0) pthread_cond_wait(&not_empty, &m);
        int v = buf[head];
        head = (head + 1) % CAP;
        count--;
        sum_out += v;
        pthread_cond_signal(&not_full);
        pthread_mutex_unlock(&m);
    }
    return NULL;
}

int main(void) {
    pthread_t p, c;
    pthread_create(&p, NULL, producer, NULL);
    pthread_create(&c, NULL, consumer, NULL);
    pthread_join(p, NULL);
    pthread_join(c, NULL);
    printf("sum_in=%ld sum_out=%ld\n", sum_in, sum_out);
    return 0;
}
EOF
gcc -O1 -g -Wall -pthread -o pc pc.c
./pc
gcc -O1 -g -fsanitize=thread -pthread -o pc_tsan pc.c && ./pc_tsan
```

**观察点**：`sum_in` 与 `sum_out` 应相等，且等于 `TOTAL*(TOTAL+1)/2`；TSan 版应无警告。`TOTAL` 增大到百万级时耗时上升，**待现场验证**。

```bash
# 5) 把 while 改成 if：观察错误或挂起
sed 's/while (count == CAP)/if (count == CAP)/; s/while (count == 0)/if (count == 0)/' pc.c > pc_if.c
gcc -O1 -g -Wall -pthread -o pc_if pc_if.c
timeout 5 ./pc_if; echo "exit=$?"
# exit=124 表示超时（多半卡在 wait）；若正常退出，也可能 sum 不等或 count 越界
```

**观察点**：`if` 版本只检查一次条件，虚假唤醒或条件被抢走后会继续往下写，可能出现 `sum_in != sum_out`、缓冲区越界，或两个线程互相等而挂起。**是否必现取决于调度，待现场验证**；这条实验的目的是说明「`while` 不是风格，是正确性要求」。

```bash
# 6) 死锁：相反顺序拿两把锁
cat > deadlock.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static pthread_mutex_t a = PTHREAD_MUTEX_INITIALIZER;
static pthread_mutex_t b = PTHREAD_MUTEX_INITIALIZER;

static void *t1(void *arg) {
    (void)arg;
    pthread_mutex_lock(&a);
    usleep(100000);
    pthread_mutex_lock(&b);
    pthread_mutex_unlock(&b);
    pthread_mutex_unlock(&a);
    return NULL;
}

static void *t2(void *arg) {
    (void)arg;
    pthread_mutex_lock(&b);
    usleep(100000);
    pthread_mutex_lock(&a);
    pthread_mutex_unlock(&a);
    pthread_mutex_unlock(&b);
    return NULL;
}

int main(void) {
    pthread_t x, y;
    pthread_create(&x, NULL, t1, NULL);
    pthread_create(&y, NULL, t2, NULL);
    pthread_join(x, NULL);
    pthread_join(y, NULL);
    puts("no deadlock");
    return 0;
}
EOF
gcc -O1 -g -Wall -pthread -o deadlock deadlock.c
timeout 5 ./deadlock; echo "exit=$?"
```

**观察点**：预期 5 秒后超时，`exit=124`，且没有打印 `no deadlock`。若机器调度恰好让一个线程先拿完两把锁，也可能正常退出，**待现场验证**；可多跑几次。定位方法是另开终端 `gdb -p <pid>`，再看 `thread apply all bt` 是否各自卡在 `pthread_mutex_lock`。

```bash
# 7) 假共享：同一缓存行 vs 分开的缓存行
cat > false_sharing.c <<'EOF'
#define _GNU_SOURCE
#include <pthread.h>
#include <stddef.h>
#include <stdio.h>
#include <time.h>

#ifndef N
#define N 50000000L
#endif

struct packed { volatile long a; volatile long b; };
struct padded { volatile long a; char pad[64]; volatile long b; };

static double now_ms(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000.0 + ts.tv_nsec / 1e6;
}

static void *bump(void *p) {
    volatile long *v = (volatile long *)p;
    for (long i = 0; i < N; i++) *v += i;
    return NULL;
}

static double run(void *pa, void *pb) {
    pthread_t t1, t2;
    double t0 = now_ms();
    pthread_create(&t1, NULL, bump, pa);
    pthread_create(&t2, NULL, bump, pb);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    return now_ms() - t0;
}

int main(void) {
    struct packed p = {0, 0};
    struct padded q = {0, 0};
    printf("offsetof: packed.b=%zu padded.b=%zu\n",
           offsetof(struct packed, b), offsetof(struct padded, b));
    printf("packed %.1f ms\n", run((void *)&p.a, (void *)&p.b));
    printf("padded %.1f ms\n", run((void *)&q.a, (void *)&q.b));
    return 0;
}
EOF
gcc -O2 -g -Wall -pthread -o false_sharing false_sharing.c
./false_sharing
```

**观察点**：`packed.b` 的偏移是 8，两个计数器同处一条 64 字节缓存行；`padded.b` 的偏移是 72，分属两行。通常 `padded` 明显快于 `packed`，但差距随核数、频率、编译器优化变化，**具体毫秒数待现场验证**；若两者接近，先确认 `volatile` 没被优化掉。

```bash
# 8) 可选：看 futex 等待与线程创建开销
strace -f -c -e trace=futex,clone ./fixed_mutex 2>&1 | tail -12
# 需要 strace；计数随内核与调度变化，只作形态观察
```

实验要求：记录每步的实际命令、`counter`/`sum` 结果、TSan 报出的行号、`packed` 与 `padded` 的耗时；与讲义预期不同的地方写进课堂记录；跑不出 `perf`/`strace` 就标「待现场验证」，不要编造数字。

## 测验

1. 数据竞争的三个必要条件是什么？`count++` 为什么满足？
答案：两个线程访问同一内存位置、至少一个写、没有同步（不存在 happens-before）。`count++` 编译成 load、add、store 三步，两个线程可以同时 load 同一个旧值再各自写回，读改写整体不是原子操作，且没有锁或原子变量建立顺序。

2. `pthread_join` 与 `pthread_detach` 的区别是什么？只 create 不 join 也不 detach 会怎样？
答案：`join` 阻塞等待线程结束并回收其栈与线程控制块，之后可取返回值；`detach` 把线程标为分离，结束后由系统自动回收，之后不能再 join。既不 join 也不 detach，线程结束后资源不回收，形成僵尸线程，长时间运行会耗尽线程资源。

3. 为什么 `pthread_cond_wait` 必须放在 `while` 里而不是 `if` 里？
答案：唤醒只表示「条件可能变了」，可能是虚假唤醒，也可能条件在唤醒后被第三个线程抢走；`if` 只检查一次就继续执行，会在条件不成立时进入临界区。`while` 重新检查，只有条件真正成立才往下走；且检查与 wait 必须在同一把锁的保护下，避免丢失唤醒。

4. `memory_order_relaxed`、`acquire/release`、`seq_cst` 各保证什么？`volatile` 能替代它们吗？
答案：`relaxed` 只保证该操作的原子性，不约束周围访存顺序；`acquire` 与 `release` 配对，保证 release 之前的写对 acquire 之后的读可见，建立 happens-before；`seq_cst` 在此之上再给所有线程一个全局一致的顺序。`volatile` 只阻止编译器优化掉访问，不保证原子性、不建立线程间顺序，不能替代原子操作与内存序。

5. 什么是 ABA 问题？为什么无锁结构的节点回收比 push/pop 更难？
答案：ABA 指某值从 A 变成 B 又变回 A，CAS 只比较当前值，会误以为「没变过」而成功，导致结构损坏；可用带版本号的指针或 tagged pointer 缓解。节点回收难在：一个线程准备 `free` 节点时，另一个线程可能已读到该节点的指针并即将访问，`free` 后就是 use-after-free；需要 hazard pointer、epoch 或 RCU 等延迟回收机制确认无人引用后才能释放。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂实验 | 30% | 能跑出竞争、用 TSan 指出两条冲突栈，并用 mutex 与 atomic 各修一版且结果正确 |
| 作业 | 40% | 三题：① 有界缓冲区改成 `if` 后复现问题并解释；② 用 `trylock` 或全局锁序修复死锁；③ 用 `alignas(64)` 消除假共享并给出前后耗时 |
| 课堂参与 | 30% | 能复述竞争三条件、条件变量为什么用 `while`，说明 `relaxed/acquire/release/seq_cst` 与 `volatile` 的边界 |
