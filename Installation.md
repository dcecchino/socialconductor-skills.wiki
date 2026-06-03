# Installation

SocialConductor can be controlled from three interfaces — Claude Code, OpenClaw (any chat app), and the native iOS app. Install whichever fits your workflow.

---

## Option 1 — Claude Code Plugin

Claude Code is Anthropic's terminal-based AI coding assistant. The SocialConductor plugin adds full bot control directly to your Claude Code sessions.

### Prerequisites
- [Claude Code](https://code.claude.com) installed
- A SocialConductor account with at least one platform connected

### Install

Inside a Claude Code session:

```
/plugin marketplace add dcecchino/socialconductor-skills
```
```
/plugin install socialconductor-plugin@socialconductor-skills
```

When prompted, choose your scope:
- **User** — installs to `~/.claude/skills/` — available in all your projects
- **Project** — installs to `.claude/skills/` in your current repo — shared with your team via git

The plugin activates immediately — no restart required.

### Update

```
/plugin marketplace update
/plugin install socialconductor-plugin@socialconductor-skills
```

### Verify

```
/plugin list
```

You should see `socialconductor-plugin` listed as installed.

### Set Your API Keys

```bash
export SC_FB_API_KEY=your_facebook_key
export SC_YT_API_KEY=your_youtube_key
export SC_TIKTOK_API_KEY=your_tiktok_key
```

---

## Option 2 — OpenClaw / ClawHub

OpenClaw lets you control your bots from **any chat app** — WhatsApp, Slack, Telegram, iMessage, or any OpenClaw-connected interface.

### Install via ClawHub CLI

```bash
npm install -g clawhub
clawhub login
clawhub install socialconductor-skill
```

### Update

```bash
clawhub update socialconductor-skill
```

### Verify

```bash
clawhub inspect socialconductor-skill
```

### Set Your API Keys

OpenClaw reads these environment variables:

```bash
export SC_FB_API_KEY=your_facebook_key       # Facebook / Instagram
export SC_YT_API_KEY=your_youtube_key        # YouTube
export SC_TIKTOK_API_KEY=your_tiktok_key     # TikTok
```

You only need to set keys for platforms you use.

### First-Time Connect

Once keys are set, run the connect command for each platform in your chat app:

```
connect my facebook page
connect my youtube channel
connect my tiktok account
```

---

## Option 3 — iOS App

The SocialConductor iOS app gives you a native mobile dashboard for all three platforms.

**Download:** [SocialConductor on the App Store](https://apps.apple.com/us/app/socialconductor/id6764723628)

**Requirements:** iOS 15.1 or later · Free · 31.7 MB

### Features
- Unified dashboard for Facebook/Instagram, YouTube, and TikTok
- Real-time comment logs, leads, and reply management
- AI Insights and analytics with enhanced graphs
- Chat history with context and reply viewer
- Pull-to-refresh comment logs
- Live streaming support across all three platforms
- Push notifications for new comments and replies
- Multiple themes: Glass, AMOLED, Dark Pro, Slate Clean
- Demo mode to evaluate features before connecting accounts

### Setup
1. Download from the App Store
2. Open the app and tap **Get Started**
3. Sign in with your SocialConductor account
4. Connect your platforms using the in-app OAuth flow

The iOS app and OpenClaw share the same backend — changes made in one are immediately reflected in the other.

---
## Repository

The plugin source is open and available at:
```
https://github.com/dcecchino/socialconductor-skills
```

### Repo Structure
```
socialconductor-skills/
├── .claude-plugin/
│   └── marketplace.json          ← Claude Code marketplace manifest
├── marketplace.json              ← Root marketplace catalog
├── README.md
└── plugins/
    └── socialconductor-plugin/
        ├── .claude-plugin/
        │   └── plugin.json       ← Plugin manifest
        └── skills/
            └── socialconductor/
                └── SKILL.md      ← Full skill definition
```
