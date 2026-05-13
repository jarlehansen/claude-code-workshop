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
## Workshop

<span style="color: #888888;">Jarle Hansen</span>

</div>
<div class="title-image">

![Claude buddy](images/claude-buddy.svg)

</div>
</div>

---

# Agenda

<div class="slide-image-right">
<div>

1. Installasjon og modeller
2. CLAUDE.md
3. Permission modes — plan, auto, sandbox
4. Context management
5. Skills
6. Agents
7. Hooks — events og /loop
8. Effort og harness engineering
9. Bygg med Claude Code

</div>
<div>

![agenda](images/agenda.svg)

</div>
</div>

---

<!-- header: '1. Installasjon og modeller' -->

# Installasjon

<div class="slide-image-right">
<div>

**Krever:** Node.js 18+

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

</div>
<div>

![Claude buddy](images/claude-buddy.svg)

</div>
</div>

---

# /statusline

Tilpass statuslinjen nederst i terminalen — vis modell, arbeidsmappe, git-branch, kontekstbruk osv.

```
/statusline
```

**Prøv det selv** — kjør `/statusline` og spør f.eks. om å vise modell og git-branch.

---

# Modeller

Bytt modell med `/model` inne i en sesjon:

| Model | Best for |
|---|---|
| **Haiku** | Enkle oppgaver, autocomplete |
| **Sonnet** | Daglig utvikling (standard) |
| **Opus** | Komplekse refaktoreringer, arkitektur |

Auto mode krever Sonnet eller Opus.

---

# Demoprosjekt: Fizz Buzz

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

Et enkelt Kotlin-prosjekt brukt gjennom workshopen.

```
fizzbuzz/
├── src/main/kotlin/
│   └── Main.kt
└── build.gradle.kts
```

</div>
<div style="flex-shrink: 0; text-align: center;">

<img src="images/fizzbuzz.svg" width="180" height="180"/>

</div>
</div>

---

<!-- header: '2. CLAUDE.md' -->

# CLAUDE.md

**README skrevet for Claude** — markdown-fil lest ved start av sesjonen.

| Location | Scope |
|---|---|
| `~/.claude/CLAUDE.md` | Globalt for alle prosjekter |
| `<repo-root>/CLAUDE.md` | Prosjekt |
| `<subfolder>/CLAUDE.md` | Subfolder (nyttig i monorepoer) |

Bruk `/context` for å se hvilke filer som er lastet.

---

# Hva skal claude.md inneholde

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div style="display: flex; gap: 2rem;">
<div style="flex: 1; font-size: 0.85em; background: rgba(111, 191, 115, 0.08); border-left: 3px solid #6fbf73; border-radius: 0 6px 6px 0; padding: 16px 20px;">

- bygge-, kjøre- og testkommandoer
- prosjektstruktur og hvor ting er
- teamkonvensjoner Claude ikke kan utlede
- regler for hva Claude alltid/aldri skal gjøre

</div>
<div style="flex: 1; font-size: 0.85em; background: rgba(201, 112, 100, 0.08); border-left: 3px solid #c97064; border-radius: 0 6px 6px 0; padding: 16px 20px;">

- lange produktforklaringer (Claude leser koden)
- versjonssensitive detaljer (lenk til docs)
- for mye innhold — kort og presist er bedre

</div>
</div>

Generer et utgangspunkt med `/init`, og legg til teamkonvensjoner manuelt.

---

<!-- _header: 'Tips' -->

# Shell-kommandoer inne i Claude Code

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

Prefiks med `!` for å kjøre shell-kommandoer:

```
! ./gradlew run
! ./gradlew test
! git status
```

- **Uten `!`**: du ser output, Claude gjør det ikke
- **Med `!`**: output inn i samtalen, Claude kan lese og svare
- Nyttig for: byggfeil, testfeil, kommandooutput

---

<!-- header: '3. Permission modes' -->

# Permission modes

`Shift+Tab` for å bytte modus · vises i statuslinjen

| Mode | File edits | Shell commands |
|---|---|---|
| **default** | asks | asks |
| **acceptEdits** | automatic | asks |
| **auto** | automatic (classifier) | automatic (classifier) |
| **plan** | never | never |
| **dontAsk** | pre-approved only | pre-approved only |
| **bypassPermissions** | always | always |

---

# Plan mode

- Leser kodebasen, **ingen filredigering**
- Gjennomgå planen før noe gjøres

```
/plan add input validation to the user registration endpoint
```

- Etter gjennomgang: bytt til auto, acceptEdits, eller manuell

