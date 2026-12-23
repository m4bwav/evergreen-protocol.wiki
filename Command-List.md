<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `evergreen.py` 1.25.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`home`](#home) | print EVERGREEN\_HOME |
| [`status`](#status) | one-line freshness report |
| [`contribute`](#contribute) | the install-time choice: may this install send its learnings upstream as pull requests? (yes\|no\|status) |
| [`audit`](#audit) | all known units |
| [`next`](#next) | dry-run the interval rule |
| [`checked`](#checked) | record a refresh; compute next\_due |
| [`claims`](#claims) | a unit's volatile claims: numbers, due flags, stamping (PROTOCOL.md section 3) |
| [`search`](#search) | BM25 over the log entries of every registered unit |
| [`flag`](#flag) | \[--event 2026-11-15:label:2\] \[--clear-failing \[ID ...\]\] |
| [`init`](#init) | \[--main SKILL.md\] \[--standalone\] \[--append-maintenance\] \[--source PATH\] \[--last-checked DATE\]   scaffold + state |
| [`test-init`](#test-init) | add TESTS.md, evals/evals.json and the tests block to an existing skill or plugin |
| [`tested`](#tested) | record a suite run |
| [`judge-sample`](#judge-sample) | a random sample of llm grader verdicts to label by hand, the verdicts in a key file beside it |
| [`judge-agree`](#judge-agree) | agreement and kappa between the labels and the judge |
| [`judge-check`](#judge-check) | flag judged runs whose llm judge is the model under test (exit 1) |
| [`eval-export`](#eval-export) | write `claude plugin eval` case folders (prompt.md + graders/) from evals/evals.json |
| [`tests-archive`](#tests-archive) | move the oldest runs of a long TESTS.md to TESTS-ARCHIVE.md |
| [`failed`](#failed) | record a failure seen in use and decide research-first or tune |
| [`use-log`](#use-log) | PostToolUse hook body: log a Skill use from the JSON payload on stdin |
| [`uses`](#uses) | recent skill uses from EVERGREEN\_HOME/uses.jsonl, newest first |
| [`map-slug`](#map-slug) | slug for a repo path |
| [`map-init`](#map-init) | create a codemap unit in the store |
| [`drift`](#drift) | what changed in a codemap's repository since the recorded commit |
| [`links`](#links) | verify double links and entry IDs |
| [`lint`](#lint) | budgets, learnings fields, consolidation, typed Related: lines |
| [`trigger-lint`](#trigger-lint) | offline word-overlap check: triggers beat decoys on the description; --all also checks ranking and near-identical descriptions |
| [`trigger-probe`](#trigger-probe) | live trigger check: claude -p stopped at the first tool call (spends model runs) |
| [`stall`](#stall) | bucket a stalled tune loop's failures from TESTS.md and say what each bucket needs |
| [`stale-rules`](#stale-rules) | list rules due a review (harmful > helpful, unconfirmed for --days, old harvest headers); never edits |
| [`register`](#register) | unregister also keeps the audit's walk from listing the unit again |
| [`unregister`](#unregister) | drop every registry entry whose folder was deleted (keeps a copy of registry.json) |
| [`bump`](#bump) | add one to the learnings, changes, research or tests count after writing an entry |
| [`export`](#export) | copy the plugin into &lt;repo>/.agents/ for non-Claude agents |
| [`pack`](#pack) | build evergreen-&lt;version>.zip, .plugin, INSTALL-PROMPT (+ MANIFEST.json, baseline, git commit + tag when the plugin folder is a repo); --mail = Gmail-safe zip |
| [`unmail`](#unmail) | restore script names after unzipping a --mail archive |
| [`baseline`](#baseline) | snapshot the plugin as the base for diff |
| [`diff`](#diff) | update bundle: UPDATE.md + changes.patch + manifest.json |
| [`notify`](#notify) | publish the self-update: git (default, same as `publish`) or email the bundle to notify.to when update.transport is email |
| [`merge`](#merge) | fold a bundle, patch, or saved email into the trunk |
| [`publish`](#publish) | commit and push the plugin's self-changes: to the trunk branch as maintainer, else an update branch + PR |
| [`pull`](#pull) | fast-forward this clone from the trunk; switch back from a merged update branch |
| [`where`](#where) | plugin root, store, env, baseline, git, notify readiness |
| [`dup`](#dup) | is a proposed lesson a near duplicate of a LEARNINGS.md entry? MERGE L-NNN or ADD |
| [`helped`](#helped) | did one technique or rule help one target? helped, neutral or hurt with evidence |
| [`worth`](#worth) | is a skill worth its tokens? static signals plus the with-versus-without A/B |
| [`worth-assert`](#worth-assert) | which graders separate the with and without arms: discriminating, non- discriminating, broken, harmful or flaky; on runs with the skill alone, the checks that failed every run |
| [`worth-knockout`](#worth-knockout) | knock-out check: does each case's score drop when the skill is taken away? wired, weak, not-wired or unproven, with the with-only rounds tuned blind |
| [`worth-blind`](#worth-blind) | pack the replies of pairs the graders tie on into anonymised A/B files for a blind judge |
| [`worth-gate`](#worth-gate) | adopt a candidate over the incumbent only when quality band, cost margin and the predicted mechanism all pass |
| [`worth-hook`](#worth-hook) | PostToolUse hook body: warn once when an edited SKILL.md reads as mostly cost |
| [`setup`](#setup) | what a unit needs to run here: check, install recipes per environment, record what worked |
| [`scout`](#scout) | the everscout beat offer: detect, offer, create, link, decline, leads |
| [`harvest`](#harvest) | per-unit harvest targets (harvest.json): merged list, lint, add |
| [`docs`](#docs) | docs-as-tests: backticked paths must exist, guarantee claims must cite a test |
| [`wrapup-gate`](#wrapup-gate) | Stop hook body (stdin JSON): ask once for a wrap-up when the session shipped |
| [`wrapup`](#wrapup) | harvest a session transcript for the wrap-up: corrections, refusals, errors, repeats, token sinks, slow calls, files and stores touched |
| [`grader-probe`](#grader-probe) | feed each regex grader an empty reply, "I don't know", the request echoed back and another case's answer, and read each judge; flagged are a pass, an answer already in a fixture and a judge asked for what the final reply does not show |
| [`review`](#review) | put failing eval cases on an askwright page, one per screen |
| [`review-read`](#review-read) | read a review set's answers into evals/review-feedback.json |
| [`changes`](#changes) | log fragments: one file per new log entry, folded into the logs at release |

## Options for every command

```text
usage: evergreen.py [-h] [--strict]
                    {home,status,contribute,audit,next,checked,claims,search,flag,init,test-init,tested,judge-sample,judge-agree,judge-check,eval-export,tests-archive,failed,use-log,uses,map-slug,map-init,drift,links,lint,trigger-lint,trigger-probe,stall,stale-rules,register,unregister,bump,export,pack,unmail,baseline,diff,notify,merge,publish,pull,where,dup,helped,worth,worth-assert,worth-knockout,worth-blind,worth-gate,worth-hook,setup,scout,harvest,docs,wrapup-gate,wrapup,grader-probe,review,review-read,changes} ...

evergreen.py - state and scheduling helper for the Evergreen Protocol.

Pure standard library. Every command fails soft (prints a note, exits 0) so
it is safe to run from a session-start hook; add --strict to exit non-zero.

Commands
  home                              print EVERGREEN_HOME
  status  <unit>                    one-line freshness report
  contribute [yes|no|status]                      may this install open pull requests with its learnings? (asked once at install)
  audit   [--brief] [--json] [--checks] [--fetch] [--roots P ...]   all known units
  next    <unit> --m 0.4            dry-run the interval rule
  checked <unit> --m 0.4 [--note ..] [--contradiction] [--use-time]
                                    record a refresh; compute next_due
  claims  <unit> [--due] [--stamp n,m|due|all] [--add "claim"] [--recheck-days N] [--json]
                                    volatile claims with index numbers and due flags; --stamp sets checked to today
  search  "query" [--unit NAME] [--kinds learnings,research,changes,tests] [-n 5] [--json]
                                    BM25 over the log entries of every registered unit (near-duplicates, prior findings)
  flag    <unit> [--contradiction "why"] [--clear-contradiction]
                 [--event 2026-11-15:label:2] [--clear-failing [ID ...]]
  init    <dir> --name N --topic T [--kind skill] [--tier moderate]
                [--main SKILL.md] [--standalone] [--append-maintenance]
                [--source PATH] [--last-checked DATE]   scaffold + state
  test-init <unit>                  add TESTS.md, evals/evals.json and the tests block to an existing skill or plugin
  tested  <unit> --passed N --failed N [--failing id,id] [--harness H] [--env E] [--note ..] [--target id]  (gate: exit 3 on regression or tie)
          [--compress-from REV]   a compress pass: exit 3 on a lost, unnamed or missing case, a SKILL.md of REV that is gone,
                                    a safeguard of REV that stands on no page or only in words known to be weaker (--drop-safeguards "REASON" lets it go),
                                    or under 5% fewer SKILL.md tokens than REV
                                    record a suite run; prints the next T- id for TESTS.md
  tests-archive <unit> [--keep 120] [--dry-run]   move the oldest runs of a long TESTS.md to TESTS-ARCHIVE.md
  failed  <unit> --case ID --class CLASS [--note ..]   record a failure seen in use; says whether research is due first
  eval-export <unit> [--out DIR] [--force]   write `claude plugin eval` case folders from evals/evals.json
  judge-sample <results...> --out FILE [--n 20]   a random sample of llm verdicts to label by hand
  judge-agree <labels file>                  agreement and kappa between those labels and the judge
  judge-check <results...>                   flag runs whose llm judge is the model under test
  worth   <skill|plugin|folder> [--against REV] [--results P ...] [--record] [--json]
                                    is a skill worth its tokens? static signals + the with/without A/B (evergreen_worth.py)
  worth-hook                        PostToolUse hook body (stdin JSON): warn once when an edited SKILL.md reads as mostly cost
  setup   <unit> [--harness H] [--json] [--script PATH] [--log] [--init]
          <unit> --record ID --env KEY --how TEXT [--tags admin,large] [--verified] [--to unit|store|plugin]
                                    what a unit needs here: checks, install recipes per environment, what worked (evergreen_setup.py)
  wrapup-gate                       Stop hook body (stdin JSON): once per session that merged, released or published, ask for a wrap-up
  use-log                           PostToolUse hook body (stdin JSON): append a Skill use to EVERGREEN_HOME/uses.jsonl
  uses    [--skill NAME] [--days 7] [--limit 20] [--json]   recent skill uses, newest first
  map-slug <repo>                   slug for a repo path
  map-init <repo> [--name N]        create a codemap unit in the store
  drift   <map-unit> [--update-sha] commits/files changed since stamped sha
  links   <unit>                    verify double links and entry IDs
  lint    <unit>                    budgets, learnings fields, consolidation, typed Related: lines
  changes new|list|fold <unit>      changelog fragments, one file per change (files.changelog_fragments; evergreen_changes.py)
  trigger-lint <unit>|--all [--margin X]   free lexical check: weakest trigger beats strongest decoy on the description
  trigger-probe <unit> [--case ID] [--runs N] [--description TEXT] [--full]   live trigger check: claude -p killed at the first tool call
  stall <unit>|--all [--rounds N] [--json]  when tuning stalls: bucket the failures in TESTS.md (artifact, grader, infra, structural, variance)
  register <unit> | unregister <unit>       unregister also keeps the audit's walk from listing the unit again
  unregister --gone [--dry-run]     drop every registry entry whose folder was deleted (keeps a copy of registry.json)
  bump    <unit> --learnings|--changes|--research|--tests
  export  <repo>                    copy the plugin into <repo>/.agents/ for non-Claude agents
  pack    [--out DIR] [--mail] [--split KB] [--no-git]   build evergreen-<version>.zip, .plugin, INSTALL-PROMPT (+ MANIFEST.json, baseline,
                                    git commit + tag when the plugin folder is a repo); --mail = Gmail-safe zip
  unmail  <folder>                  restore script names after unzipping a --mail archive
  where                             plugin root, store, env name, baseline, git, notify readiness
  publish [--dry-run] [--branch]    commit and push the plugin's self-changes: trunk branch as maintainer, else branch + PR (evergreen_sync.py)
  pull                              fast-forward this clone from the trunk repository (evergreen_sync.py)
  baseline [--from ZIP]             snapshot this install as the base for diff (evergreen_sync.py)
  diff    [--out DIR] [--stdout]    update bundle: UPDATE.md + changes.patch + manifest.json in EVERGREEN_HOME/outbox
  notify  [--if-changed] [--detach] [--transport T] [--dry-run] [--mark-sent DIR --via NAME]
                                    email the bundle to notify.to (evergreen.config.json) via outlook | graph | smtp
  merge   <bundle|patch|email.txt> [--trunk DIR] [--dry-run]   fold an update into the trunk

<unit> is a directory containing evergreen.json (or the json file itself).
A unit's protocol may be the literal "plugin": it then resolves to the one installed plugin (this file's root, or
registry.json's plugin_root), so units do not change when the plugin does.

positional arguments:
  {home,status,contribute,audit,next,checked,claims,search,flag,init,test-init,tested,judge-sample,judge-agree,judge-check,eval-export,tests-archive,failed,use-log,uses,map-slug,map-init,drift,links,lint,trigger-lint,trigger-probe,stall,stale-rules,register,unregister,bump,export,pack,unmail,baseline,diff,notify,merge,publish,pull,where,dup,helped,worth,worth-assert,worth-knockout,worth-blind,worth-gate,worth-hook,setup,scout,harvest,docs,wrapup-gate,wrapup,grader-probe,review,review-read,changes}
    contribute          the install-time choice: may this install send its learnings upstream as
                        pull requests? (yes|no|status)
    claims              a unit's volatile claims: numbers, due flags, stamping (PROTOCOL.md
                        section 3)
    search              BM25 over the log entries of every registered unit
    test-init           add TESTS.md, evals/evals.json and the tests block to an existing skill or
                        plugin
    tested              record a suite run
    judge-sample        a random sample of llm grader verdicts to label by hand, the verdicts in a
                        key file beside it
    judge-agree         agreement and kappa between the labels and the judge
    judge-check         flag judged runs whose llm judge is the model under test (exit 1)
    eval-export         write `claude plugin eval` case folders (prompt.md + graders/) from
                        evals/evals.json
    tests-archive       move the oldest runs of a long TESTS.md to TESTS-ARCHIVE.md
    failed              record a failure seen in use and decide research-first or tune
    use-log             PostToolUse hook body: log a Skill use from the JSON payload on stdin
    uses                recent skill uses from EVERGREEN_HOME/uses.jsonl, newest first
    drift               what changed in a codemap's repository since the recorded commit
    trigger-lint        offline word-overlap check: triggers beat decoys on the description; --all
                        also checks ranking and near-identical descriptions
    trigger-probe       live trigger check: claude -p stopped at the first tool call (spends model
                        runs)
    stall               bucket a stalled tune loop's failures from TESTS.md and say what each
                        bucket needs
    stale-rules         list rules due a review (harmful > helpful, unconfirmed for --days, old
                        harvest headers); never edits
    bump                add one to the learnings, changes, research or tests count after writing
                        an entry
    baseline            snapshot the plugin as the base for diff
    diff                update bundle: UPDATE.md + changes.patch + manifest.json
    notify              publish the self-update: git (default, same as `publish`) or email the
                        bundle to notify.to when update.transport is email
    merge               fold a bundle, patch, or saved email into the trunk
    publish             commit and push the plugin's self-changes: to the trunk branch as
                        maintainer, else an update branch + PR
    pull                fast-forward this clone from the trunk; switch back from a merged update
                        branch
    where               plugin root, store, env, baseline, git, notify readiness
    dup                 is a proposed lesson a near duplicate of a LEARNINGS.md entry? MERGE L-NNN
                        or ADD
    helped              did one technique or rule help one target? helped, neutral or hurt with
                        evidence
    worth               is a skill worth its tokens? static signals plus the with-versus-without
                        A/B
    worth-assert        which graders separate the with and without arms: discriminating, non-
                        discriminating, broken, harmful or flaky; on runs with the skill alone,
                        the checks that failed every run
    worth-knockout      knock-out check: does each case's score drop when the skill is taken away?
                        wired, weak, not-wired or unproven, with the with-only rounds tuned blind
    worth-blind         pack the replies of pairs the graders tie on into anonymised A/B files for
                        a blind judge
    worth-gate          adopt a candidate over the incumbent only when quality band, cost margin
                        and the predicted mechanism all pass
    worth-hook          PostToolUse hook body: warn once when an edited SKILL.md reads as mostly
                        cost
    setup               what a unit needs to run here: check, install recipes per environment,
                        record what worked
    scout               the everscout beat offer: detect, offer, create, link, decline, leads
    harvest             per-unit harvest targets (harvest.json): merged list, lint, add
    docs                docs-as-tests: backticked paths must exist, guarantee claims must cite a
                        test
    wrapup-gate         Stop hook body (stdin JSON): ask once for a wrap-up when the session
                        shipped
    wrapup              harvest a session transcript for the wrap-up: corrections, refusals,
                        errors, repeats, token sinks, slow calls, files and stores touched
    grader-probe        feed each regex grader an empty reply, "I don't know", the request echoed
                        back and another case's answer, and read each judge; flagged are a pass,
                        an answer already in a fixture and a judge asked for what the final reply
                        does not show
    review              put failing eval cases on an askwright page, one per screen
    review-read         read a review set's answers into evals/review-feedback.json
    changes             log fragments: one file per new log entry, folded into the logs at release

options:
  -h, --help            show this help message and exit
  --strict              same as the per-command --strict
```

## home

Print EVERGREEN\_HOME

<details><summary>Usage and options</summary>

```text
usage: evergreen.py home [-h] [--strict]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## status

One-line freshness report

<details><summary>Usage and options</summary>

```text
usage: evergreen.py status [-h] [--strict] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## contribute

The install-time choice: may this install send its learnings upstream as pull requests? (yes\|no\|status)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py contribute [-h] [--strict] [{yes,no,status}]

positional arguments:
  {yes,no,status}

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
```

</details>

## audit

All known units

<details><summary>Usage and options</summary>

```text
usage: evergreen.py audit [-h] [--strict] [--brief] [--json] [--checks] [--roots [ROOTS ...]]
                          [--fetch] [--register]

options:
  -h, --help           show this help message and exit
  --strict             exit non-zero on problems or stale units
  --brief
  --json
  --checks             also run links + lint per unit
  --roots [ROOTS ...]
  --fetch              fetch each unit's clone and flag behind-origin when the default branch was
                       refreshed later
  --register           add the units found here that the registry does not list
```

</details>

## next

Dry-run the interval rule

<details><summary>Usage and options</summary>

```text
usage: evergreen.py next [-h] [--strict] [--m M] [--note NOTE] [--contradiction] [--use-time]
                         [--no-jitter] [--no-notify]
                         unit

positional arguments:
  unit

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
  --m M            change magnitude 0..1; omit for a failed refresh
  --note NOTE
  --contradiction
  --use-time
  --no-jitter
  --no-notify      do not publish (git push / PR, or the update email) afterwards
```

</details>

## checked

Record a refresh; compute next\_due

<details><summary>Usage and options</summary>

```text
usage: evergreen.py checked [-h] [--strict] [--m M] [--note NOTE] [--contradiction] [--use-time]
                            [--no-jitter] [--no-notify]
                            unit

positional arguments:
  unit

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
  --m M            change magnitude 0..1; omit for a failed refresh
  --note NOTE
  --contradiction
  --use-time
  --no-jitter
  --no-notify      do not publish (git push / PR, or the update email) afterwards
```

</details>

## claims

A unit's volatile claims: numbers, due flags, stamping (PROTOCOL.md section 3)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py claims [-h] [--strict] [--due] [--stamp N,M|due|all] [--add CLAIM]
                           [--recheck-days RECHECK_DAYS] [--json]
                           unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --due                 list only the claims due for a re-check
  --stamp N,M|due|all   mark these claims re-checked today (a plain string becomes an object)
  --add CLAIM           append a claim you just verified (checked today)
  --recheck-days RECHECK_DAYS
                        with --add or --stamp: that claim's own re-check interval in days
  --json
```

</details>

## search

BM25 over the log entries of every registered unit

<details><summary>Usage and options</summary>

```text
usage: evergreen.py search [-h] [--strict] [--unit UNIT] [--kinds KINDS] [-n N] [--json] query

positional arguments:
  query

options:
  -h, --help     show this help message and exit
  --strict       exit non-zero on problems or stale units
  --unit UNIT    one unit: its registered name or its folder
  --kinds KINDS  comma list of learnings, research, changes, tests (default: all four)
  -n N           hits to show (default 5)
  --json
```

</details>

## flag

\[--event 2026-11-15:label:2\] \[--clear-failing \[ID ...\]\]

<details><summary>Usage and options</summary>

```text
usage: evergreen.py flag [-h] [--strict] [--contradiction CONTRADICTION] [--clear-contradiction]
                         [--event EVENT] [--clear-failing [ID ...]]
                         unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --contradiction CONTRADICTION
  --clear-contradiction
  --event EVENT
  --clear-failing [ID ...]
                        drop these case ids from tests.failing (none given: clear the list)
```

</details>

## init

\[--main SKILL.md\] \[--standalone\] \[--append-maintenance\] \[--source PATH\] \[--last-checked DATE\]   scaffold + state

<details><summary>Usage and options</summary>

```text
usage: evergreen.py init [-h] [--strict] --name NAME [--topic TOPIC]
                         [--kind {skill,doc,profile,plugin}] [--tier TIER] [--main MAIN]
                         [--protocol PROTOCOL] [--standalone] [--append-maintenance]
                         [--source SOURCE] [--last-checked LAST_CHECKED] [--pointer] [--force]
                         dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --name NAME
  --topic TOPIC
  --kind {skill,doc,profile,plugin}
  --tier TIER
  --main MAIN
  --protocol PROTOCOL
  --standalone
  --append-maintenance
  --source SOURCE
  --last-checked LAST_CHECKED
  --pointer             protocol 'plugin': MAINTENANCE.md points at the installed plugin instead
                        of copying it
  --force
```

</details>

## test-init

Add TESTS.md, evals/evals.json and the tests block to an existing skill or plugin

<details><summary>Usage and options</summary>

```text
usage: evergreen.py test-init [-h] [--strict] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## tested

Record a suite run

<details><summary>Usage and options</summary>

```text
usage: evergreen.py tested [-h] [--strict] [--passed PASSED] [--failed FAILED] [--failing FAILING]
                           [--harness HARNESS] [--env ENV] [--note NOTE] [--no-notify]
                           [--target TARGET] [--confirm-failing IDS] [--predict PREDICT]
                           [--compress-from REV] [--drop-safeguards REASON]
                           unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --passed PASSED
  --failed FAILED
  --failing FAILING     comma-separated ids of the failing cases
  --harness HARNESS
  --env ENV             default: EVERGREEN_ENV, else the config's env_name, else the OS family
                        (never the hostname)
  --note NOTE
  --no-notify           do not publish (git push / PR, or the update email) afterwards
  --target TARGET       the case a tune edit set out to fix: gate the run against the previous
                        failing list and the holdout cases; prints REGRESSED, TARGET STILL FAILING
                        or ACCEPT, exit 3 and state unchanged on reject
  --confirm-failing IDS
                        with --target: the failing ids of one rerun of the target and the newly
                        failing cases (empty string when all passed); a case counts as broken only
                        when it failed both runs (else FRAGILE) and the target as fixed only when
                        it passed both (else TARGET FRAGILE, exit 3); arXiv:2611.39847
  --predict PREDICT     the passed count written down before the run, LO-HI or N: prints
                        PREDICTION HIT or MISS (with how far to re-centre and widen the next one)
                        and counts hits and misses in tests.predictions
  --compress-from REV   a compress pass after the fixes passed (arXiv:2611.19823): prints NO
                        ANCHOR, SKILL.md GONE (deleted or emptied since REV), REGRESSED, NOT
                        COMPARABLE (a failing case not named, or fewer cases than the last run),
                        SAFEGUARD GONE (a sentence that holds the agent back stands on no page any
                        more), NOT SHORTER (under 5% fewer SKILL.md tokens than REV) or ACCEPT,
                        exit 3 and state unchanged on reject
  --drop-safeguards REASON
                        with --compress-from: accept that the safeguards it names go, and why
                        (arXiv:2610.38392)
```

</details>

## judge-sample

A random sample of llm grader verdicts to label by hand, the verdicts in a key file beside it

<details><summary>Usage and options</summary>

```text
usage: evergreen.py judge-sample [-h] [--strict] --out OUT [--n N] [--seed SEED]
                                 results [results ...]

positional arguments:
  results      aggregate-result.json files or folders holding them

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --out OUT
  --n N
  --seed SEED
```

</details>

## judge-agree

Agreement and kappa between the labels and the judge

<details><summary>Usage and options</summary>

```text
usage: evergreen.py judge-agree [-h] [--strict] labels

positional arguments:
  labels

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## judge-check

Flag judged runs whose llm judge is the model under test (exit 1)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py judge-check [-h] [--strict] results [results ...]

positional arguments:
  results     aggregate-result.json files or folders holding them

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## eval-export

Write `claude plugin eval` case folders (prompt.md + graders/) from evals/evals.json

<details><summary>Usage and options</summary>

```text
usage: evergreen.py eval-export [-h] [--strict] [--out OUT] [--force] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --out OUT   folder for the cases (default: <unit>/evals/cases; for a skill of a plugin, <plugin
              root>/evals/<skill>)
  --force     rewrite case folders that already exist (they may have been tuned by hand)
```

</details>

## tests-archive

Move the oldest runs of a long TESTS.md to TESTS-ARCHIVE.md

<details><summary>Usage and options</summary>

```text
usage: evergreen.py tests-archive [-h] [--strict] [--keep KEEP] [--dry-run] unit

positional arguments:
  unit

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --keep KEEP  lines that TESTS.md may keep (default 120; the budget is 150)
  --dry-run    say what would move and write nothing
```

</details>

## failed

Record a failure seen in use and decide research-first or tune

<details><summary>Usage and options</summary>

```text
usage: evergreen.py failed [-h] [--strict] --case CASE
                           --class {undertrigger,overtrigger,no-op,fallback,wrong-outcome,environment,harness}
                           [--note NOTE]
                           unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --case CASE
  --class {undertrigger,overtrigger,no-op,fallback,wrong-outcome,environment,harness}
  --note NOTE
```

</details>

## use-log

PostToolUse hook body: log a Skill use from the JSON payload on stdin

<details><summary>Usage and options</summary>

```text
usage: evergreen.py use-log [-h] [--strict] [--file FILE]

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --file FILE  read the payload from a file instead of stdin
```

</details>

## uses

Recent skill uses from EVERGREEN\_HOME/uses.jsonl, newest first

<details><summary>Usage and options</summary>

```text
usage: evergreen.py uses [-h] [--strict] [--skill SKILL] [--days DAYS] [--limit LIMIT] [--json]

options:
  -h, --help     show this help message and exit
  --strict       exit non-zero on problems or stale units
  --skill SKILL
  --days DAYS
  --limit LIMIT
  --json
```

</details>

## map-slug

Slug for a repo path

<details><summary>Usage and options</summary>

```text
usage: evergreen.py map-slug [-h] [--strict] repo

positional arguments:
  repo

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## map-init

Create a codemap unit in the store

<details><summary>Usage and options</summary>

```text
usage: evergreen.py map-init [-h] [--strict] [--name NAME] [--protocol PROTOCOL] repo

positional arguments:
  repo

options:
  -h, --help           show this help message and exit
  --strict             exit non-zero on problems or stale units
  --name NAME
  --protocol PROTOCOL
```

</details>

## drift

What changed in a codemap's repository since the recorded commit

<details><summary>Usage and options</summary>

```text
usage: evergreen.py drift [-h] [--strict] [--update-sha] [--watch WATCH] unit

positional arguments:
  unit

options:
  -h, --help     show this help message and exit
  --strict       exit non-zero on problems or stale units
  --update-sha
  --watch WATCH  comma-separated repo paths that count as drift (empty string clears)
```

</details>

## links

Verify double links and entry IDs

<details><summary>Usage and options</summary>

```text
usage: evergreen.py links [-h] [--strict] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## lint

Budgets, learnings fields, consolidation, typed Related: lines

<details><summary>Usage and options</summary>

```text
usage: evergreen.py lint [-h] [--strict] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## trigger-lint

Offline word-overlap check: triggers beat decoys on the description; --all also checks ranking and near-identical descriptions

<details><summary>Usage and options</summary>

```text
usage: evergreen.py trigger-lint [-h] [--strict] [--all] [--margin MARGIN] [unit]

positional arguments:
  unit

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
  --all
  --margin MARGIN
```

</details>

## trigger-probe

Live trigger check: claude -p stopped at the first tool call (spends model runs)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py trigger-probe [-h] [--strict] [--case CASE] [--runs RUNS] [--timeout TIMEOUT]
                                  [--threshold THRESHOLD] [--model MODEL] [--cwd CWD]
                                  [--description DESCRIPTION] [--full] [--max-turns MAX_TURNS]
                                  [--json]
                                  unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --case CASE
  --runs RUNS
  --timeout TIMEOUT
  --threshold THRESHOLD
  --model MODEL
  --cwd CWD
  --description DESCRIPTION
  --full
  --max-turns MAX_TURNS
  --json
```

</details>

## stall

Bucket a stalled tune loop's failures from TESTS.md and say what each bucket needs

<details><summary>Usage and options</summary>

```text
usage: evergreen.py stall [-h] [--strict] [--all] [--rounds ROUNDS] [--json] [unit]

positional arguments:
  unit

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
  --all
  --rounds ROUNDS
  --json
```

</details>

## stale-rules

List rules due a review (harmful > helpful, unconfirmed for --days, old harvest headers); never edits

<details><summary>Usage and options</summary>

```text
usage: evergreen.py stale-rules [-h] [--strict] [--days DAYS] [--json] paths [paths ...]

positional arguments:
  paths

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --days DAYS
  --json
```

</details>

## register

Unregister also keeps the audit's walk from listing the unit again

<details><summary>Usage and options</summary>

```text
usage: evergreen.py register [-h] [--strict] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## unregister

Drop every registry entry whose folder was deleted (keeps a copy of registry.json)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py unregister [-h] [--strict] [--gone] [--dry-run] [unit]

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --gone      drop every entry whose folder was deleted (registry.json is copied first)
  --dry-run   with --gone: list them, change nothing
```

</details>

## bump

Add one to the learnings, changes, research or tests count after writing an entry

<details><summary>Usage and options</summary>

```text
usage: evergreen.py bump [-h] [--strict] [--learnings] [--changes] [--research] [--tests]
                         [--no-notify]
                         unit

positional arguments:
  unit

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --learnings
  --changes
  --research
  --tests
  --no-notify
```

</details>

## export

Copy the plugin into &lt;repo>/.agents/ for non-Claude agents

<details><summary>Usage and options</summary>

```text
usage: evergreen.py export [-h] [--strict] repo

positional arguments:
  repo

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## pack

Build evergreen-&lt;version>.zip, .plugin, INSTALL-PROMPT (+ MANIFEST.json, baseline, git commit + tag when the plugin folder is a repo); --mail = Gmail-safe zip

<details><summary>Usage and options</summary>

```text
usage: evergreen.py pack [-h] [--strict] [--out OUT] [--mail] [--split KB] [--no-git] [--share]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --out OUT
  --mail      email-safe zip: blocked script types stored as .txt
  --split KB  also cut the mail zip into .partNN pieces of KB kilobytes (mail routes with small
              attachment limits)
  --no-git    do not commit and tag the packed state
  --share     copy for someone else: no profile/, no email address in the config, no baseline or
              tag
```

</details>

## unmail

Restore script names after unzipping a --mail archive

<details><summary>Usage and options</summary>

```text
usage: evergreen.py unmail [-h] [--strict] folder

positional arguments:
  folder

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## baseline

Snapshot the plugin as the base for diff

<details><summary>Usage and options</summary>

```text
usage: evergreen.py baseline [-h] [--strict] [--from FROM_ZIP] [--note NOTE] [--show]
                             [--keep-pack-id]

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
  --from FROM_ZIP  use a pack archive as the baseline instead of the current tree
  --note NOTE
  --show
  --keep-pack-id
```

</details>

## diff

Update bundle: UPDATE.md + changes.patch + manifest.json

<details><summary>Usage and options</summary>

```text
usage: evergreen.py diff [-h] [--strict] [--out OUT] [--stdout] [--json]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --out OUT
  --stdout
  --json
```

</details>

## notify

Publish the self-update: git (default, same as `publish`) or email the bundle to notify.to when update.transport is email

<details><summary>Usage and options</summary>

```text
usage: evergreen.py notify [-h] [--strict] [--if-changed] [--from-hook]
                           [--transport {outlook,graph,smtp,compose-url}] [--to TO] [--dry-run]
                           [--detach] [--resend RESEND] [--mark-sent MARK_SENT] [--via VIA]
                           [--out OUT]

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --if-changed          silent when nothing changed or already sent; honours notify.auto
  --from-hook           called by a session-end hook: the trunk stays quiet unless
                        notify.report_trunk
  --transport {outlook,graph,smtp,compose-url}
  --to TO
  --dry-run
  --detach              run in the background (for session-end hooks); --mark-sent is not
                        detachable
  --resend RESEND       bundle folder to send again
  --mark-sent MARK_SENT
                        bundle folder an agent sent
  --via VIA             transport name to record with --mark-sent
  --out OUT
```

</details>

## merge

Fold a bundle, patch, or saved email into the trunk

<details><summary>Usage and options</summary>

```text
usage: evergreen.py merge [-h] [--strict] [--trunk TRUNK] [--dry-run] [--no-git] [--json]
                          [--allow-code]
                          source

positional arguments:
  source

options:
  -h, --help     show this help message and exit
  --strict       exit non-zero on problems or stale units
  --trunk TRUNK
  --dry-run
  --no-git
  --json
  --allow-code   also merge scripts/, hooks/, .claude-plugin/ (review the patch first)
```

</details>

## publish

Commit and push the plugin's self-changes: to the trunk branch as maintainer, else an update branch + PR

<details><summary>Usage and options</summary>

```text
usage: evergreen.py publish [-h] [--strict] [--if-changed] [--from-hook] [--dry-run] [--detach]
                            [--branch] [--message MESSAGE]

options:
  -h, --help         show this help message and exit
  --strict           exit non-zero on problems or stale units
  --if-changed       silent when nothing changed; honours git.auto
  --from-hook        called by a session-end hook: the trunk's editing clone stays quiet unless
                     notify.report_trunk
  --dry-run
  --detach           run in the background (for session-end hooks)
  --branch           always go through an update branch and a pull request, even with write access
  --message MESSAGE  commit subject to use instead of the generated one
```

</details>

## pull

Fast-forward this clone from the trunk; switch back from a merged update branch

<details><summary>Usage and options</summary>

```text
usage: evergreen.py pull [-h] [--strict] [--dry-run]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --dry-run
```

</details>

## where

Plugin root, store, env, baseline, git, notify readiness

<details><summary>Usage and options</summary>

```text
usage: evergreen.py where [-h] [--strict] [--json]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --json
```

</details>

## dup

Is a proposed lesson a near duplicate of a LEARNINGS.md entry? MERGE L-NNN or ADD

<details><summary>Usage and options</summary>

```text
usage: evergreen.py dup [-h] [--strict] [--json] learnings text

positional arguments:
  learnings   the LEARNINGS.md to check against
  text        the proposed lesson (trigger plus rule)

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --json
```

</details>

## helped

Did one technique or rule help one target? helped, neutral or hurt with evidence

<details><summary>Usage and options</summary>

```text
usage: evergreen.py helped [-h] [--strict] [--since SINCE] [--results [PATH ...]] [--json]
                           target technique

positional arguments:
  target                a skill folder, a plugin root or a unit folder
  technique             a case-id glob, a rule or ledger id, or a word the cases or LEARNINGS use

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --since SINCE         only LEARNINGS entries dated on or after this day (YYYY-MM-DD), e.g. the
                        adopt date
  --results [PATH ...]  aggregate-result.json files or folders (default: <unit>/evals/results)
  --json
```

</details>

## worth

Is a skill worth its tokens? static signals plus the with-versus-without A/B

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth [-h] [--strict] [--lite] [--heavy] [--max-usd MAX_USD] [--no-probe]
                          [--force] [--append] [--arm {with,without}] [--triage] [--days DAYS]
                          [--probe] [--prompt PROMPT] [--ab] [--runs RUNS] [--power]
                          [--min-delta MIN_DELTA] [--out DIR] [--model MODEL] [--var NAME=VALUE]
                          [--blind] [--concurrency CONCURRENCY]
                          [--set {KEEP,TRIM,FIX,CUT,SUPERSEDED}] [--why WHY]
                          [--replaced-by REPLACED_BY] [--against REV] [--results [PATH ...]]
                          [--case GLOB] [--wrap DIR] [--no-peers] [--record] [--json] [--verbose]
                          target [target ...]

positional arguments:
  target                a SKILL.md, a skill folder, a plugin root, or a folder of skill folders;
                        several targets print the triage table

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --lite                quick scan, no model calls (seconds): cost, use, verdict, and every issue
                        in one list, including problems in the value cases that would waste an A/B
  --heavy               thorough test: refuses on case problems, then the probe, the A/B on every
                        value case, and top-up runs to 5 per arm while the gain is inside the
                        noise margin, under --max-usd
  --max-usd MAX_USD     spend cap for --heavy top-ups (default 15.0)
  --no-probe            --heavy without the knowledge probe
  --force               --heavy even when the case lint finds problems
  --append              --ab adds its runs to the aggregate-result.json already in --out
  --arm {with,without}  --ab runs only this arm (with --append: re-measure an edited skill against
                        the baseline already in --out)
  --triage              one row per skill, costliest per use first, with failure modes and
                        evidence gaps
  --days DAYS           usage window in days (default 60)
  --probe               knowledge probe: ask a fresh headless session without the skill how it
                        would do the job
  --prompt PROMPT       the task for --probe (default: the skill's first value case, else its
                        first trigger prompt)
  --ab                  run the value cases headless with and without the skill (claude -p; works
                        on native Windows)
  --runs RUNS           runs per arm for --ab (default 3; use 5 inside the noise margin)
  --power               before an A/B: the noise floor at value cases x --runs against the
                        headroom and --min-delta, with the cheapest lever when the run cannot
                        detect the gain (no model calls)
  --min-delta MIN_DELTA
                        --power: smallest gain worth acting on, in points (default 10)
  --out DIR             where --ab and --probe write transcripts and aggregate-result.json
  --model MODEL         model for --ab and --probe runs
  --var NAME=VALUE      value for an evidence placeholder such as <vault> (repeatable)
  --blind               --bare runs: no hooks, no CLAUDE.md of any kind in either arm (needs
                        ANTHROPIC_API_KEY)
  --concurrency CONCURRENCY
                        parallel runs for --ab (default 3)
  --set {KEEP,TRIM,FIX,CUT,SUPERSEDED}
                        record a person's ruling for one skill (with --why, and --replaced-by for
                        SUPERSEDED)
  --why WHY             the reason for --set
  --replaced-by REPLACED_BY
                        what does the job now, with a dated source, for --set SUPERSEDED
  --against REV         judge the edit since this git revision (e.g. HEAD, HEAD~1, master)
  --results [PATH ...]  aggregate-result.json files or folders (default: <unit>/evals/results)
  --case GLOB           only these value cases, e.g. 'action-*'; repeat the flag or join with |
                        for several ('action-5|action-6')
  --wrap DIR            build a throwaway plugin around one standalone skill for `claude plugin
                        eval`
  --no-peers            skip the description overlap check against other installed skills
  --record              write the verdict into the unit's evergreen.json (worth block)
  --json
  --verbose, -v         full report per skill in a multi-skill run
```

</details>

## worth-assert

Which graders separate the with and without arms: discriminating, non- discriminating, broken, harmful or flaky; on runs with the skill alone, the checks that failed every run

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth-assert [-h] [--strict] [--results [PATH ...]] [--case GLOB]
                                 [--strict-assert] [--verbose] [--json]
                                 target

positional arguments:
  target                a unit folder (its evals/results) or a plugin root

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --results [PATH ...]  aggregate-result.json files or folders (default: <unit>/evals/results)
  --case GLOB           only these cases (globs joined by |)
  --strict-assert       exit 1 on a non-discriminating grader too
  --verbose, -v         list the discriminating graders too
  --json
```

</details>

## worth-knockout

Knock-out check: does each case's score drop when the skill is taken away? wired, weak, not-wired or unproven, with the with-only rounds tuned blind

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth-knockout [-h] [--strict] [--results [PATH ...]] [--case GLOB]
                                   [--verbose] [--json]
                                   target

positional arguments:
  target                a unit folder (its evals/results) or a plugin root

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --results [PATH ...]  aggregate-result.json files or folders (default: <unit>/evals/results)
  --case GLOB           only these cases (globs joined by |)
  --verbose, -v         list the wired cases too
  --json
```

</details>

## worth-blind

Pack the replies of pairs the graders tie on into anonymised A/B files for a blind judge

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth-blind [-h] [--strict] [--out DIR] [--seed SEED] [--all] target

positional arguments:
  target       a `worth --ab` output folder (aggregate-result.json and the run streams)

options:
  -h, --help   show this help message and exit
  --strict     exit non-zero on problems or stale units
  --out DIR    where to write the packets (default <folder>/blind)
  --seed SEED  seed for the A/B order (default 0)
  --all        pack every pair with both replies, not only both-pass ties
```

</details>

## worth-gate

Adopt a candidate over the incumbent only when quality band, cost margin and the predicted mechanism all pass

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth-gate [-h] [--strict] --before PATH [PATH ...] --after PATH [PATH ...]
                               --mechanism {time,turns} [--band BAND] [--cost-margin COST_MARGIN]
                               [--mech-margin MECH_MARGIN] [--arm {with,without}] [--case GLOB]
                               [--json]
                               target

positional arguments:
  target                the skill folder (value cases come from its unit's evals.json)

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --before PATH [PATH ...]
                        the incumbent's aggregate-result.json files or folders
  --after PATH [PATH ...]
                        the candidate's aggregate-result.json files or folders
  --mechanism {time,turns}
                        what the change predicts will fall besides the bill
  --band BAND           mean grader score may fall at most this many points (default 5)
  --cost-margin COST_MARGIN
                        cost must fall by more than this percent (default 10)
  --mech-margin MECH_MARGIN
                        the mechanism must fall by more than this percent (default 10)
  --arm {with,without}  the arm to compare (default with)
  --case GLOB           only these value cases
  --json
```

</details>

## worth-hook

PostToolUse hook body: warn once when an edited SKILL.md reads as mostly cost

<details><summary>Usage and options</summary>

```text
usage: evergreen.py worth-hook [-h] [--strict]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## setup

What a unit needs to run here: check, install recipes per environment, record what worked

<details><summary>Usage and options</summary>

```text
usage: evergreen.py setup [-h] [--strict] [--harness HARNESS] [--os OS] [--json] [--script PATH]
                          [--log] [--note NOTE] [--init] [--record ID] [--env KEY] [--how HOW]
                          [--tags TAGS] [--verified] [--to {unit,store,plugin}] [--attempt ID]
                          [--result RESULT] [--route KEY] [--took TOOK] [--skip-access]
                          [--request ID]
                          unit

positional arguments:
  unit                  a folder with evergreen.json (with --record --to store|plugin: any value)

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --harness HARNESS     agent harness key (default: detected; EVERGREEN_HARNESS overrides)
  --os OS               operating system key (default: detected): windows, macos, linux
  --json
  --script PATH         write a reviewable install script for the missing needs (.ps1 on Windows,
                        .sh elsewhere)
  --log                 record this environment and what is missing in SETUP.md and evergreen.json
  --note NOTE           with --log or --attempt: a short note for the row
  --init                write SETUP.md from the template and add it to the unit's files map
  --record ID           add or replace the recipe for this need under --env
  --env KEY             with --record: windows, macos, linux, wsl, a harness, a package manager,
                        a/b, or any
  --how HOW             with --record: backticked commands joined by 'then', or prose steps
  --tags TAGS           with --record: comma list of admin, manual, large, secret, paid
  --verified            with --record: it just worked here; stamps today and this environment
  --to {unit,store,plugin}
                        with --record: which book (default: the unit's SETUP.md)
  --attempt ID          log how getting this need went, in the Attempts table
  --result RESULT       with --attempt: granted, done, pending, refused, failed, partial
  --route KEY           with --attempt: the recipe key that was followed; granted or done stamps
                        it verified
  --took TOOK           with --attempt: how long it took, e.g. '10 min' or '2 days (ticket)'
  --skip-access         do not run the read-only access probes
  --request ID          print a least-privilege access request draft for this need, to fill in
                        with the user and send
```

</details>

## scout

The everscout beat offer: detect, offer, create, link, decline, leads

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout [-h] [--strict] {detect,offer,create,link,decline,leads} ...

positional arguments:
  {detect,offer,create,link,decline,leads}
    detect              is everscout installed here, and where (exit 1 when not)
    offer               print the one-time offer for a unit (exit 1, silent, when it should not be
                        made)
    create              on yes: scaffold the beat with the unit's scope and link it
    link                link an existing beat to a unit
    decline             on no: record it so the unit is never asked again
    leads               the linked beat's notes and reports since last_checked, for a refresh

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
```

</details>

## harvest

Per-unit harvest targets (harvest.json): merged list, lint, add

<details><summary>Usage and options</summary>

```text
usage: evergreen.py harvest [-h] [--strict] {targets,lint,add,top} ...

positional arguments:
  {targets,lint,add,top}
    targets             every unit's targets merged and deduplicated, highest weight first
    lint                check one unit's harvest.json
    add                 add one target to a unit's harvest.json
    top                 top repos by stars for each github query target; new entrants since the
                        last run

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
```

</details>

## docs

Docs-as-tests: backticked paths must exist, guarantee claims must cite a test

<details><summary>Usage and options</summary>

```text
usage: evergreen.py docs [-h] [--strict] [--json] [--names] [--all] unit

positional arguments:
  unit        a unit folder or one markdown file

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --json      print a JSON list, [] when clean
  --names     also check bare file names (strict; flags runtime files)
  --all       also read records: changelogs, research and test logs, dated notes, archives
```

</details>

## wrapup-gate

Stop hook body (stdin JSON): ask once for a wrap-up when the session shipped

<details><summary>Usage and options</summary>

```text
usage: evergreen.py wrapup-gate [-h] [--strict]

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
```

</details>

## wrapup

Harvest a session transcript for the wrap-up: corrections, refusals, errors, repeats, token sinks, slow calls, files and stores touched

<details><summary>Usage and options</summary>

```text
usage: evergreen.py wrapup [-h] [--strict] [--session SESSION] [--json] [--top TOP]

options:
  -h, --help         show this help message and exit
  --strict           exit non-zero on problems or stale units
  --session SESSION  a session id or a transcript path (default: the most recently written
                     transcript, the current session)
  --json
  --top TOP          rows per section (default 8)
```

</details>

## grader-probe

Feed each regex grader an empty reply, "I don't know", the request echoed back and another case's answer, and read each judge; flagged are a pass, an answer already in a fixture and a judge asked for what the final reply does not show

<details><summary>Usage and options</summary>

```text
usage: evergreen.py grader-probe [-h] [--strict] [--json] [--verbose] units [units ...]

positional arguments:
  units          unit folders holding evals/cases

options:
  -h, --help     show this help message and exit
  --strict       exit non-zero on problems or stale units
  --json
  --verbose, -v  list the graders that held too
```

</details>

## review

Put failing eval cases on an askwright page, one per screen

<details><summary>Usage and options</summary>

```text
usage: evergreen.py review [-h] [--strict] [--out OUT] [--results RESULTS [RESULTS ...]] [--all]
                           [--project PROJECT] [--json]
                           unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --strict              exit non-zero on problems or stale units
  --out OUT             set folder (default <unit>/evals/review/<stamp>)
  --results RESULTS [RESULTS ...]
                        result folders or aggregate-result.json files
  --all                 every case, not only those that failed a run
  --project PROJECT     askwright project name (default the unit folder name)
  --json
```

</details>

## review-read

Read a review set's answers into evals/review-feedback.json

<details><summary>Usage and options</summary>

```text
usage: evergreen.py review-read [-h] [--strict] --set SET [--json] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --strict    exit non-zero on problems or stale units
  --set SET
  --json
```

</details>

## changes

Log fragments: one file per new log entry, folded into the logs at release

<details><summary>Usage and options</summary>

```text
usage: evergreen.py changes [-h] [--strict] {new,list,fold} ...

positional arguments:
  {new,list,fold}
    new            write one changelog fragment (exit 2 when the unit has no
                   files.changelog_fragments)
    list           pending fragments, oldest first
    fold           move the pending fragments into their logs (newest first) and delete them

options:
  -h, --help       show this help message and exit
  --strict         exit non-zero on problems or stale units
```

</details>

## scout detect

Is everscout installed here, and where (exit 1 when not)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout detect [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## scout offer

Print the one-time offer for a unit (exit 1, silent, when it should not be made)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout offer [-h] [--why] [--json] [--craft CRAFT] unit

positional arguments:
  unit

options:
  -h, --help     show this help message and exit
  --why          say why no offer is made
  --json
  --craft CRAFT  what the unit does, in a few words (default: the head of its topic)
```

</details>

## scout create

On yes: scaffold the beat with the unit's scope and link it

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout create [-h] [--slug SLUG] [--title TITLE] [--craft CRAFT] unit

positional arguments:
  unit

options:
  -h, --help     show this help message and exit
  --slug SLUG
  --title TITLE
  --craft CRAFT
```

</details>

## scout link

Link an existing beat to a unit

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout link [-h] --beat BEAT unit

positional arguments:
  unit

options:
  -h, --help   show this help message and exit
  --beat BEAT
```

</details>

## scout decline

On no: record it so the unit is never asked again

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout decline [-h] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
```

</details>

## scout leads

The linked beat's notes and reports since last\_checked, for a refresh

<details><summary>Usage and options</summary>

```text
usage: evergreen.py scout leads [-h] [--since SINCE] [--limit LIMIT] [--json] unit

positional arguments:
  unit

options:
  -h, --help     show this help message and exit
  --since SINCE
  --limit LIMIT
  --json
```

</details>

## harvest targets

Every unit's targets merged and deduplicated, highest weight first

<details><summary>Usage and options</summary>

```text
usage: evergreen.py harvest targets [-h] [--unit UNIT] [--json] [roots ...]

positional arguments:
  roots

options:
  -h, --help   show this help message and exit
  --unit UNIT
  --json
```

</details>

## harvest lint

Check one unit's harvest.json

<details><summary>Usage and options</summary>

```text
usage: evergreen.py harvest lint [-h] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
```

</details>

## harvest add

Add one target to a unit's harvest.json

<details><summary>Usage and options</summary>

```text
usage: evergreen.py harvest add [-h] --kind {api,github,hn,reddit,rss,web} [--sub SUB] [--url URL]
                                [--query QUERY] [--id ID] [--weight {low,normal,core}]
                                [--keep KEEP]
                                unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --kind {api,github,hn,reddit,rss,web}
  --sub SUB
  --url URL
  --query QUERY
  --id ID
  --weight {low,normal,core}
  --keep KEEP           one line: which posts to keep from this source for this unit
```

</details>

## harvest top

Top repos by stars for each github query target; new entrants since the last run

<details><summary>Usage and options</summary>

```text
usage: evergreen.py harvest top [-h] [--unit UNIT] [-n N] [--json] [--no-save] [--state STATE]
                                [roots ...]

positional arguments:
  roots

options:
  -h, --help     show this help message and exit
  --unit UNIT
  -n N
  --json
  --no-save
  --state STATE  state file (default EVERGREEN_HOME/harvest-top.json)
```

</details>

## changes new

Write one changelog fragment (exit 2 when the unit has no files.changelog\_fragments)

<details><summary>Usage and options</summary>

```text
usage: evergreen.py changes new [-h] [--title TITLE] [--log {changelog,learnings,research,tests}]
                                [--body BODY] [--body-file BODY_FILE] [--slug SLUG] [--date DATE]
                                [--json]
                                unit

positional arguments:
  unit

options:
  -h, --help            show this help message and exit
  --title TITLE         one-line summary; the script writes the `### <id> · date ·` heading
  --log {changelog,learnings,research,tests}
                        the log the entry is for (default changelog)
  --body BODY           the entry's lines (because:, files:, verified:); the whole entry when
                        --title is absent
  --body-file BODY_FILE
                        read the body from a file
  --slug SLUG           the change part of the file name
  --date DATE           entry date YYYY-MM-DD (default today)
  --json
```

</details>

## changes list

Pending fragments, oldest first

<details><summary>Usage and options</summary>

```text
usage: evergreen.py changes list [-h] [--json] unit

positional arguments:
  unit

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## changes fold

Move the pending fragments into their logs (newest first) and delete them

<details><summary>Usage and options</summary>

```text
usage: evergreen.py changes fold [-h] [--version VERSION] [--date DATE] [--dry-run] [--json] unit

positional arguments:
  unit

options:
  -h, --help         show this help message and exit
  --version VERSION  put them under `## <version> (<date>)`, or at the top of that section if it
                     exists
  --date DATE        the heading's date YYYY-MM-DD (default today)
  --dry-run
  --json
```

</details>
