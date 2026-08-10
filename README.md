# Zongzi-Skills
粽子的 skill 仓库

## 📥 下载

不想克隆仓库？直接下载 zip 压缩包（含完整技能和全部素材）：

- **deepseek-maid-meme.zip**（≈ 10.9 MB）→ [点此下载](https://github.com/ZONGZI-000/Zongzi-Skills/releases/download/v1.0.1/deepseek-maid-meme.zip)

解压后把 `deepseek-maid-meme/` 文件夹放入技能目录即可使用。

## 安装方法

本仓库每个技能都是标准的 **Agent Skill** 格式（一个目录 + 一份 `SKILL.md`），适用于 Claude Code、NewMax 等支持 Agent Skills 的客户端。

```bash
# 将仓库克隆到本地（或直接下载对应技能文件夹）
git clone https://github.com/ZONGZI-000/Zongzi-Skills.git

# 把需要的技能复制到你的技能目录，例如（Claude Code 用户级）：
cp -r Zongzi-Skills/deepseek-maid-meme ~/.claude/skills/
# 或 NewMax 用户技能库：
# cp -r Zongzi-Skills/deepseek-maid-meme ~/.newmax/skills/
```

放好后重启 / 重开会话即可使用。每个技能目录内都有独立的 `README.md`，包含触发示例和案例说明。

## 技能列表

| 技能 | 说明 |
|------|------|
| [deepseek-maid-meme](./deepseek-maid-meme/) | 根据对话/截图/梗文案自动生成 DeepSeek 娘（鲸鱼娘）风格梗图 |
