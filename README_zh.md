# [UI UX Pro Max](https://uupm.cc)

[English](README.md) | 简体中文
 
<p align="center">
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases"><img src="https://img.shields.io/github/v/release/nextlevelbuilder/ui-ux-pro-max-skill?style=for-the-badge&color=blue" alt="GitHub Release"></a>
  <img src="https://img.shields.io/badge/reasoning_rules-161-green?style=for-the-badge" alt="161 Reasoning Rules">
  <img src="https://img.shields.io/badge/UI_styles-67-purple?style=for-the-badge" alt="67 UI Styles">
  <img src="https://img.shields.io/badge/python-3.x-yellow?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x">
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/LICENSE"><img src="https://img.shields.io/github/license/nextlevelbuilder/ui-ux-pro-max-skill?style=for-the-badge&color=green" alt="License"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/uipro-cli"><img src="https://img.shields.io/npm/v/uipro-cli?style=flat-square&logo=npm&label=CLI" alt="npm"></a>
  <a href="https://www.npmjs.com/package/uipro-cli"><img src="https://img.shields.io/npm/dm/uipro-cli?style=flat-square&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/stargazers"><img src="https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&logo=github" alt="GitHub stars"></a>
  <a href="https://paypal.me/uiuxpromax"><img src="https://img.shields.io/badge/PayPal-Support%20Development-00457C?style=flat-square&logo=paypal&logoColor=white" alt="PayPal"></a>
</p>

这是一个为多平台和框架构建专业 UI/UX 提供设计智能的 AI Skill。

<p align="center">
  <a href="https://uupm.cc">
    <img src="screenshots/website.png" alt="UI UX Pro Max" width="800">
  </a>
</p>

<p align="center">
  <b>如果您觉得本项目有用，请考虑支持我们的开发：</b><br><br>
  <a href="https://paypal.me/uiuxpromax"><img src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="PayPal Donate"></a>
</p>

<p align="center">
  <i>其他项目</i><br>
  <a href="https://nextlevelbuilder.io">NextLevelBuilder.io</a> | <a href="https://goclaw.sh">GoClaw.sh</a> | <a href="https://claudekit.cc">ClaudeKit.cc</a> | <a href="https://tose.sh">TOSE.sh</a>
</p>

## v2.0 更新内容

### 智能设计系统生成

v2.0 的旗舰功能是 **设计系统生成器** - 一个由 AI 驱动的推理引擎，它能分析您的项目需求并在几秒钟内生成一个完整、定制的设计系统。

```
+----------------------------------------------------------------------------------------+
|  TARGET: Serenity Spa - RECOMMENDED DESIGN SYSTEM                                      |
+----------------------------------------------------------------------------------------+
|                                                                                        |
|  PATTERN: Hero-Centric + Social Proof                                                  |
|     Conversion: Emotion-driven with trust elements                                     |
|     CTA: Above fold, repeated after testimonials                                       |
|     Sections:                                                                          |
|       1. Hero                                                                          |
|       2. Services                                                                      |
|       3. Testimonials                                                                  |
|       4. Booking                                                                       |
|       5. Contact                                                                       |
|                                                                                        |
|  STYLE: Soft UI Evolution                                                              |
|     Keywords: Soft shadows, subtle depth, calming, premium feel, organic shapes        |
|     Best For: Wellness, beauty, lifestyle brands, premium services                     |
|     Performance: Excellent | Accessibility: WCAG AA                                    |
|                                                                                        |
|  COLORS:                                                                               |
|     Primary:    #E8B4B8 (Soft Pink)                                                    |
|     Secondary:  #A8D5BA (Sage Green)                                                   |
|     CTA:        #D4AF37 (Gold)                                                         |
|     Background: #FFF5F5 (Warm White)                                                   |
|     Text:       #2D3436 (Charcoal)                                                     |
|     Notes: Calming palette with gold accents for luxury feel                           |
|                                                                                        |
|  TYPOGRAPHY: Cormorant Garamond / Montserrat                                           |
|     Mood: Elegant, calming, sophisticated                                              |
|     Best For: Luxury brands, wellness, beauty, editorial                               |
|     Google Fonts: https://fonts.google.com/share?selection.family=...                  |
|                                                                                        |
|  KEY EFFECTS:                                                                          |
|     Soft shadows + Smooth transitions (200-300ms) + Gentle hover states                |
|                                                                                        |
|  AVOID (Anti-patterns):                                                                |
|     Bright neon colors + Harsh animations + Dark mode + AI purple/pink gradients       |
|                                                                                        |
|  PRE-DELIVERY CHECKLIST:                                                               |
|     [ ] No emojis as icons (use SVG: Heroicons/Lucide)                                 |
|     [ ] cursor-pointer on all clickable elements                                       |
|     [ ] Hover states with smooth transitions (150-300ms)                               |
|     [ ] Light mode: text contrast 4.5:1 minimum                                        |
|     [ ] Focus states visible for keyboard nav                                          |
|     [ ] prefers-reduced-motion respected                                               |
|     [ ] Responsive: 375px, 768px, 1024px, 1440px                                       |
|                                                                                        |
+----------------------------------------------------------------------------------------+
```

