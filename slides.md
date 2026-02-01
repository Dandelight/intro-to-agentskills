---
theme: seriph
background: https://source.unsplash.com/collection/94734566/1920x1080
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Claude Skills 开发全指南
  融合官方指南、Skill Creator 和 Agent Skills Spec
drawings:
  persist: false
transition: slide-left
title: 开发 Claude Skills
---

# 开发 Claude Skills 全指南
从入门到精通：构建可复用、高效的 AI 工作流

<div class="pt-12">
  <span class="px-2 py-1 rounded bg-gray-200 dark:bg-gray-800">
    Based on Official Guide + Skill Creator + Agent Skills Spec
  </span>
</div>

---
layout: default
---

# 什么是 Skill?

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

### 🧩 核心定义

Skill 是模块化的、自包含的包，通过提供专业知识、工作流和工具来扩展 Claude 的能力。

它不仅是"指令"，更是 **"入职指南" (Onboarding Guides)**：

- 将 Claude 从通用智能体 → 领域专家
- 捕捉过程性知识和最佳实践
- 让模型无需每次重新学习

</div>

<div>

### 🍳 "厨房" 类比

**MCP** 提供厨房、工具、食材<br>
**Skills** 提供菜谱和烹饪技巧

<div class="mt-4 text-sm opacity-80">
<br>

### Skill 的四大能力

1. **专业工作流**: 特定领域的多步骤程序
2. **工具集成**: 处理特定格式或 API
3. **领域专长**: 公司业务逻辑、Schema、政策
4. **打包资源**: 脚本、参考文档、模板
</div>

</div>

</div>

---

# 🚀 极速入门：使用 skill-creator

官方推荐的最快上手路线（仅需 15-30 分钟）。

<div class="bg-blue-50 dark:bg-blue-900 p-6 rounded-lg mt-4">
  <h3 class="text-xl font-bold mb-4">Step 1: 启用 skill-creator</h3>
  <p class="mb-4">在 Claude.ai 或 Claude Code 中启用 <code>skill-creator</code>，它本身也是一个 skill。</p>

  <h3 class="text-xl font-bold mb-4">Step 2: 自然语言构建</h3>
  <p class="mb-4">直接告诉 Claude 你的需求：</p>
  <code class="text-lg bg-white dark:bg-black px-4 py-2 rounded block">
    "Help me build a skill using skill-creator. I want to manage Linear sprint planning."
  </code>
</div>

### Skill Creator 的三大能力

- **生成**: 从对话生成符合规范的 `SKILL.md` 和文件结构
- **审查**: 检查常见问题（模糊描述、结构错误）
- **迭代**: 基于测试反馈优化 Skill

---
layout: two-cols
---

# Step 1: 建立文件结构

遵循 Agent Skills 规范的严格目录结构。

### 📂 标准结构

```text {all|1|2|2|3-7}
skill-name/          <-- 必须符合命名规范
├── SKILL.md         <-- Required (核心指令)
└── Optional Resources
    ├── scripts/     <-- 可执行代码 (Python/Bash)
    ├── references/  <-- 参考文档 (按需加载)
    └── assets/      <-- 输出素材 (模板/图标)
```

### 命名约束 (Strict Rules)
- **name**: 1-64 字符，仅小写字母、数字、短横线
- **格式**: `^[a-z0-9]+(-[a-z0-9]+)*$`
- **禁止**: 不能以 `-` 开头/结尾，不能连续 `--`

::right::

# 📦 各目录的作用

##### **scripts/** 可执行代码
- **包含**: Python, Bash, JavaScript 等
- **用途**: 需要确定性可靠性的任务
- **好处**: 高效、可离线执行
- **示例**: `scripts/rotate_pdf.py`

##### **references/** 参考文档
- **包含**: API 文档、业务规则、Schema
- **用途**: 详细资料，按需加载
- **原则**: 维持 SKILL.md 精简
- **示例**: `references/api_doc.md`

