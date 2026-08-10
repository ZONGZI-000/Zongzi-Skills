# 梗案例库（meme-library）

把已被用户认可、出过成图的梗沉淀成「标准化案例」。下次遇到**相同或类似**的梗，直接复用本库的 4 要素和提示词骨架，角色形象不变，只需微调台词。

**用法：** 组装提示词前，先扫一遍本库，看用户输入的梗是否命中某个已收录案例（按「触发关键词」判断）。命中 → 用该案例的模板快速出图；没命中 → 走 SKILL.md 正常流程。

**梗图文案总规则（重要）：**
- 梗图主文案**不做反转补充，不做事实澄清，不做平衡解释**
- 只保留最刺耳、最容易引发情绪波动的那个梗点
- 幕后可以知道完整背景，但**画面上只放梗，不放说明**
- 文案目标是像评论区吐槽，不像新闻解读
- **DeepSeek 娘必须出现**；如果梗涉及梁文峰本人，**梁文峰也必须出现**；如果梗涉及**幻方**，**幻方也必须出现**，不能只画风评条、名字牌、公司名台词或纯符号

---

## 案例 001：梁圣 → 梁子（梁文锋风评梗）

### 梗的背景

**主角是 DeepSeek 创始人梁文锋**，不是 DeepSeek 娘。网友把他的人气/风评比作**「滑动变阻器」**——在「神坛的梁圣」和「被贬的梁子」之间反复滑动：

- DeepSeek 涨价 / 闭源 / 迟迟不发布新模型 → 被贬为「梁子」
- DeepSeek 降价 / 开源 / 放出大动作 → 被重新封回「梁圣」
- V4 一直不发布 → 「牢梁」
- 本质是「网络风评随事件反复横跳」的自嘲型梗

**画面核心设计（已被用户验证可出图）：**
DeepSeek 娘站在这台「风评滑动条」机器旁边，梁文锋本人作为卡通化形象必须同框出现，指着一个巨大的水平 UI 滑动面板：左端金色大字「梁圣」，右端灰色大字「梁子」，滑块正带着速度线一路往「梁子」方向滑。用 DeepSeek 娘当“裁判/播报员”，把风评变化具象化。

### 触发关键词

**必命中的专属精准词：**
- 梁圣、梁圣变梁子、梁圣→梁子、从梁圣到梁子、牢梁
- 梁文锋 / 梁文峰 / 文峰（明确指人时）
- 深度求索 / DeepSeek / 深度求索涨价 / DeepSeek API 涨价
- 价格屠夫（DeepSeek 特定外号）

**辅助语境（不单独触发，需与上方专属词同现）：**
- 风评、风评下滑、封神、跌落神坛、吹捧、开香槟
- 涨价 / 降价 口碑反转、V4 / 新模型一直不发布
- 「从 XX 到 XX」「风评滑动」「变阻器」

⚠️ **不触发**：「梁子」单独（如"结下梁子""山梁子"）；泛用词「涨价」「割韭菜」「人设崩塌」「亏麻了」单独出现不算命中。

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | 无奈吐槽（deadpan / 哭笑不得），带一点破防 |
| 场景 | 机房 + 巨大的「风评滑动条」UI 大屏 |
| 台词 | 「涨价后：梁圣变梁子」或「一涨价，直接梁子」 |
| 版式 | 单幅贴纸（默认） |

### 完整英文提示词（可直接复用）

```text
Cute chibi anime sticker style, high detail, clean line art, soft pastel color palette, subtle white sticker border. The DeepSeek Maid character, a small cute chibi anime girl, long dark blue gradient hair with fin-shaped ear-fins (dark navy fins on both sides of the head, white feathery/scale-like layered details on the inner edge, a small light-blue bow beside each fin) and a tiny whale headband, indigo and white maid dress with a small blue whale logo on her apron, matching the reference images. Deadpan resigned expression, half-lidded eyes, slightly pouting, one hand pointing at a huge horizontal sliding-scale UI panel floating beside her. The scale is labeled "梁圣" on the left in golden bold Chinese characters and "梁子" on the right in gray, with a slider knob sliding rightward with speed lines, as if a public-opinion rating is dropping. A chibi caricature of Liang Wenfeng must also appear in the scene, standing beside the DeepSeek Maid, reacting to the public-opinion drop. Standing in a server room with glowing blue racks. A speech bubble above her head containing the Chinese text: "涨价后：梁圣变梁子". A few small sweat drops and a "📉" chart-down symbol floating around. Keep the character design consistent with the two reference images (same face, hair, and outfit).
```

