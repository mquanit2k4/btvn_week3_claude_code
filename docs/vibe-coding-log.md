# Vibe Coding Log

Prompts given to Claude Code CLI during the build phase.

## Step 1 — Explore: understand what nodes are needed

**Prompt:**
```
I want to build a daily standup bot in N8N that:
1. Runs every day at 9am (and can also be triggered manually via chat or webhook)
2. Fetches GitHub commits from the last 24 hours
3. Fetches Redmine issues assigned to me updated today
4. Reads today's Slack messages from my channels
5. Merges all sources and removes duplicates
6. Sends the merged activity to Claude to write a standup (Yesterday / Today / Blockers)
7. Posts the standup to a Slack DM or test channel
8. Persists memory across runs so Claude can reference previous standups

What N8N nodes do I need? What API endpoints should I call for GitHub and Redmine?
```

**What Claude answered (summary used for planning):**

Nodes needed:
- `n8n-nodes-base.scheduleTrigger` — daily 9am trigger
- `@n8n/n8n-nodes-langchain.chatTrigger` — manual runs via chat UI
- `n8n-nodes-base.webhook` — MCP entry point (Claude → N8N)
- `n8n-nodes-base.httpRequest` × 2 — GitHub API + Redmine API
- `n8n-nodes-base.slack` × 2 — Get Messages + Send Message
- `n8n-nodes-base.merge` — combine parallel data sources
- `n8n-nodes-base.code` — deduplicate + format activity string
- `n8n-nodes-claude-code-cli.claudeCodeCli` — call Claude via Docker
- `@n8n/n8n-nodes-langchain.memoryBufferWindow` — persist context
- `n8n-nodes-base.respondToWebhook` — return result for MCP caller

API endpoints:
- GitHub: `GET https://api.github.com/repos/{owner}/{repo}/commits?since={ISO}&per_page=20`
- Redmine: `GET https://{redmine}/issues.json?assigned_to_id=me&updated_on=>={YYYY-MM-DD}&key={API_KEY}`
- Slack: channel history via Slack node (resource: channel, operation: history)

**Used as-is or edited:** Used as foundation; added Merge node + Respond to Webhook node based on MCP requirement.

---

## Step 2 — Build: generate workflow JSON

**Prompt:**
```
Generate an N8N workflow JSON that:
1. Triggers on a schedule (daily 9am) AND via Chat Trigger AND via POST webhook at path /run-standup
2. Fetches GitHub commits from the last 24h via HTTP GET to api.github.com/repos/{owner}/{repo}/commits?since=...
3. Fetches Redmine issues assigned to me updated today via HTTP GET
4. Reads today's Slack messages from my channels using the Slack node
5. Merges all 3 sources in a Merge node (append mode), then formats in a Code node
6. Feeds the merged activity to a Claude Code CLI node with system prompt as standup assistant
7. Connects Window Buffer Memory (session: standup-quanvu, last 10 messages) to the Claude node
8. Posts standup to Slack DM/channel
9. Responds to the webhook with JSON { success: true, message: "✅ Standup posted." }
Use n8n-nodes-claude-code-cli for the Claude node. Use placeholder credentials.
```

**What Claude generated:** `workflows/daily-standup.json` — all 12 nodes wired with correct connections.

**Used as-is or edited:** Used as-is; placeholder credentials left for manual replacement.

---

## Step 3 — Refine: adjust Claude node output field

*(Fill in after testing — note which output field the Claude Code CLI node uses: `$json.response` or `$json.output` or other)*

| # | Prompt | What Claude generated | Used as-is or edited? |
|---|--------|-----------------------|----------------------|
| 1 | Explore: what nodes do I need? | Node list + API endpoints (see Step 1) | Used as planning foundation |
| 2 | Generate full standup workflow JSON | `workflows/daily-standup.json` | Used as-is |
| 3 | (add refinement prompts here as you iterate) | | |
