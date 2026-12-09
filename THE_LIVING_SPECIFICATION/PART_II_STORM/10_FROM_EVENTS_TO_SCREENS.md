# 10. From Events To Screens – Summary

## 1. Changing Perspective: From Business Events to User Experience

The morning workshop helped the team understand what happens in the animal shelter.

In the afternoon, Kim suggests looking at the same process from another perspective:

- What do users need to see?
- What information do they work with?
- Which screens support their activities?
- How do those screens relate to the events already identified?

The objective is to connect business processes with user interactions.

## 2. The Toast Exercise – Why Sketches Matter

Before designing shelter screens, Kim asks everyone to independently draw how they make toast.

Although everyone understands the task, their drawings differ.

Some include:
- Getting bread.
- Choosing the browning level.
- Using a plate.
- Adding butter or jam.

Others leave these steps out.

**Lesson:** People can hear the same requirement but imagine different workflows.

Rough sketches make those differences visible and give the team something concrete to discuss.

## 3. Fat Marker Sketches

Kim introduces **Fat Marker Sketches**.

These are rough screen sketches using large shapes and broad markers.

Their purpose is to communicate screen structure, not visual design.

They help the team discuss:
- Major screen sections.
- Information placement.
- User interactions.
- Screen responsibilities.

Avoid spending time on colors, spacing, typography or button styling at this stage.

## 4. Connecting Screens to Events

The team starts with the Animal Intake process and creates two initial screens:

1. **Occupancy Board:** Gives shelter staff an overview of animals currently in the shelter and their locations.
2. **Animal Registration Form:** Supports collecting information when an animal arrives.

The screens are placed above their corresponding events on the existing timeline.

```mermaid
flowchart TD
    A["User journey / screen"]
    B["Information displayed"]
    C["Information entered"]
    D["Business event"]

    A --> B
    A --> C
    C --> D
```

The team introduces different sticky-note colors:

| Color | Represents |
|---|---|
| Orange | Business events |
| Pink | Hot Spots / unresolved questions |
| Green | Properties displayed on screens |
| Blue | Data collected through the UI |

The resulting arrangement connects screens, information and events.

## 5. What Sits Behind a Screen?

The Occupancy Board initially appears to be a simple screen showing animals and their locations.

But questions reveal additional business complexity:

- Which kennel is suitable for a particular animal?
- Is the kennel available?
- Can an animal be moved into an occupied kennel?
- How are expected departures handled?
- What information does staff need before assigning a location?

The team discovers that a screen is not simply a collection of fields. It represents business decisions and underlying information requirements.

## 6. The Emerging Vertical Slice

```mermaid
flowchart TD
    A["Screen<br/>Occupancy Board"]
    B["Displayed properties<br/>Animal, species, photo, location, status"]
    C["User input<br/>Select animal, request location change"]
    D["Business rules and decisions<br/>Suitability and kennel availability"]
    E["Business events<br/>Relevant recorded changes"]

    A --> B
    A --> C
    C --> D
    D --> E
```

The model now connects:
- What users see.
- What information the system must provide.
- What information users enter.
- What business decisions are involved.
- Which events represent the resulting changes.

## 7. Important Takeaways

1. Understanding business events alone is not sufficient to understand the complete user experience.
2. User journeys and screens reveal additional business requirements.
3. Different people can interpret the same requirement or screen differently.
4. Rough sketches are useful for discovering differences before detailed UI design begins.
5. Fat Marker Sketches focus on screen structure rather than visual styling.
6. Screens should be connected to the corresponding business events.
7. Displayed information and user-entered information should be explicitly identified.
8. A seemingly simple screen can expose hidden business rules and additional domain concepts.
9. UI exploration can reveal business knowledge that was not discovered during event exploration.

## Central Takeaway

**Events explain what happens in the business. Screens explain how people interact with that business. Connecting both reveals a more complete understanding of the system.**

A screen should not be treated as an isolated UI requirement. Its information, user inputs, underlying decisions and related business events must be understood together.

## Source

[The Living Specification – Chapter 10: From Events To Screens](https://book.prooph-board.com/storm/from-events-to-screens.html)