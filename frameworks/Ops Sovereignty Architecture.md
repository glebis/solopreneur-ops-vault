---
type: framework
domain: ops
status: active
created: 2027-01-01
tags: [agents, trust, delegation, how-to]
---

# Ops Sovereignty Architecture

> Decide up front what an agent owns and what you own. Otherwise you re-approve everything or authorize nothing.

## The Problem

A scheduled or live agent forces a design decision that a turn-based chat hides: who decides? Without an explicit answer, practitioners land in one of two failure modes:

- **Underused agent:** every output is re-approved, so there is no leverage.
- **Overextended agent:** it takes actions nobody authorized, and trust erodes.

## The Sovereignty Grid

| Decision type | Agent owns | Human owns |
|---|---|---|
| Routine, reversible, pattern-matching | ✓ | — |
| Routine, irreversible (publish, send, delete) | — | ✓ |
| Non-routine, reversible | Proposes | Approves |
| Non-routine, irreversible | — | ✓ |

## Four Questions Before Granting Access

1. What can this agent change that I cannot easily undo?
2. What does "done" look like, in terms I can check?
3. Where does it write its output, so I can review it in one place?
4. What is the trigger for me to take back control?

## Example in This Vault

- Agents write research, review files and daily engagement drafts (routine, reversible).
- The human publishes posts and sends messages (irreversible, outward-facing).
- Framework edits are proposed by the agent in a commit and reviewed afterwards.

## Teaching Use

Works as a saveable carousel (8–10 slides): the grid, the four questions, one worked example.

## See Also

- [[frameworks/Trust Calibration]]
- [[frameworks/5-Level Autonomy]]
- [[frameworks/Inner Outer Loop]]
- [[frameworks/Behavioral Activation]]
