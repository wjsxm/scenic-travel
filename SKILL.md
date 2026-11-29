---
name: scenic-travel
description: Use when the user wants reusable scenic travel poster prompts, geometric landscape illustration prompts, or 地点替换式风景插画提示词 in 3:4 portrait or 4:3 landscape format. Not for architecture-dominated city posters or photorealistic images.
---

# 风景旅行海报提示词

只需地点和可选画幅，输出风格一致的完整英文提示词。保留钴蓝、暖米白、灰绿、微量朱红、几何色块、硬边阴影和细腻纸纹。自然景观为主体，前景花草不过大。

## 输入与输出

- 从用户消息或上下文提取地点。没有地点且用户要实际提示词时，只询问地点；若用户要模板，保留 `[PLACE]`。
- 默认 3:4；“竖版/竖屏”对应 3:4，“横版/横屏”对应 4:3。明确数字优先。其他比例需说明本 skill 支持的两种比例，不静默改成 16:9。
- 将地点填入下面模板，仅插入所选的一段构图。输出可直接复制的完整英文 prompt，附一句中文画幅设置提醒。不要只给追加片段，或要求用户自己删除旧构图。
- 用户只换地点时，维持已选比例；不要询问花海、公路等构图选项。让模型根据当地景观选择取景，不强制雪山、湖泊、巴士或花海。英文地点名不确定时可保留用户原名。
- 默认仅写提示词；用户明确要求出图时才调用所在环境的图像工具，并同步设置画幅（如支持）。不自动发布、上传或创建 GitHub 内容。

## 构图段（二选一）

### 3:4

Portrait composition, 3:4 aspect ratio. A spacious, nature-dominated scene with a clear foreground, middle ground and distant background. Build depth vertically from a modest foreground through an open middle distance to distant landforms and sky. Prioritize sweeping views, openness and a balanced sense of distance. Use natural contours, shorelines or trails where appropriate to guide the eye into the landscape.

### 4:3

Landscape composition, 4:3 aspect ratio. A spacious, nature-dominated scene with a clear foreground, middle ground and distant background. Let the terrain and distant landforms extend broadly across the frame, with open scenery reaching both side edges. Keep the foreground shallow enough to preserve expansive middle-distance views. Use natural contours, shorelines or trails where appropriate to guide the eye across and into the landscape.

## 固定模板

将 `[PLACE]` 和 `[COMPOSITION]` 替换后交付，不残留内部占位符（用户索要模板时可保留地点占位符）。

```text
A scenic landscape illustration of [PLACE], in a modern flat geometric illustration style with a refined vintage travel poster aesthetic.

Show the location’s most recognizable natural features, characteristic terrain and regional vegetation. Choose a viewpoint and composition that suit the place, preserving its distinctive geographic identity.

[COMPOSITION]

Keep foreground vegetation modest in scale and secondary to the overall landscape. Render flowers and grasses, where present, as delicate small details within broader shapes of terrain. Avoid oversized flowers, extreme close-ups or foreground elements that block the view.

Any people or vehicles should be tiny, sparse and secondary to the scenery, providing a subtle sense of scale. Balance simplified large landscape forms with intricate small details.

A cohesive palette led by rich cobalt and ultramarine blues, balanced with warm ivory highlights, muted sage and olive greens, and restrained vermilion accents where appropriate. Adapt these colors to the local landscape without forcing elements that do not belong.

Crisp contours, clean flat color shapes, angular geometric landforms, strong directional sunlight and sharply defined shadows. Subtle matte paper grain, mostly solid color fills and minimal gradients. Create layered depth through progressively lighter distant colors. Elegant, detailed, collectible travel poster illustration.

Full bleed, no typography, no border, no artist seal. No dominant buildings, no architectural framing, no oversized foreground figures. Avoid inventing landmarks or adding mountains, lakes, roads or forests that are not characteristic of the location. No photorealism, no glossy 3D rendering, no thick cartoon outlines.
```

## 交付检查

只出现一个比例，方向与比例一致；主体地点已填入；保留前景尺度约束；没有添加印章或固定当地不存在的景物。提示词不能保证地理准确或每次结果一致，矢量风格也不意味着输出可编辑矢量文件。

调用示例：`用 $scenic-travel 写赛里木湖，4:3`；下一次只说 `换成喀拉峻` 时保留 4:3。
