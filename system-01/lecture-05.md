# 第 5 讲：虚拟内存：地址空间、页表、TLB、mmap、malloc（CS:APP 第 9 章）

> 90 分钟｜讲义版｜前置：第 1–4 讲
> 主线：虚拟地址 → 页表 → 物理页；缺页 → TLB → 换页；mmap → malloc → arena。

## 学习目标

- 能画出一个 48 位虚拟地址的 `9+9+9+9+12` 拆解，并说明四级页表每一级查什么、PTE 的 present/writable/NX 各拦截什么。
- 能用 `/proc/self/maps`、`pmap`、`mincore` 区分 VSZ 与 RSS，并判断一段内存是「已映射未触碰」还是「已驻留」。
- 能写出 `mmap` 的匿名映射与文件映射，说明 `MAP_PRIVATE` 与 `MAP_SHARED` 在写时复制和回写上的差别。
- 能解释 `malloc` 的两种内核来源（`brk` 与 `mmap`）与空闲块分箱，说明 `free` 之后 RSS 为什么常常不降。

## 讲稿

### 0–8 分钟｜开场：每个进程都以为自己独占内存

写三行程序：打印一个局部变量地址、一个全局变量地址、一次 `malloc` 返回的地址，连跑两次。同一次运行里三者相差很远，两次运行之间又完全不同；可程序里的指针始终「看起来」能用。这就是虚拟内存要解决的第一件事：给每个进程一份独立、连续、从固定地址开始的假象，再把这张假地址表翻译成不连续的物理页。第二件事是隔离：越界访问在页表这一层就被拦住，进程看不到、也不该看到别人的页。第三件事是共享与懒加载：同一个 `libc.so` 的代码页可以被几百个进程映射进各自地址空间，物理上只有一份。

先统一三个词：虚拟地址是 CPU 发出的地址，物理地址是内存条上的地址，页是两边的翻译粒度，通常是 4 KiB，`getconf PAGESIZE` 可查。翻译单位是页，不是字节；这一点决定了后面所有「按页」的行为。

**关键句：虚拟内存不是「一块内存」，而是「一张映射表加一套缺页处理流程」；进程看到的是表，内核改的也是表。**

### 8–26 分钟｜地址空间与页表

x86-64 的 48 位虚拟地址拆成 `9+9+9+9+12`：高 36 位是四级页号，低 12 位是页内偏移。页表是一棵四级树：PML4 → PDPT → PD → PT，每级 512 项，每项 8 字节，所以一张页表正好 4 KiB、一页装 512 个 PTE。PTE 里除物理页号外还有 present、writable、user、accessed、dirty、NX 等位；present=0 时访问触发缺页，writable=0 时写触发保护异常，NX=1 时取指触发异常。

为什么不用一级平表：48 位空间按 4 KiB 分页有 2^36 个页，平表要 512 GiB，不可能。四级树按需分配，一个只用了少量地址的进程只需要几张页表。代价是 TLB 未命中时要走四次访存，每级一次，最后再取数据，所以 CPU 里必须有 TLB。

缺页分三类：页已在内存但 PTE 还没建（首次访问匿名页、写时复制），内核补一条 PTE 就返回，叫 minor fault；页在文件或交换区里，要读进来，叫 major fault，慢几个数量级；地址根本不属于任何 VMA，内核发 SIGSEGV，这是错误而不是正常的缺页处理。`/proc/self/stat` 里的 minflt、majflt 就是这两类计数。

**关键句：页表是按需生长的四级树；PTE 的 present、writable、NX 三位，把「没映射、只读、不可执行」变成了硬件能当场判定的三种错误。**

### 26–46 分钟｜TLB 与地址翻译的成本

TLB 是页表项的高速缓存，通常几十到几百项，按 VPN 查找。命中时几个周期完成翻译；未命中时硬件做页表游走，四级就是四次可能落空的访存，再叠上数据本身那一次。所以顺序访问大数组和随机访问大数组，在 TLB 上的表现差很多：前者一个 4 KiB 页覆盖 512 个 8 字节元素，后者几乎每个元素都可能换一项。大页（2 MiB、1 GiB）就是用更少的 TLB 项覆盖更大范围，`madvise(MADV_HUGEPAGE)` 可以向内核建议使用透明大页。

TLB 与进程切换也有关：x86 切换 CR3 会刷新非全局项，PCID 能缓解但不能消除；而线程共享同一地址空间，切换时 CR3 不变。这就是线程切换比进程切换便宜的一个具体原因，第 6 讲会用到。

