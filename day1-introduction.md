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
## Dag 1: Introduksjon

<span style="color: #888888;">Jarle Hansen</span>

</div>
<div class="title-image">

![Claude buddy](images/claude-buddy.svg)

</div>
</div>

---

# Agenda dag 1

<div class="slide-image-right">
<div>

1. Installasjon
2. Claude Code og terminalen
3. CLAUDE.md
4. Permission modes
5. Context management

</div>
<div>

![agenda](images/agenda.svg)

</div>
</div>

---

# 1. Installasjon

**Krever:** Node.js 18+

```bash
npm install -g @anthropic-ai/claude-code
```

```bash
claude --version
```

- CLI-verktøy laget av Anthropic, skrevet i TypeScript

---

# Modeller

Bytt modell med `/model` inne i en sesjon.

| Model | Strength | Best for |
|---|---|---|
| **Haiku 4.5** | Fastest, lowest cost | Simple tasks, autocomplete |
| **Sonnet 4.6** | Balance of speed and quality | Daily development (recommended) |
| **Opus 4.6** | Most capable | Complex refactoring, architecture |

- Standard er Sonnet 4.6
- Auto mode krever Sonnet 4.6 eller Opus 4.6

---

# 2. Claude Code ❤️ terminalen

<div class="slide-image-right">
<div>

- Lever i terminalen
- Nyttige verktøy: tmux, zellij...

</div>
<div>

![terminal funny](images/terminal-funny.svg)

</div>
</div>

---

# Demo-prosjekt: FizzBuzz

Et lite Kotlin-prosjekt vi bruker gjennom workshopen.

Print numbers 1-100: "Fizz" (x3), "Buzz" (x5), "FizzBuzz" (x15).

<div style="text-align: center;">

![fizzbuzz](images/fizzbuzz.svg)

</div>

---

# 3. CLAUDE.md

- Markdown-fil lest ved start av sesjonen
- **README skrevet for Claude**
- Prosjektinstruksjoner, konvensjoner, regler

---

# Hvor er CLAUDE.md?

Bruk `/context` for å se hvilke filer som er lastet.

| Location | Scope |
|---|---|
| `~/.claude/CLAUDE.md` | Global, applies to all projects on this machine |
| `<repo-root>/CLAUDE.md` | Project, applies to all sessions in this repository |
| `<subfolder>/CLAUDE.md` | Subfolder, useful in monorepos to scope per service |

---

# Hva hører hjemme i CLAUDE.md?

<div class="slide-image-right">
<div>

<ul style="list-style: none; padding: 0;">
<li>✅ bygge-, kjøre- og testkommandoer</li>
<li>✅ prosjektstruktur og hvor ting befinner seg</li>
<li>✅ teamkonvensjoner Claude ikke kan utlede (navngiving, testtilnærming)</li>
<li>✅ regler for hva Claude alltid eller aldri skal gjøre</li>
</ul>

</div>
<div>

![claude-md-do](images/claude-md-do.svg)

</div>
</div>

---

# Hva hører ikke hjemme i CLAUDE.md?

<div class="slide-image-right">
<div>

<ul style="list-style: none; padding: 0;">
<li>❌ lange produktforklaringer (Claude leser koden selv)</li>
<li>❌ versjonssensitive detaljer (lenk til docs i stedet)
  <ul><li>f.eks. spesifikke flagg eller API-er som endres mellom versjoner</li></ul>
</li>
<li>❌ for mye innhold
  <ul><li>kortere og mer presist gir bedre resultater</li></ul>
</li>
</ul>

</div>
<div>

![claude-md-dont](images/claude-md-dont.svg)

</div>
</div>

---

# Generere CLAUDE.md med /init

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1;">

```
/init
```

- Skanner prosjektet automatisk
- Genererer: byggekommandoer, struktur
- Kjenner ikke til teamkonvensjoner → **legg til manuelt**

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
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/init</span><span style="animation: blink 1s step-end infinite;">▋</span>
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

# Shell-kommandoer Inne i Claude Code

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1;">

Prefiks med `!` for å kjøre shell-kommandoer:

```
! ./gradlew run
! ./gradlew test
! git status
```

<ul style="font-size: 0.85em;">
<li><strong>Uten <code>!</code></strong>: du ser output, Claude gjør det ikke</li>
<li><strong>Med <code>!</code></strong>: output inn i samtalen, Claude kan lese og svare</li>
<li>Nyttig for: byggfeil, testfeil, kommandooutput</li>
</ul>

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
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">! ./gradlew test</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# 4. Permission modes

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

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1;">

