---
name: fiveages-design
description: "使用 Fiveages Dark 模式组件、Figma 样例和设计变量设计或实现深色界面，查询 Token 并检查组件状态。适用于 Fiveages 的自适应按钮、表单、表格分页、图标、开关、空状态、弹窗，以及机器人首页、整机自检、语音、姿态库和地图管理。"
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

使用 [DesignSystem](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem) 的 2026-12-28 快照。文件定义 6 个集合、176 个变量。快照包含 8 张组件画板和 6 张真实界面。

此单文件包含完整变量表和原画板的文字说明。原图链接需有源文件访问权限。使用表格里的完整路径做索引，按别名查基础值。Web 自定义属性约定以 `--fa-` 开头，将路径转为小写并用连字符代替斜线。如 `color/other/main` 对应 `--fa-color-other-main`。定义属性时用 var() 保留别名。

## 按钮宽度

先选高度和功能层级，再根据按钮所在的容器确定宽度。组件样例的 96 px、64 px 只表示当时的宽度。保留按钮内部的文字、图标和内边距，宽度由布局决定，无需新增宽度 Token。

| 场景 | Figma 水平尺寸 | 使用规则 |
|---|---|---|
| 页面或面板中的全宽按钮 | `FILL` | 左右各留 16 px，使用 `Spacing/spacing-16`。父容器已留边时直接填满内容区，只计算一次。 |
| 同一行的两个等宽操作 | 两个都用 `FILL` | 整行沿用两侧留白，扣除 `Spacing/spacing-12` 后平分余宽。按所在案例保留主次顺序。 |
| 标题旁随文案伸缩的按钮 | `HUG` | 按文字、可见图标、图文间距及两侧内边距计算。语音页“测试扬声器与音频”实测宽 135 px。 |
| 对齐的工具栏操作 | `FIXED` | 按原稿或明确要求取固定宽度。自检页“再次自检”和地图管理的三个工具栏按钮均为 96 × 36 px。 |

全宽和等分按当前容器计算。360 px 面板中的单按钮宽 328 px，320 px 面板中的双按钮各宽 138 px。容器改变时重算，检查长文案、图标和两侧留白。

## 选用变量

- 颜色先查语义路径。主操作与选中用 `color/other/main`，错误用 `color/other/error`，成功用 `color/other/sucess`。橙色装饰 `color/other/orange` 与主操作色用途不同。保持语义色到 `base` 的引用关系。
- 新界面可用 `color/bg/primary` 和 `color/bg/secondary` 组织深色表面。组件画板为黑底，真实界面按各自的背景和叠加层还原。半透明白色按原透明度叠在实际底色上，避免将截图中的混合色当作变量值。
- 保留集合名的大小写和源拼写，包括 `Spacing`、`raidos`、`boder`、`font/weight/meidum`、`color/other/sucess`。按数值选择字重，regular 为 300，meidum 为 400，bold 为 500。
- Web 端使用 `font-family: var(--fa-font-family)`，表单控件显式继承字体，加载后检查实际渲染字体。字体文件需由运行环境或项目提供。缺少字体时说明回退情况并复核换行。常见字号 14 px，复刻时保留 AUTO 行高或局部覆盖。新文本可从同档 `font/size` 和 `font/lineheight` 开始搭配。
- **能用变量表示的属性优先使用变量。** 先看图层实际可见的样式，再读 `bindings` 原始绑定和 `suggestedBindings` 导出建议。若二者都缺失，按语义、作用域、数值和单位查找等价 Token。已有绑定优先。隐藏的填充和描边保持隐藏。
- 按钮的 14 px、400 对应 `font/size/secondary` 和 `font/weight/meidum`，输入框的 12 px 内边距用 `Spacing/spacing-12`。直角用 `raidos/radius-0`，胶囊开关用 `raidos/radius-full`。两端对齐时用布局分配多余空间。不要把 16 px 图标宽度误当作间距。
- `tokenOverrides` 中的透明度只作用于相应绘制。菜单底色用 `color/bg/secondary` 配 44% 不透明度，避免对整个菜单设置透明度。无等价变量时保留实测值，例如 600 字重和 150% 行高。检查时标出尚未覆盖的值。

## 应用与核对

