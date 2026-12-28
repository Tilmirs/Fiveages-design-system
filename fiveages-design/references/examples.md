# Fiveages 画布样例

按 `bindings` → `suggestedBindings` 的顺序选取变量。后者来自对未绑定属性的检查。每张画板的 `bindingSummary` 给出原始绑定和补齐数量。布局的 `itemSpacing` 对应 `layout.gap`，`cornerRadius` 对应 `radius`。胶囊或圆形矩形在现有尺寸下可用 `raidos/radius-full`。若有 `tokenOverrides`，仅把其中的 `alpha` 应用到指定填充或描边一次。原始数值和图层记录可用于复核。

这 8 张原图来自 7 个有画板的页面。About、Color 和 Font 在导出时为空页。图中紫色虚线是组件集边界。尺寸单位为 px，标题和数值按源文件保留。

查找图层时，用 `id` 和 `parent` 连接父子关系。坐标保留 Figma 的 x、y，组内坐标遵循 Figma 坐标系。优先看 `visibleFills`、`visibleStroke` 与实际截图，再用 `bindings` 找 [Token](tokens.json)。部分隐藏绘制仍留有绑定。填充和描边中的 `alpha` 已包含绘制透明度，应用同一颜色变量时无需重复相乘。不同边宽度按上、右、下、左排列。图层 JSON 记录布局和样式摘要，渐变、矢量路径和混合效果请查原图或源节点。

## 按钮

[原画板 · Button / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11676)　[图层与绑定](layers/button.json)

按钮组由 4 种尺寸与 4 个功能层级交叉组成，共 16 个变体。尺寸名与功能名是两条独立的轴。

| 原尺寸名 | 样例宽 × 高 | 左右内边距 |
|---|---:|---|
| 特大 | 96 × 40 | `Spacing/spacing-12` |
| 大号 | 96 × 36 | `Spacing/spacing-12` |
| 中等 | 96 × 32 | `Spacing/spacing-12` |
| 三级 | 64 × 28 | `Spacing/spacing-8` |

一级用 `color/other/main` 实底，二级用同色 1 px 内描边，三级用 `color/fill/primary` 实现半透明底，四级用 `boder/secondary` 描边。文字用 `color/text/primary`，14 px、400、AUTO。图标常为 16 × 16，通常与文字相距 4 px。特大一级在画面中只显示居中文字，该变体的原始间距为 −20 px，复用时核实图标显示状态。

![按钮 · Figma 原画板](../assets/examples/button.png)

## 选择、搜索与日期输入

[原画板 · input / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11696)　[图层与绑定](layers/input.json)

选择、搜索、日期三类控件各有 6 个状态。基准尺寸 240 × 36，左右内边距各 12，底色 `color/fill/primary`，文字用 `font/size/secondary` 和 `font/weight/meidum`。右侧分别配 16 px 下拉、搜索、日历图标。

| 原状态名 | 可见描边 | 文字颜色 |
|---|---|---|
| 默认 | `boder/secondary` | `color/text/quaternary` |
| press | `color/other/main` | `color/text/quaternary` |
| hover | `boder/primary` | `color/text/quaternary` |
| 输入完成 | `boder/secondary` | `color/text/primary` |
| 错误 | `color/other/error` | `color/text/primary` |
| 不可选择 | 无可见描边，隐藏尾部图标 | `color/text/tertiary` |

可见描边均为 1 px 内描边。禁用的选择和搜索仍记录错误色绑定，但描边已隐藏。日期输入完成时示例为 `2026-12-24`。画布未给出展开的日期面板。

![选择、搜索与日期输入 · Figma 原画板](../assets/examples/input.png)

## 展开菜单与标签布局

[原画板 · input / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11766)　[图层与绑定](layers/input-example.json)

展开菜单与触发框同宽 240，垂直距离 8。菜单上下内边距 8，4 行选项各高 36，行间距 4，合计 172。面板使用局部色 #1C1A19、44% 不透明度和背景模糊。选中行和 hover 行都用 `color/fill/primary`。选中行有橙色文字和右侧对勾，其他行文字用 `color/text/secondary`。选项文字为 14 px、300。

