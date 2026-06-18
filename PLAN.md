# Spanish Conjugation Master — v1 Engine Plan

## Goal

Turn the quiz into a **memory system**: retrieval practice + real spacing +
adaptive difficulty + rule/schema learning + visible mastery. Keep every
proven thing already there (typing recall, accent tolerance, immediate
feedback, example sentences, interleaving, gamification).

### Evidence base
- **Retrieval practice / testing effect** — Roediger & Karpicke 2006
- **Spacing effect / forgetting curve** — Ebbinghaus; Cepeda et al. 2006
- **Desirable difficulties / ZPD** — Bjork & Bjork
- **Interleaving** — Rohrer & Taylor
- **Schema & rule learning** for transfer
- **Metacognition / calibration** — Dunlosky, Koriat
- **Deliberate practice** — Ericsson
- **Errorful learning + corrective feedback** — Kornell, Hays & Bjork 2009

---

## Files

**New**
- `src/srs.js` — Leitner scheduler, selection, stats. Pure functions over one data object.
- `src/patterns.js` — pattern-family library (rule text) + verb→family tags.
- `src/storage.js` — versioned localStorage load/save + export/import + reset.
- `src/MasteryMap.jsx` — the Progress tab.

**Modified**
- `src/SpanishConjugationGame.jsx` — wire engine, restructure modes, add Progress tab, pattern-aware feedback, days-streak.
- `src/verbDatabase.js` — add `pattern` tags + per-(verb,tense) difficulty.
- `index.html` — fix entry: `/src/main.jsx` → `/src/main.tsx`.

---

## 1 · Data model (the spine)

```js
// localStorage key: "scm_progress_v1"
{
  version: 1,
  cells: {
    "tener|pretérito|yo": { box: 0, due: 1718668800000, lastSeen, reps, correct, lapses, accentSlips },
    // ...
  },
  daysStreak: { count, lastDay: "2026-06-18", longest },
  bestRun: 0,            // migrated from old spanishConjugationBestStreak
  createdAt
}
```

Cell key = `verb|tense|person`. No record = unseen.

The unit of knowledge is the **(verb × tense × person) cell**, not the verb.
`#1` writes this record, `#2` and `#4` read it, `#3` annotates it.

---

## 2 · Leitner scheduler (#1 — persistent spaced repetition)

| Box | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|-----|---|---|---|---|---|---|---|
| Due in | same session (~6 Qs later) | 1d | 3d | 7d | 16d | 35d | 90d (mastered) |

- **Correct** → `box + 1`, reschedule.
- **Accent-only** → counts correct, `accentSlips + 1` (map flags "knows it, drops the accent"). The existing "just remember the accent" note stays.
- **Wrong / timeout** → `box = 0`, `lapses + 1`, re-queue ~6 items later (immediate active correction).
- **New cells** introduced only when the due queue is light, **easiest difficulty first**, soft cap ~8–10/session (anti-overwhelm).
- **Return-after-gap:** if a big pile comes due, Review shuffles and serves batches of ~20 ("X remaining").

> Note: a simple Leitner box system is ~80% of FSRS's benefit. The data model
> (reps, lapses, lastSeen) stays FSRS-compatible for a later upgrade with no migration.

---

## 3 · Selection & difficulty (#2 — adaptive, not uniform random)

Per-(verb, tense) difficulty 1–5:
- regular present / imperfect = **1**
- regular future / preterite = **2**
- stem-change, go-verb, yo-irregular present = **2–3**
- irregular future = **3**
- **irregular preterite (strong stems, ser/ir) = 4–5**

Selection by mode:
- **Review** = due queue only, most-overdue first; can finish → "All caught up ✅."
- **Practice** = due → new (capped) → weakness-weighted; never runs dry.
- **Drill** = either, filtered to a slice.
- Coverage guard: no same cell within N questions, no 3-same-verb in a row (preserves interleaving).

Replaces the streak-based `level` gate with mastery-based introduction.

---

## 4 · Pattern teaching (#3 — deep understanding, not 672 facts)

Tag each verb; feedback explains the **rule** instead of "it's irregular, good luck."

