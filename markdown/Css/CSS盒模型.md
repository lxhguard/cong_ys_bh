# CSS 盒模型

## 0. 一句话

每个元素在页面上都被看成一个**矩形盒子**，由内到外四层：**content → padding → border → margin**。`box-sizing` 决定 `width` / `height` 算到哪一层——这是面试几乎必考的切入点。

```html type="renderer"
<html style="margin:0;padding:0;">
<title>CSS 盒模型</title>
<div style="width:100%;box-sizing:border-box;font-family:-apple-system,'PingFang SC','Microsoft YaHei',sans-serif;background:#f4f6f9;padding:22px;border-radius:14px;">
  <div style="font-size:18px;font-weight:700;color:#1f2933;margin-bottom:4px;">CSS 盒模型 · 四层结构</div>
  <div style="font-size:13px;color:#6b7280;margin-bottom:16px;">content → padding → border → margin　·　box-sizing 决定 width 算到哪一层</div>

  <div style="display:flex;justify-content:center;margin-bottom:14px;">
    <div style="background:#fef3c7;border:2px dashed #d97706;padding:18px 22px;border-radius:8px;text-align:center;">
      <div style="font-size:12px;color:#92400e;margin-bottom:6px;font-weight:600;">margin（外边距 · 透明）</div>
      <div style="background:#bfdbfe;border:3px solid #1d4ed8;padding:16px 20px;border-radius:4px;">
        <div style="font-size:12px;color:#1e40af;margin-bottom:6px;font-weight:600;">border（边框）</div>
        <div style="background:#bbf7d0;padding:14px 18px;border-radius:2px;">
          <div style="font-size:12px;color:#166534;margin-bottom:6px;font-weight:600;">padding（内边距 · 透明）</div>
          <div style="background:#fecaca;padding:18px 28px;border-radius:2px;font-size:13px;font-weight:700;color:#991b1b;">
            content<br><span style="font-weight:400;font-size:12px;">宽高作用在这里（content-box）</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div style="display:flex;flex-wrap:wrap;gap:10px;margin-bottom:10px;">
    <div style="flex:1 1 200px;min-width:180px;background:#fff;border-radius:10px;border-left:6px solid #ef4444;padding:10px 12px;">
      <div style="font-size:13px;font-weight:700;color:#b91c1c;">content-box（标准）</div>
      <div style="font-size:13px;color:#374151;margin-top:4px;">width = 仅 content<br>总宽 = W + pad + border</div>
    </div>
    <div style="flex:1 1 200px;min-width:180px;background:#fff;border-radius:10px;border-left:6px solid #16a34a;padding:10px 12px;">
      <div style="font-size:13px;font-weight:700;color:#15803d;">border-box（IE / 常用）</div>
      <div style="font-size:13px;color:#374151;margin-top:4px;">width = content + pad + border<br>总宽 = width（好算）</div>
    </div>
  </div>

  <div style="margin-top:4px;background:#fffbeb;border-left:4px solid #d97706;border-radius:8px;padding:10px 14px;font-size:13px;color:#92400e;">
    一句话：<b>布局先定盒子怎么量宽</b>；项目里几乎全局 <code>box-sizing: border-box</code>，让 width 等于「看得见的盒子」。
  </div>
</div>
</html>
```

---

## 一、四层分别干什么

| 层 | 作用 | 背景 / 点击 |
| --- | --- | --- |
| **content** | 放文字、图片、子元素；`width` / `height` 默认作用在这里 | 有内容区背景 |
| **padding** | 内容与边框之间的空隙 | 透明，但会显示父级 background；参与点击 |
| **border** | 边框线 | 有颜色；参与点击 |
| **margin** | 与相邻盒子的间距 | **透明且不占背景**；一般不响应点击 |

记忆口诀：**内容 → 内边距 → 边框 → 外边距**；前三层合称「边框盒」，加上 margin 才是「外边距盒」。

---

## 二、两种盒模型（核心考点）

由 `box-sizing` 控制，默认是 `content-box`。

### 1. content-box（W3C 标准盒模型）

```css
box-sizing: content-box; /* 默认 */
width: 200px;
padding: 20px;
border: 5px solid;
/* 元素占位总宽 = 200 + 20*2 + 5*2 = 250px */
```

- `width` / `height` **只包含 content**
- 加 padding、border 会把盒子「撑大」
- 布局时要自己心算总宽，容易踩坑

### 2. border-box（IE 盒模型 / 怪异盒模型）