1. 按用途找到样例，选择具体变体，记录宽高、内边距、描边、文字和图标。画板上的紫色虚线属于组件集边界。画板空白、变体排列和占位文案仅供展示。
2. 在原 Figma 文件中按集合名和变量名定位。跨文件先匹配名称、类型与模式，使用目标文件的变量 ID。写代码时让样式引用变量，保留透明度，只有长度值带 px，字重无单位。
3. 对照样例检查普通、选中、悬停、错误和禁用等适用状态，特别注意隐藏的填充或描边。按用户内容调整示例宽度、页数和文案，核对长文本、图标方向与按钮顺序。

## 按钮

[原画板 · Button / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11676)

按钮组由 4 种尺寸与 4 个功能层级交叉组成，共 16 个变体。尺寸名与功能名是两条独立的轴。

| 原尺寸名 | 样例宽 × 高 | 左右内边距 |
|---|---:|---|
| 特大 | 96 × 40 | `Spacing/spacing-12` |
| 大号 | 96 × 36 | `Spacing/spacing-12` |
| 中等 | 96 × 32 | `Spacing/spacing-12` |
| 三级 | 64 × 28 | `Spacing/spacing-8` |

一级用 `color/other/main` 实底，二级用同色 1 px 内描边，三级用 `color/fill/primary` 实现半透明底，四级用 `boder/secondary` 描边。文字用 `color/text/primary`，14 px、400、AUTO。图标常为 16 × 16，通常与文字相距 4 px。特大一级在画面中只显示居中文字，该变体的原始间距为 −20 px，复用时核实图标显示状态。

### 全宽与等分的 Web 示例

操作行使用 `.fa-actions`。父容器没有左右留白时，给同一行加上 `.fa-actions--inset`。父容器已有 16 px 内边距时，直接用基础类。保留所选变体的高度与按钮内部留白。

```css
.fa-actions {
  box-sizing: border-box;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(0, 1fr);
  gap: var(--fa-spacing-spacing-12);
  width: 100%;
  font-family: var(--fa-font-family);
}

.fa-actions--inset {
  padding-inline: var(--fa-spacing-spacing-16);
}

.fa-actions > button {
  box-sizing: border-box;
  width: 100%;
  min-width: 0;
  font-family: inherit;
}
```

```html
<!-- 页面直接承载全宽按钮 -->
<div class="fa-actions fa-actions--inset">
  <button type="button">运行</button>
</div>

<!-- 面板已提供左右各 16 px 的内边距 -->
<div class="fa-actions">
  <button type="button">取消</button>
  <button type="button">保存</button>
</div>
```

`Spacing/spacing-16` 控制页面或面板边缘到按钮的距离。大号按钮内部左右仍各用 `Spacing/spacing-12`。例如 1440 px 页面直接放单个全宽按钮时，按钮宽 1408 px。不要在已有内边距的容器里再减 32 px。

## 选择、搜索与日期输入

[原画板 · input / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11696)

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

## 展开菜单与标签布局

[原画板 · input / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11766)

展开菜单与触发框同宽 240，垂直距离 8。菜单上下内边距 8，4 行选项各高 36，行间距 4，合计 172。面板使用局部色 #1C1A19、44% 不透明度和背景模糊。选中行和 hover 行都用 `color/fill/primary`。选中行有橙色文字和右侧对勾，其他行文字用 `color/text/secondary`。选项文字为 14 px、300。

标签颜色用 `color/text/tertiary`，字号 14，字重 300。左右布局为 56 宽标签、12 间距和 240 宽控件，上下布局为 20 高标签、12 间距和 308 × 36 控件。

## 表格与分页

[原画板 · Calendar / example](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11769)

原页面名为 Calendar，内容是姿态管理表格和分页。日期字段见输入控件。表格样例 1024 × 432，表头与 8 行数据各高 48。前三列等宽，末列 89，操作靠右。表头用 `color/fill/secondary` 和 `color/text/tertiary`，选中行用 `color/fill/primary`，分隔线用 `boder/secondary`。首列留白 16，复选框 16，与文字相距 16。应用中状态圆点为 4 × 4，绑定 `base/green/300`。

