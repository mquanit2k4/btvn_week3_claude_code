# Week 3 — N8N + Claude Code Exercise

**Daily Standup AI Agent** — bidirectional integration between N8N and Claude Code.

## Two integration directions

| Direction | Flow |
|-----------|------|
| N8N → Claude | Schedule/Chat Trigger → GitHub + Redmine + Slack → Claude Code CLI node → Slack post |
| Claude → N8N | Claude calls MCP tool `run_standup_workflow` → N8N webhook → workflow runs |

## Setup

### Prerequisites
- Docker Desktop (WSL2 enabled on Windows)
- Claude team account
- N8N community node: `n8n-nodes-claude-code-cli`

### 1. Clone the Docker stack

```powershell
git clone https://github.com/ThomasTartrau/n8n-nodes-claude-code-cli.git
cd n8n-nodes-claude-code-cli/docker/production/n8n-with-claude-code
```

Edit `Dockerfile.claude-code` line 1:
```dockerfile
FROM debian:trixie-slim
```

```powershell
docker compose up -d --build
```

### 2. Authenticate Claude

```powershell
docker exec -it claude-code-runner claude login
```

### 3. Import workflow

In N8N (`http://localhost:5678`): **Workflow → Import from JSON** → select `workflows/daily-standup.json`.

Configure credentials for GitHub, Redmine, and Slack before running.

## File structure

```
workflows/
  daily-standup.json     # N8N workflow export
docs/
  setup-docker.md        # Docker setup log
  vibe-coding-log.md     # Prompts given to Claude Code during build
  screenshots/           # Canvas + execution log screenshots
PR_DESCRIPTION.md        # Filled PR template (Step 6)
```
