Skip to content
Search our news articles, tutorials, and books


Menu
Profile
AI-Augmented Junior Dev Course
Week 3 - N8N + Claude Code Exercise
Week 3 - N8N + Claude Code Exercise
Exercise 3: Build a Daily Standup AI Agent with N8N and Claude Code
Practice the full agent design → build → connect → test workflow from Week 3 — on a real automation task, with two real integration patterns. You will wire N8N to call Claude Code CLI, and configure Claude to call N8N back via MCP, then submit a pull request that documents both directions.

Plan for about 2 hours. Work individually, then share a 60-second insight with your group.

The two integration directions you will build
Week 3 taught that Claude and N8N can orchestrate each other. This exercise exercises both directions on a single real feature:

Direction 1 — N8N → Claude
[Schedule / Chat Trigger] → [Fetch GitHub + Redmine + Slack (+ optional channels)] → [Claude Code CLI node] → [Post standup]

Direction 2 — Claude → N8N
[claude.ai / Claude Code CLI] → MCP tool: run_standup_workflow → [N8N webhook] → workflow runs
Step 0 — Set up N8N with Claude Code CLI (~20 min)
This step configures N8N so it can call Claude using your team plan (no API key needed).

1. Clone and start the Docker stack

The repo has two Docker variants. Use the production stack — it has persistent Claude session storage and a healthcheck so n8n waits for Claude Code to be ready.

git clone https://github.com/ThomasTartrau/n8n-nodes-claude-code-cli.git
cd n8n-nodes-claude-code-cli/docker/production/n8n-with-claude-code
Before building, open Dockerfile.claude-code and change the first line to use debian:trixie-slim (the default bookworm-slim has a GPG signature issue on some Docker Desktop versions):

FROM debian:trixie-slim
Then start the stack:

docker compose up -d --build
This starts two containers: n8n (on port 5678) and claude-code-runner.

2. Authenticate Claude with your team account (one-time)

docker exec -it claude-code-runner claude login
# Opens a browser → log in with your company Claude account
3. Install and configure the community node in N8N

Open http://localhost:5678, go to Settings (bottom-left gear icon) → Community Nodes → Install, and enter:

n8n-nodes-claude-code-cli
After installation, configure credentials so the node talks to your authenticated claude-code-runner container (no API key needed — it uses docker exec):

In any workflow, add the Claude Code node
Click Credentials → Create New
Set Connection mode to Docker
Set Container name to claude-code-runner
Set Container identifier to name
Save — the node will now call Claude via docker exec claude-code-runner claude ..., using the team account you logged in to in Step 2
Verify the node appears when you search "Claude Code" in the node panel.

Alternative — no Docker: If you cannot run Docker locally, use n8n.cloud free trial with any available LLM node (Gemini free tier, OpenAI, or Ollama). Document which alternative you chose in your PR.

Step 1 — Pick your task path
Choose one path and state it at the top of your PR description:

Path	Choose if…
Default — Smart Daily Standup Bot (recommended)	Build the two-direction standup agent described below
A — Your own team tool	Connect N8N to Redmine, Notion, or another tool your team uses, add Claude reasoning, then expose it as an MCP tool
B — Memory-first workflow	Build any N8N workflow that uses persistent memory (Window Buffer Memory or Supabase vector store from Day 7) and connect it to Claude via MCP
All paths: same two-direction goal (N8N→Claude and Claude→N8N), same PR template.

Path A or B: write 3–5 acceptance criteria before you build; one focused workflow with end-to-end verification.

Step 2 — Part 1: Build the standup workflow (N8N → Claude)
Build this workflow in N8N (import Claude-generated JSON or build node-by-node):

