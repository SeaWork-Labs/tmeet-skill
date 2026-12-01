# tmeet auth — 安装与认证

## 安装前检查

使用当前 Agent 和操作系统提供的原生命令检测能力确认 `tmeet` 是否在 PATH 中。不要硬编码 `which`、`where` 或 `Get-Command` 为唯一方式。

若不存在：

1. 检查 Node.js 16+ 与 npm 是否可用。
2. 告知用户将执行全局安装及其影响。
3. 获得同意后执行：

```bash
npm install -g @tencentcloud/tmeet
```

4. 重新检测 `tmeet` 并执行 `tmeet -V`。

不要自动安装 `latest`，不要在用户不知情时修改全局 npm 环境。

## status — 查看登录状态

```bash
tmeet auth status
```

无需登录即可执行。用它判断：

- 是否已登录；
- AccessToken 是否有效或过期；
- RefreshToken 是否仍可用；
- 是否需要重新授权。

只向用户总结登录状态和有效期，不复述 Token 值、凭证文件或其他认证秘密。

## login — OAuth 登录

优先执行：

```bash
tmeet auth login --no-browser
```

该命令会输出授权 URL 并等待 OAuth 完成，最长可能等待约 5 分钟。

### 运行方式

- 交互式终端：可前台执行，让 CLI 自动打开浏览器或输出 URL。
- 非交互式 Agent：使用运行环境原生的后台进程、流式输出或可恢复命令机制，确保能及时捕获授权 URL，并能在之后读取完成状态。
- 不把 Bash 的 `2>&1 &`、PowerShell 的 `Start-Process` 或其他平台语法写成跨平台强制命令。
- 运行环境无法维持等待进程时，直接让用户在自己的终端执行 `tmeet auth login --no-browser`，不要伪造登录成功。

### 交互流程

1. 从命令输出提取完整授权 URL。
2. 将 URL 展示给用户，提示其在浏览器中完成授权；不要访问、缩短或改写 URL。
3. 等待用户授权和 CLI 结果；不要无限等待。
4. 执行 `tmeet auth status` 验证最终状态。
5. 只有状态验证成功后才继续业务命令。

若返回 `user has been initialized`，说明已经登录，直接检查状态。需要切换账号时，先展示当前登录将被清除的影响，获得确认后 logout，再 login。

## logout — 登出

```bash
tmeet auth logout
```

该命令会清除本地认证凭证，属于高风险操作。执行前说明后续业务命令将无法使用，并获得明确二次确认。

## 登录前置例外

- `tmeet auth login`：无需已有登录。
- `tmeet auth status`：无需登录。
- `tmeet tshoot log`：仅导出本地日志时无需登录。
- `tmeet tshoot log --upload`：需要登录，并且上传前必须二次确认。
- `tmeet tshoot feedback`：需要登录，并且上报前必须二次确认。

## 常见问题

| 现象 | 处理 |
|---|---|
| `user config is empty` | 执行登录流程 |
| `Not logged in` | 执行登录流程 |
| `user has been initialized` | 已登录；检查状态，不重复登录 |
| AccessToken 过期、RefreshToken 有效 | 允许 CLI 刷新；失败时重新登录 |
| RefreshToken 也过期 | 重新进行 OAuth 授权 |
| 未自动打开浏览器 | 使用 `--no-browser` 获取 URL，手动打开 |
| 5 分钟内未完成授权 | 结束旧登录进程，重新发起登录 |
| 多账号数据不一致 | 确认当前账号；经确认后 logout 再切换账号 |

