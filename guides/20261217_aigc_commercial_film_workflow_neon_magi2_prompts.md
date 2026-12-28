# 0 基础做 AIGC 商业大片工作流｜Gemini 4 Neon + MAGI-2 / Flow 四步流水线与 5 大案例提示词全集

> **配套视频**：《工作流：0 基础也能做 AIGC 商业大片！（提示词在主页群）》  
> **核心架构**：别把 AI 当许愿池，把它拆成「**总导演 + 后期总监（Gemini 4 Neon + Remotion）**」与「**高性价比拍片剧组（MAGI-2 / Flow）**」，用 1/10 级成本跑出高定大片质感，实现批量测款赛马。

---

## 一、普通人直接照抄的 4 步商业大片出片流程

1. **第一步：别当提示词工程师，当甩手甲方**  
   别闷头憋 300 字英文词。直接把对标爆款参考片，或一句大白话（产品、目标质感、画幅、时长）丢给 AI。
2. **第二步：让 Gemini 4 Neon 先拆骨、再写分镜（严守 1 条铁律）**  
   让它提取参考片的叙事节奏、情绪转折与逐秒分镜。**铁律：永远不要把品牌文字、UI 和信息卡片塞进视频提示词里生成**（模型画字极易乱码），所有文字动效留到第 4 步用代码叠。
3. **第三步：先用图片模型锁「锚定图」，再喂给视频模型批量拍片**  
   多角色或多镜头切换前，先用 Nano Banana 3 等图片模型出标准定妆照或商品暗棚基准图（A1–A9），再以「首帧 / 多图参考」喂给 MAGI-2 / Flow 批量出纯动态 1080p 镜头，锁死人物与产品一致性。
4. **第四步：Remotion 动效包装 + 返工去 PPT 味**  
   用代码叠极简排版、按鼓点波形硬切，再铺一层轻微 35mm 胶片颗粒与暗角。如果初版还有影楼 PPT 味，直接发返工指令：
   > **「砍掉所有多余副标题、编号和装饰框线，每幕只留一个视觉焦点，留白拉大、对比拉满。」**

---

## 二、4 条能省三天弯路的工程避坑指南

1. **复刻别做成复印机**：借壳换魂，偷原片「期待 → 反转」的情绪结构，把道具和梗换成你自己的创意（如猩猩拍绿钮掉香蕉 → 老虎拍绿钮天降战斧牛排雨）。
2. **统一防乱码尾巴**：每条视频提示词末尾固定加 `No on-screen text, no logos, no watermark, no subtitles.`，构图让主体处于画面中部偏上（给竖屏上方标题与下方字幕留出安全区）。
3. **视频进剪辑/Remotion 前统一转 30fps 恒定帧率**（解决 25fps 素材在 Windows 并发渲染时的寻帧错）：
   ```bash
   ffmpeg -i raw_clip.mp4 -vf fps=30 -c:v libx264 -crf 15 -bf 0 -g 10 -pix_fmt yuv420p clip_30fps.mp4
   ```
4. **先 360p/低分辨率验动作，定稿再升 1080p**：用低成本草稿先把运镜、构图和人物一致性跑对，再升级高清，预算直接省 2/3。

---

## 三、锚定基准图提示词（先用 Nano Banana 3 出图锁死一致性）

### A1 · 2 块钱土豆（Apple 发布会暗棚风）
```text
Studio product photograph of a single ordinary russet potato, dusty brown skin with natural eyes and small blemishes, floating in mid-air at the centre of a pitch-black seamless studio. One hard rim light from the upper left draws a thin silver edge along its silhouette; everything else falls off into deep black. 100mm macro lens, f/8, ultra-sharp skin texture. Minimalist premium tech-keynote product aesthetic. Vertical 9:16, subject slightly above centre. No text, no logo, no props.
```

### A2 · 冷萃咖啡杯（高定流体广告风）
```text
Studio product photograph of a tall, plain, unbranded clear glass filled with dark cold-brew coffee and large clear ice cubes, a thick layer of white milk foam on top, fine condensation droplets on the outside of the glass. Deep forest-green gradient backdrop, dramatic cool side light, glossy highlights. Vertical 9:16, glass slightly above centre. No text, no logo, no label or print on the glass.
```

