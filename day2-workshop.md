---
marp: true
theme: claude-dark
paginate: true
html: true
transition: slide 0.25s
---

<!-- _class: title -->

<div class="title-layout">
<div class="title-text">

# Claude Code
## Dag 2: Workshop

<span style="color: #888888;">Jarle Hansen</span>

</div>
<div class="title-image">

![Claude buddy](images/claude-buddy.svg)

</div>
</div>

---

# Wifi

**Nettverk:** Kantine P28
**Passord:** KantineP28!

---

# Agenda dag 2

<div class="slide-image-right">
<div>

1. Skills
2. Agents
3. Hooks
4. Effort og extended thinking
5. Harness engineering
6. Bygg med Claude Code

</div>
<div>

![agenda](images/agenda.svg)

</div>
</div>

---

# Demoprosjekt: Weather App

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

Et enkelt Kotlin-prosjekt brukt gjennom hele workshopen.

```
weather-app/
├── src/main/kotlin/
│   ├── WeatherAdvisor.kt
│   └── Main.kt
└── src/test/kotlin/
    └── MainTest.kt
```

</div>
<div style="flex-shrink: 0; text-align: center;">

<img src="images/weather.svg" width="180" height="180"/>

<div style="
  margin-top: 1rem;
  background: #0d1117;
  border: 2px solid #00ff88;
  border-radius: 10px;
  padding: 0.8rem 1.2rem;
  font-family: monospace;
  font-size: 0.8rem;
  color: #00ff88;
  box-shadow: 0 0 18px #00ff8866, 0 0 40px #00ff8833, inset 0 0 20px #00ff8811;
  min-width: 240px;
  text-align: left;
">
  <div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.6rem; border-bottom: 1px solid #00ff8844; padding-bottom: 0.4rem;">
    <span style="width:10px;height:10px;border-radius:50%;background:#ff5f57;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#ffbd2e;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#28c841;display:inline-block;"></span>
    <span style="margin-left:0.4rem;color:#888;font-size:0.75rem;">weather-app</span>
  </div>
  <div style="line-height: 1.6;">
    <span style="color:#888;">$</span> <span style="color:#fff;">./gradlew test</span><br>
    <span style="color:#ccc; font-size:0.75rem;">BUILD SUCCESSFUL</span><br>
    <span style="color:#888;">$</span> <span style="color:#fff;">claude</span><br>
    <span style="color:#00ff88;">✻</span> <span style="color:#ccc;">Welcome to Claude Code!</span><br>
    <span style="color:#888;">&gt;</span> <span style="color:#fff;"></span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

</div>
</div>

---

# 1. Skills

Skills lar deg definere egne arbeidsflyter som kjører inne i Claude Code.

| Location | Scope |
|---|---|
| `.claude/skills/<name>/SKILL.md` | Project - shared via git |
| `~/.claude/skills/<name>/SKILL.md` | User - all projects |

**Kontekst-lasting:**

- Skill-beskrivelser lastes alltid inn i kontekst
  - Claude vet hva som er tilgjengelig
- Fullt skill-innhold lastes kun når en skill brukes
- Unntak: subagents med forhandslastede skills far fullt innhold ved oppstart

---

# Skills vs. slash commands

**Innebygde slash commands** - leveres med Claude Code:

`/clear` `/compact` `/rewind` `/effort` `/model` `/cost` `/memory`

**Custom slash commands vs. Skills:**

- Custom slash commands (`.claude/commands/`) støttes fortsatt, men Skills er den anbefalte tilnærmingen
- Skills invokeres på samme mate: `/skill-name`

---

# Skills - demo

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

Typiske eksempler:

| Skill | What it does |
|---|---|
| `/review` | Reviews staged changes for errors and security issues |
| `/deploy` | Builds and deploys to production |
| `/fix-issue 123` | Fetches issue, implements fix, creates commit |
| `/outdated --update` | Updates outdated dependencies |


</div>
<div style="flex-shrink: 0; text-align: center;">

<div style="
  background: #0d1117;
  border: 2px solid #00ff88;
  border-radius: 10px;
  padding: 1rem 1.4rem;
  font-family: monospace;
  font-size: 0.85rem;
  color: #00ff88;
  box-shadow: 0 0 18px #00ff8866, 0 0 40px #00ff8833, inset 0 0 20px #00ff8811;
  animation: pulse-glow 2s ease-in-out infinite;
  min-width: 240px;
