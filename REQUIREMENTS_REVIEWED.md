# Requirements — Reviewed Baseline

**Status:** Reviewed working baseline  
**Scope of this document:** Content Authoring (CA), Application Rendering (AR) and Shared Content Contract (SC).

## 1. Purpose

The purpose of this document is to define the application requirements across three connected responsibilities: **Content Authoring (CA), Application Rendering (AR), and Shared Content Contract (SC).**

- **Content Authoring (CA):** Enables content authors to create, organize and configure learning content. It defines what should be taught and supplies the required learning information.
- **Application Rendering (AR):** Enables learners to access, understand and interact with the authored learning content through the application's user interface.
- **Shared Content Contract (SC):** Ensures consistency and compatibility between the content produced by the authoring layer and the expectations of the rendering layer through agreed rules, constraints and validation.

Together, these three responsibilities describe how learning content is authored, checked for consistency and compatibility, and presented to learners.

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
| **CA-01. Authors must be able to create and manage courses.** | Course management | Course creation, Draft course editing, course deletion, and metadata management (such as title, description, level, and duration). | Allows an author to create and maintain a course before publication. **Example:** Creating a Docker course titled “Docker for Beginners”, with a description, beginner level, and estimated duration. For the MVP, authors can modify a course only while it is in Draft status. Once published, the course cannot be edited through the application. |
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

### 4.4 Course Editing After Publication — MVP Restriction

For the MVP, course editing is supported only while a course is in Draft status.

After successful publication:
- The course becomes available to learners.
- The Content Author cannot edit the published course through the application.
- The application must not provide an Edit action for a Published course.
- Modifying published lessons, course structure, associated assets, or UI Template settings is not supported.

This restriction avoids introducing the complexity of changing course content while learners may be actively consuming it and while learner progress is being maintained.

The behaviour for editing and republishing published courses, including the effect on active learner sessions and persisted progress, is deferred for future scope discussion.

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

**Purpose:** Ensure that the content produced by the Content Authoring layer is consistently understood and supported by the Application Rendering layer.

The Shared Content Contract establishes the agreed rules and constraints that both layers must follow. It ensures that the content authored by CA can be correctly recognized, interpreted and rendered by AR.

The contract does not create or author the course, lesson content, visualization, animation or presentation template. Those are responsibilities of Content Authoring. Instead, it ensures that the authored information conforms to what the rendering application expects and can support.

