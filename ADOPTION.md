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

## 迁移结果（2026-12-22）

13 个公开原创候选中有 9 个整体采用、3 个混合采用、1 个保留原状。所有改动均已推送到对应远端的默认分支；下表 SHA 为采用提交。

| 仓库 | 原许可 | 采用结果 | 提交 |
| --- | --- | --- | --- |
| `AgentsFlow` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `813368a` |
| `Shrinkly` | package.json 声明 MIT，无 LICENSE 文件 | 整体采用；补存 MIT 历史为 `LICENSE-MIT` | `acc1b65` |
| `acfun-download` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `042e811` |
| `blur-mark` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `8642bb5` |
| `chat-recommendation` | package.json 标注 UNLICENSED | 整体采用；此前版本未授予开源许可 | `ba02c42` |
| `dsh-env-switch` | 无 | 整体采用 | `7b5339b` |
| `dsh-ptc-python-win` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `1a43964` |
| `dsh-ptc-python` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `1ea998c` |
| `dsh-wsl-preset` | MIT | 整体采用；旧 MIT 保留为 `LICENSE-MIT` | `7d4ab8a` |
| `better-deepseek-harness-vanilla` | 无根许可；含第三方 skills/vendor | 混合采用：自有配置、文档、构建脚本、覆盖层采用 YKPL；第三方内容保留原许可 | `57e1c15` |
| `dsh-deepseek-stack` | MIT + 上游 skills MIT | 混合采用：自有适配器/文档采用 YKPL；`skills/` 保留上游 MIT | `e033798` |
| `goldbach-sources` | CC BY 4.0 数据/文档 + MIT 脚本 | 混合采用：当前 `scripts/` 采用 YKPL；数据/文档保留 CC BY 4.0；旧脚本保留 MIT | `40683af` |
| `ourgoldbachproofs-wiki` | CC BY 4.0 内容 + MIT 代码 + 第三方内容 | 暂不整体采用：现有 CC BY 内容、生成产物和第三方材料无法在不损害既有授权的情况下整体替换；仓库未改动 | `f5e4dbb`（未改动） |

## 不迁移的仓库

- `yuhua-writer`：存在其他署名贡献者 dsh-agent，且含 OFL 字体许可。
- `better-deepseekharness`：存在其他署名贡献者 2Y34。
- `modlens`：主要作者为 liustack，yukitakasama 仅有 1 次提交。
- 所有 fork：上游许可和著作权不属于 yukitakasama。
- 两个小说仓库：`the-weeping-swan-ferry-of-the-rest-of-our-lives`、`the-hungry-lamb-the-long-and-winding-road`。
- 私有仓库：不属于本次公开仓库范围。

## 结果说明

- `ourgoldbachproofs-wiki` 的 wiki 内容与文档此前已按 CC BY 4.0 发布，代码按 MIT 发布，并包含第三方截图与项目方材料；整体改为 YKPL 会与既有授权和第三方权利冲突。若要只迁移其中由 yukitakasama 单独享有的代码部分，应另做范围审计和单独的采用提交。
- `better-deepseek-harness-vanilla` 的 `home/skills/` 与 `vendor/` 是第三方内容；YKPL 只覆盖自有配置、文档、构建脚本和覆盖层。
- `dsh-deepseek-stack` 的 `skills/` 来自 aicodeking/deepseek-stack，按 MIT 保留；上游许可全文见 `LICENSES/deepseek-stack-MIT.txt`。
- `goldbach-sources` 的数据与文档继续按 CC BY 4.0 发布；只有当前 `scripts/` 采用 YKPL，旧脚本继续按 MIT。
- 已发布旧版本的原有许可不可撤销；仓库中的旧许可文本用于保留历史授权记录。