可以用 `perf stat -e dTLB-loads,dTLB-load-misses` 观察，但容器与 `perf_event_paranoid` 常限制普通用户，**命令可用性待现场验证**。

**关键句：页表决定「对不对」，TLB 决定「快不快」；局部性好不只是 cache 友好，也是 TLB 友好。**

### 46–62 分钟｜mmap：把文件或匿名内存接进地址空间

`mmap(addr, len, prot, flags, fd, offset)` 在地址空间里登记一段 VMA，不立即分配物理页。`prot` 取 `PROT_READ/WRITE/EXEC`；`flags` 里 `MAP_PRIVATE` 写时复制、`MAP_SHARED` 写回文件、`MAP_ANONYMOUS` 不需要 fd（fd 传 -1，offset 传 0）。文件映射的 offset 必须是页大小整数倍。返回值是 `MAP_FAILED` 时要查 `errno`，不要拿它和合法地址比较大小。

文件映射读文件比 `read` 少一次拷贝：页缓存里的页直接映射进用户地址空间，第一次访问触发 major fault，之后是 minor。`MAP_SHARED` 的写由内核在 `msync` 或回写时落盘；`MAP_PRIVATE` 的写触发 COW，改动不落盘。这和上一讲 `fork` 的写时复制是同一套机制。

匿名映射是大块 `malloc` 的底层手段，也是线程栈的底层手段：pthread 用 `mmap` 分配栈，再用 `mprotect` 在栈底加一条 guard page。`munmap` 释放映射；`mprotect` 改权限；`madvise(MADV_DONTNEED)` 把页还给内核但保留 VMA，下一次访问重新缺页并清零。很多人用它「释放」大块内存，RSS 会掉，但地址范围还在。

**关键句：`mmap` 只登记 VMA，物理页在第一次触碰时才来；`MAP_PRIVATE` 是 COW，`MAP_SHARED` 才是共享写回。**

### 62–82 分钟｜malloc：在 VMA 之上做分配器

`malloc` 不是系统调用，是用户态分配器。glibc 的 ptmalloc2 有两个内核来源：小块从 `brk` 维护的堆顶切，大块默认超过 `M_MMAP_THRESHOLD`（初始 128 KiB，会动态调整）就直接 `mmap`。所以申请 100 KiB 和申请 1 MiB，在 `/proc/self/maps` 里可能分别表现为「堆长了一点」和「多了一个匿名段」。

空闲块按大小分箱：tcache 是每线程每大小类的单向链表，无锁，默认每类最多缓存 7 个；再往下是 fastbin、small bin、large bin、unsorted bin。`free` 默认不把内存还给内核，只把块放回箱子，能与相邻空闲块合并就合并。所以「free 之后 RSS 不降」是正常现象，碎片也是这么累积起来的。

多线程下每个线程尽量用自己的 arena，64 位默认上限与核数相关，`MALLOC_ARENA_MAX` 可以限制。arena 多省锁，但费虚拟地址、也更容易碎片。`malloc_usable_size` 返回实际可用字节，通常大于请求值；`mallopt(M_MMAP_THRESHOLD, n)` 可以改阈值。`MALLOC_CHECK_`、`mtrace` 能查一部分堆错误，但不要当 sanitizer 用，ASan 更可靠。

**关键句：`malloc` 是「用户态缓存加两种内核来源」；`free` 是还给分配器，不是还给内核。**

### 82–90 分钟｜收尾

三条线收一下：地址线（虚拟地址 → 四级页表 → 物理页）、性能线（TLB 命中率、缺页次数、局部性）、接口线（`mmap/mprotect/madvise` 与 `malloc/free` 的分层）。排查内存问题的顺序也基本固定：先看 `/proc/<pid>/maps` 和 `smaps_rollup` 分清 VSZ 与 RSS，再看缺页计数，最后才怀疑分配器。

作业：写一个程序分别 `malloc` 64 KiB 与 1 MiB，打印 `/proc/self/maps` 的前后差异；再用 `mincore` 或 `/proc/self/stat` 的 minflt 证明「映射了但没触碰的页不驻留」。

**关键句：虚拟内存把「地址」和「存储」解耦；理解这张表，才能解释缺页、COW、共享库、malloc 行为和 RSS 的每一个数字。**

---

## Slide 大纲（20 页 / 90 分钟）

