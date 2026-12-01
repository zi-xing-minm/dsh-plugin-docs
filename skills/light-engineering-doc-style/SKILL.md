---
name: light-engineering-doc-style
description: 生成或修改独立 HTML 页面/文档站/报告页时套用的浅色工程文档风格。This skill should be used whenever creating, rewriting, or restyling a standalone HTML file — especially documentation sites, plugin pages, Prompt collections, release notes, and technical reports. It defines a fixed visual system (米白网格底、左侧窄导航、白卡片、纯黑标题、英文小标签、浅色代码窗) and a reusable page template.
agent_created: true
---

# 浅色工程文档 HTML 风格

## 用途

把独立 HTML 页面统一成一套克制的技术文档风格：米白底 + 极淡网格、左侧固定窄导航、细线白卡片、纯黑大标题、等宽英文小标签、浅色代码块。目标是"离线可读、一眼看懂、能直接发布到开源仓库"，不是做炫酷落地页。

## 何时使用

- 新建或改写任何独立 `.html` 文件：文档站首页、插件说明、Skill 页、Prompt 集合、发布说明、技术报告。
- 把已有深色/霓虹风格 HTML 改成统一发布风格。
- 给多个 HTML 页面建立互相串联的导航结构。

不适用场景：用户明确要求其他视觉风格；需要后端/路由的成品 Web 应用；需要复杂可视化或重交互的产品界面。

## 核心规则

1. **先套模板，再填内容**。复制 `assets/page-template.html`，只替换标题、导航项、正文，不重写 CSS。
2. **颜色只用调色板**。完整变量表见 `references/style-spec.md`；禁止引入深色霓虹、渐变发光、彩色阴影。
3. **字体分工固定**：正文用系统无衬线栈，标签/编号/代码用等宽栈；中文标题不加英文字体。
4. **层级靠排版，不靠颜色**：黑底序号 + 纯黑标题 + 英文小标签；强调色只用于细左边框和小面积色块。
5. **代码窗用浅色**：白底、灰工具条、三色圆点、黑字；复制按钮黑底白字。
6. **作者归属优先**。自写内容显式标注作者；第三方代码、Prompt、插件必须高亮原作者和官方仓库链接，不把别人的东西写成自己的。不确定归属时先问，不要猜。
7. **发布向清理**：交付前移除本机绝对路径、内部称呼、真实令牌/Cookie/会话值；第三方源码通常只留作者署名 + 仓库链接 + 获取方式，不整份夹带。
8. **全站互通**：多页面时左侧导航列出全部页面，当前页用黑底白字选中态；相对路径链接，双击 `index.html` 即可离线浏览。
9. **交互保持简单**：复制按钮 + toast 反馈即可；不引外部 CDN、字体、脚本，保证断网可用。
10. **响应式与打印**：窄屏时侧栏转为顶部横排；打印时隐藏导航、按钮和 toast。

## 使用方式

1. 读取 `assets/page-template.html`，确认结构与注释里的可替换位置。
2. 按内容需要决定页面数量；先建 `index.html` 作为入口，再建各内容页。
3. 需要精确数值（色值、间距、字号、组件类名）时读取 `references/style-spec.md`，不要凭记忆改样式。
4. 修改后逐个用浏览器渲染检查：导航选中态、代码块是否溢出、作者标签是否醒目、移动端是否错位。
5. 交付前按核心规则第 7 条做一次敏感信息与归属复核。

## 资源

- `assets/page-template.html` — 可直接复制的完整页面骨架，含样式、导航、卡片、代码窗、复制脚本、footer。
- `references/style-spec.md` — 调色板、字号、组件清单、常见坑与发布检查清单。