---

# Auto mode

Claude jobber selvstendig — en AI-klassifiserer avgjør hvilke handlinger som er trygge.

- **Trygge handlinger** (lesing, redigering, tester) kjøres automatisk
- **Risikable handlinger** (sletting, force-push, ekstern HTTP) får prompt
- Best for lengre, autonome økter — refaktorering, oppgaver som tar tid

```bash
claude --enable-auto-mode
```

---

# Auto mode + sandbox

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div style="font-size: 0.8em;">

> "provides a safer long-running alternative to --dangerously-skip-permissions"

| Layer | Mechanism | Protects against |
|---|---|---|
| **Auto mode** | AI classifier | Claude gjør feil ting |
| **Sandbox** | OS-level fil/nettverk-restriksjoner | Konsekvenser hvis noe slipper gjennom |

```bash
claude --enable-auto-mode
```
```
/sandbox
```

**Krav:** Team / Enterprise / API · Sonnet eller Opus

</div>

---

<!-- header: '4. Context management' -->

# Context management

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div class="slide-image-right">
<div style="font-size: 0.9em;">

Kontekstvinduet fylles → dårligere ytelse, instruksjoner «glemmes».

- `/compact` — oppsummer, behold nøkkelkontekst
- `/clear` — slett samtalen · bruk mellom oppgaver
- `/rewind` — naviger i sesjonens tidslinje (ikke en erstatning for git)
- `/resume`, `/continue` — gjenoppta tidligere sesjoner

</div>
<div>

![context window](images/context-window.svg)

</div>
</div>

---

<!-- _transition: cube -->
<!-- _header: '' -->