### 设计系统生成原理

```
┌─────────────────────────────────────────────────────────────────┐
│  1. 用户请求 (USER REQUEST)                                     │
│     "Build a landing page for my beauty spa"                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. 多领域搜索 (MULTI-DOMAIN SEARCH) (5 个并行搜索)             │
│     • 产品类型匹配 (161 种类别)                                 │
│     • 风格推荐 (67 种风格)                                      │
│     • 配色方案选择 (161 种调色板)                               │
│     • 落地页模式 (24 种模式)                                    │
│     • 字体搭配 (57 种字体组合)                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. 推理引擎 (REASONING ENGINE)                                 │
│     • 匹配产品 → UI 类别规则                                    │
│     • 应用风格优先级 (BM25 排名)                                │
│     • 过滤行业反模式                                            │
│     • 处理决策规则 (JSON 条件)                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. 完整设计系统输出 (COMPLETE DESIGN SYSTEM OUTPUT)            │
│     模式 + 风格 + 配色 + 字体排版 + 交互效果                    │
│     + 需避免的反模式 + 交付前检查清单                           │
└─────────────────────────────────────────────────────────────────┘
```

### 161 种特定行业的推理规则

推理引擎包含以下专业规则：

| 类别 | 示例 |
|----------|----------|
| **科技与 SaaS** | SaaS, 微型 SaaS, B2B 服务, 开发者工具 / IDE, AI/聊天机器人平台, 网络安全平台 |
| **金融** | 金融科技/加密货币, 银行, 保险, 个人财务追踪, 发票与计费工具 |
| **医疗健康** | 医疗诊所, 药房, 牙科, 兽医, 心理健康, 用药提醒 |
| **电子商务** | 综合电商, 奢侈品, P2P 市场, 盲盒订阅, 外卖配送 |
| **服务业** | 美容/SPA, 餐厅, 酒店, 法律, 家政服务, 预订与预约 |
| **创意类** | 作品集, 代理机构, 摄影, 游戏, 音乐流媒体, 照片/视频编辑器 |
| **生活方式** | 习惯追踪, 菜谱与烹饪, 冥想, 天气, 日记, 情绪追踪 |
| **新兴科技** | Web3/NFT, 空间计算, 量子计算, 自动无人机机队 |

每条规则包括：
- **推荐模式 (Recommended Pattern)** - 落地页结构
- **风格优先级 (Style Priority)** - 最佳匹配 UI 风格
- **色彩情绪 (Color Mood)** - 行业适宜的调色板
- **字体情绪 (Typography Mood)** - 字体性格匹配
- **核心交互 (Key Effects)** - 动画与交互效果
- **反模式 (Anti-Patterns)** - 必须避免的做法（例如：银行业需避免“AI紫/粉渐变”）

## 核心特性

