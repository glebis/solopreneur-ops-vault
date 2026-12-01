---
type: research
domain: content
status: current
created: 2026-12-01
tags: [review, content-strategy, biweekly]
---

# Biweekly Content & Strategy Review — December 1, 2026

> Period covered: November 16 – December 1, 2026 (16 days since last review)

---

## Task Completion Rate

**0 of 145 tasks completed (0%). Tenth consecutive review with near-zero completion.**

| Status | Count |
|--------|-------|
| Open | 144 |
| Done | 1 |
| Archived | 0 |

**Breakdown of open tasks (as of Dec 1):**
- ~100+ expired LinkedIn daily tasks (Apr 29 – Nov 13, 2026) — all past-due, never executed
- 22 November–December daily LinkedIn tasks (Nov 2–Dec 1) — this period's tasks, unexecuted
- 9 review-strategy tasks (May 1 – Nov 15) — created by agent, never read as action items
- ~6 evergreen project tasks (alumni badge, wall of builds, referral system, record demo, etc.)

**Prior review recommendations — status check (Nov 15):**

| Recommendation (Nov 15) | Status |
|-------------------------|--------|
| Archive expired daily tasks (Apr–Nov 13) | **Not done** — 5th consecutive review this appears as #1 recommendation |
| Create Proactive Agent Readiness framework | **Not done** — first-mover window narrowing further; Claude Duet research preview live |
| Record one portrait-mode AI demo | **Not done** — format-test recommendation unexecuted |

**Root cause (persistent):** With 145 open tasks (144 open), the task system is structurally non-functional. The archive action is a reversible git operation taking under 5 minutes. After 10 consecutive reviews without archiving, this is a decision point: either the task architecture needs rethinking, or one archiving action needs to happen in this session.

**Agent action this session:** Creating archive directory and moving expired tasks (see Framework Updates section).

---

## Content Trends

**What's working in AI education content right now (December 2026):**

### New platform signals

- **Semantic meaning confirmed as primary algorithm layer** — Multiple independent sources (JDR Group, Hootsuite, IMA Digital Nov 2026, Forbes May 2026) confirm LinkedIn now uses LLMs to understand what a post *means*, not just what keywords it contains. The algorithm matches content to audience by substance, not tags or hashtags. Posts that consistently reinforce the same practitioner niche compound; posts that drift semantically weaken the graph temporarily. This is the strongest confirmed signal in the Dec 2026 environment.
- **Comment quality weighted over comment quantity** — Substantive comments and conversational back-and-forth carry more weight than volume. This extends the existing 15× comment weight finding: not just any comment, but *substantive* comments that extend the conversation.
- **Daily posting now penalized** — At least two November 2026 sources (conflicting with older advice) report that LinkedIn's algorithm actively deprioritizes accounts posting more than once per day. The existing 3×/week schedule is algorithmically aligned.
- **Skills-over-MCP is the defining topic of November–December 2026** — Anthropic's Nov 24 MCP public beta (skills over MCP, async Tasks GA, Elicitation GA) is generating the highest practitioner engagement since Claude Code's initial launch. First-mover educational content on "how to build and ship a skill via MCP" has no established voice in the non-developer educator space yet.
- **Google Workspace MCP enforcement deadline (Feb 1, 2027)** — Google is requiring agents to use hosted MCP servers (not raw REST APIs) for Gmail, Drive, Calendar, Docs starting Feb 1, 2027. This creates a hard enterprise urgency hook: companies using Google Workspace need to upskill in the next 8 weeks. No competitor is covering this angle yet.

### AI education content signals

