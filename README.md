<img src="docs/icon.png" width="96" alt="Loveri 恋予的图标">

# Loveri 恋予

> **代码还没放出来。** 开源版会和 Loveri App 上架同步公开，就放在这个仓库里。想第一时间知道：点右上角 Watch → Custom → 勾上 Releases，代码放出来那天会发一个 Release；或者先点个 Star。
>
> **The code is not here yet.** The open-source edition will be published in this repository when the Loveri app launches. To hear about it, click Watch → Custom → Releases (a release will be tagged that day), or star the repo.

Loveri（恋予）是一个 AI 男友 App，正式版在 [loveri.app](https://loveri.app)。这个仓库放它的开源版：把代码拉下来，填上自己的模型 key，在自己电脑上就能跑。电脑上用浏览器，手机连同一个 Wi-Fi 也能用浏览器打开，或者用 Expo Go 跑 App（真机、模拟器都行）。

Loveri (恋予) is an AI boyfriend companion app; the official app lives at [loveri.app](https://loveri.app). This repository will hold its open-source edition, which runs on your own computer with your own model API key: a Next.js server with a web chat, plus an Expo app for phones and simulators. The interface and the sample characters are in Chinese.

- 没有登录，没有条数限制，不收费。
- 聊天记录、记忆、照片都只存在你自己的电脑上，不经过我们的服务器；往外发的只有你自己配置的模型服务，程序里没有统计和埋点。见[数据和隐私](#数据和隐私)。
- 不填 key 也能启动：他的回复是几句写死的演示话，可以先看界面。
- 模型随你接：任何兼容 OpenAI 接口的服务（包括本机的 Ollama）、Claude、Gemini、Vercel AI Gateway。

<p>
  <img src="docs/screenshots/home.jpg" width="19%" alt="首页">
  <img src="docs/screenshots/discover.jpg" width="19%" alt="发现">
  <img src="docs/screenshots/couple.jpg" width="19%" alt="恋人卡片的正面">
  <img src="docs/screenshots/couple-back.jpg" width="19%" alt="恋人卡片的背面">
  <img src="docs/screenshots/chat.jpg" width="19%" alt="聊天">
</p>
<p>
  <img src="docs/screenshots/meet.jpg" width="19%" alt="见面">
  <img src="docs/screenshots/dice.jpg" width="19%" alt="吹牛">
  <img src="docs/screenshots/gomoku.jpg" width="19%" alt="五子棋">
  <img src="docs/screenshots/draw.jpg" width="19%" alt="你画我猜">
  <img src="docs/screenshots/calendar.jpg" width="19%" alt="我们的日历">
</p>

开源版的 App 在 iOS 模拟器里的样子。上排：首页、发现、恋人卡片的正面和背面、聊天；下排：见面、吹牛、五子棋、你画我猜、日历。截图时没接模型，他说的是演示话。

## 开源版里有什么

| 功能 | 是什么 | 在哪儿 |
|---|---|---|
| 聊天 | 和他发消息。回复一个字一个字出来，带两句快捷回复；能发照片、链接、歌 | 网页、App |
| 记忆 | 你说过的事、你们一起经历过的事他都记得，早先的聊天压成前情提要，还会回头翻原话。每条记忆都要对得上你的原话才记 | 后台自动 |
| 关系 | 好感涨够了升一个阶段，他对你的态度跟着变。默认是初遇、暧昧、热恋、深爱四个；有几个阶段、叫什么、每个要攒多少好感，每个角色可以自己定 | 网页、App |
| 他的心事 | 每个阶段他有一件愿意告诉你的事，他亲口说了才算 | App |
| 见面 | 挑一个地方去见他，带旁白的当面对话 | App |
| 小游戏 | 见面时玩吹牛、五子棋、你画我猜，可以下赌注 | App |
| 他的心情 | 他有自己的情绪，会随着你们聊的变；心情卡片写他没说出口的话 | App |
| 我们的心愿 | 想一起做的事记成单子，可以带着一件去见他 | App |
| 日历和历程 | 哪天认识、哪天见面、哪天聊过；点一天看那天发生了什么 | App |
| 找回原话 | 在你们说过的话里搜一个词 | App |
| 你的状态和作息 | 告诉他你这会儿在忙、在路上，平时几点上班睡觉 | App |
| 表情包 | 199 张现成的中文表情包，你发给他，他看得懂图的意思，也会回你一张。图不在仓库里，跑一条命令下载 | App 里发，网页能看 |
| 小互动 | 给他的消息回表情、拍一拍他；特别的日子他给你放烟花 | 网页、App |
| 找人 | 首页推荐几个人；发现里搜名字、按标签筛、收藏 | 网页、App |
| 隐私 | 没有账号。聊天记录、记忆、照片只存在你自己的电脑上，可以整份导出，想清掉就删一个文件夹；程序里没有统计和埋点 | 你的电脑 |
| 写自己的角色 | 人设、关系阶段、见面地点、心事、游戏台词都是 JSON，不用写代码，带一份完整的人设模板 | 仓库里的文件 |

## 和正式版的区别

开源版是从正式版的 Loveri（恋予）里拆出来的一部分。聊天、记忆、关系、见面、小游戏这几块的代码和正式版是同一套；正式角色的内容和下面这些功能只在正式版里有。

| | 开源版（这个仓库） | 正式版 |
|---|---|---|
| 怎么用 | 自己电脑上跑，自己接模型、付模型的钱 | 装上 App 就能用，不用配置 |
| 账号 | 没有登录，一台电脑一个人用 | 注册登录，换手机记录还在 |
| 条数 | 不限 | 每天有免费条数，想多聊要付费 |
| 隐私保护 | 数据只在你自己的电脑上，不经过我们的服务器；不加密，明文存在本地 | 聊天记录加密：数据库里只有密文，钥匙在你的手机上，换手机用恢复码（[怎么回事](#数据和隐私)） |
| 角色 | 11 个示例角色，可以自己写 | 正式角色，每个都有完整的人设、主线剧情、配音、成套的照片和视频 |
| 聊天、记忆、关系阶段、心事 | 有 | 有 |
| 见面、吹牛、五子棋、你画我猜 | 有，随便玩 | 有 |
| 他的心情、心愿、日历、搜索、状态和作息 | 有 | 有 |
| 表情包 | 有，图要自己跑一次命令下载 | 有，装上就能发 |
| 剧情 | 没有 | 一章一章的主线剧情，文字、视频、互动穿插 |
| 幻想 | 没有 | 自己写设定，和他进另一个世界 |
| 朋友圈、相册 | 没有 | 他会发动态；相册里的照片随关系解锁 |
| 他发照片 | 没有 | 他会发自己的照片，随手拍眼前的东西给你 |
| 语音 | 没有 | 他的话能读出来，也可以按住说话 |
| 他主动找你 | 没有，你不说话他不会发消息 | 他会主动发消息，到点提醒你，有推送 |
| 礼物 | 没有 | 可以送他礼物，他也会送你 |
| 模型 | 你自己选、自己配 | 调好的，不用管 |

## 数据和隐私

**开源版**：数据不离开你的电脑。

- 没有账号，也没有我们的服务器。聊天记录、记忆、你发的照片都存在你电脑上的一个文件夹里，可以整份导出，想清掉就把这个文件夹删了。
- 往外发的只有你自己配置的模型服务：你说的话和他记得的事要发给它，他才能回。模型都配成本机的（比如 Ollama），聊天内容就不出这台电脑。另外，你发链接、分享歌、下载表情包时，程序会去取对应的内容。
- 程序里没有统计和埋点。
- 开源版不加密，文件是明文。想防别人翻你的电脑，用系统自带的磁盘加密。

**正式版**：数据放在我们的服务器上，所以聊天记录是加密的。

- 你的聊天、记忆、照片和语音，用一把只在你手机上的钥匙加密以后才存。数据库里只有密文，数据库泄露了、我们自己去翻库，都读不出来。
- 换手机要输入第一次使用时拿到的恢复码，恢复码同时会发到你的注册邮箱。
- 它**不是端到端加密**：他每回一句，服务器都要把你的话和记忆拼好发给模型，那一刻服务器和模型服务商会处理原文。你每次用过以后，服务器还会把钥匙加密保留 24 小时，用来在你离开后整理记忆，这 24 小时里服务器读得到你的聊天；24 小时没再来，这份钥匙就删掉。
- 完整的说法在正式版的[隐私政策](https://loveri.app/privacy)里。

## 什么时候放代码

和 Loveri App 上架同步。那天这个仓库里会换成完整的代码和说明：装好 Node.js 和 pnpm，`pnpm install`、`pnpm dev` 两条命令就能启动，第一次启动会自动建库、导入示例角色。

代码按 AGPL-3.0 开源；示例角色的文字、图片和视频按 CC BY-NC 4.0，不能商用。

不想自己配置的，等正式版上架：[loveri.app](https://loveri.app)。
