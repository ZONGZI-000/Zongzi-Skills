# deepseek-maid-meme · DeepSeek 娘梗图生成技能

> 根据对话、截图或梗文案，自动生成 **DeepSeek 娘（鲸鱼娘）风格梗图** 的 NewMax 技能。

## 功能

- 以用户提供的 **DeepSeek 娘设定图 + 表情图** 为角色基准，保证形象恒定
- 支持单幅贴纸、四格漫画、大字报三种版式
- 内置「梗案例库」，命中关键词自动套用已验证模板快速出图
- 涉及「梁文峰 / 幻方 / 蓝色大肥鱼」等专属梗时，自动追加对应素材

## 安装

本技能是标准的 **Agent Skill** 格式（一个目录 + 一份 `SKILL.md`），任何支持 Agent Skills 的客户端均可直接识别，无需编译、无额外依赖。

把 `deepseek-maid-meme/` 整个文件夹复制到任意受支持的技能目录，然后**重启 / 重开会话**即可在对话中触发：

| 环境 | 技能目录 |
|------|----------|
| **Claude Code · 用户级**（所有项目可用） | `~/.claude/skills/deepseek-maid-meme/` |
| **Claude Code · 项目级**（仅当前项目） | `<项目目录>/.claude/skills/deepseek-maid-meme/` |
| **NewMax · 用户技能库（牛马棚）** | `~/.newmax/skills/deepseek-maid-meme/` |
| **Claude Desktop / 其他 Agent 客户端** | 放入其对应的 skills 目录，或按官方文档配置 |

> 提示：如果某个环境没有 `skills` 目录，新建一个同名目录即可。放好后，像「把这个对话做成梗图」这样的请求即可触发本技能。

## 触发示例

- 「DeepSeek 娘破防图」
- 「梁圣滑到梁子」
- 「收益已全部告负」
- 「鲸鱼娘，我爱你！」
- 「蓝色大肥鱼：先养着吧」
- 「DeepSeek 大规模招聘，否认不招外国人」

## 目录结构

```
deepseek-maid-meme/
├── SKILL.md                          # 技能主流程（含命中关键词、强制规则）
├── README.md                         # 本说明
└── references/
    ├── character.md                  # 角色恒定外观（含耳鳍精确描述）
    ├── emotion-scenes.md             # 情绪 → 表情/动作/场景/装饰 映射表
    ├── style-presets.md              # 单幅 / 四格 / 大字报 三种版式
    ├── prompt-template.md            # 提示词组装模板
    ├── meme-library.md               # 梗案例库（5 个完整案例）
    ├── deepseek-settings.png         # ⭐ DeepSeek 娘设定图（形象基准）
    ├── deepseek-expression.png       # ⭐ DeepSeek 娘表情图（形象基准）
    ├── liangwenfeng-*.{jpg,webp,png} # 梁文峰素材（仅梁文峰相关梗启用）
    ├── huanfang-logo-*.png           # 幻方官方 logo（仅幻方相关梗启用）
    ├── fish-settings-*.jpg           # 蓝色大肥鱼设定图（默认女仆形态，点名才切换）
    ├── fish-meme-*.jpg               # 蓝色大肥鱼梗图参考
    └── *-example.png                 # 用户认可的成图范例（视觉参照）
```

## 梗案例库

| 编号 | 案例 | 触发关键词 |
|------|------|-----------|
| 001 | 梁圣→梁子（梁文锋风评梗） | 梁文峰 / 梁圣 / 梁圣变梁子 / 牢梁 / 深度求索涨价 |
| 002 | 收益已全部告负（幻方业绩梗） | 收益已全部告负 / 投资产品返额 / 幻方量化 |
| 003 | 鲸鱼娘，我爱你！（表白反差萌） | 鲸鱼娘我爱你 / 碳基思维 / 轻轻晃了晃触须 |
| 004 | 蓝色大肥鱼 DeepSeek | DeepSeek大肥鱼 / 先养着吧 / 版本旧那叫稳定 |
| 005 | DeepSeek 大规模招聘（全球招人） | DeepSeek招聘 / 不招外国人 / 外国人也招 |

## 来源与版权

- **DeepSeek 大肥鱼 / 女仆 / 龙女拟人形象** 原始创作：B 站 UP 主 **@ZipZipPipe**（已开源）。
- 本技能内梗图均为基于该形象的 **二次创作**，公开传播 / 商用请遵守原作者开源授权条款。

## 说明

- 技能文档不绑定任何具体生图工具，由 agent 根据当前可用能力自主出图（内置生图工具 / 模型自身能力均可）。
- 中文台词建议 ≤ 12 字，减少乱码概率。
