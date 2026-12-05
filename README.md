# @deepwhale-cn/mcp-dsh-plugins

给在 Claude Desktop、Cursor 等 MCP 客户端里挑插件的人。它是一个走 stdio 的 MCP 服务器，把深鲸 DSH 插件市场暴露成四个只读工具：按关键词或分类找插件、看版本和安装命令、判断某个 DSH 版本能装哪些插件。

## 这是什么

它是独立的 MCP 服务器，不是 DSH 插件：`package.json` 没有 `dsh` 字段，入口是 `bin` 里的 `mcp-dsh-plugins`（指向 `cli.mjs`）。启动后用 stdio 和 MCP 客户端通信，stdout 只走 JSON-RPC，日志一律写 stderr（`cli.mjs:6`）。四个工具都标了 `readOnlyHint: true`、`openWorldHint: false`（`src/server.mjs:85`），握手里的服务名是 `mcp-dsh-plugins`（`SERVER_NAME`，`src/server.mjs:19`）。

数据来自插件市场索引：启动时先请求线上地址，失败、超时或数据不合法时回退到随包快照 `data/plugin-market.json`，断网也能用。随包快照有 50 个插件（`tests/catalog.test.mjs:14-17`）。

适合的场景：

- 在对话里问「有哪些合规类插件」「dsh-sbom 支持哪个 DSH 版本」，让模型直接调工具查。
- 内网或离线环境：设 `DSH_PLUGIN_INDEX_OFFLINE=1` 就不发起远程请求。
- 自己维护一份索引：用 `DSH_PLUGIN_INDEX_URL` 指向本地 JSON 文件。

不适合的场景：

- 想让它代为安装插件。工具只返回安装命令 `dsh plugin add <name>`，不会执行。
- 需要网络端口形式的传输。代码里只接了 `StdioServerTransport`（`src/server.mjs:182`）。

## 安装

前提条件：Node.js `>=20`（`engines.node`，`package.json:17-19`）。运行时依赖 `@modelcontextprotocol/sdk` 和 `zod`，随 npm 包一起安装。

不用全局安装，直接用 `npx` 启动：

```shell
npx -y @deepwhale-cn/mcp-dsh-plugins
```

也可以全局安装后用 `bin` 名启动：

```shell
npm install -g @deepwhale-cn/mcp-dsh-plugins
mcp-dsh-plugins
```

它是 stdio 服务器，平时由 MCP 客户端拉起。在客户端配置里写入下面这段；旧 README 给出的位置是 Claude Desktop 的 `claude_desktop_config.json` 和 Cursor 的 `.cursor/mcp.json`，其他支持 MCP 的客户端写法相同：

```json
{
  "mcpServers": {
    "dsh-plugins": {
      "command": "npx",
      "args": ["-y", "@deepwhale-cn/mcp-dsh-plugins"]
    }
  }
}
```

## 快速开始

1. 把上面的配置写进客户端，重启客户端。
2. 对模型说一句：用 `search_plugins` 搜一下 sbom。
3. 模型调用工具后，拿到的是 JSON 文本。下面省略了标题、描述等字段，数值取自测试断言（`tests/server.test.mjs:28-35`、`tests/catalog.test.mjs:78-81`）：

```json
{
  "query": "sbom",
  "count": 1,
  "total": 50,
  "results": [
    {
      "name": "@deepwhale-cn/dsh-sbom",
      "latestVersion": "0.1.0",
      "dshRange": ">=0.1.0-rc.6 <0.3.0",
      "installCommand": "dsh plugin add @deepwhale-cn/dsh-sbom"
    }
  ],
  "dataSource": { "kind": "snapshot" }
}
```

`dataSource.kind` 为 `snapshot` 表示这次用的是随包快照，联网成功时是 `remote`。要安装就把 `installCommand` 放到装了 DSH 的终端里执行：

```shell
dsh plugin add @deepwhale-cn/dsh-sbom
```

服务器启动时会在 stderr 打印一行（`src/server.mjs:179-181`），在客户端的日志里能看到：

```text
[mcp-dsh-plugins] 已加载 50 个插件（来源：snapshot）。等待 MCP 客户端连接…
```

## 配置

没有配置文件，也没有命令行参数：`cli.mjs` 只是调用 `runStdioServer()`（`cli.mjs:10`）。可配置的只有三个环境变量，读取逻辑在 `src/index-loader.mjs:101-113`：