> 未标「演示」的页为纯讲授。命令按 Ubuntu 22.04 + gcc/binutils 编写；地址、页数、RSS、块大小均以现场为准。

### S1 封面：从地址到物理页（0 min）

- 90 分钟，一条主线：虚拟地址怎么落到物理页
- 三个问题：为什么地址每次不同？缺页在做什么？`free` 为什么不还内存？
- 产出：能读 `maps`、`smaps`、缺页计数
- 环境：Ubuntu 22.04 + gcc + binutils

### S2 路线图（2 min）

- 地址空间：假象、隔离、共享
- 页表：四级树与 PTE 位
- TLB：翻译的成本
- `mmap` 与 `malloc`：两层接口

### S3 三个地址（5 min）

- 局部变量在栈、全局在数据段、`malloc` 在堆
- 同一次运行地址相差很远
- 两次运行地址完全不同（ASLR）
- 演示：`./addr` 打印三个地址与 `/proc/self/maps`

### S4 地址空间解决什么（9 min）

- 假象：每个进程都从固定布局开始
- 隔离：越界在页表层被拦
- 共享：`libc.so` 代码页物理只有一份
- 懒加载：映射不等于占用
- 粒度：页，不是字节

### S5 页与页框（13 min）

- 虚拟页（page）与物理页框（frame）
- 典型 4 KiB，`getconf PAGESIZE`
- 页内偏移 12 位
- 翻译只换页号，偏移不动
- VPN 与 PPN 的对应关系

### S6 48 位怎么拆（17 min）

- `9+9+9+9+12`
- 高 36 位是四级页号
- 每级 512 项 → 每张表 4 KiB
- 页内偏移 12 位 = 4 KiB
- 为什么不是一级平表：2^36 项不可行

### S7 四级页表（21 min）

- PML4 → PDPT → PD → PT
- 每级用 9 位索引
- 缺失的子树不分配
- 一次翻译最多四次访存
- 演示：`/proc/self/maps` 看 VMA 分布

### S8 PTE 的位（25 min）

- present：不在就缺页
- writable：只读页写入触发保护
- user：内核页不给用户态
- NX：不可执行
- accessed/dirty：给换页算法用

### S9 缺页三类（29 min）

- minor：页在内存，补 PTE
- major：页在文件/交换区，要读盘
- invalid：不属于任何 VMA → SIGSEGV
- `minflt` / `majflt` 两个计数
- 缺页是正常机制，不是错误

### S10 TLB（33 min）

- 页表项的硬件缓存
- 命中几个周期，未命中走页表
- 容量有限，靠局部性
- 进程切换刷新（PCID 缓解）
- 线程共享地址空间 → 不换 CR3

### S11 局部性与大页（37 min）

- 顺序访问：一页覆盖 512 个元素
- 随机访问：频繁换 TLB 项
- 2 MiB / 1 GiB 大页
- `MADV_HUGEPAGE` 只是建议
- `perf stat` 观察 TLB，权限待现场验证

### S12 mmap 接口（41 min）

- `addr/len/prot/flags/fd/offset`
- `PROT_READ|WRITE|EXEC`
- `MAP_PRIVATE / MAP_SHARED`
- `MAP_ANONYMOUS`：fd=-1
- 文件 offset 必须页对齐

### S13 私有与共享（45 min）

- `MAP_PRIVATE`：写触发 COW
- `MAP_SHARED`：写回文件
- `msync` 控制落盘
- 与 `fork` 的 COW 同源
- 演示：同一文件两种映射各写一次

### S14 文件映射与页缓存（49 min）

- 页缓存中的页直接映射
- 首次访问 major fault
- 之后 minor fault
- 比 `read` 少一次拷贝
- 文件被截断会触发 SIGBUS

### S15 匿名映射（53 min）

- 无 fd 的私有映射
- 大块 `malloc` 的来源
- 线程栈的来源
- guard page 用 `mprotect` 实现
- 首次写才分配零页

### S16 mprotect / madvise（57 min）

- `mprotect` 改权限
- `madvise(MADV_DONTNEED)` 还页留 VMA
- 再访问重新缺页清零
- `MADV_HUGEPAGE` 建议大页
- `munmap` 才真正撤销映射

### S17 malloc 的两个来源（61 min）

- 小块：`brk` 堆顶
- 大块：`mmap`，阈值默认 128 KiB
- 阈值会动态调整
- `/proc/self/maps` 能看到差别
- 演示：64 KiB 与 1 MiB 对比

### S18 分箱与碎片（65 min）

