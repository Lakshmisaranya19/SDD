# Reusable, Content-Driven Learning Platform

**Project architecture and research blueprint**  
**Date:** 1 December 2026  
**Status:** Multi-reference research synthesis and proposed template-driven architecture; implementation has not started.

## 1. Vision and requirements

Build one reusable learning application that can deliver courses with different learning experiences without creating a separate application or course-specific rendering implementation for each subject.

The platform has two logically independent internal layers joined by a shared, versioned content contract:

1. **Content Layer** contains independently organized course packages and the modules that discover, validate, load, and supply those packages.
2. **Application / Rendering Layer** contains the shared learning experience, reusable capabilities, UI Templates, and renderers that present validated course content.

Both layers live in the same application and deployment. Their modules have separate responsibilities and dependency boundaries; they are not separate applications, services, or additional top-level architectural layers.

### 1.1 The reference set

The initial product research covers eight applications built by the same developer:

1. Protocol Explorer
2. Designed to Scale
3. Byte-Sized Algorithms
4. Electronics 101
5. Learn Arduino
6. RoverKit
7. Learn ESP32
8. Backcountry 101

These applications are reference inputs, not eight separate products to clone independently. Their common patterns help identify the shared learning foundation. Their differences help identify optional capabilities, specialized learning capabilities, and distinct UI Templates.

**Designed to Scale is one reference in this set. It is not the mandatory layout or visual baseline for every course.** Its detailed technical investigation remains useful evidence about that application, but its specific lesson-player structure, SVG scenes, course tree, metrics, and progress behavior must not automatically become universal requirements.

### 1.2 Platform objective

The platform must separate three concerns:

- **Course content — what is being taught:** course/module/lesson structure, explanations, steps, learning material, visualization data, and assets.
- **Capabilities — what the application can do:** navigation, progress, search, playback, diagrams, simulation, telemetry, checklists, code/pseudocode presentation, and other supported interactions.
- **UI Templates — how the experience is arranged:** the layout and composition that place navigation, learning content, visualizations, controls, and supporting information into a coherent learning experience.

A course selects a suitable UI Template and declares the capabilities its learning experience requires. The application resolves those declarations against its supported template and capability registries. The template arranges the relevant regions; reusable capability renderers provide the behavior.

A template must not become a course-specific page implementation. A capability must not be tied to one template if it can be reused elsewhere. Course files must not import application components or contain arbitrary executable JavaScript.

### 1.3 Shared learning foundation

The initial shared foundation should cover the patterns observed across the reference set:

- course, module, lesson, and step/section navigation, where applicable;
- structured learning content and contextual explanations;
- a consistent application shell and responsive behavior;
- route or URL-based access to relevant learning locations;
- language selection/localization support;
- a common mechanism for loading and validating course packages;
- a learner-state boundary separate from course content.

The exact hierarchy and labels must remain flexible. The references do not all use the same instructional structure, so the platform must not force every course into a single fixed sequence of module → lesson → step if a selected template or content model requires a different stage-based presentation.

### 1.4 UI Templates and capabilities

A **UI Template** is a reusable presentation composition. It defines the regions, layout, and relationships between navigation, primary learning content, visual learning areas, explanations, controls, and supporting panels.

A **capability** is a reusable behavior or presentation function that a template can host. Examples found in the reference set include progress tracking, search, theme switching, playback controls, checklists, metrics/telemetry, code or pseudocode presentation, 2D/3D visualizations, and interactive simulation.

The first candidate template families are:

- **Learning Studio:** structured course navigation with a primary learning/visual area and contextual explanation or timeline.
- **Interactive Workbench:** a central interactive environment with supporting inspectors, component details, controls, or reference information.
- **Technical Simulation Studio:** a technical visualization coordinated with protocol details, sequence information, logs, or telemetry.
- **Guided Instruction:** a stage-based demonstration with instructions, explanation, tips, checklists, and safety/troubleshooting guidance.

These are candidate families derived from the observed applications, not final implementation commitments. Validate the composition and required regions against the actual references before locking the template contract. A reference application may combine characteristics of more than one family.

**Key principle:** capabilities define what can happen; templates define where and how those capabilities appear; course content defines the subject being taught.

### 1.5 Course independence and extensibility

Keep courses independent so changes to one course do not require changes to another. A new course should mainly be added by creating a course package that follows the shared content contract, selects a supported template, and uses supported capabilities.

For example:

```text
content/
├── kubernetes/
│   ├── course.yaml
│   ├── modules/
│   └── assets/
├── docker/
│   ├── course.yaml
│   ├── modules/
│   └── assets/
└── signoz/
    ├── course.yaml
    ├── modules/
    └── assets/
```

This layout is illustrative, not a final decision. Each course has its own metadata, learning structure, material, and assets, while following the shared content contract. Each package declares a content schema version; this is not a course release number. The application validates packages against supported schema versions and clearly reports invalid content or unsupported versions.

For future extensions:

- A new course using existing templates and capabilities should require content changes only; core application logic stays unchanged.
- If a course needs a capability the platform does not provide, implement it as a generic reusable application capability, not a course-specific renderer.
- If a course needs a genuinely different composition, assess whether an existing template can be configured or whether a new reusable template family is justified.
- Define the new capability's or template's supported content/configuration contract so other courses can use it where appropriate.
- Do not add a template or capability merely because a course has different subject matter; add one when the learning interaction or presentation composition genuinely differs.

### 1.6 Evidence boundary

The feature comparison is based on the supplied AI-extracted inventory of the eight applications. Treat it as research input, not as a complete source-code audit or proof that an unlisted feature is absent. Preserve the distinction between directly observed behavior, extracted descriptions, inference, and proposed platform design. Record uncertain behavior as an open research item rather than turning it into a requirement.

The detailed Designed to Scale investigation later in this document remains a reference-specific case study. It must not override the broader eight-application objective.

The first platform design must support independent course packages, schema-versioned content, reusable capabilities, multiple UI Templates, responsive presentation, and clear compatibility/validation behavior—without course-specific rendering branches or arbitrary course-supplied JavaScript.

## 2. Research basis and confidence

This architecture is informed by two complementary evidence sets:

1. **Cross-application feature inventory:** an AI-extracted inventory of the eight reference applications listed in Section 1. It is used to compare visible learning patterns, identify recurring capabilities, and propose candidate UI Template families.
2. **Designed to Scale technical investigation:** the captured deployment assets, browser observations, and static analysis described in Sections 3–5. This provides deeper technical evidence about one reference application only.

These evidence sets have different levels of depth. The cross-application inventory is a comparative feature summary; it is not equivalent to eight complete technical reverse-engineering investigations. The Designed to Scale investigation is deeper, but its findings must not be generalized to the other seven applications without evidence.

Confidence labels:

- **Verified observation:** directly visible in the relevant site, captured assets, or recorded browser behavior.
- **Inventory-reported feature:** described in the supplied cross-application feature inventory; not independently re-tested in this architecture document.
- **Inference:** a reasonable explanation or grouping of observed patterns; not proof of the original developer's source architecture.
- **Unknown:** available evidence does not answer the question.
- **Recommendation:** proposed design for our platform, not a feature attributed to a reference application.

### 2.1 Cross-application comparison boundaries

The supplied inventory identifies recurring patterns such as structured learning navigation, contextual explanations, visual learning areas, interactive visual behavior, and language selection. It also identifies capabilities that appear in several but not all applications, including progress/completion, search, theme switching, playback, fullscreen or panel expansion, checklists, code/pseudocode, and metrics/telemetry.

The inventory also identifies specialized learning experiences: protocol/network visualization, algorithm visualization, 3D electronics and hardware workbenches, robotics simulation, and stage-based outdoor instruction.

A feature not listed for an application means **not identified in the supplied inventory**; it does not establish that the application lacks that feature. Before a capability becomes a Version 1 requirement, confirm its behavior and scope against the relevant reference.

