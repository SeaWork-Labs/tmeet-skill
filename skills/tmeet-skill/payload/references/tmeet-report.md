# tmeet report — 参会报告

> 前置条件：已登录。报告可能包含姓名、入会/离会时间和内部成员 ID，默认只展示任务所需字段。

## participants — 查询实际参会人

```bash
tmeet report participants \
  --meeting-id "100000000" \
  --page-size 100 --compact

tmeet report participants \
  --meeting-id "100000000" \
  --sub-meeting-id "200000001" \
  --start "2026-04-10T14:00:00+08:00" \
  --end "2026-04-10T15:00:00+08:00" \
  --compact
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--meeting-id <id>` | 是 | — | 会议 ID |
| `--sub-meeting-id <id>` | 否 | — | 周期会议的单场 ID |
| `--start <time>` | 否 | — | 起始时间，含时区 |
| `--end <time>` | 否 | — | 结束时间，含时区 |
| `--page-token <token>` | 否 | — | 下一页游标 |
| `--page-size <n>` | 否 | `100` | 最大 100 |

不要主动使用已弃用的 `--pos/--size`。

### 使用规则

- 用户要求全部参会人时持续翻页，直到 token 为空或缺失；token 重复时停止并报告异常。
- 用户只查某人时按需翻页，找到唯一目标后可停止。
- 多名同名参会人时展示参会类型、入会时间等必要字段，请用户选择。
- `control kick` 的普通/SIP/PSTN 成员 ID 必须来自本命令，并根据报告中的身份类型选择正确参数。
- 只有用户明确要求时才计算出席时长、缺席对比、排序或聚合。

## waiting-room-log — 查询等候室记录

```bash
tmeet report waiting-room-log \
  --meeting-id "100000000" \
  --page-size 100 --compact
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--meeting-id <id>` | 是 | — | 会议 ID |
| `--page-token <token>` | 否 | — | 下一页游标 |
| `--page-size <n>` | 否 | `100` | 最大 100 |

不要主动使用已弃用的 `--page`。区分“当前仍在等候室”和“历史等候室记录”，不要仅凭曾出现过就断言当前状态。

## 隐私与输出

- 默认显示姓名、必要的参会时间和用户询问的状态。
- 默认不显示 `open_id`、`ms_open_id`、手机号、邮箱、设备标识和网络信息。
- 踢人确认预览显示姓名与参会类型，内部 ID 只传给命令。
- 报告内容不得写入问题反馈；确需排障时先脱敏。

## 常见错误

| 现象 | 处理 |
|---|---|
| `--meeting-id is required` | 先定位会议 |
| 时间格式错误 | 转换为含时区的 ISO 8601 |
| 周期会议结果混杂 | 指定 `sub_meeting_id` 或先让用户选择单场 |
| 下一页 token 重复 | 停止循环，报告已获取范围和 `trace_id` |

