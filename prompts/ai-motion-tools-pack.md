# 🎨 提示词包：AI 动效与创意工具（60 秒短视频）

> 主题：**AI 动效与创意工具** —— 用一条 60 秒视频盘点「2026 年最值得上手的 AI 动效/创意工具」。
> 全部提示词**可直接复制**，按 SOP 流程排布：脚本 → 风格锚点 → 分镜素材 → 配音配乐 → 动效包装。
> 用法：先跑「风格锚点」定视觉基调，后面所有素材都拿它做参考，保证全片统一。

---

## ② 选题脚本（60 秒 · 3 钩子结构）

按 SOP 提示词骨架生成，可直接拿去喂给大模型微调：

```
你是前沿科技内容创作者。围绕【2026 年最值得上手的 AI 动效与创意工具】写一条 60 秒短视频脚本：
1. 开头 3 秒钩子（制造好奇/反差）：「以前做一条动效要 3 天，现在只要 3 分钟——靠的是这 3 个 AI 工具」
2. 3 个核心信息点，每点一句话讲清：
   - 出图：Midjourney / FLUX —— 一句话出概念图
   - 出视频：可灵 / 海螺 —— 图片直接变运镜镜头
   - 做动效：GSAP + Lottie —— 让界面动起来的两把利器
3. 结尾一句行动号召：「收藏这条，下期教你怎么把它们串成一条流水线」
要求：口语化、有画面感、每句用【】标注需要的素材类型（图/视频/动效）。
```

**成片口播稿（可直接配音）：**

```
以前做一条动效要 3 天，现在只要 3 分钟。
第一个，出图神器 Midjourney，一句话就能生成概念级封面。
第二个，可灵和海螺，把静态图直接变成有运镜的视频镜头。
第三个，GSAP 加 Lottie，让你的界面真正动起来。
三个工具串起来，就是一条完整的创作流水线。
收藏这条，下期我教你具体怎么搭。
```

---

## ③ 风格锚点图（先定基调 · 全片统一）

**用途**：先出这一张，后面出图/出片都用它做 reference（MJ 的 `--cref` / 图生视频的首帧），避免风格跳戏。

**Midjourney（英文提示词 · 复制即用）：**
```
/imagine prompt: A sleek futuristic creative studio, holographic AI interfaces floating in mid-air, flowing particle trails and neon cyan-magenta light ribbons, glossy dark surface, cinematic volumetric lighting, ultra-detailed, sci-fi tech aesthetic, shallow depth of field --ar 16:9 --style raw --v 6 --s 250
```

**FLUX（写实细节版 · 通过 ComfyUI / API）：**
```
A close-up of a translucent glass panel showing abstract motion-design waveforms, glowing gradient mesh of cyan and violet, soft studio reflections, hyper-realistic rendering, clean minimal composition, 8k, cinematic --aspect_ratio 16:9
```

> 记下你觉得最满意那张的 seed，后续固定 seed 微调，风格最稳。

---

## ③ 分镜素材（按 SOP 分镜表）

| 镜号 | 画面描述 | 时长 | 素材工具 |
|---|---|---|---|
| 1 | 钩子：时间从 3 天压缩到 3 分钟的视觉冲击 | 3s | Sora / 可灵 |
| 2 | 出图：文字变概念图的瞬间 | 8s | 可灵（图生视频） |
| 3 | 出视频：静态图长出运镜 | 10s | Luma / 海螺 |
| 4 | 动效：界面元素依次弹入 | 10s | GSAP + 录屏 |
| 5 | 收尾：三个工具汇聚成流水线 | 8s | Pika 特效 |

### 镜头 1 · 钩子（Sora）
```
A digital countdown rapidly compressing from "3 DAYS" to "3 MINUTES", glowing typography dissolving into flowing light particles, dark futuristic background, dramatic cinematic zoom, high contrast, 16:9
```

### 镜头 2 · 文字变图（可灵 · 图生视频，上传风格锚点图做首帧）
```
首帧：上传「风格锚点图」
运镜描述：光带从左向右扫过，界面元素从虚化到清晰逐渐浮现，轻微推进镜头，流畅顺滑
```

### 镜头 3 · 图生动效（Luma Dream Machine · 让静态图动起来）
```
上传上一步生成的工具封面图
动作描述：Gentle camera push-in, glowing particles drifting upward, holographic panels subtly rotating, neon lights pulsing, smooth cinematic motion
```

### 镜头 5 · 汇聚特效（Pika）
```
Three glowing tool icons converging into a single glowing pipeline, energy trails, particle burst at the center, dark background, neon cyan and magenta, satisfying motion, 16:9
```

---

## ③ 配音与配乐

**ElevenLabs（口播配音 · 选中文音色如「晓晓」，粘贴上面的口播稿即可）。**
参数建议：Stability 45%（自然停顿）、Similarity 75%、语速 1.05x，节奏更利落。

**Suno（BGM · 复制自定义模式歌词框）：**
```
[Genre: upbeat future bass, tech product demo, 60 seconds]
[Mood: energetic, clean, motivating, precise]
[Instruments: crisp synth plucks, deep sub bass, light electronic drums, subtle whoosh transitions]
[Structure: intro 3s hook -> verse build 20s -> drop 20s -> outro 17s]
No vocals, instrumental only, modern tech vibe.
```

---

## ④ 动效包装（GSAP + Lottie）

脚本片段（界面元素依次弹入，可直接用于你的 Demo 页面）：

```javascript
// GSAP 时间轴：标题 → 三个工具卡片 → CTA 依次入场
gsap.timeline({ defaults: { ease: "back.out(1.7)" } })
  .from(".headline", { y: 40, opacity: 0, duration: 0.6 })
  .from(".tool-card", { y: 30, opacity: 0, stagger: 0.15, duration: 0.5 }, "-=0.2")
  .from(".cta", { scale: 0.8, opacity: 0, duration: 0.4 }, "-=0.1");

// 配一个 Lottie 加载动画点缀（AE 导出 JSON 后）
lottie.loadAnimation({
  container: document.getElementById("loader"),
  renderer: "svg",
  loop: true,
  animationData: loaderJson
});
```

---

## ⑤ 发布 · 一稿多平台

| 平台 | 画幅 | 标题思路 |
|---|---|---|
| 抖音 / 视频号 | 9:16 | 「3 天变 3 分钟，这 3 个 AI 工具封神」 |
| B 站 | 16:9 | 「2026 AI 动效工具横评：从出图到成片全流程」 |
| 小红书 | 3:4 | 「设计师必存！AI 动效工具清单🔥」 |

> 同一成片，改封面比例 + 标题即可，不用重做内容。

---

*本提示词包遵循本仓库 [WORKFLOW.md](../WORKFLOW.md) 的 SOP。复制任意代码块即可使用，建议在对应工具里按实际效果微调参数。*