### 2.2 Designed to Scale evidence boundary

The detailed technical evidence in Sections 3–5 concerns Designed to Scale. It must be cited as evidence about Designed to Scale only. For example, its hash-based routes, localStorage keys, inline SVG scenes, course tree, and step/timeline model are not assumed to describe Protocol Explorer, Byte-Sized Algorithms, Electronics 101, Learn Arduino, RoverKit, Learn ESP32, or Backcountry 101.

The saved entry HTML and primary JS/CSS asset identities were checked against the live deployment on 25 November; the captured main JS and CSS SHA-256 values match the live files. The 26 November isolated page load rendered the same lesson and requested the HTML, hashed JS/CSS, local fonts, and favicon. This is a page-load observation, not a complete network audit.

REA analyzed the saved deployment directory as inert text (no application code execution), Evidence `ev_bf31ccc8b8e9b2490711f625774b511c7b970e1c6fed4ce0bfa36e3aaa6d09a6`. Analysis covered one JavaScript source and was partial for semantic graph relationships; the inline bootstrap in `index.html` was not analyzed. The previously configured REA CDP endpoint was unreachable, but REA-owned isolated Chromium replays were available for the follow-up. Those replays supplement the saved artifacts; they do not provide access to the reference developer's source repository.

## 3. Reference applications and observed learning experiences

### 3.1 Cross-application capability inventory

The eight applications demonstrate different learning experiences. The platform should preserve those differences while identifying reusable foundations and capabilities.

| Reference application | Distinctive learning experience and capabilities identified in the supplied inventory |
|---|---|
| **Protocol Explorer** | Protocol catalog; Network and Sequence views; animated packet movement; Packet Flow table; synchronized diagram, explanation, and log; playback controls and speed; protocol metadata; fullscreen/diagram-only presentation. |
| **Designed to Scale** | Course tree and module accordions; objectives and completion; step-specific animated architecture diagrams; metrics/KPI cards; insight and watch-out callouts; “What Changed” content; recap/next navigation; search, recent history, themes, and localization. |
| **Byte-Sized Algorithms** | Isometric algorithm visuals; pseudocode presentation; Steps Taken counter; concept/notice callouts; timeline navigation; time/space complexity; progress dashboard; cheatsheets and challenges; search. |
| **Electronics 101** | 3D circuit workbench; synchronized 2D schematic; Overview/Components/Circuit/Maths views; live electrical calculations; component manipulation; Picture-Book/Breadboard modes; X-ray/internal views; virtual multimeter and resistor color-band; current-flow graphs and failure states. |
| **Learn Arduino** | 3D Arduino Uno; pinout/callouts; Overview/Pinout/Example/Specifications views; code editor and Run interaction; Serial Monitor; code examples; camera controls; component reference/simulator; copyable code. |
| **RoverKit** | Bill of Materials; step-by-step robot assembly; board selection; hardware highlights; checklist; wiring/pinout; code walkthrough linked to decision flow; manual/automatic driving; obstacle placement; 3D arena; telemetry/Serial Monitor; simulator and real-car Wi-Fi target distinction. |
| **Learn ESP32** | 3D ESP32/breadboard; pinout/specifications; synchronized 2D schematic; code editor and Run interaction; Serial Monitor; virtual phone and simulated HTTP interactions; GPIO state changes; Wi-Fi/Bluetooth/ESP-NOW examples; code copy and fullscreen. |
| **Backcountry 101** | 3D instructional scenes; stage progression; Instructions/Explanation/Tips; checklists; safety warnings and troubleshooting; annotations; camera inspection; reference card sets; multi-stage demonstrations. |

The descriptions above summarize the supplied feature inventory. They are not claims that every interaction, implementation detail, or responsive state has been independently verified in this document.

### 3.1.1 Explicit four-group classification

The comparison is organized into four explicit groups. Groups 1–3 classify platform capabilities by how broadly they are shared or how specialized they are. Group 4 classifies presentation compositions (UI Templates). These groups describe different architectural concerns; Group 4 is not another capability category.

#### Group 1 — Shared learning foundation

**Recurring structure**

- organized learning content and a way to move through it;
- contextual explanation associated with the current learning item;
- a primary learning/presentation area;
- interactive navigation or state changes appropriate to the experience;
- language selection/localization support, as reported across the supplied inventory;
- a common application shell and content-loading boundary.

The exact hierarchy and visual arrangement vary. A course should not be forced into a single page composition merely because several references share navigation and explanatory content.

#### Group 2 — Reusable optional capabilities

**Present in multiple references, not universal**

- learner progress and completion;
- search or command-palette navigation;
- light/dark theme switching;
- keyboard shortcuts;
- animation playback, stepping, reset/replay, or speed controls;
- fullscreen or panel expansion;
- checklists/objectives;
- metrics, counters, telemetry, and status indicators;
- code or pseudocode presentation and interaction.

These should be independently composable capabilities. A course enables only those that serve its learning requirements and are supported by the selected template.

#### Group 3 — Specialized learning capabilities

**Subject- or interaction-specific**

- protocol and packet-flow visualization;
- algorithm-state visualization;
- 3D circuit and electrical-component simulation;
- hardware-board/pinout visualization;
- robotics assembly, driving, and arena simulation;
- synchronized 2D schematic and 3D workbench;
- simulated device/network interactions;
- stage-based safety and instructional demonstrations.

These capabilities may require specialized renderers or simulation logic. They should remain reusable platform modules rather than being embedded as course-specific page code.

### 3.1.2 Group 4 — UI Template families

Group 4 classifies how the shared foundation and selected capabilities are arranged into a learner-facing experience. The following are candidate compositions inferred from the reference experiences. They are a starting taxonomy for architecture and validation, not a finalized list or a claim that each reference maps exclusively to one template.

| Candidate UI Template | Intended composition | Reference experiences that inform it |
|---|---|---|
| **Learning Studio** | Course/module navigation alongside a primary learning area, contextual guide/explanation, and timeline or step navigation. | Designed to Scale; Byte-Sized Algorithms. |
| **Interactive Workbench** | A central interactive 2D/3D environment with supporting inspectors, component details, reference information, and controls. | Electronics 101; Learn Arduino; Learn ESP32. |
| **Technical Simulation Studio** | A technical visualization coordinated with structured details such as packet flow, sequence information, logs, metrics, or telemetry. | Protocol Explorer. |
| **Guided Instruction** | A staged demonstration with instructions, explanation, tips, checklists, annotations, and safety/troubleshooting guidance. | Backcountry 101; RoverKit. |

RoverKit combines guided assembly with a technical simulator; it may use a guided-instruction composition with an embedded workbench/simulation region. This is an example of why templates should support composition and reusable regions rather than rigid one-reference-to-one-template mapping.

### 3.1.3 Feature comparison and interpretation

| Capability | Evidence in supplied inventory |
|---|---|
| Organized learning content and navigation | Identified across all eight applications, though hierarchy and interaction differ. |
| Language selector | Reported across all eight applications. |
| Progress/completion tracking | Identified in seven applications; not identified as conventional lesson completion in Protocol Explorer. |
| Search/command palette | Identified in Protocol Explorer, Designed to Scale, and Byte-Sized Algorithms. |
| Theme switching | Identified in Designed to Scale, Byte-Sized Algorithms, and Protocol Explorer. |
| 3D/WebGL learning environment | Identified in Electronics 101, Learn Arduino, RoverKit, Learn ESP32, and Backcountry 101. |
| 2D schematic or sequence view | Identified in Protocol Explorer, Electronics 101, and Learn ESP32. |
| Code/pseudocode experience | Identified in Byte-Sized Algorithms, Learn Arduino, RoverKit, and Learn ESP32. |
| Specialized simulation | Identified in Protocol Explorer, Electronics 101, Learn Arduino, RoverKit, and Learn ESP32. |
| Checklists | Identified in Designed to Scale, RoverKit, and Backcountry 101. |
| Playback/speed controls | Identified in Protocol Explorer, RoverKit, Backcountry 101, and other animation-oriented experiences in the inventory. |
| Metrics/telemetry/counters | Identified in Designed to Scale, Protocol Explorer, Electronics 101, RoverKit, and Learn ESP32. |