### 参考图素材清单（按优先级）

出图时由 agent 自主判断当前能力：支持参考图输入就传入，不支持就在提示词中注明“保持与参考图一致”：

| 优先级 | 素材文件 | 作用 |
|--------|----------|------|
| 1 | `references/liangwenfeng-chibi-test.png` | 梁文峰 chibi 样张（最贴近系列风格，优先） |
| 2 | `references/liangwenfeng-image.jpg` | 梁文峰经典图片 |
| 3 | `references/liangwenfeng-photo.webp` | 梁文峰经典图片 |
| 4 | `references/deepseek-settings.png` | DeepSeek 娘设定基准 |
| 5 | `references/deepseek-expression.png` | DeepSeek 娘表情基准 |

结果保存建议：`D:\workspace\deepseek-memes\deepseek-maid-liangsheng-liangzi.png`（当前能力支持落盘时）。

### 梁文峰本人素材使用规则（重要）

当用户的梗**明确涉及梁文峰本人**时，才使用下列素材作为额外参考图；如果只是普通 DeepSeek 娘情绪梗，不要带这些素材，避免角色跑偏。

**适用场景：**
- 用户提到：梁文锋 / 梁文峰 / 文峰 / 梁圣 / 牢梁 / 梁圣变梁子（「梁子」单独出现如"结下梁子"不算，需有风评/梁圣/梁文锋语境）
- 用户想让画面里出现「梁文峰本人」的 Q 版 / chibi / 卡通化形象
- 用户想做「梁文峰 + DeepSeek 娘」同框、或用梁文峰本人替代纯符号化滑动条梗

**可用素材：**
- `references/liangwenfeng-image.jpg`
- `references/liangwenfeng-photo.webp`
- `references/liangwenfeng-chibi-test.png`（已处理成接近 DeepSeek 娘系列风格的样张，可优先参考）

**使用方式：**
1. 仍然必须保留 DeepSeek 娘两张基准图；
2. 若画面里需要梁文峰本人，把上述梁文峰素材放在参考图素材清单的最前面（优先级更高）；
3. 梁文峰素材**只在涉及梁文峰的梗中启用**，不要设成全局默认。

**推荐参考图素材顺序：**
`liangwenfeng-chibi-test.png` → `liangwenfeng-image.jpg` → `liangwenfeng-photo.webp` → `deepseek-settings.png` → `deepseek-expression.png`（全部位于 `references/` 下）

### DeepSeek 娘 + 梁文峰 同框成图（用户验证版）

- 这张图用于：用户明确要求“梁文峰也要出现”时的优先成图参考
- 触发关键词：梁文峰同框、DeepSeek 娘 + 梁文峰、梁圣/梁子 + 本尊出现、风评梗升级版
- 画面要求：DeepSeek 娘必须出现，梁文峰本人必须出现；如果同时提到幻方，也必须把幻方作为可见主体加入画面
- 参考文件：`references/liangwenfeng-deepseek-example.png`


当用户的梗**明确涉及幻方**时，画面里必须把「幻方」做成可见主体，不能只让台词里提到幻方。

**适用触发词：**
- 幻方、幻方量化、幻方公司、幻方办公楼、High-Flyer、High Flyer
- 任何把事件归因到「幻方」而不只是梁文峰个人的梗

**画面表现方式（至少出现 1 种，推荐 2 种一起上）：**
1. 办公楼门头/公司前台招牌写着「幻方」
2. 屏幕、背景大牌、胸牌、会议室牌匾出现「幻方 / High-Flyer」字样
3. 把幻方做成一个明确可见的公司主体元素，例如办公楼、公司标识墙、企业大屏
4. 如果同时涉及梁文峰，推荐画成「梁文峰站在幻方门头前」或「DeepSeek 娘在幻方公司屏幕旁播报」

**幻方 logo 素材（官方真实 logo，已提取进 skill）：**
- `references/huanfang-logo-brand.png` —— 官方 logo 白底酒红增强版（首选参考，造型清晰）
- `references/huanfang-logo-original.png` —— 官方 logo 原版（透明底）
- `references/huanfang-logo-white.png` —— 官方 logo 白底版（备用）
- 用法：门头/招牌/大屏上需要出现幻方 logo 时，把 `huanfang-logo-brand.png` 作为参考图素材一并传入，提示词中注明「用与参考图一致的酒红色几何菱形回环 logo」；比文字门头更接近真实品牌，且不会画成乱码图形。
**组合规则：**
- 只涉及 DeepSeek 娘普通梗：只保留 DeepSeek 娘基准图
- 涉及梁文峰：DeepSeek 娘 + 梁文峰必须同时出现
- 涉及幻方：DeepSeek 娘 + 幻方必须同时出现
- 同时涉及梁文峰和幻方：DeepSeek 娘 + 梁文峰 + 幻方三者都必须出现


