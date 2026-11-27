# interface 和 type

## 一句话结论

**相同点是「都能描述对象形状、都能泛型、都能 `implements`」；不同点归结为三条根：`type` 表达力更宽（联合 / 元组 / 条件类型），`interface` 有 `extends` 和声明合并，以及编译期行为差异（隐式索引签名、交叉变 `never`、性能与报错可读性）。**

```html type="renderer"
<html style="margin:0;padding:0;">
<title>interface 和 type</title>
<div style="width:100%;box-sizing:border-box;font-family:-apple-system,'PingFang SC','Microsoft YaHei',sans-serif;background:#f4f6f9;padding:22px;border-radius:14px;">
  <div style="font-size:18px;font-weight:700;color:#1f2933;margin-bottom:4px;">interface vs type · 单页速查</div>
  <div style="font-size:13px;color:#6b7280;margin-bottom:16px;">描述对象两者都行 · 联合只能 type · 合并只有 interface</div>

  <div style="display:flex;flex-wrap:wrap;gap:10px;margin-bottom:10px;">
    <div style="flex:1 1 240px;min-width:220px;background:#fff;border-radius:10px;border-top:4px solid #2563eb;padding:14px;">
      <div style="font-size:15px;font-weight:700;color:#1d4ed8;margin-bottom:8px;">interface</div>
      <div style="font-size:13px;color:#374151;line-height:1.7;">
        <div><code>extends A, B</code>，冲突当场报错</div>
        <div>同名声明自动合并</div>
        <div>没有隐式索引签名</div>
        <div>报错保留类型名，检查可缓存</div>
        <div style="margin-top:8px;color:#1e40af;font-weight:600;">Props / 领域模型 / 给库做扩展</div>
      </div>
    </div>
    <div style="flex:1 1 240px;min-width:220px;background:#fff;border-radius:10px;border-top:4px solid #d97706;padding:14px;">
      <div style="font-size:15px;font-weight:700;color:#b45309;margin-bottom:8px;">type</div>
      <div style="font-size:13px;color:#374151;line-height:1.7;">
        <div>联合、元组、原始别名、条件、映射</div>
        <div><code>&amp;</code> 交叉，冲突属性变 <code>never</code></div>
        <div>对象别名有隐式索引签名</div>
        <div>复杂交叉每次展开，报错容易很长</div>
        <div style="margin-top:8px;color:#92400e;font-weight:600;">状态联合 / Pick·Omit·Partial</div>
      </div>
    </div>
  </div>

  <div style="display:flex;flex-wrap:wrap;gap:8px;">
    <div style="flex:1 1 180px;background:#fff;border-radius:8px;padding:10px 12px;border-left:4px solid #dc2626;">
      <div style="font-size:12px;font-weight:700;color:#b91c1c;margin-bottom:4px;">坑 1 · 属性冲突</div>
      <div style="font-size:12px;color:#4b5563;line-height:1.55;"><code>extends</code> 直接报错；<code>&amp;</code> 通过，属性变成 <code>never</code></div>
    </div>
    <div style="flex:1 1 180px;background:#fff;border-radius:8px;padding:10px 12px;border-left:4px solid #7c3aed;">
      <div style="font-size:12px;font-weight:700;color:#6d28d9;margin-bottom:4px;">坑 2 · 索引签名</div>
      <div style="font-size:12px;color:#4b5563;line-height:1.55;">只有 <code>type</code> 能赋给 <code>Record&lt;string, string&gt;</code></div>
    </div>
    <div style="flex:1 1 180px;background:#fff;border-radius:8px;padding:10px 12px;border-left:4px solid #0891b2;">
      <div style="font-size:12px;font-weight:700;color:#0e7490;margin-bottom:4px;">坑 3 · 不能接联合</div>
      <div style="font-size:12px;color:#4b5563;line-height:1.55;"><code>interface extends</code> 只能接对象类型，接不了 <code>A | B</code></div>
    </div>
    <div style="flex:1 1 180px;background:#fff;border-radius:8px;padding:10px 12px;border-left:4px solid #059669;">
      <div style="font-size:12px;font-weight:700;color:#047857;margin-bottom:4px;">坑 4 · 混合调用</div>
      <div style="font-size:12px;color:#4b5563;line-height:1.55;">对象字面量里两者都能写 call signature；已有函数再挂属性才用 <code>&amp;</code></div>
    </div>
  </div>
</div>
</html>
```

