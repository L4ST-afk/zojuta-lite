# Zojuta Lite · Change Log

`[中文](CHANGELOG.md) · English`

0.8.0 — 2026-12-05 (single-entry supplement: +1, 459 → 460)
- **Coverage**: §2.464 from the main ledger rewritten into the redacted four-part form (problem / mechanism / evidence / criteria) and filed under `02b-gate-design` (volume now 55 entries).
- **Theme**: an exemption condition written as a subset feature of the object class — the accidental trait of one sample taken for the class definition; some members of the same class are caught, others pass, and the failure direction is a false red.
- **Redaction**: project and directory names, regex literals and accounts removed; the letter-only vs hyphenated distinction and the red/green readings (rc=1 before, rc=0 after) are kept.
- **Sync points**: 459→460 across README.md, README.en.md, INDEX.md, SKILL.md and NOTICE; snapshot date extended to 2026-12-05; `02b` header 54→55; INDEX gains §2.464 (line 707).
- **Gate**: `git diff --check` clean; entry count 460 matches the README / INDEX / SKILL self-reports.

0.7.0 — 2026-12-03 (full batch: +17 entries, 442 → 459)
- **Coverage**: the main library's ledger now holds 459 entries; this repo had 442. The remaining 17 (§2.443–§2.459) were rewritten into the four-part shape (problem / mechanism / evidence / criterion) under the redaction rules.
- **Themes in this batch**: file-size budgets must be a hard number plus a measuring script, sinking detail requires leaving a searchable name and a when-to-look line, watchers must bind to this run's new write rather than an old terminal state, resume eligibility is a conjunction of conditions, glow boundaries live in the clipping container not the element, measure geometry before touching parameters when a defect keeps its shape, style rules anchor to current context instead of static bans, blind review needs both a fresh session and a separate workspace, parameter contracts belong in the schema, a frozen regression ledger binds to a tree not a branch, gates belong upstream of branch points, state normalisation must default to the conservative tier, path resolution that leans on directory depth produces false reds, looking up a value as a key degrades silently, scan cross-segment dependencies before slicing, parallelism pays only when setup cost is divisible, mixed stdout needs an isolated machine channel.
- **Redaction**: same table as 0.6.0 — project and product names become "some project / some side", ticket IDs and internal codenames dropped, absolute paths and script names dropped, exact readings reduced to magnitudes. Two additions this round: CLI tool names and config field names become "some script / some key"; criterion sections state how to set a threshold, never what number to set. Mechanism and criterion substance unchanged; four-part order unchanged.
- **Volumes**: `01a` 36→37, `02a` 9→10, `02b` 53→54, `03b` 17→19, `04a` 41→44, `04b` 14→16, `07` 26→27, `08` 43→44, `10` 28→30, `11` 12→13, `12` 37→39; no additions to `01b`, `03a`, `05`, `06`, `09`. Per-volume headers and the README contents table were resynced.
- **Sync points**: 442→459 across README.md, README.en.md, INDEX.md, SKILL.md (description and scale line) and NOTICE; snapshot dates extended to 2026-12-03; INDEX.md regenerated from `criteria/*.md`, numbers 1–459 with no gaps or duplicates.
- **Gates**: all four legs green (`git diff --check`, fragment counts, three-way agreement, SKILL character count).

This repository is a **criteria-layer snapshot**, not the master library. In keeping with that, this file records only this repository's own landing and changes, and makes no claim to track the master.

## 0.6.0 — 2026-11-29 (full batch: +16 entries, 426 → 442)

