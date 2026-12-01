# tmeet meeting — 会议管理

> 前置条件：已登录。时间使用含时区的 ISO 8601。所有写操作遵守 `SKILL.md` 的风险确认规则。

## 目录

- [create](#create--创建会议)
- [get](#get--获取会议详情)
- [list](#list--查询待开始或进行中的会议)
- [list-ended](#list-ended--查询已结束会议)
- [update](#update--更新会议)
- [cancel](#cancel--取消会议)
- [invitees-list](#invitees-list--查询受邀成员)
- [invitees-add](#invitees-add--添加受邀成员)
- [invitees-remove](#invitees-remove--移除受邀成员)
- [invitees-replace](#invitees-replace--替换受邀成员)
- [结果表达](#结果表达)

## create — 创建会议

```bash
tmeet meeting create \
  --subject "项目周会" \
  --start "2026-04-10T14:00:00+08:00" \
  --end "2026-04-10T15:00:00+08:00"
```

### 参数

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--subject <text>` | 是 | — | 会议主题 |
| `--start <time>` | 是 | — | 开始时间，含时区 |
| `--end <time>` | 是 | — | 结束时间，含时区 |
| `--password <pwd>` | 否 | — | 4–6 位数字密码 |
| `--timezone <tz>` | 否 | — | 时区，如 `Asia/Shanghai` |
| `--meeting-type <n>` | 否 | `0` | `0` 普通；`1` 周期 |
| `--join-type <n>` | 否 | `0` | `1` 所有成员；`2` 仅受邀；`3` 仅企业内部 |
| `--waiting-room` | 否 | `false` | 开启等候室 |
| `--recurring-type <n>` | 周期时 | `0` | `0` 每天；`1` 工作日；`2` 每周；`3` 每两周；`4` 每月 |
| `--until-type <n>` | 周期时 | `0` | `0` 按日期；`1` 按次数 |
| `--until-count <n>` | 按次数时 | `7` | 每天/工作日/每周最大 500；每两周/每月最大 50 |
| `--until-date <time>` | 按日期时 | — | 周期结束日期，含时区 |
| `--invitees <ids>` | 否 | — | `open_id` 列表，逗号分隔或重复传参，最多 100 个 |
| `--water-mark-type <n>` | 否 | `2` | 文字水印：`0` 单排；`1` 双排；`2` 关闭 |
| `--audio-watermark` | 否 | `false` | 音频水印；显式关闭使用 `--audio-watermark=false` |
| `--auto-record-type <type>` | 否 | `none` | `none`、`local`、`cloud` |
| `--auto-asr` | 否 | `false` | 自动文字转写；显式关闭使用 `--auto-asr=false` |

企业策略可能覆盖水印、录制和自动转写设置。不要承诺传入参数一定覆盖企业强制配置。

### 周期会议示例

```bash
tmeet meeting create \
  --subject "每周站会" \
  --start "2026-04-10T09:30:00+08:00" \
  --end "2026-04-10T10:00:00+08:00" \
  --meeting-type 1 \
  --recurring-type 2 \
  --until-type 1 \
  --until-count 10
```

创建前展示主题、绝对时间、时区、周期规则、入会限制、录制设置和成员姓名，获得确认后执行。

## get — 获取会议详情

```bash
tmeet meeting get --meeting-id "100000000" --compact
tmeet meeting get --meeting-code "123456789" --compact
```

| 参数 | 必填 | 说明 |
|---|:---:|---|
| `--meeting-id <id>` | 二选一 | 内部会议 ID，优先级更高 |
| `--meeting-code <code>` | 二选一 | 面向用户的会议号 |

两者同时出现时优先使用 `meeting_id`；面向用户输出时默认显示 `meeting_code`。

## list — 查询待开始或进行中的会议

```bash
tmeet meeting list --compact
tmeet meeting list \
  --start "2026-04-01T00:00:00+08:00" \
  --end "2026-04-30T23:59:59+08:00" \
  --page-size 20 --compact
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--start <time>` | 否 | — | 起始时间，含时区 |
| `--end <time>` | 否 | — | 结束时间，含时区 |
| `--show-all-sub <n>` | 否 | `0` | `1` 展示全部子会议 |
| `--page-token <token>` | 否 | — | 下一页游标 |
| `--page-size <n>` | 否 | `20` | 最大 20 |

## list-ended — 查询已结束会议

```bash
tmeet meeting list-ended \
  --start "2026-04-01T00:00:00+08:00" \
  --end "2026-04-30T23:59:59+08:00" \
  --page-size 30 --compact
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--start <time>` | 否 | — | 起始时间，含时区 |
| `--end <time>` | 否 | — | 结束时间，含时区 |
| `--page-token <token>` | 否 | — | 下一页游标 |
| `--page-size <n>` | 否 | `30` | 最大 30 |

不要主动使用已弃用的 `--page`。

## update — 更新会议

只传需要修改的字段；先读取当前详情并展示差异。

```bash
tmeet meeting update \
  --meeting-id "100000000" \
  --subject "新主题" \
  --start "2026-04-10T15:00:00+08:00" \
  --end "2026-04-10T16:00:00+08:00"
```

### 参数

除 `--meeting-id` 外，可使用 create 中相应的设置参数；另有：

| 参数 | 必填 | 说明 |
|---|:---:|---|
| `--meeting-id <id>` | 是 | 目标会议 ID |
| `--sub-meeting-id <id>` | 否 | 周期会议中的单场；仅修改该场时间 |
| `--invitees <ids>` | 与 type 配套 | 待变更的 `open_id` 列表 |
| `--invitees-type <type>` | 与 invitees 配套 | `add`、`remove`、`replace` |

### 周期会议保护

- 修改整个周期会议时显式传 `--meeting-type 1`，避免周期规则丢失。
- 修改单个子会议时传 `--sub-meeting-id`，不得同时传 `--recurring-type`、`--until-type`、`--until-count` 或 `--until-date`。
- 先确认用户要修改单场还是整个系列。

### 受邀人变更

优先使用专用的 `invitees-add/remove/replace` 命令。若使用 update 的 `--invitees-type`，应用相同的成员解析、确认和结果验证规则。

## cancel — 取消会议

```bash
# 普通会议
tmeet meeting cancel --meeting-id "100000000"

# 周期会议中的单场
tmeet meeting cancel \
  --meeting-id "100000000" \
  --sub-meeting-id "200000001"

# 整个周期系列
tmeet meeting cancel \
  --meeting-id "100000000" \
  --meeting-type 1
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--meeting-id <id>` | 是 | — | 会议 ID |
| `--sub-meeting-id <id>` | 否 | — | 取消周期会议中的单场 |
| `--meeting-type <n>` | 否 | `0` | 取消整个周期系列时传 `1` |

取消不可恢复。展示主题、会议号、时间、单场/系列范围，获得二次确认后执行。

## invitees-list — 查询受邀成员

```bash
tmeet meeting invitees-list \
  --meeting-id "100000000" \
  --page-size 30 --compact
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--meeting-id <id>` | 是 | — | 会议 ID |
| `--page-token <token>` | 否 | — | 下一页游标 |
| `--page-size <n>` | 否 | `30` | 最大 30 |

不要主动使用已弃用的 `--pos`。

## invitees-add — 添加受邀成员

```bash
tmeet meeting invitees-add \
  --meeting-id "100000000" \
  --invitees "open_id1,open_id2"
```

`--meeting-id` 和 `--invitees` 必填；最多 100 个。用通讯录解析成员，展示会议和新增成员姓名，确认后执行。

## invitees-remove — 移除受邀成员

```bash
tmeet meeting invitees-remove \
  --meeting-id "100000000" \
  --invitees "open_id1,open_id2"
```

先查询当前受邀名单并核对目标。无法可靠得到姓名时显示“姓名不可用”，不要打印内部 ID，也不要声称 `contact search` 可按 ID 反查。

## invitees-replace — 替换受邀成员

```bash
tmeet meeting invitees-replace \
  --meeting-id "100000000" \
  --invitees "open_id1,open_id2,open_id3"
```

替换会移除未包含在新列表中的成员。先读取当前完整名单，展示新增/保留/移除和最终名单，获得二次确认后执行。

## 结果表达

- 创建：主题、时间、时区、会议号、入会链接、受邀人摘要。
- 更新：会议号、变更前后差异和最终状态。
- 取消：会议号和已取消的单场/系列范围。
- 成员操作：实际新增/移除/替换结果；用户要求完整名单时才拉取全部分页。
- 默认不展示 `meeting_id`、`open_id` 或密码明文。

## 常见错误

| 现象 | 处理 |
|---|---|
| `--subject is required` | 请求主题 |
| `--start/--end format error` | 转换为含时区的 ISO 8601 |
| `--meeting-id is required` | 先定位会议，不猜测 ID |
| 无权更新或取消 | 说明只有有权限的主持人/账号可操作，不尝试越权 |
| 周期参数冲突 | 重新确认单场还是系列，并只传兼容参数 |

