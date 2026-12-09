# 8. The Kick-off – Summary

## 1. Project Kick-off

Leon assembles a small team for the Shelter Flow project.

The team will:
- Build software for animal shelters.
- Experiment with Spec-Driven Development.
- Explore Event Modeling.
- Investigate how AI agents can use the resulting model to implement software.

The experiment is planned for three months, with everyone contributing half their time.

At the end, the team will evaluate what they built and learned. The objective is to experiment honestly, including learning what does not work.

## 2. The Proposed Development Approach

Leon introduces four stages:

```mermaid
flowchart LR
    A["STORM<br/>Explore the business"] --> B["DESIGN<br/>Decide what software should do"]
    B --> C["VALIDATE<br/>Check whether the ideas make sense"]
    C --> D["BUILD<br/>Create working software"]
    D -.-> A
```

| Stage | Purpose |
|---|---|
| Storm | Understand the business collaboratively. |
| Design | Work out the intended software behaviour. |
| Validate | Check whether the model and intended behaviour make sense. |
| Build | Turn the specification into working software. |

The sequence is a starting point, not a rigid process. Real work may move back and forth between stages.

## 3. The Model as the Specification

The intention is to make the collaborative model the primary specification used by AI agents.

Instead of giving agents isolated tickets and expecting them to guess the surrounding context, the model should provide:

- Business context
- Expected behaviour
- Relationships between workflows
- Decisions already made
- Relevant user interactions

```mermaid
flowchart TD
    A["Collaborative business understanding"] --> B["Shared model"]
    B --> C["Specification with system context"]
    C --> D["AI coding agents"]
    D --> E["Working software"]
    E --> F["Validate actual behaviour"]
    F -->|"Discover gaps or incorrect assumptions"| B
```

## 4. Questions the Team Cannot Answer Yet

The team raises important uncertainties.

| Person / Perspective | Question |
|---|---|
| Mina – Validation | How will the team verify that the implemented software behaves as intended? |
| Kim – Product and UX | How will user journeys and interaction design be represented? |
| Chris – Development | Will agents have enough context to implement complete workflows? |
| Leon – Overall approach | Can the model replace the need for separate documents, and how much information must it contain? |

Leon does not pretend to have all the answers. The team must discover the answers through experimentation.

## 5. Meeting Caramelo

Leon introduces Caramelo's story as an initial way to familiarize the team with the animal shelter domain.

The story includes:
- Medical treatment
- Foster families
- Adoption applications

It is only an introductory story, not a complete Event Model.

## 6. Preparing for the First Workshop

The team arranges a full-day session with Sarah Thompson, the shelter director.

The intention is to understand the actual work from the people performing it rather than designing software based on assumptions.

```mermaid
flowchart TD
    A["Team preparation"] --> B["Understand Caramelo's story"]
    B --> C["Meet Sarah - Shelter Director"]
    C --> D["Collaboratively explore shelter operations"]
    D --> E["Conduct first Event Storming workshop"]
    E --> F["Discover the business before designing software"]
```

## 7. Important Takeaways

1. The project is an experiment, not a predetermined success story.
2. Storm, Design, Validate and Build provide the initial working approach.
3. The shared model is intended to become the specification for AI agents.
4. Validation must cover both the model and the resulting software.
5. User journeys and interaction design must be considered, not just business events.
6. The team should not assume that one model automatically replaces every other artifact.
7. Domain experts must participate in discovering how the business actually works.

## Central Takeaway

**The team starts with a shared understanding of the business, develops that understanding into a model, validates its meaning and eventually uses it to guide implementation.**

The team does not yet know all the answers. Discovering them is part of the experiment.

## Source

[The Living Specification – Chapter 8: The Kick-off](https://book.prooph-board.com/storm/the-kick-off.html)