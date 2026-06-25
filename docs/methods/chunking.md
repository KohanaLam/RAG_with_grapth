# 教材分块方案

## 目标
为《机械装配技术》教材建立适合 RAG 的 chunk 体系，兼顾：
- 概念解释
- 工艺步骤问答
- 表格与图文说明
- 后续知识图谱抽取

## 当前输入语料
- 当前默认输入教材：`机械装配技术.pdf`
- 当前 chunk 方案首先针对这本教材设计，不假设多书混合场景
- 后续如果加入其他文档，先保持这本教材的 chunk schema 不变，再评估是否扩展

## 核心原则
- 结构优先，长度兜底。
- 先保留教材自然语义单元，再做长度控制。
- 不把“步骤链”“表格说明”“图文配套内容”机械切碎。
- chunk 必须可回溯到原页、原章、原节。

## 推荐分块层次
### 第一层：按教材结构切
- 章
- 节
- 小节
- 知识点
- 工艺步骤
- 表格
- 图注与配套说明
- 习题与解析

### 第二层：按内容类型定 chunk
- 定义类：短段保留为单独 chunk
- 步骤类：整套步骤尽量保留在同一 chunk
- 表格类：表格及必要说明一起保留
- 图文类：图号、图注、正文说明绑定
- 习题类：题目和解析不拆散

### 第三层：长度约束
- 当结构块过长时再切分
- 初版建议：
  - 正文 chunk：约 200 到 400 中文字
  - 步骤 chunk：允许更长，但不随意切断
  - 相邻 chunk：保留小范围 overlap

## 初版 chunk 类型
- `knowledge_point`
- `procedure`
- `table`
- `figure_note`
- `chapter_intro`
- `exercise`

## 初版元数据字段
- `chunk_id`
- `chapter_id`
- `chapter_title`
- `section_id`
- `section_title`
- `chunk_type`
- `page_start`
- `page_end`
- `source_text`
- `keywords`
- `image_refs`
- `related_figure_ids`
- `parent_page_ids`

## 不推荐做法
- 全书纯固定 token 机械切块
- 完全依赖模型做黑盒语义分块
- 表格、步骤、图注与正文全部混切
- 只存 chunk 文本，不保留原始定位信息

## 与图谱阶段的衔接
后续知识图谱优先从以下 chunk 类型抽取：
- `procedure`
- `knowledge_point`
- `table`
- `figure_note`

不要求所有 chunk 都参与建图。
