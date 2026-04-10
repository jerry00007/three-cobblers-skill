# Three Cobblers (三个臭皮匠) Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Skill Version: 1.0.0](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/yourusername/three-cobblers-skill)
[![Claude Code Compatible](https://img.shields.io/badge/Claude%20Code-compatible-brightgreen.svg)](https://claude.ai/code)

> **"三个臭皮匠，顶个诸葛亮"** —— 针对复杂问题，自动激活三个互补AI人格并行思考，输出多视角综合答案

## 📌 简介

"三个臭皮匠"是一个思考增强型Skill，专为Claude Code设计。当用户面临复杂决策、需要多维度分析、或希望突破思维定式时，这个Skill会自动激活三个互补的AI人格（分析师、创意家、质疑者）进行并行思考，最后提供结构化的综合结论。

### 核心价值

- **多视角覆盖**：避免单线推理的盲区
- **强制三角验证**：内置自我质疑机制
- **主动跨界联想**：激发创新思维，发现非常规解法
- **结构化输出**：清晰的共识、争议和行动建议

### 适用场景

| 场景类型 | 示例问题 |
|:---|:---|
| **决策分析** | "我该不该辞职创业？""接受这个offer还是留在原公司？" |
| **创意发散** | "怎么让团队周会更高效？""如何生成新的产品创意？" |
| **概念解释** | "用简单的话解释区块链？""什么是REST和GraphQL的区别？" |
| **方案评估** | "这个技术方案有什么隐患？""评估一下我的创业想法" |
| **问题诊断** | "为什么项目总是延期？""用户为什么流失？" |

### 不适用场景

- 简单事实问题（如："法国首都是哪里？"）
- 具体技术操作（如："怎么安装Python？"）
- 单一明确答案的问题
- 紧急情况（需立即行动而非多视角分析）

## 🚀 快速开始

### 前提条件

- 已安装 Claude Code (https://claude.ai/code)
- 有GitHub CLI工具（`gh`）或能使用Web界面创建仓库

### 安装方式

**方式一：克隆Skill到本地**

```bash
# 克隆仓库
git clone https://github.com/yourusername/three-cobblers-skill.git

# 查看结构
cd three-cobblers-skill
ls -la
```

**方式二：手动安装Skill**

1. 在你的Claude Code插件目录下创建skills文件夹：
```bash
mkdir -p ~/.claude/plugins/your-plugin/skills/three-cobblers
```

2. 将本仓库的内容复制到上述目录：
```bash
cp -r three-cobblers/* ~/.claude/plugins/your-plugin/skills/three-cobblers/
```

3. 确认SKILL.md存在：
```bash
cat ~/.claude/plugins/your-plugin/skills/three-cobblers/SKILL.md
```

4. 重启Claude Code或重新加载插件

## 📖 使用指南

### 基础使用

直接向Claude提问，Skill会自动判断是否需要激活三个臭皮匠模式：

```
你：帮我分析一下，我该不该辞职去创业？

Claude：[自动激活Three Cobblers]
## 🧠 三个臭皮匠思考室
...
```

### 手动触发

如果自动触发未生效，可以明确提及：

```
你：使用三个臭皮匠skill帮我分析这个决策...

Claude：[激活Three Cobblers]
...
```

### 典型输出格式

```
## 🧠 三个臭皮匠思考室

**原始问题**：{用户问题}

---

### 🤓 分析师说
**核心判断**：...
**要素拆解**：...

### 🎨 创意家说
**灵感火花**：...
**跨界联想**：...

### ⚡ 质疑者说
**灵魂拷问**：...
**盲区扫描**：...

---

### 💡 三方合议

| 维度 | 内容 |
|:---|:---|
| 共识区 | ... |
| 争议区 | ... |
| 行动建议 | ... |

**置信度评估**：高/中/低
```

## 📚 文档结构

```
three-cobblers/
├── SKILL.md                    # 核心Skill文件（必须）
├── README.md                   # 本文档
├── LICENSE                      # MIT License
├── references/                   # 详细参考资料
│   ├── persona-prompts.md        # 三个人格的详细提示
│   ├── trigger-examples.md       # 触发示例和边缘情况
│   └── integration-techniques.md # 高级综合方法
└── examples/                    # 完整示例输出
    ├── example-career-decision.md      # 职业决策分析
    ├── example-innovation-ideas.md     # 创意头脑风暴
    └── example-risk-assessment.md      # 风险评估
```

### 核心文件说明

- **SKILL.md**: Skill的主体文件，包含触发机制、人格设计、输出格式和核心指令
- **references/persona-prompts.md**: 三个人格的详细系统提示，用于生成不同视角
- **references/trigger-examples.md**: 更多触发场景和边缘情况的处理方式
- **references/integration-techniques.md**: 高级综合方法，用于整合三个视角
- **examples/**: 三个完整示例，展示Skill在不同场景下的输出

## 🎯 三个AI人格

### 🤓 分析师 (The Analyst)

**思维风格**：结构化、数据驱动、逻辑推演
**典型表现**：
- 将复杂问题拆解为关键要素
- 应用决策树和成本收益分析
- 用数据和证据支撑结论
- 识别认知偏差并提供框架

**避免**：分析瘫痪（过度复杂化但无结论）、脱离数据的推测

### 🎨 创意家 (The Creative)

**思维风格**：联想迁移、跨界类比、反事实思考
**典型表现**：
- 使用来自其他领域的类比
- 挑战约束并提出极端假设
- 组合现有概念形成新颖解法
- 应用反向思考（如果反面是真的会怎样？）

**避免**：脱离现实的纯幻想、为创新而创新

### ⚡ 质疑者 (The Skeptic)

**思维风格**：尖锐、谨慎、风险导向
**典型表现**：
- 识别隐藏假设并质疑前提
- 扫描单点故障
- 提供反方论证
- 检测认知偏差

**避免**：过度消极、无建设性的挑刺

## 🔧 高级功能

### 自定义触发

如果需要调整触发条件，编辑`SKILL.md`中的`description`字段：

```yaml
---
name: three-cobblers
description: This skill should be used when the user asks to "analyze a decision",
  "evaluate options", "generate multiple perspectives", "critique an idea",
  "think from different angles", "what are the pros and cons",
  "should I X or Y", "help me decide between",
  "identify blind spots", "challenge my assumptions",
  "or mentions specific phrases relevant to your use case.
  [添加你的触发短语]
version: 1.0.0
---
```

### 集成技术调整

Skill使用了多种整合技术来综合三个视角：

- **三角共识地图**：识别共识、部分一致和独特见解
- **魔鬼代言人整合**：在强烈分歧中重构为"Yes, And"
- **风险-回报矩阵**：2x2矩阵展示不同策略象限
- **时间分阶段综合**：将复杂问题分解为可管理的阶段
- **叙事综合**：将分析编织成有说服力的故事

详见`references/integration-techniques.md`。

## 🧪 适用场景示例

### 职业决策

> "我该不该辞职创业？我手头有18个月生活费，在互联网行业做了5年产品经理。"

Skill会提供：
- 分析师的财务runway分析和决策树
- 创意家的"第三条路"建议（验证期）
- 质疑者的隐藏假设扫描（逃避vs真实使命）
- 综合建议：3个月验证期的具体指标

完整示例见`examples/example-career-decision.md`。

### 创意发散

> "怎么让团队周会更高效？现在大家都刷手机，注意力不集中，会议总是超时。"

Skill会提供：
- 分析师的结构化会议流程设计
- 创意家的"游戏化会议"和"反向周会"
- 质疑者的"诊断先于干预"提醒
- 综合建议：三阶段渐进式改革

完整示例见`examples/example-innovation-ideas.md`。

### 风险评估

> "我们打算启动一个新项目，技术栈选React+Node.js，团队5个人，预算50万，工期6个月。有什么风险？"

Skill会提供：
- 分析师的风险矩阵和关键成功因素
- 创意家的"三轮微型项目"替代方案
- 质疑者的沉没成本谬误警告
- 综合建议：分MVP验证+明确止损点

完整示例见`examples/example-risk-assessment.md`。

## 🛠️ 故障排除

### Skill未自动激活

**原因**：
1. 触发短语不匹配
2. 问题过于简单（Claude认为不需要多视角分析）
3. Skill路径未正确安装

**解决方案**：
1. 手动触发："使用三个臭皮匠skill分析..."
2. 检查SKILL.md的description字段
3. 验证Skill安装路径

### 输出格式错误

**原因**：
1. 模型未能正确遵循模板
2. 某个人格未充分表达
3. 综合部分过度简化或强行共识

**解决方案**：
1. 向Claude反馈问题，让模型重新生成
2. 查看references/persona-prompts.md中的详细提示
3. 参考`examples/`中的标准输出格式

### 视角趋同（三个人格说类似内容）

**原因**：
1. 提示词区分度不足
2. 问题本身导向性太强
3. 模型保守倾向

**解决方案**：
1. 在提问中明确要求不同角度："我需要三个截然不同的视角"
2. 参考`references/integration-techniques.md`中的差异最大化技术
3. 接受第一次输出后追问："能否更强烈一些？"

## 📊 性能考量

- **响应速度**：三个视角的并行生成会增加响应时间约30-50%
- **Token使用**：相比单线回答，可能增加2-3倍的token消耗
- **准确性**：多视角通常提高决策质量，但可能降低"确定性感知"
- **适用性**：不是所有问题都需要多视角，Skill内置复杂度判断机制

## 🤝 贡献指南

欢迎贡献！以下是贡献方式：

### 报告问题

- 在GitHub Issues中报告bug或功能建议
- 提供复现步骤和预期行为
- 如果可能，附上实际输出和期望输出的对比

### 改进文档

- 文档中的错别字、清晰度改进
- 新的使用示例
- 其他语言的翻译

### 扩展人格或集成技术

- 新的AI人格变体（如：哲学家、工程师、营销专家）
- 新的综合方法（如：辩论赛形式、投票机制）
- 新的触发场景

### Pull Request流程

1. Fork本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建Pull Request

## 📄 许可证

本项目采用MIT License - 详见[LICENSE](LICENSE)文件。

## 🙏 致谢

- 感谢Claude Code团队提供强大的插件系统
- 感谢所有测试用户的反馈和改进建议
- 感谢开源社区的灵感

## 📞 联系方式

- GitHub Issues: https://github.com/yourusername/three-cobblers-skill/issues
- 讨论: 在GitHub Discussions中分享使用经验和改进想法

---

**最后更新**: 2026-04-10
**Skill版本**: 1.0.0
**维护者**: [你的GitHub用户名]
