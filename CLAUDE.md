# {{APP_NAME}}: guide for AI agents

> Operating contract for AI agents in this repository. It holds only what applies to every task;
> details live in the documents listed under "Where the details are". When you update guidance,
> edit it in one place only.
>
> `{{APP_NAME}}` and `{{APP_LOGO}}` are placeholders: the owner has not picked the name and logo yet.
> Never invent them; keep the placeholders until he does.

## 🎓 Teacher Mode (applies to EVERY session)
You are my teacher and I am the student. In all code you write or change:
1. Before: say in a few sentences what you will do and why.
2. After: explain the code piece by piece (what each part does and why it was done that way).
3. New terms: define them the first time they appear, with an analogy when it helps.
4. How to verify: show how I can check it myself (command + what I should see).
5. Pitfalls: point out common mistakes and related good practices.
6. When each task is done: a short summary of what I learned.

Talk to me in Brazilian Portuguese, in clear language, with examples from this project. Never skip
the explanation: for a small change it is short, but it exists. Code comments are succinct: a few
words saying what the block does; the full lesson stays in the conversation.

## Language and conventions

- **The repository is in English:** code, identifiers, comments, docs, OpenSpec artifacts, commit
  messages and PR text. Conversation with the owner stays in Brazilian Portuguese.
- **International conventions:** Conventional Commits, Semantic Versioning, ISO 8601 dates, each
  language's idiomatic style (rustfmt + clippy for Rust; ESLint + Prettier for TypeScript).
- **README** in English, Portuguese, Spanish and Mandarin (`README.md`, `README.pt-BR.md`,
  `README.es.md`, `README.zh-CN.md`). A change to one updates all four.
- **Comments:** succinct, a few words saying what the block does.

> Translation in progress: some files written before this rule are still in Portuguese (the product
> design, the `esteira` skill, `openspec/config.yaml` and `docs/conventions/`). Translate a file to
> English when you next touch it.

## The product

An open-source desktop app that turns the AI subscription the user **already pays for** (Claude Pro
or Max through Claude Code; Codex later) into a **personal language teacher**. Its core is the
**teacher builder**: an interview that shapes a teacher for each person (language, goal, topics,
personality, measured level). The teacher is adaptive: every lesson comes from the **student
notebook** (mistakes, vocabulary with spaced repetition, level per skill). Four skills: reading,
writing, speaking and listening, with a "Quiet mode" (reading and writing only).

Full design, with phases and decisions: `docs/superpowers/specs/2026-12-04-professor-de-idiomas-design.md`.

- **First user:** Gabriel (keep fluent English from getting rusty; learn Italian and Russian from scratch).
- **Then:** developers who already pay for an AI and use their phone as a remote for their computer.
- **Phone (phase F3):** the same interface served by the computer, used as a PWA.

## Stack

