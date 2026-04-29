# init-my-claude

在官方 `claude init` 之后，对项目的 `CLAUDE.md` 进行个性化增强和汉化。

## 功能

- **中文汉化**：将官方 `init` 生成的英文规则翻译为自然流畅的中文
- **智能合并**：读取 `templates/` 下的个性化模板，理解其含义后按需合并到 `CLAUDE.md`
- **冲突解决**：当模板内容与现有 `CLAUDE.md` 冲突时，优先使用模板内容

## 安装

```bash
cp -r /path/to/init-my-claude ~/.claude/skills/init-my-claude
```

## 使用

1. 在项目目录中运行 `claude init` 生成基础 `CLAUDE.md`
2. 然后对 Claude 说：
   - "帮我完善一下 CLAUDE.md"
   - "用 init-my-claude 补充规则"
   - "汉化并个性化 CLAUDE.md"

## 目录结构

```
init-my-claude/
├── SKILL.md                   # Skill 主文件
├── templates/
│   ├── coding-standards.md    # 编码规范
│   ├── workflow.md            # 工作流程
│   └── project-management.md  # 项目管理
└── references/                # 预留参考文档目录
```

## 自定义规则

将你自己的个性化规则以 `.md` 文件形式放入 `templates/` 目录即可。Skill 会自动读取所有模板文件并智能合并到项目的 `CLAUDE.md` 中。

模板文件使用中文编写，Skill 会理解其含义后按需补充，而非直接复制粘贴。

## 模板内容说明

| 文件 | 内容 |
|------|------|
| `coding-standards.md` | 语言风格、思考与规划、简洁优先、精准修改、目标驱动执行、代码风格、错误处理 |
| `workflow.md` | 任务处理、代码修改流程、沟通风格 |
| `project-management.md` | 文件组织规范、版本控制规范 |