### A3–A6 · 赛博女团 4 位原创成员（把 `[LOOK]` 替换为下方 4 组造型分别生成）
```text
Full-body fashion portrait of a fictional adult female pop performer in her early twenties, [LOOK]. Cyberpunk stage outfit: fitted techwear jacket with reflective panels, cargo trousers, platform boots, fully clothed. Neutral grey studio backdrop, even soft light, sharp facial detail, vertical 9:16. Original character, not resembling any real person. No text, no logo.
```
- **A3**：`short silver bob with blunt bangs, black outfit with thin cyan light strips`
- **A4**：`long black hair in a high ponytail, white and red outfit`
- **A5**：`pastel pink wolf-cut hair, lilac and chrome outfit`
- **A6**：`braided twin buns, warm brown skin, black and amber outfit`

### A7 · 女团四人同框舞台定妆（参考图：A3–A6）
```text
The four performers from the reference images standing in a diamond formation on a dark cyberpunk stage: a huge circular magenta neon ring overhead, a wet reflective black floor, light haze, cold white beams cutting through. Wide shot, everyone's face and outfit exactly as in their references. Vertical 9:16, group in the middle of the frame. No text, no logos.
```

### A8 · 商业广告主角老虎
```text
A majestic Bengal tiger sitting upright like a person behind a minimal white desk in a clean, bright studio set with soft daylight, looking calmly into the camera. A single large glossy green push-button sits on the desk. Photorealistic premium TV-commercial look, vertical 9:16, tiger slightly above centre. No text, no logo.
```

### A9 · 城市跑步品牌片主角跑者
```text
A fictional adult male runner in his late twenties, lean and athletic, in plain black running gear with no logos, standing on an empty city street at golden hour with the sun low behind him. Teal-and-orange cinematic film grade, 35mm film grain, vertical 9:16. Original character. No text, no logos.
```

---

## 四、5 大商业案例逐镜头视频提示词（适配 MAGI-2 / Flow / Seedance / 可灵）

### 案例 1｜2 块钱土豆 → Apple 发布会高定质感
- **C1-A 暗棚悬浮冷白扫光（首帧 = A1 · 8s）**
```text
The potato from the first frame hovers motionless in a pitch-black studio and rotates very slowly clockwise. A narrow vertical blade of cold white light sweeps across the frame from left to right over about three seconds, raking across the skin so every pore and ridge catches the light, then fades out. Camera: locked off, extremely slow push-in of about five percent. Lighting: one cold white key, deep black background, no fill. Look: minimalist tech-keynote product film, crisp, high contrast, subtle film grain. Composition: potato slightly above centre, top fifth and bottom third kept dark and empty. Audio: low airy room tone, a soft whoosh as the light passes. No on-screen text, no logos, no watermark, no subtitles.
```
- **C1-B 微距露珠星芒（参考 = A1 · 6s）**
```text
Extreme macro shot on the skin of the potato from the reference: a single clear water droplet sits on the surface. Focus racks from the skin texture to the droplet; as it lands in focus, a tiny four-point star glint blooms on its highlight and fades. Camera: macro probe lens, very slow lateral slide. Lighting: cold white point light, black background, very shallow depth of field. Look: premium product commercial, ultra-detailed. Composition: droplet slightly above centre. Audio: near silence, one delicate crystalline chime as the star appears. No on-screen text, no logos, no watermark, no subtitles.
```
- **C1-C 光刃切出黄金内核（首帧 = A1 · 8s）**
```text
In slow motion, a razor-thin horizontal plane of white light slices cleanly through the floating potato from the first frame. The two halves separate and drift apart, revealing an interior that glows like molten gold; warm light spills out and fine golden particles float in the air. Camera: slow 15-degree arc around the potato. Lighting: black studio, cold white edge light, warm golden glow from inside. Look: luxury keynote reveal, high contrast, high-frame-rate slow-motion feel. Composition: potato centred slightly above middle. Audio: one sharp clean slice, then a deep warm swell. No on-screen text, no logos, no watermark, no subtitles.
```
- **C1-D 暗棚无缝亮成纯白画廊（参考 = A1 · 8s）**
```text
The potato from the reference rests on a small white plinth in a pitch-black studio. Over four seconds the darkness brightens seamlessly until the whole space becomes an infinite, shadowless pure-white gallery; the potato stays perfectly still and in focus, casting a soft contact shadow. Camera: locked off, very slow pull-back. Look: minimalist white-gallery product launch, soft even light, immaculate. Composition: potato and plinth in the middle of the frame. Audio: a gentle rising air tone that resolves softly. No on-screen text, no logos, no watermark, no subtitles.
```

