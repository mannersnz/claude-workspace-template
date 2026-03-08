# Claude Code Workspace Template

A structured workspace for working with [Claude Code](https://claude.ai/code) as your AI development assistant.

## Quick Start

1. Clone this repo
2. Fill in `context/about-me.md` with your details
3. Open Claude Code: `claude`
4. Run `/prime` to initialize your session
5. Start working!

## Commands

| Command | What it does |
|---------|-------------|
| `/prime` | Initialize session — Claude reads your context files |
| `/create-plan [request]` | Create a detailed plan before making changes |
| `/implement [plan-path]` | Execute a plan step by step |

## Structure

```
├── CLAUDE.md          # Core instructions for Claude
├── context/           # Who you are, your goals, your brand
├── plans/             # Implementation plans
├── outputs/           # Deliverables and work products
├── reference/         # Templates and reusable patterns
└── scripts/           # Automation scripts
```

## Workshop: Build Your Business Website

This template was provided as part of Digital Tempo's AI Mastery programme.

1. Fill in your context files
2. Run `/prime`
3. Run `/create-plan build a landing page for my business`
4. Review the plan
5. Run `/implement plans/[your-plan].md`
6. Deploy to Netlify!

---

*Digital Tempo | digitaltempo.nz*
