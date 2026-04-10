# OpenClaw Setup Guide (macOS)

Personal AI chief of staff — connected to WhatsApp, Gmail, Google Calendar, and the web.

---

## Prerequisites

- macOS with Homebrew installed
- Node.js v22+
- Anthropic API key → [console.anthropic.com](https://console.anthropic.com)
- xAI (Grok) API key → [console.x.ai](https://console.x.ai)
- Maton API key → [maton.ai](https://maton.ai)

---

## Step 1 — Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git
```

Fix PATH after install:

```bash
echo 'export PATH="/Users/$USER/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
openclaw --version
```

---

## Step 2 — Onboard (Local Mode)

```bash
openclaw onboard --mode local
```

Follow the wizard with these choices:

| Prompt | Choice |
|--------|--------|
| Security warning | Yes |
| Setup mode | Manual |
| Workspace directory | Press Enter (default) |
| Model/auth provider | Anthropic |
| Anthropic auth method | API key |
| Enter API key | Paste your `sk-ant-...` key |
| Default model | `anthropic/claude-haiku-4-5` |
| Gateway port | 18789 (default) |
| Gateway bind | Loopback |
| Gateway auth | Token |
| Tailscale | Off |
| Token | Press Enter (auto-generate) |
| Configure channels now? | Yes |
| Select channel | WhatsApp |
| Link WhatsApp now (QR)? | Yes — scan QR from phone |
| Your WhatsApp number | Your number e.g. `+91XXXXXXXXXX` |
| Select channel (again) | Finished |
| Search provider | Grok (xAI) |
| xAI API key | Paste your xAI key |
| x_search | Skip for now |
| Configure skills | No |
| Hooks | Skip |
| Install gateway service | Yes |
| How to hatch bot | Open the Web UI |

---

## Step 3 — Verify Gateway is Running

```bash
openclaw doctor
```

Expected:
- ✅ WhatsApp: linked
- ✅ Gateway: running
- ✅ No errors

Dashboard URL: `http://127.0.0.1:18789`

---

## Step 4 — Install Gmail & Google Calendar Skills

```bash
openclaw skills install gmail
openclaw skills install google-calendar
```

Verify installation:

```bash
openclaw skills list
# gmail and google-calendar should show as ✓ ready
```

---

## Step 5 — Connect Gmail via Maton

The Gmail and Google Calendar skills use [Maton](https://maton.ai) as an OAuth proxy.

### 5a — Get Maton API Key

1. Sign up at [maton.ai](https://maton.ai)
2. Go to [maton.ai/settings](https://maton.ai/settings)
3. Copy your API key

### 5b — Connect Google Account

1. Go to [maton.ai/connections](https://maton.ai/connections)
2. Click **+** → select **Google Mail** → complete Google OAuth (grant full permissions)
3. Repeat for **Google Calendar**
4. Both should show **Active** status

### 5c — Set Maton API Key in Shell

```bash
echo 'export MATON_API_KEY="your-maton-api-key-here"' >> ~/.zshrc
source ~/.zshrc
echo $MATON_API_KEY  # verify it printed correctly
```

### 5d — Inject Key into LaunchAgent

The gateway runs as a background service and doesn't inherit shell env vars, so inject directly:

```bash
/usr/libexec/PlistBuddy -c "Add :EnvironmentVariables dict" \
  ~/Library/LaunchAgents/ai.openclaw.gateway.plist 2>/dev/null

/usr/libexec/PlistBuddy -c \
  "Add :EnvironmentVariables:MATON_API_KEY string your-maton-api-key-here" \
  ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### 5e — Restart Gateway

```bash
openclaw gateway start
```

### 5f — Test Gmail Connection

```bash
curl -s -w "\nHTTP Status: %{http_code}\n" \
  -H "Authorization: Bearer $MATON_API_KEY" \
  "https://gateway.maton.ai/google-mail/gmail/v1/users/me/profile"
```

Expected: `HTTP Status: 200` with your Gmail address in the response.

---

## Step 6 — Disable Memory Search (Optional)

Avoids repeated warnings if you don't have an OpenAI/Gemini key:

```bash
openclaw config set agents.defaults.memorySearch.enabled false
```

---

## What's Connected

| Service | Status |
|---------|--------|
| WhatsApp | ✅ Via QR link |
| Gmail | ✅ Via Maton OAuth |
| Google Calendar | ✅ Via Maton OAuth |
| Web Search | ✅ Grok xAI |
| AI Model | ✅ Claude Haiku 4.5 |

---

## Usage Examples

### Via Web UI (`http://127.0.0.1:18789`)
- Email triage — priority / non-priority classification
- Calendar sync and conflict detection
- Draft reply suggestions
- Action item extraction
- End of day summary

### Via WhatsApp
```
"Show my latest unread emails"
"Any meeting invites today?"
"Summarise AI news from today"
"What's on my calendar this week?"
```

### Via Terminal (TUI)
```bash
openclaw tui
```
Use plain English prompts to build dashboards, automate workflows, or query your data.

---

## Troubleshooting

**Dashboard not opening**
```bash
openclaw gateway start
# then open http://127.0.0.1:18789
```

**Config invalid after editing**
```bash
cp ~/.openclaw/openclaw.json.bak ~/.openclaw/openclaw.json
openclaw gateway start
```

**Gmail 403 Insufficient Scopes**
- Go to [maton.ai/connections](https://maton.ai/connections)
- Delete existing Gmail connection
- Reconnect and grant full permissions during OAuth

**Maton API key not found**
- Check: `echo $MATON_API_KEY`
- If empty: `source ~/.zshrc`
- Re-inject into LaunchAgent (Step 5d) and restart gateway

---

## Key File Locations

| File | Path |
|------|------|
| Main config | `~/.openclaw/openclaw.json` |
| Config backup | `~/.openclaw/openclaw.json.bak` |
| Gateway logs | `~/.openclaw/logs/gateway.log` |
| Skills directory | `~/.openclaw/workspace/skills/` |
| WhatsApp credentials | `~/.openclaw/credentials/whatsapp/` |
| LaunchAgent plist | `~/Library/LaunchAgents/ai.openclaw.gateway.plist` |

---

## Useful Commands

```bash
openclaw doctor              # health check
openclaw gateway start       # start/restart gateway
openclaw skills list         # list all skills and status
openclaw skills info gmail   # inspect a specific skill
openclaw skills install <name>  # install a skill from ClawHub
openclaw update --restart    # update OpenClaw to latest
```

---

> OpenClaw is a hobby project in beta. Review security docs before exposing to the internet: [docs.openclaw.ai/security](https://docs.openclaw.ai/security)
