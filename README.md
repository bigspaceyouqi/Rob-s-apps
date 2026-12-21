# Rob's apps

我的各种小应用，每个应用一个文件夹。

| 应用 | 文件夹 | 网址 |
|---|---|---|
| 国际象棋老师 · Chess Teacher | `chess/` | https://bigspaceyouqi.github.io/Rob-s-apps/chess/ |
| 跟许银川学象棋 | `xu-yinchuan/` | https://bigspaceyouqi.github.io/Rob-s-apps/xu-yinchuan/ |

## 国际象棋老师
- 15 节互动课程：每种棋子的走法、将军和将死、王车易位、吃过路兵、兵的升变、子力价值、开局原则、和棋
- 和电脑对弈（简单 / 普通 / 困难），每一步都打分并说明理由，失误时给出更好的着法
- 电脑每一步都会解释为什么这样走；“提示”按钮显示老师推荐的着法
- 对局结束后自动复盘：下得好的地方、最需要改进的几步、悔过的棋、下一局要注意的习惯
- 中文 / English 切换

整个应用就是 `chess/index.html` 一个文件，用浏览器打开即可。

## 跟许银川学象棋
- 30盘许银川获胜的正式比赛对局（棋谱来自象棋巫师棋谱仓库 xqbase.com，每一步都核对过合法）
- 每一步讲“为什么这样走、有什么好处”，分开局、中局、残局；其中3盘为逐步人工精讲
- 猜一猜模式：轮到许银川走时先自己猜；执黑的对局自动翻转棋盘
- 许银川风格总结（稳、换、磨）和新手术语表
- 支持离线：联网打开一次后，没有网络也能使用（sw.js 离线缓存）

文件：`xu-yinchuan/index.html`（页面）、`xu-yinchuan/games.json`（棋谱和讲解数据）、`xu-yinchuan/sw.js`（离线缓存，更新内容时把里面的 VERSION 改一下）、`xu-yinchuan/manifest.webmanifest`（主屏幕图标设置）。
