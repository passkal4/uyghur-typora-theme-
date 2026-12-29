# UG (ئۇيغۇر) — Typora 维吾尔文 RTL 主题

一套为维吾尔文（阿拉伯字母）设计的 Typora 浅色主题合集。三个主题共享同一套字体层级、RTL 组件和结构变量，但视觉方向各不相同：`Ug Night` 采用 GitHub Light 白底灰线风格，`Ug Day` 保留原有的暖纸、藏红花、玉绿与深咖侧栏方案，`Ug Kitap` 是以书页、深青墨色、旧金细线和书布侧栏为核心的书籍主题；不包含黑色或深色主题。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `ug-night.css` | GitHub Light 主主题，Typora 主题菜单中显示为 `Ug Night`（文件名沿用，但实际为浅色） |
| `ug-day.css` | 原有暖纸日间主题，通过 `@import` 加载 `ug-night.css` 并覆盖暖色变量与原始装饰规则，菜单中显示为 `Ug Day` |
| `ug-kitap.css` | 书籍风格浅色主题，通过 `@import` 加载 `ug-night.css` 的字体与 RTL 基础，再独立设计纸页、墨色、旧金细节和侧栏，菜单中显示为 `Ug Kitap` |
| `fonts/` | 32 个 ALKATIP 字体文件；`ug-night.css` 通过相对路径直接引用，无需移动或改名 |
| `UG-THEME.md` | 本说明文档 |

## 安装

1. 打开 Typora：`偏好设置 / 文件 → 外观 → 打开主题文件夹`。
2. 将本文件夹内的 `ug-night.css`、`ug-day.css`、`ug-kitap.css` 和整个 `fonts/` 文件夹复制到该主题文件夹（即复制本 `uyghur-typora-theme` 文件夹内的全部内容）。
3. 重启 Typora，在 `主题` 菜单中选择 `Ug Night`（GitHub Light）、`Ug Day`（原有暖纸日间主题）或 `Ug Kitap`（书籍主题）。

> 注意：必须保留 `fonts/` 这个目录名和里面的原始文件名（包括 `.TTF` / `.ttf` 大小写），因为 CSS 中的 `@font-face` 按原文件名引用。

## 为维吾尔文做的设计

- **阅读节奏**：正文 17px、行高 1.95、段落间距 0.72em，给上下点、变音符号和上下伸出的笔画留足空间。
- **保持连写**：维吾尔文正文 `letter-spacing: 0`，不添加会切断阿拉伯字母连写的字距。
- **真实粗体**：正文与 H2–H6 使用 `ALKATIP Basma` 的 400 + 700 两套字形，粗体不是浏览器伪加粗；`ALKATIP Basma Tom` 同样注册了 400 / 700。
- **标题层级**：H1、目录 H1、侧栏大纲 H1 使用块面感强的 `ALKATIP Kufi`；H2–H6 与表头使用 `ALKATIP Basma`；引用使用 `ALKATIP Kitab`；界面与表格正文使用 `ALKATIP UI`。
- **避免伪斜体**：ALKATIP 没有斜体字形，`*强调*` 自动使用强调色（`--ug-emphasis`）而不做会破坏阿拉伯字母形态的倾斜。
- **GitHub Light 配色（Ug Night）**：纯白画布、`#d0d7de` 细灰边框、`#f6f8fa` 表格与代码底色；蓝色只用于链接、焦点、复选框与选区，不铺满页面。
- **原有日间配色（Ug Day）**：暖纸背景 `#faf6ee`、深藏红花强调色、玉绿斜体替代色和深咖色侧栏，并保留原有的 H2 右侧色条、渐变引用与菱形分隔线。
- **完整 RTL 组件**：项目符号/编号列表从右侧起排，任务复选框固定在右侧并与首行对齐；引用右边框、表格列顺序、表头、目录层级、脚注、侧栏文件名和大纲均按 RTL 处理。
- **混合方向隔离**：行内代码、链接、行内公式、公式块、Mermaid/图表、图片、YAML 元数据、脚注编号使用 `unicode-bidi: isolate` 或 LTR 方向，避免 URL、数字和代码把维吾尔文标点顺序带乱。
- **代码块**：代码保持 LTR；语法高亮全部使用变量，随主题切换。等宽字体链末尾追加 `ALKATIP Basma`，代码字符串里的维吾尔文也能正常显示。
- **双主题一致**：组件主体只读取 `--ug-*` 颜色变量；`ug-day.css` 恢复原有暖纸配色和 Day 的装饰层级，`ug-night.css` 保持 GitHub Light 的中性样式。
- **Windows Unibody / Megamenu**：下拉菜单、最近文件、主题预览、设置面板、侧栏和底部状态栏全部改用统一变量，不再出现“浅色主题固定深色文字”之类的不可读组合。
- **打印 / PDF**：`Ug Night` 打印为 GitHub Light 白底方案，`Ug Day` 保留原有暖纸打印配色；两者都会隐藏 UI 和标题 H1–H6 标记。
- **响应式**：小屏自动缩小标题与表格内边距并隐藏左侧标题标记；390px 宽度下无横向溢出。支持 `prefers-reduced-motion`。