分页按钮为 28 × 28，数字之间相距 8。当前页用 `color/fill/primary`，其他数字按钮用 `boder/secondary` 描边。保留前后翻页、页数统计、省略号和跳页输入，页数根据实际数据生成。

## 弹窗与顶部提示

[原画板 · Pop / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11906)

确认弹窗示例 400 × 140，内边距和各行间距均为 16。底色 `color/fill/secondary`，描边 `boder/primary`，带背景模糊。左上图标与标题间距 12，右上关闭。标题为 14 px、600，是局部字重。正文为 14 px、300。右下先“取消”后“确认”，分别用三级和一级大号按钮，均为 96 × 36，间距 12。

无操作的顶部提示为 350 × 52。失败样例名为“状态=默认”，使用 `color/other/error`。成功样例原名为“状态=充公”，使用 `color/other/sucess`。带关闭操作的提示宽 918，单行高 53，超长示例两行高 74，文字行高 150%。告警、警告、普通分别绑定 `color/other/error`、`color/other/main`、`boder/press`。提示底色为 `color/fill/primary`。

## 开关

[原画板 · Switch / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11899)

轨道 46 × 24，滑块 14 × 14，垂直居中。on 使用 `color/other/main` 轨道和 `color/text/primary` 滑块，滑块靠右留 4。off 使用 `color/fill/primary` 轨道和 `color/text/quaternary` 滑块，靠左留 4。轨道与滑块的原始圆角分别为 55 和 57，视觉为胶囊和圆形。

## 空状态

[原画板 · Empty / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11887)

4 个变体为无数据、无连接、语音、采集，画面依次位于左上、右上、左下、右下。每个约 197 × 197，以半透明同心圆、弧线高光、80 px 渐变圆和 24 px 白色中心图标构成。此组图层未绑定本地变量，精确外观以原图为准。

## 图标与选择控件

[原画板 · Icon / 图标](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11948)

包含 80 个图标组件（含变体），其中 13 组为组件集。常见图标 16 × 16，细线描边。状态圆点为 4 × 4。下拉提供四个方向，播放键包含播放、暂停和停止，手掌与选择含线性和实心态。多选和单选用 `color/other/main` 标识选中，选中底色为 `color/text/quinary`，未选描边为 `boder/press`。同名的“视频”“提示”“成功”等可通过节点 ID 区分。

## 真实界面案例

Figma 的 `example` 页共 6 张 1440 × 900 画板。下面的宽度按当前画板记录。工作区距页面边缘常见 24 px，面板内部常见 16 px。先确定按钮属于哪一层，再计算可用宽度。

### 首页

[原画板 · example / 首页](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-655)

机器人视图上方有告警提示，左侧任务卡和故障列表宽 320 px，距工作区左边缘 24 px。任务卡内的“暂停”和“中止”都用 `FILL`，两者间隔 12 px，各宽 138 px。橙色主操作“暂停”在左。

故障列表有 12 个文字图层沿用 PingFang SC。新界面统一使用阿里巴巴普惠体 3.0，复核时间与故障描述的换行。底部状态栏用白色叠加 6% 不透明度，只调整底色。

### 整机自检

[原画板 · example / 运维-整机自检-正常](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-204)

工作区宽 1392 px。摘要行左侧显示机器人和检测结果，右侧“再次自检”用 `FIXED`，96 × 36 px。加宽时由摘要行分配剩余空间。

底盘系统、基础硬件、相机视觉和机械臂分成两列，列宽各 688 px，卡片横向和纵向间距均为 `Spacing/spacing-16`。

### 语音文件

[原画板 · example / 语音-文件](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-40)

左侧音频预览区宽 1016 px，与右侧 360 px 面板相隔 16 px。预览标题旁的“测试扬声器与音频”用 `HUG`，原稿为 135 × 36 px。换文案后按实际字体和内边距重新计算。

右侧“选择文件”和“运行”均用 `FILL`，分别为描边和实底。面板左右各留 16 px，两个按钮分行显示，均为 328 × 36 px。“选择文件”所在内层已宽 328 px，直接填满。“运行”靠面板底部，底边留 16 px。

### 姿态库过渡参数

[原画板 · example / 任务编排-姿态库-过渡参数](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-329)

