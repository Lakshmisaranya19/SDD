# Slice Coordination in prooph board — Summary

**Source:** [prooph board Docs – Slice Coordination](https://flow.prooph-board.com/docs/slice-coordination)

---

## Overview

The **Coordination** tab—located as the third tab in the slice details sidebar when a slice is selected—centralizes project management tools so teams and AI agents can align on ownership, effort, milestones, and discussions directly on each slice.

It is organized into four core sections:
- **Assignee:** Clarifies who is responsible for the slice.
- **Time Tracking:** Logs estimated and actual effort.
- **Milestones:** Groups slices into larger project goals or deliverables.
- **Comments:** Supports team discussions, notes, and resolvable task comments.

---

## 1. Assignee Management

Assign ownership to eligible workspace members (filtered automatically to members with write access to the chapter):

- **Setting an Assignee:** Select a slice → open the **Coordination** tab → choose a team member from the dropdown (saves immediately and syncs to all team members).
- **Quick Assign:** Click **Assign to me** during planning or pickup to claim ownership in one click.
- **Unassigning:** Select **"Unassigned"** from the dropdown or click **Unassign me** to release ownership.

---

## 2. Time Tracking

Optional effort tracking per slice using flexible duration formats, which automatically roll up into milestone-level totals:

| Format | Equivalent Duration |
| :--- | :--- |
| `30m` | 30 minutes |
| `2h` | 2 hours |
| `1.5h` | 1.5 hours (90 minutes) |
| `3d` | 3 days (24 hours, based on 8-hour workdays) |
| `1w` | 1 week (40 hours, based on 5-day workweeks) |

- **Estimate vs. Time Spent:** Enter initial projections in **Estimate** and log actual hours in **Time Spent** as work progresses. Both aggregate at the milestone level to compare planned vs. actual effort for billing, capacity planning, and future estimation accuracy.

---

## 3. Slice Comments & Task Comments

### Plain Comments
- **Adding & Formatting:** In the **Comments** section of the Coordination tab, click **Add Comment**, write in Markdown (headers, bold/italic, fenced code blocks, lists, and links), and click **Save** or press **`Ctrl + Enter`**.
- **Ownership & Audit:** Displays the author's display name and timestamp. Authors can edit or permanently delete only their own comments.

### Task Comments (`is_task=true`)
- **Temporary Pinned To-Dos:** Marking a slice comment as a **task** creates a lightweight, actionable to-do item pinned to the slice for a human teammate or AI agent (e.g., *"Document the acceptance scenarios for this slice"*).
- **Resolving vs. Deleting:** Resolving a task comment removes it from the slice's active comment list (keeping the comment feed clean) while recording an auditable **"Slice task resolved"** event in the Activity Log. Only comments created with `is_task=true` can be resolved; plain comments must be deleted instead.
- **Agentic Pipelines & `spec-stream`:** Slice comments and task comments integrate with automated workflows and `spec-stream` so human developers and AI agents can assign, execute, and close out slice tasks systematically.
