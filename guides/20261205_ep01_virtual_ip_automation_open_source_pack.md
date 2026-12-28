# EP01 开源资料包｜把真人照片变成全自动虚拟 IP 视频（Ryan · 硅基补全计划）

> 配套视频：《不露脸也能做顶级个人 IP？手把手把真人照片变成全自动虚拟形象》
> 你可以直接复制里面的 **角色提示词模板 + 洪泛抠底 Python 脚本 + 白板渲染架构说明**，0 基础跑通属于你自己的虚拟 IP 教程流水线。

---

## 一、真人特征提炼公式（3 锚点法）

不要拿自拍直接让 AI“转二次元”，先写清你自己的 **3 个强视觉记忆锚点**：
1. **发型/头型剪影**（如：深棕黑蓬松向上微卷炸毛短发）
2. **招牌穿搭**（如：深炭灰 V 领针织开衫 + 纯白圆领 T 恤）
3. **专属道具 & 品牌主色**（如：发光反重力电光蓝 `#2563EB` 电容麦克风）

---

## 二、4 组核心母版提示词模板（替换【】内容即可复用）

### 1. 主角锚点定稿图（16:9 书房主场）
```text
Full-bleed 16:9 warm cozy hand-drawn colored-pencil & watercolor illustration, soft dark-brown ink outlines, subtle paper grain.
Protagonist: 2-head-tall chibi creator based on reference photo, featuring:
- Signature Hair: 【替换：深棕黑蓬松微卷炸毛短发】
- Signature Eyes: Minimalist solid dark espresso-brown vertical oval/dot eyes with ONE tiny crisp white upper-left catchlight dot (NO hollow blank white eyes, NO overly complex anime sclera).
- Signature Outfit: 【替换：深炭灰 V 领针织开衫 + 纯白圆领 T 恤】
- Pose & Vibe: Sitting at a sunlit light-wood desk, smiling warmly, raising one hand in a friendly explaining gesture, 3 tiny 【替换：#2563EB electric-blue】 comic spark strokes near hair.
- Studio Props: 【替换：Glowing electric-blue cylindrical condenser microphone】, mechanical keyboard, softly blurred sunlit dual monitors behind.
Negative constraints: NO text, NO subtitles, NO outer white frame/border, NO watermark.
```

### 2. 标准三视图 + 多套场景穿搭总表（锁死 100% 一致性）
```text
Using the attached character anchor image as strict identity lock (exact same hair silhouette, solid espresso-brown dot eyes, warm colored-pencil linework):
Generate a 16:9 clean off-white paper turnaround & wardrobe sheet with 5 full-body figures evenly spaced in one horizontal row:
1. Front view (Outfit 1: 【日常教程穿搭】)
2. Side profile view (Outfit 1, facing right)
3. Back view (Outfit 2: 【硬核科技穿搭】)
4. Front 3/4 view (Outfit 3: 【商业认知穿搭】)
5. Front 3/4 view (Outfit 4: 【轻装过场穿搭】)
Negative constraints: NO text, NO numbers, NO grid lines, NO borders.
```

### 3. 左下角常驻声波圆头像 · 6 宫格微表情表（含精准对口型帧）
```text
Using the attached character anchor image as strict identity lock:
Generate a 16:9 clean 3x2 grid of 6 chest-up busts on a flat solid pale off-white background (#FAF9F6), generous margin around each bust, ZERO borders/grid lines/text:
- Row 1 Col 1: Talking open smile (head centered, mouth happily open)
- Row 1 Col 2: Listening closed smile (IDENTICAL head scale & position to Col 1 for lip-sync!)
- Row 1 Col 3: Excited eureka (curved ^ ^ smiling eyes + 3 brand-color sparks)
- Row 2 Col 1: Thinking (hand on chin + subtle brand-color question mark)
- Row 2 Col 2: Shocked (tiny "o" mouth + brand-color sweat drop)
- Row 2 Col 3: Confident wink + crisp thumbs-up
```

### 4. 章节过场 · 4 帧纯白底侧身行走循环精灵图
```text
Using the attached character anchor image as strict identity lock:
Generate a 16:9 4-frame right-facing side-view walking cycle sprite sheet on a PURE SOLID WHITE background (#FFFFFF).
Outfit: 【轻装过场穿搭】.
4 evenly spaced full-body figures aligned on the exact same horizontal ground baseline:
1. Contact -> 2. Down/Recoil -> 3. Passing -> 4. Opposite Stride.
Negative constraints: NO ground shadows, NO floor line, NO grid boxes, NO text, NO props.
```