| ID and application requirement | Corresponding feature | Capabilities | Explanation and example |
|---|---|---|---|
| **SC-01. Authored course structures must be compatible with the structures recognized by the rendering application.** | Course structure consistency validation | Course hierarchy validation, module and lesson relationship validation, structural compatibility checks. | Ensures that the course, module and lesson hierarchy created through Content Authoring can be correctly recognized by Application Rendering. **Example:** If a Docker course contains modules and lessons, the contract ensures that their relationships follow the agreed structure expected by the renderer. |
| **SC-02. Authored lesson content must use content types and structures supported by the rendering application.** | Lesson content compatibility validation | Content type validation, structural validation, supported element validation and content compatibility checks. | Ensures that lesson elements created by the authoring layer can be correctly recognized and displayed by the rendering layer. **Example:** If a Docker lesson contains headings, paragraphs, steps and warnings, the contract ensures that these elements follow the agreed representation expected by the renderer. |
| **SC-03. Course and content elements must be identifiable consistently across both layers.** | Content identity and reference validation | Identifier uniqueness checks, identifier consistency checks, reference integrity validation and reference resolution checks. | Ensures that both layers refer to the same course, module, lesson and content elements without relying on their displayed names. **Example:** A lesson identified as `docker-container-lifecycle` retains a consistent identifier when the rendering application reads it, even if its displayed title changes. |
| **SC-04. Authored visualization information must be compatible with the visualization data expected by the rendering application.** | Visualization compatibility validation | Entity type validation, relationship validation, visualization structure validation and configuration compatibility checks. | Ensures that the visualization information supplied by the author can be correctly interpreted by the renderer. **Example:** If the author defines a Container entity connected to an Image entity, the contract ensures that the entity types and relationship follow the agreed representation expected by the visualization renderer. |
| **SC-05. Authored interactive sequences, states and transitions must be compatible with the rendering application's supported interaction and animation mechanisms.** | Interaction and animation compatibility validation | State validation, event validation, transition validation, sequence validation and interaction compatibility checks. | Ensures that the states and transitions configured by the author can be correctly interpreted and processed by the rendering application. **Example:** If the author configures a sequence showing an image being selected, a container being created and the container entering a running state, the contract ensures that the sequence follows the agreed representation expected by the renderer. |
| **SC-06. Capabilities required by authored content must be supported by the rendering application.** | Capability compatibility validation | Capability identification, capability availability checks, dependency validation and capability compatibility checks. | Ensures that the rendering application has the capabilities required to present the authored content. The required capabilities may be derived from the authored content; this does not necessarily require the author to select them manually. **Example:** If a Docker lesson contains visualization and animation information, the contract helps verify that the rendering application supports the required visualization and animation capabilities. |
| **SC-07. The UI template selected and configured during authoring must be recognized and supported by the rendering application.** | UI template compatibility validation | Template identification validation, template availability checks, configuration validation and template compatibility checks. | Ensures that the template selected by the author can be recognized and correctly used by the rendering application. **Example:** If the author selects the `learning-studio` template for a Docker course, the contract ensures that the renderer recognizes the template identifier and receives a compatible configuration. |
| **SC-08. Externally provided learning assets associated with authored content must have valid and resolvable references.** | Asset reference validation | Asset identifier validation, asset type validation, reference integrity checks and asset availability or resolution checks. | Ensures that assets associated with lessons can be correctly identified and retrieved by the rendering application. **Example:** If a Docker lesson references an externally supplied architecture image, the contract ensures that the reference is valid and can be resolved by the renderer. This does not define how renderer-generated diagrams are drawn. |
| **SC-09. Authored content must be validated against the agreed content rules before it is accepted or published.** | Shared content validation | Required-field validation, structural validation, type constraints, reference constraints and compatibility validation. | Ensures that invalid or incompatible content is detected before it reaches the learner. The contract provides the rules for validation, while the application executes the checks and reports errors. **Example:** If a Docker lesson references a visualization entity that does not exist, the application detects the invalid reference using the agreed contract rules. |
| **SC-10. Authored learning content must remain independent of implementation-specific details of the rendering application.** | Application-independent content representation | Separation of content and presentation, framework-independent content structures, implementation-independent content representation and compatibility validation. | Ensures that learning content is represented independently of the internal frontend technology used by the rendering application. The author defines the learning content without needing to know how the renderer implements its presentation. **Example:** A Docker lesson containing headings, paragraphs, steps and visualization information is authored as structured content rather than being tied directly to React components or frontend-specific code. |

## 10. Shared Content Contract — review notes

### 10.1 SC-04 versus AR-03 — Visualization compatibility versus visual rendering

- **CA-05:** The author defines the visualization information, including entities and relationships.
- **SC-04:** Ensures that the authored visualization information follows the agreed representation expected by the renderer.
- **AR-03:** Recognizes that information and renders the actual visualization.

**Example:** The author defines a Docker Image entity and a Container entity and specifies their relationship. The contract checks that the authored information is compatible with what the visualization renderer expects. The rendering application then draws the diagram.

### 10.2 CA-06 versus SC-05 versus AR-06 — Animation responsibility split

| Responsibility | What it does | Docker example |
|---|---|---|
| Content Authoring — CA-06 | Author defines the intended animation sequence, states and transitions. | Defines image selection → container creation → running state. |
| Shared Content Contract — SC-05 | Checks that the authored sequence, states and transitions follow the agreed representation supported by the renderer. | Validates that the sequence can be interpreted by the rendering application. |
| Application Rendering — AR-06 | Recognizes and plays the animation sequence. | Visually animates the container creation sequence. |

