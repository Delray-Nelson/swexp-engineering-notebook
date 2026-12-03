# FORGE-9000 Capstone Submission — JBF Dating

**Engineer:** Hurdle TM · **Date:** 2026-12-03 · **Repo:** https://github.com/Delray-Nelson/jbf-dating

---

## 0. Overview
**JBF Dating** ("Just Be Funny") is a banter-first dating service designed to replace generic openers and photo-only swiping with structured humor/lore evaluation and fail-closed privacy guardrails. Over Sprint 1, we stood up the repository with SSH authentication, planned and prioritized 5 scoped issues under `Sprint 1`, delivered fail-closed payload redaction and data models across short-lived feature branches, practiced merge conflict and sync recovery, configured `CODEOWNERS` and GitHub Actions CI, executed adversity drills, and shipped annotated SemVer releases (`jbf-v0.1.0` and hotfix `jbf-v0.1.1`).

---

## 1. Phase Evidence

### Phase 1 — Set up
- **Repo structure:** Standard Python package layout (`src/jbf_dating/redactor.py`, `src/jbf_dating/models.py`, `tests/test_redactor.py`, `CHANGELOG.md`, `.github/CODEOWNERS`, `.github/workflows/ci.yml`).
- **Secure auth method:** SSH key authentication (`git@github.com:Delray-Nelson/jbf-dating.git`) so pushes and tags authenticate without embedding personal access tokens in remotes or shell history.
- **Push proof:** Initial commit `efaff14` (`chore(repo): initialize JBF Dating repository structure`) pushed to `origin/main`.

### Phase 2 — Plan
- **Issues (≥5, with acceptance criteria):**
  1. **#1:** Enforce data-tier redaction and synthetic fixture default for LLM prompts (`type:security`, `priority:high`)
  2. **#2:** Configure repository secret scan and blameless first-hour rotation runbook (`type:security`, `priority:high`)
  3. **#3:** Implement two-tier banter/lore evaluator with cache-safe prompt prefix (`type:feature`, `priority:high`)
  4. **#4:** Maintain `cost_model.py` with failure-adjusted cost, break-even volume, and 20-turn cache math (`type:tooling`, `priority:medium`)
  5. **#5:** Define banter thread, profile preference, and match state data models (`type:feature`, `priority:medium`)
