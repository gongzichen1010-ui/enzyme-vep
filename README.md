# enzyme-vep

用蛋白语言模型预测**酶突变后的催化活性变化**，并分析它在什么情况下失效。

## 目标

在一个酶的深度突变扫描（DMS）数据上：

1. 用现成的蛋白语言模型给每个单点突变打一个分
2. 计算模型分数与实验活性的相关性（Spearman）
3. 分析模型在哪些突变上失效，以及为什么

## 状态

- [x] 确定方向
- [ ] 环境搭好
- [ ] 数据下载
- [ ] 第一个 Spearman 数字
- [ ] 失效分析
- [ ] README 可复现

## 数据

ProteinGym 的 `BLAT_ECOLX` 系列 assay（TEM-1 β-内酰胺酶，氨苄青霉素抗性）。

> 数据文件较大，不放进仓库，见 `data/README.md`。

## 环境

```
pip install -r requirements.txt
```

## 目录

```
data/        数据（不提交）
notebooks/   探索性分析
```

## 备注

- 参考计划：`../酶催化效应预测_12周计划.md`
- 论文清单：`../papers/README.md`
