# Milestones in prooph board — Summary

**Source:** [prooph board Docs – Milestones](https://flow.prooph-board.com/docs/milestones)

---

## Overview

**Milestones** in **prooph board** let you group related slices into larger project goals or deliverables, track time estimates against actual effort, visualize progress on a **Hill Chart**, and preserve historical documentation snapshots upon completion.

- **Single Active Assignment Rule:** Each slice can belong to only **one active milestone** at a time (assigning a slice to a new milestone automatically unassigns it from any previous active milestone). Once a milestone is completed, its slices can be reassigned to future milestones.

---

## 1. Creating, Managing & Assigning Slices

- **Creating a Milestone:** Navigate to **Milestones** in the top menu → click **New Milestone** → enter a name, optional Markdown description, optional deadline, and color → click **Create**.
- **Editing & Completing:** Click the edit icon on a milestone card to update its properties anytime. Once all associated slices are finished, click **Mark as Complete** to move the milestone to the **Completed** tab, release its slices for new assignments, and preserve it for historical tracking.
- **Assigning Slices (Two Ways):**
  1. **Slice Sidebar:** Select a slice, open the **Coordination** tab, and choose from the milestone dropdown.
  2. **Context Menu:** Right-click a slice header and select from the **Assign to Milestone** submenu.

---

## 2. Hill Chart (Discovery vs. Delivery)

Inspired by Basecamp's **ShapeUp** methodology, the **Hill Chart** visualizes where each milestone stands in its lifecycle:

- **Discovery (Left / Uphill Side):** *Figuring things out.* Requirements are still uncertain and slices are mostly in `Draft` or `Planned` status.
- **Delivery (Right / Downhill Side):** *Execution mode.* Unknowns are resolved and slices are moving through `Ready`, `Reviewed`, and `Deployed`.

### Position Calculation Weights
A milestone's position on the hill is calculated from the average status weight of all its assigned slices (updating automatically as slice statuses change):

| Slice Status | Hill Position Weight | Chart Location |
| :--- | :--- | :--- |
| **Blocked** | `-1.0` | Far left (bottom-left) |
| **Draft** | `-0.75` | Uphill (discovery) |
| **Planned** | `-0.25` | Uphill (discovery) |
| **In Progress** | `0.0` | Top of the hill (peak transition) |
| **Ready** | `+0.25` | Downhill (delivery) |
| **Reviewed** | `+0.75` | Downhill (delivery) |
| **Deployed** | `+1.0` | Far right (bottom-right) |

---

## 3. Time Tracking & Deadline Feasibility

Each milestone card aggregates time metrics across all assigned slices:

- **Estimate:** Sum of slice time estimates using flexible units (`30m` = 30 minutes, `2h` = 2 hours, `3d` = 3 × 8-hour workdays, `1w` = 1 × 5-day workweek).
- **Time Spent:** Total actual time logged across the milestone's slices for comparison against estimates.
- **Deadline Feasibility:** For active milestones with deadlines, prooph board evaluates whether remaining incomplete slices (`Draft`, `Planned`, `In Progress`, `Blocked`—excluding completed slices) can finish before the deadline:
  - **`✓ Feasible`:** Sufficient time remains based on current estimates.
  - **`⚠ At Risk`:** Remaining estimated work exceeds available time before the deadline.

---

## 4. Milestone History, Snapshots & Best Practices

- **Automatic Documentation Snapshots:** Clicking **Mark as Complete** captures a point-in-time snapshot of:
  1. The **details** (documentation) of every slice assigned to the milestone.
  2. The **description and details** of every element inside those slices.
- **Best Practices & Automation:** Keep milestones focused on clear deliverables, regularly review Hill Chart movement and `At Risk` feasibility alerts, and integrate milestone tracking via the **REST API & MCP Tools**.
