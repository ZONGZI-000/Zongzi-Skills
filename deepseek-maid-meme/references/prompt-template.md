# 提示词组装模板（含参考图基准用法）

**最重要的一条规则（优先级最高）：每次出图，必须让角色形象以这两张参考图为基准。** 具体实现方式由 agent 根据当前生图能力自主决定：支持参考图输入就传入；不支持就在提示词中明确写出“保持与参考图一致”。

参考图素材（skill 内固定引用，位于 `references/` 下）：

```
deepseek-settings.png    ← 设定基准（形象、配色、服装）
deepseek-expression.png  ← 表情基准（Q版画风、表情张力）
```

> 若用户机器上 skill 目录不在该路径，先 `ls ~/.newmax/skills/deepseek-maid-meme/references/` 确认实际绝对路径，用实际路径定位素材。
>
> 若用户**额外上传了参考截图**，把这些截图也一并作为参考图素材（放最前，优先级更高）；skill 自带的两张基准图仍必须保留。

---

## 组装步骤（按序拼装成一段英文 prompt）

把以下 6 块拼成**一段**连续英文提示词，块与块之间用逗号连接，不要换行：

| 顺序 | 内容 | 来源 |
|------|------|------|
| ① 角色 | `The DeepSeek Maid character, a small cute chibi anime girl, long dark blue gradient hair with fin-shaped ear-fins (dark navy fins on both sides of the head, white feathery/scale-like layered details on the inner edge, a small light-blue bow beside each fin) and a tiny whale headband, indigo and white maid dress with a small blue whale logo on her apron, matching the reference images` | `character.md` 完整描述 |
| ② 风格 | 版式风格描述 | `style-presets.md` 对应版式 |
| ③ 表情动作 | 情绪对应的表情动作英文 | `emotion-scenes.md` 映射表 |
| ④ 场景 | 场景英文 | `emotion-scenes.md` |
| ⑤ 叙事 | 气泡文字（中文，引号包裹，≤12字） | 用户原话/提炼金句 |
| ⑥ 装饰 | 挑 1~2 个装饰元素 | `emotion-scenes.md` |

**通用收尾（防跑偏）：**
```
Keep the character design consistent with the two reference images (same face, hair, outfit, and especially the fin-shaped ear-fins exactly as in the reference images: dark navy fins with white feathery layered inner edges, light-blue bows beside them).
```

**耳鳍易错提醒（重要）：** 鱼鳍状耳鳍是本角色最容易被画错的部位。正确样子（经设定图放大识别确认）：**深蓝色鱼鳍/尾鳍状，从头部两侧伸出，内侧带白色羽状/鳞状层次，耳鳍旁有浅蓝色蝴蝶结**。提示词里必须明确写「fin-shaped ear-fins: dark navy fins extending outward from both sides of the head like fish fins, with white feathery/scale-like layered details on the inner edge and a small light-blue bow beside each fin, exactly as in the reference image」；出图后若发现耳朵被画成猫耳、兽耳、角、人耳或缺失，判定为失败需重出。

---

## 单幅贴纸完整示例

**梗：「公信力已归零！」**（情绪=破防控诉，场景=机房，版式=单幅）

```text
Cute chibi anime sticker style, high detail, clean line art, soft pastel color palette, subtle white sticker border. The DeepSeek Maid character, a small cute chibi anime girl, long dark blue gradient hair with fin-shaped ear-fins (dark navy fins on both sides of the head, white feathery/scale-like layered details on the inner edge, a small light-blue bow beside each fin) and a tiny whale headband, indigo and white maid dress with a small blue whale logo on her apron, matching the reference images. Distressed and tearful expression, teary sparkling eyes, pointing an accusatory finger forward with one hand, trembling. Standing in a server room with glowing blue racks. A large speech bubble above her head containing the Chinese text: "公信力已归零！". Tear drops and a small "💢" symbol floating around her. Keep the character design consistent with the two reference images (same face, hair, and outfit).
```

**对应参考图素材：**
- 第 ① 块角色描述里“matching the reference images”指的就是下面两张基准图（位于 `references/` 下）：
  1. `deepseek-settings.png`（设定基准）
  2. `deepseek-expression.png`（表情基准）
- 由 agent 根据当前生图能力决定如何引用；若能力支持落盘，建议保存到 `D:\workspace\deepseek-memes\deepseek-maid-gongxinli.png`

---

## 台词文字铁律

- 中文文字全部放进气泡/文字覆盖，用引号明确标出；不要散落成无意义背景文字
- **单幅 ≤12 个中文字，四格每格 ≤8 字**；字数越多 AI 渲染越容易出错
- 长金句就拆成两个短句，或只留核心半句；宁可少字，不可乱码
