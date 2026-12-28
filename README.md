# MemBrain

**The cognitive layer for AI — self-hosted, free to run.**

LLMs generate language. MemBrain provides everything else a brain needs around them — memory, threat detection, judgment, routing, audit, isolation, and operator visibility — as one integrated system, not bolted-on plugins.

## Install (macOS)

```bash
curl -fsSL https://membrn.ai/install.sh | bash
```

**What it does:**
- Installs Docker Desktop (if needed)
- Pulls the pinned MemBrain engine image from `ghcr.io/mrpintcom/membrain`
- Starts the gateway, database, and cache
- Points your AI clients at MemBrain as an explicit proxy (`ANTHROPIC_BASE_URL=http://localhost:8001`)
- Opens the dashboard at <http://localhost:8001>

Prefer zero-config, system-wide interception instead of setting a base URL? Turn on the optional transparent proxy after install (see [How it works](#how-it-works)):

```bash
membrain enable transparent-proxy
```

**Requirements:** macOS 13 (Ventura) or later, and an Anthropic and/or OpenAI API key. (Linux is also supported by the installer; for servers and Kubernetes see the deployment docs.)

## What MemBrain does — the seven pillars

The community build is free to self-host. Features marked **★ Enterprise** require a licensed add-on.

| Pillar | What it covers |
|---|---|
| **Detection** | 25+ PII patterns, fail-closed under scanner errors. Optional ML NER (BERT-based) with hybrid regex + NER mode — **★ Enterprise**. |
| **Enforcement** | Six policy modes (`pass` / `log` / `alert` / `redact` / `block` / `confirm`) with per-project rules and human-in-the-loop approval. Tool-policy fnmatch globs with `allow` / `deny` / `approve` actions. |
| **Memory** | Knowledge store on pgvector with semantic search. Every captured entry lands pending and private; it takes explicit human approval and then an explicit owner share before teammates see it, with attribution. PII rescan on injection. |
| **Visibility** | Audit logging with a tamper-evident HMAC-SHA256 hash-chain, encrypted PII mapping, GDPR export and right-to-erasure, Prometheus `/metrics`. Verifying the hash-chain from the dashboard, compliance reports and the alert engine (webhook + Slack) — **★ Enterprise**. |
| **Routing** | Multi-provider (Anthropic, OpenAI, Claude CLI, Ollama, LiteLLM 100+ models), tier / cost / privacy-based routing, fallback chains, exact + semantic response caching. |
| **Coverage** | Application proxy (`/v1/messages`, `/v1/chat/completions`), plus an optional transparent-proxy add-on for `api.anthropic.com` on your own machine. Built-in team-brain MCP server (`/mcp/v1/team-brain`) for Claude Desktop / claude.ai. Built-in network proxy (TLS termination + SNI inspection) and governance of third-party MCP servers — **★ Enterprise**. |
| **Trust** | Multi-tenant isolation (per-project cache, MCP registry, audit, knowledge), RBAC, peppered API-key hashing, atomic key rotation. OIDC SSO + SCIM provisioning — **★ Enterprise**. |

## Commands

```
membrain status    - health check + container status
membrain logs      - view logs
membrain stop      - pause MemBrain
membrain start     - resume
membrain enable    - turn on an add-on (e.g. transparent-proxy)
membrain disable   - turn off an add-on
membrain addons    - list available add-ons and their state
membrain key create - mint an API key (first-run bootstrap for REQUIRE_AUTH=true)
membrain update    - pull the latest version
membrain uninstall - clean removal
```

## How it works

By default, MemBrain runs as an **explicit proxy**. The installer sets `ANTHROPIC_BASE_URL=http://localhost:8001`, so your AI clients send requests to MemBrain, which inspects, governs, logs, and forwards them to the real upstream. Your API key goes only to the AI provider you are calling, as it would without MemBrain; it is not sent to us.

For zero-config, system-wide coverage, enable the optional **transparent proxy**:

```bash
membrain enable transparent-proxy
```

It then:

1. Installs a **name-constrained** trusted CA on your Mac (scoped to `api.anthropic.com`; the CA private key is deleted right after it signs the leaf certificate)
2. Routes `api.anthropic.com` to localhost via `/etc/hosts`
3. Runs Caddy to terminate TLS and forward to the MemBrain gateway
4. Governs that traffic with no per-client configuration

Either way, inspection, logging and storage happen on your machine. The request itself, after any redaction your policy applies, still goes to the AI provider.

For server / Kubernetes deployments and the application-proxy and MCP-governance modes, see the deployment docs at <https://membrn.ai/docs/>.

## Editions

MemBrain ships in two editions. The community gateway — everything above except the **★ Enterprise** items — is free to self-host with no key and no account, and is what this installer pulls and runs. It is distributed as a prebuilt image: the gateway source is not public today, so "free" here means free to run, not open source. Enterprise add-ons (ML NER, OIDC SSO + SCIM, and other licensed capabilities) are packaged separately and activated with a license. This repository holds the installer, deploy manifests, the embedder sidecar and the Claude Code skills — those ARE Apache 2.0 and yours to read, fork and run. It is not the gateway source tree.

## Reporting issues

This is a distribution-only repository. Issues are intentionally disabled here. For bug reports, feature requests, and questions:

- Discussions: <https://github.com/mrpintcom/membrain-engine/discussions>
- Email <membrn.ai@gmail.com>

## License

This distribution repository — installer, deploy manifests, embedder sidecar and skills — is Apache 2.0. The community gateway ships as a free prebuilt image; its source is not published today, so it is free to run rather than open source. Enterprise add-ons are separately licensed.
