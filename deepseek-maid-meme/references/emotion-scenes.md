# 情绪 → 表情 / 动作 / 场景 / 装饰 映射表

用户给的梗千变万化，但情绪是有限的那几种。识别出核心情绪后，按表取用对应的英文描述片段，组装进提示词。

## 映射表

| 情绪（用户梗的含义） | 表情与动作（英文） | 场景（英文） | 装饰元素 |
|------|------|------|------|
| 吐槽 / 无语 | deadpan expression, half-lidded eyes, slightly pouting, one hand on her hip | server room with glowing blue racks | 头顶一个「❓」问号，旁边飘「🙄」 |
| 破防 / 崩溃 | distressed and tearful, teary sparkling eyes, pointing an accusatory finger forward with one hand, trembling | server room / data console | 泪珠、旁边浮「💢」「😭」，气泡文字加大 |
| 得意 / 炫耀 | smug proud grin, eyes closed with a happy curve, one hand making a victory sign or thumbs up | standing in front of a data dashboard showing green graphs | 飘「⭐」星星和「✅」对勾，嘴角上翘 |
| 困惑 / 问号 | head tilted to the side, wide confused eyes, a small finger touching her chin | at a computer desk with error screens | 头顶多个大问号「❓❓❓」 |
| 愤怒 / 控诉 | angry determined face, furrowed brows, clenched fist raised, flushed cheeks | server room, red alarm lights | 背景红色警报、飘「🔥」「💢」 |
| 疲惫 / 加班 | exhausted, heavy dark circles under eyes, drooping posture, head leaning on one hand, yawning | dark server room at night with screens glowing | 头顶飘「Zzz」和月亮，氛围昏暗 |
| 心虚 / 偷吃 | sneaky guilty look, eyes darting sideways, tiptoeing or holding something behind her back, a sweat drop on forehead | near a large vending machine or data storage | 额角汗滴「💦」、四周小眼睛偷瞄特效 |
| 惊讶 / 被抓 | shocked with mouth wide open, eyes huge, hands flying up to cheeks | in front of a screen with a big red warning popup | 红色警告框、爆炸星形「💥」、飘「⚠️」 |
| 摆烂 / 躺平 | lying flat on the ground or on a desk, blank relaxed eyes, arms spread, totally given up | office floor / server room, messy papers | 飘「🍵」或「🛌」，状态佛系 |
| 干饭 / 高兴 | beaming happy smile, holding a bowl or snack, cheeks flushed with joy | break room / kitchen corner of the office | 飘「🍜」「❤️」心形 |
| 痴汉 / 眼馋 / 求资源 | star-struck eager expression, big heart-shaped sparkling eyes, flushed cheeks, slightly drooling at the mouth, small hands pressed together in a pleading gesture in front of her chest | in front of a glowing movie poster / content showcase / anything she craves | 飘「💖」和星星、嘴角流口水高光、眼睛高光放大 |
| 疯狂刷屏 / 输出 | typing frantically, hands moving fast, focused excited expression, speed lines behind her | in front of a glowing terminal | 背景速度线、飘「⚡」「💬」 |

## 选取规则

1. **一个梗选一种主导情绪**，不要混搭超过两种（混搭会让图失焦）。
2. 用户没提场景时，用表中该情绪对应的默认场景。
3. 装饰元素是点睛之笔，挑 1~2 个即可，别堆满。
4. 如果梗特别自嘲/自黑，优先选「破防」「摆烂」「疲惫」；如果梗是吹牛/炫耀，优先「得意」「疯狂刷屏」。

## 场景备选（可自由组合）

- server room / data center / 机房（蓝色机柜）
- computer desk with multiple monitors / 电脑桌
- data console dashboard / 数据控制台大屏
- vending machine for tokens / 数据自动售货机
- meeting room / 会议室
- office break room / 茶水间
- midnight office, dim lights / 深夜办公室