标签颜色用 `color/text/tertiary`，字号 14，字重 300。左右布局为 56 宽标签、12 间距和 240 宽控件，上下布局为 20 高标签、12 间距和 308 × 36 控件。

![展开菜单与标签布局 · Figma 原画板](../assets/examples/input-example.png)

## 表格与分页

[原画板 · Calendar / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11769)　[图层与绑定](layers/calendar.json)

原页面名为 Calendar，内容是姿态管理表格和分页。日期字段见输入控件。表格样例 1024 × 432，表头与 8 行数据各高 48。前三列等宽，末列 89，操作靠右。表头用 `color/fill/secondary` 和 `color/text/tertiary`，选中行用 `color/fill/primary`，分隔线用 `boder/secondary`。首列留白 16，复选框 16，与文字相距 16。应用中状态圆点为 4 × 4，绑定 `base/green/300`。

分页按钮为 28 × 28，数字之间相距 8。当前页用 `color/fill/primary`，其他数字按钮用 `boder/secondary` 描边。保留前后翻页、页数统计、省略号和跳页输入，页数根据实际数据生成。

![表格与分页 · Figma 原画板](../assets/examples/calendar.png)

## 弹窗与顶部提示

[原画板 · Pop / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11906)　[图层与绑定](layers/pop.json)

确认弹窗示例 400 × 140，内边距和各行间距均为 16。底色 `color/fill/secondary`，描边 `boder/primary`，带背景模糊。左上图标与标题间距 12，右上关闭。标题为 14 px、600，是局部字重。正文为 14 px、300。右下先“取消”后“确认”，分别用三级和一级大号按钮，均为 96 × 36，间距 12。

无操作的顶部提示为 350 × 52。失败样例名为“状态=默认”，使用 `color/other/error`。成功样例原名为“状态=充公”，使用 `color/other/sucess`。带关闭操作的提示宽 918，单行高 53，超长示例两行高 74，文字行高 150%。告警、警告、普通分别绑定 `color/other/error`、`color/other/main`、`boder/press`。提示底色为 `color/fill/primary`。

![弹窗与顶部提示 · Figma 原画板](../assets/examples/pop.png)

## 开关

[原画板 · Switch / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11899)　[图层与绑定](layers/switch.json)

轨道 46 × 24，滑块 14 × 14，垂直居中。on 使用 `color/other/main` 轨道和 `color/text/primary` 滑块，滑块靠右留 4。off 使用 `color/fill/primary` 轨道和 `color/text/quaternary` 滑块，靠左留 4。轨道与滑块的原始圆角分别为 55 和 57，视觉为胶囊和圆形。

![开关 · Figma 原画板](../assets/examples/switch.png)

## 空状态

[原画板 · Empty / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11887)　[图层与绑定](layers/empty.json)

4 个变体为无数据、无连接、语音、采集，画面依次位于左上、右上、左下、右下。每个约 197 × 197，以半透明同心圆、弧线高光、80 px 渐变圆和 24 px 白色中心图标构成。此组图层未绑定本地变量，精确外观以原图为准。

![空状态 · Figma 原画板](../assets/examples/empty.png)

## 图标与选择控件

[原画板 · Icon / 图标](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11948)　[图层与绑定](layers/icon.json)

包含 80 个图标组件（含变体），其中 13 组为组件集。常见图标 16 × 16，细线描边。状态圆点为 4 × 4。下拉提供四个方向，播放键包含播放、暂停和停止，手掌与选择含线性和实心态。多选和单选用 `color/other/main` 标识选中，选中底色为 `color/text/quinary`，未选描边为 `boder/press`。同名的“视频”“提示”“成功”等可通过节点 ID 区分。

![图标与选择控件 · Figma 原画板](../assets/examples/icon.png)
