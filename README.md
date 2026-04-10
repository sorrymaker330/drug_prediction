# 💊 scanpy_drug_prediction

[![Framework: CellForge-Agent](https://img.shields.io/badge/Framework-CellForge--Agent-blue.svg)](https://github.com/xiaolab-xjtu/CellForge-Agent)
[![Method: scFOCAL](https://img.shields.io/badge/Algorithm-scFOCAL-success.svg)](#)

> **基于单细胞转录组特征逆转的特定细胞亚群药物预测技能 (Agent Skill)**

## 🧬 简介 (Overview)

`scanpy_drug_prediction` 是专为 **[CellForge Agent](https://github.com/xiaolab-xjtu/CellForge-Agent)** 框架开发的自动化高通量药物发现技能。

面对肿瘤内异质性（Intratumor Heterogeneity），传统的药物筛选难以精准打击特定的耐药细胞亚群。本技能底层集成了发表于 *Nature Communications* 的 **scFOCAL** 分析原理，通过计算单细胞靶标亚群的转录组疾病特征（Disease Signature）与 LINCS L1000 数据库中小分子药物的转录组共识特征（TCSs）的 **Spearman 散度（Discordance）**，在系统生物学宏观网络层面上，预测能够“逆转”该细胞病理/耐药状态的潜在治疗药物。

## ⚙️ 核心机制 (Core Mechanism)

1. **特征提取**：自动从 `AnnData` 对象中提取用户指定亚群（如具有高耐药性的 Cluster 0）的平均基因表达谱。
2. **特征对齐**：与 L1000 的 Landmark 核心保守基因进行交集映射（建议配合 `scanpy_ortholog_humanization` 技能实现跨物种无缝转换）。
3. **疾病特征逆转 (Disease Signature Reversal)**：计算细胞表达谱与药物扰动图谱的 Spearman 秩相关系数。寻找具有显著强负相关（Spearman $\rho < 0$）的药物，即判定为具有逆转潜力的候选药物。

## 🔗 在 CellForge 流水线中的定位

本技能属于 CellForge AI 药物发现管线中 **自上而下 (Top-down)** 的宏观转录组海选模块。
它通常作为 `structure_docking_validation` (基于受体靶点的微观分子对接验证) 技能的上游步骤。大模型 Agent 可先调用本技能输出具有逆转潜力的 Top N 药物名单，随后将名单送入对接引擎进行 3D 物理验证，实现**“宏观网络纠偏 + 微观结构验证”**的完美闭环。

## 🛠️ 参数说明 (Parameters)

大模型 Agent 可自主推断或由用户配置以下参数：

* `groupby`: 聚类标签所在的列名（默认为 `'leiden'`）。
* `target_cluster`: 需要靶向消除或逆转的目标细胞亚群 ID（例如 `'0'`）。
* `n_top_drugs`: 需要输出的顶级候选药物数量（默认为 `10`）。
* `l1000_db_path`: 本地 L1000 TCS 参考矩阵的 CSV 文件路径。

## 📊 输出 (Outputs)

技能执行完毕后，将自动在输出目录中生成：
1. **Markdown 报告 (`.md`)**：包含匹配基因数及 Top N 药物的名称、Spearman rho 和 P-value，供人类阅读。
2. **CSV 数据表 (`.csv`)**：结构化的预测结果，供下游数据挖掘或其他 Agent 技能读取。
3. **AnnData 更新**：分析历史与结果将序列化写入 `adata.uns`，确保大模型的后续推理具备上下文记忆。

---
*Developed for CellForge Agent Pipeline.*