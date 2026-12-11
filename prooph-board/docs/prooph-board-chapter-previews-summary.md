# Chapter Previews (Beta) in prooph board — Summary

**Source:** [prooph board Docs – Chapter Previews (Beta)](https://flow.prooph-board.com/docs/chapter-previews)

---

## Overview

**Chapter Previews** *(beta)* displays read-only previews of neighboring chapters belonging to the same **context** directly on the active canvas. This allows teams to see how an individual chapter connects to surrounding processes without leaving their current model.

- **Off by Default:** The canvas remains unchanged in its classic single-chapter view until you explicitly enable the feature.
- **Desktop-Only Feature:** Currently supported on desktop browsers; the mobile canvas is unaffected.

---

## 1. Enabling & Disabling Chapter Previews

1. Open the **Main Menu** on the canvas.
2. Navigate to **Theme** → **Chapter Previews (beta)**.
3. A checkmark appears when enabled; click again to toggle off and immediately restore the classic single-chapter view.

> **Note:** This preference is saved per browser in local storage. If you switch browsers or devices, you will need to enable it there as well.

---

## 2. How Spatial Layout & Ordering Work

When enabled, your **active chapter** stays fully interactive in place while surrounding chapters in the **same context** appear in empty canvas space when you zoom out:

- **Context Scoping:** Only chapters sharing the exact same context are displayed together.
- **Workspace Ordering:** Neighboring chapters follow their workspace sequence. To change which chapters appear before or after the active one, drag chapter labels on the left in **Chapter Overview → Timeline View**.

| Visual Element | Placement & Behavior |
| :--- | :--- |
| **Active Chapter** | Remains centered and fully editable with standard keyboard shortcuts intact. |
| **Sub-Branches** | Positioned **below** the active chapter, aligned directly beneath the slice where the branch begins. Multiple branches near the same slice stack into separate horizontal rows to prevent overlap, and the branching slice is highlighted. |
| **Left Sliver** | A thin strip to the **left** showing the name of the parent chapter (from which this chapter branches) or the preceding chapter in sequence. |
| **Right Previews** | Read-only previews to the **right** displaying subsequent chapters in the same context. |

---

## 3. Automatic Branch Detection Rules

Branches are detected automatically from shared events or automations with no manual configuration required:

- **First-Slice Requirement:** A chapter is recognized as a sub-branch of another chapter only when its **first slice** starts with an **event** (or **automation**) that appears later in the parent chapter.
- **Mid-Chapter Events:** An event placed in a later slice indicates a branching point rather than a chapter's starting point.

---

## 4. Navigating Between Chapters

- **Click-to-Focus:** Clicking any read-only preview or left sliver switches focus to that chapter, making it active and editable while dynamically rearranging neighboring previews around it.
- **Position Memory:** Your previous viewport position is remembered just like standard chapter switching—allowing you to zoom out to inspect the broader process map and click into any neighboring chapter to continue editing.