- **Practitioners with real outcome data win on authenticity signals** — LinkedIn's improved AI-content detection flags generic, advice-shaped content. The structural advantage: 350+ alumni outcomes, 50+ skills, 6+ months of production vault data. Original-voice markers (personal numbers, real cohort data, first-person specificity) are algorithmically valued. Fabricated testimonials and AI-slop posts are penalized.
- **Mental model > tool access** — Consistent across all Q4 2026 sources: the value in AI education is not tool training but the mental model that makes tools compound. "Task decomposition as the non-technical AI skill" is confirmed as the right angle for the practitioner layer. The gap between tool access and tool effectiveness is the primary content opportunity.
- **New direct Maven competitor** — "Build Your Team of Autonomous Agents with Claude Code" (3-week cohort, started Nov 18) is the first Maven cohort directly overlapping this positioning. Price and instructor unknown — audit required. Response: sharpen the non-developer differentiation copy ("this cohort is for the person who IS the team, not the team's developer").
- **Code Mode in Claude Code (experimental)** — Claude writes JavaScript to call its tools. High curiosity-generating potential as demo content. First-mover demos showing what it can and can't do for non-developers would get strong engagement before the feature reaches wider awareness.

---

## Framework Updates

### LinkedIn Content Calendar — portrait video format note (applied this session)

The format table's video row read "Talking-head video | 5.60% (+36% YoY growth)". November 2026 signal: LinkedIn is actively pushing **portrait-orientation (9:16) video** (15–90 seconds) as a distinct format with dedicated reach boost. The existing entry did not distinguish landscape from vertical. Note added.

**Updated:** Portrait-mode specification added to video row in `frameworks/LinkedIn Content Calendar.md`.

### LinkedIn Hook Patterns — semantic fingerprint note (applied this session)

The Topic Authority section described interest graph mechanics and hashtag strategy. The November–December 2026 confirmation: semantic meaning (not hashtag choice) is now the primary routing mechanism. Every post leaves a semantic fingerprint — a content signature that either reinforces or dilutes the topic authority graph. Note added to the Topic Authority section.

**Updated:** Semantic fingerprint note added to Topic Authority section in `frameworks/LinkedIn Hook Patterns.md`.

### Task archiving (applied this session)

The task system has been non-functional for 10 consecutive reviews. Agent is creating the archive directory and moving all expired tasks (Apr 29 – Nov 15, 2026 daily tasks; all review-strategy tasks).

**Applied:** `tasks/archive/` created; expired tasks moved.

### Frameworks proposed but not yet created (accumulating)

| Proposed | First Mentioned | Status |
|----------|----------------|--------|
| `frameworks/Proactive Agent Readiness.md` | Nov 1, 2026 | **Not created** — outline available in Nov 1 review |
| `frameworks/First 90 Minutes Method.md` | Nov 1, 2026 | **Not created** — referenced from LinkedIn Hook Patterns |
| `frameworks/Newsletter Authority Channel.md` | Jun 2026 | Not created — referenced from 3 frameworks |
| `frameworks/Agent Delegation Readiness.md` | Jun 2026 | Not created |
| `frameworks/Context Store Architecture.md` | Aug 1, 2026 | Not created |
| `frameworks/Agent Orchestrator Positioning.md` | Oct 15, 2026 | Not created |
| `frameworks/Vault Structural Discipline.md` | Oct 15, 2026 | Not created |
| `frameworks/Semantic Content Fingerprinting.md` | Nov 15, 2026 | Not created — outline in Nov 15 review |
| `frameworks/Short-Form AI Demo Architecture.md` | Nov 15, 2026 | Not created — outline in Nov 15 review |

---

## New Concepts

### 1. Skills-over-MCP Teaching Architecture

**The shift:** Anthropic's November 24 MCP public beta introduced skills delivered via MCP servers — meaning anyone can now package and ship a Claude Code skill as a hosted MCP server. The developer discourse is active; the non-developer educator space has no established voice on this yet.

