# 3. From Conversations to Models – Summary

## 1. Background and Context

1. The author describes his experience working on a digital contracts project at a fashion manufacturing company undergoing a multi-year SAP migration.
2. The objective was to replace an existing home-grown ERP system with SAP.
3. The team initially focused on digital contracts, but soon discovered that contracts and customer master data were closely connected.
4. A strategic decision was made to introduce a service between the existing ERP and the future SAP system, acting as a customer hub.
5. The biggest challenge was not technical but organizational: understanding how different business processes, customer types and contract rules were connected.

## 2. Composition of the Team

1. The project team consisted of six members:
   - Two developers.
   - Two business analysts.
   - Two domain experts from the customer master data department.

2. Each group contributed a different perspective:
   - **Domain experts:** Understood how customer data was managed and how it needed to work in the future.
   - **Business analysts:** Understood business processes and documented decisions.
   - **Developers:** Translated the shared understanding into software.

3. This team composition enabled business knowledge and technical knowledge to come together continuously rather than being transferred through documents alone.

## 3. Conversations Are the Actual Work

1. The team met almost every day, but these meetings were not conventional status meetings.
2. Discussions started with the most important blockers or uncertainties.
3. Typical discussion topics included:
   - Special contracts that did not fit the new structure.
   - Contradictory business conditions.
   - Differences between customer types.
   - API design decisions affected by contract management.
   - Additional customer segments with special business rules.

4. Questions were not considered evidence of incomplete preparation or poor requirements.
5. Questions were treated as an essential part of solving the business problem.
6. Every question provided an opportunity to uncover missing information, challenge assumptions and improve understanding.

## 4. The Cost of Asking Questions

1. In traditional projects, asking questions often involves emails, tickets and waiting for responses.
2. Sometimes one answer creates several additional questions, resulting in lengthy communication cycles.
3. When asking questions becomes expensive or inconvenient, developers tend to make assumptions instead.
4. These assumptions are often made unconsciously because they appear to be the easiest way to continue working.
5. In the author's project, direct daily collaboration made asking questions almost effortless.
6. This encouraged everyone to raise uncertainties immediately rather than silently making assumptions.

> With direct collaboration, the cost of curiosity is almost zero.

7. The cheaper it is to ask questions:
   - The more questions people ask.
   - The more hidden assumptions become visible.
   - The more misunderstandings can be identified and resolved.
   - The stronger the team's shared understanding becomes.

## 5. Conversations Alone Are Not Enough

1. Although continuous conversations helped the team develop shared understanding, conversations were temporary.
2. People remembered different parts of the same discussion.
3. Decisions that seemed clear during a meeting could become ambiguous a few days later.
4. Different team members could remember different interpretations of what had been agreed upon.
5. This was not necessarily a communication failure. It was a natural consequence of conversations fading from memory.

6. The business analysts documented many discussions and decisions in the company wiki.
7. This documentation helped preserve important information, but it had a limitation:
   - It answered questions that the team already knew to ask.
   - It did not help the team discover questions they had not yet considered.

8. Traditional documentation generally presents information that has already been structured by its author.
9. Collaborative discussions are different because the team is actively discovering knowledge rather than simply consuming existing information.

10. Therefore, meeting minutes and documentation alone were insufficient.

## 6. Introduction to Event Storming

1. The author discovered Event Storming as a technique that addressed the challenge of preserving knowledge discovered through collaboration.
2. Event Storming is not simply about documenting existing knowledge.
3. It is about discovering knowledge together.
4. Different participants bring different perspectives:
   - Domain experts contribute business rules and exceptions.
   - Business analysts contribute process knowledge and dependencies.
   - Developers contribute technical implications.

5. The complete understanding emerges only when these perspectives are combined.

## 7. Collaborative Modeling Changes the Way Teams Work

1. In conventional meetings, one person often explains something while others listen.
2. Even when everyone is invited to participate, there can be active and passive participants.
3. Collaborative modeling changes this dynamic by making the model a shared workspace.
4. Everyone participates in creating and evolving the model.
5. Questions and disagreements become visible instead of remaining buried in verbal discussions.
6. When new information emerges, the team updates the model to reflect that understanding.
7. When participants disagree, they can examine the differences together and understand the reasons behind them.

8. Collaborative modeling creates a continuous cycle:
   - Someone raises a question.
   - Another participant contributes relevant knowledge.
   - A new connection or exception becomes visible.
   - The group discusses its implications.
   - The shared model is updated.

9. One person's question can trigger another person's memory, while another person's observation can reveal a previously unnoticed relationship.
10. The resulting understanding is greater than what any individual participant could have developed independently.

## 8. The Model Is the Conversation

1. The model should not be treated merely as a document created after a discussion.
2. It should evolve while the discussion is happening.
3. Participants should interact with the model, challenge it, modify it and use it to explore different perspectives.
4. The model provides a common reference point for the entire team.
5. It captures the knowledge being discovered and makes the discussion visible to everyone.

## 9. Key Takeaways

1. Direct collaboration between developers, business analysts and domain experts is essential for developing shared understanding.
2. Daily collaboration should focus on resolving uncertainties and business problems rather than merely exchanging status updates.
3. Asking questions is productive work, not an interruption.
4. Making questions inexpensive encourages people to expose hidden assumptions.
5. Conversations help teams discover knowledge, but conversations alone cannot preserve it.
6. Traditional documentation preserves known information but may not help discover unknown questions or relationships.
7. Event Storming provides a collaborative approach to discovering and preserving business knowledge.
8. Different participants must contribute their individual perspectives to develop a complete understanding.
9. A shared visual model makes questions, disagreements, relationships and decisions visible.
10. Models should evolve during conversations rather than being created only after meetings.
11. Collaborative modeling turns passive information consumption into active knowledge discovery.

## Central Takeaway

> The model was not the result of the conversation. The model was the conversation.

The objective is not simply to document what people have discussed. It is to create a shared model that evolves as people discuss, question, challenge and discover the business together.

A collaborative model becomes the common reference point through which business knowledge is discovered, understood and preserved.

## Source

[The Living Specification – Chapter 3: From Conversations to Models](https://book.prooph-board.com/thinking/conversations-to-model.html)