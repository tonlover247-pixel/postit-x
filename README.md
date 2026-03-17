# PostIT X Skill

> One topic. Full X domination. Voice-matched threads, viral tweets, and reply hooks — all scheduled in one shot.

A Claude Code skill that automates your entire X/Twitter workflow. Write one topic → get a full 7-tweet thread, 3 standalone viral tweets, and 3 reply hooks to steal impressions — all voice-matched, all scheduled via Postiz.

**2 API keys. 90 seconds setup. Zero technical knowledge needed.**

---

## What It Does

- **Thread-First Engine** — One topic becomes a full thread + standalone tweets + reply hooks automatically
- **Voice Matching** — Every tweet sounds like *you*, not generic AI
- **Growth Mechanics Built In** — Reply hooks, bookmark/RT CTAs, optimal posting windows on every output
- **Weekly Calendar** — "Plan my week" → 5 pieces of content researched, written and scheduled
- **Competitor Analysis** — Decode any account's strategy and get 3 angles to beat them
- **Analytics Reports** — "How am I doing?" → what's driving real growth, what to kill

---

## Why It's Better

| Other X tools | PostIT X |
|--------------|----------|
| Generic AI content | Voice-matched to sound like you |
| One tweet at a time | One topic → thread + tweets + reply hooks |
| You figure out when to post | Optimal posting window suggested every time |
| No growth strategy | Reply hooks, bookmark CTAs built into every output |
| Complex setup | 2 keys, 90 seconds, done |

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [Postiz](https://postiz.com) account with X/Twitter connected (free tier works)
- [Groq](https://console.groq.com) API key (free)

---

## Install

```bash
/skill install github:tonlover247-pixel/postit-x
```

Then just say:

```
"Write a thread about why most people fail at building an audience on X"
```

Claude handles everything from there.

---

## Usage

```
"Write a thread about [topic]"
"Plan my week on X"
"Analyse @competitor"
"How am I doing?"
"I want to sound more direct and less corporate"
```

---

## How The Thread-First Engine Works

```
You give a topic
       ↓
Claude writes a 7-tweet thread (hook → open loop → body → CTA)
       ↓
Auto-repurposes into 3 standalone viral tweets
       ↓
Generates 3 reply hooks to drop on viral posts in your niche
       ↓
Suggests optimal posting window
       ↓
You approve → Postiz schedules everything
```

---

## X Algorithm Notes Baked In

- No hashtags inside threads (X penalises them — removed from all outputs)
- CTAs optimised for bookmarks + retweets (highest algorithmic weight on X)
- Reply hooks timed for peak viral post windows
- Open loops in every thread to prevent drop-off between tweets

---

## Privacy & Security

- API keys stored locally in `config/config.json` (gitignored)
- Never sent anywhere except Postiz and Groq APIs
- Never commit your `config/` folder

---

## Roadmap

- [x] X / Twitter (v1)
- [ ] LinkedIn (v2)
- [ ] Cross-platform repurposing (postit-repurpose)
- [ ] Real-time trend detection
- [ ] A/B hook testing

---

## Part of the PostIT Skill Ecosystem

| Skill | Platform | Status |
|-------|----------|--------|
| [postit-tiktok](https://github.com/tonlover247-pixel/postit-tiktok) | TikTok | ✅ Live |
| postit-x | X / Twitter | ✅ Live |
| postit-linkedin | LinkedIn | Coming |
| postit-repurpose | All platforms | Coming |

---

## License

MIT-0 — do whatever you want with it.

---

Built with Claude Code. Part of the [PostIT](https://github.com/tonlover247-pixel) project ecosystem.
