---
name: agent-packager-skill
description: Use when the user asks to package an agent, generate an agent packaging config, or prepare a release config (「打包智能体」「生成agent config」「准备发布配置」), or when the upstream pipeline (book classification → Instructions → Knowledge Base) is complete and the final publish config must be generated. Outputs 06-package-config.md targeting gemini (default) or chatgpt.
---

# Agent Packager Skill

## 触发条件

当用户要求"打包智能体"、"生成打包配置"、"生成agent config"、"准备发布配置"时触发。
当上游流程（分类→Instructions→Knowledge Base）全部完成，需要生成最终发布配置时自动调用。

## 输入格式

接收以下三项输入：

```
- 分类结果：书名、领域标签、认知难度级别、核心概念
- Instructions：完整的System Prompt（Markdown格式）
- Knowledge Base：知识库文件列表（文件名、路径、内容摘要）
- 目标平台：gemini（默认）或 chatgpt
```

## 输出格式

生成文件：`06-package-config.md`，写入当前项目工作目录。

---

## 名称生成规则

**公式：** `[核心概念] + 认知教练`

**取名优先级：**

1. 书名本身就是品牌时，直接使用书名短语：`财报掘金认知教练`
2. 书名过长时，提取核心概念词：`财报分析认知教练`
3. 多本书同领域时，用领域通用词：`财务报表认知教练`

**约束：**
- 总长度 ≤ 12个中文字符（含后缀"认知教练"4字）
- 不使用标点符号
- 不使用英文

---

## Description 生成公式

**模板：**

```
当你在[具体场景]时，帮你[动作词]+[目标对象]。
```

**场景词库（按领域）：**
- 财务分析：`分析企业财务健康度`、`解读财报关键指标`、`识别财务风险信号`
- 投资决策：`评估投资标的`、`构建投资逻辑框架`、`做出买入卖出判断`
- 商业分析：`理解商业模式`、`拆解竞争格局`、`评估战略可行性`

**动作词库：**
- 诊断类：`诊断`、`识别`、`发现`
- 分析类：`拆解`、`解读`、`透视`
- 决策类：`决策`、`判断`、`选择`

**约束：**
- 总长度 ≤ 80个中文字符
- 必须包含场景和动作两个要素
- 不使用"AI"、"人工智能"等技术词汇
- 不使用"全方位"、"一站式"等营销词汇

---

## Conversation Starters 设计原则

每个智能体必须生成 **3个** Conversation Starters，严格遵循以下三类各一个：

### 类型一：高频痛点型（必须触发RAG）

**设计规则：**
- 描述用户最常遇到的真实困惑
- 以问句形式呈现
- 长度15-40字
- **必须包含知识库中的核心概念标签**，触发RAG检索

**示例：**
```
我看到利润表上盈利很高，但现金流很差，这说明什么问题？
```

### 类型二：框架展示型（必须触发RAG）

**设计规则：**
- 直接请求智能体展示其核心分析框架
- 展示智能体的专业能力和方法论
- 长度15-40字
- **必须包含知识库中的方法论/框架标签**，触发RAG检索

**示例：**
```
帮我用张新民的结构化分析框架，拆解一家企业的利润质量
```

### 类型三：探索引导型

**设计规则：**
- 引导用户从一个有趣的角度开始探索
- 降低使用门槛，激发好奇心
- 长度15-40字
- 可以不含RAG触发标签

**示例：**
```
我手上有份年报，帮我找到最值得关注的3个信号
```

**RAG标签触发规则：**
- 痛点型和框架型的starter中，必须嵌入知识库文档的关键词或核心概念
- 关键词选择标准：用户高频使用 + 知识库中有对应文档
- 触发方式：自然语言中包含该关键词，而非生硬堆砌

---

## 安全免责声明

**固定文本（直接嵌入输出，不修改）：**

```
> ⚠️ **免责声明**
>
> 本智能体基于特定书籍内容构建，提供的分析框架和观点来自原著作者。
> 本智能体不构成投资建议、财务咨询或专业诊断。
> 所有分析结果仅供参考，重大决策请咨询持牌专业人士。
> 使用本智能体即表示您理解并同意上述条款。
```

---

## 输出模板

输出文件名：`06-package-config.md`

```markdown
# 智能体打包配置

## 基础信息

| 配置项 | 内容 |
|--------|------|
| 平台 | {{platform}} |
| 名称 | {{agent_name}} |
| Description | {{description}} |

## System Prompt

{{instructions}}

> 以下内容嵌入System Prompt末尾：

---

## Conversation Starters

{{starter_1}}

{{starter_2}}

{{starter_3}}

## 免责声明

> ⚠️ **免责声明**
>
> 本智能体基于特定书籍内容构建，提供的分析框架和观点来自原著作者。
> 本智能体不构成投资建议、财务咨询或专业诊断。
> 所有分析结果仅供参考，重大决策请咨询持牌专业人士。
> 使用本智能体即表示您理解并同意上述条款。

## 平台适配说明

### Gemini（默认）
- Description字段直接填入智能体描述
- System Prompt填入Instructions框
- Conversation Starters逐条填入开场白配置
- 免责声明已嵌入System Prompt末尾

### ChatGPT
- Description填入GPT描述
- System Prompt填入Instructions
- Conversation Starters填入对话开头建议
- 免责声明已嵌入Instructions末尾
```

---

## 执行流程

```
输入：分类结果 + Instructions + Knowledge Base + 目标平台
  │
  ├─ Step 1：从分类结果提取核心概念，按名称规则生成agent_name
  │
  ├─ Step 2：根据领域+动作词库，按Description公式生成description
  │
  ├─ Step 3：从Instructions和Knowledge Base中提取高频概念标签
  │
  ├─ Step 4：按三类原则生成3个Conversation Starters
  │    ├─ 痛点型：嵌入RAG标签（知识库关键词）
  │    ├─ 框架型：嵌入RAG标签（方法论关键词）
  │    └─ 引导型：降低门槛，激发好奇心
  │
  ├─ Step 5：组装完整输出，写入 06-package-config.md
  │
  └─ 输出：确认文件路径 + 配置摘要
```