">
  <div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.7rem; border-bottom: 1px solid #00ff8844; padding-bottom: 0.5rem;">
    <span style="width:10px;height:10px;border-radius:50%;background:#ff5f57;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#ffbd2e;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#28c841;display:inline-block;"></span>
    <span style="margin-left:0.4rem;color:#888;font-size:0.75rem;">claude-code-workshop</span>
  </div>
  <div style="text-align:left; line-height: 1.6;">
    <span style="color:#888;">$</span> <span style="color:#fff;">claude</span><br>
    <span style="color:#00ff88;">✻</span> <span style="color:#ccc;">Welcome to Claude Code!</span><br>
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/review</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

<style>
@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 18px #00ff8866, 0 0 40px #00ff8833, inset 0 0 20px #00ff8811; }
  50% { box-shadow: 0 0 28px #00ff88aa, 0 0 60px #00ff8855, inset 0 0 30px #00ff8822; }
}
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
</style>

---

# 2. Agents

Spesialiserte KI-assistenter med eget kontekstvindu, egendefinert systemprompt og begrenset verktøysett.

**Hvorfor agents?**

<ul style="font-size: 0.85em;">
<li><strong>Bevarer kontekst</strong>: kjører i eget context window</li>
<li><strong>Håndhever begrensninger</strong>: du bestemmer nøyaktig hvilke verktøy agenten har tilgang til</li>
<li><strong>Reduser kostnader</strong>: bruk <code>haiku</code> for enkle og repeterende oppgaver</li>
</ul>

---

# Agents - format

`.claude/agents/test-writer.md`:

```markdown
---
name: test-writer
description: Writes unit tests for Kotlin code
tools: Read, Glob, Grep, Edit, Bash
model: sonnet
---
You are a test-writing specialist. Write focused unit tests
using the existing test conventions in the project.
```

**Invoke:** naturlig språk, `@`-mention, eller `/agents`

---

# Agents - demo

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

Opprett `.claude/agents/test-writer.md` og be Claude skrive tester for `WeatherAdvisor.kt`.

```
@test-writer write tests for the
getWeatherAdvice method in WeatherAdvisor.kt
```

- Agenten bruker kun verktøyene den er gitt
- Output og verktøybruk er synlig i sesjonen

</div>
<div style="flex-shrink: 0; text-align: center;">

<div style="
  background: #0d1117;
  border: 2px solid #00ff88;
  border-radius: 10px;
  padding: 1rem 1.4rem;
  font-family: monospace;
  font-size: 0.85rem;
  color: #00ff88;
  box-shadow: 0 0 18px #00ff8866, 0 0 40px #00ff8833, inset 0 0 20px #00ff8811;
  animation: pulse-glow 2s ease-in-out infinite;
  min-width: 240px;
">
  <div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.7rem; border-bottom: 1px solid #00ff8444; padding-bottom: 0.5rem;">
    <span style="width:10px;height:10px;border-radius:50%;background:#ff5f57;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#ffbd2e;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#28c841;display:inline-block;"></span>
    <span style="margin-left:0.4rem;color:#888;font-size:0.75rem;">claude-code-workshop</span>
  </div>
  <div style="text-align:left; line-height: 1.6;">
    <span style="color:#888;">$</span> <span style="color:#fff;">claude</span><br>
    <span style="color:#00ff88;">✻</span> <span style="color:#ccc;">Welcome to Claude Code!</span><br>
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/agents</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# 3. Hooks

Shell-kommandoer som kjører automatisk på Claude Code-hendelser.

| Event | When |
|---|---|
| **PreToolUse** | Before tool call - can block |
| **PostToolUse** | After tool completes |
| **Stop** | When Claude finishes |
| **Notification** | On Claude notifications |

Konfigureres i `.claude/settings.json`. Kjører utenfor Claudes kontekst og kan ikke overstyres av Claude.

---

# Hooks - demo

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

- Opprett en `PostToolUse` hook som kjører `ktlintFormat` automatisk etter hver fil-endring

</div>
<div style="flex-shrink: 0; text-align: center;">

<div style="
  background: #0d1117;
  border: 2px solid #00ff88;
  border-radius: 10px;
  padding: 1rem 1.4rem;
  font-family: monospace;
  font-size: 0.85rem;
  color: #00ff88;
  box-shadow: 0 0 18px #00ff8866, 0 0 40px #00ff8833, inset 0 0 20px #00ff8811;
  animation: pulse-glow 2s ease-in-out infinite;
  min-width: 240px;
