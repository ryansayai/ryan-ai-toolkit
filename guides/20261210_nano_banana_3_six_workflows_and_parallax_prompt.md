# Nano Banana 3 六个硬核玩法：开源仓库、安装命令与 4K 视差官网指令

> **配套视频**：  
> - 《Nano Banana 3 上线：六个硬核玩法和开源 GitHub 仓库拆解》  
> - 《一段话做出 4K 视差官网：Nano Banana 3 接进反重力 3 步实操》  
> **整理出品**：Ryan的硅基补全计划  
> **来源与免责说明**：本资料玩法梳理参考自公开技术社区分享（含 X 创作者 `@GeekCatX`、`@fofrAI` 等原帖及各项目 GitHub 官方仓库）。文中与视频内提及的任何市场参考价均来自原作者经验整理，**不构成任何收益或接单承诺**；实操前请务必核对开源协议与素材版权。

---

## 一、6 大核心玩法与开源仓库速查表

Nano Banana 3 的本质突破不是单纯“把图画得更好看”，而是**原生 4 通道 RGBA 透明背景 + 自动拆层补全被遮挡区域 + 精准色号控制 + 多帧角色一致性**——让图片直接变成可被代码组装的「零件」。

| 序号 | 玩法名称 | 核心能力亮点 | 开源仓库 / 入口 | 协议与版权提醒 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **4K 2.5D 视差滚动官网** | 一句话生成前景/中景/远景分层透明图，滚动产生立体景深，并让反重力自截手机/电脑端验稿 | 谷歌 Gemini 团队官方开源：<br>`google-gemini/demolab`（`nano-banana-parallax` Skill） | **Apache-2.0**（商用友好，推荐首选上手） |
| **2** | **Live2D 动态虚拟头像** | 单张角色立绘自动拆分为最多 47 个独立零件层，生成会眨眼、跟鼠标转头的动态头像 | GitHub 搜索：<br>`langcore-live2d-studio`（仓库自带 Skill） | **代码 AGPL-3.0**；**自带示例角色素材为 CC BY-NC-ND 4.0（严禁商用）**，接单务必使用客户自有版权立绘 |
| **3** | **游戏多帧动作精灵图生成器** | 上传任意照片，并行生成透明底多帧动作序列图，支持实时画布预览与导出 PNG + JSON 图集 | 直接用下方第三节提示词在反重力内一键搭建（基于 `@fofrAI` 原帖思路） | 自研工具页面，注意上传底图的版权归属 |
| **4** | **照片实时 3D 重打光** | 由单张照片生成深度图与法线图，在浏览器中拖动虚拟光源实时重新打光 | 社区演示思路：深度/法线图 + WebGL / Three.js 光照渲染 | 适合电商产品精修、人像光影预览 |
| **5** | **系列化透明图标 / 贴纸 / 包装** | 锁定 HEX 品牌色与统一画风，批量生成免抠透明底贴纸、UI 图标与产品包装视觉 | 直接结合透明背景参数 + 严格风格约束词批量生成 | 交付前务必核对文字拼写与细节瑕疵 |
| **6** | **Flow 点选抽主体做 2.5D 镜头** | 在 Flow 中点选画面主体分离层次，制作带空间景深推进的 2.5D 动态镜头 | Google Flow 创作工具 | 视账号所在地区与订阅档位开放情况 |

---

## 二、首选上手实战：2 步做出 2.5D / 4K 视差滚动官网

### 第 1 步：安装官方视差网站 Skill

在反重力（Antigravity）项目终端运行以下命令（**推荐仅装到当前项目**，避免污染全局技能库）：

```bash
npx skills add google-gemini/demolab --skill nano-banana-parallax
```

> **零代码装法**：也可以直接把下面这句话发给反重力对话窗口，让它代劳：
> ```text
> 请帮我用 skills 安装器，安装 google-gemini/demolab 仓库里的 nano-banana-parallax 技能，仅安装到当前项目里。
> ```

### 第 2 步：发送 4 要素生成指令（把【】替换成你的产品）

```text
用内置的 Nano Banana 3 帮我做一个视差滚动落地页：
1. 主题：【你的产品，比如精品冷萃咖啡品牌】
2. 配色：主色 #0B0E14，强调色 #FACC15，不要紫蓝渐变。
3. 生成 3 组透明的前景、中景图层，加一张干净的远景，做成可以平滑滚动的 2.5D 视差首页；透明图不要棋盘格，不要多余投影。
4. 写完后用浏览器截取手机端和电脑端滚动到 0%、50%、100% 的画面，自己检查文字对比度和遮挡，修好再交给我。
```