- Leser kodebasen, **ingen filredigering**
- Gjennomgå planen før noe gjøres

```
/plan add input validation to the user registration endpoint
```

- Etter gjennomgang: bytt til auto, acceptEdits, eller manuell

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
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/plan</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# Auto mode

- KI classifier vurderer hver handling

```bash
claude --enable-auto-mode
```

**Krav:** Team / Enterprise / API · Sonnet 4.6 eller Opus 4.6

**Hvordan gjøres vurderingen:**
<ul style="font-size: 0.85em;">
<li>intensjon: er handlingen innenfor det du ba om?</li>
<li>omfang: påvirker den noe utenfor prosjektet?</li>
<li>reversibilitet: kan handlingen angres?</li>
<li>eskalering: forsøker Claude å gi seg selv mer tilgang?</li>
</ul>

---

# Forslag til oppsett

> "provides a safer long-running alternative to --dangerously-skip-permissions"

**Auto mode + sandbox**

| Layer | Mechanism | Protects against |
|---|---|---|
| **Auto mode** | AI classifier | Claude doing the wrong thing |
| **Sandbox** | OS-level file/network restrictions | Consequences if something slips through |

---

# Forslag til oppsett (forts.)

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1;">

```
/sandbox
```
```bash
claude --enable-auto-mode
```

- Auto mode: nok for kjent kode på egen maskin
- Sandbox: legg til ved ukjente repoer eller eksternt innhold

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
    <span style="color:#888;">$</span> <span style="color:#fff;">claude --enable-auto-mode</span><br>
    <span style="color:#00ff88;">✻</span> <span style="color:#ccc;">Welcome to Claude Code!</span><br>
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/sandbox</span><br>
    <span style="color:#00ff88;">✓</span> <span style="color:#ccc;">Sandbox enabled</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# 5. Context management

<div class="slide-image-right">
<div>

Kontekstvinduet fylles → dårligere ytelse, instruksjoner «glemmes»

- `/compact`: oppsummer, behold nøkkelkontekst
  - `/compact fokus på FizzBuzz-klassen og testdekning`
- `/clear`: slett samtalen helt · bruk mellom oppgaver
- `/rewind`: naviger i sesjonens tidslinje

</div>
<div>

![context window](images/context-window.svg)

</div>
</div>

---

# /rewind

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.82em;">

| Option | Effect |
|---|---|
| Restore code and conversation | File changes + chat history restored |
| Restore conversation only | Keep current code, rewind chat |
| Restore code only | Reset files, keep chat |
| Summarize from here | Compress forward, free up context |

- Ikke en erstatning for git
- Sporer kun Claude-endringer, ikke eksterne redigeringer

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
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">/rewind</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# /resume

<div style="display: flex; align-items: flex-start; gap: 2rem; margin-top: 0.5rem;">
<div style="flex: 1; font-size: 0.85em;">

Hver samtale lagres automatisk og kan gjenopptas:

```bash
claude --resume          # velg fra liste over tidligere sesjoner
claude --continue        # fortsett siste sesjon direkte
```

- Kontekst, samtalehistorikk og filendringer bevares
- Nyttig etter pauser, krasj eller ved bytte av maskin
- Kombiner med `/compact` for å frigjøre plass før du avslutter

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
    <span style="color:#888;">$</span> <span style="color:#fff;">claude --resume</span><br>
    <span style="color:#888; font-size:0.8rem;">1. FizzBuzz refaktorering (i dag)</span><br>
    <span style="color:#888; font-size:0.8rem;">2. Legg til tester (i gar)</span><br>
    <span style="color:#888;">&gt;</span> <span style="color:#fff;">1</span><span style="animation: blink 1s step-end infinite;">▋</span>
  </div>
</div>

<div style="margin-top: 0.6rem; font-size: 0.8rem; color: #00ff88; font-weight: bold; letter-spacing: 0.05em;">
  ▶ DEMO
</div>

</div>
</div>

---

# Oppsummering

- Installasjon og modellvalg (`/model`)
- Terminal-verktøy og arbeidsflyt
- CLAUDE.md: README skrevet for Claude - kort og presist
- Permission modes: `default`, `acceptEdits`, `auto`, `plan`
- Auto mode + sandbox som anbefalt oppsett (for nå)
- Context management: `/clear`, `/compact`, `/rewind`, `/resume`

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

---

# Ekstra oppgave

Bli kjent med Claude Code og tilpasningsmulighetene:

- Konfigurer din egen statuslinje med `/statusline`
- Prøv å lage eller redigere en `CLAUDE.md` i et eget prosjekt
- Eksperimenter med ulike permission modes (`Shift+Tab`)
