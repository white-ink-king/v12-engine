# 对外发布范围与文件清单

本文件记录 V12 项目选择 MIT 后的公开发布边界。许可正文见 [LICENSE](../LICENSE)，第三方许可见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。

## 可以公开（MIT）

- `index.html` — V12 单文件交互页；
- `README.md`、`LICENSE`、`THIRD_PARTY_NOTICES.md`；
- `docs/` — 路线决策、本文件与 `docs/reports/v12-final-report.json`（已清理本机路径的验收结果）；
- `media/v12-*.png`、`media/v12-route-demo.webm` 中属于 V12 的原创画面与剪辑；
- `oss-prototype/index.html`、`oss-prototype/README.md`（原创代码与文档，MIT）；
- `.agents/skills/interactive-3d-page/`（如决定一并公开，按 MIT）。

## 公开时必须保留第三方声明

- `oss-prototype/assets/ChronographWatch.glb` 及 `oss-prototype/assets/ChronographWatch.README.md`：CC BY 4.0，保留署名、许可链接、修改说明；
- `oss-prototype/vendor/gltf-exploder.*`：MIT，保留 LICENSE；
- `media/watch-*.png` 与 `media/v12-route-demo.webm` 中出现的 ChronographWatch 画面：保留 CC BY 4.0 署名；
- 不得使用 Khronos、3D Commerce、DGG 或手表品牌的标识暗示官方背书。

## 不公开（保留在本地）

- `.test/`：候选模型、许可不明的下载文件（如 `GearboxAssy.glb`）、临时脚本、缓存与测试截图；
- `runs/`：中间验收产物；公开版只需保留已脱敏的 `docs/reports/v12-final-report.json`；
- `.src/`：分片源码与构建输入，按需整理后再发布；
- `node_modules/`、日志与临时文件。

`.gitignore` 已默认排除上述目录。

## 第三方许可例外

- V12 `index.html` 的运行依赖 three.js 0.161.0（CDN，MIT）；项目不打包 three.js 源码。
- 开源原型自建代码按 MIT；其中 `gltf-exploder` 为 MIT，`ChronographWatch` 为 CC BY 4.0，二者不因本项目 MIT 而改变许可。
- 项目名称、Logo 与“V12”视觉标识不在 MIT 授权范围内。

## 版权主体

`LICENSE` 当前版权行为 `Copyright (c) 2026 YG`。如果对外发布时希望使用正式姓名、公司或工作室名称，只需替换这一行；年份可按首次发布年份调整。