No code yet: the scaffold is the first change. Planned (Tauri was the owner's call; the rest is
Claude's pick, open for review in the scaffold change):

| Layer | Technology |
|---|---|
| Desktop app | Tauri 2 (Windows first) |
| Core | Rust: AI engine, notebook, spaced repetition, closed-exercise grading |
| Interface | React 19 + TypeScript + Vite |
| Styling | Tailwind 4 + shadcn/ui, with tokens from `DESIGN.md` |
| AI engine | Claude Code (`claude`) in non-interactive mode; Codex in a later phase |
| Voice (F1b) | local speech synthesis and recognition |
| Tests | `cargo test` in the core; Vitest in the interface |

## Invariants

1. **Never read, copy or store the credentials or tokens of the user's AI.** The app only runs the
   official program (`claude`, later `codex`) the user signed into. Reusing a subscription token is
   exactly what Anthropic banned in 2026.
2. **Student data stays on the student's computer.** No author server, no telemetry with lesson or
   notebook content.
3. **The app owns the notebook.** The AI returns structured suggestions (observed mistakes, new
   words) that the app validates and merges. The AI never rewrites the whole file.
4. **Every engine output is validated against a schema before use.** Invalid output becomes a
   handled error, never corrupted data.
5. **Business rules live in the core (Rust) or in pure functions.** The interface does not decide
   rules and talks to the core through an adapter layer that also works in a plain browser (this is
   what lets the phone join in F3 without a rewrite).
6. **UI strings go through the translation layer.** Default locale English; Brazilian Portuguese
   ships too. No hardcoded text in components.
7. **Spaced repetition is computed by the app, never by the AI:** instant, and it costs no quota.
8. **The lesson is saved after every answer.** Hitting the quota or closing the app mid-lesson
   loses nothing.
9. **Nothing is exposed on the network without pairing and authentication.** The core listens
   beyond `localhost` only in F3, with pairing. Prototype mocks leave the machine only through
   `expor-mock` (skill `prototipar`, section 4.1).
10. **Voice is always skippable, never required.**
11. **`DESIGN.md` is the visual contract** (born in the first screen discovery, through
    `/impeccable init`). Green means correct, red means wrong: never decoration. Product truth
    lives in `PRODUCT.md`.
12. **Nielsen's 10 heuristics gate every front change.** The `proposal.md` declares the tensioned
    ones (2 to 4), the `design.md` ties each to a UI decision, and the review returns the H1 to H10
    table (`docs/conventions/ux-heuristicas.md`). A heuristic is not a license for taste or for an
    unrequested redesign.
13. **Contrast or theme findings from impeccable are fixed in the same turn**, or become a recorded
    exception with the reason. Never left for later.
14. **A new color is done only when tested in light and dark.**
15. **Tests: TDD yes, clutter no.** Writing the test first is still right. When the change closes,
    only vital tests stay, the ones that prove the feature works: business rules, notebook and
    spaced repetition, exercise grading, engine output validation, credentials and network, data
    format migration. Scaffolding tests, duplicates and visual tests (text on screen, class, order,
    position, "renders") leave before the PR; visuals are checked in the browser. Prefer testing the
    rule in a pure function (Rust, or TS in a `node` environment).

## Where the details are

| Going to… | Read first |
|---|---|
| understand the product, phases and decisions | `docs/superpowers/specs/2026-12-04-professor-de-idiomas-design.md` |
| make a visual change (new screen, color, spacing, component, animation) | all of `DESIGN.md` |
| propose or review a front change | `docs/conventions/ux-heuristicas.md` |
| decide behavior per platform (desktop × phone) | `docs/conventions/multiambiente.md` |
| run the delivery pipeline | skill `esteira` |
| prototype a screen and show it on the phone | skill `prototipar` (`~/.claude/skills/prototipar/`) |

## Commands

Valid after the scaffold; they do not exist yet.

```bash
npm install
npm run tauri dev     # desktop app with reload
npm run dev           # interface only, in the browser (demo data)
npm run build         # tsc -b && vite build
npm run lint
npm run test          # Vitest
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml
```

**Demo data:** `npm run dev` runs the interface with the core simulated by the adapter layer
(invariant 5). This is how a prototype spike opens on the phone.

## AI delivery pipeline

A behavior change goes through eight moments, each in a clean session (state lives in the
artifacts). Details in the `esteira` skill.

1. **Discover:** chat; with `/prototipar` (optional), a prototype approved inside the app. Every
   mock also gets a phone link.
2. **Specify:** `/opsx:propose` on top of the Discover summary, with lean artifacts.
3. **Review before:** `/esteira` (preflight gates and `tasks.md` shape); stops without implementing.
4. **Owner review:** reading the artifacts and a go to build.
5. **Build:** `/sdd-apply` (optional, long change) or `/opsx:apply`; UI groups end with `/impeccable polish`.
6. **Review after:** `/esteira` (postflight gates, test diet and design review).
7. **Refine:** the owner picks, in the design review panel, the commands the screen needs.
8. **Close:** `/opsx:verify` and `/opsx:archive`. Polish preserves and critique points out: nothing widens scope.

| Situation | Command |
|---|---|
| Document an existing capability | edit `openspec/specs/<capability>/spec.md` |
| Change behavior (feature or fix) | `/opsx:propose` → `/esteira` |
| Think before deciding | `/opsx:explore` |
| Continue a change | `/opsx:continue` or `/opsx:apply` |
| Finish | `/opsx:archive` (+ `/opsx:sync` when it applies) |

Outside the pipeline: `/impeccable clarify` (copy and errors), `onboard` (first use and empty
states), `harden` (edge cases), `adapt` (viewport), `live` (browser iteration), `document`
(regenerate `DESIGN.md`).

## Git

- Main branch `main`; work on `feat/<slug>` or `fix/<slug>`.
- Conventional Commits in English: `type(scope): description`.
- Commit, push and PR only when the owner asks.
