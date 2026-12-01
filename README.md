# 图谱补全与冲突标注 Skill（kg-completion-conflict）

给定一张已有图谱与一段新材料，找出可新增的节点与边，并标出与现有图谱冲突的条目，给出冲突原因。不臆造事实。

## 目录

```
SKILL.md                            Skill 本体（规则、工作流、自检、异常处理）
templates/completion-schema.json    result.json 字段字典、冲突类型与示例
README.md                           本文档
```

## 四个硬性目标

1. 补得实：新增节点与边都来自新材料原文，有证据。
2. 连得对：新增边的头尾、关系类型与方向与新材料一致，沿用现有词表。
3. 冲突标得准：直接抵触的条目逐条标出。
4. 说得清：每条冲突给出具体原因与双方证据。

## 使用流程

1. 读 /input/case.json、/input/task.md、已有图谱与新材料。
2. 解析现有图谱，建立节点与边索引。
3. 从新材料抽取候选条目并绑定证据。
4. 逐条比对，分为已存在、可新增、冲突三类。
5. 明确矛盾才标冲突，信息缺失归 uncertainty。
6. 每条冲突写具体原因与双方证据。
7. 自检后写 /app/output/result.json。

## 输出约定

result.json 必含 case_id、status、output_contract、added_nodes、added_edges、conflicts、existing、uncertainty、change_log。conflicts 每条含 entry、conflicting_with、conflict_type、reason、evidence_new、evidence_existing。

## 限制

- 新增内容必须有新材料原文证据，不凭常识补造。
- 只有明确矛盾才标冲突，共现与信息缺失不标冲突。
- 冲突原因必须具体到矛盾的值、方向或条件，不能只说「不一致」。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