## 相同点（5 条）

| 能力 | 说明 |
| --- | --- |
| 描述对象形状 | `{ id: string; name: string }` 写法完全一致 |
| 支持泛型 | `<T>` 都能用，也能加约束 `T extends object` |
| 支持可选 / 只读 | `?`、`readonly` 语义一致 |
| 可互相引用 | `interface` 可 `extends` 一个 type（对象类型），`type` 可用 `&` 拼一个 interface |
| 都能 `implements` | class 实现对象类型时两者都可；联合类型不能被 `implements` |

## 不同点（按维度拆）

| 维度 | `interface` | `type` |
| --- | --- | --- |
| **表达能力** | 对象 / 函数 / 构造签名 | 任意类型：联合 `A \| B`、元组 `[K, V]`、原始别名 `type ID = string`、条件类型、映射类型 |
| **扩展方式** | `extends`，支持多继承 `extends A, B` | 交叉 `&`，支持多项组合 |
| **同名声明** | 自动合并（声明合并） | `Duplicate identifier` 报错 |
| **冲突属性** | `extends` 时直接报错 | `&` 时静默变成 `never` |
| **隐式索引签名** | `interface I { a: string }` 不能赋给 `Record<string, string>` | `type T = { a: string }` 可以 |
| **函数重载** | 多个 call signature，写法自然 | 对象类型字面量里同样能写；只有「已有函数类型再挂属性」才需要交叉 |
| **编译器行为** | 有名字、可缓存，增量检查快 | 复杂交叉 / 条件类型每次展开，大项目偏慢 |
| **报错可读性** | 保留类型名，提示清晰 | 展开后可能显示大段结构 |
| **递归** | 支持 | 支持，但复杂递归别名受实例化深度限制 |
| **能否被 extends** | 可以 | 可以，且仅当它表示对象类型时 |

## 四个必须知道的边界

**① 属性冲突：一个报错，一个变 `never`**

```ts
interface A { x: string }
interface B { x: number }

interface C extends A, B {}   // 编译报错：x 的类型不兼容
type D = A & B                // 编译通过，但 D['x'] 是 never
```

`&` 是交叉：结果要同时满足两边。同名属性取交集，`string & number` 就是 `never`。编译能通过，错误被推迟到使用 `D['x']` 的地方。`interface extends` 在声明处就失败，所以组件 Props、领域模型更稳妥。

**② 隐式索引签名只属于 `type`**

```ts
type T = { a: string }
interface I { a: string }

const t: T = { a: 'a' }
const i: I = { a: 'a' }

const x: Record<string, string> = t   // 通过：type 有隐式索引签名
const y: Record<string, string> = i   // 报错：interface 缺少索引签名
```

`interface` 以后还可能被声明合并加进新属性，编译器不能假定「只有这些字符串键」，所以拒绝赋给索引签名类型。

**③ `interface extends` 不能接联合类型**

```ts
type Shape = { a: string } | { b: string }
interface X extends Shape {}      // 只能扩展对象类型，或成员静态已知的交叉
type Y = Shape & { c: string }    // 交叉可以接联合
```

**④ 可调用 + 带属性的混合类型**

对象类型字面量里，两者都能同时写 call signature 和属性：

```ts
interface Fn {
  (input: string): string
  version: string
}

type Fn2 = {
  (input: string): string
  version: string
}
```

已经是函数类型、还要再挂属性时，才用交叉：

```ts
type Fn3 = ((input: string) => string) & { version: string }
```

## 决策矩阵

| 你的需求 | 选谁 |
| --- | --- |
| 组件 Props、领域模型、API 响应 | `interface` |
| 状态机 / 枚举式状态（联合字面量） | `type` |
| 从已有类型派生（`Omit` / `Pick` / `Partial`） | `type` |
| 给 `window` 或第三方库做类型扩展 | `interface`（只有它能合并） |
| 元组、条件类型、映射类型 | `type` |
| 项目在意编译速度、类型数量很大 | 优先 `interface` |
| 团队已有规范 | 跟随规范，两者可互操作 |

## 一句话记忆

> 形似则同，宽窄则异：描述对象两者都行，表达联合只能 `type`，扩展一个 `extends` 一个 `&`，合并只有 `interface`。再补两条实战差异——冲突属性 `interface` 报错、`type` 变 `never`；索引签名 `type` 隐式有、`interface` 没有。
