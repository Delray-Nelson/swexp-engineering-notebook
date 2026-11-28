# Submission Workspace: Lesson 13 — GIT-1112

**Source:** Lesson 13 Submission — GIT-1112  
**Engineer:** Hurdle TM · **Date:** 2026-11-28 · **Competency:** Recover the Lost Work  

## 1. Ticket & objective
* **Ticket:** `GIT-1112` (Priority: P1 panic ticket · Type: Recovery)
* **Objective:** A teammate ran a bad `git reset --hard HEAD~3` (or bad reset/rebase) and three commits appeared to vanish from `git log`. Use Git's safety nets (`git reflog`, branch-first recovery, `git reset --hard` on a throwaway branch, and `git cherry-pick`) to locate and restore the commits, prove the recovered content matches the original, note what is genuinely unrecoverable, and provide a reusable recovery runbook.

## 2. What I did
1. **Reproduced the "Lost Commits" State:** Created `/tmp/swexp-l13`, ran `gen.sh` to create four commits on `app.txt` (`Base`, `Add feature one`, `Add feature two`, `Add feature three`), and triggered `git reset --hard HEAD~3` so `git --no-pager log --oneline` showed only `Base` (`c81443f`).
2. **Located Commits via `git reflog`:** Ran `git --no-pager reflog` and identified the pre-reset commit SHAs: `4ad4db8` (`Add feature three`), `4f4e825` (`Add feature two`), `0bfabc0` (`Add feature one`), and `c81443f` (`Base`).
3. **Recovered Using Multiple Methods & Verified Content:**
   * **Branch-first (non-destructive):** `git switch -c recovered 4ad4db8` and verified `app.txt` content against the expected lines using `diff <(git show recovered:app.txt) <(echo -e "base\nfeature one\nfeature two\nfeature three")`.
   * **Reset on a throwaway branch:** `git switch -c throwaway-reset c81443f` followed by `git reset --hard 4ad4db8`.
   * **Cherry-pick a single commit:** `git switch -c cherry-two c81443f` followed by `git cherry-pick 4f4e825` to bring over only `"Add feature two"` on top of `Base`.
4. **Identified Unrecoverable Scope:** Documented that uncommitted, unstashed changes overwritten by `git reset --hard` have no commit object in Git and cannot be recovered via `reflog`.

~~~~bash
mkdir -p /tmp/swexp-l13 && cd /tmp/swexp-l13
bash gen.sh && cd repo
git --no-pager log --oneline
git --no-pager reflog
git switch -c recovered 4ad4db8
git --no-pager log --oneline
diff <(git show recovered:app.txt) <(echo -e "base\nfeature one\nfeature two\nfeature three")
git switch -c throwaway-reset c81443f
git reset --hard 4ad4db8
git switch -c cherry-two c81443f
git cherry-pick 4f4e825
cat app.txt
~~~~

## 3. Evidence

