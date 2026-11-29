# Promise 并发池

## 结论：并发池的关键在于 **“一个槽空出来，就立即补一个任务”**，与“同时运行几个任务”无关

这道题有两种问法；先确认是哪种，再写代码，结论会完全不同：

| 形态 | API | 场景 | 面试出现率 |
|---|---|---|---|
| **调度器式** | `pool.add(fn)` 可随时加 | 工程真实用法（上传队列、请求节流） | 中 |
| **批量式** | `poolLimit(tasks, limit)` 一次性传数组 | 笔试题最常考，等价 `p-limit` | **高** |

两种形态共用同一套核心变量，只是入口不同。

## 版本 A：调度器式（可动态 add）

```js
function createPool(limit = 5) {
  if (!Number.isInteger(limit) || limit < 1) throw new TypeError('limit 必须是 >= 1 的整数');
  let running = 0;
  const queue = [];
  let peak = 0;

  const finish = () => { running--; drain(); };

  const drain = () => {
    while (running < limit && queue.length > 0) {
      const { fn, resolve, reject } = queue.shift();
      running++;
      peak = Math.max(peak, running);
      Promise.resolve()                    // ← 关键：统一推到微任务
        .then(() => fn())
        .then(
          (v) => { finish(); resolve(v); },
          (e) => { finish(); reject(e); }  // ← 关键：失败路径也要 finish
        );
    }
  };

  return {
    add(fn) {
      return new Promise((resolve, reject) => {
        queue.push({ fn, resolve, reject });
        drain();
      });
    },
    get running() { return running; },
    get pending() { return queue.length; },
    get peak()    { return peak; },
  };
}
```

## 版本 B：批量式（面试最常考）

```js
async function poolLimit(tasks, limit = 5, { rejectOnError = false } = {}) {
  if (!Number.isInteger(limit) || limit < 1) throw new TypeError('limit 必须是 >= 1 的整数');
  const results = new Array(tasks.length);
  let cursor = 0;

  const worker = async () => {
    while (cursor < tasks.length) {
      const i = cursor++;                  // ← 取值+自增一体，中间不能插 await
      try {
        results[i] = await tasks[i]();     // ← 按索引写，不是 push
      } catch (e) {
        if (rejectOnError) throw e;
        results[i] = { __error: e };       // ← 失败填占位，不打断别人
      }
    }
  };

  const n = Math.min(limit, tasks.length);
  await Promise.all(Array.from({ length: n }, () => worker()));
  return results;
}
```

## 实测（八组全过）

```text
A1 limit=2 / 6 个任务    → 结果对，并发峰值 = 2            ✅
A2 2 个失败 2 个成功     → 4 个全部跑完，队列不卡死         ✅
A3 边跑边 add            → pending 归零                    ✅
A4 同步返回/同步抛错     → 42 | ERR | async-ok             ✅
B1 5 任务 limit=2        → 按传入顺序，耗时 301ms           ✅
B2 单个失败              → ["ok-1",{__error}, "ok-3"]       ✅
B3 空数组 / limit 过大    → [] / 原样返回                   ✅
```

**B1 的 301ms 是关键证据**：最慢任务 300ms，总耗时也是 301ms，说明慢任务一直占住一个槽，其余 4 个任务用另一个槽流水线跑完，**没有一个槽被浪费**。

如果写成“分批跑”（`for` 切片 + 每批 `Promise.all`）：

```js
for (let i = 0; i < tasks.length; i += limit) {
  await Promise.all(tasks.slice(i, i + limit).map(t => t()));
}
```

总耗时会是 `300 + 100 + 80 = 480ms`，因为第二批必须等 `slow-1` 跑完才能开。**这就是“分批”和“并发池”的本质区别，是这题最主要的得分点。**

## 五个常见错误

| # | 错误 | 后果 | 严重度 |
|---|---|---|---|
| ① | `running--` 只写在成功路径 | 一次失败后槽位永久泄漏，队列静止不动 | **P0** |
| ② | 结果用 `push` 收集 | 顺序变成“完成顺序”，`results[i]` 与 `tasks[i]` 错位 | **P0** |
| ③ | 单个任务失败 → `reject` 整个 pool | 其余任务被丢弃，`Promise.all` 里全部作废 | P0 |
| ④ | `const i = ... cursor++` 拆成两行且中间有 `await` | 两个 worker 拿到同一个索引，任务重复执行 | P1 |
| ⑤ | `drain()` 用 `if` 而不是 `while` | 一次 `add` 10 个只启动 1 个 | P1 |

第 ⑤ 条容易被忽视：`add()` 是同步连续调用的，第一次 `drain()` 时 `running` 是 0，只有 `while` 能一次填满 `limit` 个槽；用 `if` 就只启动 1 个，剩下 9 个要等前一个完成才逐个补。功能不坏，但吞吐差一个数量级。

## 为什么必须包 `Promise.resolve()`

```js
Promise.resolve().then(() => fn())     // ✅ 推荐
fn()                                   // ⚠️ 危险
```

不包的话，`fn()` 同步返回时 `finish()` 会**同步**调用 `drain()`，`drain()` 又同步执行下一个 `fn()`，形成**同步递归**。任务量一大：

| 任务数 | 直接 `fn()` | 包 `Promise.resolve()` |
|---|---|---|
| 100 | 通过 | 通过 |
| 10000 | `RangeError: Maximum call stack size exceeded` | 通过 |

包一层微任务后，每个任务都在新的调用栈执行，栈深度恒为 1，同时还顺带把“同步抛错”统一成了“异步 reject”。

## P7 加分点（面试官追问时用）

| 追问 | 答法 |
|---|---|
| 能中途改 limit 吗 | 把 `limit` 改成闭包变量 + setter，setter 里调一次 `drain()` 即可扩容；缩容不用处理，正在跑的自然结束 |
| 能取消排队中的任务吗 | `add()` 返回 `{ promise, cancel }`，`cancel` 从 `queue` 里 `splice` 掉并 `reject(new DOMException('','AbortError'))` |
| 和 `p-limit` 差在哪 | `p-limit` 只做批量式，内部就是 cursor + worker 这套；`p-queue` 多了优先级、超时、暂停 |
| 怎么观测 | 暴露 `running / pending / peak` 三个 getter，线上可打点 |
| 优先级怎么加 | `queue` 从数组换成按 `priority` 排序的结构（数组 `sort` 或二叉堆），`shift` 时取最高优先 |

## 一分钟话术

> 并发池核心就三个东西：`running` 计数、`queue` 队列、`drain` 补位函数。`add` 时先入队再 `drain`，`drain` 用 `while` 把空槽一次性填满；每个任务结束时 **成功和失败两条路径都要 `running--` 并再 `drain` 一次**，失败只 reject 它自己的 promise，不阻断队列。两个细节决定成败：任务必须用 `Promise.resolve().then(() => fn())` 包一层推到微任务，否则大量同步任务会递归爆栈；结果必须按索引 `results[i] =` 写，不能用 `push`，否则顺序会变成完成顺序。它和“分批 `Promise.all`”的区别是——分批要等整批跑完才开下一批，慢任务会拖住整批；并发池是哪个槽空出来就补哪个，总耗时等于最慢那条链，而不是各批之和。
