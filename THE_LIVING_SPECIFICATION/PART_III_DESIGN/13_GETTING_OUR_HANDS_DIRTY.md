# 13. Getting Our Hands Dirty – Summary

## 1. Purpose of the Chapter

This chapter explores how an Event Model created in prooph board can be translated into source code with the help of an AI agent and a code-generation blueprint.

The team uses the Kennel Setup chapter created earlier and experiments with the **Event Model to Code Blueprint**.

The objective is to understand:

- How the Event Model provides context for code generation.
- How a blueprint organizes the generated code.
- How an AI agent can implement behavior using Given-When-Then scenarios.
- What developers still need to decide and implement.

## 2. Understanding the Code Blueprint

Mina and Chris examine the Event Model to Code Blueprint repository.

They discover that:

- It is written in TypeScript.
- It is not a complete application.
- It provides a suggested structure for organizing code.
- Its organization follows the Event Model.

Unlike conventional application structures they are familiar with, the blueprint does not prescribe entities, aggregates, application services or an ORM.

The team decides to experiment with the existing Kennel Setup chapter instead of studying the entire repository.

**Important:** The blueprint is a starting structure, not a mandatory application architecture or a complete software solution.

## 3. Connect the AI Agent to the Model

Chris connects the AI agent to the prooph board workspace.

They open the Kennel Setup chapter and choose the Add Kennel command.

The intention is to let the agent use the Event Model as its context rather than manually explaining all the requirements.

```mermaid
flowchart TD
    A["Kennel Setup Event Model"] --> B["AI Agent connected to prooph board"]
    B --> C["Agent identifies Add Kennel command"]
    C --> D["Invokes code-generation CLI"]
    D --> E["Blueprint generates code structure"]
```

## 4. Generate the Command Structure

Chris asks the agent to generate the Add Kennel command using the code generator.

The generator creates several files and provides the structure needed for the command and its handling.

However, the command handler is initially empty.

This reveals an important distinction:

- The generator knows where the code belongs.
- It creates the required boilerplate.
- It does not automatically know the complete business behavior that must be implemented.

The team now has the structure but still needs to implement the actual behavior.

## 5. Implement Behavior Using the Event Model

The team asks the agent to generate additional elements:

- Kennel Added event.
- Kennel List information.
- A projection case that applies the event.

After generating the required boilerplate, the agent implements the Add Kennel command handler using the Given-When-Then scenarios associated with the corresponding slice in prooph board.

Mina and Chris review the generated implementation together.

```mermaid
flowchart TD
    A["Add Kennel Command"] --> B["Generate command boilerplate"]
    B --> C["Generate Kennel Added Event"]
    C --> D["Generate Kennel List information"]
    D --> E["Generate projection apply function"]
    E --> F["Implement command handler"]
    F --> G["Use Given-When-Then scenarios"]
    G --> H["Human review"]
```

The Event Model now provides more than a high-level description. Its scenarios help guide the implementation.

## 6. Experiment with the CLI Playground

The blueprint includes a CLI playground that allows the team to invoke commands and queries directly from the terminal.

They experiment with:

1. Adding a kennel.
2. Querying the Kennel List.
3. Inspecting the resulting information.

They discover that the experiment can run without setting up a server or database.

The information is stored in the filesystem, making it possible to observe changes without navigating through an application or inspecting a database.

### Understanding the Apply Function

The team examines how the Kennel List is updated.

The event drives the state change through a dedicated `apply` function.

Each information projection has functions responsible for applying relevant events.

This gives the team a clearer understanding of how events update the information presented by the system.

## 7. Experiment with Different Commands

The team continues experimenting by:

- Adding a kennel.
- Changing its name.
- Removing it.
- Running commands.
- Querying information.
- Inspecting the resulting files.

Whenever something behaves unexpectedly, they ask the agent to investigate.

Sometimes the problem comes from an unclear prompt. Other times, the team discovers something in the blueprint that it did not understand earlier.

The experiments help them understand the relationship between the Event Model, generated structure and implementation.

## 8. Event Sourcing vs Non-Event-Sourced Implementation

Alex had previously suggested trying both implementation modes.

The team switches between the two modes and repeats some experiments.

