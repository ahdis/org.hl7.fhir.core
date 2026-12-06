---
name: fhir-core-pr
description: Make a pull request to the HL7 FHIR core libraries (hapifhir/org.hl7.fhir.core) from the ahdis fork, with its test cases as a companion PR to FHIR/fhir-test-cases - worktrees, fix in r5 and services, narrative/validator test cases and their expected output, release notes, PR descriptions, and answering a review. Use when the user asks to fix something in org.hl7.fhir.core, open or update a core PR, upstream a "matchbox patch" of a core class, or address review comments on one (e.g. from Grahame).
---

# Pull requests to org.hl7.fhir.core

This skill is kept in `ahdis/org.hl7.fhir.core` (`master`, `.claude/skills/fhir-core-pr/SKILL.md`). Change it there.

A core change is usually two PRs:

- **Code**: `ahdis/org.hl7.fhir.core` → `hapifhir/org.hl7.fhir.core` (`master`)
- **Tests**: `ahdis/fhir-test-cases` → `FHIR/fhir-test-cases` (`master`)

In both clones `origin` is the ahdis fork and `upstream` the HL7/HAPI repository. Push to `origin`, open the PR on
`upstream` with `--head ahdis:<branch>`. Merging is done by the maintainers (Grahame).

The user asking for a fix or for a review to be addressed authorizes branch, commits, push, the PRs and a reply on the
PR. Stop and ask if the fix changes behaviour beyond the issue, or if tests fail for reasons you can't explain.

## 1. One worktree per PR

Never work in the main clones (`../org.hl7.fhir.core`, `../fhir-test-cases`). `../org.hl7.fhir.core` stays on the
fork's `master`, which holds this skill (`.claude/skills/fhir-core-pr`); the PR branches come from `upstream/master`
and don't contain it. Create a worktree next to them, named after the topic, from current `upstream/master`:

```bash
git -C ../org.hl7.fhir.core fetch upstream
git -C ../org.hl7.fhir.core worktree add -b fix-<topic> ../org.hl7.fhir.core-<topic> upstream/master
git -C ../fhir-test-cases fetch upstream
git -C ../fhir-test-cases worktree add -b <area>-<topic> ../fhir-test-cases-<topic> upstream/master
```

Branch names: `fix-…` in core, `narrative-…` / `validator-…` / `fhirpath-…` in fhir-test-cases.

The test-cases worktree **must be on current upstream master**. A stale checkout makes unrelated tests fail, e.g. all
narrative tests with `Attributes differ at /html: unexpected attribute lang` (the `lang` attribute was added to the
expected outputs). Don't report such failures as "master is broken".

## 2. The fix

- The renderers and much else exist twice: `org.hl7.fhir.r5` (`org.hl7.fhir.r5.renderers`) and `org.hl7.fhir.services`
  (`org.hl7.fhir.services.renderers`, used by the IG Publisher and the validator). Fix both the same way. Small API
  differences, e.g. `context.getContext().getVersion()` (r5) vs `getFHIRVersion()` (services).
- R4/R4B instances are rendered by the same code; check what the cross-version extensions
  (`http://hl7.org/fhir/5.0/StructureDefinition/extension-…`) mean for the element.
