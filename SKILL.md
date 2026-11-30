---
name: scenic-travel
description: Use when the user wants geometric travel poster images of cities, architectural landmarks, or natural scenery, including 高密度建筑城市海报 and 风景旅行海报, in 3:4 portrait or 4:3 landscape format. Not for photorealistic images.
---

# 几何旅行海报

从地点和可选画幅直接生成图片。支持城市建筑、自然风景两种构图，共用钴蓝、暖米白、灰绿、朱红点缀、几何色块、硬边阴影与细腻纸纹。英文提示词是内部指令，不是默认交付物。

## 输入与模式选择

- 提取地点、比例及明确的构图要求；没有地点或主体时只询问地点。用户已指定非地点主体时尊重其选择，将同一画风应用到主体，不编造地理身份。
- 用户明确指定城市版、建筑密集、街景，或风景版、自然主导、开阔景观时，优先遵循。用户提供详细提示词或参考图时，以其中的构图为准，不用默认模板覆盖它。
- 未指定模式时：城市、街区、咖啡店、建筑地标（如东京塔、悉尼歌剧院）默认城市建筑模式；湖泊、山地、草原、海岸等默认自然风景模式。自由女神像等岛屿纪念地标可用开阔海港构图，确保地标为焦点。根据实际环境取景，不把所有地标都塞进街道峡谷。
- 用户只换地点时维持已选比例，按新地点重新判断模式；明确要求延续上一张构图时保持模式。无需询问花海、公路等选项。
- 默认 3:4；竖版对应 3:4，横版对应 4:3，明确数字优先。其他比例说明本技能支持的两种比例，不静默替换。

## 生成与交付

将主体、一个模式段和一个画幅段加入公共风格模板，去除占位符后立即调用图像生成工具，默认一张。不先展示方案或提示词，不再次询问是否出图。

优先内置图像工具，不为普通生图索取 API key。工具支持尺寸时可用 1152×1536 或 1536×1152，否则只在提示词中指定比例，不声称验证了精确尺寸。参考图按工具规则加入，并保留主体、构图与画幅要求。

返回工具生成的可展示图片，附简短地点、模式和方向说明。仅在用户明确只要提示词时交付文字。工具失败时说明阻碍，不以提示词冒充图片，不擅自切换付费 API。不自动发布、上传或创建 GitHub 内容。

## 城市建筑模式

```text
A highly detailed geometric cityscape illustration of [PLACE], modern flat vector illustration with a vintage architectural travel poster aesthetic.

Show recognizable local landmarks and characteristic architecture. Monumental buildings with precise architectural perspective, densely patterned windows, crisp straight lines, sharp geometric edges, clean flat color shapes, carefully layered urban depth and compressed perspective. Large architectural forms frame the scene where appropriate, with the requested landmark clearly visible as the focal point. Tiny pedestrians and vehicles provide scale. Intricate facade details, window grids, cornices and street-level details create a refined editorial architectural illustration. Adapt density to the actual setting; for an island or waterfront landmark, use layered waterfront architecture and open water rather than inventing a dense street canyon.

Deep cobalt blue sky and water where locally appropriate, warm ivory and sandy beige sunlit facades, near-black navy glass towers and shadow planes, muted dark green trees, and small vivid vermilion accents on buses, awnings and architectural details. PreserveKeep the palette limited in hue count but rich and saturated in its principal color blocks: pure deep cobalt blue, near-black navy, luminous warm ivory and vivid vermilion. Use strong warm-cool and light-dark contrast, with decisive dark shadow masses. Avoid a gray veil, washed-out blues, pastel colors, faded inks or overall desaturation. Vintage character comes from graphic composition and subtle paper grain, not faded color. Preserve defining landmark colors.replace the urban scene with a large lawn, park panorama or oversized vegetation unless requested. Buildings and architectural detail dominate this mode.
```

## 自然风景模式

用户点名的建筑或纪念地标必须保留并清晰可辨；此模式的建筑排除项只约束无关建筑，不删除指定主体。

```text
A scenic landscape illustration of [PLACE], in a modern flat geometric illustration style with a refined vintage travel poster aesthetic.

Show the location's most recognizable natural features, characteristic terrain and regional vegetation. A spacious, nature-dominated scene with clear foreground, middle ground and distant background. Prioritize sweeping views, openness and distance. Use natural contours, shorelines or trails where appropriate to guide the eye. Keep foreground vegetation modest in scale; flowers and grasses are delicate small details within broader terrain shapes, never oversized close-ups blocking the view. People and vehicles are tiny, sparse and secondary.

Rich cobalt and ultramarine blues, warm ivory highlights, layered slate-blue distant shadows, muted sage and olive greens, restrained vermilion accents where appropriate. Adapt colors to the local scenery without forcing water, snow or other elements. No dominant buildings, resorts, terraces, railings or architectural framing unless explicitly requested. Apply these architecture exclusions only to nature mode.
```

## 画幅段（二选一）

- **3:4：** Portrait composition, 3:4 aspect ratio. Build strong depth vertically from the foreground through the middle distance to the distant background and sky. Keep the focal landmark or landform clearly readable within the frame.
- **4:3：** Landscape composition, 4:3 aspect ratio. Extend the scene broadly to both edges, preserving expansive middle-distance views and layered depth.

## 公共风格模板

在所选模式段和画幅段之后加入：

```text
Crisp contours, clean flat color shapes, angular geometric forms, strong directional sunlight and sharply defined geometric cast shadows. Intricate small details balanced with clean large shapes and a coherent graphic composition. Mostly solid color fills, minimal gradients, subtle matte paper grain. Layered depth through controlled contrast and progressively lighter distant colors where appropriate. Refined editorial illustration, elegant collectible travel poster.

Full bleed, no typography, no lettering, no border, no artist seal, no watermark. No photorealism, no glossy 3D rendering, no thick cartoon outlines. Preserve the location's distinctive identity; avoid invented landmarks or scenery that does not belong.
```

## 交付检查

确认工具返回图片；提示词只含一个比例，方向一致；主体正确。城市模式保留建筑密度、透视、窗格与明暗对比，不混入自然模式的禁止建筑规则；自然模式保留开放视野与前景尺度约束。无文字、边框、印章。不承诺地理细节绝对准确；矢量风格不代表输出可编辑矢量文件。

示例：`用 $scenic-travel 生成东京塔，3:4` → 城市建筑；`生成赛里木湖，4:3` → 自然风景；`东京塔，风景版，3:4` → 公园与东京塔的开阔构图。
