# ppt-template-content-updater

An agent skill for updating an existing PowerPoint presentation **in place**, while preserving its template, layouts, page order, and object formatting as much as possible.

这是一个面向智能体的 PPT 原位更新规范：让模型负责内容理解与映射，让确定性代码负责 PPTX 读写，避免为了更换内容而重建整份演示文稿。

## 解决什么问题

适用于：

- 参考同事过往案例 PPT，融入本次项目资料；
- 沿用旧汇报框架，更新日期、设备型号、实验数据和结论；
- 尽可能保持母版、版式、字体、颜色、位置和配图不变；
- 对每一项修改保留来源、执行状态和待确认项。

不适用于从零设计 PPT、自由改版，或把 PPT 转换成另一种视觉风格。

## 核心思路

```text
原 PPT 副本 → 结构盘点 → 带来源的替换计划 → 原位修改 → 结构/视觉校验 → 变更报告
```

与“PPT → Markdown → 重新生成 PPT”不同，本技能始终以原 PPT 的副本为修改目标，避免转换过程破坏格式。

## 使用

将本仓库作为一个技能目录，放入支持 `SKILL.md` 的智能体技能目录中；也可以把 `SKILL.md` 的内容作为任务规范提供给智能体。

推荐输入：

1. 一份参考 `.pptx`；
2. 本次资料，例如 Word、Excel、PDF、文本或图片；
3. 可选的更新范围与保留要求。

示例指令：

```text
使用 ppt-template-content-updater，以“过往案例.pptx”为模板，
根据“本次项目资料.xlsx”更新内容。保持页面结构和视觉格式不变，
不要覆盖原文件。无法确认的内容不要猜测，最后列出变更和待确认项。
```

## 环境要求

- 支持技能加载或能够遵循 `SKILL.md` 的智能体；
- 文件读写与代码执行能力；
- Python 与 `python-pptx`；
- 可选：LibreOffice 或 PowerPoint，用于渲染和视觉校验。

技能包含依赖检测与按需安装说明。公司内网环境应使用可信的内部 pip 镜像或离线 wheel 包。

## 当前范围

当前仓库发布的是**智能体执行规范**，不是独立的命令行程序或带界面的自动替换工具。实际执行效果取决于智能体能力、PPT 复杂度和运行环境。

文本原位替换是主要路径；复杂图表、SmartArt、OLE 和嵌入对象可能仍需人工处理。没有渲染环境时，只能声明完成结构校验，不能保证视觉效果完全不变。

## 后续方向

- 确定性的 PPT 盘点与替换脚本；
- 跨 run 文本替换与格式保持测试；
- 原稿/输出结构差异报告；
- 基于 LibreOffice 或 PowerPoint 的视觉回归测试；
- 表格、图表与图片的安全更新适配器。

欢迎提交 issue 或 PR，尤其是包含可复现样例的格式保持问题。请勿上传包含公司机密或个人隐私的 PPT 与数据。

## License

MIT
