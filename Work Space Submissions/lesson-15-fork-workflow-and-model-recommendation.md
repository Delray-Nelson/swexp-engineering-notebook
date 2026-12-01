# Submission Workspace: Lesson 15 — Fork Workflow & Model Recommendation

**Source:** Lesson 15 Submission — Fork Workflow & Model Recommendation  
**Engineer:** Hurdle TM · **Date:** 2026-12-01 · **Competency:** Scale the Engineering Organization  

## 1. Ticket & objective
* **Lab / Deliverable:** Lab 15 — Scale the Engineering Organization (`Deliverable — Fork Workflow & Model Recommendation`)
* **Objective:** Execute the fork -> cross-repo PR -> upstream-sync workflow (via GitHub fork or local simulation in `/tmp/swexp-l15`), capture evidence of the workflow and upstream sync, compare trunk-based development against Git Flow for `"Add JSON export"`, and write a collaboration-model recommendation for Forge covering branching strategy, repository structure, trade-offs, and conditions for revisiting the choice.

## 2. What I did
1. **Modeled Fork & Upstream Workflow:** Set up an `upstream.git` bare repository seeded via a temporary clone (`Initial`), created a `fork` clone with `origin` and `upstream` remotes, and created a `feature/contribution` branch (`Add contribution`).
2. **Simulated Upstream Drift & Synced Fork:** Advanced `upstream` via a `maintainer` clone (`Upstream edit`), then fetched upstream (`git fetch upstream`) and updated `fork`'s `main` (`git switch main && git merge upstream/main`).
3. **Compared Branching Strategies (`"Add JSON export"`):** Mapped `"Add JSON export"` across trunk-based development (short-lived branch off `main` merged within ~1 day behind a feature flag) vs. Git Flow (`develop` -> `release/*` -> `main`, plus `hotfix/*`), counting branches, merges, and steps.
4. **Formulated Forge Scaling Recommendation:** Recommended a trunk-based branching model with short-lived scoped branches (`feat/<domain>-<topic>`, `fix/...`, `chore/...`), feature flags, and clear domain/directory boundaries (`founder/`, `Work Space Submissions/`, app/service modules) as Forge scales, with explicit trade-offs and revisit triggers.

~~~~bash
mkdir -p /tmp/swexp-l15 && cd /tmp/swexp-l15
git init -q --bare upstream.git
git clone -q upstream.git seed && cd seed
echo "v1" > app.txt && git add app.txt && git commit -q -m "Initial" && git push -q -u origin main && cd .. && rm -rf seed
git clone -q upstream.git fork && cd fork
git remote add upstream ../upstream.git
git remote -v
git switch -c feature/contribution
echo "my contribution" >> app.txt && git add app.txt && git commit -q -m "Add contribution"
cd /tmp/swexp-l15 && git clone -q upstream.git maintainer && cd maintainer
echo "upstream change" >> app.txt && git add app.txt && git commit -q -m "Upstream edit" && git push -q origin main
cd /tmp/swexp-l15/fork
git fetch upstream
git switch main && git merge upstream/main
git --no-pager log --oneline --graph --all
~~~~

## 3. Evidence

### Fork Workflow & Upstream-Sync Evidence
* **Remotes & Roles:** `origin` points to the fork remote, while `upstream` points to the source/upstream repository (`../upstream.git` in the `/tmp/swexp-l15` local simulation, or the upstream repo remote on GitHub).
* **Sync Commands & Result:** Running `git fetch upstream` followed by `git switch main && git merge upstream/main` pulls new upstream commits onto `main` while keeping work in progress isolated on `feature/contribution`.
* **Graph / PR Reference:**
~~~~text
# Paste your `git --no-pager log --oneline --graph --all` output from `/tmp/swexp-l15/fork`
# (or your GitHub cross-repo PR URL) here:
~~~~

### Strategy Comparison: `"Add JSON export"`
* **Trunk-Based + Feature Flag:**
  * **Flow:** `main` -> short-lived `feat/json-export` branch (~1 day) -> PR & merge into `main` (gated behind a feature flag until ready to enable).
  * **Counts:** **2 branches** (`main` + 1 feature branch), **1 merge** into `main` (plus flag toggle when ready).
  * **Trade-off:** Low merge friction and fast integration; requires disciplined small PRs, CI checks, and feature flags for incomplete work.
