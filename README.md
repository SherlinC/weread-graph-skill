# WeRead Graph - 微信读书知识图谱 Skill

一个 [Claude Code](https://claude.ai/code) 自定义 Skill，将微信读书的划线笔记和评论自动整理成 Obsidian 知识关联图谱。

**无需配置，即装即用** — Skill 会自动发现你的 Obsidian Vault 路径，自动从你的读书笔记中提炼主题，不预设任何内容方向。

## 它能做什么

1. **自动发现主题** — 从你的划线和评论中提炼出跨书关联的核心主题
2. **生成 Theme 文件** — 每个主题一个 `Theme-*.md` 文件，按子主题组织引用
3. **增量更新** — 新同步的书会自动匹配到已有主题
4. **维护总览** — 书籍分布统计、超级节点、个人金句集

最终效果：在 Obsidian Graph View 中看到你的阅读知识网络。

## 前置条件

- [Claude Code](https://claude.ai/code) 已安装
- [Obsidian](https://obsidian.md/) 已安装
- 微信读书笔记已通过 [Weread Plugin](https://github.com/zhaohongxuan/obsidian-weread-plugin) 同步到 Obsidian

## 安装

```bash
mkdir -p ~/.claude/skills/weread-graph/references
cp SKILL.md ~/.claude/skills/weread-graph/
cp references/moc-template.md ~/.claude/skills/weread-graph/references/
```

不需要修改任何配置，Skill 会自动发现你的 Vault 路径。

## 使用方法

### 首次使用

```
/weread-graph init
```

Claude 会：
1. 自动找到你的 Obsidian Vault 和微信读书笔记
2. 扫描所有笔记，提取划线和评论
3. 分析内容，提炼出 5-10 个跨书主题
4. 向你展示主题方案，确认后创建 Theme 文件

### 日常更新

```
/weread-graph          # 只处理新书
/weread-graph new      # 同上
```

同步了新书后运行，自动匹配到已有主题。如果发现全新主题，会先征求你的意见。

### 其他命令

```
/weread-graph update 人类简史    # 重新分析指定书
/weread-graph add-theme 领导力   # 手动添加一个主题
```

### 自然语言触发

也可以直接说：
- "更新图谱"
- "关联笔记"
- "分析读书笔记"

## 生成的文件结构

```
你的 Obsidian Vault/
└── 微信读书/
    ├── 读书笔记/                # Weread Plugin 同步的（已有）
    │   ├── 人类简史/
    │   ├── 源泉/
    │   └── ...
    ├── themes/                  # Skill 生成的 Theme 文件
    │   ├── Theme-认知与真相.md
    │   ├── Theme-人性规律.md
    │   └── ...
    └── 主题关联总览.md          # 总入口
```

## Theme 文件格式

每个 Theme 文件包含：

```markdown
---
title: 主题名
type: theme
tags: [weread-graph]
---

# 主题名

> 一句话描述

## 子主题A

### [[书名]]
> 划线原文

- 你的评论：**"你写的评论"**

## 关联主题

- [[Theme-另一个主题]] — 关联说明
```

详见 `references/moc-template.md`。

## 主题发现原则

Skill 按以下方式自动发现主题：

- **跨书概念聚类** — 同一概念在 3+ 本不同领域的书中出现
- **用户评论热点** — 你反复在评论中提到的关切和感悟
- **意外连接** — 不同领域书籍出现相似观点（如历史与投资）
- **主题命名** — 4-8 个字，简短有力，跨领域

## License

MIT