## Ug Kitap 书籍主题

`ug-kitap.css` 的定位是“安静、讲究的阅读版本”，不使用高饱和渐变、霓虹色、粗边框或卡片堆叠：

- **纸页与桌面**：页面使用暖白纸色 `#fbf8f1` 与极淡的纸边层次，外圈是低对比亚麻色桌面 `#e9e2d4`；正文卡片只有 1px 细边与柔和投影。
- **墨色与点色**：标题和正文使用深墨色，链接与表格上下框使用深青蓝 `#285a78`，斜体替代使用茜草红 `#944936`，旧金 `#a5793d` 只用于细线、项目符号与少量装饰。
- **字体层级**：正文与引用使用 `ALKATIP Kitab`，粗体强制切换到带真实粗体的 `ALKATIP Basma`，H1 使用 `ALKATIP Kufi`。这样既有书籍字体的阅读质感，也不会产生破坏阿拉伯字母连写的伪粗体。
- **书页装饰**：H1 居中并配极细的旧金分隔线与小菱形；H2 用短金线和灰色细底线区分章节；`hr` 使用渐隐细线与中心小圆点。编辑器左侧的 H1–H6 技术标签在 Kitap 中隐藏，保持书页干净。
- **表格与代码**：表格改为经典账簿式上下墨线，不使用圆角卡片；代码块采用暖纸底、左侧深青蓝书脊线和低饱和墨色语法高亮。
- **侧栏与界面**：侧栏使用深墨绿灰书布色 `#202628`，选中项用旧金细条；主题菜单、设置面板和状态栏保持浅色纸面体系。
- **打印 / PDF**：打印时去除桌面纹理、卡片投影与 H1 菱形，保留纸白背景、深青表格线、暖纸代码块和完整语法配色。

## 全部字体与工具类

`ug-night.css` 注册了 `fonts/` 中全部 **32 个字体文件 / 30 个字族**。字体声明集中在 `ug-night.css` 第 1 节；可在 Markdown 中用行内 HTML 切换任意字体：

```html
<span class="ug-font-talik">تالىق خەت نۇسخىسى</span>
<span class="ug-font-kitab">كىتاب خەت نۇسخىسى</span>
<span class="ug-font-rukki">رۇككى خەت نۇسخىسى</span>
```

