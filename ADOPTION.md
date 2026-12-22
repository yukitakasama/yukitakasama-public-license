# 采用说明与仓库清单

本文件记录 YKPL 1.0 的采用方法、已处理仓库、例外和提交记录。状态会在迁移完成后更新。

## 采用规则

- 无现成许可的仓库：新增 `LICENSE`、`NOTICE`，在 README 增加许可段。
- 原为本人署名 MIT 的仓库：旧 MIT 保留为 `LICENSE-MIT`，新增 YKPL `LICENSE`；README 说明旧版本仍按 MIT，当前及后续版本按 YKPL。
- 含第三方内容或混合许可的仓库：YKPL 只覆盖许可人享有著作权的部分；保留 CC BY 4.0、MIT、NOTICE、OFL 等原文件和署名，并在 `NOTICE` 和 README 中明确排除。无法清晰分割的仓库不整体迁移。
- 含其他署名贡献者的仓库不替换许可，须先取得贡献者书面同意。
- 每个仓库一个提交，提交消息：`Adopt Yukitakasama Public License 1.0`。不 force push，不改写历史。
- 旧版本已经获得的许可不能撤销。保留旧许可文本是记录历史授权，不代表当前版本继续按旧许可发布。

## NOTICE 写法

`NOTICE` 至少写明：版权年份、版权人、适用版本、适用范围、第三方内容及其原有许可。模板见 [NOTICE.template](NOTICE.template)。

## 自定义 SPDX 标识

在需要 SPDX 风格字段的清单中，可使用 `LicenseRef-YKPL-1.0`。这不是 SPDX 官方列表中的许可证，也不代表 SPDX 认可；根目录的 `LICENSE` 才是正式许可文本。

## 近期迁移清单

以下 13 个是已确认的公开原创仓库候选；最终状态以迁移后的审计记录为准。

| 仓库 | 原许可 | 计划 | 状态 | 提交 |
| --- | --- | --- | --- | --- |
| `AgentsFlow` | 无 | 整体采用 | 待处理 | - |
| `ourgoldbachproofs-wiki` | 无 | 整体采用 | 待处理 | - |
| `better-deepseek-harness-vanilla` | 无 | 整体采用 | 待处理 | - |
| `Shrinkly` | 无 | 整体采用 | 待处理 | - |
| `chat-recommendation` | 无 | 整体采用 | 待处理 | - |
| `dsh-env-switch` | 无 | 整体采用 | 待处理 | - |
| `dsh-ptc-python-win` | MIT | 整体采用，保留 MIT 历史 | 待处理 | - |
| `acfun-download` | MIT | 整体采用，保留 MIT 历史 | 待处理 | - |
| `dsh-ptc-python` | MIT | 整体采用，保留 MIT 历史 | 待处理 | - |
| `dsh-wsl-preset` | MIT | 整体采用，保留 MIT 历史 | 待处理 | - |
| `blur-mark` | MIT | 整体采用，保留 MIT 历史 | 待处理 | - |
| `dsh-deepseek-stack` | MIT + 上游 NOTICE | 自有部分采用；上游内容保留原许可 | 待处理 | - |
| `goldbach-sources` | CC BY 4.0 数据/文档 + MIT 脚本 | 混合处理；保留 CC BY 和 MIT 历史 | 待处理 | - |

## 不迁移的仓库

- `yuhua-writer`：存在其他署名贡献者 dsh-agent，且含 OFL 字体许可。
- `better-deepseekharness`：存在其他署名贡献者 2Y34。
- `modlens`：主要作者为 liustack，yukitakasama 仅有 1 次提交。
- 所有 fork：上游许可和著作权不属于 yukitakasama。
- 两个小说仓库：`the-weeping-swan-ferry-of-the-rest-of-our-lives`、`the-hungry-lamb-the-long-and-winding-road`。
- 私有仓库：不属于本次公开仓库范围。

## 迁移后更新

待迁移完成后，本表会填入采用类型、状态和每个仓库的提交 SHA。