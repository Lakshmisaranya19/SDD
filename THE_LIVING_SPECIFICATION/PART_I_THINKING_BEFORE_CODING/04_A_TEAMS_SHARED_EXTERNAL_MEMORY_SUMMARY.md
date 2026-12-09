# 4. A Team's Shared External Memory – Summary

## 1. Background and Context

1. The author continues the story of the fashion manufacturing company's legacy ERP modernization and SAP migration project.
2. The team had already introduced Event Storming to build a shared understanding of business processes.
3. However, a new challenge emerged: **understanding the system was only half the problem; maintaining that understanding as reality changed was equally important.**
4. The customer master data migration involved:
   - Transforming data between the legacy ERP and SAP.
   - Integrating with SAP.
   - Exposing APIs.
   - Reconstructing customer master data from fragmented information.
   - Handling contracts, customer relationships and business rules.

5. The technical challenge was not simply moving data between systems. It was understanding what the data actually represented and how different business decisions affected it.

## 2. Complexity of Understanding

1. As development progressed, additional mapping rules, contract exceptions and special customer-handling conditions emerged.
2. The accumulated business knowledge became too detailed for any individual to comfortably remember.
3. The knowledge was distributed across different team members:
   - **Domain experts:** Understood how customer data was used across the business.
   - **Business analysts:** Understood business processes and documented decisions.
   - **Developers:** Understood implementation details and technical constraints.

4. Each person possessed an important part of the overall picture, but nobody could independently see the complete picture.
5. This revealed an important characteristic of complex software systems: knowledge is distributed rather than stored in one place.

## 3. Knowledge Exists in Multiple Representations

The author identifies several places where system knowledge exists:

1. **Documentation:** Contains business processes and previously recorded decisions.
2. **Source code:** Contains the business rules and behaviour implemented in the application.
3. **Database:** Reflects the history of actual business activity.
4. **People:** Experienced employees carry knowledge that may never have been documented.

5. Each representation contains valuable information, but each is understood differently by different team members.
6. Developers can understand source code, business experts can explain business processes, and databases contain historical information without necessarily explaining its meaning.
7. When an unexpected situation occurs, the team must reconnect these different sources to reconstruct the complete understanding.

**Key observation:** Building software is not the only challenge. Making software understandable is equally important.

## 4. Why Traditional Documentation Was Not Enough

1. The team already had documentation, technical logs and source code.
2. However, these artifacts did not provide a common business-oriented view of what was happening in the system.
3. Whenever an unexpected situation occurred, team members had to repeat the investigation:
   - Inspect incoming data.
   - Examine implementation and mapping logic.
   - Review business rules.
   - Discuss assumptions with domain experts.

4. The same understanding had to be reconstructed repeatedly.
5. The author realized that the team needed something beyond another document or technical log: a way to observe the system from the business perspective.

## 5. Introducing a Monitoring Application

1. The author proposed building a monitoring application even though the organization had not explicitly requested one.
2. The purpose was to make the system's actual behaviour visible and reduce the need to repeatedly reconstruct its internal understanding.
3. The application monitored how SAP updates were received and how the system reconstructed the customer master data required by other services.

4. It exposed situations such as:
   - Customer relationships that could not be reconstructed.
   - Missing required information.
   - Unexpected combinations of values.
   - Situations where existing business assumptions no longer matched incoming data.

5. These situations could have been treated as ordinary technical errors, but the author recognized an important distinction:
   - Sometimes the software was broken.
   - Sometimes the software was revealing that the team's understanding of the business was incomplete.

6. Instead of hiding unexpected situations behind generic errors, the application recorded:
   - Incoming information.
   - Decisions made by the system.
   - The exact point where existing assumptions no longer matched reality.

7. This made unexpected behaviour visible and provided the context needed to investigate it.

## 6. Monitoring Became a Shared Team Activity

1. Initially, developers used the monitoring application to investigate unexpected situations.
2. Surprisingly, business analysts also started using it independently as part of their daily routine.
3. They checked for new situations requiring attention and gradually learned to interpret the information themselves.
4. They became capable of distinguishing expected behaviour from genuine problems.
5. They no longer needed developers to translate every technical observation into business language.
6. Business analysts could communicate directly with the SAP team using the same information.

7. This changed the collaboration model:
   - Previously, business analysts reported unusual situations to developers.
   - Developers investigated the code and data.
   - Developers translated the findings back into business language.
   - With the monitoring application, everyone could begin from the same observable information.

8. The application reduced dependency on developers as intermediaries and enabled the entire team to participate in understanding system behaviour.

## 7. What Is a Team's Shared External Memory?

1. The monitoring application became more than a technical monitoring tool.
2. It acted as an external memory for the entire team.
3. It preserved information about actual system behaviour and continuously reflected changes in reality.
4. Team members no longer had to rely entirely on individual memory or repeatedly reconstruct previous investigations.
5. It provided a common starting point for conversations and investigations.

6. Unlike conventional documentation, which describes the system at a particular point in time, this shared external memory remained connected to the system's actual behaviour.

7. It did not replace conversations. Instead, it provided a common reference point from which conversations could begin.

## 8. Documentation vs. Shared External Memory

| Traditional Documentation | Shared External Memory |
|---|---|
| Describes the system. | Makes actual system behaviour visible. |
| Often captures knowledge at a particular point in time. | Remains connected to changing reality. |
| Primarily records known information. | Helps expose unexpected situations and incomplete understanding. |
| May require people to reconstruct context. | Provides a common starting point for investigation. |
| Can be understood differently by different team members. | Enables different team members to work with the same observable information. |

## 9. Key Takeaways

1. There is a limit to how much complexity a team can retain in individual memory.
2. Complex system knowledge is distributed across people, documentation, source code and databases.
3. No single team member necessarily possesses the complete understanding of a system.
4. Traditional documentation alone cannot keep the team's understanding continuously connected to reality.
5. Unexpected system behaviour can reveal incomplete business understanding rather than merely technical defects.
6. Systems should expose meaningful information about their behaviour instead of hiding everything behind generic errors.
7. Monitoring information can serve both developers and business stakeholders.
8. A shared external memory reduces dependency on individuals as knowledge intermediaries.
9. The entire team should be able to observe and understand relevant system behaviour.
10. Shared external memory should complement conversations, not replace them.
11. A useful shared model or monitoring view must evolve alongside the actual system.

## Central Takeaway

> Documentation described the system. The monitoring application participated in understanding it.

A team's understanding should not depend entirely on what individual members remember. It should be supported by a shared external representation that remains connected to actual system behaviour.

The objective is to give everyone involved a common view of reality so that business and technical discussions can begin from the same information rather than repeatedly reconstructing knowledge.

## Source

[The Living Specification – Chapter 4: A Team's Shared External Memory](https://book.prooph-board.com/thinking/external-memory.html)