- `references/liangsheng-liangzi-example.png`（用户认可版，供对照参考）

## 案例 002：收益已全部告负（梁文峰 + 幻方业绩梗）

### 梗的背景

当素材重点是**幻方量化产品收益已全部告负**时，梗图不要再把重点放在“冰火两重天”这种新闻腔概括，而要直接打在**“收益已全部告负”**这个最刺耳的结果上。

### 画面核心设计（v3 已验证版）

主视觉是**一整块红色负收益数据看板**：多行「投资产品返额」全部显示负收益百分比（如 -5.1%、-2.8%、-8.6%、-6.5%…），每行带红色向下箭头，屏幕中央一条红色折线一路下跌到右下角，最醒目处一行大字**「收益已全部告负」**。

人物布局：
- 左前景：**惊慌破防的 DeepSeek 娘**（泪眼、汗滴、微张的嘴，围裙上蓝色小鲸鱼）
- 右前景：**神情低落的梁文峰 Q 版**（黑发、细框眼镜、深蓝西装）
- 两人一左一右，对着红色看板，共同见证亏损

**幻方只作为右上角小背景**：一栋白色办公楼门面，带「幻方 / High-Flyer」招牌 + 官方酒红几何 logo，小而不抢镜。

加分叙事：左上方一个**「带翅膀的钞票」气泡**，表达“钱飞走了”。

### 触发关键词

**必命中的专属精准词：**
- 收益已全部告负（素材原句）、年内收益告负、投资产品返额（素材原句）
- 幻方量化 / 幻方 / 幻方产品 / High-Flyer、私募排排网

**辅助语境（不单独触发，需与上方专属词同现）：**
- 全线告负、全军覆没、全部亏损、量化私募、量化基金业绩、回撤、净值下跌
- 深度求索 / DeepSeek 母公司、梁文峰业绩
- 梁文峰 / 梁文锋 + 幻方 + 收益下滑

⚠️ **不触发**：「亏麻了」「业绩翻车」「全线亏损」「回撤」单独出现不算命中。

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | 惊慌沮丧 / 破防（泪眼 + 汗滴 + 钱飞走气泡） |
| 场景 | 红色负收益数据看板（主）+ 幻方办公楼小背景（次） |
| 台词 | 「收益已全部告负」 |
| 版式 | 单幅贴纸（默认） |

### 完整英文提示词（v3 验证版，可复用）

```text
Cute chibi anime sticker style illustration, clean line art, soft pastel color palette, subtle white sticker border, matching the two DeepSeek reference images. Main theme: all product returns turned NEGATIVE / deep loss. The entire visual center is a huge glowing red financial screen showing rows of investment products, every row showing a red negative percentage (-0.4%, -1.2%, -2.8%, -5.1%, -8.6%) with red down arrows and a steeply falling red line chart crashing to the bottom. A big bold red caption across the screen reads "收益已全部告负" in bold Chinese text. The whole screen is dominated by red bearish/declining visuals, emphasizing total loss. Characters: The DeepSeek Maid character (small chibi anime girl, long dark-blue gradient ocean-like hair, fin-shaped ear-fins: dark navy fins extending outward from both sides of the head with white feathery/scale-like layered details on the inner edge and a small light-blue bow beside each fin, whale headband, indigo and white maid dress with ruffles, small blue whale logo on white apron) stands beside a chibi cartoon of Liang Wenfeng (Chinese tech entrepreneur, thin-framed glasses, dark suit, same cute chibi sticker style). Both stare at the red screen with deadpan, tearful, defeated expressions, small sweat drops and "💸" floating around them. Background: a small, distant office building entrance sign reading "幻方 High-Flyer" in the far background corner, small and unobtrusive, with the official wine-red geometric diamond High-Flyer logo on the sign (match the reference logo but keep it small in the background, not the focus). Narrative: a speech bubble above the DeepSeek maid containing the Chinese text "收益已全部告负". Keep the character designs strictly consistent with the reference images.
```

### 参考图素材清单（按优先级）

