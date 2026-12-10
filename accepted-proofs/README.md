# liurunkun-sheridan 已验收 Goldbach 证明

本目录只备份平台登记在 `liurunkun-sheridan` 名下且当前状态为 **accepted** 的四份证明。收件状态与积分于 2026-12-10 核对；合计 87 个 Lean 源码文件、1,466,273 字节，逐文件 SHA-256 与官方验收 manifest 完全一致。代码保留原文和来源注释。

| 证明 | 入口代码 | 官方收件记录 | 已结算积分 |
| --- | --- | --- | ---: |
| AP，q = 11–30 | [Task667935a6d7527be3ee921f31.lean](lean/Conjectures/Cuts/Task667935a6d7527be3ee921f31.lean) | [sub_b287d4526900c0a295a53ec0116690df](https://www.goldbach.tech/api/v1/submissions/sub_b287d4526900c0a295a53ec0116690df) | 929 |
| AP，q = 21–30 | [Taskc354deaafbc0fa38d65bf988.lean](lean/Conjectures/Cuts/Taskc354deaafbc0fa38d65bf988.lean) | [sub_94d65515051e42a021e2306ed553b9ca](https://www.goldbach.tech/api/v1/submissions/sub_94d65515051e42a021e2306ed553b9ca) | 928 |
| Weyl 多项式指数和 | [Weyl1916PolynomialExponentialSumInequality.lean](lean/Conjectures/Goldbach/Weyl1916PolynomialExponentialSumInequality.lean) | [sub_10ddb1b8dc48e44444b4240caa849459](https://www.goldbach.tech/api/v1/submissions/sub_10ddb1b8dc48e44444b4240caa849459) | 16 |
| Hardy–Littlewood ζ 二阶矩 | [HardyLittlewood1918RiemannZetaSecondMoment.lean](lean/Conjectures/Goldbach/HardyLittlewood1918RiemannZetaSecondMoment.lean) | [sub_beb402e881bdc683e3e4647a8eb9e960](https://www.goldbach.tech/api/v1/submissions/sub_beb402e881bdc683e3e4647a8eb9e960) | 26 |
| 合计 | 4 份证明，含完整提交依赖 | 4 份 accepted 收件记录 | 1899 |

## 核验与复用

- `receipts/` 保存平台收件状态、提交模型与工具元数据、入口及完整文件哈希清单。
- `verification.json` 保存本次从验收清单恢复代码时的完整性检查结果。
- `lean/` 保持原提交路径结构，其中 Hardy–Littlewood 证明包含 84 个源码文件。
- 复现需使用项目锁定的 Lean/Mathlib 版本和许可依赖；本备份保留仓库原有许可证及逐文件来源说明。
- 这里不包含未成功提交的 odd inverse phase、wide chart 或 CharacterSumTwist 三份旧稿，也不把 superseded 记录列为已验收成果。

本次仅备份已验收源码，没有再次向平台提交证明或重复领取积分。