- **Coverage**: the main library's ledger now holds 442 entries; this repo had 426. The remaining 16 (§2.427–§2.442) were rewritten into the four-part shape (problem / mechanism / evidence / criterion) and added. Original numbering is recorded per entry. Closing checks: 442 entries, 442 unique original numbers, no gaps from 1 to 442, empty diff against the main ledger, zero missing sections, no duplicate titles.
- **Themes in this batch**: single implementation per criterion (two implementations always diverge), test paths bound to the object under test, assertions that hard-code set size, claim-level monitoring, which authority wins when an instruction file conflicts with the codebase, over-generalised memory authorisation, three states for inheritable config, whole-repo rewrites in a shared workspace, bridging errors that preserve the upstream root cause, two-way acceptance for config parsing, long-running services outliving their launcher, staleness threshold for evidence inventories, coverage and identity axes for traversal, runtime and stage boundaries for review evidence, blocked-receipt stacking, and block budgets for review evidence packs.
- **Redaction**: same table as 0.4.0 — project and product names become "some project / some side", ticket IDs and internal codenames dropped, absolute paths and script names dropped, exact readings rounded to magnitudes ("over twenty thousand characters", "nearly three hundred entries", "a dozen or so files"), external studies marked "not self-tested here" and kept as directional ranges only. Mechanisms and criteria unchanged; section order untouched.
- **Volumes**: `01b` 20→21, `02a` 8→9, `02b` 51→53, `03b` 16→17, `04a` 40→41, `04b` 12→14, `05` 43→45, `06` 36→37, `07` 24→26, `11` 10→12, `12` 36→37; no additions to `01a`, `03a`, `08`, `09`, `10`. Per-volume headers and both README per-volume tables were recomputed from disk.
- **Synced sites**: 14 total-count statements and per-volume counts in both READMEs moved from 426 to 442, with 2026-11-29 added to the supplement dates; `SKILL.md` `description` and scale line updated to 442; `NOTICE` updated; `INDEX.md` fully regenerated from `criteria/*.md` (442 table rows, all in-volume line numbers re-read).
- **Two rework rounds (both were over-broad match surfaces in the sync script, not content problems)**: (1) the first script replaced numbers right after a volume link, which also hit the in-volume **line number** column of `INDEX.md` and rewrote 285 line numbers to the volume total; caught by comparing the last row's line number with the actual `## ` position (367 written as 26) and fixed by regenerating INDEX from disk. (2) The second script only replaced within lines that carried a volume link, so it skipped the two **link-less** table rows in README (05/06/07 stayed stale), and while locating rows by volume name it rewrote the coverage line "all 442/442 criteria are reachable" into "442/26". Both were caught by CI leg 1 (self-reported numbers read live and compared against disk) and corrected. Same direction as the newly collected §2.438 (a tool summary mistaken for the complete set): enumerate every matching line first, then constrain the target column per line, and verify with an independent gate rather than the document's own numbers.
- **Gate**: all four legs green (17 volumes | 442 entries | 442 INDEX rows | relative links resolve | no trailing whitespace or CRLF).

## 0.5.1 — 2026-11-29 (internal review vocabulary removed; criteria substance untouched)

- **What changed**: 17 occurrences of review-dispatch vocabulary in volumes `01a`, `04a`, `05`, `06`, `07`, `08` and in `INDEX.md` now use plain terms — dispatch became "hand-off" or "work order" depending on part of speech, and "seat" in the review sense became "reviewer". Two in-volume headings changed with them, kept word-for-word in step with `INDEX.md`. Directions, readings, ids, volume split and in-volume line numbers are unchanged; the index row count and line-number reconciliation still pass.
- **Why**: this repository is a public artifact, and review-dispatch flow is internal vocabulary. The outward check flags those words; leaving them in invites readers to think the collection describes some particular review organization. The desensitization table (0.4.0) now carries the same mapping: dispatch → hand-off / work order, review seat → reviewer.
- **Untouched**: the substance of all 426 criteria. "Seat" as a counting unit in volume `05` (one row per seat, appended seat by seat) stays — that is not review vocabulary.
- **Gates**: all four legs green (17 volumes / 426 entries / 426 index rows / links resolve / no trailing whitespace or CRLF); outward check: 0 hard blocks, 0 hints.

## 0.5.0 — 2026-11-29 (skill entry shell + master index; criteria text untouched)

