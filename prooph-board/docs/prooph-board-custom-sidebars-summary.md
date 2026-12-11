# Custom Sidebars in prooph board — Summary

**Source:** [prooph board Docs – Custom Sidebars](https://flow.prooph-board.com/docs/custom-sidebars)

---

## Overview

**Custom Sidebars** in **prooph board** let you pin personal Markdown pages, checklists, and interactive plugin tools to the top bar or top menu so they are always one click or one keystroke away across every workspace.

- **Private & User-Scoped:** Belong exclusively to your user account—nobody else can view or edit them, and they follow you across every workspace you open.
- **Full Markdown & Plugin Support:** Supports headings, interactive task lists, tables, Mermaid diagrams, HTML previews, and live **Plugins**.
- **In-Place Editing & Resizing:** Edit content directly inside the panel (just like the Details sidebar) and drag the left edge to resize (width is remembered per device).
- **Side-by-Side Layout:** Opens on the far right alongside the Details, Help, or Milestone sidebar (and the SideBySide sidebar) without closing them on desktop.
- **Limits:** Up to **20 custom sidebars** per user account, with up to **200,000 characters** of content each.

---

## 1. Creating, Managing & Placing Sidebars

1. Click your **avatar** in the top bar and select **Custom Sidebars**.
2. Click **Add Sidebar**, enter a **Title**, pick an **Icon**, and optionally assign a **Shortcut**.
3. Click **Edit** (or double-click the content), write your Markdown, and click **Save**.
4. Drag the sidebar's grip handle between two zones to organize where it appears:
   - **Top Bar Zone:** Displays a quick-access button directly in the top bar (the first three sidebars you create default here).
   - **Top Menu Zone:** Lists the sidebar inside your avatar menu (fourth sidebar onward default here).
   - *Keyboard Reordering:* Focus a grip handle, press `Space`, move with arrow keys, and press `Space` again to drop.
   - *Mobile Behavior:* All custom sidebars appear in the main menu (Top bar zone items listed first), and opening one closes other sidebars.

---

## 2. Keyboard Shortcuts

Each custom sidebar can be toggled open or closed from anywhere (including inside inputs and editors) using a dedicated shortcut:

- **Format:** `Alt` or `Ctrl` / `Cmd` + `Shift` + a letter or digit (e.g., `Alt + Shift + 1` to `9`; uses physical key codes so `Option + letter` on macOS works as well).
- **Restrictions:**
  - `Ctrl + Alt` is disallowed (conflicts with `AltGr` on many keyboard layouts).
  - Plain `Ctrl / Cmd + letter` and shortcuts reserved by prooph board or the browser are rejected.
  - Must not collide with another custom sidebar's shortcut.
  - Shortcuts do nothing while a modal dialog is open.

---

## 3. Editing Directly in the Sidebar

Click **Edit** in a custom sidebar's header (or double-click its content) to edit on the fly:

- **Auto-Save & Cancel:** `Ctrl + S`, clicking **Save**, clicking outside the editor, or closing the sidebar saves changes automatically. Pressing `Esc` discards unsaved edits from the current session.
- **Interactive Task Lists & HTML/Plugin Editor:** Check off task list items directly in rendered view, or press **`Ctrl + E`** inside an `html` or `plugin` block to open the split-pane HTML editor with live preview.
- **Clearing Content:** Empty pages are not saved—leave at least one character or placeholder when clearing a sidebar.

---

## 4. Combining Custom Sidebars with Plugins

Pairing **Custom Sidebars** with **Plugins** creates persistent, always-accessible personal tools that are not tied to any single canvas element—such as:

- A **personal scratchpad or to-do list** that persists items across sessions (`<!-- @permissions storage -->`).
- A **QA or slice review checklist** that stays available as you move from chapter to chapter.
- A **model browser** that lists elements in the current chapter and jumps to them on click (`model.read`).
- A **personal dashboard** summarizing slice statuses and remaining tasks.

> **Important Scope Note:** Because custom sidebars follow your account across *all* workspaces while **HTML Snippets** (`<!-- @import ... -->`) are scoped to a *single* workspace, write plugin code directly inside the custom sidebar rather than relying on workspace-specific `@import` snippets.
