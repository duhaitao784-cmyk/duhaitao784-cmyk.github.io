*2026 年 12 月 24 日 · 人工智能 · 阅读时间约 5 分钟*

随着 AI 编程工具的不断发展，越来越多的人开始使用 Claude Code、Codex 等工具辅助编程、项目开发以及科研工作。

其中，Claude Code 凭借代码理解、文件操作以及自动化执行能力，受到了许多开发者的喜爱。

那么，有没有一种方法，既能够使用 Claude Code 的编程工具，又能够使用 DeepSeek 提供的大语言模型呢？

答案是可以的。

目前，DeepSeek 官方已经提供了兼容 Anthropic API 格式的接口。通过简单的配置，就可以让 Claude Code 调用 DeepSeek 模型。

这篇文章以终端版 Claude Code 为例，介绍 Windows、Linux 和 macOS 三个系统的安装方法。配置阶段只需要编辑一个 `settings.json` 文件，三个系统都可以使用同一份配置。

## 一、Claude Code 和 Claude 有什么区别？

在介绍配置方法之前，我们首先需要区分两个概念。

- **Claude Code** 是 Anthropic 推出的 AI 编程工具。
- **Claude** 是 Anthropic 推出的大语言模型系列。

在日常使用过程中，我们通常将两者结合起来使用。它们分别承担着不同的工作。

| 功能 | Claude Code | 大语言模型 |
|---|:---:|:---:|
| 提供终端交互界面 | ✓ | |
| 读取项目文件 | ✓ | |
| 理解代码逻辑 | | ✓ |
| 分析程序错误 | | ✓ |
| 生成代码 | | ✓ |
| 执行终端命令 | ✓ | |
| 修改本地文件 | ✓ | |
| 制定任务执行方案 | | ✓ |

简单来说，Claude Code 负责提供工具和执行环境，大语言模型负责理解需求、分析问题以及生成解决方案。

因此，只要其他大语言模型提供了兼容的 API 接口，就有机会接入 Claude Code。DeepSeek 就提供了这样的接口。

## 二、接入 DeepSeek 的基本原理

默认情况下，Claude Code 的工作流程可以简单表示为下图。

`Gmeek-html<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 346" role="img" aria-label="用户输入需求，Claude Code 通过 Anthropic API 调用 Claude 模型。模型将分析结果和工具调用请求返回 Claude Code，由它对本地项目执行文件操作和命令。" style="display:block;width:100%;max-width:520px;height:auto;margin:24px auto;font-family:system-ui,sans-serif"><g stroke="var(--muted, #777)" stroke-width="1.5" fill="none" stroke-linejoin="round"><path d="M220 50V77M176 119V142H106V166M264 119V142H334V166M106 208V230M334 208V230M106 272V301H220V119"/></g><g fill="var(--muted, #777)"><path transform="translate(220 77) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(106 166) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(334 166) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(106 230) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(334 230) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(220 119) rotate(180)" d="M-4 -7H4L0 0Z"/></g><rect x="143" y="8" width="154" height="42" rx="21" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="220" y="34.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">用户输入需求</text><rect x="137" y="77" width="166" height="42" rx="10" fill="var(--ink, currentColor)" stroke="var(--ink, currentColor)"/><text x="220" y="103.5" fill="var(--page, #fff)" font-size="16" font-weight="600" text-anchor="middle">Claude Code</text><rect x="9" y="166" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="106" y="192.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">Anthropic API</text><rect x="9" y="230" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="106" y="256.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">Claude 模型</text><rect x="237" y="166" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="334" y="192.5" fill="var(--ink, currentColor)" font-size="15" font-weight="500" text-anchor="middle">读写文件、执行命令</text><rect x="237" y="230" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="334" y="256.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">本地项目</text><text x="162" y="326" fill="var(--muted, #777)" font-size="14" font-weight="500" text-anchor="middle">返回分析结果和工具调用请求</text></svg>`

当我们修改 API 地址、身份验证信息以及模型名称以后，工作流程就会变成下面这样。

