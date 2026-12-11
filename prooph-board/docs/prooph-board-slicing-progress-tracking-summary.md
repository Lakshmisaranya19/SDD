# Slicing & Progress Tracking in prooph board — Summary

**Source:** [prooph board Docs – Slicing & Progress Tracking](https://flow.prooph-board.com/docs/slicing)

---

## Overview

**Slicing** in **prooph board** divides an event model into vertical columns along a timeline representing individual process steps. Placing elements inside specific slices enables teams to plan work incrementally, visualize system evolution over time, and track implementation progress across the software development lifecycle (SDLC).

---

## 1. Understanding Slicing

- **Vertical Process Columns:** Slices appear as vertical columns on the canvas that isolate individual steps of a system flow.
- **Incremental Planning:** Breaks large, complex models into manageable chunks so teams can focus on one slice at a time while preserving visibility of how each step connects to the overall architecture.

---

## 2. Available Slice Statuses

Each slice carries a status indicator showing where that piece of functionality stands in the SDLC:

| Status | Classification & Purpose |
| :--- | :--- |
| **Draft** | *Default status.* Rough ideas and initial concepts during discovery/brainstorming; not yet ready for implementation. |
| **Planned** | Refined and ready in the development backlog for human developers or AI agents to pick up. |
| **In Progress** | Actively being implemented by a developer or AI agent (updated upon starting work to prevent duplicate efforts). |
| **Blocked** | *Special status.* Applied at any stage when work cannot proceed due to dependencies, technical issues, or external factors. |
| **Ready** | Implementation complete and awaiting quality assurance, code review, or testing. |
| **Reviewed** | Passed all quality gates (code review, manual testing, QA) and approved for production deployment. |
| **Deployed** | Successfully deployed to production and live for end users. |

---

## 3. Typical Software Development Workflow

1. **Draft → Planned:** Refine rough ideas into actionable work items ready for implementation.
2. **Planned → In Progress:** A developer or AI agent claims the slice and starts implementation.
3. **In Progress → Ready:** Implementation finishes and enters quality assurance.
4. **Ready → Reviewed → Deployed** *(with formal QA)* **or Ready → Deployed** *(without formal QA)*: Validate through review/testing and release to production.
5. **Blocked (Any Stage):** Flag blockers immediately to surface dependencies, technical decisions, or external issues requiring attention.

---

## 4. Coordinating Human Developers & AI Agents

- **Clear Handoff Signals:**
  - **Draft** slices indicate early exploration—AI agents should **not** attempt to implement them.
  - **Planned** slices act as an explicit queue ready for pickup by either human engineers or AI agents.
  - **In Progress** signals active ownership so collaborators and agents avoid duplicate work.
- **Visual Indicators & Coordination:** Status indicators on slices give immediate visual feedback across the canvas and feed directly into workspace progress dashboards, milestones, and slice coordination workflows.
