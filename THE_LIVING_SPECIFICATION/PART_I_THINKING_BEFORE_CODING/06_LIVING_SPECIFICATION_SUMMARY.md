# 6. Living Specification – Summary

## 1. Background and Context

1. The author connects the observations from the previous four chapters:
   - Shared Understanding.
   - From Conversations to Models.
   - A Team's Shared External Memory.
   - Why Understanding Decays.

2. Although these chapters describe different experiences, they all address one fundamental question: **Why is software engineering so difficult?**

3. Initially, the author believed the main challenge was technical complexity, particularly when replacing a large COBOL-based legacy system.
4. However, experience revealed that the real challenge was understanding the business well enough to make the right decisions.
5. The difficulty was not simply changing software but understanding what the software was supposed to represent and support.

## 2. One Question Behind Four Chapters

The author connects three important experiences:

### 2.1 Car Rental Project

1. The team was replacing a legacy business system.
2. The main difficulty was understanding a business that had accumulated decades of complexity.
3. The team realized that replacing technology without sufficiently understanding the business was a significant challenge.

### 2.2 Fashion Manufacturer's SAP Migration

1. Event Storming demonstrated how quickly shared understanding could emerge when the right people explored the business together.
2. Instead of explaining the system from individual memory, everyone could gather around a common visual model.
3. Participants could ask questions, challenge assumptions and improve the model collaboratively.
4. The model became a shared reference point for business and technical discussions.

### 2.3 Customer Monitoring Application

1. After the Event Storming workshop, the author observed that the monitoring application continued to remain useful.
2. Unlike workshop artifacts that gradually became outdated, the monitoring application remained connected to actual business behaviour.
3. People used it regularly, discussed what it revealed and made decisions based on the information.
4. It continued participating in team conversations long after the original workshop had ended.

5. This led to an important question:

   **If an operational model can remain valuable by evolving alongside the business, could a collaborative model do the same?**

## 3. When the Pieces Came Together

1. Around 2018, the author connected his experiences from the car rental project and the SAP migration.
2. He had experienced the benefits of Event Storming in creating shared understanding.
3. He had also observed that workshop artifacts could quickly become outdated.
4. The monitoring application demonstrated another possibility: a representation could remain useful when it stayed connected to reality.
5. The author began questioning whether the collaborative model itself could remain active beyond the workshop.

6. The underlying idea was that a team's collaborative understanding should not disappear when participants leave the workshop.

## 4. Why Collaboration Should Not End After the Workshop

1. At the time, the common understanding in the Event Storming community was that the workshop itself was the important activity.
2. Event Storming was traditionally associated with people physically gathering around the same wall.
3. The physical interaction encouraged natural collaboration:
   - Someone adds a sticky note.
   - Another person moves it.
   - Someone asks a question.
   - Others contribute additional knowledge.
   - The model evolves through the discussion.

4. The author understood the importance of this physical collaboration and was not trying to replace it.
5. However, he questioned why the collaboration should stop once the workshop ended.

6. The author wanted to combine two observations:
   - Event Storming helps teams create shared understanding through collaborative modeling.
   - Operational models remain valuable when they stay connected to reality.

7. This led to a new possibility: the collaborative model itself could remain part of the team's everyday work.

## 5. From Event Storming to Continuous Collaborative Modeling

1. The author began experimenting with an approach called **Continuous Remote Event Storming**.
2. The intention was not merely to conduct Event Storming workshops remotely.
3. The larger idea was to allow collaborative modeling to continue between workshops.
4. Instead of treating the model as a photograph of one successful workshop, the model would evolve whenever the team discovered something new.
5. The model could remain part of ongoing discussions, decisions and implementation activities.

6. This introduced a shift in perspective:

   - Traditional approach: Conduct a workshop, develop shared understanding and preserve the resulting artifacts.
   - Emerging approach: Maintain the collaborative model and continuously evolve it as the team's understanding changes.

## 6. From Experiment to Living Specification

1. Initially, the author was not trying to develop a product. He was exploring an idea.
2. The central question was:

   **If collaborative modeling helps create shared understanding, could it also help maintain that understanding?**

3. These experiments eventually led to the development of **prooph board**.
4. Over the following years, the author observed teams using the board beyond conventional workshops.
5. Teams began using the collaborative model during:
   - Refinement.
   - Implementation.
   - Production incident investigations.
   - Discussions between workshops.

6. The model gradually became a place where conversations continued rather than restarting whenever the team needed to revisit the system.

7. This approach eventually received a name:

   **Living Specification.**

## 7. What Is a Living Specification?

Based on this chapter, a Living Specification can be understood through the following characteristics:

1. It is a collaborative model that helps teams develop and maintain shared understanding.
2. It remains useful beyond the initial workshop.
3. It evolves whenever new knowledge or business understanding emerges.
4. It participates in everyday team activities rather than remaining a static documentation artifact.
5. It provides a common reference point for discussions, decisions and implementation.
6. It reduces the need to repeatedly reconstruct understanding from individual memory.
7. It connects collaborative modeling with the continuous evolution of the business and software.

## 8. Key Takeaways

1. The real difficulty in software engineering is often understanding the business rather than changing the technology.
2. Replacing a legacy system requires understanding the business processes and accumulated business rules it supports.
3. Event Storming demonstrates the power of collaborative modeling in developing shared understanding.
4. Workshop artifacts can become outdated when they are disconnected from everyday work.
5. Operational models remain useful when they stay connected to actual business behaviour.
6. The collaboration that creates a model should not necessarily end when the workshop ends.
7. Collaborative models should continue evolving during refinement, implementation and production investigations.
8. A model should not be treated merely as a record of a past discussion.
9. Continuous collaborative modeling helps maintain shared understanding rather than repeatedly rebuilding it.
10. The concept of Living Specification emerged from combining collaborative modeling with continuous evolution.

## Central Takeaway

> A Living Specification is a collaborative model that remains part of the team's daily work and evolves as the team's understanding evolves.

The objective is to move beyond creating specifications as one-time documentation artifacts.

Instead, the specification should remain an active part of the software development lifecycle, supporting conversations, decisions, refinement, implementation and continuous learning.

## Source

[The Living Specification – Chapter 6: Living Specification](https://book.prooph-board.com/thinking/living-specification.html)