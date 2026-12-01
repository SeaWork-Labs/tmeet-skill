# tmeet contact — 会议成员解析

> 前置条件：已完成登录。通讯录用于把用户指定的人解析为会议邀请或呼叫所需的 `open_id`，不得用于会中踢人或无关的人员信息采集。

## 身份边界

| 场景 | 是否允许使用通讯录 |
|---|---|
| 创建会议时邀请成员 | 允许 |
| 添加或替换受邀者 | 允许 |
| 呼叫会外成员入会 | 允许 |
| 从受邀名单移除已知成员 | 仅可复用当前任务已有映射；优先以受邀名单为准 |
| 踢出会中成员 | 禁止；必须使用 `report participants` |
| 与会议任务无关的组织信息搜集 | 禁止 |

不要声称这些命令支持按 `open_id` 反查姓名。

## search — 按用户名搜索

```bash
tmeet contact search --username "张三"

tmeet contact search \
  --username "张三" \
  --job-title "工程师" \
  --department-name "研发部"
```

| 参数 | 必填 | 说明 |
|---|:---:|---|
| `--username <name>` | 是 | 用户名 |
| `--job-title <title>` | 否 | 职位过滤 |
| `--department-name <dept>` | 否 | 部门过滤 |

### 处理结果

- 0 条：说明没有找到，不改用相似姓名。
- 唯一命中：命令可能只返回 `openId`；在当前任务中保留“用户输入姓名 → open_id”的映射，用于后续邀请或呼叫。
- 多条：展示姓名、部门、职位等最小消歧字段，请用户选择；不得按匹配度或职位自行决定。
- 不向用户展示工号、手机号、邮箱、内部 ID 等与消歧无关的字段。

## lookup-by-phone — 按手机号精确查找

```bash
tmeet contact lookup-by-phone --phones "13800138000"
tmeet contact lookup-by-phone --phones "13800138000,13900139000" --compact
```

| 参数 | 必填 | 说明 |
|---|:---:|---|
| `--phones <numbers>` | 是 | 英文逗号分隔的手机号，最多 50 个 |

- 校验格式后再执行。
- 手机号属于敏感信息；命令执行后不在回复中重复完整号码，必要时使用掩码。
- 精确查询仍可能存在未匹配项；逐项说明成功和失败，不把返回顺序当作唯一关联依据。

## lookup-by-email — 按邮箱精确查找

```bash
tmeet contact lookup-by-email --emails "zhangsan@example.com"
tmeet contact lookup-by-email --emails "zhangsan@example.com,lisi@example.com" --compact
```

| 参数 | 必填 | 说明 |
|---|:---:|---|
| `--emails <addresses>` | 是 | 英文逗号分隔的邮箱，最多 50 个 |

- 校验格式后再执行。
- 邮箱属于敏感信息；默认不在后续结果中完整复述。
- 批量结果逐项关联，明确未匹配项。

## 下游使用

1. 保存本次任务中已确认的“姓名或用户输入 → open_id”映射。
2. 写操作确认预览只展示姓名，不展示 `open_id`。
3. 多成员时保持用户确认的名单和对应 ID 一致。
4. 操作对象或名单变化后重新确认。
5. 任务结束后不要把通讯录结果写入日志、反馈或持久化文档。

## 常见错误

| 错误 | 处理 |
|---|---|
| `--username is required` | 请求用户提供姓名 |
| `--phones is required` | 请求用户提供手机号 |
| `--emails is required` | 请求用户提供邮箱 |
| `invalid phone format` | 请用户检查号码，不自行补位 |
| `invalid email format` | 请用户检查邮箱，不自行修正域名 |
| `user config is empty` | 完成登录 |

