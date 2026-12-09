# christmas-tree-v17.6

紫粉配色的圣诞树单页，纯 HTML/CSS/Canvas，无外部依赖。

## 效果

- 由 1500 个光点构成的锥形树体，粒子沿螺旋分布在锥面上，缓慢自转
- 螺旋方向缠绕粉色 / 紫色爱心灯串，随节奏轻微搏动
- 树顶星芒、地面辉光、飘雪、暗角
- 鼠标移动改变旋转视差，点击任意位置放烟花

## 本地查看

直接双击 `index.html`，或：

```bash
python -m http.server 8000
```

## 配色

| 用途 | 色值 |
| --- | --- |
| 主粉 | `#ff6fd8` |
| 浅粉 | `#ff9ee8` |
| 紫罗兰 | `#c86bff` |
| 深紫 | `#a259ff` |
| 背景 | `#12031c` → `#1d0629` |

## 部署

仓库内置 `.github/workflows/deploy-pages.yml`，推送到 `main` 即自动发布到 GitHub Pages。
