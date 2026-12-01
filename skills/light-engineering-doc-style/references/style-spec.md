# 风格规格（light-engineering-doc-style）

## 1. 视觉基调

- 背景：米白 `#fafaf8`，叠加 26px 极淡网格线（透明度 0.018）。
- 左侧固定 196px 白色窄导航，右边框 1px；当前页黑底白字。
- 顶栏 50px，半透明毛玻璃，等宽英文面包屑。
- 正文最大宽度 1000px，左右留白 44px，顶部 42px、底部 90px。
- 卡片白底、1px 细线、12px 圆角；悬停仅加深边框 + 极淡阴影。
- 标题纯黑 `#111113`，字重 720–760，负字距；不使用渐变文字。
- 强调色只用于细节：蓝 `#2f6fdb`、绿 `#0f9d6e`、琥珀 `#a86b00`、红 `#cf4a4a`。

## 2. 完整 CSS（直接用，不要重写）

```css
:root{
  --bg:#fafaf8; --paper:#fff; --paper2:#f6f6f3; --paper3:#f0f0ea;
  --ink:#111113; --ink2:#52525b; --ink3:#8b8b93;
  --line:#e6e6e1; --line2:#eeede8;
  --black:#111113; --blue:#2f6fdb; --green:#0f9d6e; --amber:#a86b00; --red:#cf4a4a;
  --mono:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace;
  --sans:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{color:var(--ink);font-family:var(--sans);line-height:1.7;background-color:var(--bg);
  background-image:linear-gradient(rgba(17,17,19,.018) 1px,transparent 1px),linear-gradient(90deg,rgba(17,17,19,.018) 1px,transparent 1px);
  background-size:26px 26px;-webkit-font-smoothing:antialiased;min-height:100vh;padding-left:196px}
a{color:inherit;text-decoration:none}
.side{position:fixed;inset:0 auto 0 0;width:196px;background:var(--paper);border-right:1px solid var(--line);
  display:flex;flex-direction:column;padding:22px 14px 16px;z-index:30}
.brand{display:flex;align-items:center;gap:10px;padding:0 6px 18px;border-bottom:1px solid var(--line2);margin-bottom:12px}
.brand .logo{width:34px;height:34px;flex:0 0 auto;border:1.5px solid var(--ink);border-radius:9px;display:grid;place-items:center}
.brand b{display:block;font-size:12.5px;font-weight:740;letter-spacing:-.2px}
.brand small{display:block;font:500 9.5px/1.5 var(--mono);color:var(--ink3);letter-spacing:.3px}
.nav{display:flex;flex-direction:column;gap:2px;flex:1;overflow:auto}
.nav .grp{font:600 9.5px/1 var(--mono);color:var(--ink3);letter-spacing:1.2px;padding:14px 10px 6px;text-transform:uppercase}
.nav a{display:flex;align-items:center;gap:9px;padding:9px 10px;border-radius:8px;font-size:12.6px;color:var(--ink2);transition:.16s}
.nav a:hover{background:var(--paper2);color:var(--ink)}
.nav a.on{background:var(--black);color:#fff;font-weight:650}
.nav a .ic{width:15px;height:15px;flex:0 0 auto;opacity:.7}
.nav a.on .ic{opacity:1}
.side-ft{border-top:1px solid var(--line2);padding-top:12px;display:flex;flex-direction:column;gap:8px}
.side-ft .ver{font:500 9.5px/1.6 var(--mono);color:var(--ink3)}
.topbar{height:50px;border-bottom:1px solid var(--line);background:rgba(250,250,248,.92);backdrop-filter:blur(8px);
  display:flex;align-items:center;padding:0 44px;font:500 11px/1 var(--mono);color:var(--ink3);letter-spacing:.3px;
  position:sticky;top:0;z-index:20}
.topbar b{color:var(--ink);font-weight:650}
.topbar .sep{margin:0 9px;color:#c6c6bf}
.topbar .right{margin-left:auto;font-size:10px}
.wrap{max-width:1000px;margin:0 auto;padding:42px 44px 90px}
header{padding:4px 0 26px;position:relative}
.hero{display:flex;align-items:flex-start;gap:18px;flex-wrap:wrap}
.hero-txt{flex:1 1 420px;min-width:0}
.badge{display:inline-flex;align-items:center;gap:8px;font:600 10.5px/1 var(--mono);letter-spacing:.9px;
  color:var(--blue);background:var(--paper);border:1px solid var(--line);padding:8px 12px;border-radius:100px;margin-bottom:18px}
.badge .dot{width:6px;height:6px;border-radius:50%;background:var(--green)}
.badge.mine{color:var(--ink);border-color:var(--ink)}
.badge.theirs{color:var(--amber);border-color:#e3c98d;background:#fffaf0}
h1{font-size:clamp(27px,4.4vw,42px);line-height:1.18;letter-spacing:-.9px;font-weight:760;color:var(--ink);margin-bottom:12px}
.sub{font-size:15px;color:var(--ink2);max-width:790px;line-height:1.75}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:20px}
.chip{font:500 11.8px/1 var(--sans);color:var(--ink2);background:var(--paper);border:1px solid var(--line);padding:8px 12px;border-radius:7px}
.chip b{color:var(--ink);font-weight:680}
.author{display:inline-flex;align-items:center;gap:7px;font:600 12px/1 var(--mono);padding:8px 13px;border-radius:7px}
.author.mine{background:var(--ink);color:#fff}
.author.theirs{background:#fff6e5;color:#8a5a00;border:1px solid #e8cf9a}
section{margin-top:38px}
section+section{border-top:1px solid var(--line);padding-top:30px}
.sec-h{display:flex;align-items:center;gap:10px;margin-bottom:16px}
.sec-h .n{font:700 11px/1 var(--mono);color:#fff;background:var(--black);width:24px;height:24px;border-radius:7px;display:grid;place-items:center}
.sec-h h2{font-size:17px;font-weight:720;letter-spacing:-.2px}
.sec-h .hint{font-size:11px;color:var(--ink3);margin-left:auto;font-family:var(--mono)}
.grid{display:grid;gap:13px}
.g2{grid-template-columns:repeat(2,1fr)}
.g3{grid-template-columns:repeat(3,1fr)}
@media(max-width:760px){.g2,.g3{grid-template-columns:1fr}}
.card{background:var(--paper);border:1px solid var(--line);border-radius:12px;padding:17px 19px;transition:.18s;position:relative;overflow:hidden}
.card:hover{border-color:#cdcdc5;box-shadow:0 6px 22px rgba(17,17,19,.05)}
.card .ic{font:600 10.5px/1 var(--mono);color:var(--blue);letter-spacing:.6px;margin-bottom:10px;display:block}
.card h3{font-size:14px;font-weight:690;margin-bottom:6px;color:var(--ink)}
.card p{font-size:12.8px;color:var(--ink2);line-height:1.72}
.card.rule{border-left:3px solid var(--red)}.card.rule .ic{color:var(--red)}
.card.ok{border-left:3px solid var(--green)}.card.ok .ic{color:var(--green)}
.card.warn{border-left:3px solid var(--amber)}.card.warn .ic{color:var(--amber)}
.card.key{border-left:3px solid var(--green)}.card.key .ic{color:var(--green)}
.card code,.lead code,td code{font:12px/1.5 var(--mono);color:var(--blue);background:var(--paper3);padding:2px 5px;border-radius:4px}
.lead{font-size:13.4px;color:var(--ink2);margin-bottom:16px;line-height:1.8}
.lead b{color:var(--ink);font-weight:680}
.code-card{background:var(--paper);border:1px solid var(--line);border-radius:12px;overflow:hidden;margin-bottom:15px}
.code-bar{display:flex;align-items:center;gap:8px;padding:10px 14px;background:var(--paper2);border-bottom:1px solid var(--line)}
.tl{display:flex;gap:6px}.tl i{width:10px;height:10px;border-radius:50%;display:block;background:#dcdcd5}
.tl i:nth-child(1){background:#e3a49e}.tl i:nth-child(2){background:#e6c98d}.tl i:nth-child(3){background:#a9cfa9}
.code-title{font:500 11.2px/1 var(--mono);color:var(--ink3);margin-left:6px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.copy{margin-left:auto;font:600 11.5px/1 var(--sans);color:#fff;background:var(--black);border:1px solid var(--black);
  padding:8px 12px;border-radius:7px;cursor:pointer;transition:.18s;display:flex;align-items:center;gap:6px;flex:0 0 auto}
.copy:hover{background:#34343a}.copy:active{transform:translateY(1px)}
pre{margin:0;padding:18px 20px 22px;overflow:auto;max-height:560px;font:12.4px/1.75 var(--mono);
  color:#27272c;white-space:pre;tab-size:2;background:var(--paper)}
.prompt-block{margin-bottom:24px}
.pb-head{display:flex;align-items:baseline;gap:11px;margin-bottom:10px;flex-wrap:wrap}
.pb-head .idx{font:700 11px/1 var(--mono);color:#fff;background:var(--black);padding:5px 8px;border-radius:6px}
.pb-head h3{font-size:15px;font-weight:710}
.pb-head .desc{font-size:11.8px;color:var(--ink3)}
.checks{display:grid;gap:8px}
.check{display:flex;align-items:flex-start;gap:11px;font-size:13px;color:var(--ink2);background:var(--paper);
  border:1px solid var(--line);border-radius:9px;padding:10px 14px}
.check .box{width:17px;height:17px;flex:0 0 auto;border:1.5px solid var(--green);border-radius:5px;margin-top:2px;
  display:grid;place-items:center;color:var(--green);font:bold 11px/1 var(--sans)}
.toast,#toast{position:fixed;bottom:26px;left:50%;transform:translateX(-50%) translateY(18px);background:var(--black);color:#fff;
  font:600 13px/1 var(--sans);padding:11px 20px;border-radius:9px;opacity:0;pointer-events:none;transition:.25s;
  box-shadow:0 10px 30px rgba(0,0,0,.16);z-index:99}
.toast.show,#toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
footer{margin-top:48px;padding-top:20px;border-top:1px solid var(--line);display:flex;flex-wrap:wrap;gap:12px;
  justify-content:space-between;font:11.5px/1.7 var(--mono);color:var(--ink3)}
footer b{color:var(--ink2);font-weight:650}
@media(max-width:900px){body{padding-left:0}.side{position:static;width:auto;inset:auto;border-right:0;border-bottom:1px solid var(--line);padding:14px 16px}
  .brand{border:0;padding:0 0 8px;margin:0}.nav{flex-direction:row;overflow-x:auto;gap:3px;padding-bottom:2px}
  .nav .grp{display:none}.nav a{white-space:nowrap;padding:8px 10px}.side-ft{display:none}
  .topbar{padding:0 20px}.wrap{padding:30px 20px 70px}}
@media print{.side,.topbar,.copy,.copyall,.toast,#toast{display:none!important}body{padding:0}.wrap{max-width:none}}
```

## 3. 组件用法

| 类名 | 用途 | 要点 |
|---|---|---|
| `.side` / `.nav a.on` | 左侧导航 | 当前页加 `.on`；分组用 `.nav .grp` |
| `.badge` / `.badge.mine` / `.badge.theirs` | 页头小标签 | `.theirs` 用于第三方归属提示 |
| `.author.mine` / `.author.theirs` | 作者署名 | 自写黑底白字，第三方橙底深字 |
| `.sec-h .n` | 章节序号 | 01 / 02 / 03，黑底白字方块 |
| `.card` + `.ok/.warn/.rule/.key` | 信息卡 | 细左边框表语气，不要整块填色 |
| `.code-card` / `.copy` / `pre` | 代码与 Prompt | 内容必须转义 `<` `>` `&` |
| `.idxcard` | 首页入口卡 | 配 `.arw` 箭头，整卡可点 |
| `.check` / `.check .box` | 自检清单 | 方框打勾，纯装饰 |
| footer | 页脚 | 左侧归属，右侧版本/许可 |

## 4. 常见坑

- 代码块内容必须先 HTML 转义，否则 Prompt 里的 `<script>` 会执行。
- 复制按钮要在 `btn.dataset.label` 保存原文，否则 toast 后按钮文字回不去。
- 导航用相对路径；多页面放在同一目录，别混子目录。
- 不要用外部字体/图标 CDN；图标用内联 SVG 或 `var(--mono)` 字符。
- 不要把第三方源码整份塞进页面再署自己的名——先确认归属，拿不准就问。
- 窄屏隐藏侧栏分组标题，否则导航会挤出屏幕。

## 5. 交付前检查

- [ ] 所有页面渲染无重叠、无截断；导航选中态正确
- [ ] 代码块有内容、复制按钮数量与代码块数量一致
- [ ] 无本机绝对路径、无内部称呼、无真实令牌/会话值
- [ ] 第三方内容已高亮原作者与官方仓库，未夹带其源码
- [ ] 离线打开 `index.html` 可浏览全站
