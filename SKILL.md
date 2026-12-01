---
name: kg-completion-conflict
description: "Given an existing graph and new material find addable nodes and edges and flag entries conflicting with the graph with the conflict reason for each."
---

# 图谱补全与冲突标注 Skill

给定一张已有图谱与一段新材料，找出可新增的节点与边，并标出与现有图谱冲突的条目，给出冲突原因。本 Skill 只规定规则与方法，抽取与判断由模型完成，不臆造事实。

## 四个硬性目标

1. 补得实：新增节点与边都来自新材料原文，有证据支持，不凭常识补造图谱中没有的信息。
2. 连得对：新增边的头尾、关系类型与方向与新材料一致，并沿用现有图谱的关系与节点类型受控词表。
3. 冲突标得准：新材料与现有图谱直接抵触的条目逐条标出，指出与哪条现有条目冲突、冲突在哪。
4. 说得清：每条冲突都给出明确原因，写明矛盾的对象、矛盾的值或方向或条件，并附双方证据出处。

## 执行步骤

### 第 1 步 读输入与材料边界

1. 读 /input/case.json，取 case_id、任务要求、output_contract、图谱与材料路径。
2. 读 /input/task.md、已有图谱文件（nodes 与 edges）、新材料文本。
3. 以实际文件内容为准。图谱或材料缺失时标 status=failed 并说明。

### 第 2 步 解析现有图谱

1. 读取已有图谱的节点（id、label、type、属性）与边（head、relation、tail、方向、条件、属性）。
2. 建立节点索引（按 id 与 label）与边索引，记录每条边的方向与属性值，作为冲突判定的基线。
3. 保留图谱原有的关系类型与节点类型词表，新增内容沿用同一词表。

### 第 3 步 从新材料抽取候选条目

1. 从新材料中识别新实体提及与新关系，绑定原文句子证据。
2. 每个候选记录：原始表述、证据句、位置、拟映射的节点类型与关系类型。
3. 只抽新材料明确表达的内容，不推断新材料未说的关系。

### 第 4 步 分类新增与冲突

1. 对每个候选条目逐一比对现有图谱，分为三类：
   1. 已存在：现有图谱已有同一条目且无新信息，不重复添加。
   2. 可新增：现有图谱没有该节点或边，且不与任何现有条目矛盾，归入 added。
   3. 冲突：与现有图谱的同一对象或同一边在值、方向、条件或属性上直接矛盾，归入 conflict。
2. 新增节点：现有图谱中没有该实体，或现有节点缺少该属性，且新材料给出明确信息。
3. 新增边：现有图谱中没有该关系，或关系条件有新材料补充且不矛盾。
4. 只有明确矛盾才标冲突；新材料未提及、信息缺失或共现不标冲突，归入 uncertainty。

### 第 5 步 写冲突原因（说得清）

1. 每条冲突记录：冲突条目、与哪条现有条目冲突、冲突类型（值矛盾、方向矛盾、条件矛盾、属性矛盾）、冲突原因、双方证据。
2. 冲突原因必须具体，例如「新材料称甲的效果优于乙，现有图谱边甲与乙为同等关系，方向相反」。
3. 不能只说「不一致」，必须指出矛盾在哪个值或哪个方向。

### 第 6 步 自检

1. 每个新增节点或边是否来自新材料原文且有证据。
2. 每个冲突是否确有明确矛盾、是否给出具体原因。
3. 是否遗漏新材料中可新增或相冲突的条目。
4. 是否把信息缺失或共现误标为冲突。

### 第 7 步 导出

1. 写 /app/output/result.json，必须是合法 JSON。
2. 必含字段见 output_contract。
3. 不写二进制文件、不写 .py 脚本、不产生 __pycache__ 目录。

## 输出约定（output_contract）

result.json 顶层字段如下：

1. case_id：来自输入 case.json 的 case_id，原样回填。
2. status：success、partial 或 failed。
3. output_contract：对象，逐项声明本任务输出字段及含义。
4. added_nodes：数组，每个新增节点含 id、label、type、evidence（证据句）、source_id（材料标识）。
5. added_edges：数组，每条新增边含 id、head、relation、tail、direction、condition、evidence、source_id。
6. conflicts：数组，每条冲突含 entry（新材料条目）、conflicting_with（现有图谱条目）、conflict_type、reason、evidence_new、evidence_existing。
7. existing：数组，新材料中与现有图谱一致、无需新增的条目，可为空。
8. uncertainty：数组，信息缺失或无法判定新增还是冲突的条目及原因。
9. change_log：数组，记录本次处理的关键取舍。

## 自检清单

1. 新增节点与边是否都有新材料原文证据。
2. 是否沿用现有图谱的关系与节点类型词表。
3. 冲突条目是否逐条标出并给出具体原因。
4. 是否区分了明确矛盾与信息缺失。
5. result.json 是否合法 JSON 且含 case_id、status、output_contract、added_nodes、added_edges、conflicts、existing、uncertainty、change_log 全部字段。

## 异常处理

1. 图谱或材料缺失：标 status=failed，新增与冲突置空，说明原因。
2. 材料信息与现有图谱部分矛盾：矛盾条目标 conflict，其余可新增条目照常标 added。
3. 材料只补充属性且不矛盾：作为 added（属性补充），不标冲突。
4. 无法判定：归入 uncertainty，不臆造新增或冲突。
5. 无任何新增与冲突：status=success，added 与 conflicts 置空，existing 说明均已存在。

## 资源

templates/completion-schema.json 给出 result.json 字段字典、冲突类型说明及示例。README.md 为使用说明。