- **Regular** -ar / -er / -ir
- **Orthographic -gar** (g→gu): llegar → *llegué*
- **-cer → -zco** (yo): conocer → *conozco*
- **Stem e→ie**: pensar, querer, tener, venir · **o→ue**: poder · **e→i**: decir
- **Go-verbs** (yo -go): tener, poner, salir, traer, hacer, decir, venir
- **Yo-only irregular**: dar (doy), ver (veo), saber (sé), estar (estoy)
- **Preterite u/strong-stem** (-e, -iste, -o…): tener (tuv-), estar (estuv-), poder (pud-), poner (pus-), saber (sup-)
- **Preterite i-stem**: hacer (hic-/hizo), querer (quis-), venir (vin-)
- **Preterite j-stem** (-jeron): decir (dij-), traer (traj-)
- **Preterite ser = ir** (fui…) · **dar/ver short** (di, vi…)
- **Imperfect irregulars** (only 3): ser (era), ir (iba), ver (veía)
- **Future/conditional irregular stem**: tendr-, pondr-, saldr-, vendr-, podr-, sabr-, har-, dir-, querr-

Feedback joins the missed cell to its family ("`tener` = e→ie stem-change **and**
go-verb: *tien-*es but *teng-*o"). Optional "Learn this pattern" card before a family drill.

---

## 5 · Mastery Map (#4 — metacognition + deliberate practice)

The Progress tab:
- **Heatmap:** rows = verbs (collapsible by pattern family), cols = tenses.
  Gray = unseen · **red = weak** (box 0–1 / recent lapse) · yellow = learning ·
  green = strong · deep-green = mastered · "due" ring overlay.
- **Per-tense bars** (e.g. Present 92% / Preterite 41%) — see the *shape* of weakness.
- **Weakest cells** ranked list.
- **Drill buttons**: a tense, a verb, a family, or "my 10 weakest."
- Click a cell → its conjugation + pattern + your history.

---

## 6 · Modes & UI

- Tabs: **Practice · Review · Progress**.
- **Survival removed** (it punished the mistakes that drive learning); the `alert()` game-over is gone.
- **Timed retired** → returns in PR 4 as a mastered-items Fluency round.
- Headline metrics: 🔥 **days-practiced** + **"N due today."** Daily goal = clear the due queue.
- Session run-streak + confetti kept, demoted from the top spot.
- First-run: land in Practice (queue empty) and introduce easy cells.
- Footer: Export / Import / Reset progress.
- All existing post-answer feedback (correctness, accent note, example sentence, full table) retained.

### Spanish variety
European Spanish — **vosotros is a full practice target**; examples stay Spain-flavored.
(`vos` can be added later as an option.)

---

## 7 · PR 4 (follow-on) — same engine, more surface

- **Fluency round**: the retired timer, reborn — *mastered cells only*, ~5s window, accuracy-first scoring (builds automaticity once an item is already known).
- **Content expansion** (order): conditional → present perfect → present subjunctive → imperative; plus more high-frequency verbs (seguir, dormir, pedir, empezar, volver, jugar, oír, leer…). All slot into the existing cell model and map for free.

---

## 8 · Edge cases handled

- StrictMode-safe hydration (localStorage read in `useState` initializer, not an effect).
- try/catch graceful degrade if storage is unavailable (falls back to in-memory).
- `v1` schema + migration of old `spanishConjugationBestStreak`.
- Overdue batching for long absences.

---

## Delivery

- **Build A = PRs 1–3 combined** (sections 1–6 + entry-point fix) on branch
  `claude/jolly-ride-c2q1o8`. Internally sequenced engine → selection → map →
  patterns, shipped together.
- **Build B = PR 4** (section 7) as the fast-follow.

---

## What we keep vs. change

**Keep (already evidence-aligned):** typing recall, accent tolerance with a nudge,
immediate + elaborative feedback, example sentences, full-table reference,
interleaving, gamification (streak/confetti).

**Change:** add durable per-cell memory + real spacing schedule; adaptive
difficulty-aware selection; rule/pattern feedback; mastery map + targeted drills;
restructure modes (cut Survival, retire Timed); reframe streak to days-practiced.
