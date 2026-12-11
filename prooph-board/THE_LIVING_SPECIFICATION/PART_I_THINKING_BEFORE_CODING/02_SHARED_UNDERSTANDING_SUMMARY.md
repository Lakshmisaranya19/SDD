# 2. Shared Understanding – Summary

## 1. Background and Context

1. The author describes his experience working on a legacy modernization project at a large car rental company in 2013.
2. The existing system was primarily built using COBOL and was difficult to maintain and evolve.
3. The objective was not merely to replace the legacy technology but also to simplify business processes and reduce errors.
4. One major challenge was matching physically delivered vehicles with yearly purchase contracts.
5. Different departments maintained their own Excel sheets and numbers, making reconciliation a largely manual process.

## 2. Different Departments Have Different Perspectives

1. The project involved multiple departments, including:
   - Purchase
   - Infleet
   - Outfleet
   - Controlling
   - Damage Management

2. Each department viewed the same business from a different perspective:
   - **Purchase:** Focused on negotiating yearly contracts for vehicle models and ensuring the right fleet was purchased.
   - **Infleet:** Focused on physical vehicles arriving at rental locations and matching them with purchased vehicle models.
   - **Damage Management:** Viewed vehicles in the context of insurance and damage-related cases.

3. A common business term such as "Vehicle" did not necessarily represent the same concept for every department.

4. Developers initially assumed that understanding the business meant learning its terminology. However, understanding also required knowing:
   - Who was using a particular term.
   - When the term was being used.
   - Why that department viewed the business from that perspective.

5. The same terminology can represent different concepts depending on the business context.

## 3. Importance of Domain Experts and Direct Collaboration

1. Domain experts are not merely sources of business terminology; they possess practical knowledge of how the business actually operates.
2. Direct collaboration between developers and domain experts is essential for understanding business processes.
3. Developers learn business concepts from domain experts, while domain experts also benefit from questions raised by developers.
4. Questions often expose assumptions that have existed for years without being challenged.
5. Collaboration helps different departments understand one another's constraints and perspectives.
6. Concepts from Domain-Driven Design become meaningful through actual interactions with business stakeholders.

## 4. Understanding Business Knowledge Beyond Source Code

1. During the modernization project, an experienced developer studied the existing COBOL code and documented its behaviour in Word documents.
2. These documents were reviewed with domain experts to understand whether the existing system behaviour matched business expectations.
3. The reviews sometimes revealed:
   - Correctly implemented business behaviour.
   - System behaviour that differed from actual business expectations.
   - Behaviour that nobody could confidently explain anymore.

4. The complete business knowledge was distributed across multiple sources:
   - Existing source code.
   - Experienced employees' knowledge.
   - Existing documents.
   - Discussions and workshops.
   - Knowledge that had already been lost.

5. No individual or department possessed the complete end-to-end business understanding.
6. Documentation and review sessions helped bring these fragmented pieces of knowledge together.
7. The real objective was not simply documenting the legacy system but recovering and preserving business knowledge.

## 5. What Is Shared Understanding?

1. Shared understanding means that people working together on a business capability develop a common mental model of that part of the business.
2. It does not mean that everyone must know everything about the entire organization.
3. It means that the people involved:
   - Understand the same business concepts.
   - Develop a common language.
   - Understand the relevant business processes.
   - Recognize different departmental perspectives.
   - Know the boundaries of their own understanding.

4. Shared understanding develops gradually through conversations, questions, discussions and reviews.
5. It is not achieved simply by writing a perfect specification.

## 6. Why Shared Understanding Must Come Before Implementation

1. Before building software, the team must understand the business it is trying to support.
2. Without shared understanding:
   - Architecture discussions are based on unverified assumptions.
   - Requirements are interpreted differently by different people.
   - Departments communicate through translations rather than solving problems together.
   - Technical decisions may be based on an incomplete understanding of business processes.

3. Software may still be delivered successfully, but the consequences of missing shared understanding often become visible later.
4. Every subsequent change becomes more expensive because the team must recover knowledge that was lost between meetings, documents and source code.
5. Technical problems are sometimes symptoms of a deeper problem: business and technology no longer share the same understanding of the business.

## 7. Requirements vs. Shared Understanding

1. Requirements are snapshots of what people know at a particular point in time.
2. Requirements alone cannot preserve the complete understanding of a business.
3. Shared understanding enables teams to make good decisions even after requirements have been documented.
4. It helps teams respond when:
   - Business processes change.
   - New information becomes available.
   - Previous assumptions are proven incorrect.
   - New requirements emerge.

5. Direct collaboration with domain experts should therefore be continuous rather than limited to the initial requirement-gathering phase.

## 8. Key Takeaways

1. Understanding the business is more important than immediately understanding or replacing its technology.
2. Business knowledge is distributed across people, departments, source code and documents.
3. Different departments can use the same terminology while referring to different concepts.
4. Developers must understand the context behind business terminology, not merely memorize definitions.
5. Direct collaboration with domain experts is essential.
6. Documentation should facilitate conversations, reviews and knowledge sharing rather than merely record information.
7. Shared understanding is developed through continuous collaboration, questioning and challenging assumptions.
8. A common mental model reduces misunderstandings and improves technical decision-making.
9. Requirements are not a substitute for shared understanding.
10. Shared understanding must be maintained throughout the software lifecycle, not just established before implementation.

## Central Takeaway

> Software engineering is the discipline of creating and maintaining shared understanding.

The primary challenge in software development is not always writing code or selecting the right architecture. It is ensuring that business stakeholders, domain experts and developers understand the business in a consistent way.

Building software becomes easier when everyone involved shares the same understanding of what the business does, why it does it and how it should evolve.

## Source

[The Living Specification – Chapter 2: Shared Understanding](https://book.prooph-board.com/thinking/shared-understanding.html)