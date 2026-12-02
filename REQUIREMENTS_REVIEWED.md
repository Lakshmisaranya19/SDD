# Requirements — Reviewed Baseline

**Status:** Reviewed working baseline  
**Scope of this document:** Content Authoring (CA), Application Rendering (AR) and Shared Content Contract (SC).

## 1. Purpose

The purpose of this document is to define the application requirements across three connected responsibilities: **Content Authoring (CA), Application Rendering (AR), and Shared Content Contract (SC).**

- **Content Authoring (CA):** Enables content authors to create, organize and configure learning content. It defines what should be taught and supplies the required learning information.
- **Application Rendering (AR):** Enables learners to access, understand and interact with the authored learning content through the application's user interface.
- **Shared Content Contract (SC):** Establishes a common agreement between the authoring and rendering layers so that both understand and interpret the same content structures, identifiers, types and meaning.

Together, these three responsibilities define how learning content is authored, represented consistently and presented to learners.

This document records the requirements, corresponding features, capabilities, explanations and examples for each responsibility, along with the decisions and clarifications made during review.

## 2. How to read the requirements

- **Application requirement:** What the application must enable or achieve.
- **Feature:** The user-facing or system-level functionality that fulfils the requirement.
- **Capabilities:** The underlying abilities needed to provide that feature.
- **Explanation and example:** What the requirement means in practice.

A capability is not necessarily a separate screen or feature. It is an ability that may support one or more features.

## 3. Content Authoring requirements

**Purpose:** Define the requirements that enable content authors to create, organize and configure courses and their learning content, including structured lessons, visual learning information, interactive sequences, supporting information, presentation templates and externally provided learning assets.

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

## 7. Application Rendering requirements

**Purpose:** Enable learners to access, understand and interact with authored learning content.

| ID and application requirement | Corresponding feature | Capabilities | Explanation and example |
|---|---|---|---|
| **AR-01. Learners must be able to browse available courses, modules and lessons.** | Course navigation | Course listing, module navigation, lesson navigation, hierarchy rendering and navigation state management. | Allows learners to find courses and move between learning units. **Example:** A learner opens the Docker course, selects the Containers module and opens the “Container Lifecycle” lesson. |
| **AR-02. Learners must be able to view structured lesson content.** | Lesson content presentation | Content interpretation, heading rendering, text rendering, section rendering, step rendering and callout rendering. | Displays authored content in a readable, organized format. **Example:** Displaying the Docker Images lesson with headings, paragraphs, ordered steps and explanatory notes. |
| **AR-03. Learners must be able to view visual learning material.** | Visualization presentation | Visualization data interpretation, entity rendering, relationship rendering, visual layout management and visual-state presentation. | Converts authored visualization data into a visual representation. **Example:** Displaying a Docker Image connected to a Container based on the entities and relationship defined by the author. |
| **AR-04. Learners must be able to interact with supported visual learning experiences.** | Interactive visualization | Interaction handling, event handling, state management, state updates and selection handling. | Allows learners to interact with visual elements. **Example:** Selecting a Docker Container in a diagram to inspect its details. |
| **AR-05. Learners must be able to follow lessons in a defined sequence.** | Step-based learning | Step navigation, current-step tracking, sequence management, previous/next navigation and content synchronization. | Presents lesson content in a defined order. **Example:** Moving through the steps explaining how a Docker image is used to create a running container. |
| **AR-06. Learners must be able to experience configured animations and transitions.** | Animation playback | Animation rendering, playback control, timeline management, pause/resume, state transitions and sequence playback. | Plays the animation sequence defined by the author. **Example:** Watching an animation showing a Docker image being used to create a container, followed by the container entering the running state. |
| **AR-07. Learners must be able to access supporting explanations and contextual information.** | Contextual learning support | Callout rendering, tip presentation, warning presentation, note rendering and contextual information display. | Displays additional explanations alongside the main content. **Example:** Showing a warning that deleting a Docker container does not necessarily delete its associated image. |
| **AR-08. Learners must be able to use the application across supported screen sizes.** | Responsive application layout | Responsive layout management, viewport adaptation, component resizing and layout reflow. | Adjusts the learning interface to different screen sizes. **Example:** Viewing the Docker lesson on a laptop, tablet or mobile device. |
| **AR-09. Learners must be able to use supported appearance preferences.** | Theme presentation | Theme management, theme switching, theme persistence where supported and consistent styling. | Allows the interface to use supported appearance preferences. **Example:** Switching the Docker learning interface between light and dark themes. |
| **AR-10. Learners must be able to track their learning progress.** | Learning progress tracking | Progress calculation, completion tracking, learner-state management, progress persistence and progress presentation. | Shows which parts of a course the learner has completed. **Example:** Displaying completed and remaining lessons in the Docker course. |
| **AR-11. Learners must be able to use supported learning controls.** | Learning experience controls | Keyboard interaction, fullscreen control, panel expansion, control-state management and supported input handling. | Provides controls that make the learning experience easier to use. **Example:** Expanding a Docker architecture visualization to fullscreen or using supported keyboard shortcuts to navigate between steps. |
| **AR-12. Learners must be able to use specialized learning experiences where a course requires them.** | Specialized learning interfaces | Specialized visualization rendering, simulation execution, domain-specific interaction, specialized state management and synchronization. | Supports experiences requiring more than ordinary text, diagrams and basic animations. **Example:** Using an interactive electronics simulation to connect circuit components in an Electronics 101 course. |
| **AR-13. The application must render a course using the UI template selected and configured during content authoring.** | UI template rendering | Template identification, template resolution, layout composition, template configuration interpretation and capability-to-template integration. | The rendering application reads the selected template and presents the course using its defined layout and supported configuration. **Example:** An author selects the Learning Studio template for a Docker course. When a learner opens the course, the application displays it using the Learning Studio layout rather than an unrelated template. |