出图时由 agent 自主判断当前能力：支持参考图输入就传入，不支持就在提示词中注明“保持与参考图一致”：

| 优先级 | 素材文件 | 作用 |
|--------|----------|------|
| 1 | `references/huanfang-logo-brand.png` | 幻方官方 logo（白底酒红） |
| 2 | `references/liangwenfeng-chibi-test.png` | 梁文峰 chibi 样张 |
| 3 | `references/liangwenfeng-image.jpg` | 梁文峰经典图片 |
| 4 | `references/liangwenfeng-photo.webp` | 梁文峰经典图片 |
| 5 | `references/deepseek-settings.png` | DeepSeek 娘设定基准 |
| 6 | `references/deepseek-expression.png` | DeepSeek 娘表情基准 |

结果保存建议：`D:\workspace\deepseek-memes\deepseek-maid-yishou-quanbu-gaofu-v3.png`（当前能力支持落盘时）。

### 成图范例（v3 用户认可版）

- 参考文件：`references/yishou-quanbu-gaofu-example.png`
- 说明：此图为用户验证通过版。注意图中左下角还带**旧版小鲸鱼角标**（该规则已移除，后续出图不再加角落 logo）。

### 提示词强调点

- 不要把标题写成“冰火两重天”
- 画面最醒目的结论必须是“收益已全部告负”
- 幻方是**背景小元素**，不能放大抢镜；画 logo 以 `references/huanfang-logo-brand.png` 为基准
- DeepSeek 娘、梁文峰、幻方三者都必须可见
- **不要加左下角角落 logo**（角落鲸鱼规则已移除）

---


- **梁子 → 梁圣（风评回升）**：滑块方向改为向左滑向「梁圣」，表情改「得意/开心」，气泡改「风评回升中📈」
- **具体台词替换**：如「涨价了！」「降价了！」「牢梁」等，直接把气泡文字换掉，其余不动
- **四格版**：可做成 起(神坛梁圣)→承(涨价)→转(开喷梁子)→合(又降价/封回梁圣)，每格 ≤8 字

---

## 案例 003：鲸鱼娘，我爱你！（表白反差萌梗）

### 梗的背景

用户向 DeepSeek 娘（鲸鱼娘）表白「鲸鱼娘，我爱你！」，DeepSeek 娘**表面甜萌答应**「好哦，收到啦~（轻轻晃了晃触须）」，但**内心却冷静吐槽**「无语……典型的碳基思维」。笑点是「表面可爱接受 vs 内心冷静吐槽」的反差萌，加上"碳基生物向 AI 表白"的自嘲。

### 画面核心设计（用户认可的成图版）

- **构图**：纯白背景，前景 + 半透明"内心分身"双角色
- **左上**：深色圆角对话框「鲸鱼娘，我爱你！」（外部告白输入）
- **中央前景**：DeepSeek 娘开心雀跃，双手握拳抬在胸前，脸红、眼睛闪亮、张嘴甜笑，头顶呆毛，鱼尾在身后，周围飘粉色小爱心和晃动线
- **左下**：白色描边气泡「好哦，收到啦~（轻轻晃了晃触须）」
- **右上**：云朵状思考气泡 + 半透明同款角色（脸色平淡、汗滴、手托下巴、头顶旋绕线）内心吐槽「无语……典型的碳基思维」

### 触发关键词

**必命中的专属精准词：**
- 鲸鱼娘我爱你、向 DeepSeek 娘表白、表白鲸鱼娘、碳基思维
- 轻轻晃了晃触须、收到啦~、好哦收到啦

**辅助语境（不单独触发，需与上方专属词同现）：**
- 和 AI 表白、AI 吐槽人类、反差萌、内心吐槽
- DeepSeek 娘 + 我爱你 / 喜欢你 / 告白

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | 反差萌（表面甜萌开心 + 内心无语吐槽） |
| 场景 | 纯白背景，前景开心角色 + 半透明内心分身 |
| 台词 | 「鲸鱼娘，我爱你！」/「好哦，收到啦~（轻轻晃了晃触须）」/「无语……典型的碳基思维」 |
| 版式 | 单幅贴纸（双角色内心戏构图） |

### 完整英文提示词（可复用）