左侧 1056 px 工作区含快捷姿态、搜索、表格和分页。240 px 搜索框旁的“删除”用 `FIXED`，96 × 36 px，与输入框相隔 16 px。

右侧 320 px 面板上方预览姿态，下方编辑过渡参数。底部“删除”“保存”均用 `FILL`，在 288 px 内容区中相隔 12 px，各宽 138 px。相同的“删除”在两处服从各自容器。

### 地图手动建点

[原画板 · example / 底盘-地图管理-编辑-手动建点](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-536)

地图上方显示点位朝向说明。右侧 320 px 点位配置面板距工作区右边缘 24 px，面板左右各留 16 px，内容宽 288 px。

X、Y 输入框与下方“取消”“保存”沿同一组列边缘对齐。两列均分，列间距 12 px，各宽 138 px。地图底部工具栏里的独立图标按钮为 40 × 40 px。

### 地图管理与同步

[原画板 · example / 已链接机器人-未开始同步地图](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11023-1203)

机器人已连接，地图尚未开始同步。地图管理面板宽 1392 px，左右各留 16 px。工具栏用两端对齐，左侧筛选区宽 336 px，右侧按钮组按内容收拢到 320 px。“批量操作”“历史地图”“开始建图”均为 `FIXED`，各 96 × 36 px，间距为 `Spacing/spacing-16`。

表格宽 1360 px，表头和三条示例数据各高 48 px。地图类型和更新时间两列均分剩余宽度。缩略图列显示“查看”，同步地图列显示“同步”，操作列依次为“编辑地图”“下发”“删除”。分页靠右下，页数由数据生成。

# Token 速查

## color · 20

| 路径 | 值 | 引用 |
|---|---|---|
| `color/text/primary` | `#FFFFFF` | `base/white/50` |
| `color/text/secondary` | `rgba(255, 255, 255, 0.8)` | `base/white/100` |
| `color/text/tertiary` | `rgba(255, 255, 255, 0.6)` | `base/white/200` |
| `color/text/quaternary` | `rgba(255, 255, 255, 0.4)` | `base/white/300` |
| `color/text/quinary` | `rgba(255, 255, 255, 0.2)` | `base/white/400` |
| `color/fill/primary` | `rgba(255, 255, 255, 0.07)` | `base/white/700` |
| `color/fill/secondary` | `rgba(255, 255, 255, 0.04)` | `base/white/800` |
| `color/bg/primary` | `#0A0A0A` | `base/dark/900` |
| `color/bg/secondary` | `#1C1A19` | `base/dark/800` |
| `color/other/main` | `#FE8812` | `base/orange/500` |
| `color/other/sucess` | `#89E8AF` | `base/green/400` |
| `color/other/error` | `#EB5252` | `base/red/500` |
| `color/other/mintgreen` | `#B0FF8F` | `base/mintgreen/500` |
| `color/other/blue` | `#A7E8FE` | `base/blue/300` |
| `color/other/sky` | `#A4BCFD` | `base/sky/500` |
| `color/other/purple` | `#A897FF` | `base/purple/300` |
| `color/other/lavender` | `#D79BE4` | `base/lavender/500` |
| `color/other/pink` | `#FF97CB` | `base/pink/300` |
| `color/other/orange` | `#FFD392` | `base/orange/200` |
| `color/other/yellow` | `#FAD96D` | `base/yellow/300` |

## boder · 3

| 路径 | 值 | 引用 |
|---|---|---|
| `boder/press` | `rgba(255, 255, 255, 0.8)` | `base/white/100` |
| `boder/primary` | `rgba(255, 255, 255, 0.4)` | `base/white/300` |
| `boder/secondary` | `rgba(255, 255, 255, 0.12)` | `base/white/500` |

## font · 15

| 路径 | 值 | 引用 |
|---|---|---|
| `font/weight/bold` | `500` | — |
| `font/weight/meidum` | `400` | — |
| `font/weight/regular` | `300` | — |
| `font/size/primary` | `12px` | — |
| `font/size/secondary` | `14px` | — |
| `font/size/tertiary` | `16px` | — |
| `font/size/quaternary` | `18px` | — |
| `font/size/quinary` | `20px` | — |
| `font/size/senary` | `24px` | — |
| `font/lineheight/primary` | `18px` | — |
| `font/lineheight/secondary` | `22px` | — |
| `font/lineheight/tertiary` | `24px` | — |
| `font/lineheight/quaternary` | `28px` | — |
| `font/lineheight/quinary` | `30px` | — |
| `font/lineheight/senary` | `32px` | — |

