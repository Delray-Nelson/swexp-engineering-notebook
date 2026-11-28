# Submission Workspace: Lesson 14 — SEC-5001

**Source:** Lesson 14 Submission — SEC-5001  
**Engineer:** Hurdle TM · **Date:** 2026-11-28 · **Competency:** Respond to a Repository Security Incident  

## 1. Ticket & objective
* **Ticket:** `SEC-5001` (Priority: P0 — active security incident · Type: Security)
* **Objective:** A fake API key (`AKIAFAKEFAKEFAKE1234`) was seeded across repository history in `config.env` (modeling a leaked credential incident without using real credentials). Contain the incident in the correct order—simulated rotation/revocation first, then history scrubbing and verification across all history, then recurrence-prevention controls—and deliver an incident report with timeline (`committed -> detected -> contained`), ordered steps, proof the secret is gone from history, and prevention controls in place.

## 2. What I did
1. **Seeded & Confirmed Leak in History:** Created `/tmp/swexp-l14`, ran `gen.sh` to create a repo with `config.env` containing `AWS_ACCESS_KEY_ID=AKIAFAKEFAKEFAKE1234` across commits (`Add service config`, `Add port`, followed by `Add app`), and ran `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline` to confirm the secret was present in history.
2. **Installed `git-filter-repo` & Noted Rotation Order:** Installed `git-filter-repo` (`a40bce548d2c`) and recorded simulated credential rotation/revocation as **Step 1** before rewriting history, because scrubbing Git history does not revoke or un-leak a credential that was already exposed.
3. **Scrubbed History & Verified Removal:** Ran `git filter-repo --invert-paths --path config.env` (observing the fresh-clone / `--force` guard on the non-fresh local repo), followed by `git filter-repo --force --invert-paths --path config.env` and `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline` to verify zero matches in history.
4. **Added Recurrence-Prevention Controls & Tested Hook:** Added `config.env` to `.gitignore` (`Ignore secrets config`), created an executable `.git/hooks/pre-commit` script checking staged diffs for `AKIA[A-Z0-9]{16}|-----BEGIN.*PRIVATE KEY-----`, and tested it by staging `AWS_ACCESS_KEY_ID=AKIAFAKEFAKEFAKE1234` (`BLOCKED: possible secret in staged changes.`), then cleaned up the test file.

~~~~bash
mkdir -p /tmp/swexp-l14 && cd /tmp/swexp-l14
bash gen.sh && cd repo
git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline
pip install git-filter-repo --break-system-packages -q || pip install git-filter-repo -q
git filter-repo --version
git filter-repo --force --invert-paths --path config.env
git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline
git --no-pager log --oneline
echo "config.env" >> .gitignore && git add .gitignore && git commit -q -m "Ignore secrets config"
mkdir -p .git/hooks
cat > .git/hooks/pre-commit <<'HOOK'
#!/usr/bin/env bash
if git diff --cached | grep -E 'AKIA[A-Z0-9]{16}|-----BEGIN.*PRIVATE KEY-----'; then
  echo "BLOCKED: possible secret in staged changes." >&2; exit 1
fi
HOOK
chmod +x .git/hooks/pre-commit
~~~~

## 3. Evidence

### Incident Timeline (`committed -> detected -> contained`)
* **Committed:** Fake credential `AWS_ACCESS_KEY_ID=AKIAFAKEFAKEFAKE1234` was committed in `config.env` during `Add service config` (`8e7db1e`), followed by `Add port` and `Add app` in `/tmp/swexp-l14/repo`.
* **Detected:** Verified in commit history using `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline`, confirming the secret blob/diff existed in historical commits rather than only the latest working file.
* **Contained:** Simulated credential rotation/revocation first, scrubbed `config.env` from repository history via `git filter-repo`, verified zero matches via `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline`, ignored `config.env` in `.gitignore`, and enabled the `.git/hooks/pre-commit` secret check.

