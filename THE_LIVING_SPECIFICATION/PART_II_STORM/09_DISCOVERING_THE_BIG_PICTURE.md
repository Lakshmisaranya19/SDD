# 9. Discovering the Big Picture – Summary

## 1. First Event Storming Workshop

The team meets Sarah Thompson, the animal shelter director, to understand the complete shelter domain.

The objective is to discover what happens throughout an animal's journey in the shelter, rather than immediately concentrating on software requirements.

Leon facilitates the workshop, with Kim supporting him.

## 2. Start with Business Events

The team begins by writing events on orange sticky notes.

**Workshop rule:**

- One event per sticky note.
- Write events in the past tense.
- Capture facts that have happened.
- Do not worry about sequence initially.
- Duplicates are acceptable.
- Arrange and refine the events together later.

Examples:

- Animal Arrived At Shelter
- Medical Treatment Done
- Microchip Scanned

The facilitator deliberately avoids introducing too many modeling concepts at the beginning.

## 3. Discovering the Actual Process

```mermaid
flowchart TD
    A["Everyone writes down events"] --> B["Place events on the wall"]
    B --> C["Discuss and arrange events"]
    C --> D["Ask domain expert questions"]
    D --> E["Discover missing steps and assumptions"]
    E --> F["Correct and rearrange events"]
    F --> G["Continue building the big picture"]
```

The team initially makes an assumption that the microchip is scanned during the medical examination.

Sarah clarifies that:

- The microchip is scanned immediately when an animal arrives.
- It is part of the intake process.
- It helps identify the animal and potentially contact its owner.
- It does not require a veterinarian.

The team moves `Microchip Scanned` earlier in the timeline.

**Important observation:** A reasonable assumption can still be wrong. Making it visible allows the domain expert to correct it.

## 4. Discovering New Business Branches

The microchip scan introduces another possible process.

What happens if the animal has a registered owner?

The team identifies questions such as:

- How is the owner contacted?
- What if the contact details are outdated?
- What if nobody answers?
- How long does the shelter continue trying?

These questions open up another branch of the business process.

## 5. Hot Spots – Handling Unanswered Questions

The discussion becomes too detailed for the current big-picture session.

Instead of stopping the entire workshop, Leon introduces **Hot Spots**.

\<box border radius="lg" padding={3} gap={2}>   \<row align=center gap={2}>     \<badge color="warning">Hot Spot\</badge>     \*\*An unresolved question or topic\*\*   \</row>   Examples:   - What happens if the owner cannot be contacted?   - What happens to the animal while the shelter is contacting the owner?   - Are there alternative intake processes?

The question stays visible on the wall and can be revisited later.
\</box>

```mermaid
flowchart TD
    A["Question emerges"] --> B{"Can it be resolved without losing focus?"}
    B -->|"Yes"| C["Discuss and update the model"]
    B -->|"No"| D["Mark it as a Hot Spot"]
    D --> E["Continue exploring the big picture"]
    E --> F["Return to the Hot Spot in a focused session"]
```

Hot Spots prevent the team from getting stuck on one unresolved detail.

## 6. Collaborative Discovery

As the workshop progresses:

- Team members become more engaged.
- Sarah stops being merely a person answering questions and becomes an active participant.
- Developers and analysts challenge their assumptions.
- Missing steps become visible.
- The model evolves through discussion.

The wall gradually becomes a shared story of the shelter's operations.

## 7. Walking the Story

After approximately three hours, Leon asks Mina to walk through the complete sequence.

She starts at the beginning and explains each event and branch.

During this exercise:

- Sarah confirms and corrects details.
- Missing information becomes visible.
- Additional questions emerge.
- New Hot Spots are recorded.

This is a practical way to check whether the team can explain the discovered process as a coherent story.

## 8. Workshop Flow

```mermaid
flowchart TD
    A["Start with a blank wall"] --> B["Brainstorm business events"]
    B --> C["Arrange events into a timeline"]
    C --> D["Collaborate with the domain expert"]
    D --> E["Challenge assumptions"]
    E --> F["Discover branches and exceptions"]
    F --> G["Mark unresolved topics as Hot Spots"]
    G --> H["Walk through the complete story"]
    H --> I["Identify remaining knowledge gaps"]
```

## 9. Important Takeaways

1. Start Event Storming with business events rather than technical design.
2. Capture one event per sticky note.
3. Use past-tense descriptions for events.
4. Do not introduce unnecessary modeling concepts before the group needs them.
5. Let domain experts actively participate in building the model.
6. Challenge assumptions rather than silently accepting them.
7. Use Hot Spots to preserve unanswered questions without interrupting the bigger-picture discussion.
8. Arrange events into a coherent timeline.
9. Walk through the model to identify missing steps and incomplete understanding.
10. The model is a collaborative discovery artifact, not merely a record of information supplied by a domain expert.

## Central Takeaway

**Event Storming begins by making business events visible. Through discussion, questioning, corrections and Hot Spots, the team gradually discovers the actual business process and develops a shared understanding.**

The goal of the first session is not to solve every detail. It is to discover the big picture and make the remaining knowledge gaps visible.

## Source

[The Living Specification – Chapter 9: Discovering the Big Picture](https://book.prooph-board.com/storm/discovering-the-big-picture.html)
