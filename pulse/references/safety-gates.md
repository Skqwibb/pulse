# Pulse Safety Gates

Gates are blocking conditions — the next action cannot proceed until the gate is crossed. Unlike rules (which can be rationalized away), gates require objective verification.

## Gate 1: Secrets Exclusion Gate

**Before reading ANY file, answer:** Does this file match the exclusion list?

Exclusion patterns:
- `.env`, `.env.*`, `.env.local`, `.env.production`
- Any filename containing `secret`, `credential`, `token`, or `key`
- `.git/config` (may contain access tokens)
- `id_rsa`, `*.pem`, `*.key` files
- Files matching patterns in the project's `.gitignore`

**Gate test:** Can you name the file AND confirm it doesn't match any pattern above? If no, the gate is not crossed — skip the file silently.

## Gate 2: Read-Only Gate

**Before using any tool, answer:** Is this tool in the read-only set?

Allowed tools during analysis:
- `Read` — yes
- `Glob` — yes
- `Grep` — yes
- `WebSearch` — yes
- `WebFetch` — yes
- `Agent` — yes
- `AskUserQuestion` — yes
- Everything else — **NO. Gate not crossed.**

**Gate test:** Is the tool name in the list above? If no, do not proceed.

## Gate 3: Modification Consent Gate

**Before any file modification, answer these THREE questions:**
1. Did the user explicitly ask to implement a change? (not just "tell me about it")
2. Have you presented a diff preview showing exactly what changes?
3. Did the user respond with explicit approval ("do it", "yes", "go ahead")?

**Gate test:** Are all three answers YES? If any is NO, the gate is not crossed — do not modify.

## Gate 4: Source Attribution Gate

**Before presenting any suggestion, answer:** Do you have a URL for where this information came from?

**Gate test:** Can you provide a clickable link? If no, the gate is not crossed — do not present it as a suggestion. You may mention it as unverified context only.