##### **assets/** 输出资源
- **包含**: 模板、图片、字体
- **用途**: 生成输出时复制或修改
- **特点**: 不加载到 Context
- **示例**: `assets/slides.pptx`

---

# Step 2: 编写 YAML Frontmatter

这是 Claude 决定**何时**加载你 Skill 的唯一依据。

### 必填字段

```yaml {all|2|3}
---
name: pdf-processing
description: >
  Extracts text and tables from PDF files, fills PDF forms, merges documents.
  Use when working with PDF files or when user mentions PDFs, forms, or extraction.
---
```

### 可选字段

```yaml {all|4-9}
license: Apache-2.0
compatibility: Requires docker and jq
metadata:
  version: "1.0"
  author: my-org
---
```


### 🔒 关键约束

- **name**: 必须与文件夹名完全一致，kebab-case
- **description**: 必须 1-1024 字符，包含<strong>[做什么] + [何时用]</strong>

- **不要在 Body 写 "何时用"**: Frontmatter 是唯一的触发机制

---

# Step 3: 编写指令内容

使用 Markdown 编写具体的操作步骤和建议模式。

### 推荐结构

```markdown
# Skill Name

## Instructions

### Step 1: [First Major Step]
清晰的操作指导...

### Step 2: [Second Major Step]
详细的参数说明...

## Error Handling
### Common Issue: Connection Failed
1. 检查 API Key
2. 验证网络...

## Progressive Disclosure References
For advanced features, see [ADVANCED.md](references/ADVANCED.md).
```

---

### 🎯 编写原则

- **具体化**: "运行 `validate.py`" 而非 "验证数据"
- **自由度控制**:
  - 高自由度（文本）：探索性任务
  - 中自由度（伪代码）：有偏好模式
  - 低自由度（脚本）：脆弱、易错流程
- **简练优先**: 每段内容都要问 "这段话值得它的 Token 代价吗？"

---
layout: center
---

# Step 4: 渐进式披露 (Progressive Disclosure)

核心设计原则：分层加载，节省 Context。

```mermaid
graph LR
    A[Level 1: Metadata<br>~100 tokens] -->|Always Loaded| B(System Prompt)
    B -->|Trigger Match| C[Level 2: SKILL.md Body<br><5k words]
    C -->|When Needed| D[Level 3: Bundled Resources]
    D --> E(references/*.md<br>scripts/*.py<br>assets/*)
```

### 为什么要分层？
- **Level 1**: 快速判断是否相关
- **Level 2**: 执行核心工作流
- **Level 3**: 深入细节和参考

**目标**: 保持 SKILL.md < 500 行，将 >10k 字的详细内容移至 `references/`

---

# 渐进式披露的三大模式

<div class="grid grid-cols-3 gap-4 mt-6">

<div class="bg-blue-50 dark:bg-blue-900 p-4 rounded">
  <div class="text-lg font-bold mb-2">模式 1: 高层指南 + 引用</div>
  <div class="text-sm">
    <code>Advanced features: See [FORMS.md](references/FORMS.md)</code>
    <br><br>
    Claude 仅在用户需要表单功能时才读取 FORMS.md。
  </div>
</div>

<div class="bg-green-50 dark:bg-green-900 p-4 rounded">
  <div class="text-lg font-bold mb-2">模式 2: 按领域/变体组织</div>
  <div class="text-sm">
    <code>references/aws.md</code><br>
    <code>references/gcp.md</code><br>
    <code>references/azure.md</code>
    <br><br>
    用户选什么服务就读什么文件。
  </div>
</div>

<div class="bg-purple-50 dark:bg-purple-900 p-4 rounded">
  <div class="text-lg font-bold mb-2">模式 3: 条件性细节</div>
  <div class="text-sm">
    <em>简单编辑直接改 XML。</em><br>
    <em>需要修订模式？见 [REDLINING.md](references/REDLINING.md)</em>
    <br><br>
    将高级功能链接到专门文件。
  </div>
