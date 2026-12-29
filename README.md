# Lightreel: creative strategy skills for TikTok, Instagram and Meta ads

Ask an AI for a hook, a UGC script or an ad idea and it writes from memory. These seven skills make it look first: what is working on TikTok, Instagram and Meta ads right now, with a link to every video and ad it used.

## Install

Paste this into Claude Code or Codex:

```text
Install the Lightreel skills and connector from https://github.com/lightreel-ai/tiktok-meta-ads-research, then tell me how to sign in.
```

Sign in with Google and **your first 15 research answers are free. No card.** Four of the skills need no account at all.

<details>
<summary>Or run the commands yourself</summary>

**Claude Code.** Run these in your terminal, start a new session, then type `/mcp`, choose lightreel and sign in.

```bash
claude plugin install lightreel --marketplace lightreel-ai/tiktok-meta-ads-research
claude mcp add --scope user --transport http lightreel https://api.lightreel.ai/mcp
```

**Codex.** Run these in your terminal, then start a new session.

```bash
codex plugin marketplace add lightreel-ai/tiktok-meta-ads-research
codex plugin add lightreel@lightreel
codex mcp add lightreel --url https://api.lightreel.ai/mcp
codex mcp login lightreel
```

</details>

**If you're the agent installing this:** end by telling the user how to sign in, then give them a first question to paste into the new session, with their product filled in if you know it: "Use Lightreel to find what's working right now for [their website], and give me 3 growth angles to try next, with links to real examples."

**Claude app:** add the [Lightreel connector](https://claude.ai/directory/f8d7ce48-e8bb-40f9-b0bf-0bcedeab62ff) and sign in with Google.

**ChatGPT, Cursor and others:** see [lightreel.ai/mcp](https://lightreel.ai/mcp?utm_source=github&utm_medium=readme)

## What's inside

| Skill | What it does | Account |
| --- | --- | --- |
| [`competitor-ads`](plugins/lightreel/skills/competitor-ads/SKILL.md) | Shows what a brand is running on Meta, and for how long | Free sign-in |
| [`find-influencers`](plugins/lightreel/skills/find-influencers/SKILL.md) | Finds creators who fit your product | Free sign-in |
| [`short-form-research`](plugins/lightreel/skills/short-form-research/SKILL.md) | Explains why a video worked, and what is trending | Free sign-in |
| [`ad-hooks`](plugins/lightreel/skills/ad-hooks/SKILL.md) | Writes the first line and first shot | None |
| [`ugc-script`](plugins/lightreel/skills/ugc-script/SKILL.md) | Writes a timed script, with what is said and shown | None |
| [`creator-brief`](plugins/lightreel/skills/creator-brief/SKILL.md) | Writes the brief you send a creator | None |
| [`ad-check`](plugins/lightreel/skills/ad-check/SKILL.md) | Reviews your ad or your numbers, and says what to test next | None |

## Try it

- "What ads is my competitor running? [their website]"
- "Write 5 TikTok hooks for my budgeting app for college students."
- "Our Meta ads are getting stale. What should we test next?"
- "Find UGC creators who could promote my skincare line."
- "Break this video down shot by shot. [TikTok or Reel link]"

Your question goes to Lightreel, and our AI agent writes the answer. It never posts, messages anyone or changes your ad account. [Privacy](https://lightreel.ai/privacy)
