# Host You Secure — Official Antigravity Plugin & MCP Server

Operate **Host You Secure** Brazilian sovereign cloud infrastructure directly from **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, and **Windsurf**.

- **Zero external dependencies** (pure Python 3 stdlib — no `pip` or `npm` required)
- **19 MCP tools**: Cloud catalog, account info, real-time VPS metrics, KVM 1-click snapshots, edge Cloud Firewall, Managed Databases (DBaaS), WireGuard VPC, Storage S3 IAM sub-keys, and Team RBAC
- **Shared auth with the official CLI**: authenticates automatically with `~/.config/yousecure/credentials.json` (`yousecure login`) or `YOUSECURES_TOKEN` / `YOUSECURES_API_TOKEN`

## 1-Line Install (Google Antigravity)

```bash
curl -fsSL https://yousecure.io/mcp.sh | bash
```

This installs the plugin into `~/.gemini/config/plugins/yousecure/` so Antigravity discovers it automatically.

## Authenticate (Optional — `yousecure_catalog` works without a token)

1. Generate a Cloud API token (`ysk_cloud_...`) at [https://yousecure.io/dashboard](https://yousecure.io/dashboard) (tab **API & CLI**).
2. Run:

```bash
curl -fsSL https://yousecure.io/cli.sh | bash
yousecure login --token ysk_cloud_YOUR_TOKEN
```

## Use in Claude Code, Cursor, or Windsurf

Add this entry to your MCP config (`~/.claude.json`, `.cursor/mcp.json`, or Windsurf `mcp_config.json`):

```json
{
  "mcpServers": {
    "yousecure": {
      "command": "python3",
      "args": ["/Users/YOUR_USER/.gemini/config/plugins/yousecure/scripts/yousecure-mcp"],
      "env": {
        "YOUSECURES_TOKEN": "ysk_cloud_YOUR_TOKEN"
      }
    }
  }
}
```

## Documentation

- MCP & Antigravity Plugin Docs: https://yousecure.io/docs/mcp
- Official CLI & REST API v1: https://yousecure.io/docs/cli
- Terraform Provider: https://yousecure.io/docs/terraform
- LLM Index: https://yousecure.io/llms.txt