## 8. Application Rendering — review notes

### 8.1 AR-03 versus AR-04 — Display versus interaction

- **AR-03:** Displays the visual representation. Example: displaying a Docker Image connected to a Container.
- **AR-04:** Allows the learner to interact with that representation. Example: selecting the Container to inspect its details.

A visualization can be displayed without being interactive.

### 8.2 AR-05 versus AR-06 — Step navigation versus animation playback

- **AR-05:** Controls movement between lesson steps. Example: moving from Step 1 to Step 2.
- **AR-06:** Controls visual changes over time. Example: animating container creation within a lesson step.

A lesson can have steps without animations, and an animation can play within a single step.

### 8.3 CA-08, SC-07 and AR-13 — UI template selection and rendering

These requirements form one connected responsibility chain:

1. **CA-08 — Content Authoring:** The author selects and configures a supported template for the course.
2. **SC-07 — Shared Content Contract:** Defines how the template identifier and configuration are represented and interpreted.
3. **AR-13 — Application Rendering:** Reads the selected template and renders the course using that template.

Selecting a template during authoring is not sufficient. The rendering application must honor that selection.

### 8.4 AR-12 — Specialized learning experiences

This is a broad requirement category, not a claim that every course needs a specialized renderer. Examples from the reference set include Protocol Explorer (packet-flow visualization), Byte-Sized Algorithms (algorithm-state visualization), Electronics 101 (circuit simulation), and RoverKit (robotics assembly and simulation). Specialized experiences should use reusable platform capabilities where possible.

# 9. Shared Content Contract requirements

**Purpose:** Establish a common agreement between the Content Authoring and Application Rendering layers so that both understand the same content structure, identifiers, types and meaning.

The shared content contract is not another authoring interface or rendering feature. It defines the rules and formats that both sides must follow.

| ID and application requirement | Corresponding feature | Capabilities | Explanation and example |
|---|---|---|---|
| **SC-01. The authoring and rendering layers must agree on the structure of a course.** | Standardized course content format | Course schema definition, module schema definition, lesson schema definition and structural validation. | Defines how course, module and lesson information is represented. **Example:** Both layers recognize that a Docker course contains modules and each module contains lessons. |
| **SC-02. Both layers must understand the structure and types of lesson content consistently.** | Standardized lesson content format | Content type definitions, heading definitions, paragraph definitions, step definitions, callout definitions and content schema validation. | Defines supported lesson content elements and their expected structure. **Example:** The authoring layer defines a Docker lesson with headings, paragraphs, steps and warnings; the rendering layer recognizes and displays those elements. |
| **SC-03. Both layers must identify course and content elements consistently.** | Stable content identification | Unique identifier definitions, identifier validation and reference resolution. | Ensures content elements can be referenced consistently without relying on display names. **Example:** A lesson identified as `docker-container-lifecycle` retains the same identifier even if its displayed title changes. |
| **SC-04. Both layers must understand visualization data consistently.** | Standardized visualization data format | Entity definitions, entity-type definitions, relationship definitions, visualization configuration definitions and visualization schema validation. | Defines how visual objects and their relationships are represented. **Example:** Both layers understand that `container-01` is a Container entity connected to `image-01`, an Image entity. |
| **SC-05. Both layers must understand interactive sequences, states and transitions consistently.** | Standardized interaction and animation format | State definitions, event definitions, transition definitions, sequence definitions and validation rules. | Defines how interactive states and transitions are described. **Example:** Both layers understand the sequence of a Docker image being selected, a container being created and the container entering the running state. |
| **SC-06. Both layers must agree on the capabilities required by authored content.** | Capability declaration contract | Capability identifiers, capability metadata, configuration definitions, dependency declarations and capability compatibility rules. | Defines how required capabilities are identified and interpreted. This does not necessarily mean the author manually selects every capability; the system may derive requirements from authored content. **Example:** A Docker lesson containing visualization and animation data requires compatible visualization and animation playback capabilities. |
| **SC-07. Both layers must identify and interpret the selected UI template consistently.** | UI template declaration | Template identifiers, template configuration definitions, supported configuration options and compatibility rules. | Defines how the selected presentation template is identified and configured. **Example:** The Docker course declares the `learning-studio` template, and the rendering application recognizes which template to use. |
| **SC-08. Both layers must agree on how externally provided assets are referenced.** | Asset reference contract | Asset identifiers, asset type definitions, asset reference definitions, reference resolution and asset validation. | Defines how externally supplied images or other supported assets are identified and referenced. **Example:** A Docker lesson references an externally supplied architecture image using an asset identifier. This does not define how renderer-generated diagrams are drawn. |
| **SC-09. Authored content must be checked against the agreed content rules.** | Contract and content validation rules | Schema rules, required-field rules, type constraints, reference constraints and compatibility constraints. | Defines the rules used by application validation to identify invalid or incompatible content. **Example:** A Docker lesson references a visualization entity that does not exist; validation detects the invalid reference using the contract rules. |
| **SC-10. Learning content must remain independent of a particular application implementation.** | Application-independent content format | Framework-independent data structures, separation of content and presentation, standardized data definitions and implementation-independent references. | Ensures content does not depend on a particular frontend framework or rendering implementation. **Example:** The same Docker lesson content can be consumed by another compatible rendering application without rewriting the lesson content. |

