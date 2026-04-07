# WeRead Graph - 微信读书知识图谱 Skill

一个 [Claude Code](https://claude.ai/code) 自定义 Skill，用于将微信读书的划线笔记和评论自动整理成 Obsidian 知识关联图谱。

## 它能做什么

你在微信读书上划线、写评论，这个 Skill 会：

1. **扫描** Obsidian Vault 中的微信读书笔记
2. **提取** 划线原文和你的评论
3. **识别** 跨书主题关联（语义匹配，不是简单关键词）
4. **生成/更新** MOC（Map of Content）文件，按主题组织引用
5. **维护** 一个总览文件，展示书籍分布和超级节点

最终效果：在 Obsidian Graph View 中看到你的阅读知识网络。

## 前置条件

- [Claude Code](https://claude.ai/code) CLI 已安装
- [Obsidian](https://obsidian.md/) 已安装
- 微信读书笔记已通过 [Weread Plugin](https://github.com/zhaohongxuan/obsidian-weread-plugin) 同步到 Obsidian

## 安装

将 `SKILL.md` 和 `references/` 目录复制到你的 Claude Code skills 目录：

```bash
# 创建 skill 目录
mkdir -p ~/.claude/skills/weread-graph/references

# 复制文件
cp SKILL.md ~/.claude/skills/weread-graph/
cp references/moc-template.md ~/.claude/skills/weread-graph/references/
```

### 修改路径

安装后需要修改 `SKILL.md` 中的路径，匹配你的 Obsidian Vault 位置：

```markdown
### Step 1: 定位目录

1. Obsidian Vault 路径: `/你的路径/Obsidian Vault/`
2. 微信读书笔记目录: `微信读书/读书笔记/`
3. 主题图谱目录: `微信读书/主题图谱/`
4. 总览文件: `微信读书/主题关联总览.md`
```

## 使用方法

在 Claude Code 中有三种调用方式：

### 1. Slash Command

```
/weread-graph              # 默认 new 模式，只处理新书
/weread-graph new          # 同上
/weread-graph update 人类简史  # 重新分析指定书籍
/weread-graph all          # 重建全部图谱（耗时长）
```

### 2. 自然语言触发

直接用中文说：

- "更新图谱"
- "关联笔记"
- "分析读书笔记"
- "更新读书笔记关联"

Claude 会自动识别并触发 Skill。

### 3. 典型工作流

```
# 1. 先在 Obsidian 中同步微信读书笔记（通过 Weread Plugin）

# 2. 打开 Claude Code，运行
/weread-graph

# 3. Claude 会：
#    - 扫描发现 3 本新书
#    - 读取划线和评论
#    - 匹配到 5 个主题
#    - 更新对应的 MOC 文件
#    - 更新总览

# 4. 打开 Obsidian Graph View 查看新的关联
```

## 预设主题

Skill 内置了 10 个核心主题，你可以根据自己的阅读方向修改：

| 主题 | MOC 文件 | 匹配信号 |
|------|---------|---------|
| 幻觉与认知真相 | `MOC-幻觉与认知真相.md` | 认知偏差、虚构故事、贪嗔痴、洗脑 |
| 人性从未改变 | `MOC-人性从未改变.md` | 历史循环、本能、基因驱动 |
| 执着即痛苦 | `MOC-执着即痛苦.md` | 放下、无常、内耗、情绪观察 |
| 权力控制与制度 | `MOC-权力控制与制度.md` | 统治、宣传、操控、集权 |
| 消费主义批判 | `MOC-消费主义批判.md` | 品牌、广告、多巴胺、注意力经济 |
| 独立思考 vs 二手人生 | `MOC-独立思考vs二手人生.md` | 原创、从众、自我表达 |
| 水与无为 | `MOC-水与无为.md` | 流动、顺势、虚空、庖丁解牛 |
| 心态与决策 | `MOC-心态与决策.md` | 理性、耐心、焦虑、复利 |
| 智慧不可言传 | `MOC-智慧不可言传.md` | 体验、自渡、语言的边界 |
| 向上管理与信息判断 | `MOC-向上管理与信息判断.md` | 职场、分寸、用人 |

### 自定义主题

如果 Claude 在分析中发现新内容无法归入现有主题，会提议创建新的 MOC。你也可以直接编辑 `SKILL.md` 中的主题定义来添加/修改主题。

## 生成的文件结构

```
微信读书/
├── 读书笔记/              # Weread Plugin 同步的笔记（每本书一个目录）
│   ├── 人类简史/
│   ├── 源泉/
│   └── ...
├── 主题图谱/              # Skill 生成的 MOC 文件
│   ├── MOC-幻觉与认知真相.md
│   ├── MOC-人性从未改变.md
│   ├── MOC-执着即痛苦.md
│   └── ...（共 10 个）
└── 主题关联总览.md        # 总入口，包含统计和金句
```

## MOC 文件格式

每个 MOC 文件包含：

- **YAML frontmatter**：标题、类型、标签
- **按子主题分组的引用**：划线原文 + 你的评论
- **双向链接**：`[[书名]]` 格式，Obsidian 自动建立关联
- **关联主题**：MOC 之间的交叉引用

详见 `references/moc-template.md`。

## 注意事项

- Skill 只追加新内容，不会删除已有引用
- 有评论的划线优先收录（代表你深度思考过的内容）
- 不是所有划线都会收录，只收录与主题高度相关的
- `all` 模式会重建全部图谱，耗时较长，建议在新会话中运行

## License

MIT