### 案例 2｜9.6 秒饮品商业流体大片
- **C2-A 冷萃奶盖流瀑（首帧 = A2 · 8s）**
```text
Slow-motion close-up: thick white milk foam overflows the rim of the glass from the first frame and cascades down the outside in a smooth, silky waterfall while the dark cold brew swirls underneath. Camera: slow tilt down following the cascade. Lighting: cool side light, deep green backdrop, glossy highlights on the liquid. Look: high-end beverage commercial, ultra slow motion, crisp liquid detail. Composition: glass rim slightly above centre at the start. Audio: soft thick liquid flow. No on-screen text, no logos, no labels, no watermark, no subtitles.
```
- **C2-B 失重咖啡豆与浓缩液飞溅（文生视频 · 6s）**
```text
Roasted coffee beans and round spheres of espresso float weightlessly in mid-air against a deep green backdrop, slowly rotating; then a burst sends the espresso into a high-speed splash crown, droplets frozen in super slow motion as beans tumble through the frame. Camera: slow dolly forward through the floating beans. Lighting: warm rim light on the beans, cool fill on the liquid. Look: premium coffee commercial, ultra-detailed liquid, shallow depth of field. Composition: action centred, upper fifth and lower third kept calm. Audio: a muffled whoosh, then a crisp splash. No on-screen text, no logos, no watermark, no subtitles.
```
- **C2-C 冰块碰撞与原生倒液音效（空杯首帧 · 8s）**
```text
Close-up of a plain clear glass: three large clear ice cubes drop in one after another, clinking sharply against the glass; then a stream of dark espresso pours in and blooms into the milk below in slow marbled swirls. Camera: locked-off macro with a slight push-in. Lighting: cool backlight making the ice glow, deep green backdrop. Composition: glass slightly above centre. Audio is important: crisp ice clinks, the gurgle of pouring liquid, a soft fizz — no music. No on-screen text, no logos, no labels, no watermark, no subtitles.
```

### 案例 3｜30 秒四人赛博女团唱跳 MV
- **C3-A 四人齐舞不崩脸（首帧 = A7 · 8s）**
```text
The four performers from the first frame break into a tight, synchronized hip-hop routine on the beat — sharp arm hits, a unison spin, a quick formation shift — under the magenta neon ring; beams sweep through the haze and the wet floor reflects every move. Camera: low-angle slow push-in, then a slight orbit to the right. Look: polished music-video style, crisp, high-contrast neon, every face consistent with the first frame. Composition: group in the middle of the frame. Audio: a punchy 120 BPM electronic beat with hard kick drums, no lyrics. No on-screen text, no logos, no watermark, no subtitles.
```
- **C3-B 近景自然对口型（参考 = A3 + A7 · 8s）**
```text
Close-up of the silver-bob performer from the reference singing straight to camera on the neon stage, natural lip and jaw movement, confident expression, small head turns on the beat; magenta rim light, cyan fill, haze behind her. Camera: close-up with a gentle handheld sway. Look: polished music-video style, face identical to the reference. Composition: face slightly above centre. Audio: her voice singing a short wordless melodic hook ("oh-oh-oh") over a punchy electronic beat. No on-screen text, no logos, no watermark, no subtitles.
```
- **C3-C 鼓点爆点定格（首帧 = A7 · 6s）**
```text
On a massive bass drop, the magenta neon ring flashes to pure white; the four performers hit a final freeze pose in perfect unison, hair and jackets still settling. Camera: a fast snap zoom from wide to medium on the drop, then holds. Look: polished music-video style, neon contrast. Composition: group centred. Audio: build-up riser, then a heavy bass drop. No on-screen text, no logos, no watermark, no subtitles.
```

