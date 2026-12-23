---
title: "💻 CSC3150 Final Revision: C-Programming"
date: 2026-12-08T19:00:34+08:00
draft: false
summary: "CUHKSZ CSE 大三必修课 CSC3150 期末上机考试（全手写代码题）全面回顾……轰轰烈烈的期末大复习又开始了"
categories: 
- SDS
tags: 
- CSC3150
featured_image: "/images/3150f.webp"
---



# 前言

为应对学生使用 AI 完成作业，2026 Fall 是 CSC3150 这门课第一年开始采取期末上机考，两个小时的纯写代码考试，无任何概念题，共四题，每题 25 分，代码量 200～300 行。形式和作业一致并包含所有四次作业的内容（锁、信号量、Buffer、读写者问题、管程、scheduling、PTE、内存管理、inode、linking），完全就是作业改变函数和变量名的翻版，因此不建议复习课件（如果您很功利，其实完全不学也没影响），但是对于作业越熟悉越好（这里的解读空间很大，但笔者绝不建议您作弊或违反校规）。在 Ubuntu 虚拟机上编写和编译测试（允许考生无限次测试），并在考试结束时打包提交到 Blackboard 系统中。

```c
void 期末生活(struct 计算机学生 *我) {
  pthread_mutex_lock(&我->期末复习);
  while (time != 考试日) {
    while(!我->CSC 3150 超绝全手写代码考试复习完成) {
      for(time = 0, time < 1000000, i++) {}
        我->刷题但发现做不出();
        我->看答案然后迷之恍然大悟();
      }
    我->MAT3007_整数优化复习();
    我->MAT3007_非线性优化复习();
    我->MAT3007_线性优化尤其是"简单形表简单在哪里"复习();
    我->CSC4140_图形学期末项目(Struct Agent *Claude, *Gemini, *Codex); 
    我->CSC4120_算法复习();
  }
  pthread_mutex_unlock(&我->期末复习);
}
```

---

</br>

</br>

# CSC3150 期末代码复习

## HW1: Producer-Consumer Circular Buffer

食物托盘由厨师生产，放入固定容量的循环队列；队列满时，厨师必须等待。多个厨师和消费者可能同时操作队列。已知结构：

```c
typedef struct {
    int tray_id;
    char *food_name;
    int prepared_by;
} food_tray_t;

typedef struct {
    food_tray_t **buf;
    int cap;
    int head, tail;
    int count;

    sem_t empty;
    sem_t full;
    pthread_mutex_t m;
} bb_t;
```

