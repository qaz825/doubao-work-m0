<div align="center">

<img src="docs/banner.svg" alt="豆包工作台 · M0 主控" width="100%" />

<br/>

<a href="https://qaz825.github.io/doubao-work-m0/"><img src="https://img.shields.io/badge/▶_在线体验-GitHub_Pages-ff8a4c?style=for-the-badge&labelColor=0b0e17" alt="在线体验" /></a>
<img src="https://img.shields.io/badge/单文件-HTML-ffc46b?style=for-the-badge&labelColor=0b0e17" alt="单文件 HTML" />
<img src="https://img.shields.io/badge/零依赖-Canvas_2D-63e6d4?style=for-the-badge&labelColor=0b0e17" alt="零依赖 Canvas 2D" />
<img src="https://img.shields.io/badge/License-MIT-f5efe4?style=for-the-badge&labelColor=0b0e17" alt="MIT License" />

<p><em>一场属于 AI 工作台的「开机仪式」：光点自四方卷入，聚成四芒星核；<br/>屏幕亮起后，极光色团、丝波、星网在暗夜里持续流动。</em></p>

</div>

---

## ✦ 这是什么

**豆包工作台 · M0 主控** 是一份为 AI 工作台设计的视觉概念稿，全部动画由浏览器原生 Canvas 2D 实时绘制，**一个 HTML 文件、零构建、零第三方库**。

它由两幕组成：

| 幕 | 名称 | 关键词 |
| --- | --- | --- |
| 开场 | **星核聚形** · 开机动画 | 540+ 发光粒子、螺旋内卷、四芒星核、双椭圆轨道、曝光转场 |
| 主 scene | **极光流场** · 主界面背景 | 6 组极光色团、6 层丝波、漂移星网、跟随光斑、玻璃拟态工作台 |

> 在线体验：**<https://qaz825.github.io/doubao-work-m0/>**

---

## 🎬 第一幕 · 开机动画「星核聚形」

时间线由 `requestAnimationFrame` 驱动，全程约 6.2 秒：

| 时间 | 阶段 | 发生了什么 |
| --- | --- | --- |
| 0.0 – 0.6s | **点火** | 画面中央亮起一颗暖白核心光点，带呼吸式光晕 |
| 0.3 – 2.3s | **粒子卷吸** | 540+ 光点从屏幕四周沿螺旋轨迹向内收束，暖白 / 琥珀 / 橙红 / 少量青色错落分布 |
| 2.3 – 3.2s | **星核成形** | 粒子按四芒星参数方程落位，外围浮现分段断环，品牌字标由模糊到清晰 |
| 2.3 – 5.2s | **轨道运转** | 两条椭圆轨道以不同角速度反向旋转，各带一颗发光卫星；外圈细虚线环缓慢逆向转动；终端式日志逐行点亮，进度条推进 |
| 5.2 – 6.2s | **曝光转场** | 星核向外扩散，暖色径向光爆开，主界面由虚到实浮出 |

**细节**

- 粒子运动采用：极坐标下 `半径线性收敛 + 角度随 (1-easeOutQuart) 回正`，所以每颗粒子都以不同的旋臂卷进目标点，而不是直线飞行。
- 聚形后仍保留 ±2px 的呼吸抖动与独立闪烁频率，星核是「活的」。
- 点击任意处即可跳过；主界面右上角「重播开机」可随时重放，重播时会强制重排以重启 CSS 过渡。
- 移动端自动降低粒子密度与星核半径，保持 60fps。

---

## 🌌 第二幕 · 主界面背景「极光流场」

背景不是一张图，而是四层实时绘制的叠加态（`globalCompositeOperation = 'lighter'`）：

1. **极光色团** — 6 团预渲染径向渐变精灵（橙 / 琥珀 / 青 / 靛蓝 / 紫 / 玫红），各自按利萨如轨迹缓慢游走、缩放、明灭，叠加出流动的极光与胶片感暗角。
2. **光丝波纹** — 6 层正弦丝带横贯下半屏，双频叠加 + 两端包络收拢，像极光垂落的丝弦缓慢起伏。
3. **星点星网** — 34–86 颗星点缓慢漂移，距离阈值内自动连线，形成若隐若现的星座网络；每颗星有独立呼吸节律，较亮的星带柔光晕。
4. **跟随光斑** — 一枚大半径暖色光斑 lerp 跟随鼠标（并叠加轻微自动漂移），为玻璃卡片打上流动的底光。

**工作台界面**

- 玻璃拟态：`backdrop-filter: blur()` + 1px 高光描边 + 顶部内阴影
- 实时时钟与按时段变化的问候语（早上好 / 上午好 / 中午好 / 下午好 / 晚上好 / 夜深了）
- 左侧导航切换时，顶部状态胶囊同步更新
- 点选快捷指令或四张入口卡片，会把示例任务填入指令栏
- 提交指令后，弹出模拟编排回执：`理解意图 → 拆解步骤 → 匹配技能 → 调度工具 → 推演校验` 逐拍轮转
- 页脚「动态渲染中」均衡器条持续跳动
- 全响应式：窄屏下侧栏变为底部导航，卡片折成 2 列

---

## 🧩 技术要点

```mermaid
flowchart LR
  A[启动] --> B[开机层 Canvas<br/>星核聚形]
  B -->|5.2s 曝光转场| C[主界面 Canvas<br/>极光流场]
  B -.->|点击跳过 / 重播| B
  C --> D[玻璃拟态 UI 层]
  D --> E[指令编排回执 / 导航 / 时钟]
```

- **零依赖**：只有一个内联 `script`，无 React / Vue / 构建工具；字体走公共镜像并保留完整系统回退栈。
- **预渲染精灵**：粒子与极光都预先烘焙成离屏 Canvas 贴图，每帧只做 `drawImage`，避免大量逐帧阴影/渐变计算。
- **高分屏适配**：DPR 最高按 2 倍采样；resize 后重建粒子与网格。
- **省电**：开机动画离场后自动停掉自己的 rAF，只保留主界面背景一条渲染循环。
- **可访问性**：语义化标签、`aria-label`、`aria-live` 回执区域。

---

## 🚀 本地运行

```bash
git clone https://github.com/qaz825/doubao-work-m0.git
cd doubao-work-m0
# 直接双击 index.html，或
python -m http.server 8080
```

无需安装任何依赖。

---

## 📁 仓库结构

```
.
├── index.html              # 主作品（单文件）
├── docs/banner.svg         # 动态 SVG 横幅
├── .github/workflows/
│   └── pages.yml           # 自动发布 GitHub Pages
├── LICENSE
└── README.md
```

---

## 📜 License

[MIT](./LICENSE) © 2026 qaz825