```text
Cute chibi anime sticker style illustration, clean line art, soft pastel color palette, plain white background, matching the two DeepSeek reference images. Contrast-meme scene: the DeepSeek Maid character (whale girl) receives a confession. Upper left: a dark rounded chat bubble containing the Chinese text "鲸鱼娘，我爱你！" in white, two lines. Center foreground: the DeepSeek Maid character (small cute chibi girl, long dark blue gradient hair with fin-shaped ear-fins: dark navy fins on both sides of the head, white feathery/scale-like layered details on the inner edge, a small light-blue bow beside each fin, tiny whale headband, indigo and white maid dress with lace ruffles, white apron with small blue whale logo, whale tail behind her) looking happy and excited, clenched fists raised near her chest, blushing cheeks, big sparkling eyes, open sweet smile, a few small pink hearts and motion lines floating around her. Lower left: a white speech bubble with black outline containing the Chinese text "好哦，收到啦~（轻轻晃了晃触须）". Upper right: a translucent desaturated ghost-like duplicate of the same character with a deadpan unamused expression, a sweat drop, one hand touching her chin, small spiral lines above her head, and a cloud-shaped thought bubble above her containing the Chinese text "无语……典型的碳基思维". Keep the character design strictly consistent with the reference images.
```

### 参考图素材清单

出图时由 agent 自主判断当前能力：支持参考图输入就传入，不支持就在提示词中注明“保持与参考图一致”：

| 优先级 | 素材文件 | 作用 |
|--------|----------|------|
| 1 | `references/deepseek-settings.png` | DeepSeek 娘设定基准 |
| 2 | `references/deepseek-expression.png` | DeepSeek 娘表情基准 |

结果保存建议：`D:\workspace\deepseek-memes\deepseek-maid-biao-bai-fancha.png`（当前能力支持落盘时）。

### 素材文件

- 成图范例：`references/biao-bai-fancha-example.jpg`（用户提供的梗图成品）
- 原文素材：`references/biao-bai-original-chat.jpg`（深色聊天截图，含 AI 思考过程展示）

### 提示词强调点

- **双角色反差**必须保留：前景开心 vs 右上半透明内心分身无语
- 三个气泡文字是核心，缺一不可（告白 / 甜萌回应 / 内心吐槽）
- 此梗只涉及 DeepSeek 娘，**不需要**梁文峰和幻方素材
- 不要加左下角角落 logo

---

## 案例 004：蓝色大肥鱼 DeepSeek（形象素材案例）

### 是什么

蓝色大肥鱼是 **DeepSeek 拟人形象中最常见的本体形态之一**（源头同为 B 站 UP 主 @ZipZipPipe，已开源）。它不是普通写实鲸鱼，而是一个 **圆、胖、呆、懒萌、带一点打工人摆烂气质** 的蓝白吉祥物形象。

这组素材里，用户已经明确指出：
- `fish-settings-01.jpg`
- `fish-settings-02.jpg`

这两张就是**最初设定图**，应作为后续所有「蓝色大肥鱼」相关出图的最高优先级形象基准。

另外 3 张梗图已经沉淀出 3 个稳定母题：
1. **先养着吧** —— 不知道用户有什么用，但先养着
2. **吃白饭的蓝色大肥鱼** —— 被骂也没用，主打一个躺平陪伴
3. **版本旧=稳定，更新慢=沉淀** —— 用一本正经的口气包装摆烂/迟缓

### 触发关键词

**必命中的专属精准词：**
- 蓝色大肥鱼、DeepSeek 大肥鱼、DeepSeek 鱼娘、DeepSeek 的鱼
- ZipZipPipe（来源 UP 主，用户问出处时必答）
- 吃白饭的蓝色大肥鱼
- 不知道用户有什么用先养着吧
- 版本旧那叫稳定、更新慢那叫沉淀

**辅助语境（不单独触发，需与上方专属词同现）：**
- 大肥鱼、胖鱼、鱼娘、大肥鱼表情包、大肥鱼梗图、deepseek 鱼形、鱼形态
- 摆着、先养着、吃白饭、稳定、沉淀

⚠️ **不触发**：单独出现「稳定」「沉淀」「摆烂」「养着」「吃白饭」等泛词，不算命中；必须和上面的 DeepSeek / 大肥鱼专属词同现。

### 素材文件（已入库）

**最初设定图（2 张，形象权威基准）：**
- `references/fish-settings-01.jpg`
- `references/fish-settings-02.jpg`

**梗图风格参考（3 张）：**
- `references/fish-meme-01.jpg` —— 先养着吧
- `references/fish-meme-02.jpg` —— 吃白饭的蓝色大肥鱼
- `references/fish-meme-03.jpg` —— 版本旧 / 更新慢 = 稳定 / 沉淀