| CSS 类 | 字族 | 字重 | 说明 |
| --- | --- | --- | --- |
| `.ug-font-basma` | `ALKATIP Basma` | 400 / 700 | 默认正文；真实粗体 |
| `.ug-font-basma-tom` | `ALKATIP Basma Tom` | 400 / 700 | Basma 的 Tom 变体；真实粗体 |
| `.ug-font-kufi` | `ALKATIP Kufi` | 400 | 默认 H1 / 展示标题 |
| `.ug-font-kitab` | `ALKATIP Kitab` | 400 | 默认引用字体 |
| `.ug-font-ui` | `ALKATIP UI` | 400 | 默认界面 / 侧栏 / 表格正文 |
| `.ug-font-alkatip` | `ALKATIP` | 400 | 基础字体 |
| `.ug-font-alim` | `ALKATIP Alim` | 400 | 典雅正文风格 |
| `.ug-font-asliye` | `ALKATIP Asliye` | 400 | 文件名为 `ALKATIP Asliya.TTF`，字族名为 Asliye |
| `.ug-font-esliye` | `ALKATIP Esliye` | 400 | 传统正文风格 |
| `.ug-font-gezit` | `ALKATIP Gezit` | 400 | 报刊风格 |
| `.ug-font-gezit-tom` | `ALKATIP Gezit Tom` | 400 | 报刊 Tom 变体 |
| `.ug-font-jornal` | `ALKATIP Jornal` | 400 | 报刊风格（Jornal 拼写） |
| `.ug-font-jornal-tom` | `ALKATIP Jornal Tom` | 400 | Jornal Tom 变体 |
| `.ug-font-jurnal` | `ALKATIP Jurnal` | 400 | 报刊/杂志风格（Jurnal 拼写） |
| `.ug-font-jurnal-tom` | `ALKATIP Jurnal Tom` | 400 | Jurnal Tom 变体 |
| `.ug-font-kitab-tom` | `ALKATIP Kitab Tom` | 400 | Kitab Tom 变体 |
| `.ug-font-osmaniy` | `ALKATIP Osmaniy` | 400 | 奥斯曼风格 |
| `.ug-font-osmaniy-tom` | `ALKATIP Osmaniy Tom` | 400 | Osmaniy Tom 变体 |
| `.ug-font-elipbe` | `ALKATIP Elipbe` | 400 | 清晰识读风格 |
| `.ug-font-elipbe-tom` | `ALKATIP Elipbe Tom` | 400 | Elipbe Tom 变体 |
| `.ug-font-tor` | `ALKATIP Tor` | 400 | 经典正文风格 |
| `.ug-font-tor-tom` | `ALKATIP Tor Tom` | 400 | Tor Tom 变体 |
| `.ug-font-tuz` | `ALKATIP Tuz` | 400 | 规整正文风格 |
| `.ug-font-tuz-tom` | `ALKATIP Tuz Tom` | 400 | Tuz Tom 变体 |
| `.ug-font-rukki` | `ALKATIP Rukki` | 400 | 鲁克体，适合短句/引语 |
| `.ug-font-talik` | `ALKATIP Talik` | 400 | 塔利克体，适合装饰性短句 |
| `.ug-font-yazma` | `ALKATIP Yazma` | 400 | 手写/书法风格 |
| `.ug-font-yazma-tom` | `ALKATIP Yazma Tom` | 400 | Yazma Tom 变体 |
| `.ug-font-pinyin` | `ALKATIP Pinyin` | 400 | 仅拉丁/拼音转写子集，不含维吾尔文字母与数字，不参与正文回退 |
| `.ug-font-marka` | `ALKATIP Marka` | 400 | 装饰纹样字形，不是正文文字字体，不参与正文回退 |

其中 28 个可排正文的字族按“Basma → Basma Tom → Kitab → UI → 其它”的顺序组成 `--ug-font-alkatip-stack` 回退链，所以任何一个字体缺字时都会自动尝试同目录内的其它 ALKATIP 字体。`Marka` 会错误地把维吾尔文字母映射成装饰纹样、`Pinyin` 缺少维吾尔文字母，因此这两个只单独注册并提供工具类，不放入正文回退链。

## 自定义

### 更换默认正文字体

编辑 `ug-night.css` 顶部 `:root` 中的 `--ug-font-body`，例如改为 `Kitab`：

```css
--ug-font-body: "ALKATIP Kitab", "ALKATIP Basma", var(--ug-font-alkatip-stack), "Noto Naskh Arabic", "Segoe UI", Tahoma, sans-serif;
```

也可以只对单段使用工具类，无需改主题：

```html
<p class="ug-font-kitab">بۇ پاراگراف ALKATIP Kitab بىلەن كۆرسىتىلىدۇ.</p>
```

### 调整配色

- `Ug Night`（GitHub Light）：修改 `ug-night.css` 的 `:root` 中 `--ug-bg`、`--ug-text`、`--ug-accent`、`--ug-code-*` 等变量。
- `Ug Day`（暖纸）：修改 `ug-day.css` 中同名变量；侧栏默认保留原始深咖色，主画布为暖纸浅色。
- `Ug Kitap`（书籍）：修改 `ug-kitap.css` 顶部的 `--ug-page`、`--ug-desk`、`--ug-accent`、`--ug-brass`、`--ug-emphasis` 与 `--ug-*` 调色变量；纸页尺寸、书页装饰与打印规则也集中在同一文件中。
- 三个主题共享同一套结构变量（如 `--ug-quote-*`、`--ug-table-*`、`--ug-code-*`），各自的配色与装饰覆盖都集中在自己的文件里。

## 参考与字体授权

- 主题结构参考 Riwaq（MIT，Mohamed Elashri），组件与变量体系已为维吾尔文重写。
- ALKATIP 字体随主题打包在本文件夹的 `fonts/` 目录中，版权及授权归 ALKATIP / 原作者所有；主题只做本地引用，不改变字体授权。
