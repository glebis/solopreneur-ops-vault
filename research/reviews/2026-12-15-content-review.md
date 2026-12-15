---
type: research
domain: content
status: current
created: 2026-12-15
tags: [review, content-strategy, biweekly]
---

# Biweekly Content & Strategy Review — December 15, 2026

> Period covered: December 1–15, 2026 (14 days since last review)

---

## Task Completion Rate

**1 of 51 active tasks completed (2%). Tasks created Dec 1–15 are predominantly open.**

| Status | Count |
|--------|-------|
| Open | 51 |
| Done | 1 (review-market-scan.md) |
| Archived | ~110+ (moved Dec 1 — archive action from last session worked) |

**Task breakdown (Dec 1–15):**
- 15 LinkedIn daily engage tasks (Dec 1–15) — all open, none executed
- 2 review-strategy tasks (Dec 1, Dec 15) — open (Dec 1 task includes top 3 actions not executed)
- 2 weekly market-scan review tasks (Dec 7, Dec 14) — 1 done, 1 open
- ~6 evergreen project tasks (alumni badge, wall of builds, referral system, record demo, update-english-pricing, reply-linkedin-comment, alumni-post-template) — open, most stale

**Prior review recommendations — status check (Dec 1):**

| Recommendation (Dec 1) | Status |
|------------------------|--------|
| Publish Skills-over-MCP content by Dec 2–4 | **Not done** — first-mover window closed; MCP conversation now dominated by working group announcement |
| Create Proactive Agent Readiness framework | **Not done** — Claude Duet is out of preview; relevance peaked |
| Draft enterprise Google Workspace MCP outreach | **Not done** — deadline now 7 weeks away (Feb 1, 2027) |

**Root cause:** Task completion remains near-zero. The Dec 1 archive action reduced noise, but no content actions were executed. The vault generates high-quality daily engagement scripts that go unused. The system is producing work, not enabling work. The bottleneck is the gap between agent output and human activation — a Behavioral Activation problem, not a task-quality problem.

**Positive note:** The archiving action from Dec 1 was the first structural maintenance action in 10 cycles. It worked. The task list is now navigable (51 vs 145).

---

## Content Trends

**What's working in AI education content right now (December 15, 2026):**

### Platform signals (LinkedIn)

- **Saves are the strongest signal** — Multiple December 2026 sources confirm saves at 5× reach of likes; one source reports native PDF carousels now averaging 7.00% engagement vs. 6.60% previously. The existing framework has this right; the number has updated.
- **Comment timing window is wider than the framework states** — The existing framework says 60–90 minutes is the decisive window. December sources conflict: some report 60 minutes, others report 3–8 hours. Conservative approach: treat 90 minutes as the target but accept that the window may be more forgiving than previously thought. No change needed to framework; the existing ritual is correct.
- **Daily posting penalized** — December sources consistently confirm that posting more than once per day is now actively deprioritized. The 3×/week schedule is algorithmically aligned.
- **Semantic fingerprint update confirmed** — The November addition to `LinkedIn Hook Patterns.md` (LLMs read post *meaning*, not keywords) is confirmed by December sources. The interest graph change from follower-graph to topic-graph is now well-documented across independent sources. No update needed; existing framework is current.
- **Profile alignment signal** — LinkedIn 360 Brew AI cross-references each post against your headline and About section. Posts matching declared expertise get a distribution multiplier. This is not yet in the frameworks; added to `LinkedIn Content Calendar.md` as Rule 8 in June 2026 — already covered.

### AI education signals (December 2026)

