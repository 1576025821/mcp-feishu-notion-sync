# mcp-feishu-notion-sync

**English** | [简体中文](README.zh-CN.md)

[![npm version](https://img.shields.io/npm/v/mcp-feishu-notion-sync.svg)](https://www.npmjs.com/package/mcp-feishu-notion-sync)
[![npm downloads](https://img.shields.io/npm/dt/mcp-feishu-notion-sync.svg)](https://www.npmjs.com/package/mcp-feishu-notion-sync)
[![Node.js](https://img.shields.io/badge/node-%E2%89%A518-green.svg)](https://nodejs.org/)
[![License](https://img.shields.io/badge/license-personal%2Fteam-blue.svg)](#license)

Feishu (Lark) × Notion two-way sync MCP Server — let Claude / Codex / any MCP client read & write Feishu docs, Bitable (multi-dimensional tables) and Notion databases directly.

![demo](docs/demo.gif)

## What is this

A runnable MCP Server (stdio protocol) that bridges the most-used collaboration suite in China (Feishu) and the most-used knowledge base worldwide (Notion):

- Agent reads Feishu docs for summarization, writes meeting notes back to Feishu
- Feishu Bitable ↔ Notion database auto-sync (CRM / tickets / customer books)
- All through MCP tool calls — not prompt stuffing

## 11 MCP Tools included

| Tool | Purpose |
|------|---------|
| `feishu_read_doc` | Read Feishu doc content (plain text) |
| `feishu_append_doc` | Append content to a Feishu doc |
| `feishu_search_docs` | Search Feishu cloud docs by keyword |
| `feishu_list_bitable_records` | List Feishu Bitable records |
| `feishu_create_bitable_record` | Create a Bitable record |
| `notion_query_database` | Query a Notion database |
| `notion_create_page` | Create a page in a Notion database |
| `notion_update_page` | Update Notion page properties |
| `notion_read_page` | Read Notion page content |
| `sync_feishu_to_notion` | Run Bitable → Notion sync |
| `sync_status` | Diagnose config & credential availability |

## Quick Start

### Option 1: Install via npm (recommended)

```bash
npm install -g mcp-feishu-notion-sync
```

Then verify the setup:

```bash
npx mcp-feishu-notion-sync doctor   # check config & connectivity
```

### Option 2: Run from source (zero dependencies)

**Zero dependencies**: no `npm install` needed — run directly (requires Node.js >= 18).

```bash
cp .env.example .env        # fill in Feishu AppID/Secret and Notion Token
node src/cli.js doctor      # verify config & connectivity
node test/handshake.test.js # MCP protocol self-test (11 assertions, no credentials needed)
```

Connect an MCP client (Claude Desktop example — edit `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "feishu-notion-sync": {
      "command": "node",
      "args": ["/absolute/path/mcp-feishu-notion-sync/src/index.js"],
      "env": {
        "FEISHU_APP_ID": "cli_xxx",
        "FEISHU_APP_SECRET": "xxx",
        "NOTION_TOKEN": "ntn_xxx"
      }
    }
  }
}
```

Run a one-shot sync from the CLI:

```bash
node src/cli.js sync \
  --app <Feishu Bitable appToken> \
  --table <tableId> \
  --db <Notion databaseId> \
  --map "客户名称=Name,状态=Status,负责人=Owner"
```

## Conflict handling

When the same field changed on both sides, `CONFLICT_STRATEGY` decides:

- `newer_wins` (default): compares `last_modified_time` vs `last_edited_time`, newer side wins
- `feishu_wins` / `notion_wins`: fixed side priority

Either way, conflicted records are returned in the `conflicts` field — no data is silently dropped.

## Project layout

```
mcp-feishu-notion-sync/
├─ src/
│  ├─ index.js       # MCP protocol layer (JSON-RPC over stdio)
│  ├─ core.js        # Capability layer: Feishu/Notion calls + sync logic (shared by MCP & CLI)
│  └─ cli.js         # CLI: doctor / sync / sync-config
├─ test/
│  └─ handshake.test.js  # MCP protocol end-to-end self-test
├─ docs/
│  ├─ demo.gif              # Terminal demo
│  ├─ setup.md              # Setup guide (English) — 中文版见 配置说明.md
│  ├─ feishu-permissions.md # Feishu app permission list (English) — 中文版见同名文件
│  ├─ 配置说明.md            # 配置指南（中文）
│  └─ 飞书应用权限清单.md      # 飞书权限清单（中文）
├─ Dockerfile
├─ docker-compose.yml
├─ .env.example
├─ package.json
└─ README.md
```

## Security

- Credentials are read from environment variables only, never hardcoded; `.env` is gitignored
- The Feishu app requests only minimal required permissions (see `docs/飞书应用权限清单.md`)
- The Notion integration is authorized only to the specific databases you sync
- For production, run in Docker and mount `.env`

## License

Personal / team internal use. Not for resale; source redistribution allowed.
