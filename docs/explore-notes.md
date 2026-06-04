# Explore Notes — N8N Nodes & API Endpoints

## N8N nodes mapped to each workflow step

| Step | Node type | Key parameters |
|------|-----------|----------------|
| Schedule trigger | `n8n-nodes-base.scheduleTrigger` v1.2 | `triggerAtHour: 9` |
| Chat trigger (manual) | `@n8n/n8n-nodes-langchain.chatTrigger` v1.1 | `public: false` |
| MCP webhook entry | `n8n-nodes-base.webhook` v2 | `path: run-standup`, `responseMode: responseNode` |
| GitHub commits | `n8n-nodes-base.httpRequest` v4.2 | See endpoint below |
| Redmine issues | `n8n-nodes-base.httpRequest` v4.2 | See endpoint below |
| Slack get messages | `n8n-nodes-base.slack` v2.3 | `resource: channel`, `operation: history` |
| Merge 3 sources | `n8n-nodes-base.merge` v3 | `mode: append` |
| Format activity | `n8n-nodes-base.code` v2 | `mode: runOnceForAllItems` |
| Claude standup | `n8n-nodes-claude-code-cli.claudeCodeCli` v1 | `sessionId: standup-quanvu` |
| Window memory | `@n8n/n8n-nodes-langchain.memoryBufferWindow` v1.3 | `contextWindowLength: 10` |
| Post to Slack | `n8n-nodes-base.slack` v2.3 | `resource: message`, `operation: post` |
| Respond to webhook | `n8n-nodes-base.respondToWebhook` v1.1 | `respondWith: json` |

## API endpoints

### GitHub — commits since 24h

```
GET https://api.github.com/repos/{OWNER}/{REPO}/commits
  ?since={ISO_TIMESTAMP_24H_AGO}
  &per_page=20

Headers:
  Authorization: Bearer {GITHUB_PAT}
  Accept: application/vnd.github.v3+json

N8N expression for `since`:
  {{ $now.minus({hours: 24}).toISO() }}

Response shape:
  [ { sha, commit: { message, author: { name } }, ... }, ... ]
```

### Redmine — issues assigned to me updated today

```
GET https://{REDMINE_URL}/issues.json
  ?assigned_to_id=me
  &updated_on=>={TODAY_DATE}
  &key={REDMINE_API_KEY}
  &limit=25

N8N expression for `updated_on` value:
  >={{ $now.format('yyyy-MM-dd') }}

Response shape:
  { issues: [ { id, subject, status: { name }, project: { name }, ... } ] }
```

### Slack — messages from a channel today

```
Node: Slack (n8n-nodes-base.slack)
  Resource: channel
  Operation: history
  Channel ID: {SLACK_CHANNEL_ID}
  Oldest: {{ String(Math.floor(new Date(new Date().setHours(0,0,0,0)).getTime() / 1000)) }}
  Limit: 20

Response shape:
  { messages: [ { ts, text, user, bot_id?, ... } ] }
  (filter out bot_id to exclude bot messages)
```

## Claude Code CLI node — credential setup

```
Connection mode: Docker
Container name:  claude-code-runner
Container identifier: name
(no API key required — uses the logged-in team session)
```

## MCP webhook URL (for Part 2)

After activating the workflow in N8N:

```
POST http://localhost:5678/webhook/run-standup
Content-Type: application/json
Body: {}
```

To expose as MCP tool `run_standup_workflow`, configure this URL in the N8N MCP connector settings.

## Window Buffer Memory — session persistence

- Session ID: `standup-quanvu` (fixed → persists across runs)
- Context window: 10 messages
- Memory type: Window Buffer Memory (in-process, no external DB needed)

To test memory on second run, after the first run ask inside N8N chat:
> "What did I report yesterday?"

Claude should reference the previous standup from the buffer.
