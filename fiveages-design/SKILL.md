---
name: fiveages-design
description: "使用 Fiveages Dark 模式组件、Figma 样例和设计变量设计或实现深色界面，查询 Token 并检查组件状态。适用于 Fiveages 的按钮、表单、表格分页、图标、开关、空状态与弹窗。"
---

# Fiveages Design · Dark 模式组件

默认字体为 **阿里巴巴普惠体 3.0**（`Alibaba PuHuiTi 3.0`）。设计、代码和视觉检查都按这一字体执行，按钮、表单控件和弹窗也应使用它。

本技能只包含 Dark（深色）模式。原始变量模式名为 `Mode 1`，没有单独的 Light 主题。以下快捷指令由智能体按提示词解释，可直接在技能名后接任务。

| 调用示例 | 处理方式 |
|---|---|
| `$fiveages-design 设计 带搜索和分页的姿态管理页` | 从对应画板选取组件、状态与间距，按用户指定的交付形式完成设计。 |
| `$fiveages-design 实现 日期输入框的默认、悬停和错误态` | 结合目标项目技术栈实现对应状态，使用语义变量，按原稿核对交互差异。 |
| `$fiveages-design 查色 color/other/main` | 返回原路径、基础色引用、解析值和 CSS 变量名。 |
| `$fiveages-design 检查 当前页面的按钮和表格` | 对照原图和变量，列出位置、当前值、预期值与修正建议。仅在用户要求修改时应用修正。 |

使用 [DesignSystem](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem) 的 2026-12-28 快照。文件定义 6 个集合、176 个变量。

## 读取本地资源

- [tokens.json](references/tokens.json) 供程序按路径查找。读取 `tokens["color/other/main"]` 可得 `value` 为 `#FE8812`，`alias` 指向 `base/orange/500`，`cssVar` 为 `--fa-color-other-main`。字段 `figma` 保留原始数值或别名 ID、类型、作用域与发布可见性。
- Web 项目可引入 [tokens.css](assets/tokens.css)。例如主按钮背景用 `var(--fa-color-other-main)`，文字用 `var(--fa-color-text-primary)`，水平内边距用 `var(--fa-spacing-spacing-12)`。前缀 `--fa-` 是本包的导出约定。
- [画布样例指南](references/examples.md) 提供状态说明和原图。下表可直接打开单张原图或对应图层 JSON。只需读取与当前任务相关的文件。所有本地素材可离线使用。

| 用途 | 原页面 / 画板 | 原图 | 图层与绑定 |
|---|---|---|---|
| 按钮 | [Button / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11676) | [PNG](assets/examples/button.png) | [JSON](references/layers/button.json) |
| 选择、搜索与日期输入 | [input / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11696) | [PNG](assets/examples/input.png) | [JSON](references/layers/input.json) |
| 展开菜单与标签布局 | [input / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11766) | [PNG](assets/examples/input-example.png) | [JSON](references/layers/input-example.json) |
| 表格与分页 | [Calendar / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11769) | [PNG](assets/examples/calendar.png) | [JSON](references/layers/calendar.json) |
| 弹窗与顶部提示 | [Pop / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11906) | [PNG](assets/examples/pop.png) | [JSON](references/layers/pop.json) |
| 开关 | [Switch / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11899) | [PNG](assets/examples/switch.png) | [JSON](references/layers/switch.json) |
| 空状态 | [Empty / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11887) | [PNG](assets/examples/empty.png) | [JSON](references/layers/empty.json) |
| 图标与选择控件 | [Icon / 图标](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11948) | [PNG](assets/examples/icon.png) | [JSON](references/layers/icon.json) |

## 选用变量

- 颜色先查语义路径。主操作与选中用 `color/other/main`，错误用 `color/other/error`，成功用 `color/other/sucess`。橙色装饰 `color/other/orange` 与主操作色用途不同。保持语义色到 `base` 的引用关系。
- 新界面可用 `color/bg/primary` 和 `color/bg/secondary` 组织深色表面。样例画板自身是黑色。半透明白色按原透明度叠在实际底色上，避免将截图中的混合色当作变量值。
- 保留集合名的大小写和源拼写，包括 `Spacing`、`raidos`、`boder`、`font/weight/meidum`、`color/other/sucess`。按数值选择字重，regular 为 300，meidum 为 400，bold 为 500。
- Web 端使用 `font-family: var(--fa-font-family)`，表单控件显式继承字体。字体文件需由运行环境或项目提供。缺少字体时说明回退情况并复核换行。常见字号 14 px，复刻时保留 AUTO 行高或局部覆盖。新文本可从同档 `font/size` 和 `font/lineheight` 开始搭配。
- **能用变量表示的属性优先使用变量。** 先看图层实际可见的样式，再读 `bindings` 原始绑定和 `suggestedBindings` 导出建议。若二者都缺失，按语义、作用域、数值和单位查找等价 Token。已有绑定优先。隐藏的填充和描边保持隐藏。
- 按钮的 14 px、400 对应 `font/size/secondary` 和 `font/weight/meidum`，输入框的 12 px 内边距用 `Spacing/spacing-12`。直角用 `raidos/radius-0`，胶囊开关用 `raidos/radius-full`。两端对齐时用布局分配多余空间。不要把 16 px 图标宽度误当作间距。
- `tokenOverrides` 中的透明度只作用于相应绘制。菜单底色用 `color/bg/secondary` 配 44% 不透明度，避免对整个菜单设置透明度。无等价变量时保留实测值，例如 600 字重和 150% 行高。检查时标出尚未覆盖的值。

## 应用与核对

1. 按用途找到样例，选择具体变体，记录宽高、内边距、描边、文字和图标。画板上的紫色虚线属于组件集边界。画板空白、变体排列和占位文案仅供展示。
2. 在原 Figma 文件中按集合名和变量名定位。跨文件先匹配名称、类型与模式，使用目标文件的变量 ID。写代码时让样式引用变量，保留透明度，只有长度值带 px，字重无单位。
3. 对照样例检查普通、选中、悬停、错误和禁用等适用状态，特别注意隐藏的填充或描边。按用户内容调整示例宽度、页数和文案，核对长文本、图标方向与按钮顺序。