- **Milestone / Board:** `Sprint 1` milestone and project board tracking `Todo` -> `In progress` -> `In review` -> `Done`.
- **Prioritization reasoning:** Security and fail-closed PII redaction (#1, #2) were prioritized first so no downstream evaluator or model code could ever send raw user PII or credentials to external surfaces.

### Phase 3 — Build & collaborate
- **Feature branches + clean commits:** `feat/jbf-redaction` (`2e28860`: `feat(redactor): add fail-closed payload redaction and tests`) and `feat/jbf-banter-models` (`feat(models): add banter thread model and README notes`).
- **Conflict resolved (how, both intents preserved):** Resolved a `README.md` merge conflict (`1126f9b`: `merge: resolve README conflict preserving redaction and banter models`) by keeping both the fail-closed redaction guardrail description (`src/jbf_dating/redactor.py`) and the structured banter thread/match state models (`src/jbf_dating/models.py`).
- **PRs + descriptions + auto-close:** PR #1 (`https://github.com/Delray-Nelson/jbf-dating/pull/1`, merged at `1013b0c`) included `Closes #1` in the PR description to automatically close Issue #1 upon merge.
- **Sync / rejected-push resolution:** Practiced handling a non-fast-forward push rejection on `feat/jbf-sync-drill` by running `git fetch origin` followed by `git rebase origin/feat/jbf-sync-drill` rather than blindly overwriting remote history.

### Phase 4 — Govern & automate
- **Branch protection settings (with admins included):** Configured `main` branch protection on `Delray-Nelson/jbf-dating` requiring pull requests before merging, required status checks (`test-and-lint`), and enforcement including administrators.
- **CODEOWNERS:** `.github/CODEOWNERS` assigns `* @Delray-Nelson` plus explicit ownership on `/src/jbf_dating/redactor.py` and `/tests/test_redactor.py`.
- **CI workflow + required check:** `.github/workflows/ci.yml` runs `ruff check src tests` and `pytest -q` via job `test-and-lint` on every pull request and push to `main`.
- **Failing pipeline diagnosis + root-cause fix:** Diagnosed missing `.github` governance files on `main` (`ls: cannot access '.github': No such file or directory`) by checking `git branch -a` and `git ls-remote --heads origin`, identifying that `feat/jbf-phase4-governance` (`6de6f46`) had not yet been merged into `main`, and merging the governance PR so CI checks trigger on `main`.

### Phase 5 — Handle adversity
- **Incident report (rotate -> scrub -> verify -> prevent + pickaxe-zero proof):**
  - *Timeline & ordered actions:* (1) **Rotate** exposed credential immediately within 0–15 min; (2) **Scrub** simulated leak (`sk-test-simulated-leak-99999`) from commit history via `git rm --cached` + commit rewrite; (3) **Verify** zero remaining occurrences using Git pickaxe (`git log -S "sk-test-simulated-leak-99999" --oneline` returned empty / 0 matches); (4) **Prevent** recurrence via fail-closed redaction (`redactor.py`), `.gitignore` rules, and CI checks.
- **Lost-work recovery:** Simulated an accidental `git reset --hard HEAD~1` dropping a commit, located the orphaned commit SHA in `git reflog`, and restored it safely onto a new branch (`git branch recover/banter-note <SHA>`) before inspecting and merging.
- **History curation:** Squashed noisy `wip: draft` + `wip: typo fix` commits (`git reset --soft HEAD~2` -> `git commit -m "feat(banter): add curated scoring rubric notes"`) so `main` history stays atomic and readable.

### Phase 6 — Release
- **Annotated SemVer tag + version rationale:** Cut `jbf-v0.1.0` (`79ffd14`, `Release jbf-v0.1.0: repository foundation and fail-closed redactor`) as the initial pre-1.0 vertical slice establishing core package structure and redaction guardrails.
- **CHANGELOG.md:** Added Keep-a-Changelog formatted `CHANGELOG.md` documenting `[0.1.0] - 2026-12-03`.
- **Hotfix from prior tag + proof + merge-forward:** Branched `hotfix/jbf-0.1.1` directly from `jbf-v0.1.0`, committed `4467d47` (`fix(redactor): mask authorization and session keys in payloads`), tagged `jbf-v0.1.1`, verified isolation (`git log --oneline jbf-v0.1.0..jbf-v0.1.1` showed only `4467d47`), and merged forward onto `main` at `8b13d4a` (`Merge hotfix/jbf-0.1.1 forward into main`).

---

## 2. AI-Usage Log

| Phase | Prompt / What Was Asked | Verified Against | Corrections Made | Final Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 3 (PR & Conflict)** | Asked how to verify PR #1 wrap-up and run the merge conflict drill preserving both intents on `jbf-dating`. | `git switch main && git pull`, `git status`, `git log --oneline --graph` | Replaced conflict markers in `README.md` manually so both redaction and banter model summaries remained intact. | Clean merge commit `1126f9b` preserving both feature intents. |
| **Phase 4 (Governance)** | Asked how to set up `CODEOWNERS`, CI workflow, and diagnose why `.github` was missing from `main`. | `ls -la .github .github/workflows`, `git branch -a`, `git ls-remote --heads origin` | Discovered `feat/jbf-phase4-governance` (`6de6f46`) was pushed to `origin` but not yet merged via PR into `main`. | Identified unmerged governance branch and aligned PR merge flow. |
| **Phase 5 (Adversity)** | Asked how to execute secret scrub verification, `reflog` recovery, history curation, and readiness checks without leaking secrets. | `git grep`, `git log -S` (pickaxe), `git reflog`, `git status` | Escaped backticks inside Bash heredocs (`cat << 'EOF'`) after unquoted `EOF` caused Bash command substitution warnings. | Clean, reproducible commands and verified zero-secret repository state. |
| **Phase 6 (Release)** | Asked how to tag `jbf-v0.1.0`, branch a hotfix from the tag, and forward-merge `jbf-v0.1.1` onto `main`. | `git show jbf-v0.1.0 --stat`, `git log --oneline jbf-v0.1.0..jbf-v0.1.1` | Handled pre-existing local branch `hotfix/jbf-0.1.1` before tagging `4467d47` and merging forward (`8b13d4a`). | Annotated tags `jbf-v0.1.0` and `jbf-v0.1.1` pushed and verified on `origin/main`. |

---

## 3. Reproduce This Sprint from Scratch

1. **Initialize & Auth:** Create `Delray-Nelson/jbf-dating`, configure SSH remote (`git@github.com:Delray-Nelson/jbf-dating.git`), scaffold `src/jbf_dating/` and `tests/`, and push `main`.
2. **Plan Sprint 1:** Create the `Sprint 1` milestone and 5 issues (#1–#5) with explicit acceptance criteria and security-first priority.
3. **Build & Merge Feature Slices:**
   - Branch `feat/jbf-redaction`, implement `redact_payload()` with `RedactionError` fail-closed behavior and `pytest` tests, open PR #1 with `Closes #1`, and merge.
   - Branch `feat/jbf-banter-models`, add `BanterThread` dataclass, create an intentional `README.md` conflict with `main`, and resolve keeping both intents.
4. **Govern & Automate:** Add `.github/CODEOWNERS` and `.github/workflows/ci.yml` (`ruff` + `pytest`), merge via PR, and enable branch protection on `main` requiring PRs and passing status checks (including admins).
5. **Adversity Drills:** Verify zero secrets with `git log -S`, test `git reflog` + `git branch recover/... <SHA>` recovery after `git reset --hard`, and squash WIP commits cleanly.
6. **Release & Hotfix:** Create `CHANGELOG.md`, tag `jbf-v0.1.0`, cut `hotfix/jbf-0.1.1` from `jbf-v0.1.0`, patch `SENSITIVE_KEYS`, tag `jbf-v0.1.1`, verify `git log jbf-v0.1.0..jbf-v0.1.1`, and merge forward into `main`.

---

## 4. Self-Assessment Against the Rubric

| Rubric Category | What Was Delivered | Evidence Location |
| :--- | :--- | :--- |
| **Phase 1 — Set up** | Clean repo structure, SSH auth, and initial `main` push. | `Delray-Nelson/jbf-dating` (`efaff14`) |
| **Phase 2 — Plan** | 5 scoped issues with acceptance criteria under `Sprint 1` milestone. | GitHub Issues #1–#5 & `Sprint 1` milestone |
| **Phase 3 — Build & collaborate** | Short-lived branches, PR #1 auto-closing #1, `README.md` conflict resolution, and sync drill. | PR #1 (`1013b0c`), merge commit `1126f9b` |
| **Phase 4 — Govern & automate** | `CODEOWNERS`, GitHub Actions `ruff` + `pytest` CI, branch protection, and branch-state diagnosis. | `.github/CODEOWNERS`, `.github/workflows/ci.yml` |
| **Phase 5 — Handle adversity** | Secret-scan verification, pickaxe-zero check, `reflog` branch-first recovery, and history curation. | Section 1 (Phase 5) & `forge-9000-phase5-readiness-signoff.md` |
| **Phase 6 — Release** | Annotated `jbf-v0.1.0` tag, `CHANGELOG.md`, `jbf-v0.1.1` tag-based hotfix, and merge-forward. | Tags `jbf-v0.1.0`, `jbf-v0.1.1`, commit `8b13d4a` |
| **AI-Usage Log & Reproducibility** | Prompt log with verification/corrections and end-to-end rebuild steps. | Sections 2 & 3 of this submission |

---

## 5. Reflection

- **Hardest competency to integrate under real constraints:** Keeping local branches, remote branches, and GitHub PR state synchronized across multiple drills—specifically realizing `.github/CODEOWNERS` and `ci.yml` were sitting on `origin/feat/jbf-phase4-governance` rather than `main` until we inspected `git ls-remote --heads origin`.
- **Where judgment mattered more than the command:** Choosing to fail closed (`RedactionError` on null sensitive fields) in `redactor.py` and branching `hotfix/jbf-0.1.1` from `jbf-v0.1.0` instead of `main`—both decisions prioritize data safety and release isolation over convenience.
- **What I'd do differently in Sprint 2 (and LNGX this weekend):** Enable branch protection and CI on the very first day before opening feature PRs, use single-quoted `'EOF'` in all shell heredocs to prevent unintended Bash expansion, and keep a single consolidated submission file updated phase-by-phase.
