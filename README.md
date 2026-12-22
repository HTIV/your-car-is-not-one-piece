# YOUR CAR IS NOT ONE PIECE

一个**单文件、零构建**的滚动叙事 WebGL 小项目：滚动页面，看一台程序化生成的概念超跑拆解成数万个粒子，再重新组装。

- 直接双击 `index.html` 即可运行，无需安装依赖或启动服务器
- 内置 Three.js r160，离线也能跑（不会因为 CDN 不可用而白屏）
- 车辆由代码按低多边形设计语言生成：楔形低鼻、前唇、翼刀、外露大轮、座舱、尾翼与扩散器
- 支持把自定义 `.glb` 模型拖进页面替换车辆（右下角 `LOAD CAR MODEL`）
- 适配桌面与移动端，带 WebGL 不可用时的降级提示

## 预览

直接用浏览器打开 `index.html` 即可看到完整的滚动拆解效果（无需构建或联网）。

## 交互

| 操作 | 效果 |
| --- | --- |
| 向下滚动 | 推进拆解 / 重组的时间线 |
| 拖入 `.glb` 文件 | 用自己的模型替换程序化车辆 |
| `LOAD CAR MODEL` | 选择本地 `.glb` / `.gltf` 模型 |
| `F` 键 | 翻转模型朝向 |

## 实现说明

整个项目只有一个 `index.html`，包含三段主要内容：

1. **CSS**：滚动驱动布局、sticky 画布、排版与响应式。
2. **内联 Three.js 与加载器源码**：作为断网 / CDN 被墙时的同步兜底；同时尝试从 unpkg、jsDelivr、esm.sh 加载同版本模块。
3. **场景脚本**：程序化车辆网格 → `MeshSurfaceSampler` 采样点云 → 自定义着色器 → 随滚动进度做粒子位移、破碎与重组。

## 本地运行

```bash
# 方式一：直接双击 index.html
# 方式二：起一个静态服务器
python -m http.server 8000
# 打开 http://127.0.0.1:8000
```

部署到 GitHub Pages / Vercel / Netlify / Cloudflare Pages 时，发布目录选择仓库根目录即可，没有构建步骤。

## 第三方依赖

- [Three.js](https://threejs.org/) r160 — MIT License，版权归 Three.js Authors 所有。其源码已内联在 `index.html` 中以保证离线可用。

## License

[MIT](LICENSE)
