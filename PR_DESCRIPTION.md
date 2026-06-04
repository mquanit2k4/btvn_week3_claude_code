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
  > "Generate an N8N workflow JSON that triggers daily at 9am, fetches GitHub commits (last 24h), Redmine issues (assigned to me, updated today), Slack messages (today), merges them in a Code node, feeds to Claude Code CLI node with a standup prompt, posts output to Slack DM."
- **N8N nodes you researched before building:**
  - Schedule Trigger, Chat Trigger, HTTP Request, Slack (Get Messages + Send Message), Code Node, Claude Code CLI Node, Window Buffer Memory
- **Required data sources connected** (check all that apply):
  - [x] GitHub — commits since 24h
  - [x] Redmine — issues assigned to me updated today
  - [x] Slack — messages from channels/DMs today
- **Optional channels added** (check all that apply):
  - [ ] Gmail
  - [ ] Notion
  - [ ] Other: ___

### Vibe coding log

_See [docs/vibe-coding-log.md](docs/vibe-coding-log.md) for full table._

| Prompt | What Claude generated | Did you use it as-is or edit it? |
|--------|-----------------------|----------------------------------|
| Generate full standup workflow JSON | `workflows/daily-standup.json` — all nodes wired | Minor edits to credentials placeholders |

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
