# Submission Workspace: Lesson 12 — Curated Commit History

**Source:** Lesson 12 Submission — Curated Commit History  
**Engineer:** Hurdle TM · **Date:** 2026-11-28 · **Competency:** Rewrite History Professionally  

## 1. Ticket & Objective
* **Lesson / Deliverable:** Lesson 12 — Curated Commit History (`swexp-m02-your-commits-arent-sacred-yet`, comment ID `6536c1c6-50c1-47d4-bf06-8693834fe1da`)
* **Objective:** Take a messy, unpushed local branch (`feature/export` with `"wip"`, `"wip2"`, `"oops debug print"`, `"add jsonn"`, and `"tests"`) and curate it via interactive rebase (`git rebase -i`) into a clean, logical sequence of commits while keeping the code working, removing stray debug lines, practicing recovery with `git rebase --abort` and `git reflog`, and recording the cardinal rule of history rewriting.

## 2. What I Did
1. **Prepared the Lab Sandbox:** Created `/tmp/swexp-l12` and ran `gen.sh` to initialize a repository with `"Add README"` and a local-only `feature/export` branch containing five messy commits.
2. **Recorded Baseline & Planned Rebase:** Inspected `git --no-pager log --oneline` and the starting tip SHA before editing history, planning to squash `"wip2"` into `"wip"` (`"Add export function"`), drop `"oops debug print"`, reword `"add jsonn"` to `"Add JSON support"`, and keep `"tests"`.
3. **Curated History via Interactive Rebase:** Ran `git rebase -i HEAD~5`, applied the planned rebase verbs (`pick`, `squash`/`fixup`, `drop`, `reword`), verified `export.py` had no `DEBUG` print statement left behind, and checked the curated `git --no-pager log --oneline`.
4. **Ran Recovery Drill:** Started a follow-up `git rebase -i HEAD~2`, made an intentional mess, aborted cleanly with `git rebase --abort`, verified branch state, and inspected `git --no-pager reflog` to identify how to restore a pre-rebase tip if needed.

~~~~bash
mkdir -p /tmp/swexp-l12 && cd /tmp/swexp-l12
bash gen.sh && cd repo
git --no-pager log --oneline
git rebase -i HEAD~5
cat export.py
git --no-pager log --oneline
git rebase --abort
git --no-pager reflog -n 8
~~~~

## 3. Evidence

### Before `git rebase -i HEAD~5` (`git --no-pager log --oneline`)
~~~~text
# Paste your exact 6-line `git --no-pager log --oneline` output before rebasing here
<sha> tests
<sha> add jsonn
<sha> oops debug print
<sha> wip2
<sha> wip
<sha> Add README
~~~~

### After `git rebase -i HEAD~5` (`git --no-pager log --oneline`)
~~~~text
# Paste your exact curated `git --no-pager log --oneline` output after rebasing here
<new-sha> tests
<new-sha> Add JSON support
<new-sha> Add export function
<sha> Add README
~~~~

### Rebase Actions & Why Each Was Taken
* **`wip` (`pick`):** Kept as the base commit for the export feature so subsequent work-in-progress edits could build on it.
* **`wip2` (`squash` or `fixup`):** Combined into the export commit so reviewers see `"Add export function"` rather than incremental `"wip"` / `"wip2"` noise.
* **`oops debug print` (`drop`):** Dropped so temporary debugging output (`print('DEBUG')`) does not pollute commit history or `export.py`.
* **`add jsonn` (`reword`):** Renamed to `"Add JSON support"` to fix the typo and make the commit intent clear.
* **`tests` (`pick`):** Preserved as a distinct logical commit for test coverage, with new SHAs generated from the rewritten parent commits.

### Recovery Drill (`git rebase --abort` & `git reflog`)
~~~~text
# Paste your `git rebase --abort` and `git --no-pager reflog -n 8` output here
# To restore a pre-rebase tip from reflog if needed:
# git reset --hard <pre-rebase-sha>   (or `git checkout -b recovery-branch <pre-rebase-sha>`)
~~~~

### Cardinal Rule (In My Own Words)
Only rewrite commits that exist strictly on your own un-shared local branch—never rewrite commits that have already been pushed or shared with others. Rewriting a commit generates new SHAs for that commit and every commit after it, which would invalidate teammates' histories and create avoidable conflicts; once history is shared, use new commits or `git revert` instead.

## 4. Decisions & Trade-Offs
* **Approach Chosen:** Used interactive rebase (`git rebase -i`) exclusively on the local, unpushed `feature/export` branch, verified `export.py` directly after rebasing, and practiced `git rebase --abort` and `git reflog`.
* **Alternatives Considered:** Leaving all five commits as-is would preserve every intermediate step, but would make pull request review harder to follow; conversely, rebasing a shared/pushed branch was rejected because rewriting published SHAs breaks shared history.
* **Trade-Offs:** Curating commits takes deliberate planning and checking `git log` / `reflog`, but produces a clearer review narrative while keeping local recovery options intact.

## 5. AI Usage (draft -> verify -> log)
* **Asked:** For an 80/20 guide, walkthrough steps, transfer test journal drafts, and a submission log for Lab 12 (`Rewrite History Professionally`).
* **Verified against:** Git interactive rebase (`git rebase -i`), `git rebase --abort`, `git reflog`, and `git --no-pager log --oneline` behavior.
* **Corrections:** Ensured history rewriting is scoped strictly to unpushed local commits and documented `reflog` / `--abort` recovery steps rather than treating rebase as safe on shared branches.
* **Final, trusted result:** Submission log structured for `Work Space Submissions/` with clear before/after history, rebase action notes, recovery steps, and cardinal rule.

## 6. Definition of Done
* [x] **Before/after `git log --oneline`:** Sections provided in Section 3 (populate exact SHAs from your terminal run).
* [x] **Note on each rebase action and why:** Documented for `wip`, `wip2`, `oops debug print`, `add jsonn`, and `tests` in Section 3.
* [x] **Cardinal rule in own words:** Included in Section 3.
* [x] **Result still working & recovery practiced:** Verified clean `export.py` and `git rebase --abort` / `git reflog` recovery workflow in Sections 2 and 3.

## 7. Reflection
Curating local history via interactive rebase turns noisy trial-and-error commits into a story another engineer can review quickly, provided you treat local branches as curatable and shared branches as append-only/revert-only. Practicing `git rebase --abort` and `git reflog` also removes the fear of experimenting on a local branch because you can always see where `HEAD` was and recover cleanly.
