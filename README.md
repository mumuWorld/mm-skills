# mm-skills

个人 WorkBuddy 技能仓库：存放自己写的技能，便于备份、版本管理与分享。

## 技能列表

| 技能 | 用途 | 调用 |
|---|---|---|
| `commit-and-push` | 检查状态、审阅 diff、按 Git 规范拟定提交信息，确认后 commit 并 push 当前分支 | `/commit-and-push` |

该技能设置了 `disable-model-invocation: true`：默认不自动加载，只在手动输入 `/commit-and-push` 时触发。

## 目录结构

```text
mm-skills/
├── README.md
├── .gitignore
└── skills/
    └── commit-and-push/
        └── SKILL.md
```

## 安装 / 同步

每个技能是一个目录，目录内 `SKILL.md` 为 Skill 格式（YAML frontmatter + Markdown 正文）。

克隆后复制到 WorkBuddy 用户技能目录（`~/.workbuddy/skills/`）：

```bash
git clone git@github.com:mumuWorld/mm-skills.git
cp -R mm-skills/skills/* ~/.workbuddy/skills/
```

也可以只对某个技能做软链，让仓库改动直接生效（新开对话后加载）：

```bash
ln -s "$PWD/mm-skills/skills/<name>" ~/.workbuddy/skills/<name>
```

## 新增技能

1. 新建目录 `skills/<name>/`，写入 `skills/<name>/SKILL.md`，frontmatter 至少包含 `name`、`description`。
2. 常用字段：`description_zh`、`examples_zh`、`disable-model-invocation: true`。
3. 提交信息带前缀：`feat(<scope>): ...`。