A blank or unlisted item in the source inventory must not be interpreted as confirmed absence. Validate important features directly before committing them to the implementation scope.

### 3.1.4 Architecture implications

The comparison leads to the following design requirements:

1. Do not make Designed to Scale's lesson-player layout the universal application template.
2. Do not equate a course, lesson, or step with one fixed visual arrangement. Preserve a shared content model while allowing templates to present the learning sequence appropriately.
3. Keep templates separate from capability implementations. A capability such as progress, playback, telemetry, or a visualization renderer may be hosted by more than one template.
4. Keep specialized visualization/simulation implementations reusable and independently registered.
5. Let course configuration select a supported template and declare required capabilities; do not let course files import components or provide executable rendering logic.
6. Build and test the shared foundation before finalizing the template contracts.
7. Validate each candidate template against more than one representative lesson or course where possible, and record any reference-specific behavior that cannot be generalized.

### 3.2 Designed to Scale — detailed technical case study

Designed to Scale remains the most deeply investigated reference in this document. The following subsections describe that application only; they are not universal requirements for every UI Template.

The reference application is **Designed to Scale**, accessible at `https://designed-to-scale.vercel.app/`. It contains a course titled **System Design**, comprising 9 modules, 40 lessons, and 445 reported steps.
Each lesson presents a structured learning experience that combines step-specific diagrams, a timeline, a guide, learning objectives, metrics where relevant, and lesson navigation controls.

#### Observed architecture in Designed to Scale

```mermaid
flowchart TB
    Host[Observed asset host<br/>designed-to-scale.vercel.app]

    subgraph Browser["Browser runtime"]
        HTML[Entry HTML<br/>#app mount and inline bootstrap]
        Bootstrap[Pre-paint theme and language initialization]
        App[Main JavaScript bundle]
        DOM[Client-rendered application and UI]
        Store[(Browser localStorage)]
        Extra[Observed additional JavaScript resources]
        CSS[Main CSS bundle]
        Fonts[Same-origin WOFF2 local fonts]
    end

    Host -->|HTML response| HTML
    Host -->|script response| App
    Host -->|stylesheet response| CSS
    Host -->|script responses| Extra
    Host -->|font responses| Fonts

    HTML --> Bootstrap
    HTML -->|loads module| App
    HTML -->|loads stylesheet| CSS
    CSS -->|stylesheet references| Fonts
    App --> DOM
    App -.->|requests additional resources| Extra
    App <-->|read and write| Store
    Bootstrap -->|reads preferences before paint| Store
```

**Verified:** The entry HTML contains an `#app` mount point and loads the main ES module and hashed stylesheet. The HTML shell contains no application UI; browser execution builds the UI in `#app`. Hash routes represent lesson and step navigation. The inline bootstrap reads `sdt:theme` and `sdt:lang` before the main UI paints. Observed local-storage purposes are: `sdt:theme` for light/dark state, `sdt:lang` for the selected locale, `sdt:last` for the last lesson/step, `sdt:recent` for recent lesson/step history, `sdt:done` for completed lesson IDs, and `sdt:progressOpen` for progress-panel state. The same-origin main JavaScript and CSS assets, manifest, favicon, icons, and local fonts were observed in network captures. During navigation and locale-switch probes, additional UI-related and lesson-named JavaScript resources were observed being requested separately from the initial application load.

No application API requests were observed in the initial-load, reload, and other tested network captures. This does not prove that no backend or API exists.

**Not confirmed:** Authentication, analytics, telemetry, and remote synchronization.

**Partially investigated / incomplete:** Search behavior has been partially tested. Static bundle inspection found speech-synthesis code, but the readAloud feature gate was false in the captured build and no speak control appeared in the initial accessibility tree. TTS therefore appears disabled in this deployed build; exhaustive interaction and state checks were not performed.

**Incomplete technical evidence:** Dynamic chunk response bodies, complete dynamic-import trigger maps, and chunk ownership remain unavailable.

**Unverified:** Future content-update mechanisms.

**Inference:** The `vercel.app` hostname and static-looking asset paths are consistent with hosted static assets, but they do not establish the hosting provider configuration or prove that the original deployment is statically deployed or implemented by a particular framework. The original build pipeline and complete asset-loading configuration are unavailable.

#### Main components and responsibilities in Designed to Scale

| Component | Observed responsibility |
|---|---|
| Entry/bootstrap | Initializes theme and the selected language before the main application paints. |
| Header | Provides branding, Learn/Practice/Design Lab/Cheatsheets navigation controls, search, language and theme controls, and an author link. Practice, Design Lab, and Cheatsheets displayed “coming soon” in the tested flows. |
| Course tree | Displays module accordions, lesson selection, and completion counts. It changes into a drawer on narrower layouts. |
| Lesson player | Resolves lesson and step state and presents the lesson header, diagram, timeline, guide, learning objectives, metrics where relevant, and lesson navigation controls. |
| Visualization stage | Renders inline SVG scenes and exposes replay, pause, fit, and fullscreen controls. Pause/Play behavior was tested; the complete behavior of the other controls remains to be verified. |
| Search | Provides lesson, step, and concept search results, keyboard navigation, and deep-link selection. Core keyboard interactions were observed, but complete keyboard accessibility and search behavior remain partially investigated. |
| Local state | Uses browser storage to persist learner progress and preferences. No account-based functionality or remote synchronization was observed in the tested captures; their existence remains unconfirmed. |
| Locale resources | During locale-switch probes, additional same-origin JavaScript resources were requested. Bundle mappings suggest locale-related resources, but exact chunk ownership and complete loading behavior remain unverified. |

#### Learning experience in Designed to Scale

- **Navigation:** `#/lesson-id/step`; timeline, Back/Next, search, course tree, and browser history move between steps. Deep links restore tested lesson/step state.
- **Progress:** Reaching a tested recap marks the lesson complete and updates course/module counts. Completion is reflected in browser-local state. The REA capture hashed storage values, so the exact persisted representation was not independently verified in that replay; reset behavior remains unknown.
- **Interactive presentation:** Animated SVG stage with pause, replay, and fullscreen controls; lesson content changes by step. Pause/Play behavior was tested, while replay, fullscreen, fit/zoom details, and some animation edge cases remain to be verified.
- **Search:** Dialog/combobox results include recent, lesson, step, and concept groups; keyboard selection and empty state were tested.
- **Preferences:** Light/dark theme and language selection persist locally. The entry bootstrap applies theme and initializes the selected language before the main UI paints. The captured HTML lists 21 locale IDs, including yue, which maps to Traditional Chinese. Some earlier reports describe this as 22 locales by counting the alias separately; the distinction is between locale IDs and the reported count, not necessarily 22 distinct languages.
- **Responsive behavior:** Desktop, tablet, and stacked/mobile layouts were directly exercised; the sidebar becomes a drawer on narrower layouts.
- **Offline/PWA:** A manifest exists. No active service worker or Cache Storage was observed in the tested context. However, REA's default launch environment blocks service workers, so these captures cannot establish service-worker behavior or offline capability.
- **Accessibility:** Semantic controls, roles, keyboard flows, and focus behavior are partially documented. A full accessibility audit was not completed.

#### 26 November REA follow-up for Designed to Scale

These are controlled replays in provider-owned Chromium, not observations of the user's browser profile. Network capture included request/response metadata but not response bodies; only the declared paths, status, resource types, rendered accessibility trees, and tested UI states are established.

