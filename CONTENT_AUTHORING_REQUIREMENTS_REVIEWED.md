# Content Authoring Requirements — Reviewed Baseline

**Status:** Reviewed working baseline  
**Scope of this document:** Content Authoring (CA) only  
**Out of scope for this document:** Application Rendering (AR) and Shared Content Contract (SC). These will be documented separately.

## 1. Purpose

The Content Authoring responsibility is to enable content authors to create, organize, and configure learning content.

The author defines **what should be taught** and supplies or configures the learning information. The author does not implement the application's rendering engines or write the code that validates the content.

This document records the Content Authoring requirements, corresponding features, capabilities, and practical examples. It also records the decisions made during review so that previously identified overlaps are not reintroduced.

## 2. How to read the requirements

- **Application requirement:** What the application must enable or achieve.
- **Feature:** The user-facing or system-level functionality that fulfils the requirement.
- **Capabilities:** The underlying abilities needed to provide that feature.
- **Explanation and example:** What the requirement means in practice.

A capability is not necessarily a separate screen or feature. It is an ability that may support one or more features.

## 3. Content Authoring requirements

| ID and application requirement | Corresponding feature | Capabilities | Explanation and example |
|---|---|---|---|
| **CA-01. Authors must be able to create and manage courses.** | Course management | Course creation, editing, deletion, and metadata management (such as title, description, level, and duration). | Allows an author to create and maintain a course. **Example:** Creating a Docker course titled “Docker for Beginners”, with a description, beginner level, and estimated duration. |
| **CA-02. Authors must be able to organize courses into modules and lessons.** | Course structure management | Module creation, lesson creation, ordering, hierarchy management, and stable identification. | Allows an author to divide a course into logical learning units. **Example:** Organizing the Docker course into modules such as Docker Fundamentals, Images, Containers, and Docker Networking, with individual lessons under each module. |
| **CA-03. Authors must be able to define learning objectives and expected outcomes.** | Learning objectives management | Objective creation, editing, grouping, and association with lessons. | Defines what learners should understand or achieve. **Example:** Adding an objective to a Docker Images lesson: “Understand how Docker images are created and used to start containers.” |
| **CA-04. Authors must be able to create structured lesson content.** | Lesson content authoring | Heading management, text authoring, section creation, step definition and ordering, callout authoring, and structured content configuration. | Allows authors to explain concepts in an organized format instead of writing one large block of text. **Example:** Creating a lesson about Docker images with headings, explanations, ordered learning steps, and important notes. Authors define and manage the lesson steps here. |
| **CA-05. Authors must be able to define visual learning information.** | Visualization authoring | Entity definition, entity-type selection, relationship definition, visualization data configuration, and visual-state definition where applicable. | Allows authors to describe the objects and relationships that a visualization should represent. **Example:** Defining Docker Image and Container entities, and the relationship that a container is created from an image. The author supplies the visualization information; the rendering application draws it. |
| **CA-06. Authors must be able to define sequences for interactive learning experiences.** | Interactive sequence authoring | Step sequencing for an interactive experience, state definition, transition definition, animation-sequence configuration, and interaction configuration. | Allows authors to describe how an interactive visual experience progresses from one state to another. **Example:** Configuring a sequence that shows a Docker image being used to create a container, followed by the container entering a running state. The author defines the sequence; the rendering application plays it. |
| **CA-07. Authors must be able to configure supporting information for lessons.** | Supporting content management | Tip, warning, note, explanation, reference, and contextual-information authoring. | Allows authors to provide additional information alongside the main lesson. **Example:** Adding a warning that deleting a container does not necessarily delete its associated image. |
| **CA-08. Authors must be able to select and configure a supported presentation template for a course.** | UI template selection and configuration | Template selection, template configuration, and configuration of supported presentation options. | Allows authors to choose an appropriate supported layout for a course. **Example:** Selecting the Learning Studio template for a Docker fundamentals course. The template controls the presentation arrangement; it does not define the Docker lesson content. |
| **CA-10. Authors must be able to associate externally provided learning assets with course content.** | Learning asset referencing | Asset identification, asset referencing, asset association, and retrieval/reference resolution. | Allows authors to associate externally supplied files with lessons when the content requires them. **Example:** Associating a supplied Docker architecture image or screenshot with a Docker lesson. This requirement covers author-provided assets, not diagrams that the application generates from structured visualization data. |
| **CA-11. The system must automatically validate authored content before it is accepted or published.** | Automated content validation | Required-field validation, structural/schema validation, type validation, reference validation, and compatibility validation. | The application checks authored content against defined rules and reports errors for correction. **Example:** If a Docker lesson references a visualization entity that has not been defined, the system reports a validation error. The author may correct the content, but the validation logic is implemented by the application, not performed manually by the author. |