- **Judgment layer is the differentiating angle** — Every year-in-review post from AI educators confirms the same finding: the practitioners who survived 5 model releases in 2026 (Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5) are those who learned the diagnostic instinct — "does this output fit my constraints?" — rather than memorized procedures. This is content that your 350+ alumni data makes concrete.
- **Claude Duet (Dec 12) forces the ops sovereignty question** — Anthropic moved Claude Duet out of research preview on December 12. The practitioner question it surfaces: *what does Claude own autonomously, and what requires human decision?* This is a framework gap in the vault and the defining content angle for January 2027.
- **Session continuity in Claude Code (Dec 12)** — Long-running autonomous tasks can now hold their thread across context boundaries. This directly affects how scheduled agents (like this review) behave and is worth a teaching post: "what session continuity changes for vault-based ops."
- **Claude Ship (Dec 12)** — Three-agent system for PR review launched. Trust calibration ("at what point do you let an agent approve something you didn't write?") is the practitioner-level teaching angle.
- **QCon AI NY (Dec 15–16, today)** — LinkedIn's CAPT architecture (1,300+ tools, 600+ playbooks, central vs. local split over MCP) is circulating ahead of the conference. The practitioner parallel: a 50-skill vault is the same architecture decision at a team-of-one scale. High-value engagement thread this week.
- **MCP working group (Dec 7)** — Microsoft, OpenAI, Nvidia, Notion formed a working group for interoperable context standards on top of MCP. Implication for teaching: the CLAUDE.md / skills pattern is now industry-standard across Claude, Copilot, and any MCP-aware agent. The "this is Claude-specific" objection is answered.
- **Human connection is the durable differentiator** — Consistent across all Q4 2026 sources: courses with active communities dramatically outperform standalone content. Cohort + community > course alone. The practitioner layer (judgment, decomposition, trust calibration) is what AI can't replicate.
- **Coursera + Udemy merger** — The two biggest online course marketplaces are now one company. This concentrates the marketplace layer while making independent cohort formats (Maven, cohort.so) more differentiated.

---

## Framework Updates

### LinkedIn Content Calendar — saves engagement rate update

The format table listed PDF carousels at 6.60% average engagement. December 2026 sources report this has updated to approximately 7.00%. Minor update applied.

### Content Leverage — model routing table (Claude Fable 5.2 / Mythos 5.2)

The existing model routing table references `Claude Opus 4.8` for architecture decisions. As of December 2026, the Claude 5.5 family (Opus 5.5, Sonnet 5.5, Haiku 5.5) and newer models (Fable 5.2, Mythos 5.2) are live. The routing table needs updating.

**Updated:** See model table update in `frameworks/Content Leverage.md`.

---

## New Concepts

### Concept 1: Judgment Layer Framework

**What it is:** A teaching framework for the diagnostic instinct that makes AI-native workflows durable across model releases.

**Core insight:** The practitioners who survived 5 model releases in 2026 didn't learn more features — they learned to ask "does this output fit my constraints?" as a first-pass check before accepting any Claude output. This meta-skill transfers across model versions; procedure-based training doesn't.

**Three-part structure:**
1. **Constraint specification** — Before the first tool call, write down what "done" means in terms the model can be tested against (not "good output," but "output that satisfies constraint X, format Y, within scope Z").
2. **Output verification loop** — After every agent response, one question: *did Claude do what I specified, or something clever I didn't ask for?* The former is an answer; the latter is a draft.
3. **Failure mode taxonomy** — There are four common failure modes: (a) correct format, wrong content; (b) correct content, wrong scope; (c) correct answer, wrong confidence; (d) correct behavior, stale context. Each has a different fix.

**Why it's a framework note:** The Judgment Layer is teachable, transferable, and not tool-specific. It becomes the first-session framing in Claude Code Lab — the mental model that makes everything else stick. File: `frameworks/Judgment Layer Framework.md`.

---

### Concept 2: Ops Sovereignty Architecture

**What it is:** A framework for designing the boundary between what an AI agent owns autonomously and what requires human decision.