| Follow-up | Evidence | Finding and boundary |
|---|---|---|
| Initial page load | `ev_e65050ff4c3c9b5afdbac4f2531d7fdac5a841e513d68fb7f790ea7edc5beedb` |  Eleven requests to the reference origin were observed, all returning 2xx responses. These included the page, scripts, stylesheet, fonts, manifest, and other resources. No console or page-error events were recorded in this flow. This is one page-load capture, not a complete API audit. |
| Completion and progress | `ev_14e902e5db3919a1fffe1d5270b049f5059f6f519c087c4699b6de2efbd29dc1` | Selecting the tested recap displayed `1 / 40` and `1/3` for Foundations; the expanded progress panel showed module counts and no reset control in that state. Storage values were hashed, so the exact persisted representation is not reported. This reconfirms the tested completion path but leaves reset behavior unresolved. |
| Spanish locale | `ev_13754a58c2e44f3c89bec60fb3edf445786e87959b98e2bf93cb1eca761a51fe` | Selecting Spanish translated the interface and lesson while keeping the route. Sixteen requests were observed, all same-origin and 2xx. Three script paths were `ui-BRJ4JvhW.js`, `request-lifecycle-C6fLr-m8.js`, and `latency-throughput-B4d-ZZqv.js`; no API origin was observed in this flow. This supports runtime loading of additional UI-related and lesson-associated JavaScript resources during locale switching, but does not establish their exact contents or prove the absence of APIs in other flows. |
| Direct Spanish lesson route | `ev_4c20133c3e7db2b90212fbd9fef2df9baeae7d457e3aa31c1bd01a60f4596870` | Opening `#/caching/1` with Spanish selected rendered the Spanish Caché lesson (step 1 of 13) and its objectives/interactive stage. Fourteen requests were observed, all same-origin and returning 2xx responses. The browser requested assets/caching-CuJZmXh9.js as a script and received a 200 response. This confirms a route-named lesson asset is served alongside the rendered lesson, but the response body was not captured, so its exact contents remain unknown. |
| TTS implementation gate | Static inspection of the separately retained JavaScript bundle `index-BeXJu_A0.js`; runtime UI snapshot from `ev_e65050ff4c3c9b5afdbac4f2531d7fdac5a841e513d68fb7f790ea7edc5beedb` | The bundle contains speech-synthesis code but sets the `readAloud` feature gate to false; no speak control appeared in the initial accessibility tree. TTS therefore appears disabled in this deployed build. No exhaustive interaction/state check was performed. |

**A failed probe is not a product finding:** In a separate replay, the click locator for the translated Caché sidebar link timed out (`ev_4d5d07f6784cf6ac8d5f6f7cf91731ff5630ede37f686c4fbaceb9b3ca753ae8`). The Spanish UI and full course tree were captured before the timeout, but that failed click is excluded as evidence of lesson navigation. The direct-route replay above verifies the route independently.

REA launches used isolated, provider-owned Chromium processes that were cleaned up at scenario completion. The captures do not establish service-worker/offline behavior because REA's default launch environment blocks service workers. No response bodies were requested, so these captures do not independently reveal the data schema or exact content payload.

## 4. Designed to Scale: observed technology stack

The findings in this section describe Designed to Scale only. They are not assumptions about the technology stacks of the other seven reference applications.

| Area | Finding | Confidence and boundary |
|---|---|---|
| Frontend | Client-rendered browser SPA | Verified from entry HTML, DOM, and runtime page. |
| Build output | Vite-like hashed ES module/CSS output and module-preload code | Verified fingerprint in the captured output; original build config is unavailable. |
| Language | Shipped application code is JavaScript | Verified. Whether original source was JavaScript or TypeScript is unknown. |
| UI framework | No React/Vue framework was identified in the inspected bundle; the observed code uses DOM APIs and HTML templates. | Strong inference for a custom/vanilla DOM implementation, not definitive proof that no framework was used elsewhere. |
| Styling | Hashed CSS asset, custom class-based layouts/animations, local JetBrains Mono fonts | Verified in captured assets. No UI styling library was identified in the inspected assets. |
| Content authoring | No CMS, authoring UI, or formal published schema was observed | Verified only within the public app and captured artifact scope. |
| Content representation | English curriculum and lesson records appear as JavaScript data objects. Additional same-origin JavaScript resources are requested during locale switching; bundle mappings suggest locale-related resources, but exact chunk ownership and loading behavior remain unverified. | Bundle observation plus runtime corroboration. Exact original source files and editorial workflow are unknown. |
| Data storage | Observed course-related JavaScript assets are served from the same origin; localStorage stores observed preferences and progress state. | Verified for observed assets and keys. No remote content API was observed in tested flows. |
| Backend/API | No application API requests were observed in the initial-load, reload, and other tested network captures. | Bounded negative result; not proof no backend exists for untested flows. |
| Hosting | `vercel.app` URL and static-looking assets | Hostname verified; Vercel deployment pipeline/configuration is unknown. |
| Other | Web app manifest, inline SVG, browser history/hash routing | Verified. Service-worker/offline behavior is unknown. |

## 5. Course structure and content management: Designed to Scale evidence

This section records the content structure inferred from the Designed to Scale bundle. It is not a universal content hierarchy for all eight reference applications. The platform's shared content contract must be broad enough to support the different instructional structures identified in Section 3, while avoiding assumptions about source schemas that were not observed.

### 5.1 What the Designed to Scale evidence shows

The captured bundle defines a module array containing the 9 module IDs and their lesson IDs/titles, plus lesson records containing metadata and ordered step data. A lesson record can include:

- ID, title, summary, duration, level, metric keys, and objectives.
- An ordered `steps` array with step title, chapter, heading, body, callout/change notes, metrics.
- Scene data describing entities, links, and animation flows.
- Recap and next-lesson content.

Each lesson step can contain scene state for that step, including the entities to display, their links, and the animation flows associated with the step.

The renderer uses a shared stage/control shell and generic-looking scene primitives (for example blocks, devices, databases, queues, connections, and flows). The presentation is consistent, but it does not prove that every possible subject can be represented without renderer changes.

The main bundle contains a large dynamic-import map: 820 unique chunk targets in the captured asset—20 targets per each of 40 lesson slugs, plus 20 UI-locale targets. The chunk names and REA's locale replay support suggest dynamically loaded localized UI and lesson assets. This is an inference about chunk roles, not a recovered source schema. The English course definitions are present in the main bundle. During the Spanish selection replay, the browser requested the UI chunk and chunks named for the current and next lessons; a direct route to Caché requested `caching-CuJZmXh9.js` with status 200. This corroborates per-lesson chunk delivery, but without response bodies does not establish which lesson data, UI code, or both each chunk contains.

### 5.2 How a new reference course appears to be added

The public evidence does **not** show a supported “upload a course” workflow, runtime course registry, or content-only publishing interface. The observed bundle has one System Design curriculum and its lesson data compiled into the application assets. Therefore:

- A new course is **not demonstrated to be addable by supplying content alone**.
- Based on the observed bundle, adding a course appears to require incorporating its course/module/lesson definitions into the application build and publishing updated assets. A separate content-authoring or publishing workflow was not observed.
- New or translated lesson chunks may also need to be generated and included in the build. The exact translation and build process is unknown.
- New visualization behavior beyond the shared scene model may require application logic.

These findings are evidence-based inferences from the shipped bundle. Because the original repository and build pipeline are unavailable, the exact authoring workflow and whether source content was maintained in separate files before bundling remain unknown.

For our implementation, the Designed to Scale findings are one input to the broader reference synthesis. Reuse only the capabilities and presentation patterns that are confirmed as relevant to the shared platform or to a specific approved UI Template; do not assume its content-delivery architecture supports our requirement for adding courses through content alone. Course extensibility must be designed and verified independently.

## 6. Proposed architecture for our platform

### 6.1 System boundary and responsibilities

The target remains one cohesive application with two logical internal layers. The Content Layer supplies validated course packages. The Application / Rendering Layer interprets the package's learning structure, resolves its selected UI Template and required capabilities, and renders the learning experience.

