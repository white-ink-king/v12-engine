# Chronograph 01 · 开源路线验证原型

用现成 glTF 资产 + 开源拆解库，验证「不再从零手写整条交互管线」能走多远。原型只保留 [gltf-exploder](https://github.com/Observe-secretly/gltf-exploder) 的 **爆炸核心**，相机、渲染、拾取、隔离、信息卡、索引与响应式界面全部自建。

![Chronograph 01](../media/watch-default.png)

> 演示画面：[../media/v12-route-demo.webm](../media/v12-route-demo.webm)（30 秒，V12 与原型同片）

## 运行

需要本地 HTTP 服务（ES Module + GLB 不能直接用 `file://` 读取）：

```powershell
# 在仓库根目录任选其一
npx serve .
# 或
python -m http.server 8080
```

然后打开 `http://localhost:8080/oss-prototype/`。Three.js 通过 importmap 从 unpkg 加载 `three@0.170.0`。

## 操作

- 拖拽旋转、滚轮缩放、右键平移；单击 / 右侧索引选择零件；双击零件隔离；双击空白 / Esc 退出隔离。
- 爆炸进度 0–100%、装配 / 半拆 / 全拆预设、6 种 `gltf-exploder` 算法、倍率 0.5–3.0×、拆解演示、视角预设、自转。
- 选中后信息卡显示零件中英文名、节点名、说明、mesh 数、三角面数、当前爆炸进度。
- 移动端选中零件时，底部详情卡替代控制面板；关闭后控件恢复。

## 实测数据

| 指标 | 数值 |
| --- | --- |
| glTF 文件 | 7.45 MB（8 张内嵌 PNG） |
| 节点 / 网格节点 / 图元 | 14 / 13 / 19 |
| 运行时 Mesh | 19 |
| 三角面 | 100,002 |
| 顶点 | 89,489 |
| 零件映射 | 8 组：镜面、表盘、表圈、指针、表带、表扣、底盖、按钮 |
| 桌面 / 移动溢出 | 1440×900 通过；390×844 无横向溢出 |
| 控制台错误 | 0 |

模型节点名会被 Three.js 清洗（如 `Glass Face` → `Glass_Face`），原型用归一化规则把 8 个语义组映射到节点。

## 结构

```text
oss-prototype/
  index.html                    页面 / CSS / 场景 / 自定义交互
  assets/ChronographWatch.glb   CC BY 4.0 模型
  assets/ChronographWatch.README.md
  vendor/gltf-exploder.esm.js   MIT，未修改
  vendor/gltf-exploder.LICENSE.txt
  THIRD_PARTY_NOTICES.md        完整署名与修改说明
```

关键实现：

- 手动模式初始化 `new GLTFExploder(model, scene, camera, renderer, { createUI:false, adaptModel:false, mode:'size_weighted', maxDistance:0.6 })`，关闭库自带的控制器与 UI；
- 自建 ACES + PMREM 摄影棚、接触阴影、地面与金色环；自建 OrbitControls 与精确包围盒取景 `fitBox`（含透视视锥计算）；
- 自建 raycaster 拾取、选中高亮（克隆材质后加 emissive）、双击隔离、索引、信息卡、移动端布局；
- 每次爆炸进度变化后用**实际可见几何的包围盒**重新取景，解决视口 / 移动端拆开后出画的问题；
- 因为 Three.js r170 的 `GLTFLoader` 不支持 `KHR_materials_variants`（源码中 0 处 variant 处理），材质变体行自动隐藏。

## 已知限制

- 只有节点级爆炸，没有 V12 的系统着色、分步拆解、导览、URL 状态、音频、2K/4K 导出与零件规格数据。
- `gltf-exploder` 的类型声明称 peer 支持 three ≥ 0.125，但其 ESM 入口从 `three` 导入 `Controls`；three r161 没有该导出，必须使用较新的 three（本原型用 0.170.0）。这是选型时必须核对的兼容性问题。
- 模型没有单独拆分的机芯 / 齿轮，表带与表壳拆开后仍是大块网格；要做到「48 个气门」那种级联拆解，仍需给资产补节点或手动切分。
- 模型许可为 **CC BY 4.0**，公开发布必须保留署名与许可链接；模型含 Khronos / 3D Commerce / DGG 商标，不得暗示官方背书。若换商用产品资产，还需另行确认商标与外观权利。
- 本机的 2 fps 来自 SwiftShader 软件光栅，不代表真实 GPU。

## 署名

- **ChronographWatch** — © 2025 Darmstadt Graphics Group GmbH；Model & textures: Eric Chadwick；改编自 “Chronograph Watch Mudmaster” by graphiccompressor（CC BY 4.0）。来源：KhronosGroup/glTF-Sample-Assets。已修改：重新布光、材质高亮、拆解交互与界面重排。
- **gltf-exploder 1.0.2** — MIT，Copyright (c) 2025 Observe-secretly；未修改。
- **Three.js 0.170.0** — MIT。

完整文本见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 许可

- 本目录中的原创代码与文档（`index.html`、`README.md`）采用 **MIT**，版权行为 `Copyright (c) 2026 YG`，全文见 [`../LICENSE`](../LICENSE)。
- 第三方内容不在 MIT 范围内：`ChronographWatch.glb` 为 CC BY 4.0，`gltf-exploder` 为 MIT，three.js 为 MIT。完整署名与许可链接见 [`../THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md) 与本目录 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
- 项目名称与视觉标识不随 MIT 授权；公开发布范围见 [`../docs/RELEASE-SCOPE.md`](../docs/RELEASE-SCOPE.md)。
