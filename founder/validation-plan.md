# Validation Plan & Mom Test Lab — JBF Dating

**Author:** Hurdle TM · **Date:** 2026-12-07 · **Status:** Armed (Ready for Experiment 1 Execution)

---

## Part 1 — Assumption Inventory

Assumptions harvested from `founder/discovery-pack.md` (Problem Statement, ICP, Competitor Teardown, Value Proposition, and Positioning Statement), scored by **Fatal if false** (`yes/no`) and **Current confidence** (`high/medium/low`):

| # | Assumption | Source Doc | Fatal? | Confidence | Rank |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Single adults (ages 23–35) actively experience enough match/opener fatigue that they want a banter-first alternative rather than sticking with existing swipe/prompt apps. | `founder/discovery-pack.md` (§1 Problem, §4 Teardown) | Yes | Low | **Target 1** |
| 2 | Leading with low-pressure banter upfront actually produces stronger conversational chemistry and lower drop-off than photo-first openers. | `founder/discovery-pack.md` (§5 Value Prop, §6 Positioning) | Yes | Low | **Target 2** |
| 3 | We can reliably reach at least 5 ICP users within 7 days through personal network intros and local/online communities without paid ads. | `founder/discovery-pack.md` (§2 ICP) | Yes | Medium | 3 |
| 4 | Target users are willing to trade broad photo-first browsing for a narrower, banter-led matching flow. | `founder/discovery-pack.md` (§4 Teardown, §6 Positioning) | Yes | Medium | 4 |
| 5 | Users will eventually pay for banter-first matchmaking or premium chemistry features once conversational value is proven. | `founder/discovery-pack.md` (§2 ICP, §4 Teardown) | No (MVP stage) | Low | 5 |

---

## Part 2 — Experiment 1 Card (Target 1)

* **Assumption:** Single adults (ages 23–35) actively experience enough opener/small-talk fatigue on current dating apps that they have recently tried workarounds or stepped away—and will take a concrete next step to explore a banter-first alternative.
* **Experiment:** Run 5 structured Mom Test interviews using the verbatim past-behavior script in `founder/discovery-pack.md` (plus live conversation repair if interviewees drift into compliments or hypotheticals), ending each call with an explicit commitment ask.
* **Ladder Rung & Justification:** **Interviews (Mom Test grade)** — lowest rung sufficient because Target 1 tests problem existence, real past workaround costs, and organic switching motivation before building a landing page or product flow.
* **Metric:** Number of interviewed ICP participants (out of 5) who (a) recount a specific recent opener/small-talk failure with a tangible workaround or app-break cost, **and** (b) accept the post-interview commitment ask.
* **Pass bar:** **At least 3 of 5** ICP interviewees describe a concrete recent small-talk failure/workaround **and** complete the commitment ask (booking a 10-minute concierge banter test or providing a warm intro to another single peer).
  > *I set this bar before collecting data, and the verdict field below will obey it.*
* **Cost & time:** $0 direct spend; capped at 5 hours total across outreach, 20-minute calls, and logging.
* **Decide by:** **2026-12-14** (7 days from start; added to calendar).

---

## Part 3 — Commitment Currency

* **Specific commitment asked at the end of each interview:**
  1. **Primary ask:** *"I'm running a tiny manual test next week where I match two people with a custom banter prompt instead of small talk—can I put you on the 6-person pilot list right now and lock in a 10-minute slot?"*
  2. **Secondary ask (if not actively dating):** *"Who is one single friend of yours who complains about dating-app small talk that you can introduce me to in a group text right now?"*
* **Response rate that counts as evidence:** **≥60% (at least 3 of 5 interviewees)** either opt into the scheduled pilot test on the spot or send a live warm introduction before the call ends. Polite praise without either action counts as **0** toward the pass bar.

---

## Part 4 — Experiment 2 Queue & Results Log

### Experiment 2 Sketch (Target 2 — Queued)
* **Assumption:** Leading with low-pressure banter prompts produces higher reply engagement and perceived chemistry than standard photo/bio openers.
* **Experiment & Rung:** **Concierge test** — manually pair 6 opted-in pilot participants (3 pairs) using curated banter icebreakers and track whether both sides exchange ≥4 messages and rate the interaction worth a follow-up.
* **Pass bar & Decide by:** At least **2 of 3 pairs** complete a ≥4-message banter exchange and opt into a second round within **5 days** of Experiment 1 concluding.

