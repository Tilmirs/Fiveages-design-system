# Fiveages design system

**Dark 模式组件 · AI Design Skill**

全套组件统一使用 **阿里巴巴普惠体 3.0**（`Alibaba PuHuiTi 3.0`）。请在设计环境安装该字体，或在项目中加载对应的 Web 字体。仓库提供字体声明，字体文件需单独提供。

这套设计资源仅覆盖深色界面，包含 176 个 Design Token、23 条变量引用和 14 张 Figma 原图（8 张组件画板、6 张真实界面）。智能体可以据此设计界面、生成前端代码或核对已有组件。源文件中的模式名为 `Mode 1`，当前没有 Light 版本。

## 智能体快捷指令

**已安装技能**时，直接复制一条到 Codex 对话框，把任务替换为你的需求。

```text
$fiveages-design 设计 参考语音文件页，在右侧面板底部放一个全宽的“运行”按钮
$fiveages-design 设计 带搜索、日期筛选和分页的姿态管理页
```

```text
$fiveages-design 实现 用 React 和 CSS 变量实现日期输入框的默认、悬停和错误态
```

```text
$fiveages-design 查色 color/other/main
```

```text
$fiveages-design 检查 当前页面的按钮、输入框和表格，列出与 Dark 样例的差异
```

**直接使用仓库**时，在有权读取此仓库的智能体中发送下面这条提示词，无需先安装技能。

```text
读取 Tilmirs/Fiveages-design-system 中的 fiveages-design/SKILL.md，按相对路径加载 Token 和相关原图，用 Fiveages Dark 模式实现带搜索和分页的表格。
```

**在 Codex 中安装**时，下载 [技能压缩包](fiveages-design.zip)，解压后将整个 `fiveages-design` 文件夹放入目标项目的 `.agents/skills/`，确认入口为 `.agents/skills/fiveages-design/SKILL.md`。重新打开项目后使用 `$fiveages-design`。仅支持文本的智能体可直接读取 [单文件版](Fiveages-Design.md)。

## 真实界面案例

[6 张原图与布局说明](fiveages-design/references/examples.md#真实界面案例)来自 Figma 的 [example 页面](https://www.figma.com/design/AE5JoL7Rvkjttf7UTWdGZS/DesignSystem?node-id=11017-39)，每张均为 1440 × 900 px。

| 界面原图 | 参考布局 | 图层 |
|---|---|---|
| [首页](fiveages-design/assets/examples/home.png) | 任务卡等分按钮、故障列表和底部状态栏 | [JSON](fiveages-design/references/layers/home.json) |
| [整机自检](fiveages-design/assets/examples/self-check.png) | 摘要行固定按钮与两列结果卡 | [JSON](fiveages-design/references/layers/self-check.json) |
| [语音文件](fiveages-design/assets/examples/voice.png) | 同一页对照随文案伸缩与全宽按钮 | [JSON](fiveages-design/references/layers/voice.json) |
| [姿态库过渡参数](fiveages-design/assets/examples/pose-transition.png) | 同一页对照工具栏固定宽与面板双按钮 | [JSON](fiveages-design/references/layers/pose-transition.json) |
| [地图手动建点](fiveages-design/assets/examples/map-point.png) | 地图浮层、坐标输入和底部操作 | [JSON](fiveages-design/references/layers/map-point.json) |
| [地图管理与同步](fiveages-design/assets/examples/map-sync.png) | 地图名称筛选、工具栏三按钮和七列表格 | [JSON](fiveages-design/references/layers/map-sync.json) |

**全宽按钮随页面或面板伸缩，左右各留 16 px**，复用 `Spacing/spacing-16`。父级已有留白时，按钮直接填满内容区。语音页 360 px 面板的“运行”宽 328 px。地图建点页 320 px 面板的“取消”“保存”相隔 12 px，各宽 138 px。标题旁按钮可随文案伸缩，工具栏需要对齐时可用固定宽度。详见[按钮宽度和 CSS 示例](fiveages-design/references/examples.md#按钮宽度)。

![语音页的标题操作和两个全宽按钮](fiveages-design/assets/examples/voice.png)

## 组件样例

[查看全部 14 张原图与布局说明](fiveages-design/references/examples.md) · [按画板查图层和变量绑定](fiveages-design/references/layers/)

| 组件 | 画布内容 |
|---|---|
| [按钮](fiveages-design/assets/examples/button.png) | 4 种尺寸 × 4 个功能层级 |
| [输入控件](fiveages-design/assets/examples/input.png) | 选择、搜索、日期各 6 个状态 |
| [下拉菜单](fiveages-design/assets/examples/input-example.png) | 展开、选中、悬停与两种标签布局 |
| [表格与分页](fiveages-design/assets/examples/calendar.png) | 原页面名为 Calendar，日期字段见输入控件 |
| [图标](fiveages-design/assets/examples/icon.png) · [开关](fiveages-design/assets/examples/switch.png) | 单选、多选、方向、播放与开关状态 |
| [空状态](fiveages-design/assets/examples/empty.png) · [弹窗与顶部提示](fiveages-design/assets/examples/pop.png) | 无数据、无连接、语音、采集、确认与反馈 |

![选择、搜索和日期输入框的六种状态](fiveages-design/assets/examples/input.png)

紫色虚线是 Figma 组件集边界。实现界面时只取控件本身。

## 引用 Token

优先使用已有变量。图层文件中，`bindings` 保存 Figma 原始绑定，`suggestedBindings` 补充了 1,448 处建议，其中 1,425 处数值完全匹配，12 处使用等效全圆角，11 处使用基础颜色并保留 `tokenOverrides` 中的绘制透明度。示例中 14 px 按钮文字对应 `font/size/secondary`，12 px 水平内边距对应 `Spacing/spacing-12`。

在 [tokens.json](fiveages-design/references/tokens.json) 中读取 `tokens["color/other/main"]`，可得到基础色 `base/orange/500` 和解析值 `#FE8812`。Web 项目引入 [tokens.css](fiveages-design/assets/tokens.css) 后即可使用对应变量。

```css
.fiveages,
.fiveages :where(button, input, textarea, select) {
  font-family: var(--fa-font-family);
}

.fiveages-primary {
  font-family: var(--fa-font-family);
  font-size: var(--fa-font-size-secondary);
  font-weight: var(--fa-font-weight-meidum);
  background: var(--fa-color-other-main);
  color: var(--fa-color-text-primary);
  padding-inline: var(--fa-spacing-spacing-12);
}
```

原始路径保留 Figma 中的大小写与拼写，如 `Spacing`、`raidos`、`boder`、`font/weight/meidum` 和 `color/other/sucess`。源文件快照日期为 2026-12-28。