- tcache：每线程每类 7 个
- fastbin / small / large / unsorted
- `free` 放回箱子并尝试合并
- RSS 不降是正常现象
- 碎片来自大小不匹配与不合并

### S19 多线程与调参（69 min）

- 每线程尽量独立 arena
- `MALLOC_ARENA_MAX` 限上限
- `malloc_usable_size` 看实际大小
- `mallopt` 改 mmap 阈值
- 查堆错误用 ASan，不用 `MALLOC_CHECK_` 兜底

### S20 收尾与作业（73 min）

- 三条线：地址 / 性能 / 接口
- 排查顺序：maps → 缺页 → 分配器
- 作业：64 KiB vs 1 MiB + 驻留证明
- 下讲：并发与线程

> 页码按 90 分钟排到 S20 的 73 min，余下 17 分钟用于 S7、S13、S17 的现场演示与提问；演示超时则压缩 S14。

---

## 实验

> 环境：Ubuntu 22.04，`gcc`、`binutils`。所有地址、页数、RSS、块大小因机器、内核与 glibc 版本而异；下文只写「应看到什么形态」，具体数值**待现场验证**。

```bash
# 0) 环境确认（不安装任何东西）
getconf PAGESIZE
uname -r
gcc --version | head -1
mkdir -p ~/sys-l5 && cd ~/sys-l5
```

```bash
# 1) 三个地址与进程映射
cat > addr.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int g_init = 1;
int g_bss;
static int s_init = 2;

int main(void) {
    int local = 3;
    void *heap = malloc(64);
    printf("pid=%d\n", getpid());
    printf("&local=%p &g_init=%p &g_bss=%p &s_init=%p heap=%p\n",
           (void *)&local, (void *)&g_init, (void *)&g_bss,
           (void *)&s_init, heap);
    printf("--- /proc/self/maps ---\n");
    FILE *f = fopen("/proc/self/maps", "r");
    if (!f) { perror("fopen"); return 1; }
    char line[512];
    while (fgets(line, sizeof line, f)) fputs(line, stdout);
    fclose(f);
    free(heap);
    return 0;
}
EOF
gcc -O0 -g -Wall -o addr addr.c
./addr
./addr | head -5          # 再跑一次，比较两次地址
```

**观察点**：`&local` 落在 `[stack]` 区间，`&g_init`/`&s_init` 落在可执行文件映射的读写段，`&g_bss` 靠近 `.bss`，`heap` 落在 `[heap]`。两次运行的栈地址、堆地址通常不同（ASLR），但同一进程内的相对布局稳定。各段起止地址**待现场验证**。

```bash
# 2) 映射不等于驻留：mincore + statm + 缺页计数
cat > demand.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/mman.h>

static long rss_kb(void) {
    FILE *f = fopen("/proc/self/statm", "r");
    long size = 0, resident = 0;
    if (f) { if (fscanf(f, "%ld %ld", &size, &resident) != 2) resident = -1; fclose(f); }
    return resident * (sysconf(_SC_PAGESIZE) / 1024);
}

static long resident_pages(void *p, size_t len) {
    size_t pages = (len + 4095) / 4096;
    unsigned char *vec = malloc(pages);
    if (!vec) return -1;
    if (mincore(p, len, vec) != 0) { perror("mincore"); free(vec); return -1; }
    long n = 0;
    for (size_t i = 0; i < pages; i++) if (vec[i] & 1) n++;
    free(vec);
    return n;
}

static void faults(long *min, long *maj) {
    FILE *f = fopen("/proc/self/stat", "r");
    char buf[4096];
    long v[24]; int i = 0;
    char *p, *tok;
    if (!f) return;
    if (!fgets(buf, sizeof buf, f)) { fclose(f); return; }
    fclose(f);
    p = strrchr(buf, ')');
    if (!p) return;
    tok = strtok(p + 1, " ");
    while (tok && i < 24) { v[i++] = atol(tok); tok = strtok(NULL, " "); }
    if (i >= 10) { *min = v[7]; *maj = v[9]; }   /* 10th/12th field */
}

int main(void) {
    size_t len = 16UL << 20;
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    printf("after mmap : rss=%ld KB resident=%ld/%zu\n",
           rss_kb(), resident_pages(p, len), len / 4096);
    for (size_t i = 0; i < len; i += 4096) p[i] = 1;
    printf("after touch: rss=%ld KB resident=%ld/%zu\n",
           rss_kb(), resident_pages(p, len), len / 4096);
    madvise(p, len, MADV_DONTNEED);
    printf("after madv : rss=%ld KB resident=%ld/%zu\n",
           rss_kb(), resident_pages(p, len), len / 4096);
    long mn = -1, mj = -1;
    faults(&mn, &mj);
    printf("minflt=%ld majflt=%ld\n", mn, mj);
    munmap(p, len);
    return 0;
}
EOF
gcc -O0 -g -Wall -o demand demand.c
./demand
```