┌──────────────────────────────────────────────────────────────────────┐
│  N8N Canvas                                                          │
│                                                                      │
│  [⏰ Schedule Trigger]   or   [💬 Chat Trigger]                      │
│       Daily at 9:00 AM           (for manual runs)                   │
│               │                                                      │
│               ▼                                                      │
│  ── Required sources ──────────────────────────────────────────      │
│  [🌐 GitHub]    [🌐 Redmine]    [💬 Slack]                           │
│  GET commits    GET issues      Read Messages node                   │
│  since 24h      assigned today  from channels today                  │
│  ── Optional sources (* add any that fit your workflow) ──────       │
│  [📧 Gmail]*              [Notion]*          [Other]*                │
│  GET emails               pages              …                       │
│       │                       │                  │                   │
│       └───────────────────────┴──────────────────┘                  │
│                               │                                      │
│                               ▼                                      │
│          [📋 Code Node: merge & format]                              │
│            deduplicate, build activity string                        │
│                               │                                      │
│                               ▼                                      │
│          [🤖 Claude Code CLI Node]                                   │
│            System: "You are a standup assistant."                    │
│            Prompt: "Based on this activity, write a                  │
│            standup: Yesterday / Today / Blockers"                    │
│                               │                                      │
│                               ▼                                      │
│          [🧠 Window Buffer Memory]                                   │
│            Last messages: 10   (persists across runs)                │
│                               │                                      │
│                               ▼                                      │
│          [📨 Slack: Send Message]                                    │
│            Post standup to your personal DM or test channel          │
└──────────────────────────────────────────────────────────────────────┘
Vibe-code the workflow JSON with Claude Code CLI:

Open your local Claude Code CLI and prompt it to generate the N8N workflow:

Prompt example:
"Generate an N8N workflow JSON that:
1. Triggers on a schedule (daily 9am)
2. Fetches GitHub commits from the last 24h via HTTP GET
3. Fetches Redmine issues assigned to me updated today via HTTP GET
4. Reads today's Slack messages from my channels using the Slack node
5. (Optional) Reads Gmail messages received today via the Gmail node
6. Merges all results in a Code node and removes duplicates
7. Feeds the merged activity to a Claude Code CLI node with a standup prompt
8. Posts the standup output to your personal direct message or your test channel
Use n8n-nodes-claude-code-cli for the Claude node."
Import the generated JSON into N8N via Workflow → Import from JSON.

Expected Claude output (inside the workflow):

📋 Daily Standup — 2026-05-22

Yesterday:
• Merged PR #42: Fix login timeout
• Reviewed and approved #99405 design doc

Today:
• Start coding phase for #99410
• Review team PR #45

Blockers:
• Waiting for approval from Thanh-san
Data sources:

Source	Required	N8N node / API endpoint
GitHub	✅ Yes	HTTP Request → GET /repos/{owner}/{repo}/commits?since={yesterday_iso}
Redmine	✅ Yes	HTTP Request → GET /issues.json?assigned_to_id=me&updated_on=>={today}
Slack	✅ Yes	Slack node → Get Messages (channel or DM, filter by today's date)
Gmail	Optional	Gmail node → Get Messages (filter after:{yesterday} or by label)
Other (Notion, …)	Optional	Add any N8N node for a tool your team uses
Manual input	Fallback	Chat Trigger — type activities into the N8N chat UI
Step 3 — Part 2: Expose the workflow as an MCP tool (Claude → N8N)
Make the standup workflow callable from claude.ai or Claude Code CLI without opening N8N.

1. Enable the N8N MCP connector

In N8N, install and configure the N8N MCP connector:

Create a Webhook Trigger node at the start of your workflow as the MCP entry point
In the connector settings, expose it as tool name: run_standup_workflow
2. Test from Claude

In claude.ai (connected to N8N via MCP) or Claude Code CLI with MCP configured, type:

"Run my standup for today"
Expected: Claude calls run_standup_workflow → N8N fires the workflow → returns "✅ Standup posted to your personal direct message or test channel."

MCP flow:

You: "Run my standup for today"
          │
          ▼
Claude calls: run_standup_workflow()
          │
          ▼
N8N webhook trigger → workflow runs → Slack message sent to you
          │
          ▼
Claude replies: "Done. Standup posted to your personal DM or test channel ✅"
Step 4 — Add memory
Confirm that the Window Buffer Memory node in your workflow persists context across runs:

Run the workflow twice (today and tomorrow, or manually trigger twice with different data).
On the second run, ask Claude (inside N8N): "What did I report yesterday?"
Claude should reference the previous standup stored in memory.
Memory configuration in the Claude Code CLI node:

Memory type: Window Buffer Memory
Session ID: standup-{your-name} (fixed, so it persists)
Context window: last 10 messages
Step 5 — Phased workflow (all paths)
Phase	What to do	Tool
Explore	Read N8N docs, understand available nodes, map data sources	Claude Code CLI: ask "what nodes do I need?"
Plan	Sketch the workflow canvas before building; define acceptance criteria	Claude Code CLI Plan Mode (Shift+Tab)
Build	Wire nodes, import vibe-coded JSON, configure credentials	Claude Code CLI: generate + refine workflow JSON
Test	Execute workflow, check your personal DM or test channel for the standup, verify MCP call works	N8N execution log (green = pass)
Step 6 — Open a pull request
Push your branch (or use your own repo for the workflow JSON export).
Set the PR title to: [FirstNameLastName] Week 3 — N8N + Claude Code Exercise
Example: [hoangnvh] Week 3 — N8N + Claude Code Exercise
Paste the template below into the PR description and fill in every section.
Include a screenshot of your N8N canvas showing the completed workflow.
PR description template
Copy everything inside the box into your PR description:

## Week 3 — N8N + Claude Code Exercise

### Task path

- [ ] **Default** — Smart Daily Standup Bot (N8N ↔ Claude both directions)
- [ ] **A** — My own team tool: _name the tool and workflow_
- [ ] **B** — Memory-first workflow: _describe the memory approach_

### Setup

- **N8N URL:** (local `http://localhost:5678` or cloud URL)
- **Integration method used:**
  - [ ] `n8n-nodes-claude-code-cli` production Docker stack (`docker/production/n8n-with-claude-code`)
  - [ ] n8n.cloud + alternative LLM (specify): ___
- **Docker auth completed:** [ ] Yes — `claude login` succeeded in container

### Explore

- **First prompt to Claude Code about the workflow design:**
- **N8N nodes you researched before building:**
- **Required data sources connected** (check all that apply):
  - [ ] GitHub — commits since 24h
  - [ ] Redmine — issues assigned to me updated today
  - [ ] Slack — messages from channels/DMs today
- **Optional channels added** (check all that apply):
  - [ ] Gmail
  - [ ] Notion
  - [ ] Other: ___

### Vibe coding log

_Document the prompts you gave Claude Code to generate/refine the workflow, and what it produced._

| Prompt | What Claude generated | Did you use it as-is or edit it? |
|--------|-----------------------|----------------------------------|
|        |                       |                                  |
|        |                       |                                  |

### Build — Part 1 (N8N → Claude)

- **Workflow name in N8N:**
- **Nodes used** (list each node type):
- **Claude Code CLI node prompt** (paste the system prompt + user prompt):
- **Execution log result:** pass / fail
- **Screenshot:** _(attach N8N canvas screenshot)_

### Data sources — connection details

- **GitHub** — repo(s) fetched: `{owner}/{repo}`, credentials used: ___
- **Redmine** — base URL + API key configured: [ ] Yes / [ ] No
- **Slack** — channel(s) read: ___, Slack credential configured: [ ] Yes / [ ] No
- **Gmail** (optional) — filter used (label / date): ___
- **Other optional channel** (optional) — tool name + N8N node used: ___

### Build — Part 2 (Claude → N8N via MCP)

- **MCP tool name configured:** `run_standup_workflow`
- **Test prompt you used in Claude:**
- **Result:** Claude called the tool successfully? [ ] Yes / [ ] No
- **What Claude replied:**

### Memory verification

- **Session ID used:**
- **Second run result** — did Claude reference previous standup? [ ] Yes / [ ] No
- **What Claude said about yesterday:**

### Default path — acceptance criteria

_Check all that apply. Skip for Path A or B._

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

_Write 3–5 bullets for your own task. Skip if you chose Default._

1.
2.
3.

### Reflection

- **What surprised you about N8N + Claude integration:**
- **Which direction felt more natural** (N8N calling Claude, or Claude calling N8N):
- **What I would still verify manually** (at least two items):
- **One thing I want to explore in Week 4:**

### 60-second share (for live session)

_One sentence each: my workflow | one integration win | one thing I would still check by hand_
Deliverable checklist
By the end of the session you should have:

A pull request with the filled-in template above, including a screenshot of your N8N canvas.
Both integration directions working: N8N calling Claude and Claude calling N8N via MCP.
A 60-second share ready: your workflow, one integration win, and one thing you would still verify manually.
Assignment

Complete the exercise for your chosen path (Default, A, or B). Open a pull request using the PR template in Step 6, with title [FirstNameLastName] Week 3 — N8N + Claude Code Exercise, and submit the PR URL where your course collects work. Be ready to share your one-minute insight at the next live session.

Please complete the assignment
Submit
Ask for Help
Navigated to Week 3 - N8N + Claude Code Exercise