- **67 种 UI 风格** - 玻璃拟态 (Glassmorphism)、黏土拟态 (Claymorphism)、极简主义、粗野主义、新拟态、Bento 网格、深色模式、AI 原生 UI 等等
- **161 种调色板** - 与 161 种产品类型一对一对齐的特定行业调色板
- **57 种字体搭配** - 精选的排版组合及 Google Fonts 引入
- **25 种图表类型** - 仪表板和数据分析的可视化建议
- **15 种技术栈** - React, Next.js, Astro, Vue, Nuxt.js, Nuxt UI, Svelte, SwiftUI, React Native, Flutter, HTML+Tailwind, shadcn/ui, Jetpack Compose, Angular, Laravel
- **99 条 UX 准则** - 最佳实践、反模式以及无障碍准则
- **161 条推理规则** - 特定行业的设计系统生成 (v2.0 新增)

### 可用风格 (67 种)

<details>
<summary><b>通用风格 (49 种)</b></summary>

| # | 风格 | 最佳适用场景 |
|---|-------|----------|
| 1 | 极简主义与瑞士风格 (Minimalism & Swiss Style) | 企业应用，仪表盘，文档 |
| 2 | 新拟态 (Neumorphism) | 健康/健身应用，冥想平台 |
| 3 | 玻璃拟态 (Glassmorphism) | 现代 SaaS，金融仪表盘 |
| 4 | 粗野主义 (Brutalism) | 设计作品集，艺术项目 |
| 5 | 3D与超写实 (3D & Hyperrealism) | 游戏，产品展示，沉浸式体验 |
| 6 | 活力色块 (Vibrant & Block-based) | 初创公司，创意机构，游戏 |
| 7 | 深色模式/OLED (Dark Mode) | 夜间应用，编程平台 |
| 8 | 无障碍与伦理设计 (Accessible & Ethical) | 政府，医疗，教育 |
| 9 | 黏土拟态 (Claymorphism) | 教育应用，儿童应用，SaaS |
| 10 | 极光 UI (Aurora UI) | 现代 SaaS，创意机构 |
| 11 | 复古未来主义 (Retro-Futurism) | 游戏，娱乐，音乐平台 |
| 12 | 扁平化设计 (Flat Design) | Web 应用，移动应用，初创公司 MVP |
| 13 | 拟物化 (Skeuomorphism) | 传统应用，游戏，高端产品 |
| 14 | 液态玻璃 (Liquid Glass) | 高端 SaaS，高端电子商务 |
| 15 | 动效驱动 (Motion-Driven) | 作品集网站，叙事平台 |
| 16 | 微交互 (Micro-interactions) | 移动应用，触摸屏 UI |
| 17 | 包容性设计 (Inclusive Design) | 公共服务，教育，医疗 |
| 18 | 零界面 (Zero Interface) | 语音助手，AI 平台 |
| 19 | 柔和 UI 进化 (Soft UI Evolution) | 现代企业应用，SaaS |
| 20 | 新粗野主义 (Neubrutalism) | Z世代品牌，初创公司，Figma 风格 |
| 21 | Bento 网格 (Bento Box Grid) | 仪表盘，产品页面，作品集 |
| 22 | Y2K 美学 (Y2K Aesthetic) | 时尚品牌，音乐，Z 世代 |
| 23 | 赛博朋克 UI (Cyberpunk UI) | 游戏，科技产品，加密应用 |
| 24 | 有机/亲生物设计 (Organic Biophilic) | 健身应用，可持续性品牌 |
| 25 | AI 原生 UI (AI-Native UI) | AI 产品，聊天机器人，Copilot |
| 26 | 孟菲斯设计 (Memphis Design) | 创意机构，音乐，年轻品牌 |
| 27 | 蒸汽波 (Vaporwave) | 音乐平台，游戏，作品集 |
| 28 | 维度分层 (Dimensional Layering) | 仪表盘，卡片布局，模态框 |
| 29 | 夸张极简主义 (Exaggerated Minimalism) | 时尚，建筑，作品集 |
| 30 | 动态排版 (Kinetic Typography) | Hero 区域，营销网站 |
| 31 | 视差叙事 (Parallax Storytelling) | 品牌叙事，产品发布 |
| 32 | 瑞士现代主义 2.0 (Swiss Modernism 2.0) | 企业网站，建筑，编辑排版 |
| 33 | HUD / 科幻 UI (HUD / Sci-Fi FUI) | 科幻游戏，太空科技，网络安全 |
| 34 | 像素艺术 (Pixel Art) | 独立游戏，复古工具，创意 |
| 35 | Bento 网格系统 (Bento Grids) | 产品特性，仪表盘，个人网站 |
| 36 | 空间 UI (Spatial UI / VisionOS) | 空间计算应用，VR/AR |
| 37 | 电子墨水/纸张 (E-Ink / Paper) | 阅读应用，数字报纸 |
| 38 | Z世代混乱/极繁主义 (Gen Z Chaos / Maximalism) | Z 世代生活方式，音乐艺术家 |
| 39 | 仿生/有机 2.0 (Biomimetic / Organic 2.0) | 可持续科技，生物技术，健康 |
| 40 | 反修饰/原生态美学 (Anti-Polish / Raw Aesthetic) | 创意作品集，艺术家网站 |
| 41 | 触觉数字/可变形 UI (Tactile Digital / Deformable UI) | 现代移动应用，好玩的品牌 |
| 42 | 自然提炼 (Nature Distilled) | 健身品牌，可持续产品 |
| 43 | 交互式光标设计 (Interactive Cursor Design) | 创意作品集，交互设计 |
| 44 | 语音优先多模态 (Voice-First Multimodal) | 语音助手，无障碍应用 |
| 45 | 3D 产品预览 (3D Product Preview) | 电子商务，家具，时尚 |
| 46 | 渐变网格/极光进化 (Gradient Mesh / Aurora Evolved) | Hero 区域，背景，创意 |
| 47 | 编辑网格/杂志 (Editorial Grid / Magazine) | 新闻网站，博客，杂志 |
| 48 | 色差/RGB 分离 (Chromatic Aberration / RGB Split) | 音乐平台，游戏，科技 |
| 49 | 复古模拟/复古胶片 (Vintage Analog / Retro Film) | 摄影，音乐/黑胶唱片品牌 |