---

## Results Log — Experiment 1

* **Started:** 2026-12-07
* **Decide by:** 2026-12-14
* **Observations:**
  * *2026-12-07:* Validation plan armed; outreach list of 8 single ICP contacts prepared to schedule the first 5 Mom Test interviews.
  * *(Add dated entries here recording observed past behaviors, costs, quotes, and commitment outcomes only—no opinions.)*
* **Outcome vs pass bar:** *[Pending — complete on 2026-12-14 against the ≥3/5 pass bar]*
* **Verdict:** `pending` *(will be set strictly to `validated`, `falsified`, or `inconclusive` on 2026-12-14)*
* **What changes because of this:** *[Mandatory on 2026-12-14: document whether we advance to the Experiment 2 Concierge test, narrow/re-segment the ICP, or revise the core problem hypothesis.]*

---

## Exercises

### Exercise 1 — Grade Your Own Tape (Self-Audit & Script Hardening)
*Note: Live interview logs in `founder/discovery-pack.md` are still awaiting execution; below is the pre-flight audit of our original draft script and common questioning habits against the three Mom Test rules:*

1. **Question 1 ("Walk me through the last time you had to start a conversation with a match"):** **PASS** — Anchors directly to a specific past event in their life (Rule 1 & Rule 2).
2. **Question 2 ("What was the most frustrating part of that?"):** **PASS** — Explores real past friction without mentioning our product (Rule 1 & Rule 2).
3. **Question 3 ("What did you do about it? What did you use or try?"):** **PASS** — Captures concrete workarounds and current tools (Rule 2).
4. **Question 4 ("How much time or money did that cost you?"):** **PASS** — Quantifies real cost instead of hypothetical interest (Rule 2).
5. **Question 5 ("If you could wave a wand, what would've made it easier?"):** **WATCH / BORDERLINE (Rule 2 risk)** — Invites hypothetical feature wishes if not immediately followed up with *"When did you last need that?"*
6. **Follow-up habit to break:** Jumping in to explain how JBF Dating's banter-first flow works whenever an interviewee complains about bad openers (breaks **Rule 1** and **Rule 3**). Keep the idea completely out of the conversation until the closing commitment ask.

### Exercise 2 — Three-Tier Evidence Sort

| Signal | Tier (`Said` / `Did` / `Paid`) | One-Line Justification |
| :--- | :--- | :--- |
| Friends and peers informally agreeing that dating-app small talk is exhausting | **Said** | Verbal agreement in casual conversation with zero cost or behavioral commitment attached. |
| Single contacts taking multi-week breaks from dating apps or venting in group chats | **Did** | Observable past behavior showing real friction and a current workaround, though not yet tied to our solution. |
| Users paying for JBF Dating or joining a paid pilot | **Paid** | **Empty (0 signals yet)** — no money or paid pre-commitment has been collected. |

* **Honest assessment:** Almost all of our current positive signal sits in **Said** and general **Did** observations about existing apps, while the **Paid** tier (and direct behavioral commitment to JBF Dating) is completely empty—meaning we have problem plausibility, not yet validated switching demand.

### Exercise 3 — Pre-Registered Prediction (Logged 2026-12-07 Before Data)

* **Prediction (dated 2026-12-07):** Out of 5 Mom Test interviews, **4 of 5** will recount a specific recent opener/small-talk frustration with a clear workaround, and **3 of 5** will accept the immediate concierge pilot or warm-intro commitment ask (**Confidence:** Medium — 65%).
* **Post-Decide-By Calibration Note (complete after 2026-12-14):** *[Write two sentences comparing the predicted 3/5 commitment rate against actual results and what any gap reveals about optimism bias or ICP targeting.]*

---

## $0 Pre-Build Validation & Trust-Safety Check

* **Zero-engineering-dollar test sequence:** (1) Mom Test past-behavior interviews with explicit commitment ask -> (2) manual Concierge banter pairings with tracked reply/chemistry outcomes -> (3) single-ask landing page if testing message resonance.
* **Trust & safety assumption to verify:** Verify in interviews and concierge tests whether liveness/verification cues and clear in-app boundaries increase users' comfort engaging in banter without moving off-platform prematurely.
