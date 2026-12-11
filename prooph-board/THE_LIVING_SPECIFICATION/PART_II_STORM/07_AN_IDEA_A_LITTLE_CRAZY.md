# 7. An Idea a Little Crazy – Summary

## 1. The Problem Isn't the Code

Leon and Claire discuss the challenges of using AI coding agents.

- AI agents are making code production faster.
- Code reviews are piling up.
- More errors are reaching production.
- Faster coding has not resulted in the expected improvement in delivery speed.

**The underlying problem:** The team is still using traditional ways to understand requirements, validate behaviour and ensure changes fit the existing system.

The focus should shift from simply generating code faster to improving the understanding given to the agents.

## 2. The Proposed Idea

Leon proposes experimenting with Spec-Driven Development.

The idea is to give AI agents a specification containing:
- Requirements
- Expected behaviour
- Decisions already made
- Context needed to understand the system

The specification should be challenged and validated before implementation.

## 3. Why Caramelo?

Leon introduces the story of Caramelo, a dog from an animal shelter.

The shelter manages several activities:
- Animal intake
- Veterinary examination
- Foster family arrangements
- Adoption applications
- Permanent placement

Much of the work is managed through spreadsheets, messages and manual tracking.

Leon sees an opportunity to build useful software for the shelter while experimenting with a different development approach.

## 4. More Than a Side Project

Claire identifies a larger business opportunity.

Many specialized industries:
- Have specific business requirements.
- Find full ERP systems excessive.
- Cannot fully satisfy their needs with generic software.
- Find bespoke software expensive to build and maintain.

AI agents combined with the company's business software experience might make smaller, tailored solutions economically viable.

## 5. The Proposed Experiment

```mermaid
flowchart TD
    A["AI coding is faster"] --> B["But reviews and production errors increase"]
    B --> C["Investigate a better development approach"]
    C --> D["Experiment with Spec-Driven Development"]
    D --> E["Work with an unfamiliar business domain"]
    E --> F["Build software for an animal shelter"]
    F --> G["Learn whether specifications improve AI-assisted development"]
    G --> H["Evaluate whether the approach can support real products"]
```

## 6. Important Takeaways

1. Faster code generation does not automatically mean faster or better software delivery.
2. Requirements, expected behaviour and system context must be understood before implementation.
3. AI agents need more than isolated feature prompts.
4. The experiment should involve a real business problem, not just a technology demonstration.
5. The team wants to discover whether Agentic Engineering can make specialized software more affordable to develop and maintain.
6. The experiment must produce learning that can be applied beyond the animal shelter project.

## Central Takeaway

**The real experiment is not whether AI can generate an application quickly, but whether a team can build and maintain useful business software more effectively by improving the specification that guides implementation.**

## Source

[The Living Specification – Chapter 7: An Idea a Little Crazy](https://book.prooph-board.com/storm/an-idea-a-little-crazy.html)