</details>

<details>
<summary><b>落地页风格 (8 种)</b></summary>

| # | 风格 | 最佳适用场景 |
|---|-------|----------|
| 1 | 英雄区为主导 (Hero-Centric Design) | 视觉识别强烈的商品 |
| 2 | 转化率优化 (Conversion-Optimized) | 销售页面，潜在客户收集 |
| 3 | 特性展示 (Feature-Rich Showcase) | SaaS，复杂产品 |
| 4 | 极简与直接 (Minimal & Direct) | 简单的产品或应用 |
| 5 | 社会认同导向 (Social Proof-Focused) | 服务业，B2C 产品 |
| 6 | 交互式产品演示 (Interactive Product Demo) | 软件工具 |
| 7 | 信任与权威 (Trust & Authority) | B2B，企业级服务，咨询 |
| 8 | 叙事驱动 (Storytelling-Driven) | 品牌，机构，非盈利组织 |

</details>

<details>
<summary><b>BI/分析仪表盘风格 (10 种)</b></summary>

| # | 风格 | 最佳适用场景 |
|---|-------|----------|
| 1 | 数据密集型仪表盘 (Data-Dense Dashboard) | 复杂数据分析 |
| 2 | 热力图风格 (Heat Map & Heatmap Style) | 地理/行为数据分析 |
| 3 | 高管仪表盘 (Executive Dashboard) | C级别高管简报 |
| 4 | 实时监控 (Real-Time Monitoring) | 运营，DevOps |
| 5 | 深度钻取分析 (Drill-Down Analytics) | 详细数据探索 |
| 6 | 对比分析仪表盘 (Comparative Analysis Dashboard) | 并排数据对比 |
| 7 | 预测分析 (Predictive Analytics) | 预测，机器学习洞察 |
| 8 | 用户行为分析 (User Behavior Analytics) | UX 研究，产品分析 |
| 9 | 财务仪表盘 (Financial Dashboard) | 财务，会计 |
| 10 | 销售智能仪表盘 (Sales Intelligence Dashboard) | 销售团队，CRM |

</details>

## 安装

### 使用 Claude Marketplace (Claude Code)

通过以下两条命令直接在 Claude Code 中安装：

```bash
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### 使用 CLI (推荐)

```bash
# 全局安装 CLI
npm install -g uipro-cli

# 进入你的项目目录
cd /path/to/your/project

# 为你的 AI 助手初始化
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai windsurf    # Windsurf
uipro init --ai antigravity # Antigravity
uipro init --ai copilot     # GitHub Copilot
uipro init --ai kiro        # Kiro
uipro init --ai codex       # Codex CLI
uipro init --ai qoder       # Qoder
uipro init --ai roocode     # Roo Code
uipro init --ai gemini      # Gemini CLI
uipro init --ai trae        # Trae
uipro init --ai opencode    # OpenCode
uipro init --ai continue    # Continue
uipro init --ai codebuddy   # CodeBuddy
uipro init --ai droid       # Droid (Factory)
uipro init --ai kilocode    # KiloCode
uipro init --ai warp        # Warp
uipro init --ai augment     # Augment
uipro init --ai all         # 支持所有助手
```

### 全局安装 (适用于所有项目)

```bash
uipro init --ai claude --global   # 安装到 ~/.claude/skills/
uipro init --ai cursor --global   # 安装到 ~/.cursor/skills/
```

### 其他 CLI 命令

```bash
uipro versions              # 列出可用版本
uipro update                # 更新到最新版本
uipro init --offline        # 跳过 GitHub 下载，使用内置资源
uipro uninstall             # 移除技能 (自动检测平台)
uipro uninstall --ai claude # 移除特定平台
uipro uninstall --global    # 从全局安装中移除
```

## 环境要求

搜索脚本需要 Python 3.x 环境。

```bash
# 检查是否安装了 Python
python3 --version

# macOS
brew install python3

# Ubuntu/Debian
sudo apt update && sudo apt install python3

# Windows
winget install Python.Python.3.12
```

## 使用方法

### 技能模式 (自动激活)

**支持的平台:** Claude Code, Cursor, Windsurf, Antigravity, Codex CLI, Continue, Gemini CLI, OpenCode, Qoder, CodeBuddy, Droid (Factory), KiloCode, Warp, Augment

当您请求 UI/UX 相关工作时，技能会自动激活。只需自然地聊天：

```
Build a landing page for my SaaS product
(为我的 SaaS 产品构建一个落地页)
```

> **Trae**: 首先切换到 **SOLO** 模式。技能会在 UI/UX 请求时自动激活。

### 工作流模式 (斜杠命令)

**支持的平台:** Kiro, GitHub Copilot, Roo Code, KiloCode

使用斜杠命令调用该技能：

```
/ui-ux-pro-max Build a landing page for my SaaS product
```

### 示例提示词

```
Build a landing page for my SaaS product (为我的 SaaS 产品构建一个落地页)

Create a dashboard for healthcare analytics (为医疗数据分析创建一个仪表盘)

Design a portfolio website with dark mode (设计一个支持深色模式的个人作品集网站)

Make a mobile app UI for e-commerce (制作一个电商的移动端 UI)

Build a fintech banking app with dark theme (构建一个深色主题的金融科技银行应用)
```

### 它是如何工作的？

1. **您提出请求** - 请求任何 UI/UX 任务（构建、设计、创建、实现、审查、修复、改进）
2. **生成设计系统** - AI 自动使用推理引擎生成完整的设计系统
3. **智能推荐** - 根据您的产品类型和要求，找到最佳匹配的风格、颜色和字体
4. **代码生成** - 使用正确的颜色、字体、间距和最佳实践实现 UI
5. **交付前检查** - 对照常见的 UI/UX 反模式进行验证

### 支持的技术栈

该技能为以下技术栈提供特定指南：

| 类别 | 技术栈 |
|----------|--------|
| **Web (HTML)** | HTML + Tailwind (默认) |
| **React 生态** | React, Next.js, shadcn/ui |
| **Vue 生态** | Vue, Nuxt.js, Nuxt UI |
| **Angular** | Angular |
| **PHP** | Laravel (Blade, Livewire, Inertia.js) |
| **其他 Web** | Svelte, Astro |
| **iOS** | SwiftUI |
| **Android** | Jetpack Compose |
| **跨平台** | React Native, Flutter |

只需在提示中提及您首选的技术栈，或让其默认为 HTML + Tailwind。

## 设计系统命令 (高级)

要直接访问设计系统生成器：

> 注意：如果您通过 Continue 安装，请在以下命令中将 `.claude/skills/` 替换为 `.continue/skills/`。对于 Droid (Factory)，请使用 `.factory/skills/`。

```bash
# 生成设计系统并输出 ASCII
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"

# 生成并输出 Markdown 格式
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "fintech banking" --design-system -f markdown

# 按特定领域搜索
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "glassmorphism" --domain style
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "elegant serif" --domain typography
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "dashboard" --domain chart

# 特定技术栈的准则
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "form validation" --stack react
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "responsive layout" --stack html-tailwind
```

### 持久化设计系统 (主配置 + 覆盖模式)

将您的设计系统保存到文件中，以便在会话间进行**层级检索**：

```bash
# 生成并持久化至 design-system/MASTER.md
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp"

# 同时也创建一个特定页面的覆盖文件
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp" --page "dashboard"
```

这会创建如下的 `design-system/` 文件夹结构：

```
design-system/
├── MASTER.md           # 全局事实源 (颜色, 字体, 间距, 组件)
└── pages/
    └── dashboard.md    # 特定页面的覆盖 (仅存放与主配置有偏差的内容)
```

**层级检索的工作原理：**
1. 当构建特定页面（例如“结算页”）时，首先检查 `design-system/pages/checkout.md`
2. 如果页面文件存在，其规则将**覆盖**主文件 (`MASTER.md`) 的规则
3. 如果不存在，则完全使用 `design-system/MASTER.md`

**结合上下文的检索提示词：**
```
I am building the [Page Name] page. Please read design-system/MASTER.md.
Also check if design-system/pages/[page-name].md exists.
If the page file exists, prioritize its rules.
If not, use the Master rules exclusively.
Now, generate the code...
```

## 架构与贡献

### 面向用户

代码库已重构为使用**基于模板的生成系统**。所有特定平台的文件（`.cursor/`, `.windsurf/`, `.kiro/`, `.factory/` 等）现在均由 CLI 动态生成。

**始终使用 CLI 进行安装：**

```bash
npm install -g uipro-cli
uipro init --ai <platform>
```

这确保您获得适用于您的 AI 助手的最新模板和正确的文件结构。

### 面向贡献者

如果您想为本项目做出贡献：

```bash
# 1. 克隆仓库
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cd ui-ux-pro-max-skill

# 2. 了解结构
src/ui-ux-pro-max/           # 事实源 (数据, 脚本, 模板)
cli/                         # CLI 安装程序 (从模板生成文件)
.claude/                     # 针对 Claude Code skill 的本地开发/测试
.factory/                    # 针对 Droid (Factory) skill 的本地开发/测试

# 3. 在 src/ui-ux-pro-max/ 中进行修改
# - data/*.csv              → 数据库文件
# - scripts/*.py            → 搜索引擎 & 设计系统
# - templates/              → 特定平台的模板

# 4. 同步至 CLI 并进行本地测试
cp -r src/ui-ux-pro-max/data/* cli/assets/data/
cp -r src/ui-ux-pro-max/scripts/* cli/assets/scripts/
cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/

# 5. 构建并测试 CLI
cd cli && bun run build
node dist/index.js init --ai claude --offline  # 在临时文件夹中测试

# 6. 创建 PR (请勿直接推送到 main 分支)
git checkout -b feat/your-feature
git commit -m "feat: description"
git push -u origin feat/your-feature
gh pr create
```

详细的开发准则请参阅 [CLAUDE.md](CLAUDE.md)。

## 更新日志 (Changelog)

有关新功能和版本历史的详细信息，请参阅 [CHANGELOG.md](CHANGELOG.md)。

## Star 历史记录

[![Star History Chart](https://api.star-history.com/svg?repos=nextlevelbuilder/ui-ux-pro-max-skill&type=Date)](https://star-history.com/#nextlevelbuilder/ui-ux-pro-max-skill&Date)

## 许可协议

本项目基于 [MIT 许可协议](LICENSE) 开源。