`Gmeek-html<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 346" role="img" aria-label="用户输入需求，Claude Code 通过 DeepSeek 兼容接口 调用 DeepSeek 模型。模型将分析结果和工具调用请求返回 Claude Code，由它对本地项目执行文件操作和命令。" style="display:block;width:100%;max-width:520px;height:auto;margin:24px auto;font-family:system-ui,sans-serif"><g stroke="var(--muted, #777)" stroke-width="1.5" fill="none" stroke-linejoin="round"><path d="M220 50V77M176 119V142H106V166M264 119V142H334V166M106 208V230M334 208V230M106 272V301H220V119"/></g><g fill="var(--muted, #777)"><path transform="translate(220 77) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(106 166) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(334 166) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(106 230) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(334 230) rotate(0)" d="M-4 -7H4L0 0Z"/><path transform="translate(220 119) rotate(180)" d="M-4 -7H4L0 0Z"/></g><rect x="143" y="8" width="154" height="42" rx="21" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="220" y="34.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">用户输入需求</text><rect x="137" y="77" width="166" height="42" rx="10" fill="var(--ink, currentColor)" stroke="var(--ink, currentColor)"/><text x="220" y="103.5" fill="var(--page, #fff)" font-size="16" font-weight="600" text-anchor="middle">Claude Code</text><rect x="9" y="166" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="106" y="192.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">DeepSeek 兼容接口</text><rect x="9" y="230" width="194" height="42" rx="10" fill="var(--ink, currentColor)" stroke="var(--ink, currentColor)"/><text x="106" y="256.5" fill="var(--page, #fff)" font-size="16" font-weight="600" text-anchor="middle">DeepSeek 模型</text><rect x="237" y="166" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="334" y="192.5" fill="var(--ink, currentColor)" font-size="15" font-weight="500" text-anchor="middle">读写文件、执行命令</text><rect x="237" y="230" width="194" height="42" rx="10" fill="var(--soft, #eee)" stroke="var(--rule, #ddd)"/><text x="334" y="256.5" fill="var(--ink, currentColor)" font-size="16" font-weight="500" text-anchor="middle">本地项目</text><text x="162" y="326" fill="var(--muted, #777)" font-size="14" font-weight="500" text-anchor="middle">返回分析结果和工具调用请求</text></svg>`

整个过程中，Claude Code 依然负责本地项目的操作，模型推理请求则由 DeepSeek 处理。

DeepSeek 官方提供的 Anthropic 兼容接口地址为

```text
https://api.deepseek.com/anthropic
```