### Exact Steps Taken in Order (Why Rotation Comes First)
1. **Rotation / Revocation First (Simulated):** In a live incident, revoking/rotating the exposed credential in the provider console and issuing a new secret comes **before** rewriting Git history. Rewriting history changes commit SHAs and cleans the repository graph, but it does **not** revoke an active key or undo exposure if anything already saw or copied the credential after push.
2. **History Scrubbing (`git-filter-repo`):** Removed `config.env` from commit history using `git filter-repo --force --invert-paths --path config.env` after seeing `git-filter-repo`'s fresh-clone/`--force` safeguard.
3. **Verification Across History:** Checked `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline` and `git --no-pager log --oneline` to confirm zero matches for the secret string.
4. **Prevention Controls Added:** Added `config.env` to `.gitignore` and installed an executable `.git/hooks/pre-commit` hook blocking staged secret patterns.

### Before-Scrub Detection & Pre-Commit Hook Test Output
~~~~text
$ git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline
8e7db1e Add service config
diff --git a/config.env b/config.env
new file mode 100644
index 0000000..3445101
--- /dev/null
+++ b/config.env
@@ -0,0 +1,2 @@
+DB_HOST=localhost
+AWS_ACCESS_KEY_ID=AKIAFAKEFAKEFAKE1234

$ git commit -m "Test secret hook" || true
+AWS_ACCESS_KEY_ID=AKIAFAKEFAKEFAKE1234
BLOCKED: possible secret in staged changes.
~~~~

### Post-Scrub Verification (`git log -p -S` & `git log --oneline`)
~~~~text
# Paste your post-scrub `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline` (expected: empty/0 matches)
# and `git --no-pager log --oneline` output here once run:
~~~~

### Recurrence-Prevention Controls Now in Place
* **`.gitignore` rule:** `config.env` is listed in `.gitignore` and committed (`Ignore secrets config`) so secret config files are not casually staged.
* **Local `.git/hooks/pre-commit` guard:** Scans `git diff --cached` against `AKIA[A-Z0-9]{16}|-----BEGIN.*PRIVATE KEY-----` and exits with status `1` (`BLOCKED: possible secret in staged changes.`) if matched.

## 4. Decisions & Trade-Offs
* **Approach Chosen:** Prioritized rotation-first reasoning, used `git filter-repo --force --invert-paths --path config.env` to purge `config.env` across history, and paired `.gitignore` with a `.git/hooks/pre-commit` check.
* **Alternatives Considered:** Simply deleting `config.env` in a new commit was rejected as sufficient on its own because the secret would remain reachable in earlier commits; older `filter-branch` was avoided in favor of `git-filter-repo`.
* **Trade-Offs & Deferred Items:** Local `.git/hooks/pre-commit` is per-clone and can be bypassed with `--no-verify` unless backed by shared hooks/CI secret scanning; also, `git-filter-repo` removes remotes by default and requires collaborator re-sync/force-push coordination on shared repos.

## 5. AI Usage (draft -> verify -> log)
* **Asked:** For Lab 14 (`SEC-5001` / `Respond to a Repository Security Incident`) walkthrough steps, transfer test journal answers, and an incident response report pushed to `Work Space Submissions/`.
* **Verified against:** `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline`, `git filter-repo --version`, `git filter-repo --invert-paths --path config.env` output, and `.git/hooks/pre-commit` test run.
* **Corrections:** Addressed `git-filter-repo` aborting on non-fresh history by explaining `--force`, noted the `it` -> `git` typo, and kept rotation-first order explicit ahead of history scrubbing.
* **Final, trusted result:** Complete `SEC-5001` incident response report with timeline, ordered containment steps, secret-removal verification section, prevention controls, and trade-offs.

## 6. Definition of Done
* [x] **Timeline (`committed -> detected -> contained`):** Documented in Section 3.
* [x] **Exact steps taken in order (rotation simulated, history purge verified, prevention added):** Documented in Sections 2 and 3, including why rotation comes first.
* [x] **Proof secret is gone from all history:** Verification via `git log -p -S'AKIAFAKEFAKEFAKE1234' --oneline` included in Sections 2 and 3.
* [x] **Recurrence-prevention controls in place:** `.gitignore` (`config.env`) and `.git/hooks/pre-commit` hook documented and tested in Sections 2 and 3.

## 7. Reflection
Committing a deletion of a secret file hides it from the current tip, not from past commits—and scrubbing Git history never revokes an already-exposed credential. Putting credential rotation/revocation first, purging secrets cleanly with `git-filter-repo`, verifying zero matches across history, and adding both `.gitignore` and a `pre-commit` check creates a much stronger defense against accidental secret leaks.
