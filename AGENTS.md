# AGENTS.md

## 项目目的
本项目用于从《机械装配技术》教材出发，逐步构建一个面向机器人装配场景的知识库系统。
系统目标不是只回答概念题，而是同时支持：
- 概念解释
- 工艺步骤问答
- 部件关系查询
- 装配顺序分析
- 装配约束与条件推理

## 项目目标
- 先建立可用的教材 RAG 基线系统。
- 再补充装配知识图谱，增强关系与顺序推理能力。
- 最终形成“文本检索 + 图谱增强”的混合知识库原型。
- 全过程保留可复现的中间产物、评测结果和阶段总结。

## 项目方法
项目按阶段推进，不一次性做完：
1. 文档规划与目录搭建
2. OCR 与清洗规范确定
3. 教材分块与元数据设计
4. 向量库与基础检索验证
5. 评测集与基线评测
6. 装配知识图谱 schema 设计与抽取
7. 图谱增强检索与对比实验

当前方法主线：
- 第一阶段以结构化 chunk RAG 为主。
- 第二阶段仅对高价值装配知识建图。
- 第三阶段再做文本检索与图谱检索融合。

## 当前知识来源
- 当前首批知识源为根目录教材：`机械装配技术.pdf`
- 当前默认处理对象就是这本教材，后续 OCR、清洗、分块、建库、评测都先围绕它展开
- 如果后续新增论文、工艺卡、操作手册，统一先登记到 `docs/project/source_corpus.md`

## 协作规则
- 一次只推进一个阶段或一个明确子任务。
- 每完成一个阶段，先验证，再更新文档。
- 先保留原始中间产物，不随意覆盖或删除。
- 新增内容优先放到对应目录，不把细节堆在顶层。
- 处理中文文件统一使用 UTF-8 编码。

## 目录说明
- `AGENTS.md`：项目总入口，只保留目的、目标、方法、目录和协作约束。
- `docs/project/`：项目路线、阶段计划、阶段总结规范。
- `docs/project/source_corpus.md`：记录当前知识来源、文件位置、处理优先级和用途。
- `docs/methods/`：核心方法文档，如分块策略、图谱 schema、检索方案。
- `docs/evaluation/`：评测任务、指标和实验记录规范。
- `docs/superpowers/specs/`：面向实现前的设计说明。
- `docs/superpowers/plans/`：按阶段执行的任务计划。

后续数据与脚本目录按阶段逐步创建，例如：
- `ocr_output/`
- `ocr_cleaned/`
- `rag_chunks/`
- `vector_db/`
- `assembly_graph/`
- `graph_rag_results/`
- `evaluation/`

## 阅读顺序
1. 先看 `docs/project/task_plan.md`
2. 再看 `docs/project/roadmap.md`
3. 再看 `docs/project/source_corpus.md`
4. 方法实现前分别查看：
   - `docs/methods/chunking.md`
   - `docs/methods/graph_schema.md`
   - `docs/evaluation/eval_plan.md`