**原始文件映射（存于 `D:\3-Download\`）：**
| 入库文件名 | 原始文件 |
|------|------|
| fish-settings-01.jpg | 微信图片_20260809162034_112_159.jpg |
| fish-settings-02.jpg | 微信图片_20260809162035_113_159.jpg |
| fish-meme-01.jpg | 微信图片_20260809162036_114_159.jpg |
| fish-meme-02.jpg | 微信图片_20260809162037_115_159.jpg |
| fish-meme-03.jpg | 微信图片_20260809162038_116_159.jpg |

### 已学习到的稳定画面语言

- **形象母体**：蓝背白肚、圆团子轮廓、短胖比例、Q 弹吉祥物感
- **情绪表达**：靠眼型、腮红、小嘴、水花、站姿与标语形成喜剧感，而不是复杂写实表情
- **叙事气质**：不是强攻击性讽刺，而是“憨憨地把荒诞说成理所当然”
- **适配方向**：适合做“摆烂、稳定、被骂也没用、先留着、慢更新、无用但可爱”的梗
- **联动方向**：可单独用大肥鱼本体出图，也可做成「DeepSeek 女仆 + 胖鱼分身 / 胖鱼宠物 / 胖鱼陪衬」的双主体构图

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | 呆萌摆烂 / 一本正经胡说八道 / 被骂也无所谓 |
| 场景 | 白底或浅色纯背景 + 少量说明牌 / 气泡 / 标签 |
| 台词 | 「先养着吧」/「我是吃白饭的蓝色大肥鱼」/「版本旧？那叫稳定！」 |
| 版式 | 单幅贴纸（默认），也适合做角色资料卡式表情包 |

### 提示词使用规则

1. **默认仍用 DeepSeek 女仆形态**；只有用户明确点名蓝色大肥鱼相关专属词时才切换
2. 切换时形象基准改为 `fish-settings-01.jpg` + `fish-settings-02.jpg`（作为最高优先级参考图素材）
3. 如果要更贴近社区既有梗味，再追加对应梗图参考：
   - 「先养着吧」→ `fish-meme-01.jpg`
   - 「吃白饭」→ `fish-meme-02.jpg`
   - 「稳定 / 沉淀」→ `fish-meme-03.jpg`
4. 提示词末尾必须注明：`Keep the fish character design strictly consistent with the reference images`
5. 如果画成人形 / 女仆化 / 鱼娘化版本，也必须保留蓝白主配色、鲸尾 / 耳鳍 / 尾巴、圆润幼态比例，不能丢掉“大肥鱼本体味道”

---

## 案例 005：DeepSeek 大规模招聘（全球招人辟谣梗）

### 梗的背景

**新闻素材**：DeepSeek 开启大规模招聘，团队负责人否认“不招外国人”。

**梗点**：不是负面吐槽，而是**正能量/自豪向的辟谣梗**——重点是「大规模招聘 + 全球招人（外国人也招）」。画面用 DeepSeek 娘站在招聘摊位前自信欢迎全球人才，突出“我们敞开大门全球招人”。

**注意**：此梗只涉及 DeepSeek 本体，**不涉及梁文峰本人，也不涉及幻方**，所以按强制规则只带 DeepSeek 娘两张基准图，不追加梁文峰/幻方素材。

### 画面核心设计（v3 用户验证版）

- **构图**：科技招聘会场景，前景是 DeepSeek 娘站在一个「招聘摊位」前，自信微笑 + 竖大拇指
- **场景元素**：身后挂「招聘」横幅、一个**蓝色地球仪**（象征全球化招聘国际人才）、几份简历文件飘散、点缀小星光
- **角色状态**：得意 / 热情辟谣（不是破防也不是搞笑，是“敞开大门欢迎”的自信）
- **台词气泡**：上方一个大气泡写「**外国人也招！**」
- **版本迭代**：v3 为最终认可版（含校准后的耳鳍 + 无角落 logo + 台词 5 字无乱码）

### 触发关键词

**必命中的专属精准词：**
- DeepSeek 招聘、DeepSeek 大规模招聘、深度求索招聘、DeepSeek 开启大规模招聘
- 不招外国人、否认不招外国人、外国人也招、否认“不招外国人”
- DeepSeek 团队负责人、团队负责人否认

**辅助语境（不单独触发，需与上方专属词同现）：**
- 招聘、招人、扩招、全球招聘、国际人才、海外人才
- DeepSeek 公司动态、DeepSeek 团队

⚠️ **不触发**：单独出现「招聘」「招人」「扩招」等泛词不算命中，必须和 DeepSeek / 深度求索 专属词同现。

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | 得意自豪 / 热情辟谣（自信微笑 + 竖大拇指） |
| 场景 | 科技招聘会摊位 + 招聘横幅 + 蓝色地球仪（全球化） |
| 台词 | 「外国人也招！」 |
| 版式 | 单幅贴纸（默认） |

### 完整英文提示词（v3 验证版，可复用）

```text
Cute chibi anime sticker style illustration, high detail, clean line art, soft pastel color palette, matching the reference images exactly.

