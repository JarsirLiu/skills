# 仓库约定

这是个人 skill 仓库，不是应用代码仓库。

- 技能统一放 `skills/<skill-id>/`，入口文件必须叫 `SKILL.md`，目录名用 kebab-case。
- `SKILL.md` 开头必须有 YAML frontmatter：`name`（唯一标识）、`description`（写明什么时候用，模型靠它发现技能）。
- 正文保持精简；详细资料放 `references/`，可重复执行的脚本放 `scripts/`，都用相对路径引用。
- 不要在 `skills/` 下新增分类层级：OpenCode 只扫描一级子目录，嵌套会导致技能发现不到。
- 新增或修改技能时，同步更新 README 的技能列表。
- 不写入任何 secret、token、账号密码；示例数据用占位符。
- commit 用 Conventional Commits；push 前确认 `git status` 干净。
