# prooph board Core Concepts at a Glance — Summary

**Source:** [prooph board Docs – Core Concepts at a Glance](https://flow.prooph-board.com/docs/getting-started#getting-started-core-concepts)

---

## Overview

This section of the **prooph board** *Getting Started* documentation introduces the six foundational building blocks used to structure and navigate event models on the canvas.

---

## Building Blocks of an Event Model

| Concept | Role & Purpose |
| :--- | :--- |
| **Workspaces** | Top-level containers for your projects where you organize multiple related event models. |
| **Chapters** | Individual event models housed within a workspace, each representing a specific business or system process. |
| **Elements** | The core units of a model—such as **Commands**, **Events**, **UIs**, Information, Automations, and Hot Spots—that capture actions, facts, and views. |
| **Slices** | Vertical divisions across the canvas that isolate and represent individual steps of a process (e.g., a single write or read operation). |
| **Lanes** | Horizontal tracks across the canvas that separate different actors, user roles, or systems involved in the model. |
| **Connections** | Directional arrows linking elements together to illustrate the flow of data and cause-and-effect relationships. |

---

## How They Fit Together

* **Hierarchy:** **Workspaces** hold **Chapters**, and each **Chapter** is mapped out using **Elements** arranged on a grid.
* **Two-Dimensional Grid:** **Lanes** (horizontal) define *who* or *what* system is acting, while **Slices** (vertical) define *when* each step occurs in sequence.
* **Process Flow:** **Connections** trace how user interactions in **UIs** trigger **Commands**, produce **Events**, and update views across slices.
