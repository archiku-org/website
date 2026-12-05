# AGENTS.md — Archiku website

Project facts for agent sessions working in this repo. Global discipline
(`~/.yoker/AGENTS.md`) and organization rules (`../AGENTS.md`) stack above
this file; nothing is duplicated here.

## What this repo is

The public Archiku website. A Jekyll static site (GitHub Pages
stack, `github-pages` gem pins Jekyll 3.9) that builds from data:
a single-page homepage, plus the case study, its published analysis,
the use-case pages, `/faq/`, `/team/` and `/blog/`. CNAME pins the
custom domain.

## Positioning (owner-decided 2026-12, supersedes the 2026-10 offer framing)

Archiku is the **independent R&D initiative of 2Know BV** in agentic
workflows for complex enterprise domains. Software archaeology is the
first proving ground; the end-goal is a **virtual companion analyst**
that supports any analysis effort, not limited to software, with human
judgement remaining authoritative. Keeping published knowledge alive is
one capability of that analyst, not the destination itself. The site is
a showcase of that research, and it supports Christophe's enterprise
architecture consulting practice.

- **The current offering remains offered**: everything demonstrated on
  the site can be commissioned through 2Know BV consulting. Say this in
  capability framing ("commissioned through 2Know BV consulting"),
  never as a productised funnel.
- **No published prices, fee amounts, tier ladders, turnaround SLAs or
  intake mechanics.** No "Phase 0", no "fixed fee", no "48 business
  hours", no "risk-free", no credits, no SLOC-based tier pricing. Scope
  and approach are tailored per engagement; proposals come out of a
  conversation (`contact@archiku.com`).
- **Status vocabulary for capabilities** (use consistently):
  - *Demonstrated in Financials*: proven in the published case study,
    commissionable today.
  - *Implemented in Prototype*: working in the current pipeline.
  - *Research Direction*: active R&D toward the end-goal, no launch
    dates, future tense always.
- Measured findings (12.2 manual analyst-days vs. 2 for the Archiku run,
  200 lines/hour reading baseline, 32.8 agent-days of internal review)
  are **observed results of the Financials experiment** — keep them,
  label them as measured results, never as delivery promises.

## Where the truth lives

- **The homepage is driven by `_data/index.yaml`** (`meta:`, `footer:`
  and `sections:`; rendered by `index.html` via the `content` layout).
- **Every other page has its own data file** in `_data/`:
  `case-study.yaml`, `functional-analysis.yaml`, `faq.yaml`,
  `follow-up.yaml`, `acquire.yaml`, `modernize.yaml`, `usecases.yaml`,
  `team.yaml`, `blog.yaml`. Templates render from data; do not hardcode
  copy in HTML.
- `navigation.yaml` holds the navbar entries to other pages (Security,
  Team, FAQ, Blog, Case Study). In-page sections appear in the navbar
  automatically when they carry a `nav_label`.
- `setup.yaml` (`root:`) is the base root for navbar/anchor links; it is
  `/` on the live site.
- Section `id` values drive anchors and navbar entries — renaming an id
  touches nav + any `#anchor` references in all data files and posts.
- **Authoritative offering content lives in `../hq/offering/`**
  (`core-message.md`, `website-copy.md`, `prose.md`) plus
  `../hq/consolidated.md`. For anything about the offering, pricing or
  roadmap, check HQ before writing. Back-port rule (§15c): HQ only adopts
  website wording the owner has explicitly confirmed. HQ still carries
  the pre-December offer framing on pricing and Phase 0; this file and
  the live site set the current truth.

## Copy rules (locked, from hq/offering/prose.md)

- No em-dashes, no semicolons. Short paragraphs.
- British-leaning spelling: "organisation", "artefacts", **"judgement"**.
- Locked vocabulary: "validated baseline analysis", "the Vault",
  **"analyst-days"** (never "man-days"), persona names as written.
- Spelling: **"Metamodel"** (one word), never "meta-model"/"MetaModel".
- Commercial language rules live in **Positioning** above: no prices,
  fees, SLAs, intake mechanics or dated launch promises anywhere.
- Roadmap capabilities are described in future tense ("will watch",
  "will keep current", "the research is building toward"), never present
  tense, never launch dates.
