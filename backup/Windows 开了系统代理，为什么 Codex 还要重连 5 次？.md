*2026 年 12 月 24 日 · 人工智能 · 阅读时间约 3 分钟*

在使用 Codex 的过程中，可能会遇到一个非常奇怪的现象。

明明已经开启了系统代理，浏览器可以正常访问 ChatGPT，网络速度也没有问题，但是每次在 Codex 中创建新对话、发送消息时，总是会出现下面的提示。

```text
Reconnecting... 1/5
Reconnecting... 2/5
Reconnecting... 3/5
Reconnecting... 4/5
Reconnecting... 5/5
```

经过漫长的等待，Codex 最终又能够正常回答问题。

更奇怪的是，第一条消息可能需要等待一两分钟，而后续的消息却只需要几秒钟。

那么，为什么会出现这种情况？为什么偏偏是重连 5 次？又该如何解决？

## 一、为什么恰好重连 5 次？

通过查看 OpenAI 在 GitHub 上公开的 [Codex 源代码](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/model-provider-info/src/lib.rs#L75-L81)，可以发现两个与网络重试有关的配置参数。

| 配置参数 | 默认值 | 作用 |
|---|---:|---|
| `request_max_retries` | 4 | HTTP 请求失败后的重试次数 |
| `stream_max_retries` | 5 | 流式连接中断后的重试次数 |

这也就解释了为什么我们经常看到 `Reconnecting... 5/5`。

根据 [Codex 官方配置说明](https://developers.openai.com/codex/config-reference/)，Codex 默认允许流式连接最多重试 5 次。

除此之外，在 Codex 的源代码中，还可以发现一段非常关键的[连接回退逻辑](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/core/src/responses_retry.rs#L177-L231)。

当 WebSocket 连接多次失败，达到重试上限后，Codex 可以尝试切换到 HTTPS 通信方式。部分错误也可能触发提前切换。

这就是为什么有时候重连 5 次以后，Codex 突然又可以正常使用了。

## 二、为什么开启系统代理仍然会出现问题？

要理解这个问题，首先需要了解两种网络通信方式。

### 1. HTTPS

HTTPS 是我们日常上网时非常常见的一种通信方式，例如访问网页、发送请求、获取服务器返回的数据等。

### 2. WebSocket

WebSocket 可以在客户端与服务器之间建立一条持续保持的双向通信连接，适合实时传输数据。

Codex 的部分模型通信和流式输出功能就会使用 WebSocket。

| 对比项目 | HTTPS | WebSocket |
|---|---|---|
| 通信方式 | 请求与响应，也支持流式响应 | 持续双向通信 |
| 常见应用 | 网页访问、API 请求 | 实时通信、流式交互 |
| 连接要求 | HTTPS 请求正常通过 | 支持握手升级及长连接 |
| 常用端口 | 443 | 443 |

问题就在于，**Windows 开启系统代理以后，并不能保证所有应用程序的网络请求都会自动经过该代理。**

根据 [OpenAI 官方文档](https://learn.chatgpt.com/docs/enterprise/managed-configuration#use-the-system-proxy-for-native-client-requests)，Codex 原生运行环境中有一个名为 `respect_system_proxy` 的实验性配置选项，用于读取操作系统的代理设置，该选项默认关闭。

同时，部分登录请求拥有单独的代理回退机制。因此，即使 Codex 可以正常登录账号，也有可能在请求模型时出现连接超时。

在某些网络环境下，就可能出现下面这种情况。

`Gmeek-html<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 602" role="img" aria-label="Codex 发送消息时尝试连接 WebSocket。成功则接收回复，失败则等待重试。重试达到上限后可尝试切换到 HTTPS，连接可用则接收回复，否则请求失败。" style="display:block;width:100%;max-width:478px;height:auto;margin:28px auto;font-family:system-ui,sans-serif"><g fill="none" stroke="var(--muted, #777)" stroke-width="1.5" stroke-linejoin="round"><path d="M156 48V70M156 110V135M262 169H298M156 203V232M156 272V295M50 329H22V90H50M156 363V394M156 434V457M262 491H354V204"/></g><g fill="var(--muted, #777)"><path transform="translate(156,70) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(156,135) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(298,169) rotate(-90)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(156,232) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(156,295) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(50,90) rotate(-90)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(156,394) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(156,457) rotate(0)" d="M-4 -7L0 0L4 -7Z"/><path transform="translate(354,204) rotate(180)" d="M-4 -7L0 0L4 -7Z"/></g><rect x="70" y="8" width="172" height="40" rx="20" fill="var(--soft, #eee)" stroke="var(--rule, #ccc)"/><text x="156" y="33.5" text-anchor="middle" font-size="16" font-weight="500" fill="var(--ink, currentColor)">Codex 发送消息</text><rect x="50" y="70" width="212" height="40" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ccc)"/><text x="156" y="95.5" text-anchor="middle" font-size="16" font-weight="500" fill="var(--ink, currentColor)">尝试建立 WebSocket 连接</text><path d="M156 135L262 169L156 203L50 169Z" fill="var(--page, white)" stroke="var(--muted, #777)" stroke-width="1.3"/><text x="156" y="174" text-anchor="middle" font-size="15.5" font-weight="600" fill="var(--ink, currentColor)">连接成功？</text><rect x="298" y="134" width="112" height="70" rx="12" fill="var(--ink, #222)"/><text x="354" y="164" text-anchor="middle" font-size="16" font-weight="600" fill="var(--page, white)">正常接收</text><text x="354" y="186" text-anchor="middle" font-size="16" font-weight="600" fill="var(--page, white)">模型回复</text><rect x="62" y="232" width="188" height="40" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ccc)"/><text x="156" y="257.5" text-anchor="middle" font-size="16" font-weight="500" fill="var(--ink, currentColor)">等待并重新连接</text><path d="M156 295L262 329L156 363L50 329Z" fill="var(--page, white)" stroke="var(--muted, #777)" stroke-width="1.3"/><text x="156" y="334" text-anchor="middle" font-size="15.5" font-weight="600" fill="var(--ink, currentColor)">达到重试上限？</text><rect x="50" y="394" width="212" height="40" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ccc)"/><text x="156" y="419.5" text-anchor="middle" font-size="16" font-weight="500" fill="var(--ink, currentColor)">尝试切换到 HTTPS</text><path d="M156 457L262 491L156 525L50 491Z" fill="var(--page, white)" stroke="var(--muted, #777)" stroke-width="1.3"/><text x="156" y="496" text-anchor="middle" font-size="15.5" font-weight="600" fill="var(--ink, currentColor)">HTTPS 可用？</text><text x="279" y="160" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">是</text><text x="172" y="222" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">否</text><text x="35" y="320" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">否</text><text x="172" y="383" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">是</text><text x="280" y="482" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">是</text><path d="M156 525V554" fill="none" stroke="var(--muted, #777)" stroke-width="1.5"/><g fill="var(--muted, #777)"><path transform="translate(156,554) rotate(0)" d="M-4 -7L0 0L4 -7Z"/></g><text x="172" y="545" text-anchor="middle" font-size="14" font-weight="500" fill="var(--muted, #777)">否</text><rect x="84" y="554" width="144" height="40" rx="20" fill="var(--soft, #eee)" stroke="var(--rule, #ccc)"/><text x="156" y="579.5" text-anchor="middle" font-size="16" font-weight="500" fill="var(--ink, currentColor)">请求失败</text></svg>`

这也解释了为什么网页可以正常访问，而 Codex 却需要反复重连。

## 三、实际测试结果

在 OpenAI 官方 GitHub 仓库的 [Issue #58627](https://github.com/openai/codex/issues/58627) 中，有用户针对这个问题进行了对照测试。

测试环境为 Windows 11 Pro，使用桌面版内置的 Codex CLI 0.166.0-alpha.5.1，通过 ChatGPT 账号登录。以下数据测量的是已认证的 Responses WebSocket 握手耗时。

| 测试条件 | WebSocket 握手耗时 | 结果 |
|---|---:|---|
| 仅开启 Windows 系统代理（两次对照） | 15.035 秒 / 15.014 秒 | 超时 |
| 临时设置进程级代理环境变量 | 1.653 秒 | HTTP 101 |
| 单次运行时开启系统代理支持 | 1.316 秒 | HTTP 101 |
| 在用户配置文件中开启系统代理支持 | 1.375 秒 | HTTP 101 |

HTTP 101 表示 WebSocket 握手成功。该报告还验证了相关配置下的实际推理请求，并在部分测试中验证了工具调用后的回复。

需要注意，这里测量的**不是模型首次响应时间**。这是特定设备、网络和 CLI 版本下的测试结果，报告没有测试重启后的桌面界面，也不能说明所有重连问题都由同一原因引起。

## 四、如何解决这个问题？

### 方法一：修改 Codex 配置文件（推荐）

这种方法比较简单，不需要修改 Windows 的全局网络设置。

**第一步，打开 Codex 配置目录。**

在键盘上按下 `Win + R`，输入以下内容。

```text
%USERPROFILE%\.codex
```

按下回车，即可进入 Codex 的用户配置目录。

**第二步，找到配置文件。**

找到以下文件，使用记事本或者 VS Code 打开。

```text
config.toml
```

建议修改之前先备份一份。

**第三步，开启系统代理支持。**

在配置文件中加入以下内容。

```toml
[features]
respect_system_proxy = true
```

如果配置文件中已经存在 `[features]`，只需要在原有分组下面添加一行。

```toml
respect_system_proxy = true
```

注意不要重复创建 `[features]` 分组，否则可能导致配置文件解析失败。

**第四步，重新启动 Codex。**

保存配置文件，完全退出 Codex，然后重新打开，创建一个新的对话进行测试。

> 注意，该选项需要在用户级配置文件中启用，项目目录下的配置文件无法开启这一功能。

### 方法二：通过命令行进行对照测试

如果已经安装了支持网络诊断的 Codex CLI，可以在修改配置之前进行测试。

打开 PowerShell，首先执行以下命令。

```powershell
codex doctor --network-only
```

然后临时开启系统代理支持，再次进行检查。

```powershell
codex -c 'features.respect_system_proxy=true' doctor --network-only
```

第二条命令只对本次运行生效，不会永久修改配置文件。

重点观察[网络诊断](https://developers.openai.com/codex/cli/reference/)输出中的 `Responses WebSocket` 检查结果。

| 检查结果 | 含义 |
|---|---|
| `Timeout` | 连接超时 |
| `HTTP 101` | WebSocket 握手成功 |
| `Connection refused` | 连接被拒绝 |

如果第一次测试超时，第二次测试成功，就可以尝试使用方法一永久保存配置。

## 五、修改以后依然重连怎么办？

如果开启系统代理支持以后仍然出现重连，可以继续检查以下几个方面。

### 1. 检查代理软件是否支持 WebSocket

根据 [OpenAI 官方提供的网络要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)，Codex 需要能够正常建立以下连接。

```text
wss://chatgpt.com/
```

使用 TCP 443 端口。

代理软件、防火墙以及网络网关需要允许 WebSocket 握手和后续的长连接通信。

### 2. 检查代理软件的分流规则

确认相关域名是否经过了正确的代理线路，避免出现浏览器流量经过代理，而 Codex 部分请求直接连接的情况。

### 3. 检查长连接超时

如果 Codex 可以正常开始回答，但经常在执行较长任务时中途断开，则需要考虑代理软件或网络网关的空闲超时限制。

### 4. 检查 OpenAI 服务状态

可以通过 OpenAI 官方状态页面查看当前服务是否存在异常。

[https://status.openai.com/](https://status.openai.com/)

## 六、总结

Codex 出现连续 5 次重连的现象，其中一种常见情况是 WebSocket 连接未能正常建立，在多次尝试失败后，客户端又通过 HTTPS 恢复了通信。

对于使用 Windows 系统代理的用户，建议优先尝试以下配置。

```toml
[features]
respect_system_proxy = true
```

与其直接减少重试次数，不如先解决连接失败的原因。

毕竟，我们真正希望达到的效果，是让 Codex 在第一次建立连接时就能够正常工作。

---

**参考资料**

- [OpenAI Codex 官方源代码](https://github.com/openai/codex)
- [Codex 网络重试逻辑](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/core/src/responses_retry.rs#L177-L231)
- [OpenAI 官方系统代理配置说明](https://learn.chatgpt.com/docs/enterprise/managed-configuration#use-the-system-proxy-for-native-client-requests)
- [GitHub Issue #58627](https://github.com/openai/codex/issues/58627)
- [GitHub Issue #29958](https://github.com/openai/codex/issues/29958)