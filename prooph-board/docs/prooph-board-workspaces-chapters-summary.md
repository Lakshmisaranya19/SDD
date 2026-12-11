# Workspaces & Chapters in prooph board — Summary

**Source:** [prooph board Docs – Workspaces & Chapters](https://flow.prooph-board.com/docs/workspaces-chapters#workspaces-chapters-editing-chapters)

---

## Overview

In **prooph board**, **Workspaces** and **Chapters** provide a two-tier organizational structure for event modeling, separating isolated projects and teams at the workspace level while breaking down individual business processes into focused chapters.

---

## 1. Understanding Workspaces

- **Project Containers:** Workspaces act as top-level organizational units that hold multiple event models (chapters) for a specific project, product, client, or business domain.
- **Complete Isolation:** Each workspace is completely isolated from others—elements, settings, and permissions are scoped strictly to that workspace so multiple projects can run concurrently without cross-contamination.

---

## 2. Organizing Chapters & Information Flows

- **Process Breakdown:** Each chapter has its own dedicated canvas representing a single business process or subprocess (e.g., *Order Management*, *Inventory Management*, *Payment Processing*, *User Account Management*).
- **Discovery Chapters:** Creating a dedicated `"Discovery"` chapter lets teams experiment with draft event models safely before moving finalized elements into main chapters.
- **Information Flow Design Principles:**
  - Model one cohesive end-to-end process path per chapter.
  - Minimize cross-chapter dependencies and establish clear boundaries.
  - Explicitly consider how information flows between chapters.

---

## 3. Understanding & Managing Context

**Context** groups related chapters and elements along domain or system boundaries (defaulting to `"App"`).

- **Inheritance & Scoping:** New chapters can define a custom context, which newly dragged sidebar elements automatically inherit.
- **Similarity Checks & Timelines:** Element similarity checks and the unified **Chapter Overview** timeline respect context boundaries—elements sharing the same name under different contexts remain distinct without conflict.
- **Individual Overrides:** You can update an individual element's context in the element details sidebar. Copying elements (`Ctrl+drag` or copy/paste) preserves their original context rather than overwriting it with the target chapter's context.

---

## 4. Editing Chapters & Context Synchronization

Via the **Chapter Edit Dialog** (accessed from the edit icon next to a chapter name in the left sidebar or mobile bottom bar), you can rename a chapter or refactor its context:

- **Automatic Synchronization:** Changing a chapter's context automatically updates all elements inside that chapter whose context matched the chapter's *old* context (treating empty string `""` and `null`/missing context as equivalent). Elements with custom/different contexts remain untouched.
- **Real-Time Propagation:** Synchronized context updates broadcast in real time to all connected team members.
- **Best Practices:** Communicate with your team beforehand, review affected elements prior to changing, choose meaningful domain names (e.g., `"E-Commerce"`, `"HR System"`), and avoid overly frequent context refactoring.

---

## 5. Import & Export Workspace Models

Accessible from the **Settings** tab on the Workspaces page, workspace models can be exported to JSON (`workspace-{name}-{date}.json`) for local backup or version control.

| Category | Details |
| :--- | :--- |
| **Included in Export** | All chapters, lanes, slices, elements, positions, connections, metadata, descriptions, and comments. |
| **Excluded from Export** | Workspace members, permissions, API keys, workspace invitations, and changelog history. |

### Import Modes (Auto-Detected via Workspace ID)

| Mode | Trigger Condition | Behavior & Use Case |
| :--- | :--- | :--- |
| **Restore Mode** | Export file's Workspace ID **matches** the target workspace | Replaces all existing chapters while preserving original IDs and deep links. Used for disaster recovery/backups *(create a backup first to prevent data loss)*. |
| **Copy Mode** | Export file's Workspace ID **differs** from the target workspace | Adds chapters alongside existing ones and generates new IDs with remapped lane/slice references. Used for duplicating workspaces or templates. |

> **Note:** During import, real-time progress is displayed; do not close the import dialog until completion to ensure data integrity.
