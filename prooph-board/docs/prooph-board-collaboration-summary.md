# Collaboration in prooph board — Summary

**Source:** [prooph board Docs – Collaboration](https://flow.prooph-board.com/docs/collaboration)

---

## Overview

**prooph board** supports real-time team collaboration on event models, enabling multiple users to work together simultaneously, manage role-based workspace permissions, and share direct links to specific elements or slices.

---

## 1. Inviting Users to Your Workspace

To share a workspace with team members:

1. Click **"Workspaces"** in the main menu and select the target workspace.
2. Open the **"Members"** tab in workspace settings.
3. Click **"Invite Member"**, enter the user's email address, and choose a role (**Admin**, **Editor**, or **Viewer**).
4. Click **"Send Invitation"**.

Once the invitee accepts the email invitation, they gain access according to their assigned role.

---

## 2. Managing Team Access & Roles

Admins can modify roles or remove members at any time from the **Members** section in workspace settings:

| Role | Access Level & Capabilities |
| :--- | :--- |
| **Admin** | Full access to all features, including managing workspace settings and adding, editing, or removing members (including other Admins). |
| **Member / Editor** | Can create, edit, and delete model content, but cannot manage members or workspace settings. |
| **Viewer** | Read-only access to inspect models without making edits. |

> **Best Practice:** Assign **Admin** roles cautiously—since Admins can remove any member (including you), limit Admin access to trusted individuals and audit the member list regularly.

---

## 3. Working Together Effectively

- **Real-Time Syncing:** Edits made by one user appear to collaborators in near real-time, supporting live co-modeling sessions.
- **Naming Conventions:** Establish consistent naming standards across chapters and elements.
- **Rich Documentation:** Use descriptions and detailed notes to clarify complex flows.
- **Progress & Change Tracking:** Use slice statuses to monitor progress and review the **activity log** to track team member changes.
- **Coordination:** Communicate ownership of different model sections and hold regular live alignment sessions to avoid conflicts.

---

## 4. Sharing Elements & Slices with Deep Links

Deep links allow team members to jump directly to a specific element or slice in a model.

### How to Copy a Deep Link
1. Right-click any **element** or **slice** on the canvas.
2. Select **"Copy Link"** from the context menu.
3. Paste the URL into chat messages, issue trackers, emails, or documentation.

### Deep Link Structure
```text
https://your-domain.com/link/{workspaceId}/{chapterId}/{type}/{id}
```
*(where `{type}` is either `element` or `slice`)*

### Behavior & Caveats
- **Automatic Navigation:** Opening a deep link verifies workspace access, loads the workspace and chapter, scrolls to and highlights the target item, and selects elements so their details open in the sidebar.
- **Access & Lifecycle:** Links require existing workspace access (unauthorized users see an access denied message) and break if the referenced chapter or element is deleted.