| 名称 | 类型 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `DSH_PLUGIN_INDEX_URL` | string | `https://www.deepwhale.org.cn/plugin-market.json` | 索引地址。以 `http://` 或 `https://` 开头时按远程地址请求，否则当本地文件路径读取，也接受 `file:` 开头的 URL |
| `DSH_PLUGIN_INDEX_OFFLINE` | string | 未设置 | 取值为 `1`、`true`、`yes`、`on`（不分大小写）时跳过远程请求，直接用随包快照 |
| `DSH_PLUGIN_INDEX_TIMEOUT_MS` | number | `5000` | 远程请求的超时毫秒数；不是正数时回落到 `5000` |

例如在离线环境里启动：

```shell
export DSH_PLUGIN_INDEX_OFFLINE=1
npx -y @deepwhale-cn/mcp-dsh-plugins
```

加载顺序（`src/index-loader.mjs:4-9`）：先请求 `DSH_PLUGIN_INDEX_URL` 指定的地址，没设置时用默认线上地址；失败再读随包快照。索引必须是带非空 `plugins` 数组的 JSON 对象，每个插件要有 `name`，否则算不合法（`validateIndex`，`src/index-loader.mjs:22-41`）。

## 它能做什么

四个工具都返回 JSON 文本，并附带 `dataSource`（含 `kind`、`url`、`loadedAt`，有警告时还有 `warnings`，`src/server.mjs:42-51`）：

| 工具 | 参数 | 返回字段 |
| --- | --- | --- |
| `search_plugins` | `query`（可选）、`category`（可选）、`limit`（可选，1–50，默认 10） | `query`、`category`、`count`、`total`、`results` |
| `get_plugin` | `name`（必填） | `plugin` |
| `list_categories` | `include_plugins`（可选，默认 `true`） | `count`、`categories` |
| `check_runtime` | `dsh_version`（必填） | `dshVersion`、`total`、`compatibleCount`、`incompatibleCount`、`unknownCount`、`compatible`、`incompatible`、`unknown` |

- **`search_plugins`**：按关键词匹配包名、中英文标题和描述，空格分隔的多个词要全部命中；`category` 可以填分类 id、中文名或英文名。打分规则在 `relevance()`（`src/catalog.mjs:144-162`）：完全等于包名或短名加 100，包名包含加 40，标题包含加 25，描述包含加 12，每个词再按包名、标题、描述分别加 8、5、2。每条结果含 `name`、`title`、`description`、`category`、`latestVersion`、`dshRange`、`homepage`、`installCommand`（`pluginSummary`，`src/catalog.mjs:165-176`）。
- **`get_plugin`**：在摘要之外多返回 `author`、`engines` 和全部 `versions`，每个版本带 `version`、`publishTimestamp`、`source`、`engines`（`pluginDetail`，`src/catalog.mjs:273-285`）。找不到时 `isError` 为 `true`，正文形如 `{ "error": "未找到插件：…", "suggestions": […] }`，建议条数上限是 5（`src/server.mjs:107`、`src/catalog.mjs:253`）。
- **`list_categories`**：只返回插件数大于 0 的分类（`src/catalog.mjs:291-297`）；`include_plugins` 为 `false` 时去掉每个分类的 `plugins` 名单（`src/server.mjs:127-133`）。
- **`check_runtime`**：按每个插件 `latestVersion` 那一版的 `engines.dsh` 判断，`latestVersion` 由 `maxVersion` 挑选，优先正式版，其次预发布版（`src/semver.mjs:305-317`）。不兼容的条目带 `reason: "需要 DSH …"`，无法判断的条目带原因「没有可安装的版本」「插件未声明 engines.dsh，无法判断」或「版本范围无法解析：…」（`checkRuntime`，`src/catalog.mjs:304-346`）。

分类定义在 `src/categories.mjs:19-88`，这里的顺序就是 `list_categories` 的返回顺序：

| id | 中文名 | 说明 |
| --- | --- | --- |
| `compliance` | 合规 | 中国大陆法规与标准对照：备案、个保、等保、算法、内容与行业监管。 |
| `governance` | 治理 | Agent 行为、权限、密钥与事件响应的治理与自检。 |
| `data` | 数据 | 数据分级、生命周期、数据主体权利、日志留存与敏感数据/密钥扫描。 |
| `supply-chain` | 供应链 | 依赖、构建、许可证、SBOM 与第三方插件/MCP 的供应链风险。 |
| `capability` | 能力 | 面向产出的能力插件：文档、画布、设计工序、徽章与会话产物整理。 |
| `industry` | 行业 | 教育、金融、医疗等行业的专属合规补充项。 |

另有兜底分类 `other`（其他）。分类先按包名前缀匹配，没命中的再按描述关键词归类（`classifyPlugin`，`src/categories.mjs:119-128`）。

版本范围判断在 `src/semver.mjs`，没有第三方依赖，支持 `||`、空格 AND、`^`、`~`、通配符和连字符区间；和 npm 的 semver 不同，这里不做预发布版本排除（`src/semver.mjs:4-9`）。

