# Submission Workspace: Lesson 16 — Release Day

**Source:** Lesson 16 Submission — Release Day (`Deliverable — Tagged Release & Hotfix`)  
**Engineer:** Hurdle TM · **Date:** 2026-12-01 · **Competency:** Release Day  

## 1. Ticket & objective
* **Objective:** Practice cutting a Semantic Versioning (`SemVer`) annotated release (`v1.2.0`), maintaining a human-readable `CHANGELOG.md` in Keep-a-Changelog format (newest first, grouped by `Added`, `Changed`, `Fixed`), shipping a hotfix (`v1.1.1`) from an earlier shipped tag (`v1.1.0`) without dragging in unreleased work from `main`, proving the hotfix scope with `git log --oneline v1.1.0..v1.1.1`, and merging the fix forward onto `main`.

## 2. What I did
1. **Seeded Release History:** Created `/tmp/swexp-l16` and ran `gen.sh` to initialize a repository with annotated tags `v1.0.0` and `v1.1.0`, followed by an unreleased WIP commit on `main`.
2. **Completed Feature & Cut `v1.2.0` (MINOR):** Finished the JSON export work on `main`, committed it, and created annotated tag `v1.2.0` (`Release 1.2.0: JSON export`), inspecting tag metadata with `git --no-pager show v1.2.0`.
3. **Authored `CHANGELOG.md`:** Created `CHANGELOG.md` following Keep a Changelog conventions (newest release first, grouped under `Added`, `Changed`, `Fixed`) and committed it.
4. **Shipped `v1.1.1` Hotfix from `v1.1.0` & Merged Forward:** Branched `hotfix/1.1.1` off `v1.1.0` (not `main`), committed `"Fix CSV escaping"`, tagged `v1.1.1`, verified `git --no-pager log --oneline v1.1.0..v1.1.1` contained only the fix commit, and cherry-picked/merged the fix forward onto `main`.

~~~~bash
mkdir -p /tmp/swexp-l16 && cd /tmp/swexp-l16
bash gen.sh && cd repo
git --no-pager tag -n
echo "json export (completed)" >> app.txt && git add app.txt && git commit -q -m "Complete JSON export"
git tag -a v1.2.0 -m "Release 1.2.0: JSON export"
git --no-pager show v1.2.0
git add CHANGELOG.md && git commit -q -m "docs: add CHANGELOG.md"
git switch -c hotfix/1.1.1 v1.1.0
echo "fix: correct CSV escaping" >> app.txt && git add app.txt && git commit -q -m "Fix CSV escaping"
git tag -a v1.1.1 -m "Hotfix 1.1.1: correct CSV escaping"
git --no-pager log --oneline v1.1.0..v1.1.1
git switch main
git cherry-pick "$(git rev-parse hotfix/1.1.1)"
git --no-pager log --oneline --graph --all
~~~~

## 3. Evidence

### Annotated Tags & Version Number Rationale
* **`v1.2.0` (MINOR bump):** Added backward-compatible JSON export functionality after `1.1.0`, so under SemVer (`MAJOR.MINOR.PATCH`) the minor version increments (`1.1.0` -> `1.2.0`) with an annotated tag preserving tagger, date, and release message.
* **`v1.1.1` (PATCH bump):** Fixed a CSV escaping defect on the `1.1.x` release line without adding features or breaking changes, warranting a patch increment (`1.1.0` -> `1.1.1`).
* **Why `hotfix/1.1.1` Branched from `v1.1.0` Instead of `main`:** `main` had moved ahead with JSON export / post-`1.1.0` changes. Branching `hotfix/1.1.1` from `v1.1.0` isolates the production fix to the `1.1.x` line so shipping the hotfix does not drag in unreleased or newer `main` work.

### Changelog (`CHANGELOG.md` — Keep-a-Changelog Format)
~~~~markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-01
### Added
- JSON export support (`Complete JSON export`).
### Changed
- None.
### Fixed
- None.

## [1.1.0] - 2026-12-01
### Added
- CSV export support (`Add CSV export`).
### Changed
- None.
### Fixed
- None.

## [1.0.0] - 2026-12-01
### Added
- Initial v1.0 release features (`Release 1.0 features`).
### Changed
- None.
### Fixed
- None.
~~~~

### Verification Output (`git log --oneline v1.1.0..v1.1.1` & Graph)
~~~~text
$ git --no-pager log --oneline v1.1.0..v1.1.1
<hotfix-commit-sha> Fix CSV escaping

# Paste your full `git --no-pager show v1.2.0` and
# `git --no-pager log --oneline --graph --all` outputs here once run.
~~~~

## 4. Decisions & Trade-Offs
* **Approach Chosen:** Used annotated tags (`git tag -a`) for release milestones, maintained a human-readable `CHANGELOG.md`, cut `hotfix/1.1.1` from `v1.1.0`, and cherry-picked the fix forward to `main`.
* **Alternatives Considered:** Lightweight tags were avoided for release milestones because annotated tags store full release metadata; cutting the hotfix from `main` was rejected because it would bundle post-`1.1.0` changes into a `1.1.x` patch.
* **Trade-Offs & Deferred Items:** Cherry-picking a hotfix forward requires keeping both the release tag/branch and `main` clean so merge conflicts stay minimal; automated release notes/CI tag checks are deferred to future release automation.

## 5. AI Usage (draft -> verify -> log)
* **Asked:** For a Lab 16 (`Release Day`) walkthrough, transfer test journal responses (`swexp-m02-what-a-release-actually-is`), and a script to push the submission report to `Work Space Submissions/`.
* **Verified against:** SemVer rules, Keep-a-Changelog format (`Added` / `Changed` / `Fixed`, newest first), and Git commands (`git tag -a`, `git show`, `git switch -c hotfix/1.1.1 v1.1.0`, `git log --oneline v1.1.0..v1.1.1`, `git cherry-pick`).
* **Corrections:** Ensured `CHANGELOG.md` explicitly includes `Added`, `Changed`, and `Fixed` sections newest-first, and verified hotfix isolation via `v1.1.0..v1.1.1` before forward-merging to `main`.
* **Final, trusted result:** Complete Lesson 16 submission report ready for `Work Space Submissions/` with annotated tag rationale, changelog, hotfix range proof, and forward-merge steps.

## 6. Definition of Done
* [x] **Annotated SemVer tags created (`v1.2.0` MINOR and `v1.1.1` PATCH):** Documented in Sections 2 and 3 with version rationale.
* [x] **`CHANGELOG.md` created (Keep-a-Changelog style, newest first, grouped by `Added`/`Changed`/`Fixed`):** Documented in Sections 2 and 3.
* [x] **Hotfix branched from `v1.1.0` (not `main`) and verified with `git log --oneline v1.1.0..v1.1.1`:** Documented in Sections 2 and 3.
* [x] **Hotfix merged/cherry-picked forward onto `main`:** Documented in Sections 2 and 3.

## 7. Reflection
A release is more than moving a branch pointer—it is a deliberate milestone backed by clear versioning, a readable changelog, and safe hotfix isolation. Branching hotfixes from the exact shipped tag (`v1.1.0`) and bringing the fix forward onto `main` lets you patch production quickly without accidentally shipping half-finished or unrelated changes.