---

## 三、核心防坑代码：边界洪泛抠底（白 T 恤 / 白球鞋零穿洞！）

普通按颜色去白会把人物内部的白衣服一起抠成透明洞。下面这段 Python 脚本利用角色闭合深棕描边，**只从四条外边界向内漫水填充去背**，并自动按水平前景区间切割 4 帧行走精灵图：

```python
from collections import deque
import numpy as np
from PIL import Image

def flood_remove_bg(img_rgb: Image.Image, white_thresh: int = 236, sat_thresh: int = 22) -> Image.Image:
    arr = np.array(img_rgb.convert("RGB"), dtype=np.int16)
    h, w, _ = arr.shape
    r, g, b = arr[:, :, 0], arr[:, :, 1], arr[:, :, 2]
    lum = (r + g + b) // 3
    sat = np.maximum(np.maximum(r, g), b) - np.minimum(np.minimum(r, g), b)
    is_bg = (lum >= white_thresh) & (sat <= sat_thresh)

    visited = np.zeros((h, w), dtype=bool)
    bg = np.zeros((h, w), dtype=bool)
    q = deque()
    for x in range(w):
        for y in (0, h - 1):
            if is_bg[y, x] and not visited[y, x]:
                visited[y, x] = True; q.append((y, x))
    for y in range(h):
        for x in (0, w - 1):
            if is_bg[y, x] and not visited[y, x]:
                visited[y, x] = True; q.append((y, x))

    while q:
        cy, cx = q.popleft()
        bg[cy, cx] = True
        for ny, nx in ((cy-1, cx), (cy+1, cx), (cy, cx-1), (cy, cx+1)):
            if 0 <= ny < h and 0 <= nx < w and not visited[ny, nx] and is_bg[ny, nx]:
                visited[ny, nx] = True; q.append((ny, nx))

    alpha = np.where(bg, 0, 255).astype(np.uint8)
    return Image.fromarray(np.dstack([arr.astype(np.uint8), alpha]), mode="RGBA")
```

---

## 四、工业化生产 5 步检查清单

1. **配音永远排第一**：先出人声音轨并提取精确到 `0.1s` 的时间轴 + `30fps` 音量包络 `envelope[]`；
2. **先出《全片视觉编排表》**：一行对应一镜头（镜头号 / 起止秒 / 文案 / A或B-roll / 动效 / 头像情绪）；
3. **弹簧物理动效**：用阻尼弹簧 `1 - exp(-damping*p) * cos(stiffness*p)` 取代生硬匀速动画；
4. **先渲 1 分钟样片 + 抽帧 5 维质检**：重点查 `文字压脸 / 手机端字号 / 边界溢出 / 口型同步 / 节奏卡拍`；
5. **双轨导出**：同时保留「带垫乐音效成片」与「纯人声+卡点音效成片」，便于二次精修。

---

**资料全部免费**，最新版都在飞书：https://tcn3iq6zlpv5.feishu.cn/wiki/ITgNw3VaDihMnokk6OEcNblXndh ｜ 交互官网：https://ryansayai.github.io  
**懒人用法**：可直接把 GitHub 仓库（`https://github.com/ryansayai/ryan-ai-toolkit`）丢给你的 AI / Agent 自动下载整理，自己直接看也行。

- **AI 自媒体交流群**：交流 AI 自媒体与搞钱，不想做免费群——**前 100 人 49 元**（交个朋友，不保证交付物，只为给大家建一个好的交流环境物，只为给大家建一个好的交流环境），**之后 99 元**，会在群里定时给大家答疑交流。口播、不露脸 IP、动效、选题、稿子，卡住了在群里问，我来回答。加微信 `ryansayai`，备注 **「进群」**。
- **一对一咨询 / 自媒体带做**：群友 **299 元/小时**，非群友 **499 元/小时**。专门弄你的账号（看视频、改稿子、做动效、搭不露脸 IP，先把问题发我，帮不上不收钱）。加微信 `ryansayai`，备注 **「咨询」**。
