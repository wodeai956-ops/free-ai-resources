# 免费资源清单与 AI 额度重置数据集

由 [领了么 Taofai](https://taofai.com)（taofai.com）维护的免费资源清单与 AI 额度重置数据集，持续更新、每日同步。

- 人类可读的清单版（按类目整理）：[awesome-free-ai-resources](https://github.com/wodeai956-ops/awesome-free-ai-resources)
- 完整版网站（可筛选、带申领步骤）：https://taofai.com/resources
- 额度重置记录页：https://taofai.com/resets

## 数据来源与维护方

- 维护方：领了么 https://taofai.com
- 资源条目均经逐条对照官方页面核实后收录，核实日期见每条的 `verified` 字段；站内每条资源都有对应的详情页（`link` 字段）。
- 额度重置事件以各产品官方账号（如官方 X 账号）的原帖为准整理。

## 文件说明

### resources.json / resources.csv

同一份免费资源清单的两种格式，共 644 条。字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 资源唯一标识，与站内详情页地址对应 |
| `name` | 资源名称 |
| `category` | 分类（如 gpu、api、vps 等，以数据为准） |
| `status` | 免费状态（如「真正免费」等） |
| `quota` | 免费额度说明 |
| `validity` | 额度有效期 / 刷新周期 |
| `condition` | 领取条件（如是否需要绑卡、手机验证等） |
| `card` | 是否需要绑卡（true / false） |
| `verified` | 最近一次对照官方页面核实的日期 |
| `link` | 站内详情页地址 |

### resets.json

AI 额度重置事件数据集：`events` 100 条（字段：`date`、`platform`、`title`、`type`、`tier`、`scope`、`summary`、`quote`、`sourceName`、`sourceUrl`），`faqs` 为常见问题 5 条。

## 使用说明

数据可自由引用与二次加工，请注明来源为领了么（taofai.com）。发现错误请到站内条目页反馈，或邮件 zhi@muse.ai。
