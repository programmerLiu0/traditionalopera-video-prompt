# 🎭 传统戏曲视频生成提示词 — Claude Code Skill

> 为AI视频生成模型（即梦AI/可灵/万相等）生成专业的中国传统戏曲视频提示词。通过9步结构化流程，确保AI不跑偏。

## ✨ 功能特色

- **9步结构化流程**：从需求分析到出片，每步串行确认，确保方向正确
- **戏曲专业度**：覆盖京剧、越剧、黄梅戏、昆曲、豫剧、粤剧六大剧种
- **防AI跑偏**：每个维度都有正面详细描述 + 反面明确禁止
- **视觉风格预览**：在出片前先确认场景风格和角色造型方案
- **多平台适配**：支持即梦AI、阿里万相、可灵等主流平台
- **踩坑经验内建**：影子重复、眼神错乱等已知问题的预防规则

## 📦 安装

### 方式一：克隆到 skills 目录（推荐）

```bash
git clone https://github.com/YOUR_USERNAME/traditionalopera-video-prompt.git ~/.claude/skills/traditionalopera-video-prompt
```

### 方式二：手动复制

1. 下载本仓库压缩包，解压
2. 将 `traditionalopera-video-prompt` 文件夹复制到：
   - **Windows**: `%USERPROFILE%\.claude\skills\`
   - **macOS/Linux**: `~/.claude/skills/`
3. 重启 Claude Code

### 验证安装

在 Claude Code 中输入：

```
/traditionalopera-video-prompt
```

如果看到戏曲相关的流程引导，说明安装成功。

## 🚀 使用方法

### 基本用法

直接调用技能，按照引导逐步填写需求：

```
/traditionalopera-video-prompt
```

### 带素材使用

先上传图片或音频素材，再调用技能：

```
[上传京剧花旦照片]
/traditionalopera-video-prompt 用这张图生成视频提示词
```

### 工作流程

```
① 需求分析 → ② 分场剧本 → ③ 素材建档 → ④ 分镜设计 → ⑤ 连贯性校验
→ ⑥ 确认参数 → ⑦ 场景风格方案 → ⑧ 角色造型方案 → ⑨ 组装出片
```

每步之间为串行确认，确认后才进入下一步。

### 输出内容

1. **完整提示词** — 可直接复制粘贴到视频生成平台
2. **独立素材描述** — 场景和角色描述，可单独生成参考图
3. **创作文档** — 包含剧本、角色设定、分镜表等完整记录
4. **负面提示词** — 独立列出，方便某些平台单独填写

## 📂 文件结构

```
traditionalopera-video-prompt/
├── skill.md                    # 技能主文件（完整流程 + 11个模块模板）
├── references/
│   └── opera-types.md          # 六大剧种速查参考
└── README.md                   # 本文件
```

## 🎬 支持的视频生成平台

| 平台 | 特殊适配 |
|------|---------|
| 即梦AI（Seedance） | 支持负面词字段、运动幅度分档、分镜描述 |
| 阿里万相 | 公式化提示词、首尾帧控制 |
| 可灵 | 自然语言友好、运镜需更具体描述 |
| 通用格式 | 不确定平台时的兜底方案 |

## 🎭 覆盖剧种

- 京剧 — 程式化最强，脸谱文化
- 越剧 — 抒情柔美，女子越剧
- 黄梅戏 — 通俗自然，生活气息
- 昆曲 — 最古老，水磨腔
- 豫剧 — 高亢激昂，中原风格
- 粤剧 — 岭南特色，华丽精美

## 📖 详细文档

- [技能主文件](traditionalopera-video-prompt/skill.md) — 完整的9步流程和11个提示词模块模板
- [剧种速查](traditionalopera-video-prompt/references/opera-types.md) — 六大剧种的行当、服饰、音乐、经典剧目速查

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你有以下经验，特别欢迎贡献：
- 其他戏曲剧种的补充
- 各AI视频平台的踩坑经验
- 更多程式化动作的描写模板

## 📄 License

MIT
