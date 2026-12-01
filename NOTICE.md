# NOTICE · 作者归属与许可

本目录为技术资料的整理与排版产物。**核心原则：谁的插件署名谁，不冒名顶替。**

## 作者归属

### 自写插件（作者 @zixing-ming）

| 内容 | 作者 | 许可 |
| --- | --- | --- |
| 上下文压缩（通过 ID 上下文压缩） | @zixing-ming | 见发布仓库许可 |
| 目标恢复（故障恢复 / 目标追踪） | @zixing-ming | 见发布仓库许可 |
| dsh-entry-launcher 源码（v0.1.0） | @zixing-ming | MIT |

### 第三方插件（原作者所有，本目录不分发源码）

| 插件 | 原作者 | 官方仓库 | 版本 | 许可 |
| --- | --- | --- | --- | --- |
| orcaterm-model-proxy | **@lyp0709** | [github.com/lyp0709/orcaterm-model-proxy](https://github.com/lyp0709/orcaterm-model-proxy) | 0.13.1 | MIT（以 package.json 声明为准） |
| dsh-workbuddy-connect | **@corrinehu** | [github.com/corrinehu/dsh-workbuddy-connect](https://github.com/corrinehu/dsh-workbuddy-connect) | 0.7.3 | MIT（以 package.json 声明为准） |

这两个第三方插件的**整份源码已从本目录移除**。文档中只保留作者署名、官方仓库链接与一段下载安装 Prompt，避免把别人的作品表现成我们自己的。请到作者官方仓库获取。

## 第三方服务与模型

- `orcaterm-model-proxy` 涉及 OrcaTerm（`orcaterm.ai`）与 `lightai.tencentcloud.com` 的网页登录 Cookie，属第三方集成；服务条款合规性由使用者自行确认。本目录**不包含任何真实 Cookie 或凭证值**。
- 文中提到的免费模型、额度与可用性为当时实测记录，可能随时间变化，请以服务方公告为准。
- DeepSeek Harness、WorkBuddy、OrcaTerm 等名称分别归各自权利人所有；本目录不主张任何权利，也不代表与上述主体存在关联或背书。

## 整理边界

- 本目录仅提供文档展示与 Prompt 文本，**不分发任何第三方可执行程序、安装包或密钥**。
- 文档中的操作（安装插件、修改配置、重启程序）请自行评估风险，先在可回滚环境中验证。
- Skill 中的指令按「实测、备份、密钥零接触、诚实回报」原则编写；执行结果由执行者负责。

## 许可

除第三方插件外，本目录的排版、样式与整理性文字采用 MIT License 发布；涉及 @zixing-ming 自写插件的著作权归作者所有。