### 案例 4｜爆款广告借壳换魂：老虎 + 战斧牛排雨
- **C4-A 按绿钮 → 天降战斧牛排雨（首帧 = A8 · 8s）**
```text
The tiger from the first frame calmly reaches out and presses the big glossy green button on the desk with one paw. A beat of silence — then thick raw tomahawk steaks begin raining down from above in slow motion, landing softly around the desk while the tiger looks up with satisfied calm. Camera: locked-off medium shot with a slight push-in on the button press. Lighting: bright soft studio daylight, clean white set. Look: witty premium TV commercial, photorealistic. Composition: tiger slightly above centre. Audio: a satisfying button click, a short pause, then heavy meaty thuds. No on-screen text, no logos, no watermark, no subtitles.
```
- **C4-B 叼青铜虎首（参考 = A8 · 6s）**
```text
Studio portrait: the tiger from the reference slowly turns its head toward camera, gently holding an ancient bronze tiger-head sculpture in its jaws — green patina, intricate cast details — with a dignified expression. Camera: slow dolly-in. Lighting: warm museum spotlight from above, dark background. Look: premium commercial, photorealistic, shallow depth of field. Composition: head slightly above centre. Audio: low ambient hum, a soft metallic clink. No on-screen text, no logos, no watermark, no subtitles.
```
- **C4-C 虎头人身《思想者》石雕（文生视频 · 6s）**
```text
A grey granite statue of a tiger-headed human figure seated in the pose of Rodin's The Thinker, chin resting on its hand, displayed on a plinth in a quiet museum hall. Camera: slow 30-degree orbit at eye level. Lighting: soft skylight from above, long gentle shadows. Look: photorealistic premium ad, calm and witty. Composition: statue centred slightly above middle. Audio: quiet museum ambience, faint distant footsteps. No on-screen text, no logos, no plaques, no watermark, no subtitles.
```

### 案例 5｜35 秒影视级城市跑步品牌片
- **C5-A 黄金时刻逆光贴地跟拍（参考 = A9 · 8s）**
```text
Ground-level tracking shot racing alongside the runner's feet and calves on an empty city street at golden hour; the sun sits low directly behind him and flares into the lens; each footfall kicks up fine dust that glows in the backlight. Camera: low gimbal tracking at running speed with a slight bounce. Look: cinematic sports-brand film, teal shadows and orange highlights, 35mm film grain, anamorphic flare. Composition: feet in the middle band of the frame. Audio: rhythmic footfalls, breathing, wind. No on-screen text, no logos on clothing or shoes, no watermark, no subtitles.
```
- **C5-B 音乐骤停，只留心跳和喘息（参考 = A9 · 6s · 保留原生音效）**
```text
Extreme close-up of the runner's face: sweat on his brow, eyes locked forward, breathing hard; the golden city behind him dissolves into soft bokeh. Camera: tight close-up with a slight handheld drift that gradually slows into slow motion. Look: teal-and-orange film grade, 35mm grain. Composition: eyes slightly above centre. Audio is important: no music at all — only a heavy heartbeat and ragged breathing, close and intimate. No on-screen text, no logos, no watermark, no subtitles.
```
- **C5-C 夕阳剪影海报落版（参考 = A9 · 8s）**
```text
Wide shot: the runner stops at the end of an empty bridge and stands still, silhouetted against an enormous setting sun, the city skyline behind him and a long shadow stretching toward camera. Keep the upper third of the frame as clean sky. Camera: very slow push-in on a long lens. Look: movie-poster composition, teal-and-orange grade, 35mm grain. Audio: wind and a distant city hum. No on-screen text, no logos, no watermark, no subtitles.
```

---

**资料全部免费**，最新版都在飞书：https://tcn3iq6zlpv5.feishu.cn/wiki/ITgNw3VaDihMnokk6OEcNblXndh ｜ 交互官网：https://ryansayai.github.io  
**懒人用法**：可直接把 GitHub 仓库（`https://github.com/ryansayai/ryan-ai-toolkit`）丢给你的 AI / Agent 自动下载整理，自己直接看也行。

- **AI 自媒体交流群**：交流 AI 自媒体与搞钱，不想做免费群——**前 100 人 49 元**（交个朋友，不保证交付物，只为给大家建一个好的交流环境物，只为给大家建一个好的交流环境），**之后 99 元**，会在群里定时给大家答疑交流。口播、不露脸 IP、动效、选题、稿子，卡住了在群里问，我来回答。加微信 `ryansayai`，备注 **「进群」**。
- **一对一咨询 / 自媒体带做**：群友 **299 元/小时**，非群友 **499 元/小时**。专门弄你的账号（看视频、改稿子、做动效、搭不露脸 IP，先把问题发我，帮不上不收钱）。加微信 `ryansayai`，备注 **「咨询」**。
