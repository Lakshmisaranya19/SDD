# Elements Reference in prooph board — Summary

**Source:** [prooph board Docs – Elements Reference](https://flow.prooph-board.com/docs/elements#elements-commands)

---

## Overview

The **Elements Reference** in **prooph board** defines the core building blocks of an event model, along with how comments, attributes, similarity rules, cross-chapter dependencies, and reusable documentation templates work together across a workspace.

---

## 1. Core Element Types

| Element Type | Canvas Color | Typical Lane | Purpose & Naming Conventions |
| :--- | :--- | :--- | :--- |
| **UI Elements** | Light Gray | User Lanes | Represent screens, pages, or dashboards where users interact with the system, initiate commands, and view information. |
| **Commands** | Blue | Information Flow Lane | Represent user- or automation-initiated actions/intents to change system state. Name with **imperative verbs** (e.g., *"Place Order"*, *"Create Account"*). |
| **Events** | Orange | System / Event Lane | Represent immutable facts and state changes resulting from processed commands. Name in the **past tense** (e.g., *"Order Placed"*, *"Payment Processed"*). |
| **Information Elements** | Green | Information Flow Lane | Represent data, read models, or state transformations displayed to users or consumed by automations for decision-making. |
| **Automation Elements** | Pink | User or System Lanes | Represent background jobs, scheduled tasks, microservices, or automated workflows that react to events and trigger commands without human intervention. |
| **Hotspots** | Red | Anywhere (Annotations) | Highlight risks, security/compliance concerns, bottlenecks, or open architectural questions. Do not participate in normal command/event flows; use sparingly for maximum impact. |

---

## 2. Comments & Task Comments

- **Plain Comments:** Markdown-supported discussion notes attached to an element in the details sidebar (showing author name and timestamp). Editing or deleting permanently removes them.
- **Task Comments (`is_task=true`):** Temporary, actionable to-dos pinned directly to an element. Resolving a task removes it from the active comment list while recording an auditable *"Task resolved"* entry in the Activity Log.
- **Agentic Pipelines & `spec-stream`:**
  - Humans or AI agents can pin task comments via the UI, REST API, or MCP tools (`add_element_comment`), execute work, and close tasks via `resolve_task`—maintaining a self-cleaning backlog.
  - Changelog events (e.g., `element-comment-added`, `element-comment-resolved`) can trigger automated agent workflows via **`spec-stream`**, pairing task instructions with documentation templates.

---

## 3. Element Attributes & Similarity Rules

- **Name & Description:** Edited inline via double-click. Text before the first line break sets the **Name**; everything after becomes the **Description** (supporting full Markdown, code blocks, Mermaid diagrams, and live HTML previews).
- **Context:** Scopes elements to a specific domain or system boundary (inherited from the chapter when dragged from the sidebar, or preserved when copied via `Ctrl+drag` / copy-paste).
- **Similarity Matching:** Two elements are treated as **similar** if they share the exact same **Name**, **Element Type**, and **Context** (even if their descriptions differ).
  - *Why it matters:* All similar elements across chapters share a **single unified details documentation**, eliminating duplicate maintenance while allowing process-specific descriptions on individual copies.

---

## 4. Dependency Viewer

Visualizes all upstream sources and downstream targets for an element and its similar copies across the entire workspace.

- **How to Open:** Click the folded **"dog-ear"** branch icon in the top-right corner of an element with copies, or select an element and press **`Alt + D`**.
- **Layout:** Places the focused element in the center, **sources** on the left, and **targets** on the right across three virtual lanes:
  - **Top Lane:** UI & Automation elements
  - **Middle Lane:** Commands & Information elements
  - **Bottom Lane:** Events
- **Navigation:** Pan with scroll, zoom with `Ctrl + Mouse Wheel`, click or use arrow keys + `Enter` to focus any dependency (scrolling the background canvas across chapters), and press `Escape` to close.

---

## 5. Documentation Best Practices & Element Templates

- **Best Practices:**
  - Safely copy elements across chapters rather than drawing messy cross-chapter wires.
  - Put **slice/process-specific context** in the element's inline **Description**, and **shared canonical specs** in the **Details Sidebar**.
  - Document scenarios or user stories at the **Slice** level when multiple elements participate together.
- **Element Templates:**
  - Save standardized documentation structures (e.g., Schemas, Business Rules, API Endpoints) from the formatting toolbar's template icon.
  - **Scopes:** Configure templates as **Personal**, **Workspace**-wide, or **Context**-restricted, and target specific element types.
  - **Updates:** Updating a template affects future applications only; previously applied elements are not overwritten automatically.