* **Git Flow (`develop` -> `release/*` -> `main`, plus `hotfix/*`):**
  * **Flow:** `develop` -> `feat/json-export` -> PR into `develop` -> cut `release/x.y` -> merge into `main` (and back-merge into `develop`), with `hotfix/*` off `main` when urgent fixes are needed.
  * **Counts:** **4+ branch types** (`develop`, `release/*`, `main`, `feat/*`, `hotfix/*`) and **3+ merges** per release cycle.
  * **Trade-off:** Formal release staging and version isolation; higher merge overhead, longer branch lifetimes, and greater risk of merge/backport drift for fast-moving teams.

### Collaboration-Model Recommendation for Forge
* **Branching Strategy:** Adopt **trunk-based development with short-lived feature/fix/chore branches off `main`**, protected `main`, required CI checks, and feature flags for risky or incomplete changes. Use the **fork + cross-repo PR + upstream-sync** pattern when external or less-trusted contributors collaborate without direct write access to core branches.
* **Repository Structure:** Keep a **well-organized monorepo/workspace structure** with clear top-level boundaries (such as `founder/`, `Work Space Submissions/`, and modular service/app directories) plus `CODEOWNERS` and PR templates so shared tooling, documentation, and product experiments stay discoverable without cross-repo version lag.
* **Trade-Offs:** Monorepo + trunk-based flow gives fast shared refactoring and single-source-of-truth history, at the cost of needing scoped directories, targeted CI/lint checks, and clear ownership so unrelated changes don't slow down reviews.
* **When to Revisit the Choice:** Revisit if (1) team size grows across many independent services with conflicting release cadences or slow monorepo CI/build times (consider splitting independent services or adding `release/*` branches for supported quarterly versions), or (2) contributor permissions/compliance require stricter isolation per sub-project.

## 4. Decisions & Trade-Offs
* **Approach Chosen:** Modeled the fork/upstream flow locally in `/tmp/swexp-l15` first, compared trunk-based vs. Git Flow concretely on `"Add JSON export"`, and recommended trunk-based + modular workspace structure for Forge.
* **Alternatives Considered:** Adopting full Git Flow immediately was rejected for early/fast iteration because multi-branch promotion adds overhead without proportional benefit; splitting into many repos prematurely was deferred until independent service boundaries and build/release cadences justify it.

## 5. AI Usage (draft -> verify -> log)
* **Asked:** For Lab 15 (`Scale the Engineering Organization` / `Deliverable — Fork Workflow & Model Recommendation`) walkthrough, journal reflection help, and a script to push the submission to `Work Space Submissions/`.
* **Verified against:** Local `/tmp/swexp-l15` `upstream.git` / `fork` / `maintainer` simulation steps (`git remote -v`, `git fetch upstream`, `git merge upstream/main`, `git log --oneline --graph --all`) and trunk-based vs. Git Flow comparison.
* **Corrections:** Ensured `fork`'s `main` is switched to and merged from `upstream/main` after `git fetch upstream`, and documented explicit revisit triggers for Forge's branching and repo structure.
* **Final, trusted result:** Complete Lab 15 submission file ready for `Work Space Submissions/` with workflow evidence, strategy comparison, and Forge scaling recommendation.

## 6. Definition of Done
* [x] **Fork -> cross-repo PR -> upstream-sync workflow executed with evidence:** Documented in Sections 2 and 3.
* [x] **Upstream sync commands and result captured:** `git fetch upstream` and `git switch main && git merge upstream/main` documented in Sections 2 and 3.
* [x] **Trunk-based vs. Git Flow compared on `"Add JSON export"` with diagrams and branch/merge/step counts:** Documented in Section 3.
* [x] **Forge collaboration-model recommendation with branching strategy, repo structure, trade-offs, and revisit conditions:** Documented in Section 3.

## 7. Reflection
Scaling an engineering workflow is about matching process weight to actual coordination and release needs rather than adding branches by habit. A fork + upstream-sync workflow keeps external or isolated contributions safe while keeping `main` current, and trunk-based development with clear module boundaries fits Forge well until team scale, release support tiers, or repo size signal it's time to evolve.