**观察点**：`after mmap` 的 resident 应为 0 或接近 0，RSS 不因映射 16 MiB 而上涨；`after touch` 的 resident 应接近 4096 页（每页只写第一个字节，也会因整页分配而驻留）；`after madv` 应回落到 0 附近，RSS 同步下降。`minflt` 应明显增长，`majflt` 在纯匿名映射上通常为 0。具体数字**待现场验证**。

```bash
# 3) malloc 的两个来源：64 KiB 走 brk，1 MiB 走 mmap
cat > heap.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <malloc.h>
#include <string.h>

static void dump(const char *tag) {
    printf("--- %s ---\n", tag);
    FILE *f = fopen("/proc/self/maps", "r");
    char line[512];
    if (!f) return;
    while (fgets(line, sizeof line, f)) fputs(line, stdout);
    fclose(f);
}

int main(void) {
    dump("before");
    void *a = malloc(64 * 1024);
    printf("64KiB ptr=%p usable=%zu\n", a, malloc_usable_size(a));
    dump("after 64KiB");
    void *b = malloc(1024 * 1024);
    printf("1MiB  ptr=%p usable=%zu\n", b, malloc_usable_size(b));
    dump("after 1MiB");
    free(a);
    free(b);
    dump("after free");
    return 0;
}
EOF
gcc -O0 -g -Wall -o heap heap.c
./heap > heap.log
grep -nE '^---|\[heap\]|64KiB|1MiB' heap.log
```

**观察点**：`64KiB` 之后通常只看到 `[heap]` 变大，或 `[heap]` 上方新增一小段匿名映射；`1MiB` 之后应出现一段与 `[heap]` 不连续的匿名 `rw-p` 映射（`mmap` 来源）。`usable` 一般略大于请求值。`after free` 里那段匿名映射可能消失（`munmap`），而 `[heap]` 通常不缩。阈值是否正好在 128 KiB 附近、`[heap]` 是否增长，**待现场验证**。

```bash
# 4) 文件映射：MAP_SHARED 落盘，MAP_PRIVATE 不落盘
cat > filemap.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>

int main(int argc, char **argv) {
    const char *path = argc > 1 ? argv[1] : "mapfile.txt";
    int fd = open(path, O_RDWR | O_CREAT, 0644);
    if (fd < 0) { perror("open"); return 1; }
    if (ftruncate(fd, 4096) != 0) { perror("ftruncate"); return 1; }
    char *shared = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    char *priv   = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_PRIVATE, fd, 0);
    if (shared == MAP_FAILED || priv == MAP_FAILED) { perror("mmap"); return 1; }
    strcpy(shared, "shared-write\n");
    strcpy(priv, "private-write\n");
    if (msync(shared, 4096, MS_SYNC) != 0) perror("msync");
    printf("shared=[%s] private=[%s]\n", shared, priv);
    munmap(shared, 4096);
    munmap(priv, 4096);
    close(fd);
    return 0;
}
EOF
gcc -O0 -g -Wall -o filemap filemap.c
./filemap
tr -d '\0' < mapfile.txt     # 应只剩 shared-write
grep -c 'private-write' mapfile.txt || true   # 预期 0
```

**观察点**：进程内两块映射各看到自己写的内容，但文件里只有 `shared-write`；`MAP_PRIVATE` 的那一页在写入时被复制，改动不落盘。`tr` 把文件补齐用的 NUL 去掉，避免终端出现乱码。写回时机与 `msync` 行为**待现场验证**。

