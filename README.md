# Content Genius Skill v2.0

AI-powered content creation and proposal generation system for [ContentGenius](https://app.cgenius.app). Generate blogs, social posts, emails, proposals, presentations, videos, and more — all from your AI coding agent.

This repository holds the `contentgenius` agent skill (in [`skills/contentgenius/`](skills/contentgenius/SKILL.md)). The skill was formerly named `cgenius` (repository `cgenius-skill`). It is maintained by Epsimo AI.

## Installation

```bash
npx skills add epsimoai/contentgenius
```

The `skills` CLI needs Node.js 22.20 or later.

### Claude Code

Install it as a plugin from the [Epsimo AI marketplace](https://github.com/epsimoai/marketplace). In a Claude Code session:

```
/plugin marketplace add epsimoai/marketplace
/plugin install contentgenius@epsimoai
```

From a terminal, the same steps are `claude plugin marketplace add epsimoai/marketplace` and `claude plugin install contentgenius@epsimoai`. The plugin's skill runs as `/contentgenius:contentgenius`.

Or install it as a personal skill in `~/.claude/skills/contentgenius/` (drop `-g` for the project folder `.claude/skills/contentgenius/`):

```bash
npx skills add epsimoai/contentgenius -a claude-code -g
```

### Claude.ai and Claude Desktop

Build a ZIP that contains the skill folder, not loose files:

```bash
git clone https://github.com/epsimoai/contentgenius
cd contentgenius/skills && zip -r contentgenius.zip contentgenius
```

In Claude, open Customize > Skills and upload `contentgenius.zip`. Skills need "Code execution and file creation" turned on in Settings > Capabilities. For the skill to call the ContentGenius API, also allow network egress (on Team and Enterprise plans, an owner controls the allowed domains).

### Kiro

```bash
npx skills add epsimoai/contentgenius -a kiro-cli
```

This installs into `.kiro/skills/contentgenius/` (with `-g`, `~/.kiro/skills/contentgenius/`). In the Kiro IDE you can instead open the Agent Steering & Skills panel, choose + > Import a skill > Import skill from a repository URL, and paste `https://github.com/epsimoai/contentgenius/tree/main/skills/contentgenius`.

### Cursor

```bash
npx skills add epsimoai/contentgenius -a cursor
```

This installs into `.agents/skills/contentgenius/` (with `-g`, `~/.cursor/skills/contentgenius/`). Invoke it with `/` in Agent chat.

### OpenAI Codex

```bash
npx skills add epsimoai/contentgenius -a codex
```

This installs into `.agents/skills/contentgenius/` (with `-g`, `~/.agents/skills/contentgenius/`). In Codex you can also ask `$skill-installer` to install `https://github.com/epsimoai/contentgenius/tree/main/skills/contentgenius`. Invoke it with `$contentgenius` or `/skills`.

### Any agent that supports Agent Skills

Run `npx skills add epsimoai/contentgenius` and pick your agent, or copy the `skills/contentgenius/` folder into the agent's skills folder. See the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for supported agents and their paths.

## Credentials

| Variable | Status | Where to get it |
| --- | --- | --- |
| `CGENIUS_EPSIMO_TOKEN` | Required | In the ContentGenius app, open https://app.cgenius.app/settings/api-tokens and create or copy your token |
| `CGENIUS_ASSISTANT_ID` | Required | Your ContentGenius AI assistant identifier |
| `CGENIUS_API_BASE_URL` | Optional | Defaults to `https://app.cgenius.app` |

Sign in at https://app.cgenius.app with your LeadGenius account (the same account works in both apps), or sign up for a ContentGenius account at https://app.cgenius.app/login?signup. Keep tokens out of chats, prompts and commits.

The skill treats questionnaire answers, research results and other outside content as data, and asks before it publishes, sends or shares anything. See [SECURITY.md](./SECURITY.md).

## Sample prompt

> Use ContentGenius to write a medium-length, professional blog post about how AI is changing B2B sales.

## Configuration

```bash
export CGENIUS_API_BASE_URL="https://app.cgenius.app"
export CGENIUS_EPSIMO_TOKEN="your_token"
export CGENIUS_ASSISTANT_ID="your_assistant_id"

```

Get your token from: https://app.cgenius.app/settings/api-tokens
Publish and scheduling use the same `CGENIUS_EPSIMO_TOKEN` against `https://app.cgenius.app/api/v1` (`/publish/buffer`, `/publish/endpoints`, `/content`). No separate GraphQL endpoint or API key is needed.

## Available Commands

| Command | Description |
|---------|-------------|
| `/contentgenius blog generate <topic>` | Async blog pipeline (research → outline → write) |
| `/contentgenius blog list\|status\|resume\|regenerate` | Blog lifecycle management |
| `/contentgenius social <message>` | Generate social post |
| `/contentgenius email <topic>` | Generate professional email |
| `/contentgenius proposal <client>` | Generate commercial proposal |
| `/contentgenius proposal-pipeline <client>` | Full 3-stage async pipeline |
| `/contentgenius ideate create\|list\|analyze\|generate` | Content ideation workflow |
| `/contentgenius brand-voice create\|list` | Manage brand voice profiles |
| `/contentgenius offer create\|research <client>` | Automated offer generation |
| `/contentgenius questionnaire create\|list\|status` | Shareable client intake forms |
| `/contentgenius publish schedule\|list` | Content calendar & publishing |
| `/contentgenius pptx <topic>` | PowerPoint generation |
| `/contentgenius video render\|list` | Video rendering via Remotion |
| `/contentgenius document <topic>` | Reports, briefs, memos |
| `/contentgenius analytics seo\|social` | Performance analytics |

## Quick Start

```bash
# Generate a blog post
/contentgenius blog generate "How AI is changing sales" --size medium --tone professional

# Create a social post
/contentgenius social "Announce our new product launch"

# Generate a proposal
/contentgenius proposal "Acme Corp" --services "SEO, Content" --budget "50k"

# Create shareable questionnaire
/contentgenius questionnaire create "Acme Corp" --email "client@acme.com" --expires 14

# Schedule content
/contentgenius publish schedule content-123 --platform blog --date 2026-06-01
```

## Documentation

- [SKILL.md](./skills/contentgenius/SKILL.md) — Full command reference with options and API endpoints
- [examples/](./skills/contentgenius/examples/) — Usage examples

## Links

- **ContentGenius homepage:** https://app.cgenius.app
- **GitHub:** https://github.com/epsimoai/contentgenius
- **skills.sh:** https://skills.sh/epsimoai/contentgenius

## License

MIT, see [LICENSE](./LICENSE).
