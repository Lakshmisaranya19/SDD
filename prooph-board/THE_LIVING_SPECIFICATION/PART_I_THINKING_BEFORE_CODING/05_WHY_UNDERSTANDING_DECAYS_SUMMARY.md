# 5. Why Understanding Decays – Summary

## 1. Understanding Is Difficult to Build but Difficult to Maintain

1. Developing shared understanding requires bringing the right people together, asking questions, challenging assumptions and discovering how the business actually works.
2. Once shared understanding is established:
   - Discussions become shorter.
   - Decisions become faster.
   - People spend less time explaining context.
   - Teams spend more time solving problems.

3. The complexity of the business or technical system does not necessarily decrease. Instead, the team learns how to navigate that complexity together.
4. However, this shared understanding does not remain unchanged forever.
5. Maintaining shared understanding is more difficult than initially establishing it.

## 2. Software Development Is a Continuous Learning Process

1. Software development is iterative because teams cannot know everything about a system at the beginning.
2. New knowledge emerges throughout development:
   - New business requirements appear.
   - Existing business processes change.
   - Production reveals unexpected situations.
   - Developers discover previously unnoticed edge cases.
   - Better questions expose incorrect assumptions.

3. Every new discovery changes the team's understanding of the system.
4. This continuous learning is necessary, but it creates a challenge: existing specifications and documentation must also evolve to reflect the new understanding.

## 3. The Gap Between New Understanding and Existing Specifications

1. New understanding usually emerges during everyday activities such as:
   - Requirement refinement discussions.
   - Developer discussions during implementation.
   - Conversations with business stakeholders.
   - Production incident investigations.
   - Decisions recorded in tickets or communication tools.

2. The immediate problem is usually resolved through these discussions.
3. Everyone involved gains additional knowledge.
4. However, the artifacts that previously described the system are often left unchanged.

5. For example:
   - A developer starts implementing a user story.
   - The acceptance criteria appear reasonable initially.
   - During implementation, an edge case is discovered.
   - A business stakeholder joins the discussion.
   - The team discusses the situation and agrees on the correct behaviour.
   - Development continues.

6. Although the team's understanding has improved, the original user story may still contain exactly the same information it had before the discussion.

7. This creates a critical gap:

   **The shared understanding improved, but the specification did not.**

## 4. Production Incidents Also Create Knowledge

1. Production incidents are another important source of learning.
2. An incident may reveal:
   - Incorrect assumptions in the original design.
   - Incomplete business rules.
   - Unexpected combinations of data.
   - Situations that nobody previously considered possible.

3. Investigating and resolving an incident improves the team's understanding of the system.
4. However, after the fix is deployed, the newly acquired knowledge often remains:
   - Inside the closed incident ticket.
   - In the memory of the people who investigated it.
   - In conversations that took place during the investigation.

5. Meanwhile, the original specification continues to describe the system based on the team's previous understanding.

6. The same problem repeats whenever new knowledge emerges.

## 5. How Specifications Drift Away from Reality

1. Every conversation can improve understanding.
2. Every discovery can change the team's mental model.
3. However, specifications and other artifacts may remain unchanged.
4. Over time, the difference between what the team understands and what its documentation describes becomes larger.

5. This creates two versions of the system:
   - **Actual understanding:** What the team currently knows about the system.
   - **Documented understanding:** What the existing specifications and documentation describe.

6. Eventually, documentation becomes a historical record of what the team believed at an earlier point rather than a representation of what it understands today.

## 6. The Problem Is Not Documentation Itself

1. The author questions the conventional debate about whether documentation is worth maintaining.
2. Capturing knowledge is important.
3. A document can accurately represent the team's best understanding when it is initially written.
4. The actual problem is that documentation does not naturally participate in the team's everyday learning process.

5. Software, business processes and team understanding continuously change.
6. Documentation is expected to keep up with these changes, but everyday activities do not necessarily bring the documentation back into discussions.

7. Without a natural connection to the team's ongoing work, documentation gradually becomes outdated.

**Key observation:** Documentation becomes obsolete not necessarily because it was written incorrectly, but because the team's understanding continues to evolve while the documentation does not.

## 7. Event Storming and the Living Model

1. Event Storming provides a different approach because it starts with conversations rather than documentation.
2. Developers, domain experts and business stakeholders collaboratively explore business processes using a shared visual model.
3. During the workshop:
   - Questions change the model.
   - New information is represented through additional elements.
   - Assumptions are challenged.
   - Different perspectives are discussed.
   - The team's understanding and the model evolve together.

4. The model remains alive throughout the workshop because it actively participates in the conversation.

5. However, traditional Event Storming practice often treats the workshop artifact as something that does not need to remain permanently updated.
6. When understanding changes significantly, the recommendation is often to conduct another workshop.
7. The actual outcome of the workshop is considered the shared understanding developed through the conversation, rather than the permanent maintenance of its sticky notes.

## 8. The Question That Leads to Living Specifications

1. The author's experience with the monitoring application on the SAP project demonstrated that a representation of a system could remain connected to actual system behaviour.
2. The monitoring application did not replace conversations; instead, it became part of the team's continuous feedback loop.
3. This led the author to question whether collaborative models could work in the same way.

4. The author raises three important questions:

   - Could a model remain useful after the workshop?
   - Could the people who created the shared understanding continue working with the model instead of starting over every few months?
   - Could the model itself become part of the ongoing conversation?

5. These questions establish the foundation for the concept of a Living Specification.

## 9. Key Takeaways

1. Shared understanding is difficult to establish and even more difficult to maintain.
2. Software development is a continuous learning process, and new knowledge emerges throughout the lifecycle.
3. New understanding often emerges during refinement, implementation, stakeholder discussions and production incident investigations.
4. Resolving a problem does not automatically update the specification that describes the system.
5. Newly discovered knowledge often remains trapped in tickets, conversations or individual memory.
6. Specifications gradually drift away from actual system understanding when they are not updated.
7. Documentation is not inherently the problem; the absence of a natural connection between documentation and everyday team activities is the problem.
8. Traditional documentation often becomes a historical record rather than a representation of current understanding.
9. Event Storming demonstrates how a model can evolve alongside conversations and collaborative discovery.
10. Repeating workshops periodically can rebuild shared understanding, but it does not necessarily preserve continuity between workshops.
11. A collaborative model should ideally remain useful beyond the workshop.
12. A model should become part of the team's ongoing learning and conversation process.

## Central Takeaway

> The shared understanding improved. The specification didn't.

Software development continuously changes what a team knows about its system. If specifications remain disconnected from everyday conversations, discoveries and decisions, they gradually become outdated.

The objective of a Living Specification is to eliminate this gap by keeping the model connected to the team's ongoing learning process.

A specification should not merely record what the team understood in the past. It should evolve as the team's understanding evolves.

## Source

[The Living Specification – Chapter 5: Why Understanding Decays](https://book.prooph-board.com/thinking/why-understanding-decays.html)