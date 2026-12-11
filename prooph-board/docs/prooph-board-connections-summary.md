# Connections in prooph board — Summary

**Source:** [prooph board Docs – Connections](https://flow.prooph-board.com/docs/connections)

---

## Overview

In **prooph board**, **Connections** define how information flows between elements on the canvas. Through built-in structural constraints, automatic pattern recognition, and per-element arrow overrides, prooph board keeps event models accurate and readable across bounded contexts, desktop views, and mobile screens.

---

## 1. Rules and Constraints

prooph board enforces strict directional rules so connections reflect realistic system behavior:

| Source Element | Target Element | Meaning in the System |
| :--- | :--- | :--- |
| **UI** | **Command** | Users initiate actions. |
| **Command** | **Event** | Actions produce recorded outcomes/facts. |
| **Event** | **Information** | Outcomes update system state or read models. |
| **Event** | **Automation** | Outcomes trigger automated background steps. |
| **Information** | **UI** | Data is displayed to the user. |
| **Information** | **Automation** | Data is evaluated to make automated decisions. |
| **Automation** | **Command** | Automated processes trigger follow-up actions. |

> **Modeling Tip:** Start by mapping the core business flow using **UI → Command → Event**, then add **Information** and **Automation** elements to model data projections and automated workflows.

---

## 2. Controlling Arrow Connections

You can override automatic arrow connections on individual elements via **Right-Click → Arrows**:

- **Arrow Source (`✓` enabled / `✕` disabled):** Controls whether the element can initiate outgoing automatic connections.
- **Arrow Target (`✓` enabled / `✕` disabled):** Controls whether the element can receive incoming automatic connections.

### Common Use Cases
- Excluding specific elements from automatic connection logic.
- Temporarily disabling connections during debugging or documentation.
- Modeling exceptional cases where standard flow rules do not apply.

*(Both settings persist as part of the element's configuration and are recorded in the changelog.)*

---

## 3. Information Lookup (`Dot → Information`)

An **Information Lookup** slice contains an **Information** element not connected to any event (neither in the same slice nor chained from an earlier slice)—indicating pre-existing data, often owned by another bounded context, used for display or decision-making.

- **Automatic Visualization:** Renders a filled circle (**Dot**) inside the system lane matching the Information element's **context**, with a straight upward arrow pointing to the Information element (styled according to the slice's status, e.g., grey dashed for draft, animated green for deployed).
- **Auto-Created System Lane:** Adding or copying an Information element automatically creates a system lane named after its context if one does not already exist (propagating in real time via UI, MCP, or API).

---

## 4. Context Trigger

A **Context Trigger** slice contains a **Command** element not connected to any event—representing an action that triggers a command in an **external bounded context** (such as a `POST` request to a foreign API) whose internal processing and resulting events are outside the current chapter's ownership.

---

## 5. UI Navigation

Sequential read slices containing **UI** elements in the same user-role lane automatically chain UI navigation flows (`A → B` and `B → C` across slices `A`, `B`, and `C`):

- **Desktop Canvas:** Draws directional navigation arrows between consecutive UI elements.
- **Mobile Canvas:** Because only one slice is visible at a time on mobile, prooph board displays a **chevron (`>`) icon** on the peek sliver at the left edge of the current slice's user-role lane cell (matching the UI element's background and foreground colors) to indicate page transition direction.

---

## 6. Common Connection Mistakes to Avoid

- **Do not** connect events directly to other events without an intermediate command or automation.
- **Do not** create circular dependencies that misrepresent real system behavior.
- **Do not** connect UI elements directly to events without an intermediate command.
- **Do not** overcrowd the canvas with unnecessary arrows that obscure the primary business flow.
- **Do not** ignore the logical cause-and-effect sequence—focus on meaningful relationships rather than connecting every element.