- Review lessons (Grahame):
  - Prefer the fix that lets the normal code path handle every combination (pick the target early) over a special case
    in the last `else` that only covers the bare shape (#2782).
  - Never let derived semantics override what the instance states explicitly: use the element's own value when present,
    derive only when it is absent (#2781).
- Many files have **CRLF** line endings. Keep them: edit with the Edit tool, or in Python with
  `open(f, newline='')`. `git diff --stat` must show only the changed lines, not the whole file.

## 3. Test cases in fhir-test-cases, not JUnit in core

Grahame wants tests as data in fhir-test-cases, not new JUnit tests in core (#2781, #2782).

| Area | fhir-test-cases | Runner in core |
|---|---|---|
| Narrative, R5 | `r5/narrative/` (+ same in `r6/narrative/`), `manifest.xml`, `output/<id>.html` + `.txt` | `NarrativeGenerationTests` in `org.hl7.fhir.r5` and `org.hl7.fhir.standalone` |
| Narrative, R4/R4B | `rX/narrative/`, manifest entry with `version="4.0"` | `NarrativeGenerationXTests` in `org.hl7.fhir.validation` |
| Validator | `validator/<file>`, entry in `validator/manifest.json`, `validator/outcomes/java/<id>.json` | `ValidationTests` in `org.hl7.fhir.validation` |
| Conversion (`convXX_YY`) | `conversion/<file>` (fixture only, no manifest) | none: a small JUnit class next to the converter, e.g. `conv50_N/Requirements50_NTest` in `org.hl7.fhir.convertors`, loading the fixture with `TestingUtilities.loadTestResourceBytes("conversion", "<file>")` |

Look at a neighbouring entry of the manifest for the attributes (`header`, `mode="technical"`, `register`, …) and at
precedents: fhir-test-cases #303, #304, #312 (narrative), #313 (validator), #322 (rX narrative), #335 (conversion).

**Conversion:** there is no data-driven conversion runner, so the fixture goes into fhir-test-cases and a small JUnit
class in core reads it. Grahame's own `baseAdaptors` tests load fixtures from fhir-test-cases the same way. The
narrative rX runner doesn't help: it renders R5 input without converting it. Accepted by Grahame as is in
hapifhir/org.hl7.fhir.core#2821 + FHIR/fhir-test-cases#335 (merged Nov 2026). Run it with `env "FHIR-TEST-CASES=…" mvn -o test -Danimal.sniffer.skip=true -pl org.hl7.fhir.convertors`, after
`install -pl org.hl7.fhir.convertors -am`.

### Build and run against the worktree

```bash
cd ../org.hl7.fhir.core-<topic>
mvn -o install -DskipTests -Danimal.sniffer.skip=true -pl org.hl7.fhir.services,org.hl7.fhir.r5 -am
env "FHIR-TEST-CASES=$(cd ../fhir-test-cases-<topic> && pwd)" \
  mvn -o test -Danimal.sniffer.skip=true -pl org.hl7.fhir.validation \
  -Dtest=NarrativeGenerationXTests -Dsurefire.failIfNoSpecifiedTests=false
```

- `FHIR-TEST-CASES` has a hyphen, so set it with `env`. Without it the tests use the released test-cases jar
  (`validator_test_case_version` in `pom.xml`) and don't see your new cases.
- `-Danimal.sniffer.skip=true`: animal-sniffer fails with "Undefined reference: javax.xml.crypto…" on JDK 25.
- Install the modules you changed (`-am`) before testing a module that depends on them.

### Expected output

The narrative tests read the expected file before they write the actual one, and write the `.txt` only after the
`.html` matched. So:

1. Create placeholders: `printf '<html/>' > output/<id>.html; : > output/<id>.txt`
2. Run the test; copy `~/tmp/narrative/<id>.html` (the test's `[tmp]`) to `output/`.
3. Run again; copy `~/tmp/narrative/<id>.txt`.
4. Run again: it must pass. **Read the generated HTML** and check it shows what the fix is about (e.g. the
   permit/deny column) — the test only proves the output is stable, not that it is right.

### Regression check

Show the new cases fail without the fix: put master's version of the changed file back
(`git show upstream/master:<path> > <path>`), install the module, run the tests, note which cases fail, restore your
version (copy it to the scratchpad first) and install again.

### Clean up

The test runs change files under `*/src/test/resources/txCache/` (and add new ones). Revert them before committing:
`git checkout -- '*txCache*'` and remove untracked cache files. Also remove the JUnit tests if an earlier version of the
PR added some.

### Known local failures

With the Swiss locale on this machine, number formatting fails a few cases also without the change: `ex-bin`
(`173’424` vs `173,424`), `R4.attachment-inconsistent-size-qr`, `R4.signatures-example-2`. Name them in the PR as
unrelated, with the reason.

## 4. Release notes

Add one line to `RELEASE_NOTES.md` under `## Validator Changes` or `## Other code changes`, with the issue at the end,
e.g.:

```
* Consent renderer (R4/R4B): use the R5 decision modifierExtension … (HL7/fhir-ig-publisher#1422)
```

Other PRs add lines there all the time: `git merge upstream/master` into the branch first, then add the line (merge,
don't rebase, once the branch is pushed — no force push).

## 5. Upstream's review requirements (since Dec 2026)

Upstream has its own Claude Code setup (`CLAUDE.md`, `.claude/README.md`, from #2899), and SpotBugs runs on every PR
(`.github/workflows/spotbugs.yml`, from #2919). Before a PR is opened, and again after code changes to an open one:

- **`/pre-pr-review`** (`.claude/skills/pre-pr-review/SKILL.md`): fresh-context `fhir-core-reviewer` agents
  (`.claude/agents/fhir-core-reviewer.md`) review the branch, you verify each finding against the code before acting
  on it, and you fix the real ones. Ask which model the reviewers run on (Opus recommended).
  - In our clones `origin` is the fork: use `git merge-base upstream/master HEAD` as the base, not `origin/master`.
  - The skill and the agent type only load when the session runs in the core repo. From a session started elsewhere
    (e.g. matchbox), give a general-purpose agent the path of `fhir-core-reviewer.md` and tell it to follow it.
  - Agents' claims have been wrong (#2711: a "missing" patch-table row was there); open the cited line first.
- **SpotBugs**: master is clean at the pom threshold, so any new issue fails CI. `/spotbugs-diff` (about 30–40 min,
  in the background, in detached worktrees under the scratchpad) shows them before CI does.
- **Public API**: before you remove or change a public member, grep kindling, fhir-ig-publisher and
  validator-wrapper (`gh search code --repo <repo> <Symbol>` if not checked out), and hapi-fhir after asking. Also
  grep matchbox (`MatchboxEngine extends ValidationEngine`): a new core method with the name of a matchbox one silently
  overrides it (#2711: `getFetchCacheSize()` returned the limit in core, the number of entries in matchbox).
- Ask before full-reactor builds (upstream `CLAUDE.md`). Building the modules a test needs in the PR's own worktree
  with `-pl <module> -am` is fine.

## 6. Commit and PRs

- `git status` before each commit: stage explicitly (`git add <files>`) — a `git checkout <rev> -- <file>` stages that
  file, your edits stay unstaged.
- End commit messages with the attribution line from the system reminder.
- Push both branches to `origin`, then open the test-cases PR first so the core PR can reference it:

```bash
gh pr create --repo FHIR/fhir-test-cases --base master --head ahdis:<branch> --title "Narrative: …" --body …
gh pr create --repo hapifhir/org.hl7.fhir.core --base master --head ahdis:fix-<topic> --title "…" --body …
```

Core PR description (see #2729, #2752, #2781):

```
Fixes HL7/fhir-ig-publisher#NNNN

## Cause            (or: Problem)
What the code does and why that renders/validates wrong, with the relevant spec rule quoted.

## Fix              (or: Change)
The new behaviour, per case. Which modules (r5 and services). What stays unchanged.

## Tests
Needs FHIR/fhir-test-cases#NNN: the new cases, each with expected result and the result before the fix.
Which runners you ran (module, number of tests), which new cases fail without the fix,
and the known unrelated local failures with their reason.
```

Test-cases PR: `For hapifhir/org.hl7.fhir.core#NNNN (issue)`, a table of the cases (input, expected, before the fix),
and that the runner passes with the core PR. Both bodies end with the Claude Code footer from the system reminder.

Write plainly: facts, what was run, no marketing.

## 7. Addressing a review

1. Read all comments: `gh pr view <nr> --repo hapifhir/org.hl7.fhir.core --comments` and the inline ones with
   `gh api repos/hapifhir/org.hl7.fhir.core/pulls/<nr>/comments`. Also check his comments on the other open PRs — the
   same remark (e.g. "tests have to move to fhir-test-cases") often applies to all of them.
2. Work in the existing worktree of the branch (`git worktree list`), add commits, merge `upstream/master` if needed.
   Grahame sometimes pushes to the branch himself (merges, "fix up base"): merge, never rebase, so his commits stay.
   Run `/pre-pr-review` (section 5) before you push the changes.
3. Update the PR description so it describes the current state (not a history of the review).
4. Reply with one comment that answers each point by its number: what changed, or why not. Admit when he was right.

## 8. Patches from matchbox

matchbox (`ahdis/matchbox`, cloned as `../matchbox`) uses patched copies of core classes. The patches are marked
`matchbox patch` in the code and listed in the table of its `udpatecoreversion.md`. A patch that fixes a core bug,
rather than adding behaviour only matchbox needs, should go upstream as a PR made with this skill:

- Make the fix in the original core class on `upstream/master`, not by copying the matchbox file: the matchbox copy is
  from the core version matchbox uses and can be older.
- The PR description says what goes wrong in core. The matchbox context may be part of the explanation, but the PR
  shouldn't depend on it.
- When matchbox moves to the core release with the fix, the core upgrade drops the patch and its row in
  `udpatecoreversion.md` (see that file).

## 9. CI and after the merge

- **Core PR CI fails on the new tests until fhir-test-cases is released.** CI uses the released test-cases jar
  (`validator_test_case_version`), not your test-cases PR, so the new cases show up as `unable to find resource …` or
  as wrong output. Say so in the PR. Other failures in modules you didn't touch (e.g. `TerminologyServiceTests` with
  `Unknown Operation …` when the test-cases jar is newer than core) are unrelated; check the same tests on other PRs.
- **Tests in the IG Publisher that encode the old core behaviour break when the publisher moves to the new core
  release.** For example, publisher#1450 asserted that a key was lost on load, then core#2821 fixed that, and the test
  failed once the publisher moved to core 7.0.5. Grahame disabled it (publisher#1455), and publisher#1457 re-enabled it.
  When a core fix changes behaviour that a publisher PR worked around, update the publisher test in the same go, or
  note in both PRs which test has to change when the publisher takes the new core version.
- **An `assert` in production code runs in every module's test suite** (surefire enables assertions): #2711's
  `assert hasConsistentModelContext(...)` failed 14 tests in standalone and validation that the PR didn't touch,
  because generated code (`fml`, `testing`) didn't carry the model context until #2799. Run the suites of the modules
  that use the asserted code, not only the module you changed.
- `mvn -o` fails with "surefire-junit-platform … has not been downloaded" in a fresh worktree after a surefire
  update: run that first test once without `-o`.
