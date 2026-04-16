# Pulse — AI Ecosystem Intelligence

Your personal AI intelligence agent. Scans 15+ sources across the entire AI landscape and delivers a personalized briefing of what actually matters for YOUR projects.

Model-agnostic. Tracks every major provider (Anthropic, OpenAI, Google, Meta, Mistral, Cohere, xAI) and every coding agent (Claude Code, Cursor, Copilot, OpenClaw, Codex CLI, Windsurf, Aider, and more).

## Three Skills, One System

| Skill | Command | What it does |
|-------|---------|-------------|
| **pulse** | `/pulse` | Daily briefing — scans sources, ranks by relevance to your projects, presents tiered results |
| **pulse-deep-dive** | `/pulse-deep-dive` | Explore any item from your briefing — full details, codebase analysis, implementation walkthrough |
| **pulse-setup** | `/pulse-setup` | Interactive onboarding — creates your personalized config through guided questions |

## Install

Copy the skill folders into `~/.claude/skills/`:

```bash
git clone https://github.com/Skqwibb/pulse.git
cp -r pulse/pulse ~/.claude/skills/
cp -r pulse/pulse-deep-dive ~/.claude/skills/
cp -r pulse/pulse-setup ~/.claude/skills/
```

Then run `/pulse-setup` to create your config, and `/pulse` for your first briefing.

## Safety Guarantees

Built with a gates-based safety model (not rules — gates are blocking conditions that cannot be rationalized away):

- **Secrets Gate** — files matching `.env`, credentials, tokens, keys are never read. Objectively verified before each file access.
- **Read-Only Gate** — only read tools allowed during scanning. No Bash, no Edit, no Write.
- **Modification Consent Gate** — three-part verification before any file change: explicit request, diff preview, explicit approval.
- **Source Attribution Gate** — every suggestion must have a URL. No link = not presented.

## Data Sources (15+ across 3 waves)

**Wave 1 (Direct Fetch):** GitHub Trending, Hacker News, Hugging Face Papers/Models, Product Hunt, ArXiv, TLDR AI

**Wave 2 (Web Search):** Reddit (ClaudeAI, LocalLLaMA, artificial), Twitter/X, Dev.to, all AI provider changelogs, all coding agent updates, open source model releases, AI newsletters, Indie Hackers

**Wave 3 (Social Signal):** YouTube/Shorts, TikTok (via article search), LinkedIn, Lobsters

All queries battle-tested against live WebSearch/WebFetch. See `pulse/references/sources.md` for exact queries.

## Built Per Anthropic's Skill Guide

Follows the official Anthropic skill building guidelines:
- Progressive disclosure (frontmatter / SKILL.md / references/)
- Proper YAML metadata format
- Kebab-case naming
- No README inside skill folders
- Composable with other skills
- Security via gates, not rules

## Author

Built by Slater with Claude Code.

## License

MIT — see [LICENSE](LICENSE).