> **为什么这样写最不容易出“AI 塑料脸”？**  
> ① 明确锁死主色与强调色 HEX，并禁用紫蓝渐变；  
> ② 明确声明“不要棋盘格、不要多余投影”；  
> ③ 要求 AI 在交付前自己用浏览器做手机端 + 电脑端三段滚动截图自检，把文字被背景吃掉的问题提前修干净。

---

## 三、玩法三复刻提示词：游戏动作精灵图生成器

### 中文复刻版（直接发给反重力即可搭建）

```text
请帮我搭建一个轻量、简洁、质感克制的网页小工具，用来展示并调用 Nano Banana 3（gemini-nano-banana-3）的原生 4 通道 RGBA 透明底生成能力（response_format.background: 'transparent', mime_type: 'image/png'）和多帧角色一致性能力：
1. 支持用户上传任意一张照片作为角色精灵图的底图；
2. 把几个新颖、不俗套的示例收纳在折叠抽屉（Examples drawer）里，不要堆在顶部主导航栏；
3. 允许用户选择游戏视角（横版过关 platformer / 等轴 2.5D isometric / 俯视 top-down）和一个动作（例如 jump 跳跃）；
4. 并行生成一整套清晰、透明底的多帧动作精灵图；
5. 提供一块干净、无多余背景杂物的交互式预览画布，实时测试动画循环；
6. 支持一键导出透明 PNG 序列帧大图，以及对应的 JSON 帧坐标图集（atlas）。
```

### 原版英文提示词（来自 `@fofrAI` 公开分享）

```text
Build a fast, simple, finessed web app showcasing Nano Banana 3 (gemini-nano-banana-3) native 4-channel RGBA transparency (response_format.background: 'transparent', mime_type: 'image/png') and multi-frame character consistency. Let people upload any photo as the basis of the sprite. Tuck a few fresh, non-cliche examples behind an Examples drawer, not the main nav. Allow users to pick a view (platformer, isometric, top-down) and an action ("jump"), generate a crisp transparent multi-frame sprite sheet in parallel, test it on a clean interactive canvas (no game graphics or scenery), and export the transparent PNG sheet plus JSON atlas.
```

---

## 四、实操必看 4 大避坑清单

1. **千万别写「棋盘格」或「放在地板上」**：想强调透明底时，提示词里绝不要出现“棋盘格 / checkerboard”，否则模型会真的把灰白格子画进图片像素里；也别写“站在地板上”，会带出多余接地阴影破坏透明抠图。
2. **放大图片时只传图、别带多余文字**：触发高分辨率超分放大时，仅传母图，附加多余修改文本容易直接报错。
3. **同一张图别连续修改超过 4–5 轮**：反复在生成图上二次迭代会导致画质衰减变糊；正确习惯是先定好一张清晰母图，后续所有分支修改都从母图重新出发。
4. **账号与能力可用性提醒**：不同地区和订阅档位在反重力中直接调用 Nano Banana 3 的权限与额度可能存在差异，请以自己账号后台实际可用模型列表为准。

---

**资料全部免费**，最新版都在飞书：https://tcn3iq6zlpv5.feishu.cn/wiki/ITgNw3VaDihMnokk6OEcNblXndh ｜ 交互官网：https://ryansayai.github.io  
**懒人用法**：可直接把 GitHub 仓库（`https://github.com/ryansayai/ryan-ai-toolkit`）丢给你的 AI / Agent 自动下载整理，自己直接看也行。

- **AI 自媒体交流群**：交流 AI 自媒体与搞钱，不想做免费群——**前 100 人 49 元**（交个朋友，不保证交付物，只为给大家建一个好的交流环境物，只为给大家建一个好的交流环境），**之后 99 元**，会在群里定时给大家答疑交流。口播、不露脸 IP、动效、选题、稿子，卡住了在群里问，我来回答。加微信 `ryansayai`，备注 **「进群」**。
- **一对一咨询 / 自媒体带做**：群友 **299 元/小时**，非群友 **499 元/小时**。专门弄你的账号（看视频、改稿子、做动效、搭不露脸 IP，先把问题发我，帮不上不收钱）。加微信 `ryansayai`，备注 **「咨询」**。
