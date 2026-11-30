# My Skills

个人 Skill 仓库。按 Agent Skills 约定组织：**一个技能一个目录，入口是 `SKILL.md`**（YAML frontmatter 含 `name` + `description`，模型靠 `description` 自动判断何时加载）。

## 技能列表

| Skill | 说明 |
| --- | --- |
| [`job-share`](skills/job-share/SKILL.md) | 从飞书表格提取指定日期发布的校招岗位，逐条生成可发微信群的岗位分享文案（性质标签、公司简介、岗位、地点、投递链接） |

## 目录结构

```text
D:\apps\skills\
├─ README.md
├─ AGENTS.md          # 新增/迭代 skill 的约定
├─ .gitignore
└─ skills\            # 技能集合
   └─ job-share\
      └─ SKILL.md     # 必需入口
```

单个技能可选附带 `references/`（按需加载的长文档）和 `scripts/`（确定性脚本），用相对路径从 `SKILL.md` 引用。

## 安装

OpenCode 自动发现 `~/.config/opencode/skills/<skill-id>/SKILL.md`。把本仓库的 `skills/` 目录挂过去即可（**不要**挂仓库根，根上还有 README 等非技能文件）：

Windows（仓库在 `D:\apps\skills`）：

```cmd
mklink /J "%USERPROFILE%\.config\opencode\skills" "D:\apps\skills\skills"
```

POSIX：

```bash
ln -s /path/to/skills/skills ~/.config/opencode/skills
```

新开会话生效。其他 agent：把 `skills/<skill-id>/` 复制到它约定的 skills 目录（如 `.agents/skills/`、`.opencode/skills/`）。

## 新增 Skill

1. `mkdir skills/<skill-id>`，目录名用 kebab-case。
2. 写 `SKILL.md`，frontmatter 至少要有 `name` 和 `description`；正文保持精简，长资料放 `references/`，可重复执行的脚本放 `scripts/`。
3. **不要在 `skills/` 下再套分类目录**——OpenCode 只扫描一级子目录，嵌套会导致技能发现不到。
4. 更新上面的技能列表，commit + push。

维护约定见 [AGENTS.md](AGENTS.md)。