</div>

</div>

---

# Step 5: 完整开发流程 (6-Step Method)

遵循技能创建的标准程序。

<v-clicks>

1.  **理解 (Understand)**
    收集具体用例：用户会说什么？想要完成什么？

2.  **规划 (Plan)**
    识别可复用资源：需要什么脚本？参考文档？资产？

3.  **初始化 (Init)**
    运行脚本生成模板：<br>
    <code>scripts/init_skill.py &lt;name&gt; --path &lt;dir&gt;</code>

4.  **编辑 (Edit)**
    编写 SKILL.md，实现脚本和参考文档。
    <br><em>记住：这也是为另一个 Claude 实例写的。</em>

5.  **打包 (Package)**
    验证并打包：<br>
    <code>scripts/package_skill.py &lt;path&gt;</code> <br>
    <span class="text-xs text-green-600">自动创建 .sketch 文件并验证</span>

6.  **迭代 (Iterate)**
    基于真实使用反馈优化。

</v-clicks>


---
layout: two-cols
---

## ⚠️ 禁止包含的文件

Skill 应只包含执行任务所需的文件。**不要**创建辅助文档：

```text
❌ README.md
❌ INSTALLATION_GUIDE.md
❌ CHANGELOG.md
❌ QUICK_REFERENCE.md
```

<div class="mt-4 text-sm bg-red-50 dark:bg-red-900 p-2 rounded">
  创建额外文档只会增加混乱和困惑。Skill 应该只包含 AI 完成工作所需的上下文，而不是元数据或面向用户的文档。
</div>

---

# Step 6: 验证与测试

使用官方工具确保 Skill 符合规范。

### 使用 skills-ref 验证

```bash
skills-ref validate ./my-skill
```

它会自动检查：
- YAML frontmatter 格式
- 命名规范 (正则匹配)
- 字段完整性

### 常见问题排查

<div class="grid grid-cols-2 gap-4 mt-4 text-sm">

<div class="bg-yellow-50 dark:bg-yellow-900 p-3 rounded">
  <strong>🚫 无法加载?</strong>
  <ul>
    <li>文件夹名与 YAML name 是否一致?</li>
    <li>是否使用了 XML 标签?</li>
    <li>SKILL.md 大小写正确吗?</li>
  </ul>
</div>

<div class="bg-orange-50 dark:bg-orange-900 p-3 rounded">
  <strong>🔔 触发太频繁?</strong>
  <ul>
    <li>添加负面触发词</li>
    <li>细化 description</li>
    <li>明确说明 Not To Use</li>
  </ul>
</div>

</div>

---

# 最终检查清单 (Final Checklist)

在发布前，请逐一确认：

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">

<div>

### 结构与命名
- [ ] **文件夹**: Kebab-case (无大写/空格)
- [ ] **核心文件**: `SKILL.md` 存在且拼写正确
- [ ] **禁止目录**: 无 `README.md` 等辅助文件

### 内容合规
- [ ] **YAML name**: 与文件夹名完全一致
- [ ] **YAML description**: 包含功能和触发词 (1-1024 字符)
- [ ] **无 XML**: Frontmatter 中无 `< >` 符号

</div>

<div>

### 优化与测试
- [ ] **渐进式披露**: 详细内容移至 `references/`
- [ ] **SKILL.md 长度**: < 500 行
- [ ] **文件路径**: 相对路径正确，引用文件存在
- [ ] **功能测试**: 触发词测试通过
- [ ] **反向测试**: 无关查询不会触发
- [ ] **skills-ref**: 通过验证

</div>

</div>

<div class="mt-8 text-center p-4 bg-gray-100 dark:bg-gray-800 rounded">
  <span class="text-xl font-bold">🎉 恭喜！你的 Skill 已准备好部署</span>
  <br>
  <span class="text-sm opacity-75">下一步：上传到 Claude.ai 或通过 API 集成</span>
</div>
