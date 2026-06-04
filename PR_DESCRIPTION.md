# [QuanVuMinh] Week 3 — N8N + Claude Code Exercise

## Week 3 — N8N + Claude Code Exercise

### Task path

- [x] **Default** — Smart Daily Standup Bot (N8N ↔ Claude both directions)
- [ ] **A** — My own team tool: _name the tool and workflow_
- [ ] **B** — Memory-first workflow: _describe the memory approach_

### Setup

- **N8N URL:** `http://localhost:5678`
- **Integration method used:**
  - [x] `n8n-nodes-claude-code-cli` production Docker stack (`docker/production/n8n-with-claude-code`)
  - [ ] n8n.cloud + alternative LLM (specify): ___
- **Docker auth completed:** [x] Yes — `claude login` succeeded in container

### Explore

- **First prompt to Claude Code about the workflow design:**
  > "I want to build a daily standup bot in N8N. What N8N nodes do I need? The bot should: trigger at 9am, fetch GitHub commits (last 24h), Redmine issues assigned to me updated today, today's Slack messages — then merge them, send to Claude Code CLI to generate a standup (Yesterday/Today/Blockers), and post to Slack. Also needs a webhook entry point so Claude can trigger it via MCP. What API endpoints should I use for GitHub and Redmine?"

- **N8N nodes you researched before building:**
  - `n8n-nodes-base.scheduleTrigger` — daily 9am trigger
  - `@n8n/n8n-nodes-langchain.chatTrigger` — manual runs via N8N chat UI
  - `n8n-nodes-base.webhook` — MCP webhook entry point
  - `n8n-nodes-base.httpRequest` — GitHub commits API + Redmine issues API
  - `n8n-nodes-base.slack` — Get channel history + Post message
  - `n8n-nodes-base.merge` (append mode) — combine 3 parallel data sources
  - `n8n-nodes-base.code` — deduplicate + format activity string
  - `n8n-nodes-claude-code-cli.claudeCodeCli` — call Claude via Docker exec
  - `@n8n/n8n-nodes-langchain.memoryBufferWindow` — persist context across runs
  - `n8n-nodes-base.respondToWebhook` — return JSON result to MCP caller

- **Required data sources connected** (check all that apply):
  - [x] GitHub — commits since 24h (`GET /repos/{owner}/{repo}/commits?since={ISO}`)
  - [x] Redmine — issues assigned to me updated today (`GET /issues.json?assigned_to_id=me&updated_on=>={date}`)
  - [x] Slack — messages from channels/DMs today (Slack node, resource: channel, operation: history)
- **Optional channels added** (check all that apply):
  - [ ] Gmail
  - [ ] Notion
  - [ ] Other: ___

_Full exploration notes: [docs/explore-notes.md](docs/explore-notes.md)_

### Vibe coding log

_Full log with prompts: [docs/vibe-coding-log.md](docs/vibe-coding-log.md)_

| Prompt | What Claude generated | Did you use it as-is or edit it? |
|--------|-----------------------|----------------------------------|
| "What N8N nodes do I need for a standup bot with GitHub + Redmine + Slack + MCP webhook?" | Node list + API endpoints (see explore-notes.md) | Used as planning foundation |
| "Generate full N8N standup workflow JSON with all nodes, placeholder credentials" | `workflows/daily-standup.json` — 12 nodes, all connections wired | Used as-is; replace `YOUR_*` placeholders before running |

### Build — Part 1 (N8N → Claude)

- **Workflow name in N8N:** `Daily Standup Bot`
- **Nodes used:**
  - Schedule Trigger (daily 9:00 AM)
  - Chat Trigger (manual runs)
  - HTTP Request — GitHub commits
  - HTTP Request — Redmine issues
  - Slack — Get Messages
  - Code Node (merge + dedupe)
  - Claude Code CLI Node
  - Window Buffer Memory
  - Slack — Send Message
- **Claude Code CLI node prompt:**
  - System: `You are a standup assistant. Summarize the provided activity into a concise daily standup.`
  - User: `Based on this activity log, write a standup update with three sections: Yesterday, Today, Blockers.\n\nActivity:\n{{ $json.activity }}`
- **Execution log result:** (fill: pass / fail)
- **Screenshot:** _(see docs/screenshots/)_

### Data sources — connection details

- **GitHub** — repo(s) fetched: `{owner}/{repo}` (fill yours), credentials used: Personal Access Token
- **Redmine** — base URL + API key configured: [ ] Yes / [ ] No
- **Slack** — channel(s) read: (fill), Slack credential configured: [ ] Yes / [ ] No
- **Gmail** (optional) — not used
- **Other optional channel** (optional) — not used

### Build — Part 2 (Claude → N8N via MCP)

- **MCP tool name configured:** `run_standup_workflow`
- **Test prompt you used in Claude:** `Run my standup for today`
- **Result:** Claude called the tool successfully? [ ] Yes / [ ] No
- **What Claude replied:** (fill)

### Memory verification

- **Session ID used:** `standup-quanvu`
- **Second run result** — did Claude reference previous standup? [ ] Yes / [ ] No
- **What Claude said about yesterday:** (fill)

### Default path — acceptance criteria

- [ ] 1. N8N running with Claude integration (screenshot attached)
- [ ] 2. Workflow executes with Claude Code CLI node (green execution log)
- [ ] 3. GitHub commits fetched and included in Claude's prompt
- [ ] 4. Redmine issues fetched and included in Claude's prompt
- [ ] 5. Slack messages fetched and included in Claude's prompt
- [ ] 6. (Bonus) Gmail or another optional channel also feeds data
- [ ] 7. MCP tool configured and callable from Claude
- [ ] 8. Standup summary generated from real data (not hardcoded)
- [ ] 9. Standup posted to your personal direct message or test channel
- [ ] 10. Memory persists across at least 2 runs
- [ ] 11. Both directions tested: N8N→Claude AND Claude→N8N

### Path A or B — my acceptance criteria

_Skip — Default path chosen._

### Reflection

- **What surprised you about N8N + Claude integration:** (fill)
- **Which direction felt more natural** (N8N calling Claude, or Claude calling N8N): (fill)
- **What I would still verify manually** (at least two items):
  1. (fill)
  2. (fill)
- **One thing I want to explore in Week 4:** (fill)

### 60-second share (for live session)

_My workflow: Daily standup bot that pulls GitHub/Redmine/Slack into Claude and posts a formatted standup | One integration win: (fill) | One thing I would still check by hand: (fill)_