## 4. Review decisions and clarifications

### 4.1 CA-09 — Removed as a separate authoring requirement

The earlier wording was:

> Authors must be able to configure which learning capabilities a course needs.

This was removed from the Content Authoring requirements because it overlaps with the content configuration already covered by:

- **CA-04:** Authors define and manage lesson structure and steps.
- **CA-05:** Authors define visualization entities and relationships.
- **CA-06:** Authors define interactive sequences, states, and transitions.

For example, when an author creates a lesson with structured steps, visualization data, and an animation sequence, the system can determine the rendering capabilities needed from that authored content. Requiring the author to select those same capabilities separately could duplicate work.

A separate capability declaration or capability-selection mechanism may still be an architectural concern, but it should not be assumed to be a manual authoring requirement without a demonstrated need.

### 4.2 CA-10 — Distinguish author-provided assets from renderer-generated visuals

There are two different cases:

1. **Author-provided assets:** Files supplied by an author or designer, such as images, screenshots, or externally created SVG files. CA-10 concerns associating these assets with course content, where supported by the reference applications.
2. **Renderer-generated visuals:** Visuals created by the application from structured content data. For example, the author defines entities and relationships, and the rendering application draws the diagram using its rendering technology. That technology might use SVG, HTML, Canvas, or another implementation.

The author does not necessarily provide an SVG file just because the learner sees an SVG-rendered diagram. The rendering implementation is responsible for generating and displaying such visuals.

Do not expand CA-10 into a general asset-upload or asset-management system unless the reference evidence establishes that requirement.

### 4.3 CA-11 — Validation is a system responsibility

The earlier wording suggested that authors themselves validate content. That was misleading.

The correct responsibility split is:

- **Author:** Creates or edits content and responds to validation errors.
- **Application:** Executes validation and reports errors.
- **Shared content contract:** Defines the agreed content structures, types, and constraints against which validation can be performed.

For example, if a lesson references an entity that does not exist, the application should detect and report that invalid reference. The author should not be expected to discover it through manual checking.

## 5. Important responsibility boundaries

| Concern | Content Authoring responsibility | Not the author's responsibility |
|---|---|---|
| Lesson steps | Define the lesson steps, their content, and their order. | Implement the step-navigation code. |
| Visualizations | Define the visual entities, relationships, and relevant data. | Implement the diagram renderer or generate the rendered SVG/HTML/Canvas output. |
| Animations | Define the intended sequence, states, and transitions. | Implement the animation engine or playback controls. |
| Supporting assets | Associate externally provided assets with content, where supported. | Generate every visual asset that the renderer can create from structured data. |
| Validation | Create and correct authored content based on reported errors. | Implement or manually perform the application's validation process. |
| Presentation template | Select and configure a supported template, where author selection is part of the product. | Implement the template's frontend layout and rendering logic. |

## 6. Scope and evidence note

The examples in this document use a Docker course to make the requirements concrete. They are illustrative examples, not proof that every reference application supports every listed authoring function.

Before treating this as a final product baseline, validate each requirement against the observed reference applications. In particular:

- Confirm whether authors actually have an authoring interface or whether content is maintained through another workflow.
- Confirm which content structures and visualization configurations are author-defined.
- Confirm whether template selection is exposed to authors.
- Confirm whether externally supplied assets are supported and how they are referenced.
- Keep requirements grounded in reference evidence; do not introduce authoring features merely because they seem useful.

---

**Document boundary:** This file contains only the reviewed Content Authoring (CA) requirements. Application Rendering (AR) and Shared Content Contract (SC) requirements are intentionally deferred to separate additions.
