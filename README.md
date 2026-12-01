# DSH 插件文档

按作者归属整理的 DeepSeek Harness 插件资料。**核心原则：谁的插件署名谁，不冒名顶替。**

## 目录内容

### 自写插件（作者 @zixing-ming）

| 文件 | 说明 |
| --- | --- |
| `plugin-compaction.html` | **上下文压缩** —— 通过 ID 触发的上下文压缩。诊断、修复、自动化、手动操作、故障恢复五段 Prompt |
| `plugin-goal-recovery.html` | **目标恢复** —— 故障恢复 / 目标追踪。按自检 FAIL 项走最短路径恢复 |
| `plugin-entry-launcher.html` | **入口启动器** dsh-entry-launcher —— 自写侧边栏入口插件，5 个文件完整源码 |

### 第三方插件（只给下载方式，不分发源码）

| 文件 | 说明 |
| --- | --- |
| `third-party-download.html` | **orcaterm-model-proxy** 原作者 @lyp0709、**dsh-workbuddy-connect** 原作者 @corrinehu。高亮署名 + 官方仓库 + 下载安装 Prompt |

### 其他

| 文件 | 说明 |
| --- | --- |
| `index.html` | 首页入口与作者归属总览 |
| `NOTICE.md` | 第三方来源、许可与免责声明 |
| `skills/light-engineering-doc-style/` | 本套 HTML 视觉风格提炼成的 WorkBuddy Skill，供以后写 HTML 直接套用 |

## 怎么用

- **浏览**：浏览器直接打开 `index.html`，无需服务、无需联网。左侧导航在 5 个页面间切换。
- **复制**：每段 Prompt / 每份源码右上角都有复制按钮。
- **给 Agent 用**：复制出来的 Prompt 自包含，直接贴给任意能读写文件、能执行命令的 Agent。
- **打印**：`Ctrl+P` 自动隐藏导航与按钮，只留正文。

## 关于作者归属

- 三个自写插件页面顶部用**黑底标签**标注「作者 · @zixing-ming」。
- 两个第三方插件页面用**橙底标签**标注原作者与官方仓库，且**整份源码已移除**，只留一段下载安装 Prompt。
- 这样公开仓库里不会出现「把别人的插件说成我们写的」的误导。

## 仓库

- 地址：<https://github.com/zi-xing-minm/dsh-plugin-docs>
- 本仓库同时收录 `skills/light-engineering-doc-style/`：需要新增同类 HTML 时，把该 Skill 装到 `~/.workbuddy/skills/` 即可复用同一套风格。

## 发布前检查

- 全文已扫描：无真实 Cookie / Token 值，参考站会话令牌未带入。
- 第三方源码已从文档中移除；如发布平台要求更严格的署名，可在仓库 README 再列一次作者。
- 路径、端口、版本号为当时实测记录，已注明「以实测为准」。
