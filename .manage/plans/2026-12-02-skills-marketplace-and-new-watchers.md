# Skills marketplace, upstream merge, and three new watchers

Status: planned
Owner: Claude Code (cloud); agent_id: cse_01U6zBk9qTLUPSGPtUEx5qvj
Last updated: 2026-12-02

## Goal

Turn tekt.observer into a set of Claude Code skills shipped as a plugin marketplace. The marketplace gets listed in the `tekt.md` catalog. The PocketBase app stays available as an optional, self-sufficient setup for people who run watchers often. Using that packaging, deliver three things:

1. Upstream review and merge ([xingh/tekt.observer#16](https://github.com/xingh/tekt.observer/issues/16)).
2. An AI topic tracker built from the taxonomy in [xingh/tekt.observer#14](https://github.com/xingh/tekt.observer/issues/14).
3. Two new watcher instances:
   - `funding_watch`: syncs NSF (including SBIR/STTR) and DARPA solicitation topics for analysis. This is the Todoist task "rd/tekt – observer – sync NSF + DARPA topics (Funding Navigator)". The NSF SBIR deadline is **2027-03-04**.
   - `account_watch`: go-to-market research. It follows named companies and people and produces curated digests of their work.

The Nov 30 standup direction applies throughout. Turn the observer into skills and remove code that is not needed. Extend the published opportunity-finder skill instead of writing a parallel one.

## Current state (2026-12-02)

- **This repo:** `xingh/tekt.observer` is a GitHub fork of `jvdheyden/jobwatch`. It contains:
  - six skills under `.agents/skills/`
  - deterministic Python workers under `scripts/`
  - an immutable JSON journal, which is the durable authority
  - a pinned, unmodified PocketBase projection under `pocketbase/`
  - a React app under `frontend/`
  - tracks `topic_watch`, `career_watch`, `market_watch` and `test_workflow`

  It has no `.claude-plugin/` manifest yet.
- **Local app:** already JSON-first. It runs without PocketBase; PocketBase is only needed for hosted collaboration (`.knowledge/application.md`, `.knowledge/pocketbase.md`).
- **Upstream:** `jvdheyden/jobwatch` has 419 commits not in this fork since the shared base on 2026-07-17. The latest is from 2026-11-20. The diff covers 290 files, +21.5k/−3.3k lines. Upstream's skills are `coding`, `discover-sources`, `existing-source-curation`, `find-jobs`, `rank-jobs`, `reviewing` (new) and `testing` (new). Upstream also overhauled `scripts/test.sh` and added `docs/testing.md`.
- **`Anant/tekt.observer`:** a *different* codebase. It is Colton's n8n AI-news engine: RSS poll → Crawl4AI → weekly edition → networkx graph-mcp. It is private, with 19 commits; main was at `065a9b7` on Oct 7. Its PR #1 holds the Portfolio Watch design. It was verified locally on Aug 6 and never deployed. Notion lists its status as Paused with no owner. I could not read it from this session: it is private and has the same name as this repo. The description here comes from the Notion pages "tekt.observer and Portfolio Watch" and "Handover assets".
- **`Anant/skills.observer`:** Obi's repo. It already publishes a `tekt` marketplace (`.claude-plugin/marketplace.json`) with one plugin, `signal-flow`. That plugin has three skills (`signal-flow-md`, `-kg`, `-nx`) covering the same six stages for AI news. Its state is a gitignored workspace `manifest.json`.
- **`tekt.md` catalog:** now at `Anant/tekt.md`. `tekt.catalog.yaml` has a hand-curated `skills:` shelf. The existing entries point at the `Anant/arkitype` plugin, installed with `/plugin marketplace add Anant/arkitype`. One of them is `opportunity-finder`.
- **Planned transfer:** the Notion action "+fund/anant – Move xingh/tekt.observer into Anant GitHub org" (status Next) targets the name `Anant/tekt.observer`. That name is already taken.

## Decisions needed (owner: Rahul)

1. **Repo identity.** Choose one:
   - (a) Rename this repo on transfer, for example `Anant/observer`. Archive or absorb Colton's engine. **(recommended)**
   - (b) Merge Colton's engine into this repo as an n8n scheduler adapter.
   - (c) Keep both and pick a different name for this one.
2. **Marketplace home.** Choose one:
   - (a) This repo hosts the marketplace, and `signal-flow` moves in, or is listed from `skills.observer`. **(recommended)**
   - (b) `skills.observer` hosts it and this repo publishes into it.

   Either way, publish one `observer` marketplace entry in `tekt.md`, not two competing ones.
3. **GTM targets list.** Which companies and people `account_watch` follows. It must be a gitignored local profile, because it is CRM-adjacent and contains PII.

## Recommendation: PocketBase's role

Ship PocketBase, but make it a tier, not a prerequisite. The JSON journal and exchange bundles stay the only contract. Every tier reads and writes them, so data can move between tiers without loss.

| Tier | Who | Install | State |
|---|---|---|---|
| 0 — Skills only | A plugin user running a watcher occasionally from Claude Code | `/plugin marketplace add …` then `/plugin install observer@…` | JSON files in the project: journal, artifacts, digests |
| 1 — Local app | Someone triaging daily on one machine | `tekt.observer up` (JSON-first local server plus the React UI) | Same JSON; loopback only |
| 2 — Self-hosted workspace | Frequent users and teams; the Arkitype/Tekt default profile | Arkitype setup installs the pinned PocketBase binary and runs `tekt.observer up --pocketbase` | PocketBase projection with auth, roles, realtime and queue; the JSON journal is still the authority |

Reasons:
- PocketBase is a single static binary with no Go or JS hooks here, so it costs almost nothing to install. That makes it the natural "self-sufficient app" default in an Arkitype setup.
- Requiring it for tier 0 would make the plugin heavy and break the skills-first direction.
- Supabase, Postgres or Notion should be documented as **targets of the exchange bundle** (`tekt.observer export` / `import` / `publish`), not as alternative live backends. Running a second operational backend would double the authorization and migration surface. Add adapters only when a real user asks for one.
- Document all of this in `.knowledge/pocketbase.md` and in the Arkitype `01-infrastructure` / `02-database` layers. The rule: "ships with PocketBase; bring your own store via bundles."

## Implementation plan

### Phase A — Packaging (1–2 days)
- [ ] Add `.claude-plugin/marketplace.json` with an `observer` plugin. The plugin's skills are generated from `.agents/skills/` by extending `scripts/sync_claude_skills.sh`, so `.agents/skills/` stays the single source.
- [ ] Split the skills into:
  - a generic core: explore, seek, gather, organize, understand, generate
  - per-watcher profiles, shipped as `tracks/<id>/track.json` plus `prefs.md` templates
- [ ] Define the tier-0 runtime: skills call `tekt.observer` CLI subcommands. Python is required; PocketBase is not.
- [ ] Draft the `tekt.md` catalog entry. Merge it only after decision 2.
- Verify:
  - `/plugin marketplace add <path>` installs the plugin in a clean Claude Code profile
  - one `topic_watch` run completes using only skills plus the CLI
  - `bash scripts/sync_claude_skills.sh --check` passes

### Phase B — Upstream triage, #16 (1–2 days)
Cherry-pick by theme rather than merging. Upstream is job-specific and has renamed skills, so a full merge would conflict throughout.
- [ ] **Take:**
  - the testing framework: `scripts/test.sh`, `docs/testing.md`, the `testing` skill
  - the `reviewing` skill and its PR-comment reference
  - centralized model selection (`051ef30`, `c1bf102`, `536237a`)
  - description-validation and repair fixes (`a621acf`, `73a1c79`, `e10be32`)
  - same-day digest recovery (`e3ee879`, `7396e25`)
  - scheduled-review dedup (`b15d648`)
  - canary-evidence fixes (`fba8d15`, `e6c6608`, `5c46754`)
  - the `kula_rss` provider
  - Claude skill front-matter preservation (`6a496eb`)
- [ ] **Port by hand:** the setup, curation and discover-sources streamlining (`4e70dcd`). Map it onto `explore-start`, `gather-curate-items` and `explore-discover-sources`.
- [ ] **Skip:** job-board scrapers (Avature, Harman, Thales, public-service) unless `career_watch` needs them.
- [ ] Record each taken, ported or skipped commit in `.manage/6.knowledge.md`, then close #16.
- Verify: `scripts/test.sh` is green after each themed batch.

### Phase C — AI topic tracker, #14 (2–3 days)
- [ ] Encode the #14 taxonomy as data, not code:
  - topics → `topic_watch` interests
  - types (Post, Video, Podcast, Book, Resource, Paper) → an item `content_type` field
  - categories per type → a controlled vocabulary in `shared/`
  - audiences (Builders, Operators, Managers, Architects, Leaders) → `default_audience` plus per-item audience tags
- [ ] Sources:
  - deterministic feeds and APIs first: arXiv/alphaXiv, HN Algolia, release feeds, podcasts' RSS, YouTube channel RSS
  - Exa as a search provider
  - Perplexity, Google and browser-based tools only through the explore/repair path, never for routine fetching
- [ ] Generate digests per audience. Reconcile with `signal-flow` so there is one AI-news product, not two.
- Verify:
  - a fixture-based test classifies sample items into type, category and audience
  - one live run produces an audience-segmented digest

### Phase D — `funding_watch`: NSF + DARPA (3–4 days; target live before 2027-01-15)
- [ ] New track `funding_watch`. Item schema:
  - agency, program, solicitation/topic number
  - open, close and Q&A dates
  - eligibility, award size, technical area
  - URL and amendment history
- [ ] Candidate sources, each to be verified for terms, keys and stability before adding:
  - Grants.gov Search2 public API, which covers NSF and DARPA funding notices
  - NSF funding opportunity search and RSS
  - SBIR.gov solicitations/topics API
  - SAM.gov opportunities API for DARPA BAAs (needs a free key)
  - the DARPA opportunities page, via Crawl4AI if no feed exists
- [ ] Deterministic sync stores the full topic records. Rejected items are kept with their reasons, consistent with the `.arkitype` relevance rules.
- [ ] Scoring rubric: fit to Anant capabilities and deadline proximity. Hand the shortlist to the existing **opportunity-finder** skill in `Anant/arkitype`. Extend that skill rather than duplicating it.
- [ ] Digest: "new / amended / closing in 30 days", plus a calendar export for deadlines.
- Verify:
  - fixture tests for each provider's parser
  - a live sync captures the current NSF SBIR/STTR solicitation and at least one open DARPA BAA
  - amendment detection works on a re-run

### Phase E — `account_watch`: GTM research (4–6 days)
- [ ] Absorb the backlogged `network_watch` people/entity design. Targets are companies and people, kept in a gitignored `profile/accounts.yaml`: name, domains, aliases, people, and the reason we care.
- [ ] Signals to collect:
  - company blog and newsroom RSS
  - GitHub org activity
  - job postings, as a hiring signal (reuses the career providers)
  - SEC/EDGAR filings where public
  - podcast and conference appearances
  - papers via alphaXiv
  - HN mentions
  - funding and awards
  - for people: their posts, talks and repos
- [ ] Entity resolution: match on domain and alias, and keep match-confidence provenance on every item.
- [ ] Digest: one curated page per account (what they shipped, said, hired for and published), plus a weekly cross-account summary. Optionally hand off to HubSpot as notes. Never post automatically.
- [ ] Privacy rule: only public sources. No LinkedIn scraping. Person targets are opt-in in the local profile only.
- Verify:
  - fixture tests for entity matching (true and false positives)
  - a live run over three to five pilot accounts produces per-account digests with provenance

### Phase F — Code reduction (ongoing)
- [ ] After Phases A–E, identify code no tier uses. Candidates: `.arkitype` already lists the Python `http.server` UI and redundant shell entrypoints. Retire them through the existing `retire_after_parity` rule.

## Verification
- [ ] Each phase has its own checks, listed above.
- [ ] `bash scripts/test.sh` passes at the end of each phase that changes code.

## Caveats
- I have not checked the source endpoints in Phase D against current terms or availability. Treat them as candidates.
- The estimates assume one agent working with review from Rahul.
- Decisions 1–3 block Phase A's catalog entry and Phase E's targets. They do not block Phases B, C or D.
