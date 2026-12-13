# 🎬 动效类 Skill

> 一句话选型：**做网页交互动效 → GSAP / Framer Motion；复用 AE 动效 → Lottie；交互矢量 → Rive；3D → Spline / Three.js。**

| Skill | 极短介绍 | 适合做什么 | 快速上手 |
|---|---|---|---|
| **GSAP** | JS 动画引擎标杆，复杂时间轴与滚动动效首选 | 落地页滚动叙事、序列动画、SVG 动画 | `gsap.to(el, {x:100, duration:1})`；配 ScrollTrigger 做滚动触发 |
| **Framer Motion** | React 声明式动画库，组件进出场开箱即用 | React 产品 UI、页面转场、手势拖拽 | `<motion.div animate={{opacity:1}} />` |
| **Lottie** | AE 动画导出 JSON，网页/App 轻量播放 | 把设计师的 AE 动效直接搬进产品 | AE 装 Bodymovin 插件导出 JSON → `lottie.loadAnimation()` |
| **Rive** | 交互式矢量动画，状态机驱动 UI 微动效 | 按钮状态、加载动画、可交互角色 | 在 Rive 编辑器做状态机 → 导出 `.riv` → SDK 绑定输入 |
| **CSS Animation** | 浏览器原生关键帧/过渡，零依赖 | hover 反馈、简单过渡、 Loading | `@keyframes` + `transition`；配合 `prefers-reduced-motion` 做无障碍 |
| **Three.js** | WebGL 3D 引擎，空间/粒子/产品展示 | 科技感背景、3D 产品、粒子特效 | Scene + Camera + Renderer 三件套起步 |
| **Motion One** | 轻量现代动画库，体积小性能好 | 对包体积敏感的轻动效场景 | `animate(el, {opacity:1})`，API 简洁 |
| **Blender** | 开源 3D 建模动画，产品级三维动效 | 三维短片、产品渲染、角色动画 | 建模 → 打光 → 关键帧 → Eevee/Cycles 渲染 |
| **After Effects** | 动态图形与合成行业标准 | 片头包装、特效合成、给 Lottie 供源 | 做动效 → Bodymovin 导出给 Lottie / 直接渲染视频 |
| **Spline** | 在线 3D 设计工具，免代码做交互 3D | 快速出 3D 视觉、可嵌入网页 | 浏览器里搭建 → 导出链接或嵌入代码 |

## 选型速记

- **要快、要轻** → CSS Animation / Motion One
- **要复杂编排、要专业** → GSAP
- **React 项目** → Framer Motion
- **设计->开发复用** → Lottie / Rive
- **要 3D** → 快做用 Spline，深度定制用 Three.js，渲染级用 Blender

← 返回[总览](../../README.md)
