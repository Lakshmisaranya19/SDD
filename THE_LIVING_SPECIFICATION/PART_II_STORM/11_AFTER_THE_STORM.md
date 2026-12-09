# 11. After The Storm – Summary

## 1. Reviewing the Workshop Outcome

After the first Event Storming workshop, Leon reviews the photographs of the wall.

The team has created:
- Business events and timelines.
- Questions and Hot Spots.
- Different process branches.
- Rough UI sketches.
- Connections between screens and events.

Leon realizes that the workshop achieved more than collecting information from Sarah. The team explored the business together with her.

## 2. Discoveries from the Workshop

### 2.1 Business assumptions were corrected

The team initially assumed that microchip scanning happened during medical examination.

Sarah clarified that it happens immediately when an animal arrives.

This changed the sequence of the intake process.

### 2.2 New business processes were discovered

Finding an animal's owner through a microchip introduced another process involving:
- Identifying the owner.
- Contacting the owner.
- Handling outdated contact information.
- Managing situations where the owner cannot be reached.

### 2.3 Hot Spots preserved unanswered questions

The team did not need to resolve every question immediately.

Hot Spots allowed them to:
- Record unresolved questions.
- Preserve the context.
- Continue exploring the bigger picture.
- Return to the questions during focused discussions.

## 3. One Screen Can Reveal Many Hidden Assumptions

The Occupancy Board initially looked like a screen displaying animals and their locations.

However, exploring its purpose revealed additional concepts:

- Kennel availability.
- Animal accommodation suitability.
- Animal locations.
- Kennel assignments.
- Expected animal movements.

The screen exposed business rules that were not immediately visible when the team explored events alone.

**Important observation:** Looking at the business through events and looking at it through user interactions reveal different aspects of the domain.

## 4. Events and User Journeys Complement Each Other

```mermaid
flowchart TD
    A["Business Event Exploration"]
    B["Understand what happens"]
    C["User Journey / Screen Exploration"]
    D["Understand how people interact"]
    E["Discover additional information and business rules"]
    F["More complete domain understanding"]

    A --> B
    C --> D
    B --> E
    D --> E
    E --> F
```

Neither perspective should be treated as a replacement for the other.

Together, they reveal a more complete picture.

## 5. A Productive Workshop Does Not Guarantee Successful Implementation

Claire challenges Leon with an important question:

Does a successful workshop mean the team will build better software?

Leon admits that they do not know yet.

They have:
- Better domain understanding.
- A collection of discoveries.
- A starting point for developing the specification.

But they have not yet:
- Built working software from the model.
- Used AI agents to implement from the model.
- Verified whether the approach improves implementation reliability.

The team must test these assumptions through actual development.

## 6. From Workshop to Event Modeling

Leon identifies the next step: getting help to develop the workshop results into an Event Model using prooph board.

He approaches Alex, the creator of prooph board.

The proposed session:

- Half-day remote working session.
- Use Shelter Flow's actual workshop results.
- Develop the first part of the Event Model.
- Learn the modeling conventions and decisions.
- Understand how to continue independently.

The intention is not to outsource the domain understanding or have Alex model the entire product.

**Domain decisions remain with the team and the shelter. Alex helps them express their discoveries through Event Modeling.**

## 7. What Happens Next?

```mermaid
flowchart TD
    A["Event Storming workshop completed"]
    B["Review discoveries and workshop results"]
    C["Identify gaps and unanswered questions"]
    D["Develop the discoveries into an Event Model"]
    E["Get practical guidance from prooph board creator"]
    F["Team continues developing the model"]
    G["Use the model as a foundation for specifications"]
    H["Experiment with AI-assisted implementation"]

    A --> B --> C --> D --> E --> F --> G --> H
```

## 8. Important Takeaways

1. The value of Event Storming lies in collaborative discovery, not simply producing sticky-note diagrams.
2. Domain experts should participate in exploring and correcting the model.
3. Questions and assumptions should become visible.
4. Hot Spots preserve unresolved questions without stopping the larger discussion.
5. Exploring screens can reveal business concepts that event exploration alone may not expose.
6. Events and user journeys provide complementary perspectives.
7. A successful workshop does not prove that implementation will automatically improve.
8. The workshop outcome needs to be developed into a usable Event Model.
9. External guidance can help the team learn modeling conventions, but domain understanding and decisions remain the team's responsibility.
10. The model is intended to become the foundation for specifications and future AI-assisted implementation.

## Central Takeaway

**The workshop helped the team discover the business. The next challenge is turning those discoveries into a structured Event Model that can guide actual software development.**

Event Storming is the beginning of the process, not the final deliverable.

## Source

[The Living Specification – Chapter 11: After The Storm](https://book.prooph-board.com/storm/after-the-storm.html)