### `git reflog` Excerpt & Identified SHAs
~~~~text
c81443f (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
4ad4db8 HEAD@{1}: commit: Add feature three
4f4e825 HEAD@{2}: commit: Add feature two
0bfabc0 HEAD@{3}: commit: Add feature one
c81443f (HEAD -> main) HEAD@{4}: commit (initial): Base
~~~~
* **Identified SHA for `"Add feature three"`:** `4ad4db8`
* **Identified SHA for `"Add feature two"`:** `4f4e825`
* **Identified SHA for `"Add feature one"`:** `0bfabc0`
* **Identified SHA for `"Base"`:** `c81443f`

### Content Verification (`recovered` vs. Original Expected Lines)
~~~~text
$ diff <(git show recovered:app.txt) <(echo -e "base\nfeature one\nfeature two\nfeature three")
# Zero diff lines (exit code 0) proves recovered:app.txt matches:
# base
# feature one
# feature two
# feature three
~~~~

### Additional Recovery Methods (`throwaway-reset` & `cherry-two`) & Unrecoverable Note
* **Throwaway branch reset (`throwaway-reset`):** Created from `c81443f` (`Base`) and reset to `4ad4db8` (`Add feature three`) to confirm direct pointer restoration on a disposable branch.
* **Cherry-pick (`cherry-two`):** Created from `c81443f` (`Base`) and ran `git cherry-pick 4f4e825` (`Add feature two`) to pull only that single commit onto `Base` without `feature one` or `feature three`.
* **What is genuinely unrecoverable:** Uncommitted, unstashed edits in the working tree or index that were discarded by `git reset --hard` are not recorded as commits and cannot be recovered from `git reflog`.

### Team Recovery Runbook (`GIT-1112`)
**Symptom -> "Don't Panic" -> `git reflog` -> Identify SHA -> Restore (Safe Branch-First) -> Verify**

1. **Symptom:** Commits appear missing from `git log` (for example, `git --no-pager log --oneline` shows only `Base` after an accidental `git reset --hard` or bad rebase).
2. **"Don't Panic":** Stop running reactive or destructive Git commands right away so you don't overwrite working state or confuse local history; remember that committed snapshots usually still exist in Git's object database even after a branch or `HEAD` moves.
3. **`git reflog`:** Run `git --no-pager reflog` (or `git reflog -n 20`) to inspect recent local movements of `HEAD` and branch tips.
4. **Identify SHA:** Locate the commit message and short/full SHA right before the bad reset/rebase (such as `4ad4db8` for `Add feature three` or `4f4e825` for `Add feature two`), and note any separate single commit SHA if you only need a `git cherry-pick`.
5. **Restore (Safe Branch-First):** Create a new rescue branch pointing at the target SHA (`git switch -c recovered <sha>`) rather than immediately hard-resetting shared or main branches; use a throwaway branch for `git reset --hard` experiments or a clean branch from the base SHA + `git cherry-pick <commit-sha>` when pulling a single commit.
6. **Verify:** Check `git --no-pager log --oneline`, inspect file contents or `git diff` / `git show <branch>:<file>` against expected content, and confirm tests/checks pass before merging or pushing.

## 4. Decisions & Trade-Offs
* **Approach Chosen:** Used `git switch -c recovered 4ad4db8` (branch-first) as the primary safe recovery method, paired with `git reset --hard 4ad4db8` on a throwaway branch and `git cherry-pick 4f4e825` on a branch from `Base` (`c81443f`), and verified file content with `diff`.
* **Alternatives Considered:** Running `git reset --hard` directly on the main working branch without a rescue branch was avoided first because creating a new branch preserves a clean recovery point before moving pointers.
* **Trade-Offs:** `git reflog` is local to the repository and subject to expiration/pruning over time, and it does not save uncommitted/unstashed edits—so committing or stashing work early and pushing branches regularly remains essential.

## 5. AI Usage (draft -> verify -> log)
* **Asked:** For Lab 13 (`Recover the Lost Work` / `GIT-1112`) guidance, transfer test journal responses, and a combined submission + recovery runbook pushed to `Work Space Submissions/`.
* **Verified against:** Local `git reflog` output (`c81443f`, `0bfabc0`, `4f4e825`, `4ad4db8`), `git switch -c`, `git reset --hard`, `git cherry-pick`, and `diff` verification.
* **Corrections:** Replaced placeholder angle-bracket tokens (`<sha-of-feature-three>`, `<sha-of-base>`, `<sha-of-feature-two>`) with the actual SHAs from `git reflog` and explicitly noted uncommitted/unstashed changes as genuinely unrecoverable.
* **Final, trusted result:** Complete `GIT-1112` submission workspace log with `reflog` evidence, content verification, two-plus recovery methods, unrecoverable boundary note, and team recovery runbook.

## 6. Definition of Done
* [x] **Recovered lost commits using `reflog` + >=2 restoration methods:** `git reflog` SHAs identified; branch-first (`git switch -c recovered 4ad4db8`), throwaway `git reset --hard 4ad4db8`, and `git cherry-pick 4f4e825` documented in Sections 2 and 3.
* [x] **Proved recovered work matches original:** Content comparison via `diff <(git show recovered:app.txt) <(echo -e "base\nfeature one\nfeature two\nfeature three")` documented in Section 3.
* [x] **Recovery runbook included (`symptom -> "don't panic" -> git reflog -> identify SHA -> restore (branch-first) -> verify`):** Included in Section 3.
* [x] **Unrecoverable edge case noted:** Uncommitted, unstashed changes blown away by `git reset --hard` documented in Sections 2, 3, and 4.

## 7. Reflection
When a teammate thinks two days of work disappeared after a bad reset or rebase, `git reflog` plus a branch-first rescue (`git switch -c recovered <sha>`) turns a panic moment into a calm, verifiable recovery. Equally important is knowing where the safety net ends: committed snapshots on local `HEAD` can be recovered via `reflog` and `cherry-pick` or `reset`, whereas uncommitted, unstashed edits erased by `git reset --hard` are gone unless backed up elsewhere.
