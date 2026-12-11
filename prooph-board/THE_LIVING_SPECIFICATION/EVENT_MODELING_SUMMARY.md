# Event Modeling -- Visual Summary

**Suggested file name:** `EVENT_MODELING_SUMMARY.md`

**Source:** [Event Modeling: What is it? -- Adam
Dymitruk](https://eventmodeling.org/posts/what-is-event-modeling/)

## 1. What is Event Modeling?

Event Modeling is a visual way to describe how information moves through
a system over time.

It connects: - What users see and do - What the system is asked to do -
What facts the system records - What information is shown afterward -
How the system interacts with external systems

The model follows a timeline from left to right and traces information
from its source to its destination.

## 2. The Core Building Blocks

``` mermaid
flowchart TD
    UI["Wireframes / Mockups<br/>What users see"]
    CMD["Command<br/>What someone wants the system to do"]
    EVT["Event<br/>A fact that successfully happened"]
    VIEW["View / Read Model<br/>What the system shows from recorded facts"]

    UI -->|"User action"| CMD
    CMD -->|"If successful"| EVT
    EVT -->|"Updates information"| VIEW
    VIEW -->|"Displayed to user"| UI
```

  -----------------------------------------------------------------------
  Building block          Meaning                 Hotel example
  ----------------------- ----------------------- -----------------------
  Command                 Intention to change     `Book Room`
                          system state            

  Event                   Fact that has happened  `Room Booked`

  View / Read Model       Information shown from  Room availability
                          recorded facts          calendar

  Wireframe / Mockup      Screen where users      Room booking screen
                          interact with the       
                          system                  
  -----------------------------------------------------------------------

**Remember:** `Book Room` is a command (intention). `Room Booked` is an
event (successful fact).

## 3. Hotel Booking Example

``` mermaid
flowchart TD
    A["Guest opens booking screen"]
    B["Selects room and dates"]
    C["Book Room<br/>(Command)"]
    D{"Can the booking succeed?"}
    E["Room Booked<br/>(Event stored)"]
    F["Availability calendar updated<br/>(View)"]
    G["Booking not completed"]

    A --> B --> C --> D
    D -->|"Yes"| E --> F
    D -->|"No"| G
```

The command's prerequisites and outcomes can be specified using
**Given--When--Then**.

``` gherkin
Given the guest is registered and has added a payment method
When the guest tries to book a room
Then a room is booked
```

A view is passive: it reflects events already stored; it does not reject
an event after it has been recorded.

## 4. Two Integration Patterns

The article describes two patterns for communication with external
systems.

``` mermaid
flowchart LR
    subgraph Translation["1. Translation – information coming in"]
        EXT["External information<br/>GPS coordinates"]
        TR["Translate into business meaning"]
        BUS["Business events<br/>Guest Left Hotel"]
        EXT --> TR --> BUS
    end

    subgraph Automation["2. Automation – information going out"]
        TASK["Todo / task to perform"]
        PROC["Processor"]
        SERVICE["External service<br/>Payment processor"]
        RESP["External response"]
        EVT["Translate response<br/>into an internal event"]
        TASK --> PROC --> SERVICE --> RESP --> EVT
    end
```

-   **Translation:** Convert information from an external system into
    terms meaningful to our system.
-   **Automation:** Use a processor/task list to communicate with an
    external service; translate its response into an event.

The implementation may use queues, reactive or real-time mechanisms, or
even manual tasks.

## 5. The 7 Steps of an Event Modeling Workshop

``` mermaid
flowchart TD
    S1["1. Brainstorming<br/>Identify possible state-changing events"]
    S2["2. The Plot<br/>Arrange events into a plausible timeline"]
    S3["3. The Storyboard<br/>Add wireframes and user swimlanes"]
    S4["4. Identify Inputs<br/>Connect UI actions to commands"]
    S5["5. Identify Outputs<br/>Connect events to views"]
    S6["6. Apply Conway's Law<br/>Organize events into autonomous parts / swimlanes"]
    S7["7. Elaborate Scenarios<br/>Write Given–When–Then or Given–Then"]
    DONE["Complete Event Model"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> DONE
```

  -----------------------------------------------------------------------
  Step                                Main activity
  ----------------------------------- -----------------------------------
  1\. Brainstorming                   Identify events. Focus on facts
                                      that change system state.

  2\. The Plot                        Arrange events into a plausible
                                      sequence over time.

  3\. The Storyboard                  Add wireframes/mockups and show
                                      users or systems in swimlanes.

  4\. Identify Inputs                 Link user actions to commands that
                                      cause events.

  5\. Identify Outputs                Link stored events to views/read
                                      models.

  6\. Apply Conway's Law              Organize events into autonomous
                                      parts that separate teams can own.

  7\. Elaborate Scenarios             Collaboratively specify each
                                      command or view with
                                      Given--When--Then or Given--Then.
  -----------------------------------------------------------------------

## 6. Completeness Check

``` mermaid
flowchart TD
    A["Every information field"]
    B["Where does it originate?"]
    C["Which event carries it forward?"]
    D["Where is it used or displayed?"]
    E{"Origin and destination accounted for?"}
    F["Model has an information gap"]
    G["Information flow accounted for"]

    A --> B --> C --> D --> E
    E -->|"No"| F
    E -->|"Yes"| G
```

The article's completeness check requires: - Every field to have an
origin and a destination. - Events to carry the information needed to
move it through the workflow.

## 7. What the Model Enables

``` mermaid
flowchart TD
    MODEL["Event Model"]
    A["Small workflow steps"]
    B["Explicit input and output contracts"]
    C["Given–When–Then scenarios"]
    D["Work can be developed in parallel"]
    E["Testing and implementation planning"]
    F["Changes can be traced in the model"]

    MODEL --> A
    MODEL --> B
    MODEL --> C
    A --> D
    B --> D
    C --> E
    MODEL --> F
```

The author argues that explicit contracts between workflow steps help
teams work on steps relatively independently and integrate them later.
The model can also support planning, testing, change management,
security reviews and legacy-system extensions.

## 8. Key Idea

**Event Modeling connects the user experience to the information the
system records and the information it later presents.**

Rather than starting with database tables, classes or frameworks, the
team builds a shared, visual blueprint of the system's behaviour over
time.

## Source

[Event Modeling: What is it? -- Adam
Dymitruk](https://eventmodeling.org/posts/what-is-event-modeling/)