UI Templates and capabilities are internal modules of the Application / Rendering Layer. They do not create additional top-level architectural layers or separate deployments.

**Responsibility boundaries**

| Responsibility | Owns |
|---|---|
| Course package | Course metadata, instructional structure, learning content, visualization/simulation data, assets, and declarations of supported presentation requirements. |
| Content contract | The versioned data model and rules that course packages must follow. |
| Catalog and repository | Discovering, resolving, validating, and loading published course packages. |
| Application domain | Current course/lesson/stage/step state, routes, learner progress, preferences, and capability availability. |
| Capability registry | The set of reusable capabilities supported by the deployed application and their compatibility requirements. |
| Capability renderer/module | The implementation of a capability, such as progress, playback, checklist, telemetry, diagram, or a specialized simulator. |
| UI Template registry | The supported presentation compositions and their required regions/slots. |
| UI Template | The arrangement of shared application regions and selected capability renderers into a learning experience. |
| Design system | Shared visual primitives, tokens, responsive rules, and accessible controls used by templates and capabilities. |

A UI Template controls composition and presentation. It must not own course-specific lesson data, learner progress policy, or the internal implementation of every capability it displays. Capabilities must not assume that they are hosted by only one template.

### 6.2 Target architecture and rendering flow

```mermaid
flowchart TB
    subgraph Content["Content Layer"]
        Packages[Independent course packages]
        Contract[Versioned content contract]
        Validator[Schema and compatibility validation]
        Catalog[Published course catalog]
        Repository[Course repository and loader]
        Packages --> Validator
        Contract -. validates .-> Validator
        Validator --> Repository
        Repository --> Catalog
    end

    subgraph App["Application / Rendering Layer"]
        Domain[Course and learner state]
        Resolver[Template and capability resolver]
        TemplateRegistry[UI Template registry]
        CapabilityRegistry[Capability registry]
        Templates[Selected UI Template]
        Capabilities[Reusable capability modules/renderers]
        DesignSystem[Shared design system]
        Player[Rendered learning experience]

        Domain --> Resolver
        TemplateRegistry --> Resolver
        CapabilityRegistry --> Resolver
        Resolver --> Templates
        Resolver --> Capabilities
        Templates --> Player
        Capabilities --> Player
        DesignSystem --> Templates
        DesignSystem --> Capabilities
    end

    Catalog --> Domain
    Repository --> Domain
    Contract -. defines package models .-> Domain
```

**Runtime sequence**

1. The learner opens the application or a course deep link.
2. The catalog resolves the requested published course package.
3. The repository loads and validates the package against its declared schema version.
4. The application resolves the course's selected UI Template.
5. The capability resolver checks that every required capability is registered and compatible with the deployed application.
6. The selected template creates the presentation composition and places supported capability renderers into its defined regions.
7. The application supplies the relevant course content and current learner state to those renderers.
8. Navigation, progress, preferences, and interactive state are updated through application-owned domain/state interfaces—not by mutating course files.

If the selected template or a required capability is unavailable, the application must report a clear compatibility error. It must not silently substitute a different template or omit a required learning interaction.

### 6.3 UI Template model

A UI Template is a named, versioned, reusable composition. It defines:

- the overall layout and its responsive behavior;
- the regions or slots available to display learning content and capabilities;
- relationships between primary and supporting regions;
- which regions are required or optional;
- supported navigation and interaction patterns;
- constraints on which capability categories can be hosted in each region;
- template-specific configuration that changes presentation without introducing course-specific code.

A template does **not** define the subject matter, own the course hierarchy, or implement the behavior of every capability it hosts.

#### Candidate template responsibilities

| Candidate template | Composition responsibility | Example regions that may be required |
|---|---|---|
| Learning Studio | Coordinates course navigation, learning content, visual explanation, and step progression. | Course navigation; primary learning area; guide/explanation; step/timeline navigation. |
| Interactive Workbench | Makes an interactive environment the primary focus and provides supporting inspection/control areas. | Main workbench; component/property inspector; controls; reference/details panel. |
| Technical Simulation Studio | Coordinates a technical visualization with structured operational/technical information. | Main visualization; protocol/sequence/details panel; event/log or telemetry area; playback controls. |
| Guided Instruction | Presents an ordered instructional sequence with guidance and completion/safety support. | Stage/scene area; instructions; explanation/tips; checklist or reference panel; stage navigation. |

These region names are conceptual examples, not approved component names or a finalized template schema. The exact composition must be validated against the reference applications. A template may support optional regions and configurable placement where evidence shows that the composition needs it.

#### Template selection

The course package may declare a template identifier and configuration. The application owns the actual template implementation and registry. Course content must never supply a React component, HTML template, CSS, or executable JavaScript.

Illustrative declaration only:

```yaml
presentation:
  template:
    id: learning-studio
    version: 1
    config: {}
  capabilities:
    required:
      - step-navigation
      - contextual-guide
    optional:
      - progress
      - search
```

This is a conceptual example, not a finalized schema. Capability identifiers, version semantics, configuration shape, and whether capabilities are declared at course, module, lesson, or individual learning-item scope must be decided during contract design. Avoid repeating declarations unnecessarily: define defaults at the narrowest scope that reflects the actual requirement, and allow a lesson to override them only where justified.

The application must validate that the selected template version exists and that the template can host the declared capabilities. An unsupported template or incompatible configuration must produce an actionable validation error.

### 6.4 Capability model and registry

A capability is an independently reusable application function. Capabilities may be shared by several templates and may be optional or required depending on the learning experience.

**Candidate capability groups**

| Group | Examples from the reference inventory | Architectural treatment |
|---|---|---|
| Navigation and learning state | Course/module/lesson navigation, step or stage navigation, deep links, progress/completion, recent/current position | Shared application capabilities with a consistent domain/state boundary. |
| Learning presentation | Contextual explanation, callouts, objectives, recap, reference cards, tables, metrics/counters | Reusable content renderers or presentation modules. |
| Learner controls | Search, theme selection, language selection, playback, speed, reset/replay, fullscreen, panel expansion, keyboard shortcuts | Independent controls/preferences capabilities; include only where supported and useful. |
| Visual learning | Diagram/sequence/network views, 2D schematics, 3D scenes, annotations, camera inspection | Renderer interfaces with specialized implementations where required. |
| Simulation and interaction | Packet movement, circuit manipulation, GPIO state changes, device/network simulation, robot assembly/driving | Specialized reusable simulation modules with explicit supported interaction contracts. |
| Technical information | Code/pseudocode, pinouts, component specifications, logs, Serial Monitor, telemetry | Reusable panels/renderers; do not assume every template or course needs them. |
| Guided learning | Checklists, safety warnings, tips, troubleshooting, stage completion | Reusable guidance capabilities hosted by suitable templates. |

The registry should describe each capability's identifier, supported version, required data contract, dependencies, supported template regions, and whether it is required or optional for a given package. The exact registry shape is an implementation decision.

**Capability compatibility rules**

- A course can request only capabilities supported by the deployed application.
- A template can host only capabilities compatible with its regions and interaction model.
- A capability may be used by multiple templates if its contract allows it.
- Specialized renderers must expose stable, documented input/output contracts rather than leaking internal component details into course data.
- A missing required capability blocks publication or loading with a clear error.
- An optional capability may be omitted only when the package explicitly allows that behavior; do not silently drop a required feature.
- Adding a new specialized capability should not require a new course-specific branch or force unrelated courses to adopt it.

### 6.5 Content contract and authoring format

**Recommendation:** Use a versioned, data-only course package with a small course manifest and separate module, lesson, learning-item, and asset files. YAML and Markdown with typed YAML/JSON payloads are candidates, not a finalized format. Finalize the format only after the cross-reference content model and the initial template/capability contracts are established.

The logical content model must support different instructional patterns without forcing every reference into Designed to Scale's exact lesson/step structure. Candidate concepts include:

- **Course metadata:** identity, title, description, publisher, supported locales, package/schema version, and presentation defaults.
- **Module or grouping metadata:** stable identity, title, order, and membership where the course uses such groupings.
- **Learning item:** a stable unit of instruction. Depending on the template and course, it may be a lesson, stage, activity, or another agreed instructional unit. Do not create multiple hierarchy levels unless real course requirements justify them.
- **Ordered learning sequence:** steps, stages, or states that support the selected instructional pattern.
- **Learning content:** explanatory text, callouts, instructions, tips, objectives, recap, reference information, and other evidence-backed content types.
- **Visualization/simulation data:** structured state and configuration consumed by a registered renderer or simulator. The exact data contracts remain open until representative reference experiences are examined.
- **Presentation declaration:** selected UI Template and its supported configuration, plus required/optional capability declarations.
- **Assets:** referenced images, fonts, or other static learning assets; course code must not dynamically import application components or supply executable JavaScript.
- **Localization:** source locale and translations, with explicit fallback behavior.
- **Learner progress:** separate runtime data keyed by stable identifiers; never stored as course content or publication state.

The course manifest and catalog have separate responsibilities. The manifest describes one package and its compatibility metadata. The catalog discovers published packages and points to their manifests/package identifiers. The repository loads package content. Learner progress remains separate from both.

Do not use MDX or arbitrary JavaScript as the default course format. Authors should declare learning content and supported configuration, not write application code.

### 6.6 Authoring and publishing options

Course creation and publication require an explicit project decision between two workflows:

- **Option A — file-based publishing:** authors edit course files outside or alongside the application repository. Validation and preview run against those files; validated content is included in a build or deployment. The deployed application discovers and loads the published packages. This does not require a database or separate content service.
- **Option B — in-app publishing:** authors edit content through an authoring interface inside the same application. Draft content is persisted by an application repository/persistence capability; validation and preview use the shared loader, template resolver, capability registry, and renderers; publication creates a validated package snapshot.

These options remain unresolved. A browser-only SPA cannot directly modify its deployed static assets or create a durable published snapshot in browser storage alone. If Option B is selected, server-side persistence may be required within the same application boundary. No database or separate content service is selected here.

Every draft preview must use the same package loader, schema validation, compatibility checks, template resolver, capability registry, and renderers as learner delivery. A preview that bypasses those boundaries is not acceptable.

### 6.7 Publishing lifecycle and integrity

The expected lifecycle is:

1. **Course creation:** create a package with stable identifiers and a supported template/capability declaration.
2. **Draft editing:** modify metadata, instructional structure, learning content, visualization/simulation data, translations, and assets.
3. **Content validation:** validate schema version, package structure, IDs, references, content types, template compatibility, capability availability, asset paths, and locale rules.
4. **Preview:** load the draft through the production loader and render it with the same template and capability implementations used by learners.
5. **Publication:** create an immutable validated package snapshot and update the discoverable catalog only after successful publication.
6. **Discovery:** the application resolves the published package through the catalog.
7. **Updates:** publish a new package version rather than silently mutating an existing published snapshot.
8. **Rollback:** select a previously published, known-good package snapshot.

The catalog may reference only a complete, validated, successfully stored/published snapshot. If snapshot creation or storage fails, the catalog must not expose the incomplete snapshot.

### 6.8 Schema, template, capability, and package compatibility

These are distinct compatibility checks:

- **Schema validation:** verifies package structure and fields against a supported content schema.
- **Content-type support:** verifies that declared learning-content and data types are recognized.
- **Template compatibility:** verifies that the selected template and version exist and that the package configuration is valid.
- **Capability compatibility:** verifies that every required capability is registered, version-compatible, and hostable by the selected template.
- **Renderer compatibility:** verifies that the deployed application has a renderer for every declared supported content type and interaction.
- **Package/application compatibility:** verifies that the package's schema, template, and capability requirements are supported by the deployed application.

Schema validity alone does not prove that the application can render a package. Unsupported content types, templates, or required capabilities must produce a clear error identifying the package, learning item, declaration, and missing support. They must not be silently omitted or replaced with course-specific fallback behavior.

Additive capabilities and templates should preserve compatibility with existing packages where possible. Breaking schema, template, or capability changes require an explicit compatibility decision. Do not build a migration framework before a real breaking change requires one.

### 6.9 Learner progress and preferences

Keep learner state separate from course packages. A single progress/state mechanism should support the learning structures that the platform actually adopts, including completion and current position where applicable. Do not assume that every reference uses the same completion model: Protocol Explorer's active simulation state, for example, is not automatically equivalent to lesson completion tracking.

Recommended policy, subject to product approval:

- use stable course and learning-item identifiers as progress keys;
- store current position and completion only where the selected course experience supports those concepts;
- preserve valid progress when content is renamed or reordered;
- do not automatically mark new content complete;
- retain historical records for removed content without presenting removed content as available;
- derive displayed counts from current package content and valid learner records;
- keep preferences such as theme and language separate from course content.

Do not reproduce Designed to Scale's exact localStorage keys or storage implementation. Reproduce only the learner-facing behavior selected for our platform.

### 6.10 Error handling and degraded states

The application should distinguish authoring/validation errors from learner runtime errors:

- **Invalid course packages:** show package/file-level validation errors; do not publish or expose the package to learners.
- **Missing lessons or references:** report the stable ID and source location; block publication.
- **Missing assets:** report the asset path and owning package/learning item.
- **Invalid routes:** show a recoverable unknown-route state and avoid misleading progress updates.
- **Unsupported schema versions:** reject loading with an explicit compatibility message.
- **Unsupported templates:** identify the requested template/version and the supported alternatives; do not silently select another template.
- **Missing required capabilities:** identify the missing capability and the learning item that requires it.
- **Incompatible template/capability combinations:** report the unsupported placement or configuration.
- **Course loading failures:** keep the application shell usable and allow retry or selection of another course.
- **Invalid saved learner state:** ignore or quarantine invalid records while preserving unrelated valid records.

### 6.11 Acceptance criteria for the architecture

The architecture is not considered content-driven and template-reusable until these tests pass:

1. A course using an existing template and existing capabilities can be added through its package without edits to core rendering logic.
2. Two courses with different subjects can use the same template while supplying different content and data.
3. A course can use a different supported template without creating a course-specific application branch.
4. A reusable capability can be hosted by more than one compatible template without duplicating its implementation.
5. A specialized renderer can be added once and used by any compatible course/template combination.
6. Unsupported template, capability, schema, and content-type declarations produce explicit validation or loading errors.
7. Learner state remains separate from course packages and is not lost merely because presentation composition changes.

## 7. Recommended implementation stack

These are recommendations for our platform, not technologies attributed to the reference.

| Layer | Recommendation | Reason |
|---|---|---|
| Application | One React + TypeScript + Vite application with internal Content Layer and Application / Rendering Layer modules | Reusable typed UI and clear dependency boundaries without splitting the product into separate applications or deployments. |
| UI Templates | A template registry with versioned composition definitions and reusable layout regions | Supports different learning experiences without making one reference application's layout universal. |
| Capabilities | A capability registry with explicit contracts, versions, dependencies, and template-region compatibility | Allows optional and specialized behavior to be reused across compatible templates. |
| Authoring | Conditional: an authoring route/feature may be added within the same application, using the shared contract and renderer for preview | A UI is not automatically mandatory for Version 1; file-based authoring remains possible. |
| Routing | React Router with course/lesson/step route segments | Supports deep links, history, and a course namespace; route identity should include course ID. |
| Styling | CSS Modules plus design tokens and logical CSS properties | Keeps the renderer themeable and responsive without requiring course-specific styles. |
| Content | YAML + Markdown for human-authored metadata/prose; JSON/YAML typed payloads for interactions | Readable authoring with machine validation; no executable course source. |
| Validation | JSON Schema 2020-12 + AJV; shared/generated TypeScript types | One contract can be checked in authoring, CI, publishing, and loading. |
| Rich text | `unified`/`remark` pipeline with a constrained plugin set | Converts Markdown to a known block model and supports safe previews. |
| Reference-supported content and examples | Render only through presentation capabilities confirmed in the reference inventory; defer any additional code/command component until verified or approved as a future generic extension | Keeps the Version 1 component set evidence-based and course content separate from renderer logic. |
| Visualizations and simulations | Define renderer/simulator contracts from representative examples across the eight references; implement specialized modules only where the interaction genuinely differs | Avoids assuming one universal visualization model while keeping implementations reusable across courses and templates. |
| Course delivery | Versioned JSON/Markdown/assets packages and a catalog managed by the Content Layer; the loader reads them through the contract | Keeps data out of rendering logic and supports content updates through the same application's normal release process. |
| Repository abstraction | A shared repository reads, validates, resolves, and loads published packages; draft create/update/delete operations are included only if Option B is selected | Supports either published build assets or conditional in-app draft persistence without preselecting a database or backend. |
| Learner state | One course-aware state mechanism for supported progress, current position, and preferences; browser storage is an initial option | Keeps learner state separate from course content without assuming every reference uses identical progress behavior. |
| Hosting | One application deployment containing authoring, content access, and learner rendering | Keeps both layers in one cohesive application. The content repository's persistence mechanism is an implementation decision; a separate web app or service is not required. |

## 8. Proposed repository structure

```text
/
├── src/
│   ├── app/                         # one application shell and route composition
│   ├── content-layer/
│   │   ├── contract/                # package schemas and compatibility checks
│   │   ├── validation/              # schema, references, assets, locale checks
│   │   ├── repository/               # catalog discovery and package loading
│   │   ├── authoring/                # conditional; only if in-app authoring is selected
│   │   └── publishing/               # conditional; only if in-app publishing is selected
│   ├── application/
│   │   ├── domain/                   # course, route, learner state, preferences
│   │   ├── template-registry/        # supported template IDs and versions
│   │   ├── capability-registry/      # supported capability IDs and versions
│   │   ├── templates/
│   │   │   ├── learning-studio/
│   │   │   ├── interactive-workbench/
│   │   │   ├── technical-simulation-studio/
│   │   │   └── guided-instruction/
│   │   └── capabilities/
│   │       ├── navigation/
│   │       ├── progress/
│   │       ├── search/
│   │       ├── playback/
│   │       ├── checklist/
│   │       ├── telemetry/
│   │       └── visualization/       # specialized renderers/simulators as justified
│   ├── design-system/                # shared primitives, tokens, responsive rules
│   └── tooling/
│       └── validate-content/
├── content/                          # independent course packages
│   ├── catalog.yaml
│   ├── kubernetes/
│   ├── docker/
│   └── signoz/
└── tests/
    ├── content-contract/
    ├── template-compatibility/
    ├── capability-compatibility/
    ├── template-rendering-fixtures/
    └── course-onboarding/
```

This is a conceptual structure, not a finalized directory contract. Candidate template and capability folder names are illustrative; implement only those approved after reference validation. Templates and capabilities are application modules, not course-owned code. A template may compose capabilities through documented interfaces, but must not duplicate their underlying behavior. The Content Layer validates and supplies course packages through the shared contract. Learner state remains separate from course files.

The `authoring/` and `publishing/` directories are workflow-dependent and are needed only if in-app authoring/publishing is selected. File-based authoring requires validation, published-package discovery/loading, and rendering, but not runtime draft-writing modules.

## 9. Implementation roadmap

Implementation should proceed from shared foundations toward configurable presentation and specialized learning behavior. Do not begin by reproducing Designed to Scale as the entire platform, and do not build all eight reference applications independently.

1. **Reconcile the reference evidence:** confirm the common capability inventory, classify each item as shared foundation, reusable optional capability, or specialized capability, and record evidence gaps. Do not treat unlisted features as absent.
2. **Define the platform boundaries:** confirm the Content Layer / Application / Rendering Layer responsibilities and the separation between course content, capabilities, and UI Templates.
3. **Define the shared content foundation:** agree on stable identifiers, course/package metadata, supported instructional hierarchy, learning-item sequencing, localization, assets, and schema-version rules. Do not force all courses into one reference-specific lesson structure.
4. **Implement the application foundation:** build the shared application shell, package discovery/loading, route/domain state, responsive design-system primitives, and validation/error handling.
5. **Implement the initial reusable capabilities:** prioritize the capabilities that recur across the reference set and are needed by the first real courses. Keep optional capabilities independently configurable.
6. **Validate and define UI Template contracts:** use the candidate Learning Studio, Interactive Workbench, Technical Simulation Studio, and Guided Instruction families as hypotheses. Confirm their regions, composition, responsive behavior, and capability compatibility against representative reference experiences before locking their contracts.
7. **Implement the approved UI Templates:** create reusable compositions that arrange the shared foundation and selected capabilities. Avoid one-off page implementations for individual courses.
8. **Add specialized learning capabilities:** implement protocol, algorithm, circuit, hardware, robotics, or other specialized visualization/simulation modules only when required by the selected courses and supported by reference evidence. Register each as a reusable capability.
9. **Implement content validation and preview:** validate schema, template selection, capability availability, assets, references, and package compatibility. Preview through the same production loader, resolver, templates, and renderers used by learners.
10. **Publish and discover courses:** implement the selected authoring/publishing workflow, publish validated package versions, update the catalog, and verify package loading. A normal application release may still be required when content is bundled.
11. **Verify cross-course reuse:** onboard deliberately different courses (for example Kubernetes, Docker, and SigNoz) using existing templates and capabilities. Confirm that adding content does not require course-specific core rendering changes.
12. **Operational readiness:** test accessibility, responsive behavior, loading/error states, performance, learner-state persistence, and optional identity/progress synchronization only if required.

### 9.1 Decision gates

Record these decisions before dependent implementation begins:

- **Reference evidence gate:** identify which features are sufficiently verified for initial scope and which still require direct inspection. The supplied inventory alone is not a complete technical audit of all eight applications.
- **Content-model gate:** approve a shared instructional model that supports the observed differences without hard-coding one reference's hierarchy.
- **Capability gate:** define the initial required and optional capability set from actual course needs and reference evidence.
- **Template gate:** validate candidate template compositions and their capability regions before finalizing the template contract.
- **Visualization/simulation gate:** inspect representative scenes and interactions before finalizing any visualization or simulation data format.
- **Authoring/persistence gate:** select file-based publishing or in-app publishing and identify the persistence boundary. No database or separate content service is assumed.
- **Schema gate:** finalize required Version 1 content types and compatibility rules before locking the content schema.

Do not begin with a universal diagram language, a backend CMS, or an assumption that all courses should use the Designed to Scale layout. Keep the content format as small as the approved reference-backed capabilities allow, while allowing distinct UI Templates and specialized reusable capabilities where the learning experience requires them.

### 9.2 High-level testing strategy

Testing must validate the separation between content, capabilities, and templates:

1. **Content contract validation:** validate representative valid/invalid packages, schema versions, stable IDs, references, assets, locales, presentation declarations, and unsupported capabilities.
2. **Package loading:** test catalog discovery, manifest loading, package updates, draft/published separation, rollback selection, and loading failures.
3. **Template resolution:** test supported and unsupported template IDs/versions, template configuration validation, and responsive composition.
4. **Capability resolution:** test required/optional capability handling, dependency/version checks, template-region compatibility, and explicit errors for missing required capabilities.
5. **Cross-template capability reuse:** where a capability is designed to be shared, verify it works in more than one compatible template without duplicating its implementation.
6. **Representative reference experiences:** validate the relevant template and capability combinations against representative examples from the reference set, not only Designed to Scale.
7. **Specialized visualization/simulation behavior:** test state entry/restoration, interaction, animation lifecycle, controls, and accessibility for each approved specialized capability.
8. **Learner state:** test supported completion/current-position behavior and ensure state is separate from course files and robust to package updates.
9. **Responsive and accessibility behavior:** verify each approved template and capability across relevant desktop, tablet, and mobile layouts.
10. **Second-course onboarding:** add a deliberately different course using existing templates and capabilities. It must be discoverable and renderable by package changes only; any missing reusable capability must be implemented generically.
11. **Template-change safety:** verify that changing a course's presentation template does not corrupt course content or learner records. Any progress remapping must be an explicit product decision.

## 10. Findings, recommendations, and unanswered questions

### Cross-application findings from the supplied inventory

The following are inventory-reported findings, not claims of a complete independent technical audit:

- The eight applications share recurring patterns for presenting organized learning material, navigating instructional content, providing contextual explanations, and using visual or interactive learning areas.
- Language selection is reported across all eight applications.
- Progress/completion, search, themes, playback, checklists, metrics/telemetry, and code/pseudocode appear in subsets of the applications rather than universally.
- The references contain materially different learning interactions: protocol exploration, algorithm visualization, circuit/electronics workbenches, board/hardware learning, robotics assembly and simulation, and stage-based outdoor instruction.
- The four candidate UI Template families are an architectural grouping inferred from these differences. They require validation before becoming implementation contracts.

### Verified findings about Designed to Scale

- The Designed to Scale reference application is a client-rendered SPA with hash-based lesson/step navigation and a shared lesson-player layout.
- The captured course has 9 modules, 40 lessons, and 445 reported steps.
- The primary JS/CSS assets in the saved capture match hashes recorded from the live site on 25 November.
- Lesson data includes structured step text, objectives, metrics, callouts, and scene descriptions in the captured bundle.
- The shipped bundle contains many same-origin dynamic-import targets; initial loading and locale behavior are supported by saved network/runtime observations.
- Theme, language, progress, recent, and last-visited state are stored in browser local storage.
- The 26 November REA initial-load replay displayed the expected lesson and made 11 same-origin requests, all 2xx; it did not demonstrate an API call in that flow.
- The 26 November REA Spanish replay translated UI and lesson content in place and fetched three named JavaScript chunks, all same-origin; a direct Spanish deep link rendered the Caché lesson and requested `caching-CuJZmXh9.js` (200). API absence and chunk payload contents remain unverified outside the captured metadata.
- A controlled recap action updated visible course progress to 1/40; the tested progress panel exposed no reset control, without resolving reset behavior elsewhere.
- The TTS implementation is present in the saved bundle but gated off in that build; the initial UI snapshot has no speak control.
- The visualization deep-dive establishes inline SVG rendering, a shared stage/control shell, step-associated scene state, and representative scene patterns. Exact scene schemas, replay/pause internals, complete Fit/fullscreen behavior, and the full primitive set remain unresolved.

### Recommendations for our design

- Keep the catalog and course repository inside the application boundary; the initial backing store may be versioned files or an app-managed store. A separate content service is not required.
- Keep course content, UI Templates, and capabilities as distinct concerns with explicit contracts.
- Treat the candidate template families as hypotheses until representative reference validation is complete.
- Keep template and capability versions compatible with the package/schema versions that declare them.
- Consider file-based authoring as the initial workflow. A structured authoring UI is optional and, if added, must use the Content Layer repository and shared preview path.
- Require cross-course and cross-template reuse tests before declaring the architecture reusable.
- Use stable learner-state identifiers and do not erase valid records merely because content text or ordering changes. The detailed update policy remains a decision for human approval.

### Unanswered questions

#### Project-owner decisions

- Which courses and learning experiences are in the first delivery scope?
- Which candidate UI Templates are required for the first release, and which are deferred?
- Should courses select one template at course level, or may modules/lessons select different templates when their learning interactions genuinely require it?
- Which capabilities are required in the initial platform foundation, and which are optional or deferred?
- What authoring roles, review/approval workflow, and publishing permissions are needed?
- Which publishing workflow should Version 1 use: file-based, in-app, or a staged combination?
- What catalog/package metadata is required for discovery, environments, locales, and staged publication?
- What final folder/file structure and content format should every course use?
- Which schema, template, and capability versions should the application support, and what compatibility window is needed?
- Should content updates be immediate at runtime or released through staged package versions?
- What is the approved policy for preserving learner state when instructional items are added, removed, renamed, reordered, or moved between modules?
- Which translations are required at launch, and who maintains them?
- Is learner progress local-only, exportable, or synchronized across devices?
- What requirements exist for offline use, account access, analytics, and learner data retention?

#### Further technical and reference investigation

- For each candidate template, what exact regions, controls, responsive behaviors, and interactions are essential?
- Which capabilities can be shared across templates without changing their interaction contract?
- What template/capability configuration is necessary, and what must remain application-owned rather than course-configurable?
- Which visualization and simulation types are essential for the first courses, and what accessibility descriptions do they require?
- What exact scene format, state-transition format, animation target model, and renderer registry are required after representative scene inspection?
- How should playback, reset/replay, fullscreen, camera controls, and other reference-specific interactions be verified across desktop, tablet, and mobile?
- When should a specialized reusable renderer be approved instead of extending an existing capability?
- The cross-application inventory does not provide complete source-level evidence for all eight applications. Further inspection is required before finalizing template contracts, detailed interaction behavior, and technical implementation choices.
- For Designed to Scale specifically, the original source tree, package manifest, formal content schema, course-authoring workflow, exact build/deployment pipeline, complete API surface, response payloads for the captures, and source-level localization contract remain unavailable or unverified.

## 11. Research references

- `1-4-d-apps.txt` — supplied AI-extracted feature inventory comparing the eight reference applications; use as comparative research input, not as a complete independent technical audit.
- [`reports/designed-to-scale/REPORT.md`](reports/designed-to-scale/REPORT.md) — consolidated observations and limits.
- [`reports/designed-to-scale/investigation-status.md`](reports/designed-to-scale/investigation-status.md) — reconciled feature evidence and pending areas.
- [`reports/designed-to-scale/application-architecture.md`](reports/designed-to-scale/application-architecture.md) — architecture findings and unknowns.
- [`reports/designed-to-scale/reference-content-model.md`](reports/designed-to-scale/reference-content-model.md) — candidate hierarchy, explicitly not the reference's proven schema.
- [`reports/designed-to-scale/content-vs-application-analysis.md`](reports/designed-to-scale/content-vs-application-analysis.md) — observed content/application boundary.
- [`reports/designed-to-scale/visualization-deep-dive.md`](reports/designed-to-scale/visualization-deep-dive.md) — evidence-backed visualization investigation and unresolved visualization questions.
- [`reports/designed-to-scale/reusable-platform-architecture-proposal.md`](reports/designed-to-scale/reusable-platform-architecture-proposal.md) — prior target architecture proposal.
- [`reports/designed-to-scale/routes-and-navigation.md`](reports/designed-to-scale/routes-and-navigation.md) and [`learner-experience.md`](reports/designed-to-scale/learner-experience.md) — route and learning behavior.
- [`reports/designed-to-scale/data-and-persistence.md`](reports/designed-to-scale/data-and-persistence.md) and [`network-and-integrations.md`](reports/designed-to-scale/network-and-integrations.md) — state, network, and API limitations.
- [`reports/designed-to-scale/evidence/live-2026-11-25/index.html`](reports/designed-to-scale/evidence/live-2026-11-25/index.html), [`index-BeXJu_A0.js`](reports/designed-to-scale/evidence/live-2026-11-25/index-BeXJu_A0.js), [`index-CxX-BAVx.css`](reports/designed-to-scale/evidence/live-2026-11-25/index-CxX-BAVx.css), and [`asset-freshness.json`](reports/designed-to-scale/evidence/live-2026-11-25/asset-freshness.json) — captured deployment assets and their recorded identity.
- [`reports/designed-to-scale/lessons-raw.json`](reports/designed-to-scale/lessons-raw.json) — extracted lesson list and step names.

