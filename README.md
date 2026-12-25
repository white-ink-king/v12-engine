# V12 · 6.5 L 60° V12 交互拆解模型

一台完全程序化生成的 6.5 L、60° V12 自然吸气发动机（DOHC · 48 气门）的可交互拆解页。单个 `index.html`，Three.js 场景、几何、贴图、音频全部在浏览器内生成，不加载任何外部模型、贴图、HDRI 或音频采样。

- **在线演示**：<https://white-ink-king.github.io/v12-engine/>
- **开源原型**：<https://white-ink-king.github.io/v12-engine/oss-prototype/>
- **仓库**：<https://github.com/white-ink-king/v12-engine>

![V12 整机](media/v12-default.png)

## 立即运行

双击 `index.html` 即可（`file://` 可运行；Three.js 与 addons 通过 importmap 从 unpkg CDN 加载，首次打开需要联网）。

```text
index.html                       # 全部 CSS / ES Module JS / 几何与音频合成
LICENSE                          # MIT（原创代码、文档、截图与视频）
THIRD_PARTY_NOTICES.md           # three.js / gltf-exploder / ChronographWatch
media/v12-route-demo.webm        # 30 秒路线对比演示（V12 + 开源原型）
oss-prototype/                   # 开源路线验证：ChronographWatch + gltf-exploder
docs/ROUTE-DECISION.md           # 两条路线的证据与迁移建议
docs/RELEASE-SCOPE.md            # 公开发布范围与文件清单
docs/reports/v12-final-report.json  # 无头验收报告（0 报错）
```

## 画面

| 整机 | 爆炸拆解 |
| --- | --- |
| ![整机](media/v12-default.png) | ![爆炸](media/v12-explode.png) |
| **系统着色（8 系统）** | **透视（X-Ray）** |
| ![着色](media/v12-color.png) | ![透视](media/v12-xray.png) |
| **分步拆解（7 步）** | **分享状态（hash 还原）** |
| ![分步](media/v12-step4.png) | ![分享](media/v12-hash.png) |

## 功能清单