```bash
# 5) 复制成本：COW 只复制被写的页
cat > cow.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/mman.h>

static long rss_kb(void) {
    FILE *f = fopen("/proc/self/statm", "r");
    long size = 0, resident = 0;
    if (f) { if (fscanf(f, "%ld %ld", &size, &resident) != 2) resident = -1; fclose(f); }
    return resident * (sysconf(_SC_PAGESIZE) / 1024);
}

int main(void) {
    size_t len = 32UL << 20;
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    memset(p, 1, len);                       /* 先全部驻留 */
    printf("parent rss=%ld KB\n", rss_kb());
    pid_t pid = fork();
    if (pid == 0) {
        printf("child before write rss=%ld KB\n", rss_kb());
        for (size_t i = 0; i < len; i += 4096) p[i] = 2;   /* 写 1/512 的字节，但每页都写 */
        printf("child after write  rss=%ld KB\n", rss_kb());
        _exit(0);
    }
    waitpid(pid, NULL, 0);
    printf("parent after child rss=%ld KB\n", rss_kb());
    munmap(p, len);
    return 0;
}
EOF
gcc -O0 -g -Wall -o cow cow.c
./cow
```

**观察点**：fork 刚完成时子进程 RSS 不会翻倍，因为页表先指向同一批只读页；子进程逐页写之后 RSS 才逐步上涨；父进程 RSS 基本不变。若把子进程的循环改成只写第一个字节，只有一页被复制，RSS 涨幅应接近一页。具体 KB 数与内核的 THP 设置有关，**待现场验证**。

```bash
# 6) 可选：TLB 与缺页的硬件计数（多数容器无权限，失败属正常）
perf stat -e dTLB-loads,dTLB-load-misses,page-faults ./demand 2>&1 | tail -5
# 若提示 Permission denied / No such event，跳过本步，不影响前五步结论
```

实验要求：记录每步的实际命令与关键字段（地址区间、resident 页数、RSS、`usable`、文件内容），与讲义预期不同的地方写进课堂记录；`perf` 一步做不成就标「待现场验证」，不要伪造数字。

## 测验

1. 一个 48 位虚拟地址为什么拆成 `9+9+9+9+12`？每一级各查什么？
答案：低 12 位是页内偏移（4 KiB 页），剩下 36 位按每级 9 位分成四段，因为每张页表一页 4 KiB、每项 8 字节，正好 512 项；四级依次是 PML4、PDPT、PD、PT，每一级用对应 9 位作为索引取出下一级页表的物理基址，最后一级的 PTE 给出物理页号。

2. minor fault 与 major fault 的区别是什么？`minflt`、`majflt` 分别统计什么？
答案：minor fault 指页已在物理内存里，只是 PTE 还没建立（首次访问匿名页、写时复制），内核补一条 PTE 即可返回；major fault 指页不在内存，需要从文件或交换区读入。`minflt` 统计前者次数，`majflt` 统计后者次数。

3. `MAP_PRIVATE` 与 `MAP_SHARED` 写同一文件映射，结果有什么不同？
答案：`MAP_PRIVATE` 的写触发写时复制，改动只在本进程可见、不落盘；`MAP_SHARED` 的写直接改页缓存，`msync` 或回写时落盘，其他映射同一文件的进程也能看到。两者读都走页缓存。

4. `malloc(1 MiB)` 与 `malloc(64 KiB)` 在 `/proc/self/maps` 里通常有什么不同？为什么？
答案：64 KiB 低于默认 `M_MMAP_THRESHOLD`（128 KiB），从 `brk` 维护的堆里切，表现为 `[heap]` 变大；1 MiB 超过阈值，走 `mmap` 得到一段独立的匿名 `rw-p` 映射，`free` 时可能直接 `munmap` 归还。阈值会动态调整，具体位置以现场为准。

5. `free` 之后 RSS 为什么常常不下降？什么情况下会下降？
答案：`free` 只把块放回 tcache/fastbin 等空闲链表并尝试与相邻空闲块合并，物理页仍属于该进程；只有 `mmap` 来源的大块在 `free` 时被 `munmap`，或堆顶大量空闲触发 `brk` 收缩（`M_TRIM_THRESHOLD`），RSS 才明显下降。`madvise(MADV_DONTNEED)` 也能主动还页。

## 评分表

| 项 | 权重 | 评分点 |
|---|---|---|
| 随堂实验 | 30% | 能跑出三个地址、`mincore` 前后驻留页数、64 KiB 与 1 MiB 的映射差异，并解释每个数字 |
| 作业 | 40% | 三题：① 画出自己进程的 VMA 布局并标注栈/堆/映射段；② 用 `mincore` 证明「映射未触碰不驻留」；③ 解释一次 COW 前后的 RSS 变化 |
| 课堂参与 | 30% | 能复述四级页表翻译与缺页三类，说明 TLB 为什么必要、`MAP_PRIVATE` 与 `MAP_SHARED` 的区别 |
