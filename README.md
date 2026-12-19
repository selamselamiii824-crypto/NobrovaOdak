# Nobrova — Attention Measurement & Focus Training

Nobrova measures how scattered your attention is with three short tests, turns the results into a single 0–100 focus score and tells you which component to work on. Then it offers training matched to that weak component and a daily plan that places the training into hours.

Live: https://selamselamiii824-crypto.github.io/NobrovaOdak/
Repo: https://github.com/selamselamiii824-crypto/NobrovaOdak

## What is inside

| File | What it is |
|---|---|
| `index.html` | The whole site: HTML + CSS + JS in one file, no external libraries. |
| `proje-hikayesi.md` | Project story (Turkish, Markdown). |
| `project-story.md` | Project story (English, Markdown). |
| `index-yedek.html` | Previous visual version, kept as a backup. |

## The three tests

1. **Sustained attention** — 40 letters appear one by one; tap only on **X**. Score = correct-tap rate − false-alarm rate × 0.8.
2. **Selective attention** — two coloured words; type only the word in the **same** colour. Score = accuracy × speed factor.
3. **Reaction control** — tap when the square turns **green**, hold back on **red**. Score = speed score × control − 8 per false tap.

Focus score = mean of the tests you took. Levels: 0–39 scattered, 40–69 fluctuating, 70–100 gathered.

## Principles

- **Rule-based, not a black box.** No external AI service is called; every score comes from a fixed rule written on the page (see the *Transparency* section).
- **Data stays on the device.** All computation happens in the browser; nothing is uploaded. Theme and language preferences are kept in `localStorage`.
- **Not a medical diagnostic tool.** The score reflects performance on these three tasks only.
- **No dependencies.** One file, no build step, no package manager.

## Languages & theme

14 languages in the selector (tr, en, zh, hi, es, fr, ar, bn, pt, ru, id, de, ja, ko). Full text in Turkish and English; the other languages translate the main interface and open the tests in English. Dark/light mode follows the system and can be toggled; the choice is remembered.

## Sources

Posner & Petersen (1990) attention networks · Eriksen & Eriksen (1974) response conflict · Conners (2000) continuous performance test tradition.

## Running locally

Open `index.html` in a browser. That is all.
