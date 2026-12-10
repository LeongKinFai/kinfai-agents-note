# Git 管理模板

| 项 | 值 |
|---|---|
| 生产分支 | `{{master 或 main}}` |
| 工单前缀 | `{{如 AW}}` |
| 审批人数 | `{{1}}` |
| CI 必过检查 | `{{编译 / 测试 / lint}}` |

## 1. 分支

| 分支 | 从哪拉 | 合并到 | 说明 |
|---|---|---|---|
| `master` | — | — | 生产版本，禁止直接提交，每次合入打 tag |
| `develop` | `master` | `master` | 日常集成 |
| `feature/*` | `develop` | `develop` | 新功能 |
| `bugfix/*` | `develop` | `develop` | 非紧急修复 |
| `hotfix/*` | `master` | `master` 和 `develop` | 线上紧急修复 |
| `chore/*` | `develop` | `develop` | 构建、依赖、工具 |

- 不设 `release` 分支，用 tag 标记发布。
- 只能逐级合并：短期分支 → `develop` → `master`。
- 短期分支合并后删除。

## 2. 命名

`<类型>/<工单号>-<描述>`，全小写，`-` 连接；`hotfix` 用 `hotfix/v<版本>-<描述>`。

## 3. 提交

`<type>(<scope>): <subject>`，type 取 `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`chore`、`revert`。

- subject 用祈使句，不加句号，不超过 50 字符。
- 一个提交只做一类改动，提交前自测通过。
- 改动需要说明原因或方案时写正文，按下列模板，无内容的项删去：

```
<type>(<scope>): <subject>

问题原因：<为什么要改>

解决方案：
- <改动点>

影响范围：<涉及的模块、类或方法>
测试情况：<已执行的测试及结果>
```

## 4. 合并

- 进入 `develop`、`master` 必须走 PR，不直接 push。
- 合并条件：CI 必过检查通过，且至少 `{{1}}` 人审批。
- `master`、`develop` 开启分支保护：禁止直接 push、强制推送和删除。
- PR 描述按下列模板，不适用的项删去：

```markdown
## 变更描述
<改了什么、为什么>

## 关联工单
- <工单编号>

## 改动内容
- [ ] <改动点>

## 测试情况
- [ ] <已执行的测试及结果>

## Checklist
- [ ] <项目要求的检查项>
- [ ] 没有提交敏感信息
```

## 5. 版本

SemVer：`v<主>.<次>.<修订>`（不兼容变更 / 新功能 / 修复），在 `master` 上打带注释的 tag。