- **New `SKILL.md`**: the skill entry shell for this repo, capped at 5,000 characters and about 2k in practice. Four parts only: the boundary notice (no runtime implementation; criteria are not guaranteed to fit your situation; not to be executed as rules; no warranty), scale, a three-step usage path (locate → read one entry → settle applicability), and the 17-volume routing table. ⛔ No criteria text is contained or duplicated here.
- **New `INDEX.md`**: a 426-entry master index generated from `criteria/*.md` on the fly, as `id | title | volume | line-in-volume`. For locating only; the header states ⛔ do not read it whole. No missing ids.
- **Volume routing follows actual content, not volume names**: `04b` is named "readiness and convergence" but its text is about tool contracts and the authority of evidence; `11` is named "dependencies and readiness" but its text is about network and migration dependencies; `12` is named "document governance" and its text covers failure-direction drift and placement of new entries. Volume names are unchanged in this version (out of scope), but the routing table describes what each volume actually holds, so an agent is not misled.
- **Corrected the "agent" row in both READMEs**: it previously said "rewrite the criterion paragraph as must / must not and put it in a system prompt or gate description". That advice skips the applicability check and amounts to using a criterion as runtime code, contradicting boundary item 3. It now reads "locate → read one entry → settle scope of application → then consider rewriting", with entry points pointing at `SKILL.md` and `INDEX.md`. Both languages updated together.
- **Corrected `NOTICE`**: it said "2026-11-24, supplement 2026-11-25, 17 volumes, 113 entries" — both count and dates were stale. Now "from 2026-11-24, supplement 2026-11-28, 17 volumes, 426 entries".
- **Fourth CI leg added**: `SKILL.md` at most 5,000 characters; the volume/entry counts stated in `SKILL.md` match the disk; `INDEX.md` row count matches the disk entry count; every volume file referenced by `INDEX.md` exists. The original three legs (count reconciliation, link resolution, file hygiene) are unchanged.
- **Untouched**: all 426 criteria are byte-identical; volume set, volume names and volume division unchanged; redaction policy unchanged; this repo still imposes no per-volume character cap (the main library's 12,000 limit does not apply here).

## 0.4.0 — 2026-11-28 (full-batch supplement: +197 entries, 229 → 426)

- **Collected**: the main ledger now holds 426 entries and this repo had 229 of them. This round rewrites the remaining 197 into the four-part form (problem / mechanism / evidence / criterion) under the redaction rules. Original ids are recorded per entry. Closing reconciliation: 16 criteria volumes, 426 entries, 426 original ids all unique, empty diff against the main ledger, zero missing parts, no duplicate titles.
- **Rework rules**: (1) de-carriering — language implementation names, framework and library names, renderer and script names, vendor and product names, page and file names, internal field names become "one kind" / "one side" / "some script"; (2) date washing — verifiable dates become "one day / same batch / once"; (3) reading washing — exact numbers become magnitudes (about a third, about six tenths, a bit over one tenth, tens of characters). An entry that only made sense as an implementation detail (63 of them) was not rejected outright; its implementation specifics were lowered to the method-chain level. Mechanism and criterion substance untouched.
- **Note on a 0.3.8 rejection**: 0.3.8 recorded "§2.213 not found in the main ledger, rejected". On re-check the id is now present in the ledger, so the entry (a path-insertion-order trap) is included normally. The 0.3.8 text is left as written.
- **Volumes**: `01a` 16→36, `01b` 18→20, `02a` 7→8, `02b` 18→51, `03a` 13→18, `04a` 15→40, `05` 13→43, `06` 12→36, `07` 19→24, `08` 16→43, `09` 4→5, `11` 9→10, `12` 13→36; `03b`, `04b`, `10` unchanged. Each volume header ("本卷 N 条") synced to the actual section count.
- **Synced sites**: all 13 total-count declaration sites in the Chinese and English README moved from 229 to 426; the 16-row contents table and the per-volume counts in the symptom table were recomputed from disk; the English README's "main library currently 394 entries" was updated to 426; this file and the Chinese version were updated together.
- **Untouched**: volume set and division of labour unchanged; the existing 229 entries were not touched; CI lens unchanged (volume and entry counts still computed from `criteria/`, `FLOOR` only guards deletions); this repo still sets no per-volume character cap (the main library's 12000-character limit does not apply here).

## 0.3.9 — 2026-11-28 (third disciplined supplement: +32 entries, 197 → 229)
- 收录 32 criteria from the main library, each rewritten to this repo's four-part form (problem / mechanism / evidence / criterion). Original ids are recorded per entry so the set can be reconciled against the main ledger; no duplicate original id was introduced.
- Two kinds of rework in this batch: (1) de-carriering — implementation names, renderer and script names, vendor and product names, page and file names become "one side" / "one kind"; (2) date and exact-reading normalisation — verifiable dates become "one day / same batch", exact readings become orders of magnitude (about a third, about six tenths, a bit over one tenth). Mechanism and criterion substance untouched.
- 分卷：`01a` 13→16, `01b` 14→18, `02b` 15→18, `03a` 10→13, `03b` 15→16, `04a` 13→15, `06` 10→12, `07` 16→19, `08` 14→16, `09` 3→4, `10` 26→28, `11` 8→9, `12` 8→13; `02a`, `04b`, `05` unchanged. Each volume header ("本卷 N 条") synced to the actual section count.
- 同步位点：all 13 total-count declaration sites in the Chinese and English README moved from 197 to 229; the 16-row contents table and the per-volume counts in the symptom table were recomputed from disk; this file and the English version were updated together.
- 未动：volume set and division of labour unchanged; CI lens unchanged (volume and entry counts still computed from `criteria/`, `FLOOR` only guards deletions); the existing 197 entries were not touched.

## 0.3.8 — 2026-11-28 (second disciplined supplement: +15 entries, 182 → 197)
- **Added**: 15 criteria from the main library (original ids §2.18, 2.66, 2.70, 2.90, 2.104, 2.134, 2.145, 2.156, 2.157, 2.158, 2.169, 2.187, 2.195, 2.218, 2.310), each rewritten to this repo's four-part form (problem / mechanism / evidence / criterion). These carried binding-carrier traces (script names, function names, font names, vendor names, product names, source ids), so they were de-carriered: mechanism and criterion kept, identity stripped, readings reduced to orders of magnitude. 182 → 197 entries, still 17 volumes.
- **Rejected 1**: original id §2.213 does not resolve in the main library ledger (neither title nor body found); recorded as "no evidence, not admitted" rather than reconstructed from the title.
- **Volume split**: `01b` 13→14, `02b` 14→15, `03b` 13→15, `04a` 12→13, `05` 11→13, `07` 15→16, `08` 13→14, `10` 21→26, `11` 7→8; other volumes unchanged. Each volume header's "本卷 N 条" line reflects the actual section count.
- **Sync points**: all 13 total-count declaration sites in the Chinese and English README moved from 182 to 197; the 16-row contents table and the per-volume counts in the symptom table were recomputed from disk; this file and the English version were updated together.
- **Untouched**: volume set and division of labour unchanged; CI gate semantics unchanged; the existing 182 entries are byte-for-byte untouched. Single-volume character cap does not apply here (this repo has no such rule; the main library's 12000-char limit is not inherited), so `10` was not split at 26 entries.

## 0.3.7 — 2026-11-28 (one disciplined supplement: +43 entries, 139 -> 182)

- **What was added**: 43 criteria from the main library, each rewritten to this repo's de-identification standard as the four-part "problem / mechanism / evidence / criterion" form, keeping only the magnitude needed to support the criterion. Project names, tool names, paths, internal IDs, reverse-lookup-able dates and exact readings were stripped or rewritten as relative quantities (e.g. "about a hundred lines", "twenty-odd items"). The collection goes from 139 to 182 entries; volume count stays at 17.
- **Per volume**: `01a` 9->13, `01b` 11->13, `02a` 5->7, `02b` 12->14, `03a` 7->10, `03b` 7->13, `04a` 8->12, `04b` 9->12, `05` 9->11, `06` 9->10, `07` 14->15, `08` 10->13, `10` 17->21, `11` 5->7, `12` 4->8; `09` unchanged. Each volume's "this volume has N" header line was synced to its actual section count.
- **Synced sites**: all 13 total-count assertions in README (6 Chinese, 7 English) moved from 139 to 182; the 16-row contents table and the symptom-coverage table were updated per volume; this changelog and its English counterpart were updated together.
- **Untouched**: the volume set and their division of labour; the CI gate convention (volume and entry counts still computed from `criteria/`, `FLOOR` still only guards against deletion); not a word of the existing 139 entries was changed.

## 0.3.6 — 2026-11-28 (the CI gate actually lands: what 0.3.4 announced was never in effect)

- **Problem (a claim ahead of the fact)**: 0.3.4 states "the CI gate now reads the count from the self-declared numbers … all three steps pass locally", but `check.yml` still carried `len(vols) != 17` and `entries != 114`, and still required `114` in both READMEs. Once 0.3.5 pushed disk and READMEs to 139, the gate exited 1 locally — red on "count 139 ≠ 114" and "README does not contain 114". CI has been red since 0.3.5 landed, while 0.3.5's "Untouched" line still listed "the CI gate": it was not untouched, it was not in effect. This is exactly the error the collection files under volume `12` — documented capability with no entry point is a fail, not a note — landing on the repo itself.
- **Fix**: land what 0.3.4 described. ① Volume and entry counts are computed from `criteria/` on every run (`00-定名` does not count as entries); nothing hard-codes 17 or 114. ② Total-count claims are read from both READMEs and compared one by one — six Chinese groups (`17 卷 139 条。` / `N 条判据` / `读完 N 条` / `17 卷 / 139 条` / `现 N 条` / `N 条 / 17 卷`) and seven English groups (`17 volumes, 139 entries` / `N criteria` / `read all N entries` / `all N/N criteria` / `17 volumes / 139 entries` / `: N entries. It` / `N entries / 17 volumes`), thirteen groups in all; any mismatch goes red with the file, the line number and the matched text. ③ `FLOOR = 114` guards deletion only: below 114 is red, accretion is unconstrained. If a phrasing is edited away, the gate goes red on "missing claim site" instead of passing silently.
- **Correction (0.3.4 got this wrong)**: 0.3.4 claimed "each occurrence must equal the disk count", which is neither achievable nor right — the READMEs also carry 16 per-volume counts (`01a` 9 entries … `12` 4 entries) and the main library's own size (`394 entries at present`), none of which should equal the total. Implemented literally, that rule false-positives 22 times on the first run (16 per-volume counts, one main-library count, two range phrases `3–5 entries` and `1–3 entries`, one `394 entries`). This version uses two legs instead: thirteen total-count sites checked individually, plus the 16 rows of the contents table reconciled per volume — each row's count must equal that volume's actual `##` count, and the set of volumes must match the disk, so a deleted volume is named rather than absorbed.
- **Verification (reproducible, not a verbal green)**: the `run` blocks are extracted from `check.yml` and executed as-is — no copy, so the repo's own gate is what runs. Four cases. Positive: 17 volumes / 139 entries / 13 claim groups / 16 contents rows, all green, exit 0. Negative A, `README.md:21` changed from 139 to 138: exactly that one line is reported, exit 1. Negative B, contents table `01a` changed from 9 to 10 entries with the total left alone: exactly that one line is reported, exit 1. Negative C, `criteria/12-文档治理.md` deleted: volume count, total, contents-table volume set and relative links all go red, exit 1.
- **Untouched**: criterion text is unchanged; 139 entries and the 17-volume layout stand; no README prose or number needed editing (both were already at 139); the de-identification rules are unchanged. The 0.3.4 sentence stays — history is not rewritten, and this entry is the correction of record.

## 0.3.5 — 2026-11-28 (one-off disciplined supplement: +21 entries, 118 → 139)

- **Absorbed**: all 21 new criteria the main library added as §2.399–§2.419. None had appeared in this repo's 118-entry baseline — no duplicates; each was rewritten to this repo's de-identification rules (project names, tool names, paths, internal numbering, dates and precisely reverse-lookupable readings stripped; only the magnitudes a criterion needs are kept). Library-wide 118 → 139 entries; volumes stay at 17.
- **Where they went**: eleven in `10` — three on a single writer for visible state, semantic selectors and attribution for compensation layers, plus eight on small-scale physical effects, two different faces for a flip, multi-page scrolling, fixed plate width, shared styling, monospaced Latin, motion following the global setting, and duration alignment across concurrent animations; two in `07` (re-read the top entry before bumping a number, isolated worktree for parallel writes); two in `04a` (a status field is not a fact, a silent watchdog starving a heartbeat); two in `05` (a blocked change still needs an archive, per-seat persistence for long batches); two in `08` (attribute the symptom to its layer first, frame sampling determines observation coverage); one in `01b` (a degraded conclusion is "unconfirmed", not a fact); one in `06` (a multi-step commit is one `&&` chain). Filed by topic, not by the main library's numbering order.
- **Three counts, one source**: 139 on disk under `criteria/`, 139 in both READMEs, 139 on this line; the per-volume numbers move with it (`01b` 10→11, `04a` 6→8, `05` 7→9, `06` 8→9, `07` 12→14, `08` 8→10, `10` 6→17) together with each volume header, and both READMEs gain 2026-11-28 in their supplement dates.
- **Untouched**: the four-part entry structure, the 17-volume layout, `00-定名`, the CI gate, and the de-identification rules.

## 0.3.4 — 2026-11-27 (four new criteria absorbed from the main library: gate direction, regeneration coverage, failure messages, claims vs entry points)

- **Absorbed**: of the five entries the main library added over the 114-entry baseline, one (a conclusion must be overridden when its premise fails) was already in `01b`. Four were taken this round — three in `02b` (a regenerated document covers only the lines it writes itself; a gate that checks one direction lets declared-but-unused families pass; an empty failure message is no report) and one in `12` (documented capability with no entry point is a fail, not a note). Library-wide 114 → 118 entries; volumes stay at 17.
- **Why each was taken**: all four interlock with the existing criteria on measured gate coverage, zero-entry failure and silently skippable required items, but each covers a new layer — which lines the generator writes, whether the family has any instance, what the failure exit says, whether a claim is reachable. None is fully covered by an existing entry; none is runtime-layer material, so all belong to the criteria layer.
- **Three counts, one source**: 118 on disk under `criteria/`, 118 in both READMEs, 118 on this line; the per-volume numbers move with it (`02b` 9→12, `12` 3→4) together with each volume header.
- **The CI gate now reads the count from the self-declared numbers** (the only change to a protected path, `.github/workflows/check.yml`, made with maintainer approval): the old form hard-coded `entries != 114` and required `114` in the READMEs, so absorbing one criterion meant editing the gate first — and the gate is the last file that should be edited casually. The check degraded from "self-declared matches disk" to "whoever edits signs off". The new form reads every `17 卷 N 条` / `17 volumes, N entries` claim from both READMEs and requires each to equal the disk count, while `FLOOR = 114` guards against deletion only: criteria only accrete. All three steps pass locally; the negative case (shrinking the README number) goes red on "declared 114 ≠ disk 118".
- **Untouched**: the four-part structure and the de-identification rules (the four new entries were rewritten to the same rules — project names, tool names, paths, internal numbering, dates and exact readings stripped), the 17-volume layout, and `00-定名`.

## 0.3.3 — 2026-11-27 (Situation table extended to cold volumes; criterion text untouched)

- **Problem**: the README "find the volume by situation" table had only 9 rows, covering 9 volumes / 71 entries; the other 7 volumes / 43 entries (37.7% of the collection) could not be reached by situation and were pushed to topic browsing. Yet volume `07` of this very collection holds the symptom-index criterion — report real coverage numbers, coverage ≠ recall — while the repo never reported its own 9/17.
- **Change**: 7 rows added so all 16 criterion volumes are covered (`00-定名` is naming, not a criterion). The 7 new lines follow the "symptom + what I wrongly assumed" form required by the symptom-index criterion in `07`; they live in the README, with no new index volume.
- **Honest accounting**: the table now states 16/16 volumes and 114/114 entries reachable, but the third column holds only 16 representative symptoms — not a per-entry symptom index. Recall is unmeasured. Absence from the table does not mean the problem has never appeared; use the §4 contents table by topic.
- **Untouched**: 17 volumes, 114 entries, four-part criterion text, de-identification, CI gate. Chinese and English changed together.

## 0.3.2 — 2026-11-27 (Minimal CI: only the numbers it claims)

- **Problem**: this repo had no CI; volume and entry counts were tallied by hand, so a missed edit could leave the README and the disk disagreeing with nobody noticing.
- **Change**: a single `quality-gate` job in `check.yml` judging three things — (1) `criteria/` must hold 17 volumes and 114 entries (`00-定名.md`'s `##` headings are sections, not criteria), and both READMEs must state those numbers; (2) every relative link resolves on disk; (3) no trailing whitespace, no CRLF.
- **Why only these three**: this repo is a snapshot; criterion content belongs to the main library. What can rot here is exactly "claimed numbers vs disk" and "dirty files".
- **Untouched**: 17 volumes, 114 entries, criterion text.

## 0.3.1 — 2026-11-26 (Facade completion: contribution guide added, criteria untouched)

- `CONTRIBUTING.md` added: snapshot-repo boundaries, the four-part shape of a criterion, numbers kept identical in three places, Chinese/English changed together, CC BY 4.0 attribution.
- Criteria, volumes and entries untouched.

## 0.3.0 — 2026-11-26 (one-time alignment supplement: +1 entry, 113 → 114)

- **One entry added after rewrite**: the new main-library delta was screened individually; "a failed precondition must override the conclusion" is filed in `01b`, keeping the four-part problem/mechanism/evidence/criterion structure and a redaction note.
- **Filing and counts**: `01b` moves from 9 to 10 entries; the collection remains at 17 volumes and moves from 113 to 114 entries. Both README languages and their footers are updated.
- **Boundary unchanged**: this remains a one-time, manually selected criteria-layer snapshot, not the start of automatic tracking; no runtime code is added.
- **Redaction**: tool names, internal paths, dates and reverse-traceable precise readings are removed; the method chain of overriding conclusions, checking value domains, identifying parameter sources and rewriting conclusions is preserved.

## 0.2.4 — 2026-11-25 (a Vudgio review pass; criteria untouched)

- Contrast: column heads `#948D80` (3.10:1) to `#6E6857` (5.23:1); captions `#7A7469` (4.37:1) to `#726C60` (4.91:1); card and chip strokes `#C9C2B4` / `#D6CFC0` (1.67 / 1.35) to `#858072` (3.71 / 3.43).
- Type: the generator's `%d` truncated 11.5 / 13.5 / 15.5 to integers; `%.1f` restores 12.5 / 13.5 / 15.5.
- Layout: output cards now match the left column's height (64 to 96) with text centred; inter-chip arrows 14 to 22px.
- Finish: the footer mark is drawn (stroked circle plus slash) instead of the character "✕"; both SVGs gained `title` and `desc`.
- Wording: `过三条件` to `过三道关`, `阈值自反推` to `自推阈值`.
- One narrow-screen note added under each README image (at 375 the whole diagram scales to 0.32; the table carries the content).
- The four output arrows still start right after the last step rather than at one fixed x: fixing the start left 80-100px of dead space on the short rows, which reads worse than the original 75px spread in arrow length.

## 0.2.3 — 2026-11-25 (a reader-path diagram added; criteria untouched)

- New `docs/readers-path.zh.svg` and `docs/readers-path.en.svg`: three kinds of reader, four paths, drawn as one row per path — who on the left, the two or three moves in the middle, the output on the right.
- Each README embeds its own language version right after "What none of the three should do"; licence follows the body text, CC BY 4.0.
- The diagram carries only reading moves (pick a volume, pick an entry, answer in three grades, borrow the question, derive the threshold); no project names, no entry text, no numbers. The 113 entries, their four-part structure and redaction policy: untouched.

## 0.2.2 — 2026-11-25 (entry points added to the README; criteria untouched)

- Both language versions gain three sections after "How to read one criterion": **three kinds of reader** (self-check / review / agent rule source / your own rubric), **the fifteen-minute path**, and **find the volume by situation** (a 9-row reverse lookup linking each volume).
- One copyable sample each for self-check and agent rules, both rewritten from the first entry of `02a`; the three rewrite conditions are stated: subject is "must / must not", carries a true-or-false comparison, carries no project names or numbers from this collection.
- One navigation line above the contents table: the table is organised by volume; if you have one specific thing in hand, use the situation table.
- The 113 entries, their four-part structure, volume counts and redaction policy: untouched.

## 0.2.1 — 2026-11-25 (licence changed from Apache-2.0 to CC BY 4.0)

- This collection is criteria text, not software: Apache 2.0's patent clause has nothing to license here, and the NOTICE carriage obligation only adds friction for quoters. Moved to CC BY 4.0 — commercial use still allowed, attribution and change marking unchanged (§3(a)(1)).
- `LICENSE` replaced with the official CC BY 4.0 legal code (396 lines); `NOTICE` rewritten for licence, attribution and trademark (now citing §2(b)(2)).
- The 113 entries across 17 volumes, their four-part structure and redaction policy: untouched.

## 0.2.0 — 2026-11-25 (one disciplined supplement: +15 entries, 98 → 113)

- **15 entries added after rewrite**: selected one by one from the master's §2.374–§2.393 delta;
  2 were dropped (general point already covered, rest is runtime implementation), 15 rewritten
  as "principles that stand elsewhere" and filed into volumes. Each keeps the four-part
  problem/mechanism/evidence/criterion structure plus a redaction note.
- **Filing**: `02b` +3, `01a` +3, `01b` +1, `04b` +2, `07` +4, `08` +1, `06` +1 — now 17 volumes, 113 entries.
- **Redaction**: project names, paths, internal IDs, script names, commands, field names, model names,
  dates, and reverse-traceable precise readings all removed or made relative; §2.389 and §2.390
  (same layer) merged into one.
- **Statement synced**: Chinese and English READMEs and the snapshot statement now read "baseline
  2026-11-24 snapshot, one supplement 2026-11-25, still not tracking the master automatically".
  This is not the start of tracking — it is a one-time manual selection.
- **Boundary unchanged**: still a criteria-layer snapshot, no runtime code; outward check still required before push.

## 0.1.0 — 2026-11-24 (first landing, snapshot fixed)

- **17 volumes / 98 criteria** landed, grouped by theme, under `criteria/`.
- **`LICENSE`**: the full official Apache License 2.0 text (202 lines), attributed `Copyright (c) 2026 L4ST-afk`.
- **`NOTICE`**: shipped as required by §4(d), stating what this repository is and that it contains no third-party assets.
- **`README.md` / `README.en.md`**: seven sections in the Chinese original, mirrored by seven in English.
- **`docs/cover.jpg`**: the cover image — an ink-wash hollow seven-storey brick pagoda crowned by an ancient banyan; the eight inscription lines were checked character by character against the spec in `docs/封面.md`.
- **`AGENTS.md`**: commit identity, content boundaries, and the pre-push check; states that this is a snapshot layer with no runtime code.

### Snapshot statement

The criteria are fixed at the 98 entries of 2026-11-24. Whether and when to append is a separate decision; until then this repository does not move with the master.
