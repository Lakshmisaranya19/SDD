# 12. From Storm to Design – Summary

## 1. Purpose of the Chapter

This chapter demonstrates how a team moves from the discoveries made during Event Storming into a structured Event Model using prooph board.

The team conducts a three-hour working session to model the Kennel Management process for the Shelter Flow application.

The objective is not to learn every feature of prooph board. It is to build an actual model collaboratively and understand how AI assistance can support the process.

## 2. Preparing for the Design Session

The team chooses **Kennel Management** as its starting point.

During the earlier Event Storming workshop, they discovered that the Occupancy Board depends on information about the shelter's physical infrastructure.

Before the system can show which kennels are occupied, it must know:

- Which kennels exist.
- How they are organized.
- What distinguishes one kennel from another.

Kennel Management is selected because it is a manageable process that connects to something the team already understands: the Occupancy Board.

Chris has also connected an AI agent to prooph board through MCP and installed these skills:

- Event Modeling
- Navigation
- HTML Wireframe
- Example Data
- Scenarios

## 3. Start with an Event

The team begins by creating the first event in the Kennel Setup process:

**Kennel Added**

They organize the model using three concepts:

| Concept | Purpose |
|---|---|
| Context | Groups related concepts into a software module |
| Chapter | Describes an individual process with one outcome |
| Lane | Separates user roles, system responsibilities and information flow |

If a decision produces alternative outcomes, the corresponding branch can be represented in a subchapter starting at that decision.

### Building the first model

The team creates:

- Context: Kennel Management
- Chapter: Kennel Setup
- Event: Kennel Added
- UI: Kennel Form
- User Role: Shelter Admin (an assumption to be confirmed with Sarah)
- Command: Add Kennel

The command describes the request sent by the user to the system. The team adds the information that needs to be supplied about a kennel, using properties discovered during the earlier workshop.

```mermaid
flowchart TD
    A["Shelter Admin"] --> B["Kennel Form UI"]
    B --> C["Add Kennel Command"]
    C --> D["Kennel Added Event"]
```

At this point, the model connects the user interaction, the role, the command and the expected business outcome.

## 4. Let the AI Agent Build a Wireframe

Chris selects the Kennel Form UI element and copies its deep link.

He provides that link to the AI agent.

The agent uses:

- **MCP:** To access prooph board.
- **Navigation Skill:** To follow the deep link and locate the relevant model element.
- **HTML Wireframe Skill:** To generate an HTML wireframe.

The agent also reads the connected Add Kennel command to understand what information the form needs to collect.

```mermaid
flowchart TD
    A["Kennel Form UI element"] --> B["Deep link provided to AI agent"]
    B --> C["MCP accesses prooph board"]
    C --> D["Navigation Skill locates element"]
    D --> E["Agent reads related command"]
    E --> F["HTML Wireframe Skill"]
    F --> G["HTML wireframe generated"]
    G --> H["Team reviews and corrects"]
```

The generated wireframe is basic. It does not follow a polished design system.

That is acceptable because the immediate goal is to make the interaction tangible enough for the team to discuss and validate.

**Important:** The AI agent does not know whether the collected information is complete or whether the fields reflect the actual business process. Human review is necessary.

## 5. Behavior by Example – Given-When-Then Scenarios

After creating the UI and command, the team needs to describe the expected behavior.

Chris asks the agent to generate Given-When-Then scenarios for Add Kennel.

The Scenarios Skill helps the agent:

- Generate scenarios in the expected format.
- Add them to the relevant slice details in the model.

The team reviews the scenarios together.

Questions include:

- What happens when the Shelter Admin submits valid information?
- What happens when required information is missing?
- Should the system reject the request?
- What error should the user see?

The team corrects the generated scenarios and checks both successful and unsuccessful paths.

**Key point:** AI can help formulate scenarios, but it cannot decide what the business expects. That responsibility remains with the team.

## 6. Write Slices and Read Slices

The team now has its first Write Slice.

### Write Slice

A Write Slice describes how a user provides information through a UI, the system receives a command, and an event is produced when the request is accepted.

It also includes scenarios describing the expected behavior.

```mermaid
flowchart LR
    A["User"] --> B["UI"]
    B --> C["Command"]
    C --> D["Event"]
    D --> E["Given-When-Then Scenarios"]
```

### Read Slice

The team next wants to display the kennels known to the system.

They create:

- UI: Kennel Overview
- Information: Kennel List

The Kennel List describes the information required by the Kennel Overview screen.

The team then uses the Example Data Skill to generate sample data in YAML format inside the information element's Markdown content.

The example makes the meaning of the properties clearer and helps the team discuss whether the information structure is correct.

```mermaid
flowchart TD
    A["System provides information"] --> B["Kennel List"]
    B --> C["Kennel Overview UI"]
    C --> D["Display kennels"]
```

The team has now designed a Read Slice.

## 7. Extending the Kennel Setup Process

The team continues using the same approach to model:

1. Add Kennel
2. Kennel Overview
3. Edit Kennel
4. Delete Kennel

The agent helps draft wireframes and scenarios. The team reviews the generated results and fills in missing details.

The chapter now contains the basic process for setting up and maintaining the shelter's kennel infrastructure.

## 8. The Unexpected Question – A Hot Spot

During the Delete Kennel scenarios, the team discovers an important unanswered question.

**What happens if the kennel is currently occupied?**

A kennel represents a physical space, not merely a database record. Removing an occupied kennel could affect the animal staying there.

The team does not invent an answer.

Instead, they mark the question as a Hot Spot in prooph board and plan to discuss it with Sarah, the domain expert.

This is an important example of how a model makes uncertainty visible.

The question is also more specific now: the team can show Sarah the deletion process and ask what should happen when someone tries to remove an occupied kennel.

```mermaid
flowchart TD
    A["Model Delete Kennel"] --> B["Consider occupied kennel"]
    B --> C["Business rule is unknown"]
    C --> D["Create Hot Spot"]
    D --> E["Discuss with Sarah"]
    E --> F["Clarify and update model"]
```

## 9. What the Team Achieves in Three Hours

The Kennel Setup chapter now contains:

- Add Kennel
- Kennel Overview
- Edit Kennel
- Delete Kennel
- UI elements
- Commands
- Events
- Information
- Given-When-Then scenarios
- An unresolved Hot Spot about occupied kennel removal

The team also receives a brief introduction to reusable HTML snippets, work items and the first steps of translating a chapter into source code.

However, the implementation workflow is not explored in detail in this session.

The team leaves with a model they created themselves, which they can take back to Sarah for review and improvement.

## 10. Important Takeaways

1. Start the Design phase with a concrete business outcome discovered during Event Storming.
2. Organize related concepts using contexts and individual processes using chapters.
3. Use lanes to distinguish user roles, system responsibilities and information flow.
4. Connect UI, commands and events to describe Write Slices.
5. Connect UI and information to describe Read Slices.
6. Use AI agents to generate draft wireframes, example data and scenarios.
7. Use skills to guide the agent in performing specific tasks.
8. Review and correct AI-generated artifacts with the team.
9. Include unsuccessful scenarios, not just successful ones.
10. Record unanswered business rules as Hot Spots instead of inventing answers.

## Central Takeaway

**The Design phase turns discoveries from Event Storming into a structured Event Model. AI can accelerate the creation of supporting artifacts, but the team remains responsible for the correctness of the model and the business rules it describes.**

The result is not necessarily a model with every question answered. It is a model that makes clear what the team understands, what it has specified and what still needs investigation.

## Source

[The Living Specification – Chapter 12: From Storm to Design](https://book.prooph-board.com/design/from-storm-to-design.html)