## Spacing · 14

| 路径 | 值 | 引用 |
|---|---|---|
| `Spacing/spacing-0` | `0px` | — |
| `Spacing/spacing-2` | `2px` | — |
| `Spacing/spacing-4` | `4px` | — |
| `Spacing/spacing-6` | `6px` | — |
| `Spacing/spacing-8` | `8px` | — |
| `Spacing/spacing-10` | `10px` | — |
| `Spacing/spacing-12` | `12px` | — |
| `Spacing/spacing-14` | `14px` | — |
| `Spacing/spacing-16` | `16px` | — |
| `Spacing/spacing-20` | `20px` | — |
| `Spacing/spacing-24` | `24px` | — |
| `Spacing/spacing-32` | `32px` | — |
| `Spacing/spacing-40` | `40px` | — |
| `Spacing/spacing-48` | `48px` | — |

## raidos · 12

| 路径 | 值 | 引用 |
|---|---|---|
| `raidos/radius-0` | `0px` | — |
| `raidos/radius-2` | `2px` | — |
| `raidos/radius-4` | `4px` | — |
| `raidos/radius-6` | `6px` | — |
| `raidos/radius-8` | `8px` | — |
| `raidos/radius-10` | `10px` | — |
| `raidos/radius-12` | `12px` | — |
| `raidos/radius-16` | `16px` | — |
| `raidos/radius-20` | `20px` | — |
| `raidos/radius-24` | `24px` | — |
| `raidos/radius-28` | `28px` | — |
| `raidos/radius-full` | `999px` | — |

## base · 112