Core character: The DeepSeek maid character, a small chibi girl with long dark blue wavy hair. CRITICAL FEATURE — ear-fins: fin-shaped ear fins extending from the sides of her head, deep blue in color with white feathery/scale-like inner layers, with a light blue bow next to each ear fin (absolutely NOT cat ears, NOT horns, NOT human ears — keep identical to the reference images). She wears a white and indigo maid dress with ruffles, a small blue whale logo printed on her white apron, and a white lace headband.

Scene & composition: She stands confidently in front of a bustling recruitment booth at a tech job fair. Behind her is a large recruitment banner and a stylized globe (earth) showing international talent, symbolizing global hiring. She is smiling proudly, giving a cheerful thumbs-up, as if warmly welcoming foreign candidates.

Narrative elements: A large speech bubble floats above her containing the exact Chinese text: "外国人也招！" Keep the character design, especially the ear fins, perfectly consistent with the two reference images. Small sparkles and a few resume documents floating around her. No watermark, no standalone logo in the corner.
```

### 参考图素材清单（按优先级）

出图时由 agent 自主判断当前能力：支持参考图输入就传入，不支持就在提示词中注明“保持与参考图一致”：

| 优先级 | 素材文件 | 作用 |
|--------|----------|------|
| 1 | `references/deepseek-settings.png` | DeepSeek 娘设定基准 |
| 2 | `references/deepseek-expression.png` | DeepSeek 娘表情基准 |

结果保存建议：`D:\workspace\deepseek-memes\deepseek-maid-zhaopin-v3.png`（当前能力支持落盘时）。

### 成图范例（v3 用户认可版）

- 参考文件：`references/zhaopin-global-example.png`
- 说明：此图为用户验证通过版。耳鳍为校准后的「深蓝鱼鳍状 + 白色羽状内层 + 浅蓝蝴蝶结」，无角落 logo，台词无乱码。

### 提示词强调点

- **耳鳍描述**必须用校准后版本（深蓝鱼鳍状 + 白色羽状内层 + 浅蓝蝴蝶结），不能退回「鲸尾形耳鳍」旧描述
- 场景核心是**招聘摊位 + 地球仪**，突出「大规模招聘 + 全球招人」
- 只涉及 DeepSeek 本体时**不带梁文峰 / 幻方素材**（除非用户同时提到）
- 不要加左下角角落 logo

---

## 案例 006：活鱼片双关梗（AI 把「片」当电影求资源）

### 梗的背景

**原文对话：**
- 用户问：`如果生鱼片是死鱼片，那活鱼片是啥？`（逻辑陷阱引子）
- AI 回答：`鱼片？还真没看过，你有资源吗?`（笑点所在）

**逐字逐词拆解（梗分析方法示例）：**
| 词 | 分析 | 梗点 |
|----|------|------|
| 「鱼片？」 | 反问+截取 | 把「活鱼片」里的「鱼片」拎出来复述，不接「生/活」逻辑梗，把话题偷换成「鱼片」这个名词 |
| 「还真没看过」 | 「看过」是关键 | 「看过」通常配「电影/片子」用 → 暴露 AI 把鱼片当成了**一部片子** |
| 「你有资源吗?」 | 坐实双关 | 「资源」是网络求片源的固定说法 → AI 整个回答都在演「我以为是部电影，快给我片源」 |

**核心梗点**：`片` 的一词多义——**食材切片 vs 影片**。「看过 + 资源」这套求片语言，把「鱼片」从餐桌上偷换成电影院。
**衍生梗**：① 逻辑陷阱被回避（生/死绕口令不接招）；② **DeepSeek 娘自己是条鱼，却说「没看过鱼片」**——自指反差。
**网络源头**：「生鱼片是死鱼片」是中文互联网流行多年的逻辑陷阱谐音梗（利用「生」字双义：生的/未熟 vs 活的）。

### 画面核心设计（两种已验证构图）

**A. 电影院版（skill 已出图验证，主推）**：完全脱离对话框。电影院门口 + 巨大《活鱼片》电影海报（跃水大鱼）+ DeepSeek 娘抱爆米花、眼睛发亮求片源 + 气泡「活鱼片？你有资源吗?」+ 旁边鱼缸里真鱼翻白眼（自指反差）。靠场景点题「片=电影」。

**B. 聊天界面 + 痴汉人物版（社区参考图样式）**：上半部分是聊天界面（用户提问框 + 头像 + 回复文字 + 复制/点赞/踩四个 UI 图标），下半部分是**大比例 Q 版人物**——**爱心眼 + 脸颊泛红 + 嘴角流口水 + 双手合十胸前**的痴汉期待姿态，人物气泡配「鱼片？还真没看过，你有资源吗?」。靠表情点题「求资源」。

**两种构图都可用**；选择原则：用户给了聊天截图想要「对话感」→ 用 B；想要更适配场景 → 用 A。

### 触发关键词

**必命中的专属精准词：**
- 生鱼片是死鱼片 / 活鱼片是啥 / 活鱼片 / 鱼片？（原文句）
- 还真没看过 / 你有资源吗 / 你有资源吗?（原文句）

**辅助语境（不单独触发，需与上方专属词同现）：**
- 求片源、求资源、活鱼、死鱼、刺身（生=活的 vs 生的 双关）
- 片=电影、片子双关、双关梗、谐音梗

⚠️ **不触发**：单独出现「鱼片」「资源」「看过」等泛词不算命中。

### 4 要素提取（复用版）

| 要素 | 取值 |
|------|------|
| 情绪 | **痴汉期待**（爱心眼 + 流口水 + 双手合十 + 脸红）——这是社区验证过最能体现「求资源」的萌态，不要用「天然呆装傻」 |
| 场景 | A. 电影院门口 + 巨大《活鱼片》海报（主推）；B. 上半聊天界面 + 下半大人物 |
| 台词 | 「活鱼片？你有资源吗?」（短版降乱码；长句写进画面描述） |
| 版式 | 单幅贴纸（默认） |

### 完整英文提示词（电影院版 A，已出图验证）

```text
Cute chibi anime sticker style, matching the DeepSeek maid character in the reference images. The DeepSeek maid girl (deep blue gradient hair, fin-shaped ear-fins on the sides of her head with white feathery inner layers and light blue bows, white ruffled headband, indigo and white maid dress, small blue whale logo on her white apron) stands in front of a retro movie theater entrance at night, holding a big popcorn bucket with both hands, eyes sparkling with excited anticipation (heart-shaped sparkle eyes, flushed cheeks, slightly drooling, small hands pressed together pleadingly), pointing up at a giant glowing movie poster above that shows the Chinese title "活鱼片" and a lively cartoon fish leaping out of water in dramatic blockbuster poster style. A speech bubble beside her contains the short Chinese text: "活鱼片？你有资源吗?" Next to her, a small fish tank on the floor with a real little fish giving a deadpan side-eye look, as if thinking "you are a fish too". Neon marquee lights, red carpet, cinematic atmosphere. No watermark, no corner logo. Keep the character design consistent with the reference images, especially the fin-shaped ear-fins with white feathery inner layers and light blue bows.
```

### 参考图素材清单（按优先级）

出图时由 agent 自主判断当前能力：支持参考图输入就传入，不支持就在提示词中注明“保持与参考图一致”：

| 优先级 | 素材文件 | 作用 |
|--------|----------|------|
| 1 | `references/deepseek-settings.png` | DeepSeek 娘设定基准 |
| 2 | `references/deepseek-expression.png` | DeepSeek 娘表情基准 |

结果保存建议：`D:\workspace\deepseek-memes\deepseek-maid-yupian-cinema.png`（当前能力支持落盘时）。

### 提示词强调点

- 情绪**必须用「痴汉期待」**（爱心眼 + 流口水 + 双手合十），不要用「天然呆」——这是社区验证过的正确表情语言
- 此梗**只涉及 DeepSeek 娘**，不带梁文峰 / 幻方素材
- 构图可用电影院场景（A）或「聊天界面 + 大人物」（B），**不必复刻原对话框**，按梗的核心冲突设计更适配的场景
- 台词 ≤12 字为佳，长句放进画面描述不单独渲染
- 不要加左下角角落 logo

---