">
  <div style="display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.7rem; border-bottom: 1px solid #00ff8844; padding-bottom: 0.5rem;">
    <span style="width:10px;height:10px;border-radius:50%;background:#ff5f57;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#ffbd2e;display:inline-block;"></span>
    <span style="width:10px;height:10px;border-radius:50%;background:#28c841;display:inline-block;"></span>
    <span style="margin-left:0.4rem;color:#888;font-size:0.75rem;">claude-code-workshop</span>
  </div>
  <div style="text-align:left; line-height: 1.6;">
    <span style="color:#888;">$</span> <span style="color:#fff;">./gradlew ktlintFormat</span><br>
    <span style="color:#ccc; font-size:0.8rem;">BUILD SUCCESSFUL</span><br>
    <span style="color:#888;">&gt;</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# /loop

Kjører samme prompt på et fast intervall - Claude fortsetter til du stopper den.

```
/loop 30s kjør testene og fiks eventuelle feil
```

**Nyttig når du vil:**
- La Claude overvåke og fikse feil kontinuerlig
- Kjøre en oppgave gjentatte ganger uten manuell input

---

# 4. Effort og extended thinking

Kontroller hvor mye Claude tenker før det svarer med `/effort`.

| Level | When to use |
|---|---|
| `low` | Simple edits, formatting |
| `medium` | Default - most dev tasks |
| `high` | Complex refactors, tricky bugs |
| `max` | Maximum reasoning depth |

Standard er `auto` - Claude velger nivå basert på kompleksiteten i forespørselen.

Tips: skriv `ultrathink` i prompten for å tvinge maksimal resonering.

---

# 5. Harness engineering - OpenAI

OpenAI bygde et helt nytt produkt med **0 linjer manuelt skrevet kode**.

| | |
|---|---|
| **~1M lines of code**, ~1,500 PRs merged | 3 engineers, grew to 7 |
| 3.5 PRs per engineer per day - throughput increased with the team | Empty repo Aug 2025 - internal beta after 5 months |
| Estimated at 1/10 of the time it would have taken manually | Individual tasks ran 6+ hours without intervention |

---

# Feedback loops

Gi Claude verktoy som lar den verifisere sitt eget arbeid:

- **Tester** - Claude kan kjøre dem og se om noe er galt
- **Linter og typesjekker** - umiddelbar tilbakemelding på kodefeil
- **Reviewer-agent** - en annen agent som vurderer output kritisk
- **Definition of done i `CLAUDE.md`** - klare kriterier for når arbeidet er ferdig

Når Claude har tilgang til disse verktøyene, kan den iterere til kriteriene er oppfylt.

---

# Bygg med Claude Code

<div style="display: flex; align-items: center; gap: 2rem;">
<div style="flex: 1; font-size: 0.85em;">

**Det viktigste:** få Claude til å verifisere sitt eget arbeid.

Velg et åpent API du kjenner til, for eksempel:
- **Yr** - værdata etter koordinater: https://developer.yr.no
- **PokeAPI** - Pokemon-data, enkelt å komme i gang: https://pokeapi.co/docs/v2

Dere bestemmer selv om det skal være en CLI, webapp, REST API eller noe annet. Bruk et programmeringsspråk du kjenner godt nok til å vurdere outputen. Vi ønsker å verifisere det Claude produserer, ikke full vibe coding.

</div>
<div style="flex-shrink: 0;">
  <img src="images/build-workshop.svg" width="280" height="213"/>
</div>
</div>

---

# Neste gang?

<div style="display: flex; align-items: center; gap: 2rem;">
<div style="flex: 1; font-size: 0.85em;">

- **MCP servers** - koble Claude til GitHub, databaser og interne API-er
  - Se [JavaZone 2025-foredraget](https://2025.javazone.no/en/program/1674ee6a-7025-41c9-a9ec-c73e069a0c2b) for en grundig gjennomgang
- **Multi-agent workflows** - orkestrere flere agents i parallell
  - **Beads** - issue tracker for AI-agenter: https://github.com/gastownhall/beads
- **Remote agents** - planlagte og hendelsesdrevne Claude-jobber
  - Kjor Claude Code som del av en GitHub Actions-flyt
- **Git-kommandoer** - nyttige verktoy for agent-arbeidsflyt
  - `git worktree` - la flere agents jobbe i isolerte kopier av repoet samtidig

</div>
<img src="images/neural-network.svg" width="200" height="200" style="flex-shrink: 0;"/>
</div>



