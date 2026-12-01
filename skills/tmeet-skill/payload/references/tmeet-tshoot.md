# tmeet tshoot — 日志与反馈

## log — 导出本地日志

不带 `--upload` 时只读取并打包本地日志，无需登录。

```bash
# 导出全部本地日志
tmeet tshoot log

# 按时间范围导出
tmeet tshoot log \
  --start "2026-04-10T00:00:00+08:00" \
  --end "2026-04-10T23:59:59+08:00"
```

| 参数 | 必填 | 默认值 | 说明 |
|---|:---:|---|---|
| `--start <time>` | 与 end 同时 | — | 开始时间，含时区 |
| `--end <time>` | 与 start 同时 | — | 结束时间，含时区 |
| `--upload` | 否 | `false` | 将日志上传到服务器，需要登录和二次确认 |

日志通常来自 `~/.tmeet/logs/`，打包文件输出到用户主目录。向用户返回实际输出路径；指定范围无日志时说明 `choose time range has no log`，不要扩大范围后自动重导。

### 上传规则

`tmeet tshoot log --upload` 会把日志发送到服务器，和本地导出是两种不同授权：

1. 先说明上传的日志范围和隐私风险。
2. 获得明确二次确认。
3. 确认已登录后执行。
4. 同意本地导出不代表同意上传。
5. 不为排障方便而自动追加 `--upload`。

## feedback — 上报问题

先按 [tmeet-errors.md](tmeet-errors.md) 完成正常排障；仍无法解决并且反馈对平台有价值时，展示脱敏预览并征得二次确认。

```bash
tmeet tshoot feedback \
  --category "tool_error" \
  --intent "获取某录制文件的下载地址" \
  --tool-name "record address" \
  --error-code "200003" \
  --actions-tried "检查登录状态并重试一次只读查询" \
  --result "接口仍返回权限不足"
```

### 参数

| 参数 | 必填 | 限制 | 说明 |
|---|:---:|---|---|
| `--category <type>` | 是 | 枚举 | 反馈分类 |
| `--intent <text>` | 是 | ≤ 200 字符 | 用户原始意图的脱敏摘要 |
| `--actions-tried <text>` | 否 | ≤ 500 字符 | 已尝试的安全动作 |
| `--result <text>` | 否 | ≤ 500 字符 | 错误或阻塞点 |
| `--tool-name <name>` | 否 | — | 相关子命令，如 `record address` |
| `--error-code <code>` | 否 | — | 实际错误码 |

### 分类

| 值 | 使用条件 |
|---|---|
| `tool_not_found` | CLI 和帮助中没有匹配命令 |
| `tool_error` | 合法调用完成安全恢复后仍失败 |
| `tool_inadequate` | 命令存在但能力或参数不足 |
| `unexpected_result` | 调用成功但结果与可验证事实明显不一致 |
| `suggestion` | 可复用的产品改进建议 |

### 隐私与确认

- 删除或掩码姓名、电话、邮箱、会议号、主题、入会/录制链接、密码、参会人和真实业务 ID。
- `actions-tried` 不复制包含真实业务参数的完整命令；改写为安全摘要。
- 可保留命令名、错误码和 `trace_id`。
- 不编造错误码、已尝试动作或结果。
- 上报前展示 `category`、`intent`、`actions-tried`、`result`、`tool-name`、`error-code` 的最终内容。
- 只有用户明确回复确认后才执行；未确认或拒绝时停止。
- 同一会话中的同一问题只上报一次。

成功后简要告知用户并返回 `feedback_id`；不要把反馈成功描述成原始问题已经解决。

