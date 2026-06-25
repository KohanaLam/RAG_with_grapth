# 装配知识图谱范围与 Schema 草案

## 目标
知识图谱不是替代整本教材文本，而是补强以下能力：
- 部件关系查询
- 装配顺序分析
- 装配约束推理
- 工具与操作对象关联
- 常见问题与处理建议关联

## 建图范围
初版只覆盖高价值装配知识，不追求全书全量图谱化。

优先建图内容：
- 装配对象
- 组成关系
- 配合/连接/定位约束
- 装配前后顺序
- 工具或设备依赖
- 参数与工艺条件
- 常见错误与处理

暂不优先建图内容：
- 长篇背景说明
- 泛化原理介绍
- 与装配关系弱的拓展内容

## 实体类型草案
- `Part`
- `Assembly`
- `Tool`
- `Constraint`
- `Operation`
- `Parameter`
- `Material`
- `Defect`
- `Solution`

## 关系类型草案
- `part_of`
- `connects_to`
- `constrained_by`
- `assembled_before`
- `assembled_after`
- `uses_tool`
- `has_parameter`
- `causes`
- `resolved_by`
- `applies_to`

## 属性字段草案
- `name`
- `alias`
- `source_chunk_id`
- `page_refs`
- `chapter_refs`
- `description`
- `confidence`

## 初版抽取策略
- 先规则抽取，后再考虑模型抽取增强
- 每条实体和关系都保留来源 chunk
- 每次只扩一个关系类型，不同时铺开全部 schema
- 先保证可人工核查，再追求覆盖率

## 与文本知识库的关系
- 文本知识库负责保留完整语义
- 图谱负责补强结构关系
- 后续检索时按问题类型决定优先走文本还是图谱
