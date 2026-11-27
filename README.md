# 原神 · 私人站点 / 简历

站点：原神.ciji.lol（GitHub Pages）

## 文档怎么更新

1. 改 / 增删 `markdown/` 下的 `.md` / `.html`
2. **推到 `main`** → GitHub Actions（`.github/workflows/prepare-docs.yml`）会自动跑 `scripts/gen-docs-manifest.py`，更新并提交：
   - `docs-manifest.json`（文件列表）
   - `docs-data.js`（列表 + 正文，给 `index.html` 用）
3. Pages 部署后，打开站点 Docs 页就能读到最新内容

本地预览也可手动生成：

```bash
bash scripts/prepare-docs.sh
# 或
python3 scripts/gen-docs-manifest.py
```

也可在 GitHub → Actions → **Prepare docs** → **Run workflow** 手动触发。

## 首屏加速方案

目标：**简历首屏尽快可交互**；「学习 / Docs」与 Demo 字体延后加载。`file://` 双击打开后，进 Docs 仍可读笔记。

### 瓶颈（改前）

| 资源 | 约摸体积 | 问题 |
| --- | --- | --- |
| `index.html` | ~786KB+ | 单文件内联大量 CSS/JS + 全部模态/Demo |
| `docs-data.js` | ~142KB | 页尾**同步**加载，开简历也会解析全部 md |
| Google Fonts | 外链 CSS + 字体 | `<head>` 阻塞；简历主字体实际是系统栈 |
| `jianli-photo.jpg` | ~401KB | LCP 图过大 |

### 已落地

1. **去掉首屏阻塞字体**  
   `<head>` 不再引入 Google Fonts。仅打开依赖 IBM Plex 的 Demo（`demo-ai-teamspace`）时动态注入 stylesheet。

2. **Docs 进入再加载**  
   首屏不引入 `docs-data.js`。首次切到「学习」或 hash 为 `#docs...` 时：
   - `http(s)`：先 `fetch docs-manifest.json`，再按文件拉正文（失败则回退动态加载 `docs-data.js`）
   - `file://`：动态插入 `docs-data.js` 整包（保证本地双击可用）  
   生成脚本仍产出整包，只改**加载时机**，不改生成格式。

3. **证件照**  
   展示仍由 CSS 固定为 `112×148` + `object-fit: cover`（不变形裁切）。  
   **已恢复压缩前原图**（`1824×2241`）。此前用 `sips -z` 强行改像素比例会把脸拉长，已回滚；后续若再压体积，必须**等比缩放**（或先等比再 cover 裁切），禁止直接 `-z` 拉成盒子比例。`<img>` 仍带 `fetchpriority="high"`、`decoding="async"`。

### 刻意不做（控制改动面）

- 不把全部 modal/Demo 拆成独立 chunk（收益大，但回归成本高）
- 不引入 webpack/vite；继续静态 Pages + Actions 生 docs

若还要再压首屏，下一阶段可考虑：modal 放 `<template>` / 外置按需挂载。

### 验收要点

- 冷开简历（`#resume` / 无 hash）：Network **不应**出现 `docs-data.js`；无 Google Fonts 请求
- 点「学习」/ `#docs/...`：侧栏与正文正常；`file://` 下进 Docs 仍可读
- 打开 `demo-ai-teamspace`：IBM Plex 仍正常
