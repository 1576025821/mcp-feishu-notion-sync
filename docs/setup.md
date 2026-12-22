# Setup Guide (10 minutes to first sync)

> 中文版：[配置说明.md](配置说明.md)

## 1. Feishu side

### 1.1 Create a custom enterprise app
1. Open https://open.feishu.cn/app → "Create custom app (企业自建应用)"
2. Name it anything, e.g. `Feishu-Notion Sync`
3. Go to "Credentials & Basic Info", copy the **App ID** and **App Secret**

### 1.2 Enable permissions (minimal set)
In "Permissions" search and enable the following (full list: [feishu-permissions.md](feishu-permissions.md)):

| Permission | Purpose |
|------|------|
| `docx:document` | Read/write Feishu docs |
| `drive:drive` | Search cloud docs |
| `bitable:app` | Read/write Bitable (multi-dimensional tables) |

### 1.3 Publish a version
"Version & Release" → create version → submit for release → permissions take effect after admin approval.

> If you are the enterprise super admin, you can approve it yourself in the admin console right after creating the app.

### 1.4 Get the Bitable appToken / tableId
Open the Bitable → top-right "…" → "Advanced settings". The URL looks like:

```
https://xxx.feishu.cn/base/<appToken>?table=<tableId>
```

`appToken` is the segment after `base`, `tableId` is the `table` query parameter.

## 2. Notion side

1. Open https://www.notion.so/my-integrations → "New internal integration"
2. Name it anything → copy the **Internal Integration Token** (starts with `ntn_` or `secret_`)
3. Open the target database page → top-right "…" → "Connections" → select the integration you just created, grant access
4. Get the databaseId: from the database URL `https://www.notion.so/<workspace>/<databaseId>?v=...`, or query via the API

## 3. Local configuration

```bash
cd mcp-feishu-notion-sync
cp .env.example .env
# edit .env, fill in the three credentials
node src/cli.js doctor
```

> Zero dependencies, no `npm install` needed. Requires Node.js >= 18.

Example `doctor` output:

```
=== 配置检查 (Config check) ===
[--]  FEISHU_APP_ID     = 已配置 (set)
[--]  FEISHU_APP_SECRET = 已配置 (set)
[--]  NOTION_TOKEN      = 已配置 (set)
[--]  SYNC_DIRECTION    = both
[--]  CONFLICT_STRATEGY = newer_wins

=== 连通性 (Connectivity) ===
飞书凭证：已配置 (set)   Notion 凭证：已配置 (set)
飞书鉴权：通过 (OK)      Notion 鉴权：通过 (OK)
```

## 4. Connect an MCP client

### Claude Desktop
Config file location:
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "feishu-notion-sync": {
      "command": "node",
      "args": ["C:/path/to/mcp-feishu-notion-sync/src/index.js"],
      "env": {
        "FEISHU_APP_ID": "cli_xxx",
        "FEISHU_APP_SECRET": "xxx",
        "NOTION_TOKEN": "ntn_xxx"
      }
    }
  }
}
```

After restarting the client, ask "list your Feishu and Notion tools" in a chat to confirm the connection works.

### Claude Code / Codex / other clients
Write the same `command` + `args` + `env` into the client's config file — the stdio protocol is universal.

## 5. Run one sync

```bash
node src/cli.js sync \
  --app <appToken> \
  --table <tableId> \
  --db <databaseId> \
  --map "客户名称=Name,状态=Status,负责人=Owner"
```

In `--map`, the left side is the Feishu field name, the right side is the Notion database property name.

## 6. FAQ

**Q: "缺少必要配置" (missing required config)**
A: `.env` is not in the right directory, or a variable name is misspelled. `doctor` tells you which one.

**Q: Feishu returns code 99991663 / insufficient permission**
A: Permissions not enabled, or the app version wasn't published. Check "Permissions" + "Version & Release".

**Q: Notion returns 404**
A: The database isn't connected to the integration, or the databaseId is wrong. Go back to the Notion database page → "Connections" and re-authorize.

**Q: Notion pages are empty after sync**
A: Notion property names must exactly match the right side of `--map`, including case and spaces.

**Q: Feishu changed but Notion didn't update**
A: Check `CONFLICT_STRATEGY`. With `notion_wins`, Feishu changes never overwrite. Also `last_modified_time` only changes when a record is actually modified.

**Q: Want scheduled sync**
A: Run `cli.js sync` in Docker with crontab, or use the OS task scheduler.
