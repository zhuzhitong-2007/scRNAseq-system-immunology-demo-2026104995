# GitHub 协作与进阶使用记录

本文记录 `scRNAseq-system-immunology-demo-2026104995` 项目使用的 Git / GitHub 工作流程，便于课题组同学复核、协作和复现。

## 1. 分支设计

| 分支 | 用途 | 是否合并到 main |
| --- | --- | --- |
| `main` | 稳定版本，保留课程教程中的参考分析参数 | — |
| `docs/github-workflow` | 短期文档分支，用于补充协作流程并通过 Pull Request 审查 | 是，合并后删除该分支 |
| `revision_1` | 返修试验分支，尝试更严格的线粒体过滤阈值 | 否，待评估后再决定 |

## 2. 本次上机完成的协作流程

1. 按课程教程建立本地项目结构，配置提交者姓名和邮箱。
2. 用 `.gitignore` 排除原始测序数据、大型对象、临时文件和压缩包，仅提交代码及文档。
3. 创建公开仓库 `zhuzhitong-2007/scRNAseq-system-immunology-demo-2026104995`。
4. 把稳定的首次提交推送到 `main`。
5. 创建 Issue，记录需要补充的协作流程文档。
6. 从 `main` 新建 `docs/github-workflow` 分支，在分支中新增本文件并更新 README。
7. 推送分支并创建 Pull Request，在 PR 描述中使用 `Closes #1` 关联 Issue。
8. 审查通过后合并 PR，再删除已合并的短期文档分支。
9. 从更新后的 `main` 新建 `revision_1` 分支，将线粒体比例阈值从 `percent.mt < 15` 调整为 `percent.mt < 10`，并同步修改脚本注释和参数记录。该分支独立保存，不覆盖稳定版本。

## 3. 日常修改流程

开始工作前，先确认当前分支并与远程同步：

```bash
git status
git switch main
git pull
```

为新功能、文档或参数试验建立独立分支：

```bash
git switch -c revision_1
```

修改后先检查差异，再暂存和提交：

```bash
git status
git diff
git add scripts/02_qc_cluster_marker.R docs/analysis_notes.md
git commit -m "Update mitochondrial filtering threshold for revision 1"
```

首次推送新分支：

```bash
git push -u origin revision_1
```

之后的提交只需执行 `git push`。如果试验结果不理想，可以保留分支用于追溯，不合并到 `main`；确认需要采纳时，再通过 Pull Request 审查和合并。

## 4. 提交信息规范

- 一次提交只描述一个逻辑修改。
- 使用明确的祈使句，例如 `Add ...`、`Update ...`、`Fix ...`，避免 `update`、`final`、`111` 等含义不清的信息。
- 提交前用 `git diff --cached` 检查暂存区，确保没有误加大文件或隐私信息。

## 5. 数据安全边界

- GitHub 只保存 R 脚本、README、分析说明和必要的轻量级记录。
- `data/raw/`、`results/objects/`、`*.rds`、`*.gz` 等由 `.gitignore` 排除，不进入版本历史。
- 运行脚本前应在本地准备 `data/raw/filtered_feature_bc_matrix/`；运行后的大型输出留在本地或实验室服务器。
- 如后续涉及临床或人源敏感信息，应先脱敏，并重新评估仓库的可见性。

## 6. 本次演示的范围

仓库中的 R 脚本用于展示规范的分析流程和版本管理方式。由于没有随仓库提供原始 10X 数据，也没有在本次上机中运行 Seurat 分析，因此仓库不包含虚假的图表、结果表或 `.rds` 对象。真实分析时应根据物种、组织、测序深度和生物学问题调整质控参数。
