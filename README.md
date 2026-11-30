# My Skills

个人 Skill 仓库。每个一级子目录是一个 OpenCode skill，目录名即 skill id，目录内必须有 `SKILL.md`。

## 当前 Skills

| Skill | 说明 |
| --- | --- |
| `job-share` | 从飞书表格提取指定日期发布的校招岗位，逐条生成可发微信群的岗位分享文案（含性质标签、公司简介、岗位、地点、投递链接） |

## 安装 / 使用

OpenCode 会自动发现 `~/.config/opencode/skills/` 下的 skill。把本仓库克隆到该目录即可（新会话生效）：

```bash
git clone https://github.com/JarsirLiu/skills.git ~/.config/opencode/skills
```

之后在任意项目的新会话里说「用 job-share skill 处理这个飞书表，提取 X 月 X 日的岗位」即可。

其他 AI 工具：把对应 skill 目录复制到它约定的 skills 目录（如 `.agents/skills/`、`.opencode/skills/`）。

## 新增 Skill

1. 新建 `<skill-id>/SKILL.md`，必须带 frontmatter（缺 `description` 模型不会自动发现）：

   ```markdown
   ---
   name: Skill 名称
   description: 什么时候用这个 skill（模型靠这段自动判断要不要加载）
   ---
   ```

2. 脚本、模板、参考文档放在同一目录，`SKILL.md` 内用相对路径引用。
3. 更新上表，提交并 push。
