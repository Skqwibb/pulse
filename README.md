# Pulse — AI Ecosystem Intelligence for Claude Code

Your personal AI intelligence agent. Run `/pulse` when you sit down to build and get a personalized briefing of what happened in AI today that actually matters for YOUR projects.

## Install

Drop this `pulse/` folder into `~/.claude/skills/` and you're done. Then run `/pulse` in any Claude Code session.

## Setup

Create your config file at `~/.claude/pulse-config.md`:

```markdown
# Pulse Config

## My interests
- (what areas of tech/AI you care about)

## My skill level
- (honest assessment — helps Pulse explain things at the right level)

## My active projects
- (what you're building right now)

## My available time
- (weeknight builder? weekend warrior? full-time?)
```

If you skip this step, Pulse will ask you to create one on first run.

## What it does

1. Reads your config + scans your current project (read-only)
2. Fetches today's AI activity from GitHub Trending, Hacker News, Reddit, Product Hunt, and Claude/Anthropic updates
3. Cross-references everything against YOUR interests and projects
4. Delivers a briefing in 3 tiers:
   - **Relevant to you right now** — directly impacts your work
   - **Worth knowing** — important but not urgent
   - **Filtered out** — trending but not your lane (so you skip the FOMO)
5. Offers to dive deeper and walk you through implementation on anything you pick

## Safety Guarantees

Pulse is designed to be safe for anyone to run against any codebase:

- **Read-only analysis** — never modifies files during scanning. Uses Glob, Grep, Read only.
- **Code stays local** — runs entirely on your machine via Claude Code. No project code is sent to external services (only to Claude's API, which you already trust by using Claude Code).
- **Secrets exclusion** — hardcoded exclusion of `.env`, credentials, tokens, keys, `.git/config`, and anything in `.gitignore`. These files are never read.
- **Explicit consent for changes** — if you ask Pulse to implement a suggestion, it shows a diff preview first and waits for your approval.
- **No persistent data** — nothing stored between sessions. Each run is fresh.
- **Source transparency** — every suggestion includes its source link and why it's relevant.

## Data Sources (v2 — 15 sources across 3 waves)

**Wave 1 — Direct Fetch (most reliable):**
| Source | What |
|--------|------|
| GitHub Trending | Hot repos, star counts, daily gains |
| Hacker News | Top AI/dev stories and discussions |
| Hugging Face | Trending papers and models |
| Product Hunt | Daily top AI/dev launches |
| ArXiv | New AI papers with practical applications |

**Wave 2 — Web Search:**
| Source | What |
|--------|------|
| Reddit | r/ClaudeAI, r/LocalLLaMA, r/artificial, r/SideProject |
| Twitter/X | AI announcements and tool launches |
| Dev.to | Developer tutorials and articles |
| AI company changelogs | Anthropic, OpenAI, Google DeepMind updates |
| AI newsletters | TLDR AI, Ben's Bites, The Batch |
| Indie Hackers | Solo builders shipping AI products |

**Wave 3 — Social/Video (trending signal):**
| Source | What |
|--------|------|
| YouTube/Shorts | AI tool tutorials going viral |
| TikTok | AI tools hitting mainstream awareness |
| LinkedIn | Industry leader takes and articles |
| Lobste.rs | Technical community perspective |

## Requirements

- Claude Code (CLI, desktop app, or web)
- WebSearch and WebFetch tools available (standard in Claude Code)
- A `~/.claude/pulse-config.md` file (or Pulse will help you create one)

## Author

Built by Slater with Claude Code.

## License

MIT — use it, share it, improve it. See [LICENSE](LICENSE).
