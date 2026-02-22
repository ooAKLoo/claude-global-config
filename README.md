# Claude Global Config

Claude Code 全局规范文件，跨项目 / 跨设备复用。

## 使用方式

将文件部署到 `~/.claude/` 目录：

```bash
# 克隆仓库
git clone https://github.com/ooAKLoo/claude-global-config.git ~/claude-global-config

# 创建符号链接
ln -sf ~/claude-global-config/CLAUDE.md ~/.claude/CLAUDE.md
ln -sf ~/claude-global-config/docs ~/.claude/docs
```

之后所有项目中 Claude Code 会自动读取这些规范。

## 文件结构

```
├── CLAUDE.md              # 索引文件（Claude 自动读取）
├── docs/
│   ├── design-system.md   # 设计系统（颜色、圆角、字号、组件模板）
│   └── motion.md          # 动效规范（Tab、Button Group、Spring 参数）
└── README.md
```

## 新增规范

1. 在 `docs/` 下新建 `.md` 文件
2. 在 `CLAUDE.md` 的规范索引表中加一行
3. 推送到 GitHub
4. 各设备 `git pull` 即可同步