(一）、假设初始化已经完成，补全 `void bb_put(bb_t *q, food_tray_t *tray) {}`，producer 的大致逻辑是“等待 empty → 加锁 → 修改队列 (以及更新 tail、count) → 解锁 → 通知 full”：

```c
void bb_put(bb_t *q, food_tray_t *tray) {
    sem_wait(&q->empty);
    pthread_mutex_lock(&q->m);
  
    q->buf[q->tail] = tray;
    q->tail = (q->tail + 1) % q->cap;
    q->count++;

    pthread_mutex_unlock(&q->m);
    sem_post(&q->full);
}
```

⚠️ 注意：1、**指针访问成员变量不能用 C++ 的 "`.`" 而要用 "`->`"**；2、⚠️ **调用时所有成员变量必须声明其对应实例 (q)，否则没有作用域就无意义**；3、producer 从尾放 consumer 从头取；4、循环数组更新 `TailorHead = (TailorHead + 1) % sizeof(buffer)`。

</br>

(二)、类似的，`bb_take`：

```c
food_tray_t *bb_take(bb_t *q) {
  sem_wait(&q->full);
  pthread_mutex_lock(&q->m);
  
  food_tray_t* food = q->buf[q->head];
  q->head = (q->head + 1) % q->cap;
  q->count--;
  
  pthread_mutex_unlock(&q->m);
  sem_post(&q->empty);
  return food
}
```

</br>

(三)、安全查询缓冲区当前的元素数量 `bb_count()` 需要做“检查空指针 → 加锁 → 保存 count → 解锁 → 返回保存值”：

```c
int bb_count(bb_t *q) {
  if(q == NULL) return -1;
  pthread_mutex_lock(&q->m);
  int c = q->count;
  pthread_mutex_unlock(&q->m);
  return c;
}
```

</br>

(四)、初始化 (成功返回 0，失败返回 -1)：

```c
int bb_init(bb_t *q, int capacity) {
    if (q == NULL || capacity <= 0) return -1;
    // 分配 buffer，即托盘指针数组的空间
    q->buf = calloc(capacity, sizeof(food_tray_t *));
    if (q->buf == NULL) return -1;
    q->cap = capacity;
    q->head = q->tail = q->count = 0;
    
    if (sem_init(&q->empty, 0, capacity) != 0) {
        free(q->buf);
        return -1;
    }
    if (sem_init(&q->full, 0, 0) != 0) {
        sem_destroy(&q->empty);
        free(q->buf);
        return -1;
    }
    if (pthread_mutex_init(&q->m, NULL) != 0) {
        sem_destroy(&q->full);
        sem_destroy(&q->empty);
        free(q->buf);
        return -1;
    }
    return 0;
}
```

- calloc(元素个数, 每个元素的字节数即该数据类型大小) 表示“分配一块内存存放 `capacity` 个托盘指针的空间，把起始地址设为  `q->buf`，并把其中所有字节初始化为 0”。`sizeof()`能直接接收类型，在这里是“托盘指针”。

- 初始化到哪一步失败，就清理此前已经成功创建的资源。

</br>

(五)、销毁类似于上述初始化失败时的清理资源：

```c
void bb_destroy(bb_t *q) {
  pthread_mutex_destroy(&q->m);
  sem_destry(&q->empty);
  sem_destry(&q->full);
  free(q->buf);
}
```

---

</br>

</br>

## HW1: Reader Priority Lock

已知结构：

```c
typedef struct {
    pthread_mutex_t m;
    sem_t wlock;    // 供写者BLOCK等待
    int readers;    // 正在读的读者数
    int r_waiting;  // 等待读者数
    int w_waiting;  // 等待写者数
    bool w_active;  // 是否有写者正在写
    bool writer_wake_pending;  // 唤醒写者是否已生效
    pthread_cond_t ok_to_read; // 供读者BLOCK等待
} rwlock_t;
```

(一)、补全 `rw_rlock` 获取读锁。**核心规则：读者只被正在写的写者阻挡，不被等待中的写者阻挡**。

```c
void rw_rlock(rwlock_t *rw) {
  pthread_mutex_lock(&rw->m);
  rw->r_waiting ++;
  while (rw->w_active) pthread_cond_wait(&rw->ok_to_read, &rw->m);
  rw->r_waiting --;
  rw->readers ++;
  pthread_mutex_unlock(&rw->m);
}
```

⚠️ `pthread_cond_wait(&条件变量, &锁)`：

1. **原子地释放锁并进入等待**，让其他线程有机会修改共享状态；
2. 等待其他线程通知 `ok_to_read`，期间不反复检查条件；
3. 被唤醒后，**重新取得锁，然后才返回**。

</br>

(二)、`rw_runlock()` 释放读锁：

```c
void rw_runlock(rwlock_t *rw) {
  pthread_mutex_lock(&rw->m);
  rw->readers --;
  if (rw->reader == 0 && rw->w_waiting > 0) {
    sem_post(&rw->wlock);}  // 无读者时通知写者
  pthread_mutex_unlock(&rw->m);
}
```

“写者等” `wait_sem(&rw->wlock)` 或 “读者等” `pthread_cond_wait(&rw->ok_to_read, &rw->m)`：等态某条件并释放某锁

“唤醒一个写者” `sem_post(&rw->wlock)` 或 `pthread_cond_signal()`：通知等待某条件的线程

`sem_broadcast()` 或 “唤醒所有读者” `pthread_cond_broadcast()`：通知所有等待某条件的线程

</br>

(三)、`rw_wlock()` 写者获取锁：

```c
void rw_wlock(rwlock_t *rw) {
    pthread_mutex_lock(&rw->m);
    rw->w_waiting++;
    /* 如果当前不允许写入，则等待 */
    while (rw->readers || rw->w_active || rw->r_waiting) {
        pthread_mutex_unlock(&rw->m);
        wait_sem(&rw->wlock);  // 放锁+等待
        pthread_mutex_lock(&rw->m);
        rw->writer_wake_pending = false;  // 已消费了本次唤醒通知
    }
    rw->w_waiting--;
    /* 标记当前已有写者正在写入 */
    rw->w_active = 1;
    pthread_mutex_unlock(&rw->m);
}
```

</br>

(四)、`rw_wunlock()` 写者释放锁：

```c
void rw_wunlock(rwlock_t *rw) {
    pthread_mutex_lock(&rw->m);
    rw->w_active = 0;
    /* 如果有读者正在等待，唤醒所有等待读者 */
    if (rw->r_waiting) pthread_cond_broadcast(&rw->ok_to_read);
    /* 否则如果有写者正在等待，唤醒一个 */
    else if (rw->w_waiting) {
        if (!rw->writer_wake_pending) {  // 若未发通知
            rw->writer_wake_pending = 1;
            sem_post(&rw->wlock);
        }
    }
    pthread_mutex_unlock(&rw->m);
}
```

| 函数           | 等待条件 / 唤醒条件                  | 核心操作       |
| -------------- | ------------------------------------ | -------------- |
| `rw_rlock()`   | 有活跃写者时等待                     | `readers++`    |
| `rw_runlock()` | 最后一个读者离开时通知等待写者       | `readers--`    |
| `rw_wlock()`   | 有活跃读者、活跃写者或等待读者时等待 | `w_active = 1` |
| `rw_wunlock()` | 优先唤醒全部读者，否则通知一个写者   | `w_active = 0` |

</br>

(五)、

```c
pthread_mutex_init(pthread_mutex_t *mutex, const pthread_mutexattr_t *attr);
// 初始化互斥锁。第二个参数传入NULL，表示使用默认属性
pthread_cond_init(pthread_cond_t *cond, const pthread_condattr_t *attr);
// 初始化条件变量。第二个参数同样传入NULL
sem_init(sem_t *sem, int pshared, unsigned int value);
// 初始化信号量。pshared=0表示同一进程内的线程共享
```

```c
int rw_init(rwlock_t *rw) {
    if (!rw) return -1;
    if (pthread_mutex_init(&rw->m, NULL) != 0) return -1;
    if (pthread_cond_init(&rw->ok_to_read, NULL) != 0) {
        pthread_mutex_destroy(&rw->m);
        return -1;
    }
    if (sem_init(&rw->wlock, 0, 0) != 0) {
        pthread_mutex_destroy(&rw->m);
        pthread_cond_destroy(&rw->ok_to_read);
        return -1;
    }
    rw->readers = 0;
    rw->r_waiting = 0;
    rw->w_waiting = 0;
    rw->w_active = false;
    rw->writer_wake_pending = false;
    return 0;
}
```

销毁：

```c
void rw_destroy(rwlock_t *rw) {
    sem_destroy(&rw->wlock);
    pthread_cond_destroy(&rw->ok_to_read);
    pthread_mutex_destroy(&rw->m);
}
```

---

</br>

</br>

## HW1: Monitor

读者优先可能引发写者饥饿。

规则 1：读写互斥

- 多个读者可以同时读取；
- 同一时间只能有一个写者；
- 读者和写者不能同时执行。

规则 2：限制连续写者数量 `#define RWM_WRITER_BATCH 2`

当有读者等待时，最多允许连续两个写者进入，随后必须让等待读者执行。

规则 3：读者按批次放行

假设当前有 3 个读者等待，当进入读者阶段时，这 3 个读者构成一个批次；

如果还有写者等待，之后新来的读者不能随意加入当前批次，否则可能导致写者饥饿。

```c
#define RWM_WRITER_BATCH 2
RWM_PHASE_WRITER   // 写者阶段
RWM_PHASE_READER   // 读者阶段
typedef struct {
    pthread_mutex_t m;
    pthread_cond_t ok_to_read;
    pthread_cond_t ok_to_write;
    int AR;
    int WR;
    int AW;  // 0 or 1
    int WW;
    int writer_batch_count;      // 连续写者计数
    int phase;
    unsigned long reader_ticket; // 读者票号
    unsigned long reader_cutoff; // 截止号码(不包含)
    int reader_batch_remaining;  // 当前批次剩余读者数量
} rwlock_monitor_t;
```

(一)、`rwm_init()` 初始化

```c
int rwm_init(rwlock_monitor_t *rw) {
    if (!rw) return -1;
    /* 1. 初始化互斥锁，失败返回 -1 */
    if (pthread_mutex_init(&rw->m, NULL) != 0) return -1;
    /* 2. 初始化读者条件变量 */
    if (pthread_cond_init(&rw->ok_to_read, NULL) != 0) {
        pthread_mutex_destroy(&rw->m);
        return -1;
    }
    /* 3. 初始化写者条件变量 */
    if (pthread_cond_init(&rw->ok_to_write, NULL) != 0) {
        pthread_mutex_destroy(&rw->m);
        pthread_cond_destroy(&rw->ok_to_read);
        return -1;
    }
    rw->AR = rw->WR = rw->AW = rw->WW = 0;
    rw->writer_batch_count = 0;
    /* 初始设置为写者阶段 */
    rw->phase = RWM_PHASE_WRITER;
    rw->reader_ticket = 0;
    rw->reader_cutoff = 0;
    rw->reader_batch_remaining = 0;
    return 0;
}
```

简单的，销毁 Monitor：

```c
void rwm_destroy(rwlock_monitor_t *rw) {
    pthread_cond_destroy(&rw->ok_to_write);
    pthread_cond_destroy(&rw->ok_to_read);
    pthread_mutex_destroy(&rw->m);
}
```

</br>

(二)、`reader_phase()` 切换至读者阶段。

```c
static void reader_phase(rwlock_monitor_t *rw) {
    rw->phase = RWM_PHASE_READER;
    rw->reader_cutoff = rw->reader_ticket;   // 将当前分配的票号作为截断
    rw->reader_batch_remaining = rw->WR;     // 记录当前批次尚未进入的读者数量
    rw->writer_batch_count = 0;              // 重置连续写者计数
    pthread_cond_broadcast(&rw->ok_to_read); // 唤醒所有等待读者
}
```

</br>

(三)、`rwm_rlock()` 读者获取锁。读者等待：正在写入的写者、有写者等待且当前处于写者阶段、有写者等待且当前读者不属于已放行的批次。

```c
void rwm_rlock(rwlock_monitor_t *rw) {
    pthread_mutex_lock(&rw->m);
    unsigned long ticket = rw->reader_ticket++;  // 先赋值后自增，获得当前票号
    rw->WR++;
    while(rw->AW || (rw->WW && rw->phase == RWM_PHASE_WRITER) || (rw->WW && ticket >= rw->reader_cutoff)) pthread_cond_wait(&rw->ok_to_read, &rw->m);
    rw->WR--;
    rw->AR++;
    if (rw->phase == RWM_PHASE_READER && ticket < rw->reader_cutoff) {
        rw->reader_batch_remaining--;
    }   // 如果当前处于读者阶段且该读者属于本批次，本批次尚未进入的读者数量减一
    pthread_mutex_unlock(&rw->m);
}
```

`rwm_runlock()` 读者释放锁：reader_batch_remaining 和 AR 都为 0 后本批读取完毕，切换到写者阶段，重置计数器并唤醒一个写者 (若没有，再开一个读者批次)。

```c
void rwm_runlock(rwlock_monitor_t *rw) {
    pthread_mutex_lock(&rw->m);
    rw->AR--;
    // 若没有活跃读者且本批次所有读者都已经进入过
    if (!rw->AR && rw->reader_batch_remaining == 0) {
        rw->phase = RWM_PHASE_WRITER;
        rw->writer_batch_count = 0;
        // 如果有等待写者，唤醒一个写者
        if (rw->WW) pthread_cond_signal(&rw->ok_to_write);
        // 否则，如果有等待读者，开启新的读者批次
        else if (rw->WR) {
            reader_phase(rw);
        }
    }
    pthread_mutex_unlock(&rw->m);
}
```

</br>

(四)、`rwm_wlock()` 写者获取锁。 写着等待：正在写入的写者、有读者正在读取、当前读者批次还有尚未进入的读者。

```c
void rwm_wlock(rwlock_monitor_t *rw) {
    pthread_mutex_lock(&rw->m);
    rw->WW++;
    while (rw->AW || rw->AR || (rw->phase == RWM_PHASE_READER && rw->reader_batch_remaining)) pthread_cond_wait(&rw->ok_to_write, &rw->m);
    rw->WW--;
    rw->AW = 1;
    rw->phase = RWM_PHASE_WRITER;
    // 如果存在等待读者，增加连续写者计数，否则清零
    if (rw->WR) {
        rw->writer_batch_count++;
    } else rw->writer_batch_count = 0;
    pthread_mutex_unlock(&rw->m);
}
```

`rwm_wunlock()` 写者释放锁：当一个写者完成写入后，在有等待读者的前提下，若连续写者数达到上限或没有 WW 则切换到读者阶段，反之唤醒一个写者（没有任何线程等待则回到默认）

```c
void rwm_wunlock(rwlock_monitor_t *rw) {
    pthread_mutex_lock(&rw->m);
    rw->AW = 0;
    if (rw->WR && (rw->writer_batch_count == RWM_WRITER_BATCH || !rw->WW)) {
        reader_phase(rw);
    }
    else if (rw->WW) pthread_cond_signal(&rw->ok_to_write);
    else { // 否则，恢复默认状态
        rw->phase = RWM_PHASE_WRITER;
        rw->writer_batch_count = 0;
    }
    pthread_mutex_unlock(&rw->m);
}
```

---

</br>

</br>

## HW2: MLFQ

调度器给你一个任务数组。请按以下原题规则返回应运行任务的**数组下标**：

1. 只考虑 `runnable != 0` 的任务。
2. Q0（`level == 0`）优先于 Q1（`level == 1`）。
3. 同一级中，选择 `order` 最小的任务。
4. 没有可运行任务，返回 `-1`。
5. 不修改数组内容。

```c
struct sched_entry {
    int runnable;  // 是否ready
    int level;  // MLFQ的层级
    unsigned long long order;  // 同级内ready_queue的入队顺序号，越小表示越早入队
};
int policy_pick(const struct sched_entry *entry, int n)
{
    int best = -1;  // best保存"目前遇到的最佳候选下标"，初始-1表示还没找到候选
    for (int i = 0; i < n; i++) { /* 以下填空 */
        if(!entry[i].runnable) continue;
        if(best<0 || entry[i].level < entry[best].level || (entry[i].level == entry[best].level && entry[i].order < entry[best].order)) best = i;
    } /* 以上填空 */
    return best;
}
```

- 第一个 if 跳过不能运行的任务；第二个 if 先找到第一个可运行任务，除此之外选择更高优先级队列，同一级时选择早入队的。

</br>

MLFQ 两层采用 Round Robin，规则为：

- 每调用一次，给当前任务计 **1 tick**。
- Q0 累计到 **2 ticks**：降到 Q1，`used` 清零，返回 `1`。
- Q1 累计到 **4 ticks**：仍在 Q1，`used` 清零，返回 `1`。
- 未用完预算：返回 `0`。
- 返回 `1` 表示请求调度框架将任务轮转到队尾。

```c
#define P2_HIGH 2
#define P2_LOW  4
struct sched_state {
    int level;  // 0 表示 Q0，1 表示 Q1
    int used;   // 已累计使用的 CPU ticks
};
int policy_tick(struct sched_state *s) { /* 以下填空 */
    s->used ++;
    if(s->level == 0) {
        if(s->used == P2_HIGH) {
            s->used = 0;
            s->level ++;
            return 1;
        } else return 0;
    } else if(s->level == 1) {
        if(s->used == P2_LOW) {
            s->used = 0;
          return 1;
        } else return 0;
    }
} /* 以上填空 */
```

</br>

实现 `policy_wake()`：任务在睡眠期间不消耗 CPU 预算，要求**唤醒时保留原来的层级 `level` 和已用预算 `used`**。

```c
void policy_wake(struct sched_state *s)
{ /* 以下填空 */
    (void)s;
} /* 以上填空 */
```

**不修改任何字段，也不调用任何唤醒操作**，只是告诉编译器：“参数 s 是有意不使用的”。

</br>

实现 `policy_boost_due()`：MLFQ 要定期把进程提升回 Q0，防止低优先级进程长期得不到运行机会，规则：

- 在经过 **50、100、150、200……ticks** 时，返回 `1`。
- 其他时刻返回 `0`。
- **tick 0 不触发提升。**

```c
#define P2_BOOST 50
int policy_boost_due(unsigned int elapsed)
{ /* 以下填空 */
    if(elapsed > 0 && elapsed % P2_BOOST == 0) {
        return 1;} else return 0;
} /* 以上填空 */
```

---

</br>

</br>

## HW3: PTE mprotect

`mprotect` 用来允许用户程序修改某段用户内存的访问权限，例如：

```c
mprotect(addr, len, PROT_READ);
```

表示把这段内存设为只读，权限常量已经定义：

```c
#define PROT_NONE  0x0
#define PROT_READ  0x1
#define PROT_WRITE 0x2
#define PROT_EXEC  0x4
```

它们是位标志，可以用 `|` 组合：

```c
PROT_READ | PROT_WRITE   // 可读、可写
```

(一)、**拒绝非法参数**，参数已经由框架取出。要求检查：

1. `addr` 必须按页对齐。
2. `len` 必须大于 0。
3. `prot` 不能包含已定义权限之外的位。
4. 不能同时请求写入和执行，即 **W^X**。
5. 字节范围不能超过 `p->sz`，并注意整数溢出。

```c
uint64 sys_mprotect(void) {
    uint64 addr, len;
    int prot;
    struct proc *p = myproc(); // 找到正在CPU运行的进程，将其struct proc地址保存到指针p
    argaddr(0, &addr);   // 用户传的第一个参数
    argaddr(1, &len);
    argint(2, &prot);
    /* 以下填空 */
    if(addr % PGSIZE == 0 && len > 0 && (prot & ~(PROT_WRITE | PROT_READ | PROT_EXEC) == 0) && (!(prot & PROT_WRITE) && (prot & PROT_EXEC)) && addr < p->sz && len <= p->sz - addr) {
        /* (二)：验证全部页面，再修改权限 */
    } 
    return -1;  // 参数不合法时返回 -1
}
```

</br>

(二)、**验证范围内所有页面**，假设前面的参数检查已经通过：

先理解 `pte_t *pte = walk(p->pagetable, va, 0)`：

- `p->pagetable`：当前进程的页表。
- `va`：要查找的虚拟地址。
- 最后的 `0`：**只查找，不创建缺失的页表页**。
- 返回值 `pte`：页表项的地址；找不到时返回空指针。`*pte`：实际的页表项内容，可以检查其中的标志位。

要求每页**同时具有**：

```c
PTE_V  // 有效映射
PTE_U  // 用户可访问
```

**本轮只验证，不修改任何 PTE**。否则前几页改完后才发现后面的页不合法，就违反了“失败时全部不变”的要求：

```c
#define PTE_V (1L << 0)  // 00000001：只有 valid 位为 1
#define PTE_U (1L << 4)  // 00010000：只有 user 位为 1
uint64 end = PGROUNDUP(addr + len);
for (uint64 va = addr; va < end; va += PGSIZE) {
    pte_t *pte = walk(p->pagetable, va, 0);
    /* TODO：找不到 PTE，返回 -1；PTE 没有同时设置 V 和 U，返回 -1 */
    if(!pte) return -1;
    if((*pte & (PTE_V | PTE_U)) != (PTE_V | PTE_U)) return -1;
}
/* (三)：所有页面检查通过，接下来修改权限。 */
```

</br>

(三)、**把 `prot` 转换成页表权限位**：前面已完成参数检查和所有页面的验证。现在不修改 PTE，只计算待设置的权限

- 请求读权限，设置 `PTE_R`。
- 请求写权限，**同时设置 `PTE_R` 和 `PTE_W`**，因为 RISC-V 不允许 W=1、R=0。
- 请求执行权限，设置 `PTE_X`。
- `PROT_NONE` 得到 `permissions == 0`。
- W+X 的非法请求已在前面的参数检查中被拒绝。

```c
int permissions = 0;
if (/* prot 包含读权限 */)
if (/* prot 包含写权限 */)
if (/* prot 包含执行权限 */)
```

补全为：

```c
/* 用户传入的权限参数 */
#define PROT_NONE  0x0
#define PROT_READ  0x1  // 001
#define PROT_WRITE 0x2  // 010
#define PROT_EXEC  0x4  // 100
/* 页表项中的权限位 */
#define PTE_R (1L << 1) // 00000010
#define PTE_W (1L << 2) // 00000100
#define PTE_X (1L << 3) // 00001000
int permissions = 0;
if (prot & PROT_READ) permissions = permissions | PTE_R;
if (prot & PROT_WRITE) permissions = permissions | (PTE_R | PTE_W);
if (prot & PROT_EXEC) permissions = permissions | PTE_X;
```

</br>

(四)、**修改 PTE 权限，并刷新 TLB**：原 PTE → 清除原来的 R/W/X → 加入新的 permissions。不能一次操作完成，因为新的 permissions (RWX 三位) 可能存在 0：与操作无法写入 1，或操作无法写入 0。

```c
/* 衔接上面三个部分 */
for (uint64 va = addr; va < end; va += PGSIZE) {
    pte_t *pte = walk(p->pagetable, va, 0);
    /* TODO：只替换 R、W、X，保留其他所有位 */
    *pte = *pte & ~(PTE_R | PTE_W | PTE_X);
    *pte = *pte | permissions;
}
sfence_vma();  /* TODO：刷新 TLB */
return 0;  /* TODO：返回成功 */
```

---

</br>

</br>

## HW3: Stack

(一)、当前用户栈只有一页，紧邻它下方的页是 guard page，已映射但没有用户访问权限，先实现 **store fault**。

```c
typedef unsigned long uint64;
#define PGSIZE 4096
/* 将地址向下取整到所在页面的起始地址 */
#define PGROUNDDOWN(a) ((a) & ~(PGSIZE - 1))
/* 读取当前栈指针 sp，返回其地址值；框架已经提供 */
uint64 r_sp(void);
```

`(a) & ~(PGSIZE - 1)` 使用掩码把后12位写零，结果等价于 `a - (a % PGSIZE)` 或 `(a / PGSIZE) * PGSIZE` (抛弃余数，保留可整除部分)。

```c
#include "kernel/types.h"
#include "kernel/riscv.h"
#include "user/user.h"
int main(void) {
    uint64 sp = r_sp();
    /* 1. 找到 sp 所在页面的起始地址 */
    uint64 stack_bottom = PGROUNDDOWN(sp);
    /* 2. 找到紧邻下方 guard page 的起始地址 */
    volatile char *guard = (volatile char *)(stack_bottom - PGSIZE);
    /* 3. 向 guard page 写入一个字节 */
    *guard = 42
    printf("ERROR: guard write succeeded\n");
    exit(1);
}
```

- volatile 声明该变量即使后续不被使用，编译器也不能优化掉它。
- ⚠️ 注意栈向低地址扩张，"下方页"/"后方页" 应**减去 PGSIZE**，所有比较符/加减法都反过来：**大就是小，前就是加，地址向下取整就是向栈上方取整**。

如果改成非法读取也类似：

```c
    volatile char *guard = (volatile char *)(stack_bottom - PGSIZE);
    char value = *guard;
    (void)value;
```

</br>

(二)、**自动增长栈**：先写从页表中找出当前栈底。

- 栈向低地址增长。
- 初始只映射最顶端一页。
- 只能增长紧邻栈底的下一页，不能跳着增长。

```c
#define PGSIZE 4096
/* 这两个地址由框架提供 */
#define STACK_TOP   /* 栈窗口顶部，不包含这个地址 */
#define STACK_LIMIT /* 栈允许增长到的最低地址 */
int ismapped(pagetable_t pagetable, uint64 va);
/* 页面已经映射返回 1，否则返回 0；不会分配页面。 */
```

```c
uint64 bottom = STACK_TOP;  /* 以下填空 */
while (bottom > STACK_LIMIT && ismapped(pagetable, bottom-PGSIZE)) {
    bottom -= PGSIZE;
}
```

**判断这次 page fault 位置 va 是否允许让栈增长**，不允许增长时返回 `0`：

```c
/* 此时已确认page_fault va位于 [STACK_LIMIT, STACK_TOP) 内 */
if (bottom == STACK_TOP) return 0;  // 尚无栈页
if (bottom == STACK_LIMIT) return 0;  //已满
if (PGROUNDDOWN(va) != bottom - PGSIZE) return 0; // 必须在当前最下方页内
/* 检查通过，后续才分配物理页。 */
```

</br>

(三)、前面检查已保证故障合法、目标页尚未映射。现在，分配物理页 → 清零 → 建立映射 → 返回物理地址。

```c
#define PGSIZE 4096
#define PTE_R (1L << 1) // 可读
#define PTE_W (1L << 2) // 可写
#define PTE_U (1L << 4) // 用户可访问
void *kalloc(void); // 分配一页物理内存，返回内核可访问的地址；失败返回0
void memset(void *dst, int value, uint n); // 将dst开始的n个字节设置为value
int mappages(pagetable_t pt, uint64 va, uint64 size,
             uint64 pa, int perm);
/* 把虚拟地址 va 开始的 size 字节映射到物理地址 pa。
 * 成功返回 0，失败返回 -1；它会自动加入 PTE_V。
 */
void kfree(void *pa); // 释放之前通过 kalloc 分配的物理页
```

在 xv6 的这个上下文中，`kalloc()` 返回的地址也可以转换为物理地址传给 `mappages()`。请补全：

- 清零可防止新栈页暴露上一个使用者留下的数据，也满足原题要求。
- 栈需要 R、W、U，不需要 X。
- `kalloc()` 成功但 `mappages()` 失败时，必须 `kfree()`，否则会泄漏物理页。
- 返回 `mem` 是这个函数的接口约定，不是返回给用户的虚拟地址。

```c
// pagetable 已知，va 已向下取整到页起始地址
uint64 mem;
/* 1. 分配一页 */
mem = (uint64)kalloc();
/* 2. 分配失败，返回 0 */
if (!mem)
    return 0;
/* 3. 将整页清零 */
memset((void *)mem, 0, PGSIZE);
/* 4. 映射成用户可读、可写，不可执行 */
if (mappages(pagetable, va, PGSIZE, mem, PTE_R | PTE_W | PTE_U) != 0) {
    /* 5. 映射失败，释放刚分配的页 */
    kfree((void *)mem);
    return 0;
}
/* 6. 成功返回物理地址 */
return mem;
```

⚠️ 注意 `mem` 是整型，但 `kalloc()` 返回指针所以要**强转换**，而 `memset()` 和 `kfree()` 接收指针又要再次转换回指针。其中 **`void *`** 表示指针内容数据类型不定，适合“只需要内存地址，不关心数据类型”的接口。

</br>

(四)、**把刚才的部分组合成完整的 `vmfault()`**。前面已完成栈增长，但这个函数还要保留原有的 **lazy heap 分配**功能。本次先补“判断地址属于哪里”的部分。已知：

```c
#define PGSIZE 4096
#define PGROUNDDOWN(a) ((a) & ~(PGSIZE - 1))
/* 框架已定义，均为地址常量 */
STACK_LIMIT  // 栈窗口最低地址
STACK_TOP    // 栈窗口顶部，不包含
MAXVA        // xv6 接受的虚拟地址上界，不包含
/* 已映射返回 1，否则返回 0；不分配内存 */
int ismapped(pagetable_t pagetable, uint64 va);
```

参数解释：

```c
pagetable  // 要处理的页表
psz        // 低地址程序映像与 heap 的末尾，不包含高地址栈
va         // 发生故障的虚拟地址，尚未向下取整
read       // 1 表示读故障，0 表示写故障
```

```c
uint64 vmfault(pagetable_t pagetable, uint64 psz,
        uint64 va, int read) {
    (void)read;
    if(va >= MAXVA) return 0;
    if (va >= STACK_LIMIT && va < STACK_TOP) { // 填空：属于栈窗口
        /* (二) */
        uint64 bottom = STACK_TOP;
        while (bottom > STACK_LIMIT &&
               ismapped(pagetable, bottom - PGSIZE)) {
            bottom -= PGSIZE;
        }
        if (bottom == STACK_TOP || bottom == STACK_LIMIT) return 0;
        if (PGROUNDDOWN(va) != bottom - PGSIZE) return 0;
    } else {  /* 以下填空 */
        // 不属于栈窗口时，只允许低地址 heap 范围:va 必须同时小于 psz 和 STACK_LIMIT。
        if(va >= psz || va >= STACK_LIMIT) return 0;
    } /* 以上填空 */
    va = PGROUNDDOWN(va); 
    // 以下填空:如果已经映射，返回 0，不能重新分配覆盖它
    if(ismapped(pagetable, va)) return 0;
    /* 后接(三)：分配 → 清零 → 映射 → 返回 mem */
}
```

</br>

(五)、**修改 `exec()` 的栈布局**：前四题完成了“缺页后增长页”。现在要修改**新程序刚启动时，栈放在哪里**。要求：

- 栈放在高地址窗口。
- 最初只映射最顶端一页。
- 构造初始栈时，`sp` 从 `STACK_TOP` 开始向下移动。
- `p->sz` 不再包含高地址栈，只记录低地址程序映像和 heap。

```c
#define PGSIZE 4096
#define PTE_W (1L << 2)  // 00000100：写权限位
STACK_TOP   // 栈窗口顶部，不包含这个地址
uint64 uvmalloc(pagetable_t pagetable, uint64 oldsz, uint64 newsz, int xperm);
```

uvmalloc 会为范围 **`[PGROUNDUP(oldsz), newsz)`** 分配并映射页面，自动加入 R、U 权限，再加入 `xperm`。本题只传 `PTE_W`，因此得到用户可读写、不可执行页；失败返回 `0`。

```c
/* ELF 程序已经加载到 pagetable。sz 已向上按页对齐，表示低地址程序映像的末尾 */
uint64 sp;
/* 1. 只分配栈窗口的最顶端一页 */
if (uvmalloc(pagetable, STACK_TOP - PGSIZE, STACK_TOP, PTE_W) == 0) goto bad;  // 已有失败清理路径
/* 2. 设置构造初始栈的起点 */
sp = STACK_TOP;
```

再次注意 `STACK_TOP` 是栈窗口的**上边界 (不包含)**，栈向下增长。

</br>

(六)、**防止 heap 增长进入栈窗口**：这次先补 **lazy 分配路径**，要求：

- heap 的末尾可以**刚好等于 `STACK_LIMIT`**。
- 不能超过 `STACK_LIMIT`。
- eager `sbrk` 和 lazy `sbrklazy` 都要检查。

**已知变量与常量：**

```c
uint64 addr;  // 增长前的 heap 末尾，即 p->sz
int n;        // 请求增加的字节数，本分支已保证 n >= 0
STACK_LIMIT   // 框架定义：栈窗口的最低地址
```

```c
/* sys_sbrk() 的 lazy 增长分支 */
if (addr + n < addr)
    return -1;
// 填空
if (addr + n > STACK_LIMIT) return -1; /* 超过栈窗口边界时拒绝 */
myproc()->sz += n;
return addr;  // 返回增长前的 heap 末尾
```

</br>

(七)、**限制 eager `sbrk` 的增长范围**：上一题的 lazy 分支只改变 `p->sz`。这一题的 eager 分支会**立即分配并映射内存**，所以必须在分配前检查边界。补全 `growproc()` 的正增长分支：

```c
sz = p->sz;
if (n > 0) {
    /* 1. 超过 STACK_LIMIT 时拒绝；允许刚好等于 */
    if (n > STACK_LIMIT - sz) return -1;
    /* 2. 立即分配新增内存 */
    uint64 newsz = uvmalloc(p->pagetable, sz, sz + n, PTE_W);
    /* 3. 分配失败 */
    if (!newsz) return -1;
    sz = newsz;
}
p->sz = sz;
return 0;
```

</br>

(八)、**让 `fetchaddr()` 能读取高地址栈中的参数**

`exec()` 的 `argv` 是一个指针数组。内核读取其中一个指针时，会调用 `int fetchaddr(uint64 addr, uint64 *ip);`，含义：

- `addr`：要读取的**用户虚拟地址**。
- `ip`：内核变量的地址，用来保存读出的值。
- 读取大小：`sizeof(uint64)`，即 **8 字节**。
- 成功返回 `0`，失败返回 `-1`。

```c
int copyin(pagetable_t pt, uint64 psz,
           char *dst, uint64 srcva, uint64 len);
// 将用户地址 srcva 的 len 个字节复制到内核 dst。成功返回 0，失败返回 -1。
```

重点是防止整数溢出：

```c
int fetchaddr(uint64 addr, uint64 *ip) {
    struct proc *p = myproc();
    /* 1. 如果 addr + 8 发生无符号整数溢出，拒绝 */
    if (addr + sizeof(uint64) < addr) return -1;
    /* 2. 从用户地址读取一个 uint64 */
    if (copyin(p->pagetable, p->sz,
               (char *)ip, addr, sizeof(*ip)) != 0)
        return -1;
    return 0;
}
```

</br>

(九)、**`exec()` 存入参数**，计算新的栈指针并检查下界。已知：

```c
uint64 sp;      // 当前栈指针，初始为 STACK_TOP
char *arg;      // 本次要压入的参数字符串
STACK_LIMIT     // 栈窗口最低地址，允许使用这个地址
uint strlen(const char *s); // 返回字符串长度，不包含结尾的 '\0'
```

1. 给字符串及末尾 `'\0'` 留出空间。
2. 将 `sp` **向下对齐到 16 字节边界**。
3. 如果新的 `sp` 低于 `STACK_LIMIT`，跳转到失败清理路径 `bad`。

```c
/* 1. 栈向下增长，为字符串和结尾 '\0' 腾出空间 */
sp -= strlen(arg) + 1;
/* 2. 向下对齐到 16 字节边界 */
sp -= sp % 16;
/* 3. 检查是否超出栈窗口 */
if (sp < STACK_LIMIT) goto bad;
/* 后续才准备所需页面并复制字符串。 */
```

类似的，**`exec()` 存入数组**：

```c
uint64 argc;            // 参数个数
uint64 ustack[MAXARG];  // 内核中的数组，保存各字符串的用户地址
// 已执行 ustack[argc] = 0; 初始化
```

```c
/* 1. 为 argc 个地址和最后一个结束标记预留空间 */
sp -= (argc + 1) * sizeof(uint64);
/* 2. 将 sp 向下对齐到 16 字节边界 */
sp -= sp % 16;
/* 3. 检查是否低于栈窗口下界 */
if (sp < STACK_LIMIT) goto bad;
/* 后续准备页面，再把 ustack 数组复制到用户栈。 */
```

- 结束标记 `0` 也占一个完整的 `uint64`，所以**数组元素个数+1**

</br>

(十)、**`exec()` 复制参数前，逐页准备栈空间**：已算出新的 `sp`，如果参数很多，`sp` 可能落在尚未映射的页面中，需要先从高向低逐页增长盖过 `sp`。

```c
#define PGSIZE 4096
#define PGROUNDDOWN(a) ((a) & ~(PGSIZE - 1))
STACK_TOP  // 栈窗口上边界，不包含这个地址
uint64 sp;             // 已计算、对齐，并确认 sp >= STACK_LIMIT
uint64 sz;             // 新程序低地址映像末尾
int ismapped(pagetable_t pt, uint64 va);
// 已映射返回 1，否则返回 0
uint64 vmfault(pagetable_t pt, uint64 psz, uint64 va, int read);
// 合法时分配并映射相邻栈页，成功返回非零，失败返回 0。read=0 表示此次需要写入
```

```c
for (uint64 page = STACK_TOP-PGSIZE; page >= PGROUNDDOWN(sp); page -= PGSIZE) {
    /* 页面不存在时才尝试增长；增长失败则清理退出。 */
    if (!ismapped(pagetable, page) && !vmfault(pagetable, sz, page, 0))goto bad;
}
```

⚠️ `STACK_TOP` 是最高页的**结束边界**，不是这页的起始地址；而 LIMIT 是最低页的起始，如果前者不 - PGSIZE 会多循环一轮。

</br>

(十一)、**`fork()` 复制已经增长的栈**：原来的 `uvmcopy()` 只复制 `[0, sz)`。现在栈位于高地址，**不包含在 `sz` 中**，所以需要另外复制栈窗口里的已映射页面。

```c
#define PGSIZE 4096
#define PTE_V (1L << 0)  // 00000001：有效位
/* 框架定义，且都已页对齐 */
STACK_LIMIT  // 栈窗口最低地址，包含
STACK_TOP    // 栈窗口最高地址，不包含
pagetable_t old;  // 父进程页表
pagetable_t new;  // 子进程页表
pte_t *walk(pagetable_t pt, uint64 va, int alloc); // 返回页表项地址；找不到返回 0；alloc=0 表示只查不建
```

```c
/* 低地址 [0, sz) 已经复制完毕。 */
for (uint64 va = STACK_TOP-PGSIZE; va <= STACK_LIMIT; va -= PGSIZE) {
    pte_t *pte = walk(old, va, 0);
    /* 找不到页表项，或有效位为 0，就跳过这一页。 */
    if (!pte || !(*pte & PTE_V)
        continue;
    /* 后续才分配子进程物理页、复制内容、建立映射。 */
}
```

</br>

(十二)、**`fork()` 为子进程复制一个已映射的栈页**。上述循环已经找到了父进程的有效页表项：

```c
pte_t *pte;        // 父进程页表项的地址
uint64 va;         // 这一页的虚拟起始地址
pagetable_t new;    // 子进程的新页表
```

已知：

```c
#define PGSIZE 4096
PTE2PA(*pte)   // 从页表项中提取物理页起始地址
PTE_FLAGS(*pte) // 提取页表项的标志位，保留原权限等信息
void *kalloc(void); // 分配一个物理页；成功返回地址，失败返回0
void *memmove(void *dst, const void *src, uint n); // 把src开始的n个字节复制到dst
int mappages(pagetable_t pt, uint64 va, uint64 size,
             uint64 pa, int perm); // 建立映射，成功返回0，失败返回-1
void kfree(void *pa);  // 释放之前分配的物理页
```

```c
/* (十一)已确认pte非空，并且PTE_V为1 */
char *mem = kalloc();
if (!mem) goto stackerr;  // 已有清理此前复制页面的路径
/* 2. 把父进程这一整页的内容复制到新页 */
memmove(mem, (void *)PTE2PA(*pte), PGSIZE);
/* 3. 子进程使用相同虚拟地址、不同物理页，并保留原标志 */
if (mappages(new, va, PGSIZE, (uint64)mem, PTE_FLAGS(*pte)) != 0) {
    /* 4. 释放本次尚未成功映射的新页 */
    kfree(mem);
    goto stackerr;
}
```

⚠️ 注意两处类型强转换，真实做题时必须检查头文件中传入变量的类型！

</br>

(十三)、**销毁进程地址空间时，释放高地址栈**：

```c
#define PGSIZE 4096
#define MAX_STACK_PAGES 16
/* 框架提供，二者均页对齐 */
STACK_TOP
STACK_LIMIT  // 等于 STACK_TOP - MAX_STACK_PAGES * PGSIZE
void uvmunmap(pagetable_t pt, uint64 va, uint64 npages, int do_free);
// 从虚拟地址 va 开始，解除 npages 个页面的映射。第三个参数是“页数”，不是字节数。do_free=1：同时释放对应的物理页。本项目中，遇到未映射页会跳过
void freewalk(pagetable_t pt); // 释放页表本身。调用前，数据页的映射必须已清除
```

```c
void uvmfree(pagetable_t pagetable, uint64 sz) {
    /* 低地址程序映像和 heap 的清理，已经提供 */
    if (sz > 0) uvmunmap(pagetable, 0, PGROUNDUP(sz) / PGSIZE, 1);
    /* 解除整个栈窗口的映射，并释放已分配的物理页 */
    uvmunmap(pagetable, STACK_LIMIT, MAX_STACK_PAGES, 1);
    freewalk(pagetable);  // 最后释放页表本身
}
```

</br>

(十四)、`copyout()` 缺页处理、权限检查和写入。假设用户程序执行：

```c
char buf[100];
read(fd, buf, 100);
```

内核读取文件后，需要将数据复制到用户提供的 `buf` 中，这个过程就需要 `copyout()`。现在出现一个问题，用户提供的地址可能属于尚未分配物理页的合法栈区域，此时内核需要尝试调用我们之前写的 `vmfault()`。

```c
#define PGSIZE 4096
#define PGROUNDDOWN(a) ((a) & ~(PGSIZE - 1))
uint64 walkaddr(pagetable_t pagetable, uint64 va); // 查找VA对应的物理页起始地址
pte_t *walk(pagetable_t pagetable, uint64 va, int alloc); // 查找虚拟地址对应PTE
uint64 vmfault(pagetable_t pagetable, uint64 psz, uint64 va, int read);
uint64 dstva; // 用户目标虚拟地址
uint64 va0;   // 目标虚拟页起始地址
uint64 pa0;   // 对应物理页起始地址
```

```c
va0 = PGROUNDDOWN(dstva);
if(va0 >= MAXVA) return -1;
pa0 = walkaddr(pagetable, va0);
if(pa0 == 0) { /* 以下填空 */
    /* 1. 尝试处理缺页，并保存返回的物理地址 */
    pa0 = vmfault(pagetable, psz, va0, 0);
    /* 2. 如果缺页处理失败，返回 -1 */
    if(!pa0) return -1;
} /* 以上填空 */
/* 后续检查写权限并复制数据 */
pte_t *pte; /* 以下填空 */
/* 1. 查找 va0 对应的页表项，不分配新页表 */
pte = walk(pagetable, va0, 0);
/* 2. 找不到页表项，或者页面没有写权限，返回 -1 */
if(!pte || (*pte & PTE_W) == 0) return -1;
/* 以上填空 */
/* 后续执行实际的数据复制 */
```

注意倒数第三行：**计算优先级，以及地址转内容后才可计算**。

```c
uint64 PGSIZE = 4096;
uint64 dstva = 4000;
uint64 len = 200;
uint64 n; // 本轮实际复制的字节数
char *src; // Kernel源数据指针
void *memmove(void *dst, const void *src, uint n); // 将src开始的n个字节复制到dst
```

此时需要复制200字节，但当前页面只剩下96B。由于两个连续的虚拟页对应的物理页不一定连续，所以必须分两次复制：

```c
/* 已完成地址转换、缺页处理、写权限检查 */
/* 1. 计算当前页面还剩多少字节可以写入 */
n = PGSIZE - (dstva - va0);
/* 2. 如果剩余待复制的数据更少，只复制剩余数据 */
if (n > len) n = len;
memmove((void *)(pa0 + dstva - va0), src, n);
/* 4. 更新剩余数据长度 */
len = len - n;
/* 5. 移动内核源数据指针 */
src = src + n;
/* 6. 将目标虚拟地址移动到下一页的起始地址 */
dstva = va0 + PGSIZE;
```

</br>

(十五)、`copyin()` 缺页处理与读权限检查：

```c
/* 已知 srcva 在 MAXVA 范围内 */
/* 1. 找到源地址所在虚拟页的起始地址 */
va0 = PGROUNDDOWN(srcva);
/* 2. 获取对应的物理页起始地址 */
pa0 = walkaddr(pagetable, va0);
/* 3. 如果地址转换失败，尝试处理缺页 */
if (!pa0) {
    pa0 = vmfault(pagetable, psz, va0, 1);  // 用户写
    if (!pa0) return -1;
}
/* 4. 获取页表项 */
pte = walk(pagetable, va0, 0);
/* 5. 页表项不存在或没有读权限，返回 -1 */
if (!pte || (*pte & PTE_R) == 0) return -1;
/* 后续执行实际的数据复制 */
```

</br>

(十六)、`copyinstr()` 字符串复制。假设用户执行 `open("hello.txt", O_RDONLY);`，内核需要将用户空间中的 `"hello.txt"` 复制到内核空间。但是内核事先不知道字符串长度，因此需要逐个字符读取，直到遇见 `'\0'`。

```c
uint64 srcva;  // 用户源虚拟地址
uint64 va0;    // 当前虚拟页起始地址
uint64 pa0;    // 当前物理页起始地址
uint64 max;    // 剩余允许复制的最大字节数
uint64 n;      // 当前页面本轮最多复制的字节数
char *dst;     // 内核目标地址
char *p;       // 当前读取的物理地址
int got_null = 0; // 是否已经找到字符串结束符
```

```c
/* 已完成地址转换、缺页处理和读权限检查 */
/* 1. 计算当前页剩余空间 */
n = PGSIZE - (srcva - va0);
/* 2. 不能超过剩余允许复制的最大长度 */
if (n > max) n = max;
/* 3. 计算实际物理地址，注意页内偏移 */
p = (char *)(pa0 + srcva - va0);
/* 4. 逐个字符复制 */
while (n > 0) { 
    if (!(*p)) { /* 如果遇到字符串结束符 */
        /* 将结束符也写入目标地址 */
        *dst = *p;
        /* 标记已找到结束符 */
        got_null = 1;
        break;
    } else {
        /* 复制当前字符 */
    *dst = *p;
    }
    /* 5. 更新剩余长度和两个指针 */
    dst++;
    p++;
    n--;
    max--;
}
/* 6. 准备访问下一页 */
srcva = va0 + PGSIZE;
```

注意：1、需要同时减少 `n` 和 `max`。如果没有 `max--`，进入下一页时仍然允许复制 10 个字节，最终可能复制 16 个字节，超过规定上限。2、最后一行不能写作 srcva + PGSIZE 否则很可能不是下一页顶部 (有偏移)。

</br>

(十七)、`uvmcopy()` 失败时的资源回收。调用 `fork()` 时，需要将父进程的内存复制给子进程。我们之前实现的复制顺序是：

1. 复制低地址程序映像和 heap。
2. 复制高地址 stack。
3. 全部成功后返回 `0`。

但如果复制到一半，`kalloc()` 失败，必须释放子进程已经分配的物理页，否则就会发生 Memory Leak。

```c
#define STACK_LIMIT (STACK_TOP - MAX_STACK_PAGES * PGSIZE)
pagetable_t old; // 父进程页表
pagetable_t new; // 子进程页表
uint64 sz;       // 低地址程序和 heap 的末尾
uint64 i;        // 低地址复制循环的当前虚拟地址
void uvmunmap(pagetable_t pagetable, uint64 va, uint64 npages, int do_free);
```

本项目中的 `uvmunmap()` 会跳过尚未映射的页面，所以可以直接传入整个栈窗口。

```c
int uvmcopy(pagetable_t old, pagetable_t new, uint64 sz) {
    uint64 i;
    /* 第一阶段：复制低地址程序和 heap */
    for (i = 0; i < sz; i += PGSIZE) {
        /* 已提供页面复制逻辑 */
        /* 如果分配或映射失败 */
        goto err;
    }
    /* 第二阶段：复制高地址栈 */
    for (uint64 va = STACK_LIMIT; va < STACK_TOP; va += PGSIZE) {
        /* 已提供栈页面复制逻辑 */
        /* 如果分配或映射失败 */
        goto stackerr;
    }
    return 0;
stackerr:  /* 以下填空 */
    /* 1. 解除子进程整个栈窗口的映射并释放对应的物理页 */
    uvmunmap(new, STACK_LIMIT, MAX_STACK_PAGES, 1);
err:
    /* 2. 释放子进程低地址范围 [0, i) 中已经成功复制的物理页 */
    uvmunmap(new, 0, i / PGSIZE, 1);
    /* 3. 返回失败 */
    return -1;
} /* 以上填空 */
```

---

</br>

</br>

## HW4: File System

(一)、Inode 寻址容量计算与磁盘-内存 inode 初始化

```c
#define BSIZE 1024  // 每个磁盘块占 1024 字节
typedef unsigned int uint; // 本环境中占 4 字节
```

| 类型            | Inode 指针数量 |
| --------------- | -------------- |
| Direct          | 10             |
| Singly Indirect | 1              |
| Doubly Indirect | 2              |
| 合计            | 13             |

已知常量含义：

| 常量           | 含义                                   |
| -------------- | -------------------------------------- |
| `BSIZE`        | 一个磁盘块的字节数                     |
| `NDIRECT`      | 直接指针数量                           |
| `NINDIRECT`    | 一个一级间接指针能寻址的数据块数量     |
| `DNINDIRECT`   | **一个**二级间接指针能寻址的数据块数量 |
| `MAXFILE`      | 一个文件最多能够拥有的数据块数量       |
| `sizeof(uint)` | 一个磁盘块编号占用的字节数             |

```c
#define BSIZE 1024
/* 1. 直接指针数量 */
#define NDIRECT 10
/* 2. 一个一级间接指针能寻址多少数据块 */
#define NINDIRECT (BSIZE / sizeof(uint))
/* 3. 一个二级间接指针能寻址多少数据块 */
#define DNINDIRECT (NINDIRECT * NINDIRECT)
/* 4. 一个文件最多能够寻址多少数据块 */
#define MAXFILE (NDIRECT + NINDIRECT + 2 * DNINDIRECT)
```

Headers：

```c
struct dinode {  // disk inode
    short type;
    short major;
    short minor;
    short nlink;
    uint size;
    /* TODO：修改磁盘 inode 地址数组长度 */
    uint addrs[NDIRECT + 3];
};
```

```c
struct inode {  // DRAM inode
    uint dev;
    uint inum;
    int ref;
    struct sleeplock lock;
    int valid;
    short type;
    short major;
    short minor;
    short nlink;
    uint size;
    /* TODO：修改内存 inode 地址数组长度 */
    uint addrs[NDIRECT + 3];
};
```

假设：

```c
sizeof(short) = 2;
sizeof(uint)  = 4;
```

那么 `struct dinode` 一共占 4x2+4+4x13 = 64 字节。一个 1024 字节的磁盘块能容纳 16 个 `dinode`。

- `inode` 和 `dinode` 的结构体总大小无需相同。
- 两者的 `addrs[]` 数组长度必须一致。

</br>

(二)、`bmap()` 判断寻址范围。假设一个文件占用了 5 个磁盘块，但这 5 个磁盘块并不一定连续。`bmap()` 的作用就是根据文件中的逻辑块编号，找到实际磁盘块编号。必要时还会分配磁盘块。

```c
static uint bmap(struct inode *ip, uint bn) {
    uint addr, *a;
    struct buf *bp;
    /* 原代码已提供：直接寻址 */
    if (bn < NDIRECT) {
        /* 已实现，处理后返回 */
    }
    bn -= NDIRECT;
    /* 原代码已提供：一级间接寻址 */
    if (bn < NINDIRECT) {
        /* 已实现，处理后返回 */
    }
    /* 以下填空 */
    /* 跳过一级间接寻址区域 */
    bn -= NINDIRECT;
    /* 如果超出两个二级间接指针的总寻址范围 */
    if (bn >= 2 * DNINDIRECT) panic("bmap: out of range");
    /* 确定使用哪个二级间接指针 */
    uint slot = bn / DNINDIRECT;
    /* 将 bn 转换为当前二级间接区域内部的相对编号 */
    bn = bn - slot * DNINDIRECT;
    uint first = bn / NINDIRECT;  // 计算第一层索引块中的下标
    uint second = bn % NINDIRECT; // 计算第二层索引块中的下标
} /* 后续分配及读取磁盘块 */
```

注意我们有两个二级间接寻址指针。 slot 是我们人工定义的，这里表示“第几个二级间接指针？”由于后续需要，最后记得要 `slot += NDIRECT + 1;` 将它变成“inode 的第几个指针？”

</br>

(三)、`bmap()` 分配 Double-Indirect 的第一层索引块

分配空闲磁盘块：`static uint balloc(uint dev);`，dev 表示磁盘设备编号，成功就返回新分配的磁盘块编号，反之 0。

```c
struct inode *ip;  // 当前文件的 inode
ip->dev          // 当前文件所在的磁盘设备编号
ip->addrs[slot]  // 第一层索引块的磁盘块编号
uint addr;         // 临时保存磁盘块编号
uint slot;         // 已计算完成，为 11 或 12
```

我们约定 `ip->addrs[slot] == 0` 表示这个索引块尚未分配。参考一级间接寻址的分配逻辑：

```c
if ((addr = ip->addrs[NDIRECT]) == 0) {
    addr = balloc(ip->dev);
    if (addr == 0) return 0;
    ip->addrs[NDIRECT] = addr;
}
```

为这个二级间接寻址分配空块：

```c
/* 接上一题（换了种写法） */
uint slot = NDIRECT + 1 + bn / DNINDIRECT;
bn %= DNINDIRECT;
uint first = bn / NINDIRECT;
uint second = bn % NINDIRECT;
/* 以下填空 */
/* 1. 获取第一层索引块的磁盘块编号 */
addr = ip->addrs[slot];
/* 2. 如果尚未分配 */
if (!addr) {
    /* 3. 分配一个新的磁盘块 */
    addr = balloc(ip->dev);
    /* 4. 如果分配失败，返回 0 */
    if (!addr) return 0;
    /* 5. 将新分配的磁盘块编号保存到 inode */
    ip->addrs[slot] = addr;
} /* 后续读取第一层索引块 */
```

如果不检查是否已经分配，直接 `balloc()`，导致**数据丢失** (文件无法再通过 inode 找到原有数据)、**磁盘块泄漏** (旧磁盘块仍然被 Bitmap 标记为已分配，无法正常回收)。

</br>

(四)、读取第一层索引块，分配第二层索引块。我们使用 `struct buf` 表示/读取缓存中的磁盘块：

```c
typedef unsigned char uchar;
struct buf {
    int valid;
    uint dev;
    uint blockno;
    // 省略锁等其他成员
    uchar data[BSIZE];
};
struct buf *bread(uint dev, uint blockno); // 读取磁盘块
void log_write(struct buf *bp); // 修改缓存块内容后要将该块加入当前文件系统事务的日志记录中
void brelse(struct buf *bp);  // 释放缓存块
```

我们想要逐指针读，即以 `sizeof(uint)` 为宽：

```c
uint* a = (uint *)bp->data;
```

```c
// 上一题已完成第一层索引块分配，此时 addr 保存第一层索引块编号
/* 1. 读取第一层索引块 */
bp = bread(ip->dev, addr);
/* 2. 将磁盘块内容解释为 uint 数组 */
a = (uint *)bp->data;
/* 3. 获取第二层索引块编号 */
addr = a[first];
/* 4. 如果第二层索引块尚未分配 */
if (!addr) {
    /* 分配新的磁盘块 */
    addr = balloc(ip->dev);
    if (addr) {  /* 如果分配成功 */
        /* 将新块编号写入第一层索引块 */
        a[first] = addr;
        /* 记录修改 */
        log_write(bp);
    }
}
/* 5. 释放第一层缓存块 */
brelse(bp);
/* 6. 如果分配失败，返回 0 */
if (!addr) return 0;
/* 此时 addr 保存第二层索引块编号 */
```

注意 `a[first]` 不可错写为 `a[addr]` 因为 addr 是整个磁盘块的编号而不是磁盘块中具体第一层指针的编号。

</br>

(五)、分配最终的数据块

```c
/* 上一题已完成，此时 addr 保存第二层索引块编号 */
/* 1. 读取第二层索引块 */
bp = bread(ip->dev, addr);
/* 2. 将磁盘块内容解释为 uint 数组 */
a = (uint *)bp->data;
/* 3. 获取最终的数据块编号 */
addr = a[second];
/* 4. 如果数据块尚未分配 */
if (!addr) {
    /* 分配一个新的数据块 */
    addr = balloc(ip->dev);
    if (addr) {  /* 如果分配成功 */
        /* 将新数据块编号写入第二层索引块 */
        a[second] = addr;
        /* 记录修改 */
        log_write(bp);
    }
}
/* 5. 释放第二层缓存块 */
brelse(bp);
/* 6. 返回最终的数据块编号，分配失败则返回 0 */
return addr;
```

3~5 全部合并：

```c
/* 计算索引 */
uint slot = NDIRECT + 1 + bn / DNINDIRECT;
bn %= DNINDIRECT;
uint index[2] = {
    bn / NINDIRECT,
    bn % NINDIRECT
};  // 使用循环处理两层索引
/* 分配第一层索引块 */
if ((addr = ip->addrs[slot]) == 0) {
    if ((addr = balloc(ip->dev)) == 0) return 0;
    ip->addrs[slot] = addr;
}
/* 依次处理两层索引 */
for (int level = 0; level < 2; level++) {
    bp = bread(ip->dev, addr);
    a = (uint *)bp->data;
    if ((addr = a[index[level]]) == 0) {
        addr = balloc(ip->dev);
        if (addr) {
            a[index[level]] = addr;
            log_write(bp);
        }
    }
    brelse(bp);
    if (addr == 0) return 0;
}
return addr;
```

</br>

(六)、`itrunc()` 遍历并释放数据块。假设用户执行：

```c
open("hello.txt", O_WRONLY | O_TRUNC);
```

其中 `O_TRUNC` 表示将文件截断至长度为 0。此时内核需要找到并释放**所有已经分配的数据块**。

```c
static void bfree(int dev, uint b);
```

真正释放一个磁盘块，将其在 Bitmap 中标记为空闲。

```c
struct inode *ip;   // 当前文件的 inode
int i, j;
struct buf *bp;     // 第一层索引块的缓存
uint *a;            // 第一层索引数组
struct buf *child;  // 第二层索引块的缓存
uint *blocks;       // 第二层索引数组
```

```c
/* 已经完成直接寻址和一级间接寻址的回收 */
/* 1. 遍历两个二级间接指针 */
for (i = NDIRECT+1; i < NDIRECT+3; i++) {
    /* 2. 如果第一层索引块未分配，跳过 */
    if (!ip->addrs[i]) continue;
    /* 3. 读取第一层索引块 */
    bp = bread(ip->dev, ip->addrs[i]);
    a = (uint *)bp->data;
    /* 4. 遍历第一层索引块中的所有元素 */
    for (j = 0; j < NINDIRECT; j++) {
        /* 5. 如果第二层索引块未分配，跳过 */
        if (!a[j]) continue;
        /* 6. 读取第二层索引块 */
        struct buf *child = bread(ip->dev, a[j]);
        uint *blocks = (uint *)child->data;
        /* 7. 遍历所有实际数据块 */
        for (int k = 0; k < NINDIRECT; k++) {
            /* 8. 如果数据块已经分配，则释放 */
            if (blocks[k]) bfree(ip->dev, blocks[k]);
        }
        /* 释放第二层索引块的缓存 */
        brelse(child);
        /* 释放第二层索引块本身 */
        bfree(ip->dev, a[j]);
    }
    /* 释放第一层索引块的缓存 */
    brelse(bp);
    /* 释放第一层索引块本身 */
    bfree(ip->dev, ip->addrs[i]);
    /* 清空 inode 中对应的地址槽位 */
    ip->addrs[i] = 0;
}
ip->size = 0;
iupdate(ip);
```

---

</br>

</br>

## HW4: Symbolic Links

(一)、传入 link 链接的对象：

执行 `symlink("a.txt", "b.txt");` 时 `b.txt` 会拥有自己的 inode，只是数据块里存的是目标文件的路径字符串 `"a.txt"`。如果删除 `a.txt`，`b.txt` 依然存在，但普通 `open()` 会失败。这种情况称为 Dangling Link。不同于 Hard Link (`link()`) 共享 inode，删除一个另一个仍可用。

```c
#define MAXPATH 128 // 路径缓冲区最多容纳128B，包括字符串结束符'\0'
int argstr(int n, char *buf, int max); // 获取传入的第n个系统调用参数并将字符串复制到buf
// 成功返回值字符串长度，不包括\0，失败返回-1
void begin_op(void);  // 开始一次文件系统事务操作
void end_op(void);
```

```c
uint64 sys_symlink(void) {
    /* 1. 定义两个路径字符串缓冲区 */
    char target[MAXPATH], path[MAXPATH];
    int len;
    /* 2. 获取第一个参数 target，并保存字符串长度 */
    len = argstr(0, target, MAXPATH);
    /* 3. 如果获取 target 失败，返回 -1 */
    if (len == -1) return -1;
    /* 4. 获取第二个参数 path，失败则返回 -1 */
    if (argstr(1, path, MAXPATH) == -1) return -1;
    /* 5. 开始文件系统事务 */
    begin_op();
    /* 后续创建符号链接 inode，暂时不用写 */
}
```

</br>

(二)、创建符号链接的 Inode：

```c
#define MAXPATH   128  // 路径缓冲区大小
#define DIRSIZ    14   // 目录项中的文件名字段大小
#define T_DIR       1  // 目录
#define T_FILE      2  // 普通文件
#define T_DEVICE    3  // 设备文件
#define T_SYMLINK   4  // 符号链接
struct inode *nameiparent(char *path, char *name); // 获取父目录
void ilock(struct inode *ip); // Mutex锁
struct inode *ialloc(uint dev, short type); // 分配新的inode
int result = -1;      // 默认创建失败
```

新创建的符号链接将拥有自己的目录项，因此将其硬链接数 `nlink` 初始化为 1

```c
/* 上一题已获取 target 和 path */
begin_op();
char name[DIRSIZ];
struct inode *dp, *ip;
/* 1. 获取新符号链接所在的父目录，并提取文件名 */
dp = nameiparent(path, name);
/* 2. 如果获取父目录失败，结束事务并返回 -1 */
if (!dp) {
    end_op();
    return -1;
}
/* 3. 给父目录加锁 */
ilock(dp);
int result = -1;
/* 4. 在父目录所在的磁盘上分配符号链接 inode */
ip = ialloc(dp->dev, T_SYMLINK);
/* 5. 如果分配成功 */
if (ip) {
    /* 6. 给新 inode 加锁 */
    ilock(ip);
    /* 7. 初始化硬链接数量 */
    ip->nlink = 1；
    /* 下一题：写入 target、创建目录项及失败清理 */
}   /* 后续统一释放父目录锁并结束事务 */
```

</br>

(三)、写入目标路径、创建目录项与失败清理。

```c
char target[MAXPATH]; // "/data/original"
char path[MAXPATH];   // "/home/link1"
char name[DIRSIZ];    // "link1"
int len;              // target 长度，不包括 '\0'
struct inode *dp;     // 父目录 inode
struct inode *ip;     // 新符号链接 inode
int writei(struct inode *ip, int user_src, uint64 src, uint off, uint n);
// 从 src的off开始写n字节到ip。user_src: 数据来源，0-Kernel，1-User;
int dirlink(struct inode *dp, char *name, uint inum);
// 创建目录项
void iupdate(struct inode *ip);
void iunlockput(struct inode *ip);
```

```c
/* 上一题已经获取并锁定父目录 dp */
    /* 1. 完整写入 target（包括结束符）
       2. 写入成功后，再创建目录项
       两者均成功才算创建成功 */
    if (writei(ip, 0, (uint64)target, 0, len + 1) == len + 1 &&
        dirlink(dp, name, ip->inum) == 0) {
        /* 3. 设置成功返回值 */
        result = 0;
    } else {
        /* 4. 创建失败，将新 inode 的链接数量清零 */
        ip->nlink = 0；
        /* 5. 更新磁盘 inode */
        iupdate(ip);
    }
    /* 6. 解锁并释放新 inode 的引用 */
    iunlockput(ip);
}
/* 7. 解锁并释放父目录的引用 */
iunlockput(dp);
/* 8. 结束事务 */
end_op();
/* 9. 返回最终结果 */
return result;
```

</br>

(四)、`sys_open()` 判断是否跟随符号链接，然后读取目标路径与处理循环跟随。

假设已经执行：

```c
symlink("/data/original", "/home/link1");
```

现在有两个不同的 inode：

```c
/home/link1    → inode 200 → "/data/original"
                  T_SYMLINK

/data/original → inode 300 → "Hello World"
                  T_FILE
```

此时我们有两种打开方式。`open("/home/link1", O_RDONLY);`：内核会跟随符号链接最终打开 inode 300；`open("/home/link1", O_RDONLY | O_NOFOLLOW);`：内核直接打开符号链接自身 读取一串地址字符串。

```c
#define MAXPATH   128
#define T_DIR       1  // 目录
#define T_FILE      2  // 普通文件
#define T_DEVICE    3  // 设备文件
#define T_SYMLINK   4  // 符号链接
#define O_RDONLY    0x000  // 只读
#define O_WRONLY    0x001  // 只写
#define O_RDWR      0x002  // 可读可写
#define O_NOFOLLOW  0x010  // 不跟随符号链接
#define O_CREATE    0x200  // 创建文件
#define O_TRUNC     0x400  // 截断文件
struct inode *ip;  // 当前根据路径找到的 inode
char path[MAXPATH]; // 用于保存读取出来的目标路径
int n;              // 当前符号链接保存的路径字节数
int omode;         // 用户传入的打开模式
struct inode *namei(char *path); // 根据路径找到对应inode，失败返回空指针。不自动跟随符号链接
int readi(struct inode *ip, int user_dst, uint64 dst, uint off, uint n);
```

当且仅当：
      1. 当前文件是符号链接
      2. 用户没有指定 O_NOFOLLOW

才进入符号链接跟随逻辑，跟随指导找到非 SYMLINK-type inode

```c
/* sys_open() 中的部分代码 */
if (omode & O_CREATE) {
    /* 原代码已经处理创建文件的逻辑 */
} else {
    ip = namei(path);
    if (!ip) {
        end_op();
        return -1;
    }
    ilock(ip);
    /* 原代码已经处理目录权限检查 */
}
/* 以下填空 */
if ((ip->type == T_SYMLINK) && !(omode & O_NOFOLLOW)) {
    /* 1. 只要当前 inode 仍然是符号链接，就继续 */
    while (ip->type == T_SYMLINK) {
        /* 2. 获取需要读取的字节数 */
        n = ip->size;
        /* 3. 将目标路径完整读取到内核的 path 数组中 */
        if (readi(ip, 0, (uint64)path, 0, n) != n) {
            /* 读取失败，释放当前 inode */
            iunlockput(ip);
            end_op();
            return -1;
        }
        /* 4. 释放当前符号链接 inode 的锁和引用 */
        iunlockput(ip);
        /* 5. 根据刚刚读取的路径，查找新的 inode */
        ip = namei(path);
        /* 6. 如果目标不存在，结束事务并返回失败 */
        if (!ip) {
            end_op();
            return -1;
        }
        /* 7. 锁定新的 inode */
        ilock(ip);
    }
}
```

| ⚠️                      | 是否包含 `'\0'` | 实际操作       |
| ---------------------- | --------------- | -------------- |
| `len = argstr(...)`    | 否              | 写入 `len + 1` |
| `len = strlen(...)`    | 否              | 写入 `len + 1` |
| `n = ip->size`（本题） | 是              | 读取 `n`       |

检查深度版本：附加检查循环深度 depth 防止无限套娃 link，失败情况：

1. 已经跟随了 10 次符号链接，仍然需要继续跟随。
2. 文件长度小于或等于 1。
3. 文件长度超过 `path` 的容量。
4. `readi()` 未能完整读取 `n` 个字节。
5. 读取内容的最后一个字符不是 `'\0'`。

```c
if (ip->type == T_SYMLINK && !(omode & O_NOFOLLOW)) {
    for (int depth = 0; ip->type == T_SYMLINK; depth++) {
        n = ip->size;
        if (depth >=10 ||
            n <= 1 ||
            n > MAXPATH ||
            readi(ip, 0, (uint64)path, 0, n) != n ||
            path[n-1] != '\0') {
            iunlockput(ip);
            end_op();
            return -1;
        }
        iunlockput(ip);
        ip = namei(path);
        if (!ip) {
            end_op();
            return -1;
        }
        ilock(ip);
    }
}
```

---

