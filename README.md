# FactoryBetter

> 更圆润、更好用的 Factory —— 大圆角 + 带图标的文件树 + 可拖动的边栏分隔线。

FactoryBetter 基于 [Factory](https://github.com/EEmery/obs-factory)（作者 Eduardo Emery，MIT 许可）修改而来，在原版干净的 Minimal 风格之上，做了几处易用性和配色上的打磨。

## 效果预览

> 市场页建议在此插入截图（仓库根目录 `screenshot.png`）。可分别截取：大圆角面板、带图标的文件树、边栏分隔线拖动前后的宽度变化。

## 主要改动（相对原版 Factory）

- **更大的圆角**：面板、卡片、标签和按钮的圆角统一加大（`--radius-s 14px` / `--radius-m 18px` / `--radius-l 24px` / `--radius-xl 32px`），视觉更柔和、更接近 Minimal。
- **带图标的文件树**：左侧文件视图改为像 Linen 一样、在文件/文件夹前面显示图标，图标颜色跟随当前强调色；文件夹的缩进引导线也随强调色渲染，层级更清晰。
- **可拖动的边栏分隔线**：侧栏与编辑区之间有一条淡色竖直分隔线，即拖动调节宽度的手柄（判定区约 9.6px）。它本身很淡、不干扰阅读，但能实时拖动改变侧栏宽度。
- **Bases 样式对齐 Linen**：数据库/Bases 表格的圆角与卡片风格与 Linen 保持一致，同时沿用 Factory 的强调色。
- **字体**：正文使用 Atkinson Hyperlegible，界面与等宽字体也做了相应配置，长时间阅读更舒适。

## 安装

- **从社区市场（进入目录后）**：设置 → 外观 → 主题 → 管理社区主题 → 搜索 `FactoryBetter` → 安装并启用。
- **手动安装**：把 `theme.css` 和 `manifest.json` 复制到 `<仓库>/.obsidian/themes/FactoryBetter/`，然后在 设置 → 外观 → 主题 中选择 FactoryBetter。

## 自定义

- **主题色**：在 Obsidian 的 外观 设置里调整「强调色」，文件树图标与引导线会跟随。若要改 Factory 自带的默认色板，可编辑 `theme.css` 开头的 `--accent-h` / `--accent-s` / `--accent-l`（默认约 `43 / 92% / 56%`，即 `#F6BC26`）。
- **圆角大小**：编辑 `theme.css` 开头的 `--radius-s/m/l/xl` 四个变量（约 20–23 行）。
- **分隔线宽窄**：编辑 `theme.css` 中 `.workspace-leaf-resize-handle` 的 `width` 与 `margin`（约 81–92 行）；数值越大越好拖。
- **引导线颜色**：编辑 `theme.css` 中 `--factory-guide-color`（约 382 行）的混合百分比。

## 版本

- **1.0.0**：基于 Factory，加入大圆角、Linen 式带图标文件树、可拖动侧栏分隔线、Bases 样式对齐。

## 许可与致谢

MIT 许可 —— 详见 [LICENSE](LICENSE) 与 [LICENSE-UPSTREAM](LICENSE-UPSTREAM)。
原版 Factory © Eduardo Emery，本修改版 © 2026 liuziddd。
