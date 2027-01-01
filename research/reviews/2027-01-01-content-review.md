---
type: research
domain: content
status: current
created: 2027-01-01
tags: [review, content-strategy, biweekly]
---

# Biweekly Content & Strategy Review — January 1, 2027

> Period covered: December 15, 2026 – January 1, 2027

---

## Task Completion Rate

**1 of 68 tasks done (1.5%). 67 open, 0 archived this cycle.**

| Status | Count |
|--------|-------|
| Open | 67 |
| Done | 1 (review-market-scan.md, unchanged since last review) |
| Archived (in `tasks/archive/`) | 103 |

- 20 LinkedIn daily engage tasks exist for December; none is marked done.
- 2 strategy review tasks (Dec 1, Dec 15) are still open.
- 25 weekly-scan review tasks are open, several from May–August 2026. They are stale and should be archived.
- The Dec 31 and Jan 1 daily tasks carry a caveat that the LinkedIn URLs may be weeks or months old. Their value is falling.

**Dec 15 recommendations — status:**

| Recommendation | Status |
|---|---|
| Comment on QCon AI NY threads (48h window) | Not done (window closed) |
| Create `Ops Sovereignty Architecture` framework | Not done before this review. Created now (see below) |
| Google Workspace MCP enforcement post for Jan 15 | Not done. Deadline Feb 1, 2027 is 4 weeks away |

**Root cause (unchanged):** Agents produce output, but nothing converts it into action. This is the fourth review in a row with a completion rate under 5%. More daily tasks will not fix it. The vault needs fewer tasks and one fixed human activation slot.

---

## Content Trends

Web search in this run was thin. Treat the points below as directional, not confirmed.

- **LinkedIn:** I found no confirmed algorithm change for January 2027. One guide reports no ranking or distribution changes detected for December 2026. The LLM-based feed ([360Brew](https://almcorp.com/blog/linkedin-feed-algorithm-update-llm-2026/)) and topic-authority consistency still govern distribution. Buffer's [explainer based on the LinkedIn team](https://buffer.com/resources/linkedin-algorithm/) and [Metricool's summary](https://metricool.com/linkedin-algorithm-changes/) agree that niche consistency and commenting on other posts in your niche help. Saves and sends appear in post analytics, which suggests LinkedIn values them.
- **Unverified:** A dev.to post claims the early-velocity window moved from 60 to 90 minutes. The vault already uses 90 minutes, so no change is needed. Sources disagree on the exact window, and this item is low confidence.
- **AI education:** The main 2027 forecast I found ([AhaSlides](https://ahaslides.com/ja/blog/ai-trends-in-education-2027/), a vendor) says AI literacy becomes a taught subject and teacher training is the bottleneck. It cites only 18% of US teachers with formal AI guidance as of May 2026. That points to demand for practitioner-led training, but the source is a vendor.
- **Creator economics:** [Mirasee](https://mirasee.com/blog/how-ai-is-changing-online-courses/) and [Kajabi](https://www.kajabi.com/blog/ai-future-of-online-learning) both argue information is cheap, and people pay for a specific expert's framework plus community. This supports the cohort-plus-community model and the vault's named-framework approach.
- **Caveat:** None of the sources is specific to Claude Code for non-developers. The vault's niche position is still unclaimed but unvalidated by this search.

---

## Framework Updates

- **LinkedIn Hook Patterns:** added a short note under the launch window. The 60 vs 90 minute window is disputed in sources, so the ritual stays as is. The note also records that the Jan 2027 check found no algorithm change.
- **LinkedIn Content Calendar and other frameworks:** no change. The data does not contradict the current rules.
- **New note created:** `frameworks/Ops Sovereignty Architecture.md`, which was outlined in the Dec 15 review and never written.

---

## New Concepts

### 1. Ops Sovereignty Architecture (created)
A grid for deciding what an agent owns and what a human owns. Routine and reversible work goes to the agent. Irreversible work stays with the human. Non-routine work follows a propose, then approve pattern. This vault already works this way: agents draft, and the human publishes. See `frameworks/Ops Sovereignty Architecture.md`.

### 2. Activation Gap (outline only)
**Problem:** Agent output volume is not the same as human action. 67 open tasks and a 1.5% completion rate show it.
**Outline:**
1. Measure output vs. action: tasks created per week against tasks closed per week.
2. Cap the queue. No new agent task type is created while open tasks exceed a set limit (for example 15).
3. One fixed 15-minute human slot, with the single highest-value task chosen in advance.
4. Auto-archive anything older than 14 days. Stale tasks count as skipped, not pending.
**Link:** applies [[frameworks/Behavioral Activation]] to agent-generated work. Candidate for a teaching post: "Your agents are producing more than you can act on."

---

## Vault Health

- **Broken wikilinks:** These targets have no note:
  - `frameworks/First 90 Minutes Method`, linked from Hook Patterns.
  - `frameworks/Newsletter Authority Channel`, linked from Content Calendar and Content Leverage.
  - `frameworks/Agent Delegation Readiness`, linked from Content Leverage.
  - About a dozen `research/...` targets, such as Positioning, Platform Strategy and Cohort Based Courses.
  - Two `agents/Setup ...` targets.
- **Stale tasks:** 25 weekly-scan tasks and about 6 old project tasks (alumni badge, wall of builds, referral system, record demo, update-english-pricing, reply-linkedin-comment) are open with no activity.
- **Carry-over:** The Judgment Layer Framework from Dec 15 is still not written.
- **Archive:** `tasks/archive/` holds 103 files and is working as intended.
- **Not verified:** I checked wikilinks and task status only. I did not check orphan notes in `MOC/` or `research/`.

---

## Recommendations (next 2 weeks)

1. **Archive before creating.** Move the 25 stale weekly-scan tasks and the Dec daily tasks older than 14 days into `tasks/archive/`. Then set the rule that no new daily task is generated while more than 15 are open.
2. **Publish one post from existing material.** On Tue Jan 6, publish the Ops Sovereignty carousel (8–10 slides, saveable, with a specific-answer CTA) and follow the 90-minute launch ritual. It is the only item that is both ready and on topic.
3. **Ship the Google Workspace MCP checklist post by Jan 15.** The Feb 1 deadline makes it time-bound. Use a saveable checklist carousel, so it is a single action.