## 10. Shared Content Contract — review notes

### 10.1 SC-04 versus AR-03 — Data definition versus visual rendering

- **SC-04:** Defines how visualization data is structured and understood.
- **AR-03:** Uses that data to render the actual visualization.

The contract defines what an entity, entity type and relationship mean. The rendering application uses those definitions to draw the Docker Image and Container diagram.

### 10.2 CA-06 versus SC-05 versus AR-06 — Animation responsibility split

| Responsibility | What it does | Docker example |
|---|---|---|
| Content Authoring — CA-06 | Author defines the intended animation sequence. | Defines image selection → container creation → running state. |
| Shared Contract — SC-05 | Defines how states and transitions are represented. | Establishes the agreed structure for those states and transitions. |
| Application Rendering — AR-06 | Plays the animation. | Visually animates the container creation sequence. |

### 10.3 SC-06 — Capability declaration does not mean duplicate authoring

CA-09 was removed as a separate authoring requirement because requiring authors to manually select capabilities could duplicate work already covered by CA-04, CA-05 and CA-06.

SC-06 has a different purpose: the application needs a consistent way to determine and communicate which capabilities are required. For example, if a lesson contains animation data, the system should identify that animation playback support is required.

### 10.4 SC-09 — Rules versus validation execution

- **Shared content contract:** Defines what is valid.
- **Application validation logic:** Checks whether content follows those rules and reports errors.
- **Author:** Receives errors and corrects the content.

The contract does not itself execute validation.

## 11. How the three responsibilities connect

Consider one Docker example:

1. **Content Authoring:** The author creates a Docker lesson, defines its steps, specifies Image and Container entities, configures the intended animation sequence and selects a UI template.
2. **Shared Content Contract:** Defines the course structure, content types, entity and relationship formats, state and transition formats, identifiers, and template declaration.
3. **Application Rendering:** Reads the authored content and selected template, displays the lesson, draws the Docker diagram, plays the animation and allows the learner to navigate between steps.

## 12. Consolidated responsibility boundaries

| Concern | Content Authoring (CA) | Shared Content Contract (SC) | Application Rendering (AR) |
|---|---|---|---|
| Course structure | Creates courses, modules and lessons. | Defines the agreed course/module/lesson structure. | Displays and navigates the hierarchy. |
| Lesson content | Authors headings, text, sections, steps and callouts. | Defines supported content types and structures. | Interprets and displays the content. |
| Visualization | Defines visual entities, relationships and relevant data. | Defines the visualization data format and meaning. | Generates and displays the visual representation. |
| Animation | Defines intended states, transitions and sequences. | Defines how states and transitions are represented. | Plays the animation and handles playback. |
| UI templates | Selects and configures a supported template. | Defines template identifiers and configuration structure. | Resolves and renders the selected template. |
| External assets | Associates externally provided assets with content, where supported. | Defines how those assets are referenced. | Retrieves and displays the referenced assets. |
| Validation | Creates or corrects content based on reported errors. | Defines structures and constraints used for validation. | Executes validation and reports errors. |
| Learner progress | Not responsible for the rendering mechanism. | Defines shared content identity where needed for progress references. | Tracks and presents learner progress. |

## 13. Scope and evidence note

The Docker examples are illustrative, not proof that every reference application supports every listed feature. Validate each requirement against the observed reference applications. In particular:

- Confirm whether reference applications expose authoring interfaces or use another content-maintenance workflow.
- Confirm which content structures, visualization configurations and animation sequences are author-defined.
- Confirm whether template selection is exposed to authors and whether the rendering application honors it.
- Confirm whether externally supplied assets are supported and how they are referenced.
- Confirm optional rendering features such as progress tracking, themes, fullscreen controls and keyboard shortcuts against reference evidence.
- Keep requirements grounded in reference evidence; do not introduce features merely because they seem useful.

---

**Document boundary:** This document combines the reviewed Content Authoring (CA), Application Rendering (AR) and Shared Content Contract (SC) requirements. The CA section preserves the previously reviewed baseline; AR-13 explicitly closes the template-selection-to-template-rendering responsibility gap.