**Core insight:** Claude Duet's Dec 12 launch made this question unavoidable. With a turn-based assistant, the human is always in the loop by default. With a live collaborator (or any scheduled agent, including this vault), you have to decide upfront: *what does Claude own?* The practitioners who don't answer this explicitly end up with either an underused agent (they re-approve every output) or an overextended one (Claude makes decisions they didn't authorize).

**The sovereignty grid:**

| Decision type | Agent owns | Human owns |
|---------------|-----------|------------|
| Routine, reversible, pattern-matching | ✓ | — |
| Routine, irreversible (publish, send, delete) | — | ✓ |
| Non-routine, reversible | Proposes | Approves |
| Non-routine, irreversible | — | ✓ |

**Why it's a framework note:** Every vault-based ops practitioner hits this design question within the first month. Giving them a named framework prevents the common failure modes (re-approving everything = no leverage; auto-approving everything = trust erosion). It's also an immediately publishable carousel: "Before you give Claude Duet access to your vault, answer these 4 questions."

**Deployment opportunity:** Publish as a carousel (Teaching post, Tuesday Jan 6). The Duet launch is the news peg; the framework is the evergreen value.

File: `frameworks/Ops Sovereignty Architecture.md`.

---

## Vault Health

**Orphan notes (no incoming links):**
- `tasks/reply-linkedin-comment.md` — no connections, no context, stale
- `tasks/update-english-pricing.md` — no linked pricing page; pricing file location unknown
- `tasks/alumni-post-template.md` — no connection to content calendar or leverage stack

**Missing links:**
- `frameworks/Content Leverage.md` references `[[frameworks/Agent Delegation Readiness]]` — file does not appear to exist in vault
- `frameworks/LinkedIn Hook Patterns.md` references `[[frameworks/First 90 Minutes Method]]` and `[[frameworks/Topic DNA Cultivation]]` — verify these exist
- `frameworks/LinkedIn Content Calendar.md` references `[[agents/LinkedIn Scout]]` — no agents/ directory found in vault

**Stale content:**
- `tasks/create-alumni-badge.md` and `tasks/wall-of-builds.md` — both have been open across multiple review cycles with no progress. Either calendar them or archive them.
- `tasks/referral-system.md` — same pattern; stale evergreen project task

**Health score: 6/10** — task list is now manageable (51 vs. 145 two weeks ago), but orphan/broken links are accumulating and evergreen tasks are becoming noise.

---

## Recommendations

### 1. Publish the Ops Sovereignty Architecture carousel — Tuesday, January 6 (15 min)

The Claude Duet Dec 12 launch is the news peg. The "what does Claude own?" design question is the practitioner-level differentiation from vendor announcements. Format: 8-slide carousel, Hook Pattern 1 or Pattern 3 ("How to design what Claude owns vs. what you own — before Duet makes the decision for you"). This is the highest-leverage first post of January because it uses a live news event to teach a durable framework. The post will resurface in recommendation algorithms throughout January as more practitioners adopt Duet.

**Action:** Create `frameworks/Ops Sovereignty Architecture.md` from the outline above. Draft carousel outline. Post Tuesday Jan 6.

### 2. Update Google Workspace MCP deadline content to January — 5 weeks remain (10 min)

The Feb 1, 2027 Google Workspace MCP enforcement deadline is now 7 weeks away. The content missed its December window but January is better: practitioners who ignored it in December will be active searchers in January when it's 2–3 weeks out. Reframe from "enterprise opportunity" to "practitioner checklist": "If your team uses Google Workspace and AI agents, do these 3 things before February 1."

**Action:** Add this as a Thursday, January 15 proof/authority post. Write it as a checklist carousel (saveable format, Rule 6).

### 3. Run one engagement session on the QCon AI NY threads today (15 min)

The conference is live today (Dec 15–16). The LinkedIn CAPT "500 Skills, Zero Fine-Tuning" threads are active right now. The architecture parallel (LinkedIn's central vs. local playbook split = your vault's skills architecture) is a first-person angle nobody else in the non-developer educator space can make. The Dec 14 daily task already has the comment written. This is a 15-minute action with potential for high-visibility reply threads.

**Action:** Execute Post 1 and Post 2 from `tasks/linkedin-daily-2026-12-14.md` today. Conference threads have a 48h activity window.

---

*Review generated by agent — December 15, 2026. Next review: December 29, 2026.*