`package.json` 里的脚本：`npm start`（`node cli.mjs`，启动 stdio 服务器）、`npm test`（`node --test tests/*.test.mjs`）、`npm run selfcheck`（`node tests/selfcheck.mjs`）。`server.json` 是 MCP Registry 清单，服务名 `io.github.feely0208/mcp-dsh-plugins`，传输方式 `stdio`。

## 常见问题

**启动就退出，stderr 里有「无法加载插件市场索引」。**
远程索引和本地快照都失败了，报错里带着远程地址和快照路径（`src/index-loader.mjs:150-154`）；`cli.mjs` 会打印 `[mcp-dsh-plugins] 启动失败：` 并以退出码 1 结束（`cli.mjs:10-13`）。先确认包里带着 `data/plugin-market.json`（`files` 里有 `data/`），再检查 `DSH_PLUGIN_INDEX_URL` 指向的文件是否存在。

**联网失败为什么不报错？**
请求失败、超时或索引不合法时会回退到随包快照，只在 stderr 打印一行警告，例如 `远程索引加载失败（…）：请求超时（5000ms）` 或 `远程索引加载失败（…）：HTTP 503 Service Unavailable`（`src/index-loader.mjs:74-81`、`131-133`）。设置了 `DSH_PLUGIN_INDEX_OFFLINE` 时，警告是「已设置 DSH_PLUGIN_INDEX_OFFLINE，跳过远程索引。」。这些警告也会出现在工具返回的 `dataSource.warnings` 里。`dataSource.kind` 为 `snapshot` 表示快照，`local` 表示本地文件，`remote` 表示线上（`src/server.mjs:42-51`、`176-178`）。

**`get_plugin` 提示「未找到插件」。**
包名的解析顺序是：原样查找，再补 `@deepwhale-cn/` 前缀，再补 `dsh-` 前缀，按不分大小写比较（`getPlugin`，`src/catalog.mjs:226-245`）。所以 `dsh-sbom`、`@deepwhale-cn/dsh-sbom`、`DSH-SBOM` 都能命中（`tests/catalog.test.mjs:73-76`）。响应里的 `suggestions` 是按短名、中文标题和描述找出的相似插件（`src/catalog.mjs:253-267`）。

**`check_runtime` 返回「无效的 DSH 版本号」。**
版本号必须是完整的三段，可带 `v` 前缀、预发布标识和构建信息（`VERSION_RE`，`src/semver.mjs:12-13`）；`0.2` 这种缺段的会被拒绝（`tests/semver.test.mjs:18`）。报错文案末尾给了写法：`示例：0.2.1-rc.2`（`src/catalog.mjs:305-307`）。

**为什么 `0.2.1-rc.2` 被判为兼容，换成 npm 的 semver 却不兼容？**
`src/semver.mjs` 按 SemVer 2.0.0 的先后顺序直接比较，不排除预发布版本，因为 DSH 插件的 `engines` 语义是按版本先后比较的（`src/semver.mjs:4-9`）。对范围 `>=0.1.0-rc.6 <0.3.0`：`0.2.1-rc.2` 和 `0.3.0-rc.1` 满足，`0.1.0-rc.5` 和 `0.3.0` 不满足（`tests/semver.test.mjs:34-43`）。

**`search_plugins` 传了不存在的分类。**
`searchPlugins` 会抛出 `未知分类：…。可用分类：…`，文案里列出各分类的 id 和中文名（`src/catalog.mjs:188-196`）。分类可以填 id（如 `supply-chain`）、中文名（如 `供应链`）或英文名（`resolveCategory`，`src/categories.mjs:135-146`）。

**握手里的服务器版本和 npm 上的版本号不一样。**
握手报的是常量 `SERVER_VERSION = '0.1.0'`（`src/server.mjs:20`），它不读 `package.json`；请求索引时的 `user-agent` 也用这个值（`src/index-loader.mjs:71`）。

**终端里看不到日志，怎么确认它活着？**
stdout 专用于 JSON-RPC，日志全在 stderr（`cli.mjs:6`）。在仓库目录里先 `npm install`，再跑自检；它会真实启动服务器，验证 initialize 握手、tools/list 和一次 `search_plugins` 调用：

```shell
npm run selfcheck
```

自检默认通过 `npx .` 启动，并强制 `DSH_PLUGIN_INDEX_OFFLINE=1`；写成 `node tests/selfcheck.mjs --node` 时改用 `node cli.mjs` 启动（`tests/selfcheck.mjs:3-9`、`14-16`、`26`）。

## 许可

MIT（`package.json` 的 `license` 字段）。`LICENSE` 文件是 MIT License，版权方为温州深鲸智能科技有限公司。