They discover:

| Implementation mode | What happens |
|---|---|
| Event Sourcing | Events are stored. |
| Without Event Sourcing | Events are not stored after being used. |

However, in both approaches, events still drive state changes.

The `apply` functions that update the Kennel List remain essentially the same.

The team realizes that the main difference is whether the events are persisted, not whether events are used to drive the information updates.

```mermaid
flowchart TD
    A["Command accepted"] --> B["Event produced"]
    B --> C["Apply function updates information"]
    B --> D{"Event Sourcing enabled?"}
    D -->|Yes| E["Persist event"]
    D -->|No| F["Do not retain event"]
    C --> G["Updated Read Information"]
```

**Important takeaway:** Using Event Modeling does not require adopting Event Sourcing.

## 9. The Blueprint Is Intentionally Incomplete

As the team explores the repository, they discover comments marked:

`@TODO: Discuss ...`

These comments identify implementation decisions that the blueprint deliberately leaves open.

Examples include:

- Concurrency.
- Error handling.
- Security.
- API structure.
- Authentication and authorization.
- Frontend framework.
- How much implementation responsibility should be given to the AI agent.

The blueprint provides a structure but does not prescribe every technical decision.

The team must discuss and decide these matters before building a larger application.

## 10. Organizing the Frontend Around the Event Model

The team also discusses how the frontend could follow the terminology used in the Event Model.

Mina suggests using React and keeping the frontend simple rather than automatically choosing a framework because it is popular.

They consider using React Query with names such as:

- `useKennelManagementAddKennel(...)`
- `useKennelManagementKennelList()`

The idea is to keep the frontend and API terminology aligned with the Event Model.

This helps developers understand which part of the model a particular UI operation interacts with.

The blueprint provides hints for organizing the frontend but does not mandate a particular frontend framework.

## 11. Additional Documentation in prooph board

The team raises an important question:

Can all implementation details be included in the Event Model itself?

They discover that model elements have a details area where additional documentation can be attached.

Examples of information they consider documenting:

- API details.
- Implementation-relevant validation rules.
- Decisions about how a command is handled.
- Technical constraints required by an AI agent.

This allows the main Event Model to remain readable while providing additional context for implementation.

```mermaid
flowchart TD
    A["Event Model"] --> B["Main process and behavior"]
    A --> C["Additional element documentation"]
    C --> D["API details"]
    C --> E["Validation rules"]
    C --> F["Technical constraints"]
    C --> G["Implementation decisions"]
```

## 12. What the Team Learns

The experiments give the team a starting point for implementation, but they also reveal that several decisions remain unresolved.

They now have three important components:

1. The Event Model, which describes the application behavior and information flow.
2. The Code Blueprint, which provides a suggested implementation structure.
3. The AI Agent, which can use the model and assist with code generation and implementation.

However, these components alone do not determine how the complete application should be built.

The team still needs to establish its architecture, conventions, technical decisions and expectations for AI-assisted implementation.

## 13. Important Takeaways

1. An Event Model can provide structured context for code generation.
2. A code-generation blueprint provides a starting structure, not a complete application.
3. Code generation can create boilerplate, but business behavior still needs implementation.
4. Given-When-Then scenarios can guide an AI agent when implementing command handlers.
5. The CLI playground allows commands and queries to be experimented with without setting up a complete application environment.
6. Events can drive state changes even when Event Sourcing is not used.
7. Event Modeling does not mandate a particular architecture or frontend framework.
8. Technical decisions such as security, concurrency and error handling must still be addressed.
9. Additional implementation documentation can be attached to model elements without overcrowding the main model.
10. Developers must review AI-generated code and establish the conventions that govern implementation.

## Central Takeaway

**The Event Model can become a useful source of context for AI-assisted implementation, but code generation is only a starting point. A blueprint provides structure, scenarios guide behavior, and developers remain responsible for technical decisions and implementation quality.**

The team has demonstrated how modelling can connect to code generation, but it has not yet established the complete implementation approach for Shelter Flow.

## Source

[The Living Specification – Chapter 13: Getting Our Hands Dirty](https://book.prooph-board.com/design/getting-our-hands-dirty.html)