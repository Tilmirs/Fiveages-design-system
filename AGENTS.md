# Fiveages design system

能用变量表示的属性优先使用变量。先读可见样式和原始绑定 `bindings`，再查 `suggestedBindings` 及 `tokenOverrides`。只在语义与数值等价时补齐引用，保留局部透明度和未覆盖的数值。

界面统一使用阿里巴巴普惠体 3.0（`Alibaba PuHuiTi 3.0`）。Web 端使用 `var(--fa-font-family)`，确认字体已加载，并检查表单控件的字体继承。

处理 Fiveages 界面、组件或 Token 请求时，先读取 [Dark 模式技能](fiveages-design/SKILL.md)。在当前仓库中，将 `$fiveages-design` 后的“设计”“实现”“查色”“检查”按该文件的快捷指令处理。仅加载任务涉及的 [样例](fiveages-design/references/examples.md) 和 [变量](fiveages-design/references/tokens.json)。

按钮宽度按所在容器和文案确定。全宽按钮随页面或面板伸缩，左右各留 16 px（`Spacing/spacing-16`）。父级已留边时直接填满内容区。组件展示宽度仅供参考。

此仓库提供 Dark 模式组件。原始画板、变量路径及别名是核对依据。用户需要其他模式或新状态时，标明哪些是扩展设计。