- Claims stay process-accurate, not outcome-absolute: the Vault
  "enforces" structure (never "guarantees"); NIS2 wording is "management
  is held accountable" (never "personally liable"); quality statements
  cite the measured evidence (logged review effort) instead of verdicts
  ("at least on par").

## Human-in-the-loop framing (owner-decided 2026-11-16)

Archiku does NOT hand-check every fact with humans — never imply it. The
value proposition: Archiku takes on the cumbersome work of sifting through
the codebase and delivers ready-to-use, human-level facts, giving the
client's analysts and business people a jumpstart. **They are the human in
the loop.** The pipeline is phased: 1) the codebase is mapped into
structural facts, 2) every analysis fact is anchored onto those structural
facts, 3) review passes resolve objections, 4) narratives are derived on
top of the facts. Where Christophe appears, the message is that he
**trains the agents and the agentic loops** on his 25 years of experience
and the Archiku Analysis Metamodel; that training is the added value on
this front. Reviewing is agentic: phrase it as "hardened in multi-pass
agentic review" or "reviewed by multiple agents in multiple passes" —
never "structurally validated by a seasoned analyst" or "before human
validation".

## The case study's real/illustrative boundary (locked)

The Financials story is fictional: its people (John, Alice, Peter), the
decisions and the development agency, including the rebuild scenario,
are an illustrative narrative embedding the analysis. The analysis, the
run that produced it and the published reports are real. This boundary
must stay explicit wherever the story is told (case-study hero closing,
story intro, final beat, third blog post).

## Homepage flow (owner-approved 2026-10; process + pricing removed 2026-12)

hero (outcome-first: kicker, motto as title, outcome tagline, opener)
→ tracks ("Three ways in, no wrong door") → use cases → value →
benefits → deliverables → method → about → contact. The tracks section
is the single CTA-block; the hero itself carries no buttons.

## Build & verification

- Makefile targets: `make build` (bundle exec jekyll build), `make serve`
  (auto-reloading preview), `make install`, `make update`. No check/test
  targets — the build IS the gate (YAML parse + render).
- **A `make serve` usually runs during website sessions** (owner watches
  live). Do NOT run `make build` after every tweak — only as the final
  gate before committing.
- Working files must never appear in `_site/` (the live site):
  `_config.yml` excludes `README.md`, `local/`, `TODO.md`, `AGENTS.md`,
  `Makefile`, `yoker.toml`, `SESSION.md` (plus Gemfile/lock, vendor,
  CNAME). `.gitignore` covers build artifacts, `local/` and `SESSION.md`;
  AGENTS.md / README.md / TODO.md are repo files and belong in git. If
  adding a working file, add it to `exclude:`.
- Design system: Bootstrap 5.2 CDN + Lato + brand orange `#f4623a`.
  Deliberately small type scale (see css/styles.css header); owner
  rejected many font sizes before.
- Section types available in `_includes/sections/`: badge-cards,
  blog-index, cta, faq, hero, intro, numbered-cards, paragraphs,
  pricing-table, profiles, split, steps, story, tabs, tracks,
  usecase-groups, values. `pricing-table.html` and `steps.html` are
  currently orphaned (kept deliberately for future reuse).

## Owner-made design decisions to respect

- The method section (`#method`) carries a translucent metamodel
  watermark (`img/metamodel.png`, opacity 0.12, multiply blend, linear
  dissolve mask). Owner verdict "looks gorgeous" — do not "improve" it
  away.
- The hero shows the outcome first ("Know what your software actually
  does.") with the motto "Uncovering the essence. Keeping it alive."
  as its title line; the archaeology branding stays, but never as the
  first thing a visitor must decode. The hero kicker is
  "AI-Augmented Functional Analysis" (aligned with the tagline image
  assets); the R&D framing lives in the `opener_sub`.

## Session habits that worked here

- Owner hand-edits the data files mid-session: re-read the file fresh
  before any further edit; never batch same-file updates.
- `SESSION.md` holds volatile session handoff (gitignored, never
  committed).
- Commit style: atomic commits, conventional prefixes, trailer
  `🤖 Implemented together with Yoker`. Push only on owner approval.
