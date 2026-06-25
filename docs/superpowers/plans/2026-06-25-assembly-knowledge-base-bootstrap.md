# Assembly Knowledge Base Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 从空目录起步，按阶段搭建教材知识库项目的文档、OCR 基线、分块基线、向量检索基线和图谱增强框架。

**Architecture:** 先建立文档和方法约束，再按“OCR -> 清洗 -> chunk -> 向量检索 -> 评测 -> 图谱 -> 增强检索”的顺序推进。每个阶段产出独立目录、独立验证记录和独立总结，避免在未验证前叠加复杂能力。

**Tech Stack:** Python, PyMuPDF, RapidOCR/等价 OCR 组件, JSONL, Chroma 或等价向量库, 本地脚本, Markdown 文档

---

### Task 1: 项目骨架与文档入口

**Files:**
- Create: `AGENTS.md`
- Create: `docs/project/roadmap.md`
- Create: `docs/project/task_plan.md`
- Create: `docs/methods/chunking.md`
- Create: `docs/methods/graph_schema.md`
- Create: `docs/evaluation/eval_plan.md`

- [x] **Step 1: 写入顶层入口文档**

已完成于当前回合：`AGENTS.md`

- [x] **Step 2: 写入路线图与任务计划**

已完成于当前回合：`docs/project/roadmap.md`、`docs/project/task_plan.md`

- [x] **Step 3: 写入第一批方法文档**

已完成于当前回合：`docs/methods/chunking.md`、`docs/methods/graph_schema.md`、`docs/evaluation/eval_plan.md`

- [ ] **Step 4: 人工检查文档一致性**

Run: 检查 `AGENTS.md` 中引用的文档路径是否全部存在  
Expected: 所有入口路径均存在，且目录结构一致

### Task 2: OCR 阶段设计与目录初始化

**Files:**
- Create: `docs/methods/ocr_pipeline.md`
- Create: `ocr_output/`
- Create: `ocr_cleaned/`

- [ ] **Step 1: 写 OCR 流程文档**

内容至少包括：
- 输入 PDF 类型
- 页面级输出格式
- OCR 失败页处理策略
- 清洗前后文件组织方式

- [ ] **Step 2: 初始化 OCR 输出目录**

Create:
- `ocr_output/`
- `ocr_cleaned/`

- [ ] **Step 3: 定义最小验证样本**

Run: 选 3 到 5 页作为 OCR 抽样页  
Expected: 后续 OCR 实现只先验证该样本，不直接跑全书

### Task 3: chunk 基线实现准备

**Files:**
- Create: `rag_chunks/`
- Modify: `docs/methods/chunking.md`

- [ ] **Step 1: 固化 chunk schema**

在 `docs/methods/chunking.md` 中补全：
- 字段定义
- chunk type 定义
- page 与 section 的引用规则

- [ ] **Step 2: 初始化 chunk 输出目录**

Create:
- `rag_chunks/`

- [ ] **Step 3: 设计 chunk 质量检查清单**

至少检查：
- 是否切断步骤链
- 是否切断表格说明
- 是否保留页码和章节定位

### Task 4: 向量检索基线准备

**Files:**
- Create: `vector_db/`
- Create: `docs/methods/retrieval_baseline.md`

- [ ] **Step 1: 写基线检索文档**

内容至少包括：
- embedding 模型选择
- 向量库选择
- Top-k 默认值
- 返回证据格式

- [ ] **Step 2: 初始化向量库目录**

Create:
- `vector_db/`

- [ ] **Step 3: 定义第一轮检索验证问题**

至少覆盖：
- 概念类
- 步骤类
- 表格类

### Task 5: 图谱增强准备

**Files:**
- Create: `assembly_graph/`
- Create: `graph_rag_results/`
- Modify: `docs/methods/graph_schema.md`

- [ ] **Step 1: 明确首批实体和关系范围**

首批只允许小范围：
- 实体：`Part`、`Assembly`、`Constraint`、`Operation`
- 关系：`part_of`、`constrained_by`、`assembled_before`

- [ ] **Step 2: 初始化图谱目录**

Create:
- `assembly_graph/`
- `graph_rag_results/`

- [ ] **Step 3: 设计图谱抽样检查表**

至少检查：
- 实体是否重复
- 关系方向是否一致
- 来源 chunk 是否可追溯

### Task 6: 评测准备

**Files:**
- Create: `evaluation/`
- Modify: `docs/evaluation/eval_plan.md`

- [ ] **Step 1: 初始化评测目录**

Create:
- `evaluation/`

- [ ] **Step 2: 固化问题类型清单**

至少包含：
- 概念解释
- 工艺步骤
- 部件关系
- 装配顺序
- 约束推理

- [ ] **Step 3: 定义基线与增强对比规则**

Expected:
- 所有图谱增强结果必须对照文本基线
- 不允许只报告增强后的单边结果