- **OrbitControls**：阻尼 0.055，限制距离与极角；空格切换缓慢自转。
- **拾取与信息卡**：单击零件橙色描边 + 右侧信息卡（中英文名 / 系统 / 规格 / 说明）；悬停蓝色轻描边；点空白取消。
- **双击聚焦**：按零件包围盒取景，大件不后退、小件特写；顶部「返回整机」；Esc 或双击空白退出。
- **爆炸拆解 0–100%**：六层延迟错峰，`localT = easeInOut(clamp((t − delay) / 0.45))`；相机随进度后退 1 + 0.5t；回 0 严丝合缝；「拆解演示」1.9 s 自动往返。
- **分步拆解 7 步**：盖板与外部总成 → 正时链系 → 4 凸轮轴 → 气门组 → 缸盖 + 缸垫 → 活塞连杆 → 曲轴总成；支持上一步 / 下一步 / PageUp / PageDown / 点步骤跳转。
- **透视（X-Ray）**：外壳 10% 透明，内部运动件保持实体并自动关闭阴影；可与爆炸、分步组合。
- **系统着色**：缸体 / 缸盖 / 气门机构 / 进气 / 排气 / 正时 / 曲柄连杆 / 附件 8 系统热图 + 图例 + chips；关闭后恢复原材质。
- **点火与转速**：怠速 900 r/min；节气门 0–100% 映射至 8300 r/min；0.5 s 时间常数；停机自然回落并静音。
- **仪表盘**：0–9000 r/min 转速表（红线 7800）、数字读数、功率 / 扭矩、8 段换挡灯（6400 起亮、7600 转红）、功率扭矩曲线工作点、1 号缸四冲程示意、点火顺序芯片与「下一缸」。
- **点火顺序可视化**：点火顺序 7-5-11-3-9-1-6-12-4-10-2-8，每 60° 一次；燃烧室辉光精灵 + 共享点光源；排气脉冲沿 12 条记录的排气头段曲线传播（0.34–0.44 s）；按 `(prev, now]` 扫描绝对角，低帧率不漏点火。
- **声音（WebAudio 脉冲串模型）**：`f0 = rpm / 10`；时域脉冲 → 傅里叶 → `PeriodicWave`，双振荡器 ±5 cents；`tanh(2.6x) + 0.18x²·sgn(x)` 过载；三级排气管共振 + 低通；湍流 / 嘶裂 / 进气 / 机械气门 / 爆震脉冲层；85 Hz low shelf → 2.4 kHz presence → 限幅 → 6% 卷积混响；`OfflineAudioContext` 离线渲染 4 s WAV；暴露 `renderAudioBase64()` 与 `audioSpectrum()`。
- **导览 7 站**：概览 → 正时系统 → 配气机构 → 曲柄连杆机构 → 燃烧与点火 → 进排气系统 → 回归整机；纯数据驱动；相机 1.15 s 补间；← → 切换，Esc 退出。
- **分享链接**：URL hash 记录 `e/a/p/d/ty/x/col/st/run/rpm/t/q/sel`；交互后 0.7 s 静默 `replaceState`；「分享」按钮同步并复制；带 hash 打开跳过首屏演出直接还原。
- **高清导出**：截图 2K（2×）/ Shift + 截图 4K（4×），按 GPU `maxTextureSize` 收口；合成 8.5% 高品牌条后下载并恢复画布。
- **键盘**：R 点火、X 透视、C 着色、S 分步、T 导览、E 拆解演示、M 声音、`[` `]` 微调爆炸、↑↓ 节气门、空格自转、Shift + 截图 4K、Esc 逐级退出。
- **首屏**：进度线 → 远端推近 → 62% 爆炸态 1.6 s 组装归位 → 缓慢自转，总时长 ≤3 s。
- **响应式**：≤900 px 控件收纳、仪表盘缩小、导览卡改底部、系统面板横向滚动。

## 机械规格（scene 单位 = cm）

| 项目 | 数值 |
| --- | --- |
| V 角 | 60°（右列绕 X +30°，左列 −30° 反射矩阵，索引反转） |
| 缸径 × 行程 | 95 × 76.4 mm → 9.5 / 7.64 |
| 缸心距 / 连杆中心距 / 曲柄半径 | 102 / 145 / 38.2 mm → 10.2 / 14.5 / 3.82 |
| 曲轴 | 6 曲拐 + 7 主轴颈 + 扇形配重 |
| 配气 | 2 缸盖 + 2 缸垫 + 4 凸轮轴（每根 12 桃） + 48 气门 / 弹簧 / 挺柱 / 锁片 |
| 进气 | V 谷双稳压腔 + 12 等长歧管 + 12 独立节气门 + 12 喷油嘴 |
| 排气 | 2 组 6-into-1 等长头段 + 锥形收集器 |
| 正时 / 附件 | 双排链（132 链节）、5 链轮、张紧器、导轨、96 齿飞轮、离合器、扭转减振皮带轮、水泵、机油泵、干式油底壳 |
| 紧固件 | 约 125 颗螺栓，8 组 InstancedMesh 共享模板 |
| 点火相位 | 各缸上止点 30° + 60k（720° 循环） |

活塞运动：`s(θ) = r·cosδ + √(L² − r²·sin²δ)`，`δ = θ + i·60° − 30°·σ`。
气门升程：`lift = 0.8·exp(−Δ²/0.52)`，凸轮转速 = 曲轴 / 2。

## 规模与验收

最终无头验收（Edge headless / SwiftShader，1440×900 + 390×844）：

| 指标 | 桌面 | 移动 |
| --- | --- | --- |
| 可交互零件 | 30 | 30 |
| Mesh | 63 | 63 |
| Draw calls | 367 | 361 |
| 三角面（渲染器统计，含阴影通道） | 850,948 | 849,844 |
| 顶点 | 808,688 | 808,688 |
| 横向溢出 | — | 无（390/390） |
| 控制台错误 / 弃用警告 | 0 / 0 | 0 / 0 |

