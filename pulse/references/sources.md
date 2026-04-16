# Pulse Source Configuration

## Wave 1: Direct Fetch (most reliable — fetch these pages directly)

**GitHub Trending**
```
WebFetch: https://github.com/trending
WebFetch: https://github.com/trending?since=daily&spoken_language_code=en
```
Extract: repo names, descriptions, star counts, languages.

**Hacker News**
```
WebFetch: https://news.ycombinator.com
```
Extract: top 30 story titles and links. Filter for AI, dev tools, user interests.

**Hugging Face — Trending Papers & Models**
```
WebFetch: https://huggingface.co/papers
WebFetch: https://huggingface.co/models?sort=trending
```
Extract: new AI papers with practical applications, trending models and what they do.

**Product Hunt**
```
WebFetch: https://www.producthunt.com/leaderboard/daily/{today's date}
```
Extract: top launches, especially AI/dev tools.

**ArXiv — New AI Papers**
```
WebFetch: https://arxiv.org/list/cs.AI/new
```
Extract: paper titles and abstracts with real-world applications. Skip pure theory.

**TLDR AI Newsletter**
```
WebFetch: https://tldr.tech/ai
```
Extract: top curated stories from this newsletter (direct fetch is more reliable than search).

## Wave 2: WebSearch (good results, search-based)

**Reddit Communities**
```
WebSearch: reddit ClaudeAI new features this week
WebSearch: reddit LocalLLaMA new models this week
WebSearch: reddit artificial intelligence news today
WebSearch: reddit SideProject AI launch
```
Note: Do NOT use site: prefix for Reddit — broader queries return better results.

**Twitter/X — AI Announcements**
```
WebSearch: site:x.com Claude OR Anthropic OR OpenAI new feature
WebSearch: "AI tool launch" OR "just released" AI developer tool this week
```
Note: site:x.com works for specific brands but not broad queries — use keyword fallback.

**Dev.to — AI Developer Articles**
```
WebSearch: site:dev.to AI agent tutorial OR AI tools
```

**AI Company Changelogs — ALL Major Providers**
```
WebSearch: Anthropic Claude update OR "Claude Code new feature" this week
WebSearch: OpenAI API update OR ChatGPT OR "GPT-5" OR "o3" new feature this week
WebSearch: Google DeepMind Gemini OR "Gemma" update this week
WebSearch: Meta Llama OR "Llama 4" new model release this week
WebSearch: Mistral AI new model OR update this week
WebSearch: Cohere OR "Command R" new model this week
WebSearch: xAI Grok new model OR update this week
```

**AI Coding Agents & Tools — ALL Platforms**
```
WebSearch: "Cursor" OR "Claude Code" new feature update this week
WebSearch: "GitHub Copilot" OR "OpenClaw" update this week
WebSearch: "Windsurf" OR "Codex CLI" changelog release this week
WebSearch: "Aider" OR "Kilo Code" OR "Cline" new release this week
```

**Open Source Model Releases**
```
WebSearch: new open source AI model release this week Hugging Face
WebSearch: "open weights" OR "open source LLM" new release this week
```

**AI Newsletters**
```
WebSearch: "TLDR AI" newsletter summary this week
WebSearch: "Ben's Bites" OR "The Batch" AI newsletter this week
```

**Indie Hackers**
```
WebSearch: site:indiehackers.com AI project launch
```

## Wave 3: Social/Video (trending signal — bonus, not critical)

**YouTube & YouTube Shorts**
```
WebSearch: "AI coding tutorial" OR "Claude Code tutorial" new youtube.com
WebSearch: "AI tools" tutorial review new release youtube.com
```
Note: site:youtube.com fails. Search with youtube.com as keyword.

**TikTok — Viral AI Content**
```
WebSearch: "went viral on TikTok" AI tool this week
WebSearch: tiktok creator AI coding tool trending this week
```
Note: site:tiktok.com does NOT work. Search for articles ABOUT viral TikTok AI content.

**LinkedIn**
```
WebSearch: linkedin "AI developer tools" OR "AI announcement" this week
```
Note: Drop /pulse path filter — returns stale results otherwise.

**Lobste.rs**
```
WebSearch: site:lobste.rs AI machine learning
```

## Source Reliability Notes

- Wave 1 is 6/6 SUCCESS — always run these
- Wave 2 is the core intelligence layer — most queries work well
- Wave 3 is bonus signal — briefing should be complete without it
- If any source fails, note it briefly and continue. Never error out.