| 路径 | 值 | 引用 |
|---|---|---|
| `base/white/900` | `rgba(255, 255, 255, 0.02)` | — |
| `base/white/800` | `rgba(255, 255, 255, 0.04)` | — |
| `base/white/700` | `rgba(255, 255, 255, 0.07)` | — |
| `base/white/600` | `rgba(255, 255, 255, 0.1)` | — |
| `base/white/500` | `rgba(255, 255, 255, 0.12)` | — |
| `base/white/400` | `rgba(255, 255, 255, 0.2)` | — |
| `base/white/300` | `rgba(255, 255, 255, 0.4)` | — |
| `base/white/200` | `rgba(255, 255, 255, 0.6)` | — |
| `base/white/100` | `rgba(255, 255, 255, 0.8)` | — |
| `base/white/50` | `#FFFFFF` | — |
| `base/dark/900` | `#0A0A0A` | — |
| `base/blue/900` | `#002A4D` | — |
| `base/blue/800` | `#0F4D79` | — |
| `base/blue/700` | `#2875A5` | — |
| `base/blue/600` | `#4DA3D1` | — |
| `base/blue/500` | `#7CD4FD` | — |
| `base/blue/400` | `#91DFFD` | — |
| `base/blue/300` | `#A7E8FE` | — |
| `base/blue/200` | `#BDF0FE` | — |
| `base/blue/100` | `#D2F6FF` | — |
| `base/blue/50` | `#E8FCFF` | — |
| `base/sky/900` | `#000A4D` | — |
| `base/sky/800` | `#142479` | — |
| `base/sky/700` | `#354CA5` | — |
| `base/sky/600` | `#667FD1` | — |
| `base/sky/500` | `#A4BCFD` | — |
| `base/sky/400` | `#B2C8FD` | — |
| `base/sky/300` | `#BFD4FE` | — |
| `base/sky/200` | `#CDDFFE` | — |
| `base/sky/100` | `#DAE9FF` | — |
| `base/sky/50` | `#E8F2FF` | — |
| `base/dark/800` | `#1C1A19` | — |
| `base/purple/900` | `#3D1D86` | — |
| `base/purple/800` | `#4C25A7` | — |
| `base/purple/700` | `#5B2CC9` | — |
| `base/purple/600` | `#693EE0` | — |
| `base/purple/500` | `#7D52F4` | — |
| `base/purple/400` | `#8C71F6` | — |
| `base/purple/300` | `#A897FF` | — |
| `base/purple/200` | `#CAC0FF` | — |
| `base/purple/100` | `#DCD5FF` | — |
| `base/purple/50` | `#EFEBFF` | — |
| `base/lavender/900` | `#34004D` | — |
| `base/lavender/800` | `#571372` | — |
| `base/lavender/700` | `#7F3498` | — |
| `base/lavender/600` | `#AA61BE` | — |
| `base/lavender/500` | `#D79BE4` | — |
| `base/lavender/400` | `#E0A9E9` | — |
| `base/lavender/300` | `#E8B8EF` | — |
| `base/lavender/200` | `#F0C8F4` | — |
| `base/lavender/100` | `#F8D8FA` | — |
| `base/lavender/50` | `#FFE8FF` | — |
| `base/orange/900` | `#4D1C00` | — |
| `base/orange/800` | `#793202` | — |
| `base/orange/700` | `#A54B06` | — |
| `base/orange/600` | `#D2680B` | — |
| `base/orange/500` | `#FE8812` | — |
| `base/orange/400` | `#FEA43D` | — |
| `base/orange/300` | `#FEBD67` | — |
| `base/orange/200` | `#FFD392` | — |
| `base/orange/100` | `#FFE7BD` | — |
| `base/orange/50` | `#FFF7E8` | — |
| `base/red/900` | `#4D000A` | — |
| `base/mintgreen/900` | `#0D4D00` | — |
| `base/mintgreen/800` | `#267911` | — |
| `base/mintgreen/700` | `#4AA62E` | — |
| `base/mintgreen/600` | `#79D258` | — |
| `base/mintgreen/500` | `#B0FF8F` | — |
| `base/mintgreen/400` | `#C0FFA1` | — |
| `base/mintgreen/300` | `#CFFFB3` | — |
| `base/mintgreen/200` | `#DCFFC4` | — |
| `base/mintgreen/100` | `#E8FFD6` | — |
| `base/mintgreen/50` | `#F3FFE8` | — |
| `base/red/800` | `#740A15` | — |
| `base/red/700` | `#9C1B24` | — |
| `base/red/600` | `#C33338` | — |
| `base/red/500` | `#EB5252` | — |
| `base/red/400` | `#EF736E` | — |
| `base/red/300` | `#F3928B` | — |
| `base/red/200` | `#F7B1A9` | — |
| `base/red/100` | `#FBCFC8` | — |
| `base/red/50` | `#FFECE8` | — |
| `base/yellow/900` | `#4D2B00` | — |
| `base/yellow/800` | `#774904` | — |
| `base/yellow/700` | `#A16A0A` | — |
| `base/yellow/600` | `#CC8E13` | — |
| `base/yellow/500` | `#F6B51E` | — |
| `base/yellow/400` | `#F8C845` | — |
| `base/yellow/300` | `#FAD96D` | — |
| `base/yellow/200` | `#FBE796` | — |
| `base/yellow/100` | `#FDF3BF` | — |
| `base/yellow/50` | `#FFFCE8` | — |
| `base/green/900` | `#004D2B` | — |
| `base/green/800` | `#0E7243` | — |
| `base/green/700` | `#26975F` | — |
| `base/green/600` | `#48BD7E` | — |
| `base/green/500` | `#73E2A3` | — |
| `base/green/400` | `#89E8AF` | — |
| `base/green/300` | `#9FEEBC` | — |
| `base/green/200` | `#B6F3CB` | — |
| `base/green/100` | `#CFF9DC` | — |
| `base/green/50` | `#E8FFEE` | — |
| `base/pink/900` | `#8B1852` | — |
| `base/pink/800` | `#AD1F66` | — |
| `base/pink/700` | `#D0257A` | — |
| `base/pink/600` | `#E9358F` | — |
| `base/pink/500` | `#FB4BA3` | — |
| `base/pink/400` | `#FF68B3` | — |
| `base/pink/300` | `#FF97CB` | — |
| `base/pink/200` | `#FFC0DF` | — |
| `base/pink/100` | `#FFD5EA` | — |
| `base/pink/50` | `#FFEBF4` | — |
