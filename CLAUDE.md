# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A [Marp](https://marp.app/)-based slide deck for a 2-day Claude Code workshop (in Norwegian). The slides teach developers how to use Claude Code effectively.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start live dev server at localhost:8080
npm run build:day1   # Build Day 1 as HTML → dist/
npm run build:day2   # Build Day 2 as HTML → dist/
npm run build:day1:pdf  # Build Day 1 as PDF
npm run build:day2:pdf  # Build Day 2 as PDF
npm run build:condensed     # Build condensed workshop as HTML → dist/
npm run build:condensed:pdf # Build condensed workshop as PDF
```

## Structure

- `day1-introduction.md` — Day 1 slides: installation, models, CLAUDE.md, permission modes, context management
- `day2-workshop.md` — Day 2 slides: skills, agents, hooks, effort levels, harness engineering
- `condensed-workshop.md` — Condensed combined deck covering both days in a shorter format
- `theme.css` — Custom `claude-dark` Marp theme (dark background, JetBrains Mono, orange accent `#cf7b3e`)
- `images/` — SVG assets referenced in slides
- `dist/` — Generated HTML output (not committed)
- `pdf/` — Generated PDF output (not committed)

## Skills

### `/present [day1|day2] [--pdf]`

Manages the presentation workflow:

- `/present` — prompts for target and action
- `/present day1` — starts the dev server (all slides available at localhost:8080)
- `/present day1 --pdf` — generates `pdf/day1-introduction.pdf`
- `/present day2 --pdf` — generates `pdf/day2-workshop.pdf`
- `/present condensed --pdf` — generates `pdf/condensed-workshop.pdf`

Defined in `.claude/skills/present/SKILL.md`.

## Slide Authoring

Slides use [Marp markdown syntax](https://marpit.marp.app/) with YAML front matter:

```yaml
---
marp: true
theme: claude-dark
paginate: true
---
```

Slide separators: `---` (new slide) or `<!-- _class: ... -->` for layout classes.

Custom CSS classes defined in `theme.css`:
- `.slide-image-right` — Two-column layout with image on the right
- Title slides use flex layout via front matter `_class: title`