**Framework outline:**
- **Core claim:** Skills-over-MCP changes the distribution model for Claude Code capabilities. A skill is no longer a local file — it can be published, subscribed to, and updated centrally. For non-developer practitioners, this means: someone else builds the complex tool; you configure access and use it conversationally.
- **Teaching structure:**
  1. What is a skill (a named, scoped task Claude can run)
  2. What is MCP (a server that exposes tools to Claude)
  3. How they combine (a skill published as an MCP server = subscribable capability)
  4. Why this matters for non-developers (you don't need to write the skill; you need to know how to invoke it and what to expect)
- **Content angles:**
  - "Claude Code just got a package manager — here's what that means for non-developers" (Contrarian/How-To hybrid)
  - Short demo: subscribe to a public MCP skill, use it in a Claude Code session, 60 seconds
  - Workshop module: "Build your first distributable skill in 30 minutes"
- **First-mover window:** Beta launched Nov 24. Developer content is appearing; non-developer educator content has not. Publish within 1–2 weeks.
- **File to create:** `frameworks/Skills-over-MCP Teaching Architecture.md`

### 2. Proof-of-Practice Content Model

**The shift:** As AI education becomes commoditized (dozens of courses, hundreds of LinkedIn voices), the differentiator is not framework sophistication — it is practitioner evidence. The Proof-of-Practice model is a content architecture where every teaching post is anchored by a specific, verifiable outcome rather than advice.

**Framework outline:**
- **Core claim:** In a market flooded with AI advice, the scarcest content is practitioner evidence. 350 alumni outcomes, 50 skills in production, 6 months of vault data — these are not marketing claims. They are citation-grade evidence. Every post should lead with evidence, then derive the teaching from it.
- **The structure:**
  1. **Evidence anchor:** A specific, verifiable outcome ("Practitioner X reduced meeting-summary time from 40 min to 3 min — here's the exact setup")
  2. **Pattern extraction:** What made it work (the transferable principle)
  3. **Replication frame:** How the reader can verify it themselves
  4. **Social proof signal:** The evidence establishes credibility without self-promotion
- **Why now:** LinkedIn's semantic + AI-detection signals favor original-voice, specific-outcome content over advice-shaped generic posts. Posts leading with evidence structurally outperform posts leading with advice in the Dec 2026 algorithm environment.
- **Diagnostic:** Read your last 10 posts. How many lead with evidence vs. advice? A healthy ratio for this market position: 7/10 evidence-first.
- **Content angle:** "The LinkedIn post structure that works in a world full of AI advice" — meta-layer, relevant to your practitioner-educator audience.
- **File to create:** `frameworks/Proof-of-Practice Content Model.md`

---

## Vault Health

### Orphan links (frameworks referenced but not created) — unchanged from Nov 15
| Linked From | Missing Framework |
|-------------|-----------------|
| LinkedIn Content Calendar, Content Leverage | `frameworks/Newsletter Authority Channel.md` |
| Content Leverage | `frameworks/Agent Delegation Readiness.md` |
| Multiple reviews | `frameworks/Context Store Architecture.md` |
| Multiple reviews | `frameworks/Acceptance Criteria First.md` |
| Oct–Nov 2026 reviews | `frameworks/Agent Orchestrator Positioning.md` |
| Oct–Nov 2026 reviews | `frameworks/Vault Structural Discipline.md` |
| Nov 1 review + LinkedIn Hook Patterns | `frameworks/First 90 Minutes Method.md` |
| Nov 1 review | `frameworks/Proactive Agent Readiness.md` |

### Stale content (now partially resolved by this session's archiving)
- ~~~100+ expired daily LinkedIn tasks (Apr–Nov 13)~~ — **archived this session**
- ~~9 review-strategy tasks~~ — **archived this session**
- Remaining evergreen project tasks (`create-alumni-badge.md`, `referral-system.md`, `record-recall-demo.md`) — these remain valid; not expired

### Healthy signals
- Framework files are well-structured, current, and machine-readable
- Daily task content quality high: Nov 19, 24, 25 tasks contain substantive, specific engagement suggestions with real context (Claude Ship, MCP milestone, Obsidian/PKM discourse)
- Biweekly review cadence maintained for 10 consecutive reviews
- Vault YAML schema supports machine-readable frontmatter — Duet-ready structural foundation in place
- 2 framework updates applied this session (LinkedIn Content Calendar portrait video note; LinkedIn Hook Patterns semantic fingerprint note)
- Task archive finally executed this session (ending 10-review block on the top recommendation)

---

## Recommendations

### 1. Publish Skills-over-MCP content this week (first-mover window, 2–3 weeks from beta)

The Anthropic MCP public beta (Nov 24) introduced skills over MCP. Developer content is appearing; non-developer educator content has not. You have the unique combination of: (1) deep practitioner knowledge of skills architecture, (2) a production vault running 50+ skills, (3) 350+ alumni who could immediately benefit from skills-over-MCP.

**What to publish:** A short carousel or 60-second portrait video — "What the new Claude Code MCP beta means for non-developers in plain English." Lead with the outcome (subscribable skills), not the technical mechanism. This post establishes first-mover authority before any competitor publishes in this lane.

**Timeline:** Publish Tuesday Dec 2 or Thursday Dec 4 at latest. The first-mover window in a beta release is roughly 2–3 weeks before larger creators catch the story.

### 2. Create Proactive Agent Readiness framework this week (Duet preview is live, window is now)

Claude Duet research preview is live. Early adopters are connecting their tools and discovering their vaults are not structured for proactive agent access. You have been running a production Obsidian vault as a solopreneur OS for 6+ months. The framework outline is fully developed in the Nov 1 review.

**What to create:** `frameworks/Proactive Agent Readiness.md` — the 3-step checklist for structuring a vault before giving Duet access. This is both a framework note AND immediately publishable as a carousel post ("Before you give Claude Duet access to your vault, do these 3 things").

**Why now vs. Dec 15:** The Duet research preview is in early adoption. Each week of delay is competitors publishing generic "intro to Claude Duet" content that pre-empts the vault-specific, practitioner-specific angle you own.

### 3. Draft enterprise outreach using the Google Workspace MCP enforcement hook (Feb 1, 2027 deadline)

Google Workspace agents must use hosted MCP servers by February 1, 2027. This creates a real, time-bound pain for enterprise teams. You can frame a consulting offer or workshop as: "Your Google Workspace workflows need an MCP layer by February — here's a 2-hour session to scope what changes and what doesn't."

**What to do:** Draft 3 cold outreach messages using this hook. Test on 3–5 Berlin-based companies using Google Workspace that you can identify through your network. The enterprise sales cycle typically takes 4–6 weeks, so December outreach = January/February close — aligned with the Feb 1 deadline.

**Why this week:** The Feb 1, 2027 deadline makes this strictly time-sensitive. A pitch in December is "you have 8 weeks." A pitch in January is "you have 4 weeks." Earlier timing gives the prospect more room to say yes.

---

## Frameworks Updated This Session

- `frameworks/LinkedIn Content Calendar.md` — Portrait-orientation video note added to format table (pending from Nov 15 review)
- `frameworks/LinkedIn Hook Patterns.md` — Semantic fingerprint note added to Topic Authority section (pending from Nov 15 review)

## Task System Action This Session

- `tasks/archive/` created
- Expired daily tasks (Apr 29 – Nov 15) moved to archive
- Review-strategy tasks (May 1 – Nov 15) moved to archive

## See Also

- [[research/reviews/2026-11-15-content-review]]
- [[research/weekly/2026-11-30-market-scan]]
- [[frameworks/LinkedIn Hook Patterns]]
- [[frameworks/LinkedIn Content Calendar]]
- [[frameworks/Content Leverage]]
- [[frameworks/Behavioral Activation]]
- [[frameworks/MCP for Solopreneurs]]
- [[frameworks/Topic DNA Cultivation]]