### 10.3 SC-06 — Capability compatibility does not mean duplicate authoring

CA-09 was removed as a separate authoring requirement because requiring authors to manually select capabilities could duplicate work already covered by CA-04, CA-05 and CA-06.

SC-06 has a different responsibility. It ensures that the capabilities required by authored content are available and supported by the rendering application.

For example, if a lesson contains visualization and animation information, the application must have compatible visualization and animation capabilities to present that lesson.

The author defines the learning content. The system can identify the required capabilities from that content, and the contract helps validate compatibility with the renderer.

### 10.4 SC-07 — Template selection versus template compatibility

- **CA-08:** The author selects and configures a supported presentation template.
- **SC-07:** Ensures that the selected template and its configuration are recognized and supported by the rendering application.
- **AR-13:** Uses the selected template to render the course.

For example, if the author selects the `learning-studio` template, the contract checks that the renderer recognizes that template and supports its configuration. The renderer is responsible for displaying the course using it.

### 10.5 SC-09 — Validation rules versus validation execution

- **Content Authoring:** Creates or corrects the authored content.
- **Shared Content Contract:** Provides the agreed rules and constraints used to check content consistency and compatibility.
- **Application:** Executes validation against those rules and reports errors.

The contract does not itself execute validation. It provides the common expectations against which the application checks authored content.

**Example:** If a lesson references a visualization entity that does not exist, the application detects and reports the invalid reference using the agreed contract rules.

### 10.6 SC-10 — Content independence from rendering implementation

The author should define learning content without depending on the internal implementation of the rendering application.

The contract helps maintain this separation by ensuring that authored content uses an implementation-independent representation.

For example, a Docker lesson should describe its headings, paragraphs, steps and visualization information as structured learning content, rather than requiring the author to write React-specific components or frontend-specific code.

## 11. How the three responsibilities connect

Consider one Docker example:

1. **Content Authoring:** The author creates a Docker lesson, defines its steps, specifies Image and Container entities, configures the intended animation sequence and selects a UI template.
2. **Shared Content Contract:** Ensures that the authored course structure, content types, visualization information, animation sequences, identifiers and template selection follow the agreed rules and are compatible with what the rendering application expects.
3. **Application Rendering:** Reads the authored content and selected template, displays the lesson, draws the Docker diagram, plays the animation and allows the learner to navigate between steps.

## 12. Consolidated responsibility boundaries

| Concern | Content Authoring (CA) | Shared Content Contract (SC) | Application Rendering (AR) |
|---|---|---|---|
| Course structure | Creates courses, modules and lessons. | Validates that the authored course/module/lesson hierarchy is compatible with the structure recognized by the renderer. | Recognizes, displays and provides navigation through the hierarchy. |
| Lesson content | Authors headings, text, sections, steps and callouts. | Validates that authored content elements use supported types and structures. | Recognizes, interprets and displays the content. |
| Visualization | Defines visual entities, relationships and relevant data. | Validates that authored visualization information is compatible with the renderer's expectations. | Recognizes the visualization information and generates and displays the visual representation. |
| Animation | Defines intended states, transitions and sequences. | Validates that authored states, transitions and sequences are compatible with the renderer's expectations. | Recognizes and plays the animation. |
| UI templates | Selects and configures a supported template. | Validates that the selected template and its configuration are recognized and supported by the renderer. | Recognizes and renders the course using the selected template. |
| External assets | Associates externally provided assets with content, where supported. | Validates that asset references are valid and resolvable. | Retrieves and displays the referenced assets. |
| Capabilities | Authors the content that requires particular learning capabilities. | Validates that capabilities required by authored content are supported by the rendering application. | Provides the required rendering and interaction capabilities. |
| Validation | Creates or corrects content based on reported errors. | Provides the agreed rules and constraints used for validation. | Executes validation and reports errors. |
| Learner progress | Authors the learning content and maintains its content identity. | Ensures that shared content identifiers remain consistent where they are used as references for progress tracking. | Tracks and presents learner progress. |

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
