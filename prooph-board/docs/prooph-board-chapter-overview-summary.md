# Chapter Overview in prooph board — Summary

**Source:** [prooph board Docs – Chapter Overview](https://flow.prooph-board.com/docs/chapter-overview)

---

## Overview

The **Chapter Overview** in **prooph board** provides a bird's-eye view of all chapters within a workspace, illustrating how separate event models relate to one another and acting as a central hub for cross-chapter navigation and progress tracking. It is accessed via the **"Chapter Overview"** button in the sidebar or main menu (or the grid icon on mobile).

---

## 1. Two Complementary Views

Users can switch between two views using the header dropdown selector (the selected preference is automatically saved in local storage):

| View | Purpose & Availability |
| :--- | :--- |
| **Timeline View** *(Desktop-only)* | Displays a unified timeline of events mapped across all chapters, helping teams visualize cross-system event flows and identify integration points. |
| **Progress View** *(Desktop & Mobile)* | Provides a dashboard of chapter cards showing slice status distribution at a glance for sprint planning and status reporting. |

---

## 2. Context Boundaries in the Unified Timeline

- **Domain Separation:** Events sharing the exact same name under different **Contexts** (e.g., `"User Registered"` in `"E-Commerce"` vs. `"HR System"`) appear as separate entries on the timeline rather than merging.
- **Similarity Rules:** Element similarity is determined by **both name and context**, allowing teams to reuse standard terminology across distinct domains without timeline conflicts.

---

## 3. Navigation & Reordering Chapters

- **Cross-Chapter Navigation:**
  - Click a chapter bar in the **Timeline View**.
  - Click a chapter card in the **Progress View**.
  - Select a chapter from the sidebar dropdown menu.
- **Reordering Chapters:** In the **Timeline View**, drag chapter labels up or down along the left side to rearrange their sequence. The new order saves automatically and controls chapter ordering across the entire workspace.

---

## 4. Progress Overview Dashboard

### Chapter Cards
Each chapter card displays:
- **Chapter Name**
- **Donut Chart** showing slice status distribution
- **Deployed Percentage** (slices in `"Deployed"` status) centered inside the donut chart
- **Interactive Status Legend** listing slice counts per status

### Slice Status Color Legend

| Status | Color |
| :--- | :--- |
| **Draft** | Gray |
| **Planned** | Amber |
| **In Progress** | Orange |
| **Blocked** | Red |
| **Ready** | Green |
| **Reviewed** | Blue |
| **Deployed** | Violet |

### Interactive Capabilities
- **Click a chart segment or legend item:** Opens a dialog listing all slices in that status (ordered by index) and highlights the segment on hover.
- **Click a chapter card:** Navigates directly to that chapter and closes the overview.
- **Click a slice inside a status dialog:** Jumps straight to that specific slice inside its chapter.

---

## 5. Mobile Support

- **Progress View Only:** Displays responsive single-column chapter cards (Timeline View is desktop-only).
- **Mobile Navigation:** Uses bottom sheets for status dialogs and navigates directly to tapped slices inside their respective chapters.
