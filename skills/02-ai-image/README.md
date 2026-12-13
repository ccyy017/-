# 🖼️ AI 图片类 Skill

> 一句话选型：**要审美看 Midjourney；要可控+本地跑用 SD/FLUX；要带文字用 Ideogram；要矢量图标用 Recraft。**

| Skill | 极短介绍 | 适合做什么 | 快速上手 |
|---|---|---|---|
| **Midjourney** | 高审美概念图与风格化出图，封面首选 | 概念图、艺术海报、风格探索 | `/imagine prompt: ... --ar 16:9 --style raw` |
| **Stable Diffusion** | 开源本地出图，可控性最强、生态最全 | 批量出图、LoRA 微调、ControlNet 控构图 | WebUI / ComfyUI 部署，配 LoRA + ControlNet |
| **FLUX** | 高画质与文字渲染的新一代开源模型 | 写实图、带文字的海报、细节丰富场景 | 通过 ComfyUI 或官方 API 调用 |
| **GPT Image / DALL·E** | 与对话集成，语义理解与指令遵循强 | 按长描述精准出图、局部改图 | 直接在 ChatGPT 里描述需求 |
| **ComfyUI** | 节点式 SD 工作流，复杂出图流程编排 | 可复用的出图流水线、多模型串联 | 拖拽节点连流程，保存 workflow 复用 |
| **Adobe Firefly** | 商用安全，与 PS 生态深度集成 | 商业海报、生成式填充、素材扩展 | PS 内直接用「生成式填充」 |
| **Leonardo.ai** | 游戏/概念美术向，风格模板丰富 | 游戏素材、角色设定、场景概念 | 选预设模型 + 风格，调引导强度 |
| **Recraft** | 矢量与图标出图，品牌设计友好 | Logo、图标、插画、可缩放矢量 | 选 Vector 模式出 SVG |
| **Ideogram** | 文字渲染强，海报/Banner 友好 | 带中文/英文标题的海报、Slogan 图 | 描述里用引号写明要渲染的文字 |

## 出图通用套路

1. **先定风格锚点**：出 1 张满意的图，后续都用 `--sref` / 参考图保持统一。
2. **提示词结构**：`主体 + 环境 + 光线 + 镜头 + 风格 + 画幅`。
3. **带文字** → Ideogram / FLUX / GPT Image；**要商用授权** → Firefly。
4. **批量+可控** → SD + ComfyUI，把流程存成模板反复用。

← 返回[总览](../../README.md)
