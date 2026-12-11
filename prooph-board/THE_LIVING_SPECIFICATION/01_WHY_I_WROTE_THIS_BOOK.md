# 1. Why I Wrote This Book – Summary

## Key Points

1. **Software engineering is about understanding the problem**, not merely writing code.

2. Traditionally, developers discovered missing requirements, inconsistencies in business rules, and incorrect assumptions during implementation.

3. Although Agile shortened feedback cycles, discovering misunderstandings during implementation often resulted in costly rework.

4. **Event Storming** helped people from different backgrounds (developers, domain experts, product owners, and stakeholders) develop a shared understanding of business processes.

5. The author questioned why the outcomes of Event Storming workshops should be discarded once the workshop was completed.

6. Workshop boards should be preserved and evolved into long-term artifacts that support:
   - Design
   - Implementation planning
   - Documentation
   - Shared understanding

7. **Changing a model is cheaper than changing an existing codebase.** Therefore, assumptions and alternative solutions should be explored and validated before implementation.

8. Traditional whiteboards are insufficient for maintaining long-term specifications. Living specifications require structure, conventions, and consistency so that new team members can understand them independently.

9. This need led to the development of **prooph board**, which evolved from a collaborative whiteboard into a platform for creating and maintaining living specifications.

10. AI coding agents have changed the development process:
    - Developers traditionally discovered problems while implementing.
    - AI agents implement the solution described to them.
    - Therefore, requirements, assumptions, and expected behaviour must be thoroughly understood before implementation.

11. **Spec-Driven Development (SDD)** treats specifications as more than feature-description documents. They are places to explore, challenge, and validate ideas before implementation.

12. Specifications should capture:
    - Conversations with domain experts
    - Business processes
    - Expected system behaviour
    - Context required for human and AI collaboration

13. **Specifications must evolve alongside the software.** They should remain useful after the initial release and help teams understand and extend the system without reverse-engineering previous decisions.

14. Shared understanding of business processes, user interactions, edge cases, acceptance criteria, and domain language is more important than choosing a particular architecture or technology.

15. Event Modeling is presented as the primary technique for creating living specifications. Other techniques include:
    - Breadboarding
    - Wireframe sketches
    - Given-When-Then scenarios

16. User interfaces deserve the same level of specification and attention as backend workflows.

## Central Takeaway

> Software engineering has never been about writing code. Writing code was simply the activity that forced us to think.

The objective of Spec-Driven Development is to make that thinking explicit, structured, and continuous, so that software remains understandable, adaptable, and maintainable over many years.

## Source

[The Living Specification – Chapter 1: Why I Wrote This Book](https://book.prooph-board.com/intro.html)