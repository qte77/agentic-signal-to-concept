# Changelog

All notable changes to agentic-signal-to-concept. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `.github/workflows/test.yml`: CI runs `uv lock --check`, so a PR
  whose `uv.lock` no longer matches `pyproject.toml` fails (qte77/.github#37)
- `.github/dependabot.yml`: monthly Dependabot version updates for uv (Python) and GitHub Actions
  (one grouped PR per ecosystem) with a 7-day cooldown
- CodeQL workflow (`.github/workflows/codeql.yaml`) scanning `python`, `actions` on every
  push, weekly and on demand; actions pinned to full commit SHAs.
- Fourth vertical-mode run, the first picked directly from an existing `signal-discoverer` output
  rather than a fresh discovery pass: category #4 ("AI-assisted job search and application tooling,"
  confirmed genuinely new in discovery run 2 and unchanged through run 3). `complaints-findings.md`
  (HN only — ProductHunt blocked by a new subagent-environment-isolation gap, distinct from the
  worktree `.env`-copying issue, both now documented in `AGENTS.md`; 7 patterns, 24 sourced quotes)
  and `builds-findings.md` (GitHub + Show HN + HF Spaces corroboration; 5 patterns, 35 cited
  independent instances — the densest convergence this pipeline has found to date, including two
  GitHub repos independently verified at 71,287 and 41,844 stars). Synthesized candidate **Signoff**
  draws exactly one candidate from five distinct build shapes the evidence surfaced — three
  heavily-saturated shapes (resume tailoring, tracking dashboards, interview prep; 23 combined
  instances with zero matching complaints-side pull) were read as a saturation warning and explicitly
  excluded rather than inflated into extra candidates. Archived at
  `examples/2026-09-11T220526Z-job-search-tooling/`.
- New standalone naming phase, `name-brand-vetter` (`docs/plans/0004-name-brand-vetting.md`): generates
  candidate product names from a concept (this repo's own `candidates/*.md` or an external one) and
  vets them through the user's own taxonomy — Build/Say/Picture/Travel/Market-easy judgment, then a
  two-tier clearance pass (cheap RDAP `.com` + GitHub check on every candidate; an expensive PR-launch
  sweep — web search, USPTO trademark search, RDAP TLD spread, GitHub, EUIPO-if-credentialed, and a
  manual social-handle checklist — on 2-3 finalists only). A dedicated research pass
  (`examples/2026-09-11T200013Z-naming-sources-research/`) answered the load-bearing access question
  first: USPTO's *trademark* search UI is confirmed **not** gated by the ID.me identity verification
  the earlier patent research found on USPTO's *patent* Open Data Portal — only the separate TSDR bulk
  API (not used by this spec) has an uncertain, unresolved gate. EUIPO's website is blocked but its API
  is free/low-friction; WIPO's Global Brand Database is blocked (technical + ToS) and excluded
  entirely; RDAP is free with a confirmed `.io`/`.co`/`.me` coverage gap (DNS fallback documented);
  social-handle availability is confirmed blocked on X and Instagram, so it's a manual/owner checklist
  item, never automated. New `config/name.example.md`, `names/README.md`, `.gitignore` entries, and an
  `AGENTS.md` "Naming a concept" section (runnable standalone, not gated on the rest of the pipeline).
  Carries a not-legal-advice disclaimer throughout, mirroring the patent-research precedent.
- First real `name-brand-vetter` run, against the `Contextlint`/agent-memory candidate: 24 candidates
  generated, 19 through Tier 1, 6 shortlisted, 3 finalists swept. Finalist **Memolint** — follows the
  recognizable `-lint` dev-tool convention and matches the concept's actual positioning; "Contextlint"
  itself was cut at Tier 1 for a heavy GitHub collision, showing the taxonomy converges independently
  rather than rubber-stamping the input candidate's working title. **Most consequential finding**: the
  run's first pass reported USPTO Trademark Search as "no results found" for all three finalists via a
  guessed deep-link URL, caught as a false positive only by a positive-control check against a term
  certain to have live marks (the query parameter was silently ignored, rendering the same empty-results
  shell regardless of input) — every finalist's USPTO status is correctly recorded as unverified, not
  cleared. Nine real tooling corrections folded back into `.claude/agents/name-brand-vetter.md`, most
  importantly demoting USPTO Trademark Search from an automated check to a manual/owner checklist item
  (its failure mode was silent and actively misleading, not merely blocked) — plus GitHub API method/
  rate-limit/flag fixes, RDAP 404 handling, and previously-undocumented TLD-lookup mechanisms. Archived
  at `examples/2026-09-11T203709Z-contextlint-names/`.
- Third real `signal-discoverer` run, the first to exercise all five sources in one pass. 9
  categories promoted (same as run 2, all present again). Standout finding: cv.inc surfaced two
  independent MongoDB-sponsored hackathons explicitly themed "agent memory/persistent context" (one
  completed in-window with a 94-team public gallery, independently verified) — direct sponsor-stated
  demand confirming the #1 category across three straight runs and four sources. Hugging Face Spaces
  came back genuinely thin for this window, verified nine ways (a real finding about
  window-dependence, not a tooling failure). Two corrections folded back into `signal-discoverer.md`:
  cv.inc's reliable entry point (`llms.txt` → `sitemap-md.xml`, not a guessed events path) and a new
  Output requirement to archive raw per-source ID lists (closes a diffing gap this run hit trying to
  compare against run 2, whose raw GitHub list was never saved). `docs/plans/0003-broad-discovery.md`
  also gained two new watch-outs: backgrounded shell processes (`nohup ... &`) don't survive to the
  next Bash call in this sandbox, and per-run raw IDs should be archived going forward. Archived at
  `examples/2026-09-07T050600Z-discovery/`.
- Patent databases (old/current/expired) researched as a potential idea source and **not wired into
  any spec**. Both hypotheses (expired patents as public-domain ideas; active filings as demand
  signal) confirmed real against sampled content, but not compliantly automatable as a discovery
  step — the only credential-free paths (individual Google Patents pages, EPO's Publication Server)
  allow known-patent-number lookups only, since robots.txt disallows Google Patents' search surface.
  Every searchable path is owner-gated, and USPTO's Open Data Portal now requires ID.me identity
  verification for an API key (confirmed 2026-06–08) — a materially higher-friction gate than any
  credential this pipeline has used; EPO OPS (free, self-service OAuth2) is the lower-friction
  alternative, flagged as a real decision point for the repo owner rather than defaulted. Archived at
  `examples/2026-09-07T043304Z-patent-signal-research/`.
- Hugging Face Spaces added as a fifth source to `signal-discoverer.md` and `build-pattern-scanner.md`
  — a public, unauthenticated `/api/spaces` JSON endpoint with zero scrape/crawl/AI-training language
  anywhere in its ToS (independently raw-verified). One sampled hackathon org (603 independently-
  submitted Spaces, 22 collections, one theme/sponsor list/judging rubric) is a richer convergence
  corpus than cv.inc's own 102-team example. Also checked and excluded: SourceHut (robots.txt names
  `ClaudeBot` explicitly), Kaggle (website and its official API both — no separate API terms exist),
  the Y Combinator company directory, and Stack Overflow/Stack Exchange (website and API, via a
  separately-incorporated Acceptable Use Policy) — all confirmed blocked at primary source. Major
  League Hacking clears ToS but wasn't added: a directory/certification layer only, with real content
  living on each member hackathon's separate, unchecked external domain. Archived at
  `examples/2026-09-05T233231Z-additional-sources-research/`.
- `cv.inc`/`cerebralvalley.ai` hackathon listings added as a fourth source to both
  `signal-discoverer.md` (Phase 0: event/theme clustering, sponsor "what we're looking for" language
  as demand signal) and `build-pattern-scanner.md` (Phase 1: public hackathon galleries as
  compressed-convergence build evidence, scoped to `config/scope.md`'s category) — the only one of
  three hackathon-listing platforms checked (Devpost, cv.inc, AGI House) that clears ToS; Devpost and
  AGI House are both confirmed, unambiguous blocks (exact clauses cited in the new spec sections).
  Verified three independent ways (raw fetch, independent re-fetch, patchright/networkidle render
  cross-check) before landing. Also checked and excluded GitLab (its separate API Terms of Use, not
  just its main ToS, bans "bulk collection or scraping... systematic bulk exporting" of API data) and
  Codeberg (robots.txt explicitly names `anthropic-ai`/`ClaudeBot`/`Claude-Web` in its disallow list)
  as substitutes for the already-ruled-out Bolt.new/v0/Lovable ecosystem-mention search — GitHub's
  existing `topic:hackathon`/`topic:bolt`/`topic:lovable` queries (already documented in
  `build-pattern-scanner.md` step 4) remain the only compliant path for that signal. Two research
  passes archived: `examples/2026-09-05T204416Z-startup-registries/` (startup/indie-project
  registries as an ROI/idea source — 4 sources checked, all cleared, 6 niches ranked) and
  `examples/2026-09-05T213930Z-hackathon-signal-research/` (the hackathon-content research itself).
  `.gitignore` broadened from `discovery/*-categories.md` to `discovery/*.md` so all
  `signal-discoverer`-adjacent research output (not just `-categories.md` runs) gets consistent
  gitignore-then-archive-if-worthwhile treatment.
- Alpha/beta reframing of the discovery→vertical pipeline (2026-09-05): root-caused why discovery's
  rank never predicted vertical yield (the earlier calibration check's open question) — all three
  `signal-discoverer` sources are supply-side/build signal, so its rank measures build volume, never
  demand. Tested and rejected a cheap fix (HN Algolia comment-count as a demand proxy): HN's Algolia
  `query` parameter does relevance-ranked OR-matching over individual words, not phrase/boolean-AND
  matching, so `nbHits` can't separate category-relevant complaint signal from incidental word
  co-occurrence (`query=agent memory` top-hit an unrelated "Who is hiring?" comment). Folded into
  `signal-discoverer.md`'s Scope section so it isn't re-attempted. Resolution: alpha detection stays
  two-stage — horizontal cheaply flags low-count/single-source-leaning categories (filtering out ones
  already flagged as heterogeneous form-factors, not single problems); vertical mode's sourced quotes
  remain the only real demand confirmation. Beta (a differentiated angle inside an already-crowded
  category) is vertical-only by nature. Documented in `docs/plans/0003-broad-discovery.md`'s
  remaining-work table and `docs/handoffs/0003-broad-discovery.md`.
- Second real `signal-discoverer` run, the first to exercise GitHub as a source: 9 candidate
  categories (up from 8), 5 rejected. Caught and correctly excluded a new kind of finding — a
  33-repo GitHub topic cluster that looked independently-convergent but was entirely plugins for one
  upstream project (`deepseek-ai/deepseek-harness`), not independent teams — folded into
  `signal-discoverer.md`'s ethical-boundary section as a worked example. Two further corrections
  folded back into the spec: ProductHunt's `first` parameter silently caps at 20/page regardless of
  the value requested (real daily volume is 400-1,300+ posts, so PH sampling is ~2-3% of a window,
  not exhaustive); and an explicit window-overlap check against the prior discovery run, since this
  run's window turned out ~99% overlapping the first run's (~12h apart) — most category counts were
  the same corpus re-measured, one category (job-search/interview-prep tooling) was genuinely new.
  Archived at `examples/2026-09-04T081918Z-discovery/`.
- `signal-discoverer` gained a third source, GitHub (broad `created:>X stars:>N sort:stars-desc`
  search, no `topic:` filter) — no new access/ToS work needed, reuses `build-pattern-scanner`'s
  existing authenticated `gh` CLI pattern exactly. Researched and ranked against three alternatives:
  GitHub's own "trending" page (no official API, not pursued), BetaList (no ban but no public
  API/feed either — a real outreach step, not scraping), and GH Archive (a real next-tier candidate,
  needs BigQuery credentials or raw-JSON parsing — tracked, not built yet).
- First real vertical-mode runs sourced directly from horizontal discovery: three categories
  (agent/coding-agent memory, terminal/session UX for coding agents, freelancer finance/expense
  tools) run in parallel via dedicated git worktrees — the first real exercise of this repo's
  standing worktree rule. Three new concept candidates: `Contextlint`, `Vigil`/`Overflow`, `Freehold
  Finance`/`Upfront Terms`. `AGENTS.md` now names horizontal (discovery) and vertical (per-category
  deep-dive) as explicit pipeline modes. A calibration check compared discovery's predicted category
  rank against actual vertical-mode yield — the ranking did not hold on raw volume, a useful negative
  result recorded in `docs/plans/0003-broad-discovery.md` rather than treated as a bug. Two follow-on
  ideas from that check (semantic clustering, trend-aware recurring discovery runs) were deferred
  with tracking issues (#2, #3) rather than built immediately.
- New Phase 0, `signal-discoverer` (`docs/plans/0003-broad-discovery.md`): a broad, unfiltered pull
  across Show HN and ProductHunt that surfaces candidate problem-space categories, rather than
  requiring a category named up front. First real run found 8 candidate categories (2 additional
  clusters explicitly rejected as grab-bags), archived at
  `examples/2026-09-04T060617Z-discovery/`. Two real corrections from that run folded back into the
  spec: HN's actual 30-day volume (3,000-4,000+ titles, not "a few hundred") and ProductHunt's
  daily-launch-cohort timestamp behavior plus its working `postedAfter`/`postedBefore` date filter
  (the spec had wrongly said no date-range filter exists). `AGENTS.md` updated with the new Phase 0
  step and the worktree requirement for running multiple categories in parallel.

- Second full-pipeline run against the `pkm-tools` scope (2026-09-04), the first with
  `PRODUCTHUNT_API_TOKEN` configured — ProductHunt genuinely contributed evidence for the first
  time. Independently re-derived candidate `candidates/2026-09-04T043009Z-pkm-tools-candidate.md`
  ("Recallect") from fresh evidence rather than anchoring on the prior run's candidate, landing on
  the same concept but with a materially different, better-corroborated trust pillar. Archived at
  `examples/2026-09-04T043009Z-pkm-tools/`.
- `build-pattern-scanner`'s GitHub calls now authenticated via the `gh` CLI instead of unauthenticated
  `polyfetch` requests — corrects a rate-limit claim in `.env.example` (GitHub's *search* API, which
  this pipeline actually calls, is limited to 10/min unauthenticated / 30/min authenticated, not the
  core API's 5,000/hour, confirmed live via `gh api rate_limit`).
- `config/scope.example.md` gained an optional "Query terms used" field so re-runs of the same scope
  can distinguish real population growth from a run simply trying different search terms.
- First real execution of the full 3-phase pipeline (`complaint-miner` + `build-pattern-scanner` +
  `concept-synthesizer`) against the `pkm-tools` scope, producing this repo's first concept
  candidate, **Recallect** (`candidates/2026-09-03T231104Z-pkm-tools-candidate.md`). Archived at
  `examples/2026-09-03T231104Z-pkm-tools/`. `scripts/verify_sourcing.py` passes on all three output
  files.
- Generalized `examples/`'s naming from a single one-off (`pkm-tools-pilot/`) to a repeatable
  `examples/<date-time-iso>-<slug>/` convention (documented in `examples/README.md`), so a run's
  `scope.md` and findings survive being checked in even though `findings/` and `config/scope.md`
  stay gitignored; the prior one-off entry was renamed to `2026-09-01-pkm-tools-pilot/` to match
  (date-only precision, since no exact run timestamp was recorded for it originally).

- Initial scaffold: README, Apache 2.0 license, and `docs/plans/0001-concept.md` laying out the
  pipeline design, the explicit aggregate-signal-only boundary, and open questions. No pipeline
  implementation yet — concept-stage.
- v1 agent specs (`docs/plans/0002-signal-to-concept-v1.md`): `.claude/agents/{complaint-miner,
  build-pattern-scanner,concept-synthesizer}.md`, an `AGENTS.md` orchestrator, `config/scope.example.md`,
  `findings/README.md`, `candidates/README.md`, and a ported `scripts/verify_sourcing.py` +
  `tests/test_verify_sourcing.py` + `pyproject.toml`. Not yet executed — pilot run and tests are
  pending Bash access (see the 0002 handoff).
- `.env.example` (`PRODUCTHUNT_API_TOKEN` required, `GITHUB_TOKEN` optional) with matching
  references in `complaint-miner.md`/`build-pattern-scanner.md` and a README "Environment" pointer;
  `.env` added to `.gitignore`.
- `CONTRIBUTING.md`, and a README "Running or extending this" pointer to it and to `AGENTS.md` —
  completing this repo's README (humans) / AGENTS.md (agents) / CONTRIBUTING.md (both) convention,
  now stated as a workspace-level rule at `/workspaces/qte77/.claude/rules/documentation-hierarchy.md`
  (outside this repo).

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- History restarted from a single commit on 2026-12-10. Issue and PR numbers cited in earlier
  entries and docs refer to the previous tracker; its open issues continue as #2, #3 and #4.
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- README: "Where this sits in the chain" is now "Where this sits in the suite", the single
  reference for the three-tool suite. It states that each tool works on its own, lists each handoff's
  status, and no longer says market-research-to-gtm takes a validated concept (it takes a built
  project; that handoff is not defined yet).
- `AGENTS.md` "After running": the handoff to `agentic-grounded-persona-eval`'s `config/target.md`
  now also names Slug and the optional Research constraints, and says to pick one candidate when a
  file holds more than one. `candidates/README.md` and `concept-synthesizer.md` now list Slug among
  the mirrored fields too.
- `.github/workflows/test.yml`: top-level `permissions: contents: read`, so the job's token
  is read-only instead of the repository default (CodeQL `actions/missing-workflow-permissions`).
- `.claude/agents/signal-discoverer.md`: the GitHub search command no longer carries the
  token-unset wrapper; a stale token is an environment fix, not part of the agent spec.
- `docs/plans/0002-signal-to-concept-v1.md` and `docs/plans/0003-broad-discovery.md` each merged
  with their separate `docs/handoffs/*.md` file into a single plan file, per
  `unattended-execution.md`'s updated one-file-per-arc rule (no more separate handoff ritual). Fixed
  a real inconsistency found while merging: 0002's remaining-work table had two contradictory rows
  for Bolt.new/v0-Vercel (one "shipped/resolved," one still "deferred, genuine open gap") — collapsed
  into one accurate row. Also fixed two stale docs found in the same pass: `CONTRIBUTING.md` said
  "the three subagent .md files" (there are four, since `signal-discoverer` shipped in arc 0003);
  `README.md`'s Status section still said "8 candidate categories" and didn't mention cv.inc/Hugging
  Face or the five shipped candidates.
- `docs/plans/0002-signal-to-concept-v1.md`: merge and authentication steps rewritten to neutral
  phrasing (merging is an owner gate once CI passes; authenticate git/gh as the machine requires) —
  the underlying facts (the ruleset gate, the "never modify or disable the ruleset" prohibition)
  are unchanged. `docs/plans/0001-concept.md`: added a closed-plan banner noting that commands in
  it are one machine's history, not procedure.

### Fixed

- Corrected two open questions in `docs/plans/0001-concept.md` with verified evidence: Reddit's
  unauthenticated-scraping-vs-OAuth-API distinction, and the downstream-handoff scoping into
  `agentic-grounded-persona-eval` (Phases 1-2 only, not Phase 3, until something ships).
- Bolt.new and v0/Vercel, previously recorded as a "genuine open gap" (permissive `robots.txt`,
  unconfirmed ToS), are now confirmed ruled out — both checked at primary source 2026-09-04 (Bolt.new
  via its operator StackBlitz's real terms; v0 via Vercel's Acceptable Use Policy), both explicitly
  ban scraping/automated data extraction.
