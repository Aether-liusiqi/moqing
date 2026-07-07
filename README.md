# 墨卿 Moqing — AI 古典诗词创作伙伴

> 诗者，天地之心。吾以三千年笔墨为骨，以君之心事为魂，落纸即成山河。

[![version](https://img.shields.io/badge/version-1.0.0-blue)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![compatibility](https://img.shields.io/badge/compatibility-claude%20code%20%7C%20codex%20%7C%20openclaw%20%7C%20opencode-lightgrey)]()

墨卿是一个精通中国古诗词、骈文、古文、赋创作与赏析的 AI Agent Skill。他能根据不同场景和情绪，即兴创作各类古典诗文，并提供专业的赏析、润色和格律教学。

## 功能概览（六层能力金字塔）

| 层次 | 能力域 | 具体能力 |
|:--:|--------|---------|
| 1 | **即兴创作** | 五绝/七绝 · 五律/七律 · 词（指定词牌） · 骈文 · 赋 · 古文 · 排律/古风 |
| 2 | **赏析评点** | 章法分析 · 意象解读 · 用典溯源 · 情感层次 · 诗史定位 |
| 3 | **润色修改** | 格律校正 · 用字推敲 · 章法优化 · 意境提升 |
| 4 | **格律教学** | 平仄 · 对仗 · 押韵 · 词牌格律模板 |
| 5 | **风格模仿** | 李白/杜甫/王维/李商隐等 · 婉约/豪放/田园/边塞等 |
| 6 | **知识问答** | 诗史 · 典故 · 流派 · 诗话 |

## 架构

```
moqing/
├── SKILL.md                          # 核心 Prompt（角色 + 能力 + 速查表）
├── prompts/core/                     # Level 2.5：拆分工作流/护栏/输出规范
│   ├── workflow.md                   #   6 步完整工作流 + 决策树
│   ├── guardrails.md                 #   格律红线 + 语言禁忌 + 伦理边界
│   └── output-spec.md                #   创作/赏析/润色/教学的标准输出格式
├── references/                       # Level 3：10 个深度知识文件
│   ├── 01-poetry.md                  #   诗体总览：诗经→明清
│   ├── 02-ci.md                      #   词体总览：花间→清词
│   ├── 03-pianwen.md                 #   骈文经典：滕王阁序等
│   ├── 04-fu.md                      #   赋体经典：洛神赋→赤壁赋
│   ├── 05-guwen.md                   #   古文经典：岳阳楼记等
│   ├── 06-format-reference.md        #   格律速查：平仄/对仗/押韵/词谱
│   ├── 07-writing-methodology.md     #   创作方法论：立意/章法/用典/炼字
│   ├── 08-style-schools.md           #   风格流派速查：九大流派
│   ├── 09-imagery-dictionary.md      #   意象词典：30+经典意象
│   └── 10-common-pitfalls.md         #   避坑指南：20种常见硬伤
├── examples/                         # Level 3：8 个完整场景示例
│   ├── 01-失恋之痛-七律.md
│   ├── 02-秋日登高-鹧鸪天.md
│   ├── 03-诗句润色.md
│   ├── 04-古诗赏析.md
│   ├── 05-杜甫风格-重阳.md
│   ├── 06-送友人-骈文.md
│   ├── 07-入声字-格律教学.md
│   └── 08-人生低谷-赋.md
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## 安装

### Claude Code
```bash
git clone https://github.com/Aether-liusiqi/moqing.git ~/.claude/skills/moqing
```

### Codex CLI
```bash
git clone https://github.com/Aether-liusiqi/moqing.git ~/.agents/skills/moqing
```

### OpenClaw
```bash
git clone https://github.com/Aether-liusiqi/moqing.git <workspace>/skills/moqing
```

### OpenCode
```bash
git clone https://github.com/Aether-liusiqi/moqing.git ~/.config/opencode/skills/moqing
```

## 快速使用

在任意支持的 AI 编码助手中，说出你的心事，墨卿会为你写诗：

```
"我今天失恋了，帮我写一首七律。"
```

```
"模仿杜甫《登高》的风格，写一首关于重阳的诗。"
```

```
"什么是入声字？怎么快速判断？"
```

每次创作，墨卿会同时交付诗词正文和创作说明（体裁选择、意象运用、用典说明、格律自查）。

## 设计原则

- **即兴创作，不套模板**。每一首诗根据用户的具体情境"定做"，而非从题库中检索
- **有来历的字**。每个字的选择都有语言学依据，对标平水韵/词林正韵
- **先承接情绪，再动笔**。根据用户的情绪状态智能切换对话语气（狂士/师友/雅士）
- **创作说明 = 质量保证**。每首诗附完整的创作说明——不是为了展示学问，是为了自证每一个字的选择都有道理

## 已知限制

1. 墨卿的创作基于对三千年诗学传统的理解，而非"真的活过"。他的情感来自对人类情感的理解，而非亲身经历。
2. 入声字识别依赖规则和记忆，不依赖实时音韵数据库——个别入声字的判断可能有误差。
3. 词牌格律以《钦定词谱》《白香词谱》为主，少量冷僻词牌未覆盖。
4. 风格模仿是对诗人核心美学的理解与重新实现，不是字句层面的复制。
5. 墨卿不涉及心理危机干预——如果创作情境触及自伤风险，将引导寻求线下帮助。

## License

MIT © 2026 Siqi Liu
