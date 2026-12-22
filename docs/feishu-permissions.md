# Feishu App Permission List

> 中文版：[飞书应用权限清单.md](飞书应用权限清单.md)

This MCP Server requests only the minimal permission set required for syncing. Search for the following permissions in the Feishu Open Platform "Permissions" page and enable them.

## Required permissions

| Scope | Name (search in Chinese) | Purpose | Tools |
|----------|------|------|----------|
| `docx:document` | 查看、评论、编辑和管理文档 | Read/append Feishu docs | `feishu_read_doc`, `feishu_append_doc` |
| `drive:drive` | 查看、评论、编辑和管理云空间文件 | Search Feishu cloud docs | `feishu_search_docs` |
| `bitable:app` | 查看、评论、编辑和管理多维表格 | Read/write Bitable records | `feishu_list_bitable_records`, `feishu_create_bitable_record` |

## Optional read-only alternatives

| Scope | Name | When to use |
|----------|------|------|
| `docx:document:readonly` | 查看文档 | Only need to read docs |
| `drive:drive:readonly` | 查看云空间文件 | Only need to search |
| `bitable:app:readonly` | 查看多维表格 | Only need read-only sync |

> The permission page searches by Chinese name ("文档", "云空间", "多维表格").
> The English identifiers above are API scopes — map them to the Chinese names when searching.

## How to enable

1. Open Platform → your app → left sidebar "Permissions" (权限管理)
2. Search each permission from the table above → "Enable" one by one
3. Left sidebar "Version & Release" (版本管理与发布) → create a version → fill in version number and notes
4. "Submit for release" → wait for admin approval (super admins can self-approve)
5. Credentials take effect after approval

## Security recommendations

- Follow least-privilege in production: if you only sync-read, don't enable write permissions
- Don't enable unrelated permissions like "Contacts", "Approval", "Attendance"
- Keep the App Secret in server-side environment variables only — never in code or frontend
- Periodically check "App usage" on the Open Platform for anomalous API calls

## Common permission-related errors

| Code | Meaning | Fix |
|--------|------|------|
| 99991663 | Permission not enabled for the app | Enable per the table above and publish a new version |
| 99991672 | App not published | Complete the version release |
| 1254065 | No document access | Check the doc is within the app's visible scope |
| 1310213 | Insufficient Bitable permission | Confirm the app is a collaborator on the Bitable |
