# Chinese Academic Humanizer

> 消除中文学术论文的 AI 生成痕迹，一键恢复自然学术表达

一个面向中文学术论文的 Claude Code Skill，用于消除 AI 生成痕迹，将文本重写为符合中文母语研究者习惯的自然学术表达。适用于 LaTeX 源文件级别的学位论文、期刊论文润色。

**关键词：** `去AI味` `论文润色` `中文学术写作` `Claude Code Skill` `thesis polishing` `AI writing detection` `学术论文降AI率` `LaTeX 润色` `毕业论文` `学位论文`

## 安装

### Claude Code

将本仓库克隆到 Claude Code 的 skills 目录：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Cade250/chinese-academic-humanizer.git ~/.claude/skills/chinese-academic-humanizer
```

或手动复制 skill 文件：

```bash
mkdir -p ~/.claude/skills/chinese-academic-humanizer
cp -r SKILL.md references/ ~/.claude/skills/chinese-academic-humanizer/
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/Cade250/chinese-academic-humanizer.git ~/.config/opencode/skills/chinese-academic-humanizer
```

> **Note:** OpenCode 同样会扫描 `~/.claude/skills/` 目录，因此克隆到 `~/.claude/skills/` 即可同时兼容 Claude Code 和 OpenCode。

## 使用

### 在 Claude Code 中

```
/chinese-academic-humanizer

[粘贴你的论文段落或章节]
```

也可以直接描述需求，Skill 会自动触发：

```
帮我把这段去一下AI味：[粘贴文本]
```

```
润色一下这一节的表达：[粘贴文本]
```

### 在 IDE 中（推荐）

在 VS Code / Cursor 等 IDE 中，选中需要润色的 LaTeX 文本，直接对 AI 说：

```
润色一下选中的文本
```

```
去一下AI味
```

AI 会在 Skill 的指导下直接修改源文件中的对应内容。

### 工作原理

Skill 采用两步协议执行：

1. **检测阶段** — 快速扫描文本，判断是否存在 AI 生成痕迹。如果原文已经足够自然，直接保留，不会为了修改而修改。
2. **修改阶段** — 针对检测到的问题，在 LaTeX 源文件中直接修改，保留核心逻辑与专业术语，只调整表达的自然度和流畅度。

## 核心设计理念

### 宁缺毋滥

Skill 的首要原则是**不做不必要的修改**。原文已经自然、严谨且无明显 AI 特征时，会原样保留。这避免了"为了润色而润色"导致反而破坏原文风格的问题。

### 术语保真

严禁因"重复惩罚"机制而替换专业术语。例如不会将"卷积神经网络"交替改称为"该架构"、"本框架"。学术界惯用说法（如"梯度爆炸"）同样会被保留。

### 体量保证

不会过度精简文本。面对冗长或生硬的表达，优先考虑重写而非简单删减，以保障论文篇幅。

## 识别的 AI 味模式

Skill 内置了 6 类中文学术写作中常见的 AI 生成模式，每类都配有具体的 Before/After 示例：

| # | 模式 | 典型特征 |
|---|------|---------|
| 1 | 翻译腔与机械长句 | 多重"的"字结构的超长定语 |
| 2 | 宏大叙事 | 毋庸置疑、颠覆性、范式转移等空洞渲染 |
| 3 | 滥用被动语态 | 中文学术少用的"被"字句 |
| 4 | 四字成语滥用 | 耦合内聚、日新月异等强行堆砌 |
| 5 | 机械列表与排版依赖 | 第一...第二...第三...的高度结构化列举 |
| 6 | 精简 vs 重写误判 | 仅做精简无法消除 AI 味的情况 |

详细的示例与修改建议见 [references/patterns.md](references/patterns.md)。

## 完整示例

**修改前（AI 味）：**

> 毋庸置疑，为了解决这一痛点，本研究提出的大型网络架构，标志着该领域一次颠覆性的范式转移。该架构通过构建一个基于注意力机制的融合模块，从而实现对多模态特征的深度交互，这不仅显著提升了模型的表征能力，更有效降低了计算开销。面对真实临床诊疗环境中不可避免的常态化模态缺失，本研究设计了一种全新的应对策略。

**修改后：**

> 针对上述问题，本文提出了一种新的网络架构。该架构设计了一个注意力融合模块，通过深度交互实现多模态特征的有效融合，在提升表征能力的同时降低了计算开销。针对临床数据采集中普遍存在的模态缺失（Modality Missing）问题，本研究进一步提出了相应的应对策略。

## 与其他项目的区别

| | 本 Skill | [humanizer](https://github.com/blader/humanizer) | [awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing) |
|---|---------|---------|---------|
| **目标语言** | 中文学术论文 | 英文通用文本 | 中英双语（Prompt 模板 + Skills） |
| **形态** | Claude Code Skill（自动加载） | Claude Code Skill | Prompt 模板集合 + Skills 教程 |
| **使用方式** | 直接在对话中触发 | 直接在对话中触发 | 复制 Prompt 到聊天框 |
| **适用场景** | LaTeX 源文件级别的论文润色 | 通用文本去 AI 味 | 翻译、润色、实验分析等多种写作场景 |

## 致谢

本 Skill 的设计思路受到以下两个开源项目的启发：

- [blader/humanizer](https://github.com/blader/humanizer) — 基于 Wikipedia "Signs of AI writing" 指南的英文文本去 AI 味 Skill，其模式识别 + Before/After 示例的组织方式为本 Skill 提供了重要参考。
- [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing) — 面向 AI 时代的学术写作工具集合，其中"去 AI 味（Word 中文）"的 Prompt 设计为本 Skill 的约束规则和执行协议提供了基础框架。

## License

MIT
