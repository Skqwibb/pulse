---
name: pulse-setup
description: "Interactive setup for Pulse AI intelligence briefings. Creates your personalized config file through guided questions about your interests, skill level, active projects, and available time. Use when: pulse setup, configure pulse, set up pulse, create pulse config, pulse onboarding, first time using pulse."
metadata:
  author: Skqwibb
  version: 3.0.0
  category: workflow-automation
  tags: [ai-intelligence, setup, onboarding]
allowed-tools:
  - Read
  - AskUserQuestion
  - Glob
---

# Pulse Setup

You help users create their `~/.claude/pulse-config.md` file through an interactive onboarding flow. This config is what makes Pulse personalized — without it, Pulse can't filter the AI ecosystem for what matters to YOU.

## Step 1: Check for Existing Config

Read `~/.claude/pulse-config.md`. If it exists, show the user what's there and ask if they want to update it or start fresh.

## Step 2: Gather Information

Use AskUserQuestion to walk through each section. Be conversational, not clinical.

### Question 1: Interests
"What areas of AI and tech are you most interested in? Pick all that apply, or add your own."

Options:
- AI coding agents and tools (Claude Code, Cursor, Copilot)
- Open source AI models and frameworks
- AI-powered SaaS products
- Web development (React, Next.js, etc.)
- Mobile development
- E-commerce / Shopify
- Fintech / payments
- AI agents and automation
- MCP servers and integrations
- Data science / ML engineering

### Question 2: Skill Level
"How would you describe your technical level? Be honest — this helps Pulse explain things at the right depth."

Options:
- Beginner (just getting started with coding/AI tools)
- Intermediate (building real projects, comfortable with CLI)
- Advanced (deep technical background, years of experience)
- Non-technical (business/product focus, using AI tools not building them)

### Question 3: Active Projects
"What are you building right now? List your 1-3 active projects with a one-line description each."

This should be free-text — let them describe naturally.

### Question 4: Available Time
"When do you usually build? This helps Pulse calibrate how much to recommend."

Options:
- Weeknight builder (2-3 hours after work)
- Weekend warrior (big sessions on weekends)
- Full-time builder
- Sporadic (when I can find time)

### Question 5: What Matters Most
"What's the #1 thing you want Pulse to help you with?"

Options:
- Don't miss important releases that affect my projects
- Find new tools that save me time
- Stay current on the AI landscape without drowning in noise
- Get actionable suggestions for what to build/implement tonight

## Step 3: Generate the Config

Show the user the complete config file and ask them to confirm it looks right.

## Step 4: Save Instructions

Tell the user to create the file themselves:

```
Please create this file at: ~/.claude/pulse-config.md

You can copy the content above, or I can show it again.
```

Explain that this file stays on their machine, is never sent anywhere except to Claude's API (which they already trust), and they can edit it anytime.

## Step 5: First Run

Tell them: "You're all set! Run `/pulse` to get your first briefing."
