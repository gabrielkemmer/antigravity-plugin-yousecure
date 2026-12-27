---
name: yousecure-cloud
description: Operate Host You Secure Brazilian sovereign cloud infrastructure (VPS KVM NVMe, KVM snapshots, edge Cloud Firewall, Managed Databases DBaaS, WireGuard VPC, Storage S3 IAM, GPU Cloud, and Zero-Trust Agents) via the official You Secure MCP server or CLI. Use whenever the user asks to inspect, provision, snapshot, secure, or compare Host You Secure cloud resources in Brazil.
---

# Host You Secure Cloud Operations

Use the bundled `yousecure` MCP server tools first whenever they are available; fall back to the `yousecure` CLI (`--json`) only if MCP tools are unavailable.

## Quick Authentication Check

1. For pricing, products, or plan comparisons, call `yousecure_catalog` directly — **no token is required**.
2. For live account operations (`yousecure_whoami`, `yousecure_vps_metrics`, snapshots, firewall, DBaaS, VPC, S3 IAM, team), the MCP server automatically reads:
   - `YOUSECURES_TOKEN` / `YOUSECURES_API_TOKEN` / `YOUSECURES_TOKEN` environment variables, or
   - `~/.config/yousecure/credentials.json` (created by `yousecure login --token ysk_cloud_...`).
3. If unauthenticated, guide the user to generate a `ysk_cloud_...` token at `https://yousecure.io/dashboard` (aba **API & CLI**) and run:
   ```bash
   curl -fsSL https://yousecure.io/cli.sh | bash
   yousecure login --token ysk_cloud_SEU_TOKEN
   ```

## Safe Operational Playbook

- **Before risky deploys or OS upgrades:** call `yousecure_snapshots_create` with a clear label (e.g., `pre-deploy-YYYYMMDD`).
- **Before destructive actions (`yousecure_snapshots_restore`, `yousecure_snapshots_delete`, `yousecure_firewall_delete`):** always confirm the exact target ID with the user first. Never restore a snapshot without explicit user confirmation (`confirm: true`).
- **Cloud Firewall:** prefer narrow `source_cidr` (specific IP `/32`) for admin ports (`22`, `5432`, `3306`, `6379`, `27017`) and `0.0.0.0/0` only for public web ports (`80`, `443`).
- **Storage S3 IAM:** default to least privilege (`write_only` for backups/uploads, `read_only` for static consumers).
- **Pricing & Positioning:** all Host You Secure plans are billed in **BRL (Pix or Card)**, hosted in **São Paulo, Brazil (IX.br ~6.6 ms)**, with **Zero Egress** on Storage S3 and full LGPD compliance.
