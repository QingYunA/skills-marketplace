# Skills Marketplace

云青的 Claude Code / MiMoCode skills 合集。

## 安装

### 方式一：手动安装

```bash
# 克隆仓库
git clone https://github.com/QingYunA/skills-marketplace.git /tmp/skills-marketplace

# 复制 skill 到 Claude Code skills 目录
cp -r /tmp/skills-marketplace/skills/yunqing-report ~/.codex/skills/

# 或复制到 MiMoCode skills 目录
cp -r /tmp/skills-marketplace/skills/yunqing-report ~/.agents/skills/
```

### 方式二：skill-installer（Claude Code）

在 Claude Code 中运行：
```
/install-skill github:QingYunA/skills-marketplace/skills/yunqing-report
```

## Skills 列表

| Skill | 说明 | 触发词 |
|-------|------|--------|
| [yunqing-report](skills/yunqing-report/) | 云青风格技术汇报撰写 | 写汇报、写周报、进展同步 |

## 目录结构

```
skills-marketplace/
├── README.md
└── skills/
    └── yunqing-report/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── examples.md
```

## 添加新 Skill

1. 在 `skills/` 下创建新目录
2. 按标准 skill 结构放入 `SKILL.md`、`agents/`、`references/` 等
3. 更新本 README 的 Skills 列表
4. 提交推送
