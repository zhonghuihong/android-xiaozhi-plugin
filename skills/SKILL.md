---
name: xiaozhi-android-plugin
description: 编写、修改和排查小智 Android 插件。适用于创建单文件 JSON 插件、配置 MCP 工具与参数、调用应用脚本 API、安装插件以及检查运行结果。
---

# 小智 Android 插件开发

本技能用于编写、修改和排查小智 Android 插件。一个插件由单个 JSON 文件定义工具和 JavaScript 脚本，通常不需要创建 Java、独立 JS 或构建配置文件。

生成插件时，应交付完整 JSON，并说明建议文件名、插件名、可调用工具名、参数和所需权限。修改已有插件时，先保留用户现有配置，再按需修改。

## 工作流程

1. 确认插件要完成的操作、输入参数和预期结果。
2. 根据下方格式和 API 编写完整 JSON 文件。
3. 校验必填参数、取值范围和外部依赖；涉及 Shell 时固定命令结构并校验、转义动态值。
4. 将文件交付到 App 插件编辑器，或在用户要求时安装到插件目录。
5. 说明 MCP 工具名、调用参数、所需权限和设备端刷新方式。

## 文件格式与工具命名

- 每个文件定义一个插件，包含 `name`、`description` 和 `methods`。每个方法包含 `method`、`description`、`parameters` 和 `code`。无参数时写 `"parameters": []`。
- MCP 工具名由 `self.<name>.<method>` 生成。选择唯一的插件名和方法名，避免在这两个字段内使用点号，避免与 App 内置工具同名。修改这两个字段会改变调用名。
- 参数字段是 `name`、`type` 和 `description`。为保持与 App 编辑器兼容，类型使用 `string` 或 `number`。插件参数描述目前不会生成 MCP 的 `required` 数组，需要用脚本检查必填值。
- 运行时从应用外部私有目录的 `files/plugin/` 加载文件，常见路径是 `/sdcard/Android/data/com.huihongcloud.xiaozhi/files/plugin/`。`*.json` 启用，`*.json.0` 停用。开关状态由后缀决定。同名插件只保留一份，避免目录扫描后覆盖调用映射。
- 在 App 插件编辑器里保存，或将 JSON 放入运行时目录，再让后端重新获取工具列表。安装到设备时，先确认设备连接、目标目录和同名文件状态。

## 最小插件

将以下内容保存为 `text_tools.json`。启用后，MCP 工具名是 `self.text_tools.echo`。传入 `{"text":"你好"}` 应返回文本 `你好`。

```json
{
  "name": "text_tools",
  "description": "文本工具",
  "methods": [
    {
      "method": "echo",
      "description": "原样返回给定文本，需要 text 参数",
      "parameters": [
        {"name": "text", "type": "string", "description": "要返回的文本"}
      ],
      "code": "if (parameters.text == null) { mcp.result = '缺少 text 参数'; } else { mcp.result = String(parameters.text); }"
    }
  ]
}
```

## 脚本 API

以下是 App 提供的插件脚本接口。函数签名中的 `void` 表示无返回值。脚本也可以使用标准 JavaScript 对象，例如 `JSON` 和 `Math`。

### 参数与结果

| 接口 | 行为 |
| --- | --- |
| `parameters.<name>` 或 `parameters[name]` | 读取本次工具调用的参数。先检查可选值和必填值，再执行业务操作。 |
| `mcp.result: string` | 写入工具返回文本。初始值为空字符串，当前 MCP 调用层会把空结果替换成 `"true"`。需要返回结构化内容时，赋值为 `JSON.stringify(value)`。 |
| `mcp.failed(): boolean` | 读取运行器记录的脚本异常状态，由宿主在脚本抛错后设置。插件通过 `mcp.result` 输出结果，执行表达式的求值结果不会成为工具响应。 |

### 应用、媒体和界面

