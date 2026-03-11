# Stakpak Documentation Corpus

> Sources: stakpak-docs (GitBook), stakpak-api (OpenAPI)
> Last updated: 2026-03-11

---

## Quick Reference

Common lookups:

- **Installation** `stakpak-docs:get-started/install-stakpak` - Install on Linux, macOS, or Windows
- **Configuration** `stakpak-docs:get-started/configure-stakpak` - Cloud, OSS, and custom model setup
- **Rulebooks** `stakpak-docs:how-it-works/rulebooks` - Teach Stakpak your team's workflows
- **MCP Server** `stakpak-docs:api/mcp-server` - Integration for Terraform, K8s, GitHub Actions

---

## Get Started

*Installation, setup, and initial configuration*

- **Introduction** `stakpak-docs:` - Open-source DevOps agent built in Rust for securing, deploying, and maintaining production-ready infrastructure; features sessions, rulebooks, memory, Slack integration, Warden guardrails
  Keywords: `intro`, `overview`, `what is stakpak`, `rust`, `devops agent`

- **Comparison** `stakpak-docs:get-started/comparison` - Stakpak vs ChatGPT/Gemini/Claude/Copilot (execution vs explanation); vs coding agents (ops tasks, global playbooks, async, secure by design)
  Keywords: `compare`, `vs`, `chatgpt`, `copilot`, `gemini`, `claude`, `difference`, `coding agent`

- **Install Stakpak** `stakpak-docs:get-started/install-stakpak` - Installation instructions hub
  Keywords: `install`, `setup`, `download`

- **Installation on Linux** `stakpak-docs:get-started/install-stakpak/installation-on-linux` - `curl -sSL https://stakpak.dev/install.sh | sh`; supports Cloud, OSS, Hybrid, and BYOM configuration
  Keywords: `linux`, `ubuntu`, `debian`, `curl`

- **Installation on macOS** `stakpak-docs:get-started/install-stakpak/installation-on-macos` - macOS installation steps
  Keywords: `mac`, `macos`, `brew`, `homebrew`

- **Installation on Windows** `stakpak-docs:get-started/install-stakpak/installation-on-windows` - Windows installation steps
  Keywords: `windows`, `powershell`

- **OSS vs Cloud vs Enterprise** `stakpak-docs:get-started/oss-vs-cloud-vs-enterprise` - Feature comparison table: BYOK, shared rulebooks/sessions/memories, agent recovery, Warden with Cedar policies, context management
  Keywords: `pricing`, `editions`, `enterprise`, `oss`, `cloud`, `cedar`

- **Configure Stakpak** `stakpak-docs:get-started/configure-stakpak` - Configuration for Cloud, OSS, custom models, profiles, and hybrid providers; includes full TOML config sample with profile-based settings
  Keywords: `config`, `configure`, `api key`, `profiles`, `toml`, `config.toml`

---

## How It Works

*Core concepts and features*

### Rulebooks

- **Rulebooks Overview** `stakpak-docs:how-it-works/rulebooks` - Markdown SOPs that teach Stakpak your team's workflows; official vs custom rulebooks; toggle with CTRL+K or config.toml; disable official with `stakpak --disable-official-rulebooks`
  Keywords: `rulebook`, `sop`, `procedure`, `workflow`, `standard`, `ctrl+k`

- **How to Write a Rulebook** `stakpak-docs:how-it-works/rulebooks/how-to-write-a-rulebook` - Create via website or CLI (`stakpak rb apply`); YAML frontmatter with URI, description, tags; markdown content
  Keywords: `write`, `create`, `custom rulebook`, `rb apply`, `uri`

- **Dockerization Rulebook** `stakpak-docs:how-it-works/rulebooks/dockerization` - Official rulebook for containerizing applications
  Keywords: `docker`, `dockerfile`, `container`

- **Infrastructure Cost Estimation** `stakpak-docs:how-it-works/rulebooks/infrastructure-cost-estimation` - Rulebook for estimating cloud costs
  Keywords: `cost`, `estimate`, `pricing`, `cloud cost`

- **Infrastructure Software Upgrades** `stakpak-docs:how-it-works/rulebooks/infrastructure-software-upgrades` - Rulebook for upgrading infrastructure software
  Keywords: `upgrade`, `update`, `version`

- **Simple Deployment on VM** `stakpak-docs:how-it-works/rulebooks/simple-deployment-on-vm` - Rulebook for VM deployments
  Keywords: `vm`, `virtual machine`, `deploy`

- **Migrating Bitnami to Bitnami Legacy** `stakpak-docs:how-it-works/rulebooks/migrating-bitnami-to-bitnami-legacy` - Migration from `docker.io/bitnami/` to `docker.io/bitnamilegacy/` before Aug 28, 2025 deadline; Broadcom licensing changes
  Keywords: `bitnami`, `migrate`, `helm`, `broadcom`, `legacy`