```css
box-sizing: border-box;
width: 200px;
padding: 20px;
border: 5px solid;
/* 元素占位总宽 = 200px（padding、border 往里挤 content） */
/* content 实际宽 = 200 - 20*2 - 5*2 = 150px */
```

- `width` / `height` = **content + padding + border**
- margin 仍然在外面，不计入 width
- 定宽布局更直觉，现代项目几乎都用这个

### 对比表

| | content-box | border-box |
| --- | --- | --- |
| width 含义 | 仅 content | content + padding + border |
| 加 padding/border | 盒子变大 | content 变小，总宽不变 |
| 总占位宽 | `width + padding + border`（再加 margin） | `width`（再加 margin） |
| 默认？ | 是（CSS 默认） | 否（需显式设） |
| 推荐？ | 少用 | **项目首选** |

---

## 三、项目里怎么写（通用重置）

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

很多脚手架 / Normalize / 现代 CSS 重置都会带上这句。面试可以说：

> 浏览器默认是 content-box，但业务里我一般全局改成 border-box，这样写 `width: 100%` 再加 padding 不会把父容器撑破。

---

## 四、宽高相关的几个易混点

### 1. margin 不算进 box-sizing

无论哪种盒模型，**margin 都不进 width**。`box-sizing` 只管 content / padding / border。

### 2. 百分比 padding / margin 的参照

`padding`、`margin` 的**上下左右百分比，参照的都是包含块的宽度（width）**，不是 height。这是经典坑。

### 3. 行内元素

非替换行内元素（如 `span`）上设 `width` / `height` **通常无效**；垂直方向的 `margin` / `padding` 表现也和块级不同。要控宽高先变成块级 / 行内块，或用 flex/grid 子项。

### 4. 获取尺寸的 API

| API | 大致包含 |
| --- | --- |
| `clientWidth` / `clientHeight` | content + padding（不含 border、滚动条） |
| `offsetWidth` / `offsetHeight` | content + padding + border（含滚动条） |
| `getBoundingClientRect()` | 边框盒相对视口的位置与尺寸 |
| `scrollWidth` / `scrollHeight` | 含溢出内容的实际可滚动尺寸 |

一句话：`client*` ≈ 内容可视区；`offset*` ≈ 边框盒占位。

---

## 五、Margin 重叠（外边距折叠）

**只发生在块级、正常文档流、垂直方向**（水平不折叠；flex/grid 子项一般不折叠）。

常见场景：

1. **相邻兄弟**：取较大的那个 margin，不是相加
2. **父子**：子的 `margin-top` 可能「传」到父上（父无 border / padding / BFC 时）
3. **空块**：自身上下 margin 也可能折叠成一个

解决思路（任选其一打断折叠）：

- 父加 `overflow: hidden` / `auto`（形成 BFC，副作用要注意）
- 父加 `padding` / `border`
- 用 flex / grid 布局
- 用 `padding` 代替一边的 `margin`

---

## 六、和 BFC 的关系（面试常串问）

BFC（Block Formatting Context）可以：

- **阻止 margin 与外部折叠**
- **包住内部浮动**（清浮动）
- **不与浮动元素重叠**（自适应两栏）

触发方式常见：`overflow` 非 `visible`、`display: flow-root` / `inline-block` / `flex` / `grid`、`position: absolute/fixed`、`float` 非 `none` 等。

盒模型讲「单盒怎么量」，BFC 讲「这片区域里的盒子怎么排、怎么隔离」——两个概念常一起考。

---

## 面试话术（约 1 分钟）

> CSS 里每个元素都是一个盒子，从里到外是 content、padding、border、margin。`width`/`height` 到底包含哪几层，由 `box-sizing` 决定：默认 `content-box` 只算内容区，加 padding 和 border 会把总宽撑大；`border-box` 则把 padding 和 border 算进 width，总宽就是你设的那个数，所以项目里一般全局 `* { box-sizing: border-box }`。margin 永远在盒子外面，不进 width。另外垂直方向相邻块级元素的 margin 会折叠，取较大值；要避免可以触发 BFC，或者改用 padding / flex。量尺寸时 `clientWidth` 含 padding，`offsetWidth` 再含 border。

---

## 快速自测

1. `width:100px; padding:10px; border:5px; box-sizing:content-box` 总占位宽（不含 margin）是多少？  
   → **130px**（100+20+10）
2. 同上改成 `border-box`？  
   → **100px**（content 被挤成 70）
3. margin 会不会被 `box-sizing` 算进去？  
   → **不会**
4. 上下相邻两个 `margin:20px` 的块，中间空隙？  
   → **20px**（折叠，不是 40）