| 接口 | 行为 |
| --- | --- |
| `app.startByName(name: string): void` | 按已安装应用的显示名称匹配并启动首个匹配项。匹配忽略大小写。 |
| `app.startByUri(uri: string): void` | 通过 Android `ACTION_VIEW` 打开 URI，例如网页链接或应用深链。 |
| `app.getPackageName(name: string): string` | 按显示名称查找应用的包名。未匹配时返回空字符串。 |
| `media.setVolume(volume: int): void` | 设置系统音乐流音量档位，范围由设备决定。 |
| `media.playOrPause(): void` | 向系统发送播放／暂停切换键。 |
| `media.previous(): void` | 向系统发送上一首键。 |
| `media.next(): void` | 向系统发送下一首键。 |
| `toast.show(text: string): void` | 在主线程显示短提示。 |
| `core.sleep(ms: int): void` | 阻塞当前脚本线程指定毫秒数，也会延迟本次工具回复。 |
| `core.toFront(): void` | 尝试把小智主界面带到前台。 |
| `core.exit(): void` | 关闭小智当前的主 Activity。 |

### 网络与 Shell

| 接口 | 行为 |
| --- | --- |
| `http.httpRequest(url: string, method: string, data: string, headersJson: string): {code: number, body: string}` | 同步发送请求。仅 `POST`（忽略大小写）使用 JSON 请求体 `data`，其他方法值当前都走 GET。GET 可传空字符串作为 `data`。请求头是 JSON 字符串，无自定义请求头时可传 `"{}"`。响应正文为字符串，可按需要用 `JSON.parse` 解析。 |
| `adb.shell(command: string): string` | 执行 shell 命令并返回文本输出。需要在 App 启用 Shizuku、启动服务并授权。未启用、授权不可用或执行异常时可能返回空字符串。 |

当前 `http` 在请求执行阶段发生部分异常时会返回 `{code: 200, body: "{}"}`，需要检查响应正文。请求头 JSON 或 URL 格式有误时，调用可能抛错。需要 shell 时，使用固定命令和经过校验的参数，避免把对话输入直接拼入命令。避免在插件 JSON 或工具返回值中写入令牌。

### Android 广播

每次用 `var event = intent.get();` 创建一个新构建器。设置方法均返回 `void`，应逐条调用。

| 接口 | 行为 |
| --- | --- |
| `intent.get(): IntentBuilderContext` | 创建封装了空 Android Intent 的广播构建器。 |
| `event.setAction(action: string): void` | 设置广播 Action。 |
| `event.setPackage(packageName: string): void` | 将广播限制到指定 Android 包。 |
| `event.putStringExtra(key: string, value: string): void` | 添加字符串额外参数。 |
| `event.putIntExtra(key: string, value: int): void` | 添加 32 位整数额外参数。 |
| `event.putFloatExtra(key: string, value: float): void` | 添加单精度浮点额外参数。 |
| `event.putDoubleExtra(key: string, value: double): void` | 添加双精度浮点额外参数。 |
| `event.broadcast(): void` | 发送配置好的广播，接收情况由 Android 和目标应用决定。 |

## 验证与安装

1. 验证 JSON 可解析，`methods` 和各方法的 `parameters` 都是数组，`code` 是 JSON 字符串。脚本换行和双引号分别用 `\n` 和 `\"` 表示。
2. 启用 App 的 MCP 上报，让小智重新拉取 `tools/list`，确认出现预期的 `self.<name>.<method>`。若工具列表有缓存，重新连接或刷新后再检查。
3. 用一组正常参数和一组缺失或无效参数执行 `tools/call`，核对返回文本和实际副作用。需要 Shizuku、第三方 App 或联网时，也检查相应条件不可用时的表现。

常见运行时插件目录为 `/sdcard/Android/data/com.huihongcloud.xiaozhi/files/plugin/`。用户要求安装且设备已通过 ADB 连接时，可将启用文件（`.json`）复制到该目录；`.json.0` 表示停用。安装后确认文件存在，并提醒用户刷新工具列表。
