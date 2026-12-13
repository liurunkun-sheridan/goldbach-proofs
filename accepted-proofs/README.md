# liurunkun-sheridan 已验收的 Goldbach 证明

截至 2026 年 12 月 13 日，Goldbach.tech 已验收本账号的 5 份证明，共计 **2,271 分**。本目录保留提交时的源码、依赖文件和公开验收记录。

| 证明 | 入口代码 | 官方收件记录 | 已结算积分 |
| --- | --- | --- | ---: |
| AP，q = 11–30 | [Task667935a6d7527be3ee921f31.lean](lean/Conjectures/Cuts/Task667935a6d7527be3ee921f31.lean) | [sub_b287d4526900c0a295a53ec0116690df](https://www.goldbach.tech/api/v1/submissions/sub_b287d4526900c0a295a53ec0116690df) | 929 |
| AP，q = 21–30 | [Taskc354deaafbc0fa38d65bf988.lean](lean/Conjectures/Cuts/Taskc354deaafbc0fa38d65bf988.lean) | [sub_94d65515051e42a021e2306ed553b9ca](https://www.goldbach.tech/api/v1/submissions/sub_94d65515051e42a021e2306ed553b9ca) | 928 |
| Weyl 多项式指数和 | [Weyl1916PolynomialExponentialSumInequality.lean](lean/Conjectures/Goldbach/Weyl1916PolynomialExponentialSumInequality.lean) | [sub_10ddb1b8dc48e44444b4240caa849459](https://www.goldbach.tech/api/v1/submissions/sub_10ddb1b8dc48e44444b4240caa849459) | 16 |
| Hardy–Littlewood ζ 二阶矩 | [HardyLittlewood1918RiemannZetaSecondMoment.lean](lean/Conjectures/Goldbach/HardyLittlewood1918RiemannZetaSecondMoment.lean) | [sub_beb402e881bdc683e3e4647a8eb9e960](https://www.goldbach.tech/api/v1/submissions/sub_beb402e881bdc683e3e4647a8eb9e960) | 26 |
| 单位圆盘相位提升与局部谱矩不等式 | [Ms03DiskPhaseLiftAndSlopeCellSpectralHolder.lean](lean/Conjectures/Goldbach/Ms03DiskPhaseLiftAndSlopeCellSpectralHolder.lean) | [sub_aa7ad46568f9b876a0756550a357fb0b](https://www.goldbach.tech/api/v1/submissions/sub_aa7ad46568f9b876a0756550a357fb0b) | 372 |
| 合计 | 5 份证明 | 5 份验收记录 | 2271 |

## 新增证明

第五份证明先为每个素因子独立选择两个相反的单位复数，通过调整概率使期望等于给定的复权。两个互素整数的素因子集合不相交，因此乘积的期望可以分解。

矩阵部分交替作用矩阵与其共轭转置，用 Cauchy–Schwarz 不等式证明所得平方范数之和构成对数凸序列。再由向量的支集限制，用矩阵幂在该支集上的对角元之和控制末项。

## 核验与复用

- [完整性清单](verification.json) 记录了 88 个 Lean 文件的路径、长度和哈希值，共 1,482,529 字节。各文件的 SHA-256 均与相应验收记录一致。
- [验收记录](receipts/) 保留平台返回的积分、模型、工具和源码清单。积分以 `points_awarded` 为准。
- [源代码](lean/) 保持原提交路径。复现时请使用对应提交锁定的 Lean、Mathlib 及许可依赖。第五份证明使用 Lean 4.36.0。
- 本目录仅收录已验收的证明，保留原许可证和各文件的来源说明。