- 独立三角面约 42.6 万；`renderer.info` 会叠加阴影与后处理通道，因此验收读数为 85 万级。
- 6 个状态（默认 / 爆炸 100% / 分步 4 / 透视 / 着色 / hash）+ 两种视口全部 PASS；截图位于 `media/`。
- 文件体积 172 KB；所有几何、贴图、音频均在运行时生成。

完整报告：[docs/reports/v12-final-report.json](docs/reports/v12-final-report.json)。

## 公开 API

```js
window.__V12__ // 状态、零件与验收接口
  .state .PARTS .PART_LIST .CYL .FIRE_EVENTS
  .perf() .stats()
  .setExplode(t, opts) .setStep(n) .stepMode(on)
  .select(id) .focus(id) .clearFocus()
  .xray(on) .colorize(on) .quality(level, {auto})
  .ignition(on) .tour(index) .endTour()
  .share() .writeHash() .applyHash()
  .exportShot(scale) .renderAudioBase64(seconds, opts) .audioSpectrum()
  .cameraTo(az, pol, dist, targetY) .renderOnce() .skipIntro()
```

示例：`__V12__.setExplode(1); __V12__.xray(true); __V12__.quality('low');`

## 画质与性能

- 高：MSAA 4× + SSAO（16 核）+ Bloom + 阴影 2048 + DPR ≤ 2；中：MSAA 2× + Bloom + 阴影；低：前向渲染无后处理。
- 合成器使用自定义 multisampled `WebGLRenderTarget`（HalfFloat）实现 MSAA；`SSAOPass` 位于 RenderPass 与描边之间。
- FPS < 38 自动降一档、< 26 再降，只降不升；手动切档关闭自动降级；透视与阴影联动。
- `renderer.info.autoReset = false`，每帧 reset；`perf()` 返回 fps / 档位 / pass 开关 / draw call / 三角面。

## 已知取舍

- 验收目标写的是 ≈20 万三角面、≈66 Mesh，实际为 42.6 万独立面 / 63 Mesh；多出的面主要花在弹簧（72×5）、螺栓实例、48 气门与链节上，视觉密度优先。
- 无头验收使用 SwiftShader 软件光栅，帧率不代表真实 GPU；高画质 SSAO 在低端集成显卡上可能触发自动降档。
- 4K 导出受浏览器 `maxTextureSize` 与下载权限约束；共享链接复制的剪贴板内容需要 HTTPS 或 localhost 环境才可写。
- 声音必须由用户手势解锁（点火 / 声音按钮）；离线 WAV 导出复用同一节点图。
- 首次打开需联网加载 CDN 上的 Three.js；除此之外无网络依赖。
- 第三方依赖 three.js 为 MIT；第三方素材与完整许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 许可

- 本项目原创代码、文档、截图与视频以 **MIT** 许可发布；版权行为 `Copyright (c) 2026 YG`，全文见 [LICENSE](LICENSE)。
- 第三方内容不在 MIT 范围内：three.js（MIT）、`gltf-exploder`（MIT）、`ChronographWatch` 模型及其画面（CC BY 4.0）。完整署名与许可链接见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 项目名称与视觉标识不随 MIT 授权；公开发布文件与第三方义务见 [docs/RELEASE-SCOPE.md](docs/RELEASE-SCOPE.md)。

## 开源路线验证

同一工作区内的 `oss-prototype/` 用 CC BY 4.0 的 Khronos `ChronographWatch`（19 meshes / 100,002 tris）和 MIT 的 `gltf-exploder 1.0.2` 做了一个真实可跑的拆解原型；对比结论与迁移建议见 [docs/ROUTE-DECISION.md](docs/ROUTE-DECISION.md)，30 秒演示见 [media/v12-route-demo.webm](media/v12-route-demo.webm)。
