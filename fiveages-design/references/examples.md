# Fiveages 画布样例

先核对可见样式，再按 `bindings` → `suggestedBindings` 的顺序选取变量。后者来自对未绑定属性的检查。每张画板的 `bindingSummary` 给出原始绑定和补齐数量。布局的 `itemSpacing` 对应 `layout.gap`，`cornerRadius` 对应 `radius`。胶囊或圆形矩形在现有尺寸下可用 `raidos/radius-full`。若有 `tokenOverrides`，仅把其中的 `alpha` 应用到指定填充或描边一次。原始数值和图层记录可用于复核。

共 14 张原图，含 8 张组件画板和 6 张[真实界面案例](#真实界面案例)。图中紫色虚线是组件集边界。尺寸单位为 px，标题和数值按源文件保留。

查找图层时，用 `id` 和 `parent` 连接父子关系。坐标保留 Figma 的 x、y，组内坐标遵循 Figma 坐标系。优先看 `visibleFills`、`visibleStroke` 与实际截图，再用 `bindings` 找 [Token](tokens.json)。部分隐藏绘制仍留有绑定。填充和描边中的 `alpha` 已包含绘制透明度，应用同一颜色变量时无需重复相乘。不同边宽度按上、右、下、左排列。图层 JSON 记录布局和样式摘要，渐变、矢量路径和混合效果请查原图或源节点。

案例的 `layoutSizingHorizontal` 和 `layoutSizingVertical` 是原始尺寸模式。遇到 `SPACE_BETWEEN`，由容器分配余量。单个可见子项的按钮不产生图文间距，即使原始 `gap` 记录为 213 px。

地图同步案例的 `sourceBindingIds` 与 `sourceVariables` 保留外部变量来源。`bindings` 使用经过集合、名称、模式、类型和数值核对的等价路径。6 张案例中有 5 处隐藏描边缺少对应的本地路径，保留在 `externalBindings`。多段文字按 `textRuns` 核对颜色与字重。

## 按钮

[原画板 · Button / dark](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11001-11676)　[图层与绑定](layers/button.json)

按钮组由 4 种尺寸与 4 个功能层级交叉组成，共 16 个变体。尺寸名与功能名是两条独立的轴。表内的宽度为组件展示值。全宽按钮随页面或面板伸缩，左右各留 16 px（`Spacing/spacing-16`），已有内边距时直接填满内容区。

| 原尺寸名 | 样例宽 × 高 | 左右内边距 |
|---|---:|---|
| 特大 | 96 × 40 | `Spacing/spacing-12` |
| 大号 | 96 × 36 | `Spacing/spacing-12` |
| 中等 | 96 × 32 | `Spacing/spacing-12` |
| 三级 | 64 × 28 | `Spacing/spacing-8` |

一级用 `color/other/main` 实底，二级用同色 1 px 内描边，三级用 `color/fill/primary` 实现半透明底，四级用 `boder/secondary` 描边。文字用 `color/text/primary`，14 px、400、AUTO。图标常为 16 × 16，通常与文字相距 4 px。特大一级在画面中只显示居中文字，该变体的原始间距为 −20 px，复用时核实图标显示状态。

![按钮 · Figma 原画板](../assets/examples/button.png)

### 按钮宽度

先选高度和功能层级，再根据按钮所在的容器确定宽度。组件样例的 96 px、64 px 只表示当时的宽度。保留按钮内部的文字、图标和内边距，宽度由布局决定，无需新增宽度 Token。

| 场景 | Figma 水平尺寸 | 使用规则 |
|---|---|---|
| 页面或面板中的全宽按钮 | `FILL` | 左右各留 16 px，使用 `Spacing/spacing-16`。父容器已留边时直接填满内容区，只计算一次。 |
| 同一行的两个等宽操作 | 两个都用 `FILL` | 整行沿用两侧留白，扣除 `Spacing/spacing-12` 后平分余宽。按所在案例保留主次顺序。 |
| 标题旁随文案伸缩的按钮 | `HUG` | 按文字、可见图标、图文间距及两侧内边距计算。语音页“测试扬声器与音频”实测宽 135 px。 |
| 对齐的工具栏操作 | `FIXED` | 按原稿或明确要求取固定宽度。自检页“再次自检”和地图管理的三个工具栏按钮均为 96 × 36 px。 |

全宽和等分按当前容器计算。360 px 面板中的单按钮宽 328 px，320 px 面板中的双按钮各宽 138 px。容器改变时重算，检查长文案、图标和两侧留白。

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

## 真实界面案例

Figma 的 `example` 页共 6 张 1440 × 900 画板。下面的宽度按当前画板记录。工作区距页面边缘常见 24 px，面板内部常见 16 px。先确定按钮属于哪一层，再计算可用宽度。

### 首页

[原画板 · example / 首页](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-655)　[图层与绑定](layers/home.json)

机器人视图上方有告警提示，左侧任务卡和故障列表宽 320 px，距工作区左边缘 24 px。任务卡内的“暂停”和“中止”都用 `FILL`，两者间隔 12 px，各宽 138 px。橙色主操作“暂停”在左。

故障列表有 12 个文字图层沿用 PingFang SC。新界面统一使用阿里巴巴普惠体 3.0，复核时间与故障描述的换行。底部状态栏用白色叠加 6% 不透明度，只调整底色。

![首页 · Figma 原画板](../assets/examples/home.png)

### 整机自检

[原画板 · example / 运维-整机自检-正常](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-204)　[图层与绑定](layers/self-check.json)

工作区宽 1392 px。摘要行左侧显示机器人和检测结果，右侧“再次自检”用 `FIXED`，96 × 36 px。加宽时由摘要行分配剩余空间。

底盘系统、基础硬件、相机视觉和机械臂分成两列，列宽各 688 px，卡片横向和纵向间距均为 `Spacing/spacing-16`。

![整机自检 · Figma 原画板](../assets/examples/self-check.png)

### 语音文件

[原画板 · example / 语音-文件](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-40)　[图层与绑定](layers/voice.json)

左侧音频预览区宽 1016 px，与右侧 360 px 面板相隔 16 px。预览标题旁的“测试扬声器与音频”用 `HUG`，原稿为 135 × 36 px。换文案后按实际字体和内边距重新计算。

右侧“选择文件”和“运行”均用 `FILL`，分别为描边和实底。面板左右各留 16 px，两个按钮分行显示，均为 328 × 36 px。“选择文件”所在内层已宽 328 px，直接填满。“运行”靠面板底部，底边留 16 px。

![语音文件 · Figma 原画板](../assets/examples/voice.png)

### 姿态库过渡参数

[原画板 · example / 任务编排-姿态库-过渡参数](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-329)　[图层与绑定](layers/pose-transition.json)

左侧 1056 px 工作区含快捷姿态、搜索、表格和分页。240 px 搜索框旁的“删除”用 `FIXED`，96 × 36 px，与输入框相隔 16 px。

右侧 320 px 面板上方预览姿态，下方编辑过渡参数。底部“删除”“保存”均用 `FILL`，在 288 px 内容区中相隔 12 px，各宽 138 px。相同的“删除”在两处服从各自容器。

![姿态库过渡参数 · Figma 原画板](../assets/examples/pose-transition.png)

### 地图手动建点

[原画板 · example / 底盘-地图管理-编辑-手动建点](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-536)　[图层与绑定](layers/map-point.json)

地图上方显示点位朝向说明。右侧 320 px 点位配置面板距工作区右边缘 24 px，面板左右各留 16 px，内容宽 288 px。

X、Y 输入框与下方“取消”“保存”沿同一组列边缘对齐。两列均分，列间距 12 px，各宽 138 px。地图底部工具栏里的独立图标按钮为 40 × 40 px。

![地图手动建点 · Figma 原画板](../assets/examples/map-point.png)

### 地图管理与同步

[原画板 · example / 已链接机器人-未开始同步地图](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11023-1203)　[图层与绑定](layers/map-sync.json)

机器人已连接，地图尚未开始同步。地图管理面板宽 1392 px，左右各留 16 px。工具栏用两端对齐，左侧筛选区宽 336 px，右侧按钮组按内容收拢到 320 px。“批量操作”“历史地图”“开始建图”均为 `FIXED`，各 96 × 36 px，间距为 `Spacing/spacing-16`。

表格宽 1360 px，表头和三条示例数据各高 48 px。地图类型和更新时间两列均分剩余宽度。缩略图列显示“查看”，同步地图列显示“同步”，操作列依次为“编辑地图”“下发”“删除”。分页靠右下，页数由数据生成。

![地图管理与同步 · Figma 原画板](../assets/examples/map-sync.png)
