# jcodemunch-mcp — Project Brief

## Current State
- **CATALOG MORATORIUM: conditions 1 and 2 PASS and the freeze does NOT lift** (jjg, 2026-08-20). `route@1` **71.2%** vs the 60% bar, leakage **0.133** vs 0.15 — both met since .253. ⚠ **The 69.5% quoted here for two weeks was a STALE ARTIFACT, not a measurement**; `results.json` had drifted from the code and nothing re-ran it. Verdict unchanged, which is why nobody noticed. `tests/test_route_recall_artifacts_are_fresh.py` now fails when either artifact disagrees with a fresh run — **a number read out of a stale artifact is Practice 4's defect one level up.** ⚠⚠ **They are NECESSARY AND NOT SUFFICIENT.** On the wording `route` actually receives (agent-emitted `task` strings, not the human phrasing `queries.json` holds) it scores **BELOW A BLIND CONSTANT ANSWER**: strict **-15**, exact **-25**, family **-35** points vs their own 1-set floors. ⚠⚠ **AND @3 IS NOT THE ESCAPE HATCH — corrected 2026-08-21.** The harness compared route's THREE guesses against a floor allowed ONE, and a COMMENT IN THE SCRIPT argued that was the fair comparison. **A baseline gets as many guesses as the system it is the floor for.** Against the best constant 3-SET: strict@3 **62.5 vs 92.5 = -30.0** (was +17.5 against the 1-set floor), exact@3 **70 vs 100 = -30.0**. **@3 deepens the result instead of rescuing it**; both floors are emitted by the harness now so neither can be hand-derived. ⚠⚠ **THE EMITTED CORPUS CANNOT DISCRIMINATE A ROUTER FROM A FIXED LIST**: its best constant 3-set scores **100% exact** — 40 cases, **6** distinct labels, 87.5% one family; the holdout is 20 cases and **3** labels. That is a property of the SAMPLE, not a verdict on route. ⚠ **The human corpus is a different instrument and route clears it at BOTH k**: @1 **71.2 vs a 5.1 floor (+66.1)**, @3 **86.4 vs 13.6 (+72.8)**, 59 queries / **69** distinct targets — and it reported NO floor at all until 2026-08-21. **Read the emitted failure as 'route does not route on AGENT WORDING', never as 'route does not route'.** ⚠⚠ **THE OBJECTIVE, PRECISELY: 87.5% of emitted golds are `search_text` or `search_symbols`, split 18/17. Majority baseline 51.4%; route is 12/23 = 52.2%. CHANCE.** One rule (`/find|locate|where is|.../ -> search_symbols`) takes 21 of 35 rank-1 picks because agent tasks open with "find". **The question is not @1 vs @3 over 91 actions; it is `P(correct | gold in {search_text, search_symbols})`.** ⚠⚠ **AND 71.4% OF THAT DECISION DOES NOT NEED MAKING (2026-08-22, harness-computed as `pair_availability`): on 25 of 35 pair-gold cases route returns BOTH search actions**, the same 25 where the gold appears in the list at all. **52.2% is not "gets a coin flip wrong", it is "declines to break a tie it already surfaced" — `@1` penalising a router for being honest about ambiguity, exactly as suspected.** ⚠⚠ **The residual 28.6% is a DIFFERENT and LARGER failure**: 10 cases where NEITHER search action was offered (wrong neighbourhood, e.g. gold `search_text` offered `check_delete_safe`/`check_edit_safe`/`check_rename_safe`). **No tie-break can fix those, and one fused "52.2%" hides which half is worth work.** ⚠ Availability is over the 3 actions the RESPONSE carries, not the internal ranking. ⚠ **Consequence: H4's prize is re-ranking a pair the caller can already see, and the whole motivating gap is 52.2 vs 51.4 on 23 cases.** ⚠ **This is also why H1/H2 died**: both failed on COVERAGE (5-15%), but the decision needing an answer is ONE binary required 100% of the time — **a predicate reaching 15% cannot move a decision required at 100%**, so purity was never the issue. ⚠⚠ **H3 WAS RUN AND IS REFUTED (2026-08-21, `benchmarks/route_binary_pilot/`)**: 60 grounded cases, 30/30 balanced, three repos at pinned SHAs, predicate registered BEFORE any case existed (git log shows it). **53.3% vs a 50% floor, Wilson [40.9, 65.4], p = 0.699**; ablating each target's own name parts gives **50.0%, p = 1.000**. ⚠⚠ **The predicate answered `search_symbols` on 58 of 60 tasks** — 100% of class S, 28/30 of class T — **because a real repo's symbol vocabulary absorbs ordinary English** (fastapi: 6,841 symbols -> 4,303 matchable parts; `message`/`path`/`error`/`status`/`value`/`name`/`body`/`type`/`data`/`request` are all symbol-name parts). ⚠⚠ **COVERAGE WAS NEVER THE PROPERTY AND H3 WAS ARGUED FOR ON EXACTLY THAT GROUND — H1 fires on 15%, H2 on 5%, H3 on 97%, and all three fail. The property is SEPARATION: firing often is not firing differently. Screen the next hypothesis on separation BEFORE counting its coverage.** ⚠⚠ **The repo-grounded corpus project is CANCELLED** — the protocol registered that a negative is decisive, and the wall is not the corpus. ⚠ **H4, not ruled out and NOT runnable on these 60 cases (spent)**: a probe keyed on retrieval OUTCOME rather than vocabulary membership — does `search_symbols` outrank `search_text` for this query against this index. ⚠ Superseded detail: `search_symbols` matches NAMES, `search_text` matches CONTENT, so the discriminator is whether the sought thing IS an indexed symbol name — absent from the string (consistent with both refutations), cheap from the index, **coverage 100% by construction**. ⚠⚠ **H3 IS NOT RUNNABLE AND THE BLOCKER KILLS THE WHOLE OUTSIDE-THE-STRING CLASS** (established 2026-08-21 BEFORE starting it): the corpus rows carry NO REPOSITORY — `{case_id, candidate_rank, prompt_text, gold_primary, gold_alts, emitted_task}` — and the tasks are heterogeneous by design ("this project", "our mod"). **4 of 35 pair cases name a resolvable repo**, so there is nothing to index and nothing to probe. ⚠ **The 157 unused rows do NOT fix it** — same generator, repo-less for the same reason; they are an asset only for query-STRING hypotheses, i.e. the class already refuted twice. **Never cite them as readiness for an outside-the-string test.** ⚠ The source corpus is not vendored here either. **Readiness costs a corpus bound to REAL repos at pinned commits, tasks generated against them, labels assigned by someone who can see them** — corpus construction, not an afternoon. ⚠ **Anyone proposing to exit owes an argument about the emitted distribution, never a citation of 71.2%.** Full block in `ROADMAP.md`; quote it wherever the conditions are cited. ⚠ .253 already fixed the `@3` half on HUMAN corpora (strict@3 20% -> 80% vs a 70% floor, single-recommendation returns 12 of 20 -> zero). [[measure-coverage-before-purity]]
- **Version:** 1.108.293. **Ten skipped modules that hid 209 tests between them.** Test-only. Every module-scope `pytest.importorskip` is now `importlib.util.find_spec`: importorskip RAISES during import, so a whole file collapses to ONE `1 skipped` line however many tests it holds. ⚠⚠ **NOTHING WAS BEING LOST, AND THAT IS THE REASON TO FIX IT** — every optional package happens to be installed here and in CI, so a CI image that quietly stopped installing `watchfiles` would have reported a clean run **49 tests short**, and `N passed` cannot show that. Behind the ten guards: **209 tests** (watchfiles 105, yaml 51, starlette 44, tiktoken 9). ⚠⚠ **Three sat PARTWAY DOWN their file**, so the abort also took out tests defined ABOVE the guard that never touched the package. With the dep actually removed: `test_dbt_provider` **1 skipped -> 15 passed/16 skipped**, `test_provider_metadata_and_perf` **-> 16 passed/4 skipped**, `test_v1_108_95` **-> 3 passed/9 skipped**. ⚠ Imports that need the package moved under an `if _HAS_X:` flag — without it they raise ImportError and a clean skip becomes a COLLECTION ERROR. Collection counts unchanged with the packages present; all ten files' lint findings identical before and after. ⚠⚠ **Found in jdatamunch FIRST, the expensive way**: its `test_excel_parser.py` reported one skip while holding 29 tests, **19 of which passed on an ordinary dev box and had never run** — surfaced only by comparing TOTALS across interpreters (819 vs 839), never from a passed count. ⚠ `tests/test_optional_dep_skips_are_visible.py` bans the pattern and separately asserts the heaviest files still collect real items; verified by restoring an old guard. Inside a fixture or test body `importorskip` stays correct and visible. [[a-setting-fixed-in-one-repo-of-a-suite-is-fixed-in-one-repo]]
- **Prior (1.108.292):** **The one string that survives tool deferral.** The MCP `initialize` response now carries an `instructions` string; it did not before, because all three transports called `create_initialization_options()` bare and the field went out empty. ⚠⚠ **The cost is invisible in a normal session and CONCENTRATED in a deferred one**: a host over its schema budget ships tool NAMES and withholds the JSONSchemas until a `ToolSearch`-style lookup fetches them, so on the default surface an agent sees **91 bare strings** and not one of the descriptions we budget and smell-test (`test_description_smells.py`, the 4,000-token `core_compact` ceiling). The spec delivers `instructions` on a SEPARATE TRACK from the tool list, so it arrives whole — **in a plain MCP client with no hooks and no skill listing it is the entire steering budget we get.** ⚠ It does two things and the order matters: load the working set in ONE lookup (a round trip for the session, not two calls per use), then a decision rule per tool rather than a feature summary. ⚠ Surface-aware: `counter` names `route`/`menu`/`order` and NOTHING else, because the other 91 names are unreachable there and pointing an agent at one strands it. 931 chars on `full`, 599 on `counter`, cap 1,000 — nothing proves a longer string survives un-truncated. ⚠⚠ **The prose is BOUND TO THE CATALOG, because prose is what rots**: `tests/test_mcp_instructions.py` fails when the string names a tool the server does not dispatch on that surface, when the `select:` query and the bullet list disagree, and — parsing the dispatcher's own AST — when any of the three `server.run()` sites reverts to a bare `create_initialization_options()`. **A handshake that sends nothing raises no error and serves every request normally, so the only witness is a test.** ⚠⚠ **The same smoke test found a SECOND silent defect in the same handshake**: `Server("jcodemunch-mcp")` took no `version=`, so the SDK reported ITS OWN version and every host displayed **1.26.0 while we shipped 1.108.x**. ⚠ `__version__` is `"unknown"` under `PYTHONPATH=src`, so a green test here does NOT prove the wire carries a real number; that fallback predates this and is deliberate — unknown is an honest could-not-establish where `1.26.0` was a confident answer about a different package. ⚠ Found by reading a competitor's SOURCE COMMENTS, not their commit titles. [[mcp-instructions-is-the-only-prose-that-survives-deferral]]
- **Prior (1.108.291):** **Counting each byte of source once.** Two metrics summed `byte_length` over every symbol in a file, so a class's span and its methods' spans were both counted. ⚠⚠ **The inflation is NOT uniform, which is why it corrupted the metric rather than scaling it** — it tracks how class-heavy a file is: **33.4% overall on this repo, up to 2.28x on one file**, and `get_architecture_metrics`' byte mass came to **2.85x the real size of the files it describes**. A Gini is a comparison ACROSS files, so a per-file-varying error is bias. `bytes_per_file` 0.5682 -> **0.5519**, and the TOP-CONCENTRATOR RANKING moved (`sqlite_store.py` 2nd -> 3rd) — the ranking is the output someone acts on. ⚠⚠ **The same shape ran in the token-savings baseline and the report's list was not the list: four sites named, SEVEN found**, in two shapes — nested spans (5 sites) and `file_sizes` charged PER SYMBOL rather than per file (`get_ranked_context` x2, **12.3x at 40 symbols, 32.2x at 1000**). ⚠ **That second one was ALSO under-reporting**: `file_sizes` covers **244 of 858 source files (28.4%)** on a local index, so 71.6% contributed ZERO. Two errors, opposite directions, one expression — it is now computed on the right basis, not simply lower. ⚠ One definition each in `tools/_utils`: `file_byte_mass` / `symbol_span_bytes` / `distinct_file_bytes`, deliberately CONSERVATIVE (bytes outside every span uncounted; an untrustworthy file contributes 0, never a guess). Untrustworthy = >1 symbol with real length at `byte_offset == 0`, the signature of a parser that never set offsets. ⚠⚠ **`SAVINGS_BASIS_GENERATION` stamps the meter so a lifetime total spanning the change reads `mixed_basis`, and the history is NOT recomputed** — a recomputed history is a guess wearing a measurement's clothes. A ledger holding counts but naming no generation IS generation 1. ⚠ `_savings.json` gains `by_tool` + `lifetime_unattributed`, **LOCAL ONLY** — the wire payload stays `{delta, total, anon_id}`, pinned by a test that reads the sender's own source. Disclosed in `SECURITY.md`. ⚠⚠ **NOTHING PUBLISHED IS RESTATED AND THAT IS THE FINDING, not an omission**: the site's 954,184,852,012 is a separate opt-in aggregate, the affected six are analytical tools, and the volume drivers (`search_symbols`, `search_text`, `get_file_content`, `get_symbol_source`) ALREADY deduped by file. **A defect is not evidence against a number it did not produce.** [[a-defect-is-not-evidence-against-the-number-it-did-not-produce]]
- **Older releases (1.108.290 and earlier):** see `CHANGELOG.md`. The 1.108.182 entry ("a stall has a name and a ceiling", #375) and the 1.108.177-.181 #377 hardening arc are there in full.
- **Tests:** 8163 passed, 17 skipped, **0 failed** (1.108.293) **+ `uv run ruff check src/` clean**, measured on the settled tree before the release commit. ⚠ Reconciled against .292's **8178 total**: **+2** `test_optional_dep_skips_are_visible.py` = **8180** exactly, so nothing else moved. ⚠⚠ **The +2 is the whole visible delta of a change that touched TEN test files** — collection counts are identical because every optional package is installed here. **The change is only measurable with a dependency REMOVED**, which is how it was verified. ⚠ 3.13 CI-env reproduce via `uv run --python 3.13 --group dev --extra watch python -m pytest tests/ -q`: **8163 passed / 17 skipped, the same 8180 TOTAL AND the same skip split**, run SEQUENTIALLY after the local suite. ⚠ Prior (1.108.292): 8161 passed, 17 skipped, **0 failed**. ⚠ Prior (1.108.291): 8153 passed, 17 skipped, **0 failed**. ⚠⚠ **Two false-green mechanisms live in the rotated-out history and BOTH reported `exit code 0`** (see `ISSUE-HISTORY.md`, Tests-line appendix): **pytest-xdist is invisible to a bare `python -m pytest`**, so the flags are rejected, NOTHING is collected and the harness reports success — use `uv run pytest` whenever xdist flags are passed; and **a trailing `| tail` swallows pytest's exit status**. **Write to a log and echo the exit code BEFORE any pipe.** [[pipes-and-missing-xdist-both-report-exit-zero]] ⚠⚠ **Compare TOTALS, never passed counts** — across interpreters or releases. **This release is what that rule bought**: jdata's 819-vs-839 gap was invisible from `N passed` and hid 19 tests that were passing and never ran. ⚠ Local suite is `uv run pytest tests/ -n 4 --dist loadfile`; the 3.13 reproduce runs SEQUENTIALLY after it — two full runs contend on the same `~/.code-index` process-lock scopes, the documented cause of .261's 47m outlier.
- **Python:** >=3.10
- **Tool count:** 91 visible in `full` / 94 in catalog (front door hidden; counts verified 2026-07-30 from `jcodemunch-mcp surface`, which is the only place to get them — do NOT hand-type this; +1 v1.108.111 `get_parity_map`, +1 v1.108.112 `get_decorator_census`, +1 v1.108.113 `get_architecture_metrics`); `tool_surface=counter` exposes a 3-tool front door (`order`/`menu`/`route`) instead

## Reference (read on demand)

`REFERENCE.md` holds the per-file map (**Key Files**), the **CLI Subcommands**
table and the **Env Vars** table. It is not loaded into a session. Read the
matching entry before editing a file, subcommand or variable it lists: the
entries carry the warnings that go with that code. `grep -n '<name>' REFERENCE.md`
finds one.

## Architecture Notes
- `index_folder` is **synchronous** — dispatched via `asyncio.to_thread()` in server.py to avoid blocking the event loop
- `index_repo` is **async** (uses httpx for GitHub API)
- `has_index()` distinguishes "no file on disk" from "file exists but version rejected"
- Symbol lookup is O(1) via `__post_init__` id dict in `CodeIndex`

## Custom Parsers
Tree-sitter grammar lacks clean named fields for these — custom regex extractors:
- **Erlang**: multi-clause function merging by (name, arity); arity-qualified names (e.g. `add/2`)
- **Fortran**: module-as-container, qualified names (`math_utils::multiply`), parameter constants
- **SQL**: `_parse_sql_symbols` + `sql_preprocessor.py` strips Jinja (dbt); macro/test/snapshot/materialization as symbols
- **Razor/Blazor** (.cshtml/.razor): `@functions/@code` → C#, `@page`/`@inject` → constants, HTML ids

## PR / Issue History
See `git log` and CHANGELOG.md. Active contributors: MariusAdrian88, DrHayt, tmeckel, drax1222, oderwat, thomasmodeneis, gokhanozdemir, horknfbr.

### Tool-description quality (`benchmarks/description_smells/`)

Descriptions are scored against the rubric in arXiv:2602.14878. Two rules when you
touch a tool description:

- **`core_compact` has a HARD ceiling of 4,000 tokens** (v2 §10). The drift ratchet
  in `tests/test_schema_budget.py` offers "or update the baseline"; the sibling
  ceiling tests forbid it. Trim the description instead. Currently 3,990, so a
  core-tier tool has roughly ten tokens of slack, not a sentence's worth.
- **`tests/test_description_smells.py` gates Purpose and Length.** A new tool with a
  one-line description fails it. Two substantive sentences minimum: what it does and
  returns, plus one boundary or usage cue.

⚠ The audit reports two frames. The paper's scanner never sees `inputSchema`, so
schema-documented parameters score 1/5 by its rubric. Quote both frames or neither.

### Codex tool-surface benchmark (`benchmarks/codex_surface/`) — NEGATIVE result

⚠ Shipped in 1.108.271. Kept here rather than in the rotation because it is a
STANDING warning about a measurement, not a release note that ages out.

⚠⚠ **Do not quote the arm numbers; the honesty gate fired.** Four arms x three
repeats on FastAPI at a pinned commit, answering an
[r/codex benchmark](https://www.reddit.com/r/codex/comments/1vjfepe/) that put
jCodeMunch at **+28.45% on Codex** and **-3.34% on OpenCode**. Largest arm
difference 568,617 tokens against a baseline varying against ITSELF by
1,143,229. Directions were incoherent too (`full`, carrying 24,007 tokens of
schema, came out CHEAPER than baseline). The hypothesis is **untested, not
disproven** — the instrument cannot resolve an effect that size.

⚠⚠ **The finding that outlived the arms, and it corrects a claim this project
made: 86% of baseline input is CACHED.** The schema block is stable across
requests, so it is paid at full rate roughly ONCE and at cache-read rates after.
Any framing of "24,007 tokens in every request" is wrong, and that framing was
used here before measuring. **The fixed-cost story is a WEAKER explanation for
the r/codex result than the raw number suggests, not a stronger one.**
`--surface-only` still measures the schema exactly (90 tools / 24,007 tokens at
default `full`, 6 / 1,030 at `counter`) and needs no API credits; what it does
not measure is what that costs in practice.

⚠ **Those two numbers are a 2026-07 snapshot from THIS harness and are not the
canonical figures.** `benchmarks/schema_baseline.json` is, written by
`benchmarks/harness/capture_schema_baseline.py` and guarded by
`tests/test_schema_budget.py`; it counts a different payload shape, so the two
sets will never agree digit for digit and neither is wrong. Quote the baseline
file. ⚠⚠ **Reconciled 2026-08-14: the Counter avoids 95.9%, not the ~98% that
`run_route_recall.py` asserted for two months** — that literal is now computed
from the baseline at runtime, with a test that fails if any schema-saving
percentage returns to that file. **The gap existed because the budget guardrail
only walked `tool_profile`, which does not apply to the front door at all**, so
the single largest lever in the project had no test under it.

⚠⚠ **The same run killed `tool_profile: "standard"` as a token lever: it drops 9
of 91 tools and 5.7% of the payload.** Anyone selecting it as the safe middle
setting gets nothing measurable. `core` (74.0%) and `counter` (95.9%) are the
only two settings that move the number; there is no gradient between them, and
the config surface currently implies there is. ⚠ Where the rest sits, from
`--breakdown`: under `full`, tool DESCRIPTIONS are 36% of the payload and
`compact_schemas` rewrites input schemas only, never descriptions. Schema
compaction is near its floor; descriptions are untouched ground.

⚠ Design flaw recorded so nobody repeats it: summing per-invocation input across
a RESUMED conversation counts accumulated context on every step, so the total is
dominated by how much the agent read early on, which compounds.

**Dated entries are rotated out.** Closed issue and PR history lives in
`ISSUE-HISTORY.md`, verbatim, and is NOT loaded into a session. Grep it by
date or issue number. ⚠⚠ **Never quote an open-issue count, an open-PR count or a
timebox date from either file — run the query.** Those are the only facts here
with a guaranteed expiry date, and this section carried a self-contradictory one
for three weeks before the rotation caught it.

```bash
GITHUB_TOKEN="" gh issue list --state open ; GITHUB_TOKEN="" gh pr list --state open
```

### Standing lessons

Each names a date to grep for in `ISSUE-HISTORY.md`.

- **We fix the reported call site and leave the mechanism.** Three times in three
  days (08-19, #506/#507/#508/#509): a second generator, a second call site, a
  second derivation. The one-sentence fix each time is *ask the authority instead
  of reproducing its logic*.
- **Write the ratchet before concluding the reported list is the list.** 08-18
  #489 reported three sites; a test over the PROPERTY found five. Same at #447
  (three spellings of one path rule) and #491.
- **A test for a destructive defect EXECUTES it on the non-vacuity pass.** 08-20
  #447 wrote a real file into a real Windows system directory because the target
  came from the report verbatim. The target must be somewhere the test owns.
- **A concurrency test must pin the interleaving.** 08-17 #490: signal-and-race
  passed against the broken source. The non-vacuity count is the tell (7/8, then
  8/8). [[a-concurrency-test-must-pin-the-interleaving]]
- **A mock broad enough to satisfy an assertion can bypass what the assertion is
  about.** 08-13 #439/#453, three costumes in one day, including a guard that
  could not fire because it raised `AssertionError` into a bare `except`.
- **A parameter that is present and does nothing is indistinguishable from the
  defect it was added to fix.** 08-19 #508: `repo=` threaded through six sites
  with nothing on the path loading what it reads.
- **Fixing a producer does not fix its history.** 08-05 #414: re-indexing is a
  no-op when the corrupt rows sit in files that never changed. Hence
  `PARSER_GENERATION`, checked BEFORE every early-returning fast path.
  [[feedback_fixing_a_producer_does_not_fix_its_history]]
- **Verify at the user's entry point.** 08-04 #412: the defect was real one layer
  down and the served response was merely contradictory.
  [[feedback_verify_at_the_users_entry_point]]
- **A principle stated over a set can be right for part of it.** 08-18 #488:
  "explicit beats default" was safe for the free on-machine provider and would
  have started billing a remote account for the paid ones. A red test was the
  spec. [[a-principle-over-a-set-may-be-right-for-part-of-it]]
- **A version line is a CONVENTION, and conventions do not fail builds.** 08-20
  #521: LICENSE condition 2 gained an obligation while the header stayed at 1.1.
  Pin the terms by digest so the substantive-or-editorial call happens AT the edit.
- **Measure the safe fix before choosing the risky one.** 08-13 #442: the obvious
  low-risk shape captured 2% of the available saving.
- **A setting fixed in one repo of a suite is fixed in one repo.** 08-20: jdoc and
  jdata had matrices that had never run, under a check nobody reported.
- **A defect is not evidence against the number it did not produce.** 08-22: a
  per-call over-count in six analytical tools was written up as putting a basis
  change behind the PUBLISHED savings figure. The number quoted was one seat's
  statusline, the site's is a separate opt-in aggregate, and the tools feeding it
  already deduped by file. **Trace the path to the specific figure before
  implicating it, and never net coverage-conservatism against a per-call basis
  error — they are different axes.** [[a-defect-is-not-evidence-against-the-number-it-did-not-produce]]
- **A ratchet can pass against the defect it names.** 08-22: the savings-baseline
  guard used a depth-limited regex and walked straight past
  `sum(int(s.get("byte_length", 0) or 0) for ...)`, two parens deep. It only
  showed up on the non-vacuity pass. **Run a text-scanning ratchet against the
  reintroduced defect, never only against the fixed tree** — a green ratchet and
  an absent ratchet look identical.
- **A competitor's fix list is a free defect probe.** 08-22: a rival's
  `fix(gini): measure a file's lines as its own span, not the sum of every node`
  named our defect precisely enough to confirm in one query —
  `get_architecture_metrics` summed `byte_length` over nested symbols, inflating
  byte mass 33.4% overall and up to 2.28x per file. Read their commit TITLES
  against whatever we built the same way; it is minutes, and it finds what our
  own tests were written not to see. See CHANGELOG `[Unreleased]`.

### Open threads — verify, do not quote

`#375` (Linux stall, needs a re-run not a patch) and `#377` (Phase 2 P3 edges)
were the last two carried here. Both may have moved. The catalog moratorium is
tracked in `Current State` and `ROADMAP.md`, which are the live surfaces.

## Issue + release policy (2026-07-28)

**1. One issue, one verdict.** A multi-finding report gets SPLIT at triage into
one issue per finding, cross-linked, credit on each. Nothing is dropped and no
detail is discouraged. The reason is closure mechanics: a 4-finding issue closes
only when the last one settles, so three finished fixes sit behind one
unfinished conversation and the tracker cannot say which is which.

⚠ **This is the correction to a mistake we made deliberately.** On 2026-07-27 we
CONSOLIDATED five jdoc issues (#80/#89/#90/#93) into one gate, #95. It cut the
open count from 5 to 1 and manufactured a single artifact with the power to
block a release. **Tracker-tidiness and granularity pull in opposite directions;
do not optimize the count.**

**2. A release is NEVER blocked on an open issue**, including a verification we
asked for. Done + tested + green ships on schedule, carrying a plain-language
verification-status line (the #95 disclosure sentence is the template; it is
deliberately weaker than a sign-off and the changelog must never blur the two).
Late re-verification counts IN FULL and is announced retroactively. Nothing
expires. **Every timebox names its default action** ("verification by X, or Y
ships with disclosure Z"); a date with no stated consequence is a wish.

⚠ **The point is that a reviewer's thoroughness must never become a veto.** If
being careful can stall a release, careful review becomes expensive to accept,
which is backwards.

**2e. NEVER BATCH OUR RELEASE BEHIND SOMEONE ELSE'S CLOCK** (jjg, 2026-08-18,
after it happened). Policy 2 says a release is never blocked on an open issue.
**The way that rule gets broken is not by someone overruling it — it is by an
apparently sensible batching argument that never mentions it.**

⚠⚠ **The exact failure, recorded because it was MINE and it sounded reasonable.**
On 2026-08-18, five fixes were merged and green (#488/#489/#490's siblings,
#495). I recommended holding the release until 08-19/08-20 so it could include
#504 and #447, on the grounds that each of our releases re-conflicts elfrost's
CLA-blocked #443 and batching means resolving once instead of three times. jjg
accepted it. **That recommendation coupled our shipping schedule to a
contributor's CLA signature and a first-time reporter's availability, which is
the precise outcome policy 2 exists to prevent.**

⚠⚠ **It was also wrong ON THE MERITS, which is the part that generalises.**
Batching reduces the NUMBER of conflict resolutions, not whether they happen —
#443 conflicts on whatever release comes next, whenever that is. Each resolution
is a scripted three-way merge plus one suite run, measured at minutes. **The
trade was "finished, tested, user-facing fixes sit unreleased for two days" in
exchange for "we do a cheap chore once instead of three times." Weigh the cost
of the chore against the cost of the delay before proposing a batch; here it was
not close.**

⚠ **The timeboxes are NOT the problem and must not be "fixed".** Every one names
a default that ships the work regardless (policy 3a). A posted window decides
whose commit it is, never whether the fix ships or whether we can release. If a
window ever appears to block a release, the batching decision is what is
blocking it, not the window.

⚠ **The test, before proposing to hold a release:** name the thing being waited
for, and whether it is OURS. If it is anyone else's action — a signature, a PR, a
reply, a re-run — the answer is ship now and let them ride the next one.
Contributor work is never worse off for this: their default still fires, their
credit is unchanged, and their PR merges into a smaller diff.

⚠ **Corollary: "reduce OUR churn" is not a release criterion.** Conflict
resolution, re-runs and re-merges are our costs to absorb. The moment avoiding
them starts shaping WHEN users get fixes, the optimisation has inverted — we are
spending their latency to buy our convenience. [[never-batch-a-release-behind-someone-elses-clock]]

**2f. THE ONE CASE WHERE NOT CUTTING A RELEASE IS LEGAL — and it is narrow**
(jjg, 2026-08-20). 2e forbids holding a release behind someone else's clock.
This is not that, and the difference has to be stated precisely or 2f becomes
the loophole that kills 2e.

⚠⚠ **THE DISCRIMINATOR IS WHETHER A USER IS WAITING FOR ANYTHING IN THE BLOCK.**
In #443 we held a SECURITY FIX behind a contributor's CLA: real users, real
exposure, eight days. In 1.108.289 the entire `[Unreleased]` block is licence
metadata whose ONLY beneficiary is the customer we would be waiting on.
**Shipping it gets no user anything.** So the timing question is not "do we make
users wait" — it is "what serves the one party this release is for", which is a
different question with a different answer.

⚠ **The asymmetry that decides it: released metadata is PERMANENT per version,
unreleased metadata is FREE.** Cutting .289 before the customer confirms the
identifier form risks a THIRD spelling (.288 `-1.1`, .289 `-1`, .290 whatever),
and their allowlist fans out across all three. **This is the same immutability
argument that justified deciding FAST, pointing the other way at the release
step.** Deciding early is cheap; publishing early is not.

⚠⚠ **THE TEST, and it must be applied every time before invoking 2f: name what
is in the block and who is waiting for it. If ANY entry is a fix, a feature or a
correctness change, 2f does not apply and 2e governs — cut it now.** A block that
is entirely metadata for one named recipient is the only shape this covers.

⚠ **Both triggers fire independently and neither can be deferred**: the next
content update ships it regardless of any reply, and a reply ships it regardless
of what else is ready. **A held release with no trigger is a forgotten release**,
which is why the hold is recorded in Current State where it is read every
session, not only here.

⚠ **"We never wait for a reply to ship a fix; we can decline to CUT a release
whose only content is a thing the recipient has not confirmed."** Those are
different acts. Only the first is what 2 and 2e protect against.

**3. A contributor's PR is never the only path.** Timebox it and keep our own
path warm (#388 taught this the expensive way).

**3a. NO TIMEBOX WE OFFER RUNS LONGER THAN 24 HOURS** (jjg, 2026-08-14, widened
the same day from the CLA-only version). It covers **every** shape: signing the
CLA, opening a PR already written, and taking an issue to implement. The CLA case
is the easiest to justify — CLA Assistant prompts the moment a PR opens and
signing takes about 30 seconds, so a longer window parks a finished, green,
reviewed fix behind a form — but the rule is not limited to it.

⚠⚠ **The window is only fair BECAUSE the default action preserves credit.** At
expiry we implement the fix ourselves and credit them in the CHANGELOG, the
release notes and the close comment. So the 24 hours decide whose COMMIT it is,
never whether they are credited and never whether the fix ships. Quote the
default in the same comment as the deadline — a 24-hour clock with an unstated
consequence reads as a threat, and it is not one.

⚠ **An extension the contributor ASKS FOR is not the same as a default we hand
out**, and CONTRIBUTING.md invites the ask by name. Hold it when they ask; the
clock exists to stop work going quiet, not to catch anyone out.

⚠ **Stated consequence, not hidden**: on an IMPLEMENTATION handoff, 24 hours
means in practice that we implement it and they are credited, because nobody
lands an additive-schema-plus-dispatcher change around a job in a day. That is a
change in what a handoff IS, not only in how long it lasts. It is the intended
trade — our throughput over their commit — and it should be made in the open
rather than discovered at expiry.

**3d. `license/cla` IS A REQUIRED STATUS CHECK ON THE DEFAULT BRANCH OF ALL
THREE REPOS** (jjg, 2026-08-17 for jcm; extended suite-wide 2026-08-21).
Enabled because it was NOT one: until this date the repo had **no branch
protection, no rulesets and no required checks**, so the CLA was read but never
enforced and one distracted click could have merged unsigned code. Open PRs now
read `MERGEABLE/BLOCKED` rather than `MERGEABLE/UNSTABLE`.

⚠⚠ **For four days this was fixed in ONE repo of three, which is the recurring
shape.** jdoc was protected but required NOTHING; jdata had **no protection at
all**. Measured 2026-08-21 on jdata PR #5: the CLA was genuinely unsigned, the PR
read `MERGEABLE/UNSTABLE`, and nothing would have stopped the merge. **A setting
fixed in one repo of a suite is fixed in one repo** — the same sentence jdata's
own brief already carried about `fork-pr-contributor-approval`, written after a
contributor hit it first. All three now read identically: `contexts
["license/cla"]`, `strict false`, `enforce_admins false`, force-push and deletion
off.

```bash
# All three; the default branch is `main` for jcm and `master` for jdoc/jdata.
for r in jcodemunch-mcp:main jdocmunch-mcp:master jdatamunch-mcp:master; do
  GITHUB_TOKEN="" gh api "repos/jgravelle/${r%%:*}/branches/${r##*:}/protection"     --jq '{contexts:.required_status_checks.contexts, strict:.required_status_checks.strict, enforce_admins:.enforce_admins.enabled}'
done
```

⚠ **`enforce_admins: false` and `strict: false` are both deliberate.** The admin
override is what lets jjg land a merge pushed to a contributor's fork; `strict`
would force every PR to be up-to-date with `main` before merging, i.e. a rebase
after every release — the exact churn that kept #443 dark for five days.
⚠ Enabling protection also turned OFF force-push and deletion on `main`.
⚠⚠ **This composes with the status-erasure hazard and now FAILS CLOSED.** Our
push to a fork wipes `license/cla` from the new head (legacy statuses do not
follow a SHA); with the check required that reads as `BLOCKED` until the bot
re-posts, usually under a minute. Correct, and it will look like a new problem
the first time.
⚠⚠ **It does NOT solve vendor time-wasting and must not be sold as if it does.**
Signing costs a campaign nothing — #485's author has 748 merged PRs across
GitHub, so they clear CLAs routinely. The only contributor this gate blocked in
its first hour was **elfrost**, who found a real security defect. **Legal
exposure and spam are different problems; this closes the first, 3c closes the
second.**

**3c. PROFILE THE AUTHOR BEFORE REVIEWING A VENDOR-SHAPED PR** (jjg,
2026-08-17). Any PR adding a named third-party provider, gateway, SDK or
endpoint gets three queries FIRST, before a line of the diff is read:

```bash
GITHUB_TOKEN="" gh api users/<login> --jq '"created=\(.created_at[0:10]) repos=\(.public_repos) company=\(.company) bio=\(.bio)"'
GITHUB_TOKEN="" gh api "search/issues?q=is:pr+author:<login>&per_page=1" --jq .total_count
GITHUB_TOKEN="" gh api "search/issues?q=is:pr+author:<login>+<vendor>+in:title&per_page=1" --jq .total_count
```

⚠⚠ **The discriminator is the RATIO, not the volume.** A prolific contributor
is fine. #485's author had **3,089 PRs, 2,242 with "minimax" in the title
alone (73%), ~19/day since March**, and a profile reading
`company: Independent Developer`. #487's had 87 forks, 86 PRs, all OrcaRouter,
on a 7-day-old account. **Both were found in under a minute; #485 was reviewed
in depth twice before anyone looked.** That is the cost this rule removes.

⚠ **Also check whether we have a DEMAND signal**, which is the actual #380 bar
and is one query:
`gh api "search/issues?q=repo:jgravelle/jcodemunch-mcp+<vendor>"`. MiniMax
cleared it honestly as a summarizer (#184, a user asking); MiniMax TTS did not,
and the only tracker mention was the PR itself.

⚠⚠ **Quality is NOT the discriminator and must not be used as one.** #485's
diff was better than most human PRs — a real `output_format`-versus-container
finding, a three-point review addressed in hours, a self-corrected test count.
**Good work aimed at something nobody asked for is still something nobody asked
for.** Close on demand, credit the finding, and say plainly that quality was not
the reason.

⚠ **Do not assert employment you cannot prove.** State the numbers, ask the
affiliation question on the thread, and let the ratio speak. #487's author
volunteered their affiliation unprompted and it cost them nothing — that is the
contrast worth drawing, not an accusation.

⚠⚠ **A posted timebox's default can be RETRACTED IN THE OPEN when the facts
change, but never silently.** #485's clock promised that at expiry "we implement
the same change ourselves" and that the window "never decides whether the
feature ships." The authorship-and-credit half was honoured; the feature half
was withdrawn ON THE THREAD, with the reason, because it was written before the
campaign was known. **Letting a promise lapse quietly is the failure mode;
retracting it out loud is not.**

**3b. A MERGEABLE contributor PR merges BEFORE any changelog-touching work of
our own** (jjg, 2026-08-14). Not a courtesy and not a preference — a measured
cost. Every entry we add lands in the same `[Unreleased]` block a contributor's
entry occupies, so each of our merges puts their PR into conflict, and a
CONFLICTING fork PR has **no `refs/pull/N/merge`** and therefore gets no CI at
all. Their branch goes dark for a reason that has nothing to do with their
change.

⚠⚠ **Measured 2026-08-14: #443 conflicted FIVE TIMES IN ONE DAY** — twice from
our own PR merges, twice from releases, once from the docs work — and every one
was resolved by us pushing to their fork. **Five is not five incidents, it is
one wrong merge order repeated.**

⚠ **The boundary, or the rule fails on its first real case.** A BLOCKED
contributor PR cannot go first: #443 was unsigned-CLA the whole time, so
"contributor first" was never available. When it is blocked we ship anyway
(policy 2 — a release is never blocked on an open issue) and **we own the
resolution**: push the merge to their branch, resolve it ourselves, and say on
the thread that the conflict was ours. **This rule is about ORDER when we have a
choice, never about holding our work behind someone else's form.**

⚠⚠ **RE-READ THE THREAD FOR THE OPERATIVE DATE; DO NOT QUOTE ONE FROM HERE OR
FROM MEMORY.** Measured 2026-08-17 on #443: **2026-08-26 was posted 08-12
18:19**, elfrost accepted it on 08-13 13:05 quoting that date, and **08-20 was
posted 85 minutes later at 14:30** and reaffirmed thirteen times since. The
contributor never acknowledged the change and may still be planning around the
older date — which is the concrete harm, not the six days. **A thread can carry
two dates; only the query settles which is in force:**

```bash
GITHUB_TOKEN="" gh api repos/jgravelle/<repo>/issues/<n>/comments \
  --jq '.[] | select(.user.login=="jgravelle") | "\(.created_at[0:16])"' # then grep bodies for dates
```

⚠ The 08-12 wording also promised **"your authorship on the commit"** where the
08-20 wording promises **"credit"** — a second, quieter downgrade in the same
swap. When restating a default, restate the STRONGER posted version or say
explicitly that it changed. jjg's call on 2026-08-17 was that **08-20 stands**;
the lesson recorded here is the silent substitution, not the date.

⚠ **Do not shorten a timebox already posted.** State the new window on new PRs.
A public promise to a contributor outlives the policy that produced it, and
retracting one to save six days costs more than the six days. ⚠⚠ **Reaffirmed by
jjg when this rule widened: #447 (2026-08-20), #465 (2026-08-21) and #456
(2026-08-27) stand AS POSTED.** The new ceiling applies to timeboxes offered
after that date, and to nothing already promised.

⚠⚠ **CLOSED OUT 2026-08-20, and 3a is now ABSOLUTE: 24 hours, no exceptions,
never again.** jjg, on reading the 08-12 comment on #443 offering **2026-08-26**:
"Not again. 24 hour. Tops. Ever." Every grandfathered window above has since
expired or closed and there are no live long timeboxes; **the grandfathering
clause is spent and must not be revived as precedent for a new one.** The next
posted window that exceeds 24 hours is a mistake regardless of what produced it.

⚠⚠ **The failure mode has a NAME now and naming it is the point: a CLA hostage
negotiation.** #443 went eight days — a real security fix, reviewed and green,
held behind a 30-second form, while SEVEN of our own merges conflicted its
branch. Not one of those days bought anything. The window never decides whether
the fix ships (the default action ships it) and never decides credit (the default
preserves it), so **a window longer than 24 hours purchases exactly one thing:
the chance the contributor's commit is theirs — and it pays for that chance in
the user's exposure to an unfixed defect.** Twenty-four hours is already generous
for that trade; eight days is not a trade at all.

⚠⚠ **Do NOT answer "an issue is stuck" with aggregate stats.** Measured
2026-07-28: jcm median 0 days to close (80 issues, 70 within a day, 2 ever past
a week); jdoc median 1 day. **Those numbers are TRUE and they are NOT a
response.** jjg: a fraction of an eyelash commands full attention and impairs
binocularity; "it is a small fraction of your body" helps nobody. The cost of a
blocked issue is CONCENTRATED, not distributed. Design the fix at the OUTLIER
(policy 2), never at the median. See
[[feedback_dont_answer_pain_with_aggregates]].

Surfaces: `CONTRIBUTING.md` ("One issue, one verdict" + "A release is never
blocked on an open issue") and `.github/ISSUE_TEMPLATE/` (bug_report,
multi_finding_report, config.yml pointing parked design at ROADMAP.md).

⚠ **CONTRIBUTING.md is now IDENTICAL suite-wide** (jcm/jdoc/jdata differ only by
product name, repo slug, and jcm's extra quality-gates section). Two pre-existing
bugs fell out of normalizing it: **the documented install command
`pip install -e ".[test]"` was WRONG IN ALL THREE REPOS** — no repo declares a
`test` extra; dev deps live in a PEP 735 `[dependency-groups]` block, so the
FIRST command a new contributor ran failed. And jcm's
`README.md#license-dual-use` anchor pointed at a heading that does not exist
(`## License`). ⚠ **CI installs with `uv sync` and never runs the command the
docs give a human**, which is why this survived: the thing we test is not the
thing they do.

## Maintenance Practices

1. **Document every tool before shipping.** Any PR adding a new tool to `server.py`
   must simultaneously update: README.md (tool reference), REFERENCE.md (Key Files),
   CHANGELOG.md, and at least one test.
2. **Log every silent exception.** Every `except Exception:` block must emit at
   minimum `logger.debug("...", exc_info=True)`. For user-facing fallbacks (AI
   summarizer, index load), use `logger.warning(...)`.
3. **CHANGELOG.md** is the authoritative version history — update it with every release.
4. **Never hand-type a jCodeMunch benchmark number.** The comparison harnesses
   (`run_rag_baseline.py`, `run_odysseus_compare.py`) read
   `benchmarks/jcm_reference.json`, written by `run_benchmark.py --reference`.
   ⚠ **The failure this closes was invisible for four months:** our side was a
   2026-03-28 constant while the other side of every ratio was re-measured each
   run, so published ratios drifted on their own. Re-measuring moved all three
   per-repo figures AGAINST us and flipped a published winner (gin: `jcm 1.2x
   leaner` → `RAG 1.1x leaner`). ⚠ **A repo outside the artifact renders "not
   measured" — there is deliberately no estimator.** The removed one allocated
   our cost proportionally to repo size, i.e. it assumed the opposite of what we
   claim. `tests/test_benchmark_reference.py` fails on a returning `JCODEMUNCH_*`
   constant and asserts the estimator absent BY NAME. ⚠ **FOUR artifacts mirror
   one run** — `results.md`, `METHODOLOGY.md`, README, and
   `benchmarks/provenance/measured.json`. Re-syncing three and missing the
   fourth failed `test_provenance.py`, **inside the known 12 local-ONNX env
   failures**. `--reference` now rewrites the provenance block itself; two
   committed artifacts disagreeing is the same defect in a different costume.
   ⚠ **v1.108.222: the corpus is PINNED by upstream commit** in
   `benchmarks/tasks.json`, and `--reference` refuses to publish a number
   measured against an unpinned, drifted, or unknown-completeness corpus. **A
   fifth artifact now mirrors the run: `benchmarks/REPRODUCING.md`**, and a test
   fails if it does not name every pinned SHA. ⚠ **Never state a repo's file
   count as a property of the repo** — it is a property of the INSTALLATION
   (grammar pack, size limits, skip patterns), which is the whole point of the
   .221 capability certificate. Say which commit, and let the count live in the
   artifact beside the SHA that produced it.
5. **Rotate, never delete — and the budget is the WHOLE FILE, not one section.**
   `Current State` keeps the 3 newest releases and the `Tests:` line keeps the same
   three; closed dated entries go to `ISSUE-HISTORY.md`, which no session loads.
   `tests/test_claude_md_size.py` is the gate.
   ⚠⚠ **The prose version of this rule was followed and the file broke anyway.**
   On 2026-08-21 CLAUDE.md hit 200,543 chars and the harness refused to load it,
   while `Current State` — the only section this practice named — was 14% of it.
   The growth was in dated issue history (82k) and a `Tests:` line carrying
   per-release counts back to 1.108.268 (16k). **A rule that names one section
   licenses every other section to grow.**
   ⚠ When an entry rotates out, ask what LESSON it earned and put that one line in
   **Standing lessons** with its date. An entry with no reusable lesson needs no
   line; an entry whose lesson is already there needs no second one.
6. **A CI step that produces a PUBLIC verdict is product surface — test its text.**
   `tests/test_health_radar_action.py` opened by asserting that the Action's shell
   and YAML steps "can only be exercised by running the Action in a real CI
   environment", and under that exemption
   `git fetch origin "$BASE" --depth=1` sat unread in the base-checkout step.
   ⚠ **`--depth=1` does not merely limit a download — against an already complete
   clone it SHORTENS it**, writing `.git/shallow`. `churn_surface` is
   `complexity x log(1 + churn)` with churn counted by `git log --since=<N> days
   ago`, so the base saw ONE commit, scored every file at churn <= 1, and came
   back artificially healthy. ⚠⚠ **Measured 2026-08-10 at a single commit,
   identical tree hash both sides: shallow 82.2 (B), full 75.5 (C), and
   `churn_surface` the only axis that moved.** The same commit graded B against
   itself. Every PR was charged for the gap, publicly, on the contributor's own
   thread. **Cannot execute it is not cannot check it** — the guard that closes
   this reads step text, which is weaker than running the Action and is still
   exactly what was missing.
7. **`confidence` is certainty language; ship a stop rule beside it.** A score
   says how sure we are, which invites the caller to go get surer.
   `tools/_stop_rule.py` answers the other question: can anything make it surer?
   ⚠ **`terminal` means FINAL, not SAFE** — a blocking verdict is terminal too.
   ⚠⚠ **A false `terminal: true` on a destructive action is the worst error this
   contract can make**, so every uncertainty resolves to False, including an
   unrecognised verdict. Motivated by arXiv 2608.01347, which measures
   verification loops as a distinct TOOL-borne waste carrier: the highest
   redundant-verification runs cost 18x the clean-run median and 2.5x the tool
   calls at no success gain. ⚠ `already_consulted` lives in the tool
   DESCRIPTION, not the response, because it is static per call and the
   description is cached — the same fixed-prefix versus per-turn split that
   paper measures. That makes it prose nobody diffs, so `test_stop_rule.py`
   binds it to real import sites and fails if a tool stops calling what we
   claim it consulted.
8. **A test must never read or write the developer's real global config.**
   `load_config()` with no `storage_path` resolves to `CODE_INDEX_PATH` or
   `~/.code-index/config.jsonc`, reads it, and with the default
   `create_missing=True` WRITES it when absent. ⚠⚠ **conftest's
   `_reset_global_config` already guarded this and already cited #411; a bare
   `load_config()` in a fixture runs AFTER that reset and re-pulls the real config
   straight past it.** The guard existed and the call sites walked around it, which
   is why `tests/test_config_isolation_guard.py` checks the CALL, not the reset.
   ⚠ **The write half is the worse half:** on a storage dir that looks like an
   existing install (any `.db`) with no config file, the config a test run creates
   has `tool_surface` ABSENT, resolving to `full`, and `_fresh_config_content` is
   explicit that `upgrade_config` can never back-inject it. A test run could pin a
   user to a surface nothing migrates them off. Found as three failures @lilubot
   hit on PR #433 and reasonably blamed on their own machine (#437). Our suite was
   green because this box has `max_folder_files` commented out, CI green because
   the runner has no config at all. **A test that passes on two machines and fails
   on a third, for a reason none of the three can see, is the defect.**
9. **When a fix turns an OLD test red, check whether that test was encoding the
   defect before "fixing" the code back.** Four instances in one release cycle
   (2026-08-18/19): `test_generate_full_snippet` required EVERY canonical tool
   name to appear in the guide, so it could only pass while #495 existed;
   `test_embed_drift` pinned a literal error wording, which is how that site kept
   a stale copy through #489; `test_full_surface_still_honours_profile` asserted
   equality with the baked `_PROFILE_TIERS`, which is #507's premise; and two of
   my own in #489 asserted on the CONSTANT rather than the call site, so they
   checked the fix instead of the site.
   ⚠ **The tell is that the test states the mechanism rather than the outcome.**
   "every canonical name appears", "equals the tier table", "the message is this
   string" are all restatements of an implementation. "what it advertises is what
   it will dispatch" is the property. ⚠ A red suite invites fixing the tests; run
   the non-vacuity pass on the OLD test too — if it passes only against the
   pre-fix tree, it was the defect's witness, not its guard.
