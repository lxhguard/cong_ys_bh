# EventEmitter

## 一句话结论

手撕 EventEmitter 考的是**三个边界**：`once` 的自摘时机、`emit` 遍历要不要快照、`off` 能不能按函数精确移除。前面两个写错会出递归或“删了还在跑”，`off` 写错会连带 `once` 整个不可用。

## 简易版

我校招的时候经常背诵的版本

```js
class EventEmitter {
    constructor() {
        this.pool = {};
    }
    on(name, fn) {
        this.pool[name] ?
            this.pool[name].push(fn) : 
            this.pool[name] = [fn]
    }
    emit(name, ...args) {
        if (this.pool[name]) {
            this.pool[name].forEach(cb => cb(...args))
        }
    }
    off(name) {
        if (this.pool[name]) {
            delete this.pool[name]
        }
    }
    once(name, fn) {
        this.on(name, (...args) => {
            fn(...args);
            this.off(name)
        })
    }
}
```


## 完整实现（Map 版，推荐）

```js
class EventEmitter {
  constructor() {
    this._events = new Map()          // 用 Map：任意字符串键 + 无原型污染
  }

  on(name, fn) {
    if (typeof fn !== 'function') throw new TypeError('listener must be a function')
    const list = this._events.get(name)
    list ? list.push(fn) : this._events.set(name, [fn])
    return this                        // 链式调用
  }

  once(name, fn) {
    const wrapper = (...args) => {
      this.off(name, wrapper)          // ① 先摘除，再执行
      return fn.apply(this, args)
    }
    wrapper.fn = fn                    // ② 打标记，让 off 能按原函数移除
    return this.on(name, wrapper)
  }

  off(name, fn) {
    if (typeof fn !== 'function') {    // ③ 不传 fn = 清空整个事件
      this._events.delete(name)
      return this
    }
    const list = this._events.get(name)
    if (!list) return this
    const idx = list.findIndex(l => l === fn || l.fn === fn)
    if (idx !== -1) {
      list.splice(idx, 1)
      if (list.length === 0) this._events.delete(name)   // 防止空数组堆积
    }
    return this
  }

  emit(name, ...args) {
    const list = this._events.get(name)
    if (!list || list.length === 0) return false
    for (const fn of [...list]) {      // ④ 快照遍历
      fn.apply(this, args)
    }
    return true
  }

  removeAllListeners(name) {
    name === undefined ? this._events.clear() : this._events.delete(name)
    return this
  }

  listeners(name) {
    return (this._events.get(name) || []).map(l => l.fn || l)
  }
}
```

## 四个边界，逐个说清为什么

| 边界 | 正确做法 | 写错的后果 |
| --- | --- | --- |
| **`once` 先 off 还是先执行** | 先 `off` 再调用 | 先执行的话，回调里再 `emit` 同名事件 → **无限递归爆栈** |
| **`off` 认不认 `once` 注册的函数** | wrapper 上挂 `wrapper.fn = fn`，匹配 `l === fn \|\| l.fn === fn` | 认不出 → 用户拿原函数取消不掉 once 监听 |
| **`emit` 遍历时监听器被增删** | `[...list]` 快照 | 直接遍历原数组 → 删除导致索引错位、**漏掉下一个监听器**；新增会导致本次 emit 意外执行新加的 |
| **`off` 后空数组要不要删** | 删掉整个 key | 不删 → Map 里堆一堆空数组，长时间运行的进程内存缓慢上涨 |

## 对照你之前那版（4 个错，必须改掉）

| # | 你的写法 | 问题 | 正确 |
| --- | --- | --- | --- |
| 1 | `once(name, ...args)` 里直接 emit | **语义完全反了**：变成“立即触发一次 + 删光监听”，once 本应是“注册一个只跑一次的监听” | `once(name, fn)` 注册 wrapper |
| 2 | `off(name)` 只有 name 参数 | 只能整个事件清空，**无法按函数精确移除**——而 `once` 的自摘正是依赖这个能力 | `off(name, fn)` + 不传 fn 才清空 |
| 3 | `emit` 直接 `for` 遍历 `this.events.get(name)` | 监听器内部 off 自己 → 数组缩短、跳过下一个 | `[...list]` 快照 |
| 4 | `off` / `once` 没 `return this` | 链式调用在第二个方法处断掉 | 每个方法 `return this` |

四个错是一条链：**`off` 不支持 fn → `once` 无从实现 → 只能写成“立即触发”，而 `emit` 不拷贝的隐患又被这个错掩盖了**。面试官顺着这条链问下去，很容易判断你是“背了 API”还是“想过实现”。

## 三个容易漏的语义

| 语义 | 说明 |
| --- | --- |
| `emit` 是**同步**的 | 监听器按注册顺序同步执行完才返回，不是微任务 |
| `emit` 期间新增的监听器**不参与本次** | 快照决定；下一次 emit 才会被调用 |
| `emit` 返回布尔 | 有没有监听器。`false` 表示这次事件没人接 |

补一条 Node 的工程约定：单事件监听器超过 10 个会打印内存泄漏警告（`maxListeners`），这不是功能，是排查手段——长时间运行的 Node 进程里监听器只加不减就是泄漏。

## 追问应对表

| 追问 | 应答 |
| --- | --- |
| 为什么用 Map 不用普通对象 | Map 支持任意键、不受原型链污染（`__proto__`、`constructor` 这类键放普通对象会出事） |
| `once` 里为什么不用 `list.slice` 删自己 | 拿不到准确索引；用标识 wrapper 引用走 `findIndex` 更稳 |
| `off` 传了个没注册过的函数怎么办 | 静默返回，不抛错（Node 行为一致），但可以加 dev 环境警告 |
| 监听器抛异常了怎么办 | 默认会中断后续监听器。工程上要么 try/catch 每个监听器，要么约定 `error` 事件单独处理 |
| `error` 事件没有监听器时 | Node 的约定是**直接 throw**，不能静默吞掉——这是它和普通事件的区别 |
| 怎么防止内存泄漏 | 组件卸载 / 请求结束时成对 `off`；或者用 `AbortController` 式的自动解绑 |
| 怎么做到类型安全 | 泛型约束事件名到参数元组：`on<K extends keyof Events>(name: K, fn: (...args: Events[K]) => void)` |

## 一分钟话术

> 核心是四个边界。`once` 必须**先摘除再执行**，否则回调里再 emit 会无限递归；摘除依靠在 wrapper 上挂原函数引用，让 `off` 能按用户传的函数精确匹配。`emit` 必须**快照遍历**，否则监听器内部增删会导致跳过或错位。`off` 不传函数时清空整个事件，传了就精确删一个，删空后把 key 一起清掉避免内存堆积。实现上用 Map 存事件表，避开普通对象的原型污染。