- **Next.js AWS Deployment Options** `stakpak-docs:how-it-works/rulebooks/nextjs-aws-deployment-options-comparison` - *(Page returned 404 — may have been removed or relocated)*
  Keywords: `nextjs`, `next.js`, `aws`, `deployment`

### Agent Features

- **Memory** `stakpak-docs:how-it-works/memory` - Auto-learned knowledge blocks from sessions; use /memorize to capture insights; accessible via dashboard
  Keywords: `memory`, `memorize`, `learn`, `knowledge`, `remember`

- **Agent Sessions** `stakpak-docs:how-it-works/agent-sessions` - Review and audit agent interactions; view via dashboard or /sessions command; includes decision checkpoints and action trails
  Keywords: `session`, `sessions`, `audit`, `history`, `review`

- **Shell Mode** `stakpak-docs:how-it-works/shell-mode` - Interactive terminal for commands requiring user input (sudo, passwords, confirmations); activate with $
  Keywords: `shell`, `terminal`, `interactive`, `sudo`, `password`

- **Warden Guardrails** `stakpak-docs:how-it-works/warden-guardrails` - Deterministic policy enforcer; run with `stakpak warden`; supports mounting config and credentials as read-only volumes in sandbox
  Keywords: `warden`, `guardrail`, `security`, `policy`, `block`, `protect`, `sandbox`

- **Handling Secrets** `stakpak-docs:how-it-works/handling-secrets` - Dynamic runtime secret substitution; secure password generation; privacy mode (`--privacy-mode`) for redacting IPs and account IDs; disable with `--disable-secret-redaction`
  Keywords: `secret`, `secrets`, `password`, `redact`, `privacy`, `privacy-mode`

### Collaboration & Integrations

- **Productivity Dashboard** `stakpak-docs:how-it-works/productivity-dashboard` - Visualize impact: time saved, sessions completed, task breakdowns, trends
  Keywords: `dashboard`, `stats`, `productivity`, `metrics`, `analytics`

- **Slack Integration** `stakpak-docs:how-it-works/slack-integration` - Connect GitHub and Slack for cloud cost monitoring, incident investigation, and DevOps automation; requires GitHub Actions Runners setup
  Keywords: `slack`, `bot`, `integration`, `notification`, `runner`

- **Profiles** `stakpak-docs:how-it-works/profiles` - Save and switch between multiple configurations; create with `stakpak config`; switch with Ctrl+K; edit `~/.stakpak/config.toml`
  Keywords: `profile`, `profiles`, `switch`, `environment`, `stakpak config`

- **Agent Client Protocol (ACP)** `stakpak-docs:how-it-works/agent-client-protocol-acp` - Standardized protocol for AI agent integration with editors like Zed; enables real-time chat, code analysis, tool execution
  Keywords: `acp`, `protocol`, `zed`, `editor`, `ide`

---

## Tutorials

*Step-by-step guides for common tasks*

- **Containerize a Python App** `stakpak-docs:tutorial/containerize-a-python-app` - Analyze dependencies, generate production Dockerfile, test containerized app
  Keywords: `python`, `container`, `docker`, `tutorial`

- **Load Test to Optimize Cloud Costs** `stakpak-docs:tutorial/load-test-to-optimize-cloud-costs` - Conduct load tests measuring performance and costs; identify over-provisioned resources
  Keywords: `load test`, `performance`, `cost`, `optimize`

- **Migrate PostgreSQL Bitnami to Legacy on EKS** `stakpak-docs:tutorial/migrate-postgresql-from-bitnami-to-bitnami-legacy-on-amazon-eks` - Step-by-step PostgreSQL migration on Kubernetes
  Keywords: `postgresql`, `postgres`, `eks`, `kubernetes`, `migrate`

- **Free TLS with Caddy on EC2** `stakpak-docs:tutorial/free-tls-with-caddy-web-server-on-aws-ec2-with-lets-encrypt` - Set up Caddy with automatic Let's Encrypt certificates on AWS
  Keywords: `caddy`, `tls`, `ssl`, `letsencrypt`, `ec2`

- **Migrate from NGINX to Caddy** `stakpak-docs:tutorial/migrate-from-nginx-to-caddy` - Zero-downtime migration using ALB; automatic HTTPS replaces manual Certbot
  Keywords: `nginx`, `caddy`, `migrate`, `web server`, `alb`, `zero downtime`

- **Deploy OpenVPN Server on AWS** `stakpak-docs:tutorial/deploy-your-own-openvpn-server-on-aws` - Set up your own VPN server
  Keywords: `openvpn`, `vpn`, `aws`, `deploy`

- **Install Stakpak in Zed IDE** `stakpak-docs:tutorial/install-stakpak-in-zed-ide` - Configure Stakpak for use in Zed editor via ACP
  Keywords: `zed`, `ide`, `editor`, `install`