<style scoped>
section {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}
section h1 {
  border: none;
  font-size: 84px;
  letter-spacing: -2px;
  margin: 0;
  font-weight: 700;
}
.item {
  display: inline-block;
  opacity: 0;
  animation: slideUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
.item:nth-child(1) { animation-delay: 0.2s; }
.item:nth-child(2) { animation-delay: 0.5s; color: #cf7b3e; margin: 0 0.3em; }
.item:nth-child(3) { animation-delay: 0.6s; }
.item:nth-child(4) { animation-delay: 0.9s; color: #cf7b3e; margin: 0 0.3em; }
.item:nth-child(5) { animation-delay: 1.0s; }
.subtitle {
  color: #888;
  font-size: 28px;
  margin-top: 32px;
  opacity: 0;
  animation: slideUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) 1.4s forwards;
}
@keyframes slideUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>

# <span class="item">Skills</span><span class="item">·</span><span class="item">Agents</span><span class="item">·</span><span class="item">Hooks</span>

<p class="subtitle">Utvid Claude Code</p>

---

<!-- header: '5. Skills' -->

# Skills

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div style="font-size: 0.8em;">

Egne arbeidsflyter som kjører inne i Claude Code.

| Location | Scope |
|---|---|
| `.claude/skills/<name>/SKILL.md` | Prosjekt — delt via git |
| `~/.claude/skills/<name>/SKILL.md` | Bruker — alle prosjekter |

**Kontekst-lasting:**
- Skill-beskrivelser lastes alltid → Claude vet hva som finnes
- Fullt skill-innhold lastes kun ved bruk

**Typiske eksempler:** `/review`, `/deploy`, `/fix-issue 123`, `/outdated --update`

Skills invokeres som slash commands: `/skill-name`. Custom slash commands (`.claude/commands/`) støttes fortsatt, men Skills er anbefalt.

</div>

---

<!-- header: '6. Agents' -->

# Agents

<div style="position: absolute; top: 70px; right: 72px; font-size: 0.6em; color: #cf7b3e; background: #1a1a1a; border: 1px solid #2a2a2a; padding: 8px 14px; border-radius: 6px;">💻 Demo</div>

<div style="font-size: 0.8em;">

Spesialiserte KI-assistenter med eget kontekstvindu, systemprompt og verktøysett.

**Hvorfor agents?**
- **Bevarer kontekst** — eget context window
- **Håndhever begrensninger** — du bestemmer verktøyene
- **Reduser kostnader** — bruk `haiku` for enkle oppgaver

```markdown
---
name: test-writer
description: Writes unit tests for Kotlin code
tools: Read, Glob, Grep, Edit, Bash
model: sonnet
---
You are a test-writing specialist...
```

**Invoke:** naturlig språk, `@`-mention, eller `/agents`

</div>

---

<!-- header: '7. Hooks' -->

# Hooks

Shell-kommandoer som kjører automatisk på Claude Code-hendelser.

| Event | When |
|---|---|
| **PreToolUse** | Før verktøykall — kan blokkere |
| **PostToolUse** | Etter verktøyet er ferdig |
| **Stop** | Når Claude er ferdig |
| **Notification** | Ved Claude-varslinger |

Konfigureres i `.claude/settings.json`. Kjører utenfor Claudes kontekst og kan ikke overstyres av Claude.

**Demo:** `PostToolUse` som kjører `ktlintFormat` etter hver fil-endring.

---

# Skills vs. Agents vs. Hooks

| | Hva det er | Eksempel |
|---|---|---|
| **Skills** | Gjenbrukbare instruksjoner i hovedsesjonens kontekst | `/review` — gjennomgår endringer etter fast oppskrift |
| **Agents** | Egen Claude-instans med eget kontekstvindu, verktøysett og modell | `test-writer` — skriver tester uten å fylle opp hovedkonteksten |
| **Hooks** | Shell-kommandoer som kjøres automatisk på hendelser, utenfor Claudes kontekst | `PostToolUse` som kjører `ktlintFormat` etter fil-endring |

---

# /loop

Kjører samme prompt på et fast intervall — Claude fortsetter til du stopper den.

```
/loop 30s kjør testene og fiks eventuelle feil
```

**Nyttig når du vil:**
- La Claude overvåke og fikse feil kontinuerlig
- Kjøre en oppgave gjentatte ganger uten manuell input

---

<!-- header: '8. Effort og harness engineering' -->

# Effort og extended thinking

Kontroller hvor mye Claude tenker med `/effort`.

| Level | When to use |
|---|---|
| `low` | Enkle redigeringer, formattering |
| `medium` | Standard — de fleste utvikleroppgaver |
| `high` | Komplekse refaktoreringer, vanskelige bugs |
| `max` | Maksimal resonnementsdybde |

Standard er `auto` — Claude velger nivå basert på kompleksiteten.

Tips: skriv `ultrathink` i prompten for å tvinge maksimal resonering.

---

# Harness engineering — OpenAI

<style scoped>
.intro {
  opacity: 0;
  animation: rise 0.6s ease-out 0.1s forwards;
}
.intro .zero {
  color: #cf7b3e;
  font-weight: 700;
  position: relative;
}
.intro .zero::after {
  content: '';
  display: inline-block;
  width: 0.15em;
  height: 1em;
  background: #cf7b3e;
  margin-left: 0.15em;
  vertical-align: -0.15em;
  animation: blink 1s steps(1) 3;
}
table { opacity: 0; animation: rise 0.5s ease-out 0.6s forwards; }
table tr:nth-child(1) td { animation: rise 0.5s ease-out 0.7s backwards; }
table tr:nth-child(2) td { animation: rise 0.5s ease-out 0.95s backwards; }
table tr:nth-child(3) td { animation: rise 0.5s ease-out 1.2s backwards; }
@keyframes rise {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}
</style>

<p class="intro">OpenAI bygde et helt nytt produkt med <span class="zero">0</span> linjer manuelt skrevet kode.</p>

| | |
|---|---|
| **~1M lines of code**, ~1,500 PRs merged | 3 engineers, vokste til 7 |
| 3.5 PRs per engineer per dag | Tomt repo aug 2025 → intern beta etter 5 mnd |
| Estimert til 1/10 av tiden manuelt | Enkeltoppgaver kjørte 6+ timer uten inngripen |

---

# Feedback loops

<style scoped>
.loop-icon {
  position: absolute;
  top: 50px;
  right: 60px;
  width: 120px;
  height: 120px;
  animation: spin 2.5s linear 3;
  filter: drop-shadow(0 0 12px rgba(207, 123, 62, 0.45));
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
</style>

<svg class="loop-icon" viewBox="0 0 100 100">
  <path d="M 14 50 A 36 36 0 0 1 50 14" stroke="#cf7b3e" stroke-width="14" fill="none" stroke-linecap="round"/>
  <polygon points="74,14 50,0 50,28" fill="#cf7b3e"/>
  <path d="M 86 50 A 36 36 0 0 1 50 86" stroke="#cf7b3e" stroke-width="14" fill="none" stroke-linecap="round"/>
  <polygon points="26,86 50,72 50,100" fill="#cf7b3e"/>
</svg>

<div style="font-size: 0.8em;">

Gi Claude verktøy som lar den verifisere sitt eget arbeid:

- **Claude må kunne "se" sitt eget arbeid** — slik kan den oppdage feil og rette dem
- **Tester** — Claude kan kjøre dem og se om noe er galt
- **Linter og typesjekker** — umiddelbar tilbakemelding
- **Reviewer-agent** — en annen agent som vurderer output kritisk
- **Definition of done i `CLAUDE.md`** — klare kriterier for når arbeidet er ferdig

Når Claude har disse verktøyene, kan den iterere til kriteriene er oppfylt.

</div>

---

<!-- _header: '' -->

# Tips

<style scoped>
.create-anim {
  position: absolute;
  top: 40px;
  right: 50px;
  width: 170px;
  height: 170px;
  pointer-events: none;
}
.particle, .core, .core-inner, .shockwave, .shockwave-2 {
  position: absolute;
  top: 50%;
  left: 50%;
  border-radius: 50%;
}
.particle {
  background: radial-gradient(circle, #ffd6ad 0%, #cf7b3e 55%, rgba(207, 123, 62, 0) 100%);
  opacity: 0;
  filter: blur(0.4px);
  animation: fly-in 4s cubic-bezier(0.55, 0, 0.7, 1) 3;
}
.particle.p1  { --tx: 72px;  --ty: -58px; width: 12px; height: 12px; margin: -6px 0 0 -6px;       animation-delay: 0s; }
.particle.p2  { --tx: -52px; --ty: -64px; width: 9px;  height: 9px;  margin: -4.5px 0 0 -4.5px;   animation-delay: 0.08s; }
.particle.p3  { --tx: 58px;  --ty: 56px;  width: 11px; height: 11px; margin: -5.5px 0 0 -5.5px;   animation-delay: 0.16s; }
.particle.p4  { --tx: -68px; --ty: 50px;  width: 8px;  height: 8px;  margin: -4px 0 0 -4px;       animation-delay: 0.04s; }
.particle.p5  { --tx: 5px;   --ty: -78px; width: 10px; height: 10px; margin: -5px 0 0 -5px;       animation-delay: 0.22s; }
.particle.p6  { --tx: -78px; --ty: -8px;  width: 11px; height: 11px; margin: -5.5px 0 0 -5.5px;   animation-delay: 0.28s; }
.particle.p7  { --tx: 78px;  --ty: 8px;   width: 9px;  height: 9px;  margin: -4.5px 0 0 -4.5px;   animation-delay: 0.12s; }
.particle.p8  { --tx: -12px; --ty: 78px;  width: 10px; height: 10px; margin: -5px 0 0 -5px;       animation-delay: 0.20s; }
.particle.p9  { --tx: 38px;  --ty: -72px; width: 7px;  height: 7px;  margin: -3.5px 0 0 -3.5px;   animation-delay: 0.32s; }
.particle.p10 { --tx: -42px; --ty: 72px;  width: 8px;  height: 8px;  margin: -4px 0 0 -4px;       animation-delay: 0.36s; }
.particle.p11 { --tx: 70px;  --ty: -28px; width: 7px;  height: 7px;  margin: -3.5px 0 0 -3.5px;   animation-delay: 0.40s; }
.particle.p12 { --tx: -70px; --ty: 32px;  width: 9px;  height: 9px;  margin: -4.5px 0 0 -4.5px;   animation-delay: 0.18s; }

@keyframes fly-in {
  0%   { transform: translate(var(--tx), var(--ty)) scale(0.4); opacity: 0; }
  8%   { opacity: 0.4; }
  18%  { opacity: 1; }
  55%  { transform: translate(0, 0) scale(0.85); opacity: 1; }
  62%  { transform: translate(0, 0) scale(0.2); opacity: 0; }
  100% { transform: translate(var(--tx), var(--ty)) scale(0.4); opacity: 0; }
}

.core {
  width: 48px;
  height: 48px;
  margin: -24px 0 0 -24px;
  background: radial-gradient(circle, #ffd6ad 0%, #cf7b3e 45%, rgba(207, 123, 62, 0) 100%);
  opacity: 0;
  animation: core-emerge 4s cubic-bezier(0.34, 1.56, 0.64, 1) 3;
}
@keyframes core-emerge {
  0%, 50% { transform: scale(0); opacity: 0; }
  60%     { transform: scale(1.6); opacity: 1; }
  68%     { transform: scale(0.92); opacity: 1; }
  74%     { transform: scale(1.04); opacity: 1; }
  82%     { transform: scale(1); opacity: 0.85; }
  100%    { transform: scale(0.7); opacity: 0; }
}

.core-inner {
  width: 18px;
  height: 18px;
  margin: -9px 0 0 -9px;
  background: #fff5e0;
  box-shadow: 0 0 22px rgba(255, 245, 224, 0.95);
  opacity: 0;
  animation: core-inner 4s cubic-bezier(0.34, 1.56, 0.64, 1) 3;
}
@keyframes core-inner {
  0%, 55% { transform: scale(0); opacity: 0; }
  62%     { transform: scale(1); opacity: 1; }
  78%     { transform: scale(0.65); opacity: 0.45; }
  100%    { transform: scale(0); opacity: 0; }
}

.shockwave {
  width: 32px;
  height: 32px;
  margin: -16px 0 0 -16px;
  border: 2px solid #cf7b3e;
  opacity: 0;
  animation: shockwave 4s cubic-bezier(0.22, 0.61, 0.36, 1) 3;
}
.shockwave-2 {
  width: 32px;
  height: 32px;
  margin: -16px 0 0 -16px;
  border: 1px solid #cf7b3e;
  opacity: 0;
  animation: shockwave 4s cubic-bezier(0.22, 0.61, 0.36, 1) 0.18s 3;
}
@keyframes shockwave {
  0%, 56% { transform: scale(0.5); opacity: 0; border-width: 2px; }
  62%     { transform: scale(1); opacity: 0.95; border-width: 2px; }
  100%    { transform: scale(4); opacity: 0; border-width: 0.5px; }
}
</style>

<div class="create-anim">
  <div class="particle p1"></div>
  <div class="particle p2"></div>
  <div class="particle p3"></div>
  <div class="particle p4"></div>
  <div class="particle p5"></div>
  <div class="particle p6"></div>
  <div class="particle p7"></div>
  <div class="particle p8"></div>
  <div class="particle p9"></div>
  <div class="particle p10"></div>
  <div class="particle p11"></div>
  <div class="particle p12"></div>
  <div class="core"></div>
  <div class="core-inner"></div>
  <div class="shockwave"></div>
  <div class="shockwave-2"></div>
</div>

Nyttige funksjoner som er verdt å kjenne til:

- **`/theme`** — lag og bytt mellom egne fargetema; plugins kan også levere temaer
- **`/powerup`** — interaktive leksjoner med animerte demoer av funksjoner og arbeidsflyter
- **`/insights`** — innsikt i sesjonen: hvilke skills som ble brukt og hvordan Claude jobbet
- **`/recap`** — oppsummering av sesjonen, nyttig når du kommer tilbake til en lang økt

---

<!-- header: '9. Bygg med Claude Code' -->

# Bygg med Claude Code

<div style="display: flex; align-items: center; gap: 2rem;">
<div style="flex: 1; font-size: 0.85em;">

**Det viktigste:** få Claude til å verifisere sitt eget arbeid.

Velg et åpent API du kjenner til:
- **Yr** — værdata etter koordinater: https://developer.yr.no
- **PokeAPI** — Pokemon-data: https://pokeapi.co/docs/v2

Dere bestemmer selv om det skal være CLI, webapp, REST API eller noe annet. Bruk et språk du kjenner godt nok til å vurdere outputen — vi vil verifisere det Claude produserer, ikke full vibe coding.

</div>
<div style="flex-shrink: 0;">
  <img src="images/build-workshop.svg" width="280" height="213"/>
</div>
</div>

---

<!-- header: '' -->

# Neste gang?

<div style="display: flex; align-items: center; gap: 2rem;">
<div style="flex: 1; font-size: 0.85em;">

- **MCP servers** — koble Claude til GitHub, databaser og interne API-er
  - Se [JavaZone 2025-foredraget](https://2025.javazone.no/en/program/1674ee6a-7025-41c9-a9ec-c73e069a0c2b)
- **Multi-agent workflows** — orkestrere flere agents i parallell
  - **Beads** — issue tracker for AI-agenter: https://github.com/gastownhall/beads
- **Remote agents** — planlagte og hendelsesdrevne Claude-jobber
  - Kjør Claude Code som del av en GitHub Actions-flyt
- **Git-kommandoer** — `git worktree` for parallelle agent-arbeidsflyter

</div>
<img src="images/neural-network.svg" width="200" height="200" style="flex-shrink: 0;"/>
</div>

---

<!-- _class: title -->

<div class="title-layout">
<div class="title-text">

# Spørsmål?

</div>
<div class="title-image" style="flex: 0 0 auto;">

<img src="images/neural-network.svg" style="width: 480px; height: auto;"/>

</div>
</div>