该接口支持流式输出、工具调用以及思考模式等功能，因此不需要额外部署 API 格式转换服务。具体支持范围可以查看 [DeepSeek 的 Anthropic API 兼容性说明](https://api-docs.deepseek.com/zh-cn/guides/anthropic_api/)。

> **注意**
>
> 这是 DeepSeek 提供的兼容方案。[Anthropic 官方文档](https://code.claude.com/docs/en/llm-gateway)说明，Anthropic 不为通过网关调用非 Claude 模型提供官方支持，部分功能可能存在兼容性差异。

## 三、准备工作

开始之前，需要准备以下几样东西。

| 所需项目 | 说明 |
|---|---|
| 电脑 | Windows、Linux 或 macOS |
| 终端 | 用于安装和启动 Claude Code |
| Claude Code | AI 编程客户端 |
| DeepSeek 账号 | 用于申请 API Key |
| DeepSeek API Key | 用于身份验证 |
| DeepSeek API 余额 | 用于支付模型调用费用 |

需要注意的是，DeepSeek 网页端和 API 开放平台采用不同的使用方式。通过 Claude Code 调用 DeepSeek API 会根据实际 Token 用量产生费用。

## 四、下载并安装 Claude Code

目前 Claude Code 已经支持原生安装，无需提前安装 Node.js，也不需要使用 npm 进行安装。

根据自己的操作系统，选择下面对应的[官方安装命令](https://code.claude.com/docs/zh-CN/setup)即可。如果已经安装过 Claude Code，可以直接跳过这一部分。

### 1. Windows

打开 PowerShell，执行以下命令。

```powershell
irm https://claude.ai/install.ps1 | iex
```

如果使用的是 CMD 命令提示符，则执行下面这条命令。它会下载、执行并删除当前目录下的 `install.cmd`，请先确认该目录中没有需要保留的同名文件。

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

建议 Windows 用户额外安装 [Git for Windows](https://git-scm.com/downloads)，以便使用 Git Bash 等相关工具。

### 2. Linux

打开终端，执行以下命令。

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### 3. macOS

打开终端（Terminal），执行以下命令。

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### 4. 检查是否安装成功

等待安装完成以后，重新打开一个终端窗口，执行以下命令。

```bash
claude --version
```

如果能够正常显示 Claude Code 的版本号，说明已经安装成功。

采用官方原生安装方式还有一个好处，Claude Code 支持在后台自动更新，后续不需要频繁手动下载安装新版本。

## 五、申请 DeepSeek API Key

### 1. 登录 DeepSeek 开放平台

打开 [DeepSeek 开放平台](https://platform.deepseek.com/)，使用自己的 DeepSeek 账号登录。

### 2. 创建 API Key

进入 [API Keys 管理页面](https://platform.deepseek.com/api_keys)，创建一个新的 API Key。名称可以根据自己的使用场景填写，例如 `Claude-Code`。

创建完成后，复制并妥善保存生成的 API Key。

一般情况下，密钥的格式类似于下面这样。

```text
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 3. 充值 API 余额

根据自己的实际使用需求进行充值。

建议第一次使用时先进行小额充值，确认能够正常调用以后，再根据自己的使用情况决定后续充值金额。

> **安全提醒**
>
> API Key 相当于调用模型的身份凭证。不要将真实密钥上传到 GitHub 公开仓库，也不要直接发布在博客、聊天截图或者其他公开平台中。

## 六、配置 DeepSeek API

完成 Claude Code 的安装，并且获得 DeepSeek API Key 以后，就可以开始配置了。

Claude Code 支持通过 `settings.json` 文件管理环境变量。我们只需要将相关参数填写到配置文件中，保存后即可长期使用，无需每次启动时重新输入环境变量。

### 1. 找到配置文件

不同操作系统的[用户级配置文件](https://code.claude.com/docs/zh-CN/settings)位置如下。

| 操作系统 | 配置文件路径 |
|---|---|
| Windows | `%USERPROFILE%\.claude\settings.json` |
| Linux | `~/.claude/settings.json` |
| macOS | `~/.claude/settings.json` |

#### Windows 用户

按下键盘上的 `Win + R`，输入以下路径。

```text
%USERPROFILE%\.claude
```

按下回车，即可进入 Claude Code 的用户配置目录。

找到 `settings.json` 文件，使用记事本或者 VS Code 打开。

#### Linux 用户

打开文件管理器，进入个人主目录，按下 `Ctrl + H` 显示隐藏文件，找到 `.claude` 文件夹。

打开其中的 `settings.json` 文件。

#### macOS 用户

打开访达（Finder），按下 `Command + Shift + G`，输入以下路径。

```text
~/.claude
```

找到并打开 `settings.json` 文件。

> 如果不存在 `.claude` 文件夹或者 `settings.json` 文件，可以手动创建。
>
> Windows 用户需要特别注意文件扩展名，避免创建成 `settings.json.txt`。

### 2. 复制配置内容

如果是新建的空文件，直接将以下内容复制进去。如果文件里已经有配置，请先看下一小节的合并示例。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "替换为你的DeepSeek API Key",
    "ANTHROPIC_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432"
  }
}
```

以上配置参数参考了 [DeepSeek 官方提供的 Claude Code 接入文档](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/)，并按照 [Claude Code 配置文件的写法](https://code.claude.com/docs/en/llm-gateway-connect)整理成 JSON。

三个操作系统使用相同的配置内容。

**通常情况下，你只需要修改其中一行。**

```text
"ANTHROPIC_AUTH_TOKEN": "替换为你的DeepSeek API Key",
```

将其替换为自己刚刚申请的 API Key，例如

```text
"ANTHROPIC_AUTH_TOKEN": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
```

注意保留英文双引号和这一行末尾的逗号。

修改完成以后，保存文件即可。

### 3. 如果原来的配置文件已经有内容怎么办？

如果你之前已经使用过 Claude Code，那么 `settings.json` 中可能已经存在其他配置。

例如，原来的文件中已经设置了语言。

```json
{
  "language": "Chinese"
}
```

此时，需要保留原有配置，将 DeepSeek 的相关参数合并进去。

合并后的完整内容如下。

```json
{
  "language": "Chinese",
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "替换为你的DeepSeek API Key",
    "ANTHROPIC_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432"
  }
}
```

如果已经存在 `env` 字段，则直接在原有的 `env` 内部添加或修改对应参数。如果之前配置过其他服务，请先确认没有遗留的 `ANTHROPIC_API_KEY` 或其他凭据与当前设置冲突。

配置时需要注意以下几点。

- 修改之前建议备份原来的配置文件。
- 不要重复创建 `env` 字段。
- 使用英文双引号和英文逗号。
- 最后一项参数后面不要添加逗号。
- JSON 文件中不要添加 `//` 注释。

### 4. 各个配置参数的含义

| 配置参数 | 作用 |
|---|---|
| `ANTHROPIC_BASE_URL` | 指定 DeepSeek API 接口地址 |
| `ANTHROPIC_AUTH_TOKEN` | 指定 DeepSeek API 密钥 |
| `ANTHROPIC_MODEL` | 指定默认主模型 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 指定 Opus 对应的模型 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 指定 Sonnet 对应的模型 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 指定 Haiku 对应的模型 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 指定子智能体使用的模型 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 设置模型的推理强度 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 设置上下文自动压缩窗口 |

其中，有几个参数值得单独介绍。

#### ANTHROPIC_BASE_URL

这个参数决定了 Claude Code 将模型请求发送到哪个服务器。

我们将其设置为 DeepSeek 官方提供的 Anthropic 兼容接口。

```text
https://api.deepseek.com/anthropic
```

#### ANTHROPIC_MODEL

这个参数决定了 Claude Code 默认使用的大语言模型。

```text
"ANTHROPIC_MODEL": "deepseek-flash[1m]"
```

其中，`[1m]` 表示使用百万 Token 级别的上下文窗口。

#### CLAUDE_CODE_EFFORT_LEVEL

这个参数用于控制模型的推理强度。

```text
"CLAUDE_CODE_EFFORT_LEVEL": "max"
```

当前配置采用最高推理强度，适用于复杂代码分析、项目开发以及需要深入推理的任务，同时也可能增加 Token 消耗和响应时间。

### 5. 关于 API Key 的安全问题

通过 `settings.json` 配置 API Key 的方式非常方便，但也意味着 **API Key 会以明文形式保存在自己的电脑上**。

因此，建议注意以下几点。

- 使用个人用户目录下的配置文件。该配置会影响这台电脑上当前用户的多个项目。
- 不要将包含密钥的配置文件或备份上传到 GitHub。
- 不要将真实密钥写入项目共享的 `.claude/settings.json`。
- 截图分享配置时，记得隐藏 API Key。
- 如果密钥意外泄露，及时在 DeepSeek 开放平台将其删除并重新创建。

## 七、启动 Claude Code

配置完成以后，如果之前已经打开了 Claude Code，需要先将其退出，然后重新启动。

进入自己的项目目录，在终端中执行以下命令。

```bash
claude
```

Claude Code 启动时会自动读取用户目录中的 `settings.json` 配置文件。

此后，每次启动都不需要重新配置环境变量，也不需要重复输入 API Key。

首次测试时，建议使用一个不包含个人隐私和敏感代码的项目目录。

## 八、验证是否成功接入 DeepSeek

进入 Claude Code 的交互界面以后，输入以下命令。

```text
/status
```

重点检查以下信息。

| 检查项目 | 预期结果 |
|---|---|
| Anthropic base URL | `https://api.deepseek.com/anthropic` |
| Auth token | `ANTHROPIC_AUTH_TOKEN` |
| Model | 对应的 DeepSeek 模型 |

确认配置正确以后，可以尝试发送一条简单的编程需求。

> 帮我使用 Python 编写一个计算斐波那契数列的程序，保存为 fibonacci.py，并运行程序输出前 10 项。

如果 Claude Code 能够正常分析需求、请求工具权限、创建文件并执行程序，说明基本的模型调用和工具协作功能已经可以正常使用。

最后，登录 [DeepSeek 开放平台](https://platform.deepseek.com/)，查看 API 调用记录和 Token 消耗情况。

直接询问模型“你是什么模型”并不能作为可靠的验证依据，建议结合接口地址和实际用量进行判断。

## 九、使用 DeepSeek 需要多少钱？

根据 DeepSeek 官方截至 2026 年 12 月 24 日公布的 API 价格，目前主要有以下两种模型可供选择。

以下价格均以人民币、每百万 Token 为单位。

| 计费项目 | DeepSeek Flash | DeepSeek V4 Pro |
|---|---:|---:|
| 输入（缓存命中） | 0.02～0.04 元 | 0.15～0.30 元 |
| 输入（缓存未命中） | 1～2 元 | 4.5～9 元 |
| 输出 | 4～8 元 | 13.5～27 元 |
| 上下文长度 | 1M | 1M |

目前 DeepSeek 采用高峰时段和空闲时段差异化计费。北京时间周一至周五（不含中国法定节假日）09:00 至 12:00、14:00 至 18:00 为高峰时段，其余时间为空闲时段。具体价格以[官方最新公告](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)为准。

举一个简单的例子。假设使用 DeepSeek Flash 完成一次编程任务，总共消耗了以下数量的 Token。

- 输入 100,000 Token，全部缓存未命中。
- 输出 20,000 Token。

按照高峰时段的价格计算。

| 项目 | 费用 |
|---|---:|
| 输入费用 | 0.20 元 |
| 输出费用 | 0.16 元 |
| **合计** | **0.36 元** |

按照空闲时段的价格计算，则只需要 **0.18 元**。

当然，这只是一个按照指定 Token 数量计算的示例。实际编程过程中，Claude Code 可能会多次调用模型、读取文件以及执行工具，复杂任务的实际消耗可能明显更高。

## 十、常见问题

### 1. 接入 DeepSeek 以后，使用的还是 Claude 模型吗？

使用的编程工具依然是 Claude Code，实际进行推理和生成代码的模型已经变成了 DeepSeek。

因此，最终的代码质量、推理能力和任务完成效果也会受到 DeepSeek 模型能力的影响。

### 2. 是否需要在本地部署 DeepSeek？

不需要。

Claude Code 安装在自己的电脑上，模型推理在 DeepSeek 的云端服务器完成。

因此，使用这种方式不需要下载模型权重，也不需要高性能显卡。

### 3. 为什么出现 401、402 或 429 错误？

| 错误代码 | 可能原因 | 解决方法 |
|---|---|---|
| 400 | 请求参数或模型名称错误 | 检查模型名称与请求配置 |
| 401 | 身份验证失败 | 检查 API Key |
| 402 | API 余额不足 | 检查账户余额 |
| 429 | 请求速率达到上限 | 降低请求频率或并发数量 |

具体错误信息可以参考 [DeepSeek 官方错误码文档](https://api-docs.deepseek.com/zh-cn/quick_start/error_codes/)。

### 4. 如何恢复原来的 Claude Code？

退出 Claude Code，恢复之前备份的 `settings.json` 文件，或者只删除本次添加的 DeepSeek 配置，并将修改过的字段恢复为原来的值。

恢复时要同时检查接口地址和密钥，避免将其他服务的凭据发送到错误的接口。保存文件以后，重新启动 Claude Code，使用 `/status` 确认配置已经恢复。

### 5. 本地代码会被发送到 DeepSeek 吗？

会。

当 Claude Code 需要模型分析代码时，相关的文件内容、提示词以及工具执行结果可能会作为模型上下文发送到 DeepSeek 的服务器。

因此，对于涉及商业机密、未公开科研成果、个人隐私以及重要身份凭证的项目，需要提前评估数据安全要求。

## 十一、总结

通过 DeepSeek 提供的 Anthropic 兼容接口，我们可以将 Claude Code 与 DeepSeek 结合起来使用。

整个方案主要由三个部分组成。

| 组成部分 | 负责的工作 |
|---|---|
| Claude Code | 本地文件操作、命令执行、任务管理 |
| DeepSeek API | 模型推理、代码生成、问题分析 |
| 本地计算机 | 项目存储和程序运行 |

这种方案提供了一种更加灵活的 AI 编程工具使用方式。对于个人开发者、学生以及科研工作者而言，也多了一种值得尝试的选择。

当然，接入不同的大语言模型以后，实际使用体验也会有所不同。

选择适合自己任务的模型和工具，才是提高工作效率的关键。

---

**参考资料**

- [Claude Code 官方安装文档](https://code.claude.com/docs/zh-CN/setup)
- [Claude Code 用户配置说明](https://code.claude.com/docs/zh-CN/settings)
- [Claude Code 环境变量说明](https://code.claude.com/docs/en/env-vars)
- [Claude Code 接口与凭据配置](https://code.claude.com/docs/en/llm-gateway-connect)
- [DeepSeek 官方接入 Claude Code 教程](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/)
- [DeepSeek Anthropic API 兼容性说明](https://api-docs.deepseek.com/zh-cn/guides/anthropic_api/)
- [DeepSeek 官方模型及价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)
- [DeepSeek 官方错误码说明](https://api-docs.deepseek.com/zh-cn/quick_start/error_codes/)