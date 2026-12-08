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

### Producer-Consumer Circular Buffer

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

</br>

</br>

### Reader Priority Lock

已知结构

```c
typedef struct {
    pthread_mutex_t m;
    sem_t wlock;          // 供写者 BLOCK 等待
    int readers;          // 正在读的读者数
    int r_waiting;  // 等待读者数
    int w_waiting;  // 等待写者数
    bool w_active;  // 是否有写者正在写
    pthread_cond_t ok_to_read;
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

`sem_wait()` 或 `pthread_cond_wait()`：等态某条件并释放某锁

`sem_post()` 或 `pthread_cond_signal()`：通知等待某条件的线程

`sem_broadcast()` 或 `pthread_cond_broadcast()`：通知所有等待某条件的线程

</br>

</br>

### MLFQ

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

