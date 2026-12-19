# caveman skill

Terse answer mode for Claude. Drops filler, pleasantries, hedging and (in `full` mode) articles, while keeping full technical accuracy. Code blocks, commands and error messages stay exact.

---

## Install

The skill lives in `.claude/skills/caveman/SKILL.md`, so Claude Code loads it in every session opened in this repository.

To use it in all your projects, copy the folder to your personal skills:

```bash
mkdir -p ~/.claude/skills && cp -r .claude/skills/caveman ~/.claude/skills/
```

---

## What it saves

Measured on 2026-12-19 with Claude Code 2.1.353: the same French question about a React re-render, asked twice in each setup.

| | Output tokens (mean) | Words (mean) |
|---|---|---|
| Without skill | ~930 | ~325 |
| `/caveman full`, first version (words only) | ~575 | ~185 |
| `/caveman full`, current version (also cuts structure, French rules) | ~350 | ~105 |

About **60% fewer output tokens** with the current version, against about 40% for the first one; the original claim of ~75% was not reached. Two runs on one question show a trend, not a guarantee: savings depend on how much of an answer is prose, since code is never compressed. Input tokens (your context, files, tool results) are not reduced at all; loading the skill adds about 1,000 input tokens.

---

## Trigger phrases

- `caveman mode`, `talk like caveman`, `use caveman`
- `mode caveman`, `parle comme un caveman`
- `/caveman` (optionally with a level: `/caveman lite`)

---

## Intensity levels

Switch anytime with `/caveman <level>`. Default is **full**.

| Level | Style |
|-------|-------|
| `lite` | No filler or hedging. Articles and full sentences kept. Professional but tight. |
| `full` | Drop articles. Fragments OK. Short synonyms. Classic caveman. |
| `ultra` | Abbreviate everything (DB/auth/fn/req/res). Arrows for causality. One word when one word enough. |
| `wenyan-lite`, `wenyan-full`, `wenyan-ultra` | Experimental classical Chinese styles. They cut characters, not necessarily tokens (Chinese characters often cost a token or more each). Not measured. |

---

## Languages

Works in English and French: the skill answers in the user's language and has French rules (articles le/la/les/un/une/des, filler such as « en fait », « du coup », politeness formulas).

---

## Quick example

**Prompt:** "Why does my React component re-render?"

| Level | Response |
|-------|----------|
| lite | "Your component re-renders because you create a new object reference each render. Wrap it in `useMemo`." |
| full | "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`." |
| ultra | "Inline obj prop → new ref → re-render. `useMemo`." |

---

## Auto-clarity exceptions

Caveman mode pauses for:

- Security warnings
- Irreversible or destructive action confirmations
- Multi-step sequences where fragment order risks misread
- Situations where the user is confused
- Strategy or decision analysis, where the reasoning is the point

It resumes right after the critical part.

---

## Boundaries

- Code, commits, and PRs: always written normally regardless of level.
- Level persists across the session until changed.
- `stop caveman`, `normal mode` or `mode normal` exits caveman entirely.