---

## API

*API access and integrations*

- **Manage API Keys** `stakpak-docs:api/manage-api-keys` - Create and manage Stakpak API keys
  Keywords: `api key`, `api`, `key`, `token`

- **API Docs** `stakpak-docs:api/api-docs` - *(Page returned 404 — may have been removed; use https://apiv2.stakpak.dev/docs directly)*
  Keywords: `api`, `rest`, `endpoint`, `reference`

- **MCP Server** `stakpak-docs:api/mcp-server` - Model Context Protocol server for Terraform, Kubernetes, GitHub Actions, Dockerfile integration; repo at github.com/stakpak/mcp
  Keywords: `mcp`, `model context protocol`, `terraform`, `kubernetes`, `github actions`

---

## REST API Reference

*Full REST API documentation at https://apiv2.stakpak.dev/docs*

**Authentication:** Bearer token via `Api Key` header (JWT) or cookie-based (`.idToken`)

### Account Management

- **GET /v1/account** `stakpak-api:/v1/account` - Retrieve authenticated user details
  Keywords: `account`, `user`, `profile`, `GET`

- **PATCH /v1/account** `stakpak-api:/v1/account` - Update user profile information
  Keywords: `account`, `update`, `profile`, `PATCH`

- **GET /v1/account/api-keys** `stakpak-api:/v1/account/api-keys` - List API keys
  Keywords: `api keys`, `list`, `GET`

- **POST /v1/account/api-keys** `stakpak-api:/v1/account/api-keys` - Create new API key
  Keywords: `api key`, `create`, `POST`

- **DELETE /v1/account/api-keys/{key_id}** `stakpak-api:/v1/account/api-keys/{key_id}` - Remove API key
  Keywords: `api key`, `delete`, `remove`, `DELETE`

- **GET /v1/account/invitations** `stakpak-api:/v1/account/invitations` - Fetch pending invitations
  Keywords: `invitations`, `pending`, `GET`

- **GET /v1/account/organizations** `stakpak-api:/v1/account/organizations` - List user's organizations
  Keywords: `organizations`, `list`, `GET`

### Agent Operations

- **GET /v1/agents/sessions** `stakpak-api:/v1/agents/sessions` - List agent sessions with filtering
  Keywords: `sessions`, `list`, `agent`, `GET`

- **GET /v1/agents/sessions/{session_id}** `stakpak-api:/v1/agents/sessions/{session_id}` - Retrieve specific session
  Keywords: `session`, `get`, `agent`, `GET`

- **GET /v1/agents/checkpoints/{checkpoint_id}** `stakpak-api:/v1/agents/checkpoints/{checkpoint_id}` - Get checkpoint details
  Keywords: `checkpoint`, `get`, `agent`, `GET`

- **POST /v1/agents/openai/v1/chat/completions** `stakpak-api:/v1/agents/openai/v1/chat/completions` - OpenAI-compatible chat endpoint
  Keywords: `openai`, `chat`, `completions`, `POST`

- **POST /v1/agents/requests/{request_id}/cancel** `stakpak-api:/v1/agents/requests/{request_id}/cancel` - Abort running request
  Keywords: `cancel`, `abort`, `request`, `POST`

- **GET /v1/agents/memories** `stakpak-api:/v1/agents/memories` - List stored agent memories
  Keywords: `memories`, `list`, `agent`, `GET`

- **POST /v1/agents/sessions/checkpoints/{checkpoint_id}/extract-memory** `stakpak-api:/v1/agents/sessions/checkpoints/{checkpoint_id}/extract-memory` - Extract memory from checkpoint
  Keywords: `memory`, `extract`, `checkpoint`, `POST`

### Infrastructure Code

- **POST /v1/commands/build_code_index** `stakpak-api:/v1/commands/build_code_index` - Index infrastructure blocks from source code
  Keywords: `code`, `index`, `infrastructure`, `POST`

### Knowledge Registry (Paks)

- **GET /v1/paks** `stakpak-api:/v1/paks` - List paks with sorting and filtering
  Keywords: `paks`, `list`, `registry`, `GET`

- **GET /v1/paks/search** `stakpak-api:/v1/paks/search` - Search paks by keyword or identifier
  Keywords: `paks`, `search`, `GET`

- **GET /v1/paks/content/{uri}** `stakpak-api:/v1/paks/content/{uri}` - Fetch pak file or directory content
  Keywords: `paks`, `content`, `get`, `GET`

### Rules Management

- **GET /v1/rules** `stakpak-api:/v1/rules` - List rule books
  Keywords: `rules`, `rulebooks`, `list`, `GET`

- **POST /v1/rules** `stakpak-api:/v1/rules` - Create/update rule book
  Keywords: `rules`, `create`, `update`, `POST`

- **POST /v1/rules/bulk** `stakpak-api:/v1/rules/bulk` - Batch create rule books
  Keywords: `rules`, `bulk`, `batch`, `POST`

- **GET /v1/rules/search** `stakpak-api:/v1/rules/search` - Search rules by keywords
  Keywords: `rules`, `search`, `GET`

- **GET /v1/rules/{uri}** `stakpak-api:/v1/rules/{uri}` - Get specific rule book
  Keywords: `rules`, `get`, `GET`

- **DELETE /v1/rules/{uri}** `stakpak-api:/v1/rules/{uri}` - Remove rule book
  Keywords: `rules`, `delete`, `DELETE`

### Memory System

- **GET /v1/memories** `stakpak-api:/v1/memories` - List memories
  Keywords: `memories`, `list`, `GET`

- **POST /v1/memories** `stakpak-api:/v1/memories` - Create/update memory
  Keywords: `memories`, `create`, `update`, `POST`

- **GET /v1/memories/{uri}** `stakpak-api:/v1/memories/{uri}` - Retrieve memory by URI
  Keywords: `memories`, `get`, `GET`

- **DELETE /v1/memories/{uri}** `stakpak-api:/v1/memories/{uri}` - Delete memory
  Keywords: `memories`, `delete`, `DELETE`

### Organizations

- **POST /v1/organizations** `stakpak-api:/v1/organizations` - Create organization
  Keywords: `organization`, `create`, `POST`

- **PATCH /v1/organizations/{org_name}** `stakpak-api:/v1/organizations/{org_name}` - Update organization
  Keywords: `organization`, `update`, `PATCH`

- **POST /v1/organizations/check-name** `stakpak-api:/v1/organizations/check-name` - Verify name availability
  Keywords: `organization`, `name`, `check`, `POST`

- **GET /v1/organizations/{org_name}/members** `stakpak-api:/v1/organizations/{org_name}/members` - List organization members
  Keywords: `organization`, `members`, `list`, `GET`

- **POST /v1/organizations/{org_name}/members** `stakpak-api:/v1/organizations/{org_name}/members` - Invite new member
  Keywords: `organization`, `invite`, `member`, `POST`

### Billing (V2)

- **GET /v2/{account}/billing** `stakpak-api:/v2/{account}/billing` - Get billing customer info
  Keywords: `billing`, `customer`, `GET`

- **POST /v2/{account}/billing/checkout** `stakpak-api:/v2/{account}/billing/checkout` - Create checkout session
  Keywords: `billing`, `checkout`, `POST`

- **POST /v2/{account}/billing/attach** `stakpak-api:/v2/{account}/billing/attach` - Attach product
  Keywords: `billing`, `attach`, `product`, `POST`

- **POST /v2/{account}/billing/cancel** `stakpak-api:/v2/{account}/billing/cancel` - Cancel product subscription
  Keywords: `billing`, `cancel`, `subscription`, `POST`

- **POST /v2/{account}/billing/portal** `stakpak-api:/v2/{account}/billing/portal` - Access billing portal
  Keywords: `billing`, `portal`, `POST`

### Runners (V2)

- **GET /v2/{account}/runners** `stakpak-api:/v2/{account}/runners` - List runners
  Keywords: `runners`, `list`, `GET`

- **POST /v2/{account}/runners** `stakpak-api:/v2/{account}/runners` - Create runner
  Keywords: `runners`, `create`, `POST`

- **GET /v2/{account}/runners/{machine_name}** `stakpak-api:/v2/{account}/runners/{machine_name}` - Get runner details
  Keywords: `runners`, `get`, `GET`

- **POST /v2/{account}/runners/{machine_name}/trigger** `stakpak-api:/v2/{account}/runners/{machine_name}/trigger` - Execute runner job
  Keywords: `runners`, `trigger`, `execute`, `POST`

- **POST /v2/{account}/runners/{machine_name}/upgrade** `stakpak-api:/v2/{account}/runners/{machine_name}/upgrade` - Update runner version
  Keywords: `runners`, `upgrade`, `POST`

---

## References

- **Security at Stakpak** `stakpak-docs:references/security-at-stakpak` - Security practices and policies
  Keywords: `security`, `compliance`, `privacy`

---

## Source Access

### GitBook Documentation (stakpak-docs)
```
https://stakpak.gitbook.io/docs/{relative_path}
```
Example: `stakpak-docs:how-it-works/rulebooks` → `https://stakpak.gitbook.io/docs/how-it-works/rulebooks`

### REST API Documentation (stakpak-api)
```
https://apiv2.stakpak.dev/docs
```
The API uses OpenAPI/Swagger. Navigate to the docs page and search for the endpoint path.
Example: `stakpak-api:/v1/rules` → Search for `/v1/rules` in the API docs
