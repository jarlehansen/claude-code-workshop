# Claude Code Workshop

A 2-day workshop slide deck for learning how to use [Claude Code](https://claude.ai/code) effectively. Created by Jarle Hansen for [Systek](https://systek.no/).

Slides are written in Norwegian and built with [Marp](https://marp.app/).

## Content

- **Day 1** (`day1-introduction.md`) — Introduction: installation, models, CLAUDE.md, permission modes, context management
- **Day 2** (`day2-workshop.md`) — Workshop: skills, agents, hooks, effort levels, harness engineering

## Getting started

```bash
npm install
npm run dev       # Live dev server at localhost:8080
```

## Building

```bash
npm run build:day1        # Build Day 1 as HTML → dist/
npm run build:day2        # Build Day 2 as HTML → dist/
npm run build:day1:pdf    # Build Day 1 as PDF → pdf/
npm run build:day2:pdf    # Build Day 2 as PDF → pdf/
```

## Structure

```
day1-introduction.md   # Day 1 slides
day2-workshop.md       # Day 2 slides
theme.css              # Custom claude-dark Marp theme
images/                # SVG assets
dist/                  # Generated HTML (not committed)
pdf/                   # Generated PDFs (not committed)
```
