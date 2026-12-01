# Reusable, Content-Driven Learning Platform

**Project architecture and research blueprint**  
**Date:** 26 November 2026  
**Status:** Research synthesis and proposal; application implementation has not started.

## 1. Vision and requirements

Build one cohesive learning application with two logically independent internal layers joined by a shared content contract:

1. **Content Layer** consists of independently organized course folders and files, plus application modules that discover, load, validate, and supply their content to the renderer.
2. **Application / Rendering Layer** consumes that content and presents it through reusable learning components.

Both layers live in the same application and deployment. They have separate responsibilities, code organization, and dependency boundaries, but do not create additional architectural layers or require separate applications or services. Modules for authoring, validation, catalog/persistence, routing, progress, and rendering remain internal modules within these two logical layers. The course files follow the same agreed folder structure and content contract. This does not decide how authors create or edit those files, and does not require a separate authoring application.

### Course folders and files

Keep courses independent so changes to one course do not require changes to another. A new course should mainly be added by creating its folder and providing content in the agreed format. For example:

```text
content/
├── kubernetes/
│   ├── course.yaml
│   ├── modules/
│   │   └── fundamentals/
│   │       ├── module.yaml
│   │       └── lessons/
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

This layout is an example, not a final decision. The exact folders and file formats will be chosen during architecture and implementation planning. Each course will have its own metadata, modules, lessons, learning material, and assets, while following the shared content contract. Each course declares a schema version identifying the content format it uses; this is not a version or release number for the course itself. The application validates course content against a supported schema version and clearly reports invalid content or unsupported versions. A migration mechanism is not a Version 1 requirement; consider one later only if an actual breaking schema change requires it.

### Reusable framework and reference experience

The reference application is our blueprint for Version 1. Our objective is to reproduce its existing user experience and functionality as closely as possible.

Do not independently invent, redesign, simplify, or omit UI components, interactions, layouts, or learning features. Before deciding what components to implement, use the reverse-engineering evidence to identify the reference application's actual:

- UI components and their responsibilities.
- Content presentation capabilities.
- Layout, spacing, and visual design.
- Navigation and interactions.
- Learning features and progress tracking.
- Supported content types.

Recreate these capabilities in our application framework while separating course-specific content from reusable application logic. The components and capabilities identified in the reference application form the initial supported framework; do not assume or introduce an arbitrary Version 1 component set. Base the initial implementation on verified reference capabilities. Record unverified behavior or implementation details as open research items instead of presenting assumptions as facts. See the [product capability inventory](reports/designed-to-scale/product-capability-inventory.md), [visualization inventory](reports/designed-to-scale/visualization-inventory.md), and [reference content model](reports/designed-to-scale/reference-content-model.md) for the current evidence and its confidence limits.

The reference shows Practice, Design Lab, and Cheatsheets as “coming soon”; these are not verified as working learning features. Reproduce functionality that is actually available, and preserve the observed unavailable or coming-soon states where relevant rather than inventing functionality for those sections.

For future extensions:

- A new course or lesson using existing framework capabilities requires content changes only; core application logic stays unchanged.
- If a future course needs a capability that the framework does not provide, implement it as a generic, reusable application component, not a course-specific renderer. Make it available to any course that needs it.
- Define the new capability's content representation or configuration in the shared content contract so any course can use it, while preserving compatibility with existing courses.

**Key principle:** First replicate what the reference developer has built. Then make that learning experience reusable across independently supplied courses. Extend the framework only when a genuine new capability is required.

The visualization inventory contains confirmed and representative patterns, but not a complete specification of every reference visualization. Before finalizing the visualization renderer or its content representation, representative reference scenes must be compared for:

- scene structure and SVG/rendering layers;
- entities and relationships such as nodes, connections, arrows, labels, counters, containers, and metrics;
- complete step states and direct backward restoration;
- animation targets, ordering, timing, pause/replay behavior, and reduced-motion behavior;
- Fit, Replay, Pause/Play, Fullscreen, timeline navigation, and step/lesson interactions;
- desktop, tablet, and mobile scaling, labels, overflow, and theme behavior.

Verified reference behavior is distinct from proposed implementation. Treat proposed primitives and candidate data models as unfinalized until this investigation is complete. Do not introduce a universal diagram language or infer that all visual patterns share one formal primitive set. [The visualization deep dive](reports/designed-to-scale/visualization-deep-dive.md) records the completed investigation and unresolved evidence gaps.

### Learner progress

Keep one learner progress experience and match the behavior observed in the reference. Course files describe all available lessons and their order; learner progress is separate data recording completed lesson IDs and the learner's current position. Where applicable, reproduce the observed module and course completion counts, last learning position, and recent lesson history. Match the behavior, not the reference's internal storage keys or implementation details. Do not add a second tracker or progress features without evidence or justification. Completing 4 of 10 lessons changes learner progress, not course files: all 10 lessons remain in the course package.

The first platform design must therefore support independent course folders, schema-versioned content, reusable application components, reference-aligned learning and progress behavior, responsive presentation, and clear content validation—without course-specific rendering branches or arbitrary course-supplied JavaScript.

The following update behavior is a **recommended platform policy, not reference behavior** and requires a product decision:

- Use stable course, module, and lesson identifiers as the keys for progress.
- Preserve existing completion and current-position records when a lesson is renamed or reordered.
- Adding or reordering lessons must not automatically complete or uncomplete existing lessons.
- Removing a lesson should retain its historical completion record, but it must not be presented as currently available.
- An existing completed lesson remains completed unless an explicit recertification or reset policy is approved.
- Changes to lesson content or steps do not, by themselves, erase prior completion.
- Course and module completion counts are derived from the intersection of current course content and valid learner records.

Stable IDs must not be reused for new content. Display titles, summaries, ordering, and module membership may change independently of progress identity.

## 2. Research basis and confidence

This document synthesizes the existing investigation in [`reports/designed-to-scale/`](reports/designed-to-scale/), the captured deployment assets, isolated REA browser replays on 26 November, and static analysis of the hash-matched deployment bundle. It does not claim access to the reference developer's private source repository.

Confidence labels:

- **Verified observation:** directly visible in the site, captured assets, or recorded browser behavior.
- **Inference:** best explanation of observed structure; not proof of the original source architecture.
- **Unknown:** evidence does not answer the question.
- **Recommendation:** design proposed for our platform, not a feature attributed to the reference.

The saved entry HTML and primary JS/CSS asset identities were checked against the live deployment on 25 November; the captured main JS and CSS SHA-256 values match the live files. The 26 November isolated page load rendered the same lesson and requested the HTML, hashed JS/CSS, local fonts, and favicon. This is a page-load observation, not a complete network audit.

REA analyzed the saved deployment directory as inert text (no application code execution), Evidence `ev_bf31ccc8b8e9b2490711f625774b511c7b970e1c6fed4ce0bfa36e3aaa6d09a6`. Analysis covered one JavaScript source and was partial for semantic graph relationships; the inline bootstrap in `index.html` was not analyzed. The previously configured REA CDP endpoint was unreachable, but REA-owned isolated Chromium replays were available for today's follow-up. Those replays supplement the saved artifacts; they do not provide access to the reference developer's source repository.

## 3. Reference application overview

The reference application is **Designed to Scale**, accessible at `https://designed-to-scale.vercel.app/`. It contains a course titled **System Design**, comprising 9 modules, 40 lessons, and 445 reported steps.
Each lesson presents a structured learning experience that combines step-specific diagrams, a timeline, a guide, learning objectives, metrics where relevant, and lesson navigation controls.

### 3.1 Observed architecture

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

### 3.2 Main components and responsibilities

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

### 3.3 Learning experience

- **Navigation:** `#/lesson-id/step`; timeline, Back/Next, search, course tree, and browser history move between steps. Deep links restore tested lesson/step state.
- **Progress:** Reaching a tested recap marks the lesson complete and updates course/module counts. Completion is reflected in browser-local state. The REA capture hashed storage values, so the exact persisted representation was not independently verified in that replay; reset behavior remains unknown.
- **Interactive presentation:** Animated SVG stage with pause, replay, and fullscreen controls; lesson content changes by step. Pause/Play behavior was tested, while replay, fullscreen, fit/zoom details, and some animation edge cases remain to be verified.
- **Search:** Dialog/combobox results include recent, lesson, step, and concept groups; keyboard selection and empty state were tested.
- **Preferences:** Light/dark theme and language selection persist locally. The entry bootstrap applies theme and initializes the selected language before the main UI paints. The captured HTML lists 21 locale IDs, including yue, which maps to Traditional Chinese. Some earlier reports describe this as 22 locales by counting the alias separately; the distinction is between locale IDs and the reported count, not necessarily 22 distinct languages.
- **Responsive behavior:** Desktop, tablet, and stacked/mobile layouts were directly exercised; the sidebar becomes a drawer on narrower layouts.
- **Offline/PWA:** A manifest exists. No active service worker or Cache Storage was observed in the tested context. However, REA's default launch environment blocks service workers, so these captures cannot establish service-worker behavior or offline capability.
- **Accessibility:** Semantic controls, roles, keyboard flows, and focus behavior are partially documented. A full accessibility audit was not completed.

### 3.4 26 November REA follow-up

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

## 4. Reference technology stack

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

## 5. Course structure and content management in the reference

### 5.1 What the evidence shows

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

For our implementation, we should reuse the reference's learning experience and structured lesson presentation without assuming that its content-delivery architecture supports our requirement for adding courses through content alone. Course extensibility must be designed and verified independently.

## 6. Proposed architecture for our platform

### 6.1 System boundary

The target is one cohesive application with two logical internal layers. The content contract is the interface between them: validation produces conforming published course packages, and the renderer consumes validated course data. Course authoring and runtime draft persistence are conditional on the selected publishing workflow. The modules shown in the diagram are internal responsibilities, not additional architectural layers. It shows responsibility and data flow, not separate deployments or services.

Course creation and publication require an explicit project decision between two workflows:

- **Option A — file-based publishing:** authors edit course files outside or alongside the application repository. Validation is run on the draft files; validated content is included in a build or deployment. The deployed application discovers and loads the published content. This workflow does not require a database or separate content service.
- **Option B — in-app publishing:** authors edit content through an authoring interface inside the same application. Draft content is persisted by an application repository/persistence capability, validation and preview use the shared loader and renderer, and a successfully created published snapshot is made discoverable.

These options are unresolved. A browser-only SPA cannot directly modify its deployed static assets or create a durable published snapshot in browser storage alone. If Option B is selected later, the same application/deployment may include server-side persistence capabilities, such as an application repository or authenticated endpoints, but that would be a justified runtime capability rather than a separate content application or service. No database or service choice is made here.

```mermaid
flowchart LR
    subgraph App["One learning application and deployment"]
        subgraph Content["Content Layer"]
            Validator[Schema and asset validation]
            Catalog[Published course catalog]
            Repository[Course repository and loader]
            Validator --> Repository
            Repository --> Catalog

            subgraph OptionA["Option A — file-based publishing"]
                CourseFiles[Course files]
                Build[Build/deployment]
                PublishedPackage[Published package]
                CourseFiles --> Validator
                Validator --> Build
                Build --> PublishedPackage
                PublishedPackage --> Repository
            end

            subgraph OptionB["Option B — conditional in-app publishing"]
                Editor[Course authoring]
                Store[(Draft and published package persistence)]
                Editor --> Validator
                Validator --> Store
                Store --> Repository
            end
        end

        Contract[Versioned content contract]

        subgraph Rendering["Application / Rendering Layer"]
            Domain[Course, lesson, route and progress state]
            Renderer[Shared lesson and block renderers]
            Player[Course navigation and lesson player]
            Preview[Authoring preview through shared loader and renderer]
            LearnerState[(Local progress/preferences)]
            Domain --> Renderer --> Player
            Domain <--> LearnerState
            Preview --> Renderer
        end

        Contract -. validates .- Validator
        Contract -. defines loaded models .- Repository
        Contract -. consumed by .- Domain
        Repository --> Domain
        Repository --> Preview
        Validator --> Preview
        Editor -. conditional preview .-> Preview
    end
```

### 6.2 Content contract and authoring format

**Recommendation:** Use a versioned, data-only package with a small course manifest and separate module, lesson, and asset files. YAML and Markdown with typed YAML/JSON payloads are candidates, not a finalized format. Finalize them only after the conceptual model and validation boundaries are established.

This balances readability for course authors with strict validation and generic rendering. Do not use MDX or arbitrary JavaScript as the default content format: authors should express content, not import application components.

#### Conceptual content model

The logical content model and physical file representation are separate decisions:

- **Course metadata** defines identity, title, description, author/publisher information, course-level configuration, supported locales, and the content schema version. It is the basis for catalog discovery.
- **Course catalog** is the application-facing index of discoverable courses and package versions. It is distinct from the course manifest and must not be duplicated as the source of course identity or lesson hierarchy.
- **Module metadata** defines stable module identity, title, order, and membership. It does not own learner completion state.
- **Lesson metadata** defines stable lesson identity, module membership, title, duration/level fields, objectives, and ordered step membership.
- **Lesson steps** define the timeline position and associate guide content, metric values, visualization state, and navigation information for one learning state.
- **Learning content** may be represented by guide blocks, callouts, changes, recap text, takeaways, goals, or localized text. These examples are illustrative, not an approved Version 1 schema.
- **Visualization data** would define a step's rendering intent, entities/relationships, state, animation targets, and potentially an accessibility description. The exact scene format remains open, and an accessibility description is proposed content-model consideration rather than a verified reference field.
- **Assets** are referenced files such as images or fonts; course code must not dynamically import arbitrary application components or supply executable JavaScript.
- **Application configuration** controls the deployed application's supported schema versions, renderer registry, locale behavior, theme, routing, progress adapter, and catalog source. It is application responsibility, not course metadata.
- **Learner progress** is separate runtime data keyed by stable course, module, and lesson IDs. It is neither lesson content nor course publication state.

- The terms **section** and **topic** are not confirmed reference concepts and must not be interpreted as required hierarchy levels. A future authoring outline may use different terminology if later evidence supports it.

The course manifest is the package entry point for metadata and package compatibility. The catalog discovers and selects manifests/packages; it should reference a manifest/package identifier rather than reproduce all lesson content. The repository and, where selected, its persistence adapter own loading published package records and validation; runtime draft writing is conditional on Option B. The exact YAML/Markdown/JSON mapping of these concepts is illustrative and not final.

### Initial authoring scope

The initial authoring workflow is to be decided, but file-based authoring is a valid starting point: maintain draft course folders and files in a repository or app-managed draft store, validate and preview them, then publish a versioned package. This workflow must not require a visual authoring editor or an authoring backend.

A future authoring interface may provide course metadata editing, a module and lesson outline, typed-block editing, visualization and asset management, locale status, validation feedback, and publish/version actions. It is not required to establish "section" or "topic" as reference hierarchy concepts. If an authoring UI is implemented, it remains conditional and is not automatically mandatory for Version 1; it remains an internal feature/route of the same application. Authoring and learner access may have separate routes and permissions, but they share one application boundary and deployment.

Every draft preview uses the same package loader, schema validation, compatibility checks, and rendering components as learner delivery. A preview that can bypass validation or use a separate renderer is not an acceptable implementation.

Do not define the Version 1 content types from a speculative starter list. The [product capability inventory](reports/designed-to-scale/product-capability-inventory.md) and [visualization inventory](reports/designed-to-scale/visualization-inventory.md) are the evidence authority for deciding which content types Version 1 must support. The list in this section is illustrative until the final reference-backed content-type decision is made. Treat inferred or unverified details as open questions rather than silently making them Version 1 requirements. A later course may reveal a genuine missing capability; add it once as a generic renderer and contract type, never as a course-specific branch.

Every course manifest includes a schema version. The Content Layer validates each course against a version supported by the application and clearly reports invalid content or an unsupported version. Additive content types should preserve existing course compatibility where possible. Do not build a migration framework in advance; decide how to handle migrations if an actual breaking schema change arises.

For diagrams and animations, use only behavior and presentation established as verified reference behavior. Pause/Play was observed and tested in the reference, but its complete behavior across representative visualization scenes may still require investigation. Replay, Fit, and Fullscreen require further verification. Reduced-motion behavior requires investigation. Accessibility and responsive behavior should reproduce verified reference behavior, while proposed improvements remain subject to approval. The exact data shape remains an implementation decision to validate against representative reference scenes; do not make an additional diagram format or renderer a Version 1 requirement without evidence. A new course using supported capabilities remains content-only; a genuinely new generic interaction capability extends the shared renderer, not a course-specific implementation.

Illustrative package shape (not a final folder or file-format decision):

```text
content/
  kubernetes/
    course.yaml             # metadata, including schemaVersion
    modules/
      fundamentals/
        module.yaml
        lessons/
          pods-and-deployments.md
    assets/
  docker/
    course.yaml
    modules/
    assets/
  signoz/
    course.yaml
    modules/
    assets/
```

The exact package layout and file formats remain to be decided. Whatever format is chosen, use the same structure and schema rules for every course. Validate stable IDs, references, required fields, content type declarations, supported locales, diagram node references, and asset paths before publication. Keep the source locale complete; allow translations to fall back to it. Return clear errors for malformed files, missing references, and unsupported schema versions.

### 6.3 Data flow and adding a course

#### Publishing lifecycle

The expected lifecycle is:

1. **Course creation:** an author creates a course package and stable catalog/course/module/lesson identifiers.
2. **Draft editing:** drafts modify metadata, hierarchy, learning content, visualization data, translations, and assets without changing published packages.
3. **Content validation:** the validator checks the schema version, package structure, stable IDs, references, supported content types, asset paths, locales, and visualization/renderer compatibility.
4. **Preview:** the package is loaded through the same repository/loader and shared renderers used for learner delivery, and reported validation errors are visible to the author.
5. **Publication:** a complete immutable published package snapshot is created and the discoverable catalog entry is updated only after successful validation and storage/build inclusion.
6. **Published-package discovery:** the application catalog resolves the published manifest/package selected for the deployed application or environment.
7. **Course updates:** Option A authors update course files and produce a new build/deployment; Option B authors edit persisted drafts, validate and preview them, then publish a new package version rather than silently overwriting the published snapshot.
8. **Version handling and rollback:** package versions, schema compatibility, and rollback are resolved inside the application boundary. Rollback should select a known published snapshot. A migration framework is not required for Version 1; migration, compatibility, or deprecation policy is a later decision tied to an actual breaking schema change.

Under Option A, steps 1–4 are completed against repository/build content and step 5 occurs by creating a validated build/deployment containing the package. Under Option B, draft persistence and snapshot creation occur through application-authoring and repository capabilities; browser-only code alone cannot publish static deployment assets.

The publishing integrity requirement is simple: the catalog may reference only a complete, validated, successfully stored/published snapshot. If snapshot creation or storage fails, the catalog must not expose or replace a published entry with the incomplete snapshot.

Draft and published content are distinct states. Draft packages must not appear in learner discovery. Learner progress is separate and remains valid across package updates according to the proposed stable-ID policy above.

The course catalog, course manifest, repository, and persistence adapter have separate roles:

- the **catalog** lists discoverable courses and points to package/manifests or package IDs;
- the **course manifest** describes one course package and its compatibility metadata;
- the **repository** resolves, validates, loads, and publishes package records; under Option B it may also support conditional draft create/update/delete operations;
- the **persistence adapter** implements storage details behind the repository. It may use versioned files or, if Option B is selected, an app-managed persistence capability. No database or backend implementation is established here.

These components live within the one application. A separate content service or database is not established as a requirement; adding persistence infrastructure is allowed only when repository requirements justify it.

**No-core-rendering-change acceptance test:** Create a second, deliberately different course using only the Content Layer and existing content types; publish it; confirm the same application can discover and render it without edits to core rendering/application logic. If course data is bundled with the app, its normal release may still be required. Track any required renderer changes as a reusable platform capability, never as a course-specific exception.

### 6.4 Schema, content-type, and renderer compatibility

These are distinct compatibility checks:

- **Schema validation** verifies the package's structure and fields against a supported content schema.
- **Supported content types** identify declared data kinds. Paragraphs, lists, tables, callouts, metric bindings, and visualization definitions are illustrative examples only. The reference capability inventory determines which types are required for Version 1.
- **Renderer capability** verifies that a registered application renderer can present every supported content type and required interaction.
- **Package/application compatibility** verifies the package schema version and required capabilities against the deployed application.

Schema validity does not prove that the application has a renderer. Unsupported content types must produce a clear validation or loading error identifying the package, lesson, step, content type, and missing capability. They must not be silently omitted or replaced with course-specific fallback behavior.

When an existing package requires no unsupported capabilities and uses a schema version with the declared compatibility window, it should continue to load when the application gains additive features. Breaking schema or renderer changes require an explicit compatibility decision. No migration framework is mandated in advance.

### 6.5 Error handling and degraded states

The application should distinguish content authoring/validation errors from learner runtime errors and present actionable, non-destructive states:

- **Invalid course packages:** show package and file-level validation errors in authoring; do not publish or discover the package to learners.
- **Missing lessons or references:** report the stable ID and source location, and block package publication. A learner deep link to missing content should show a recoverable unknown-route state.
- **Missing assets:** report the asset path and owning lesson/package during validation and preview; do not silently publish broken references.
- **Invalid lesson routes:** normalize or reject unknown course/lesson/step routes, provide an existing-course fallback where possible, and avoid stale or misleading progress updates.
- **Unsupported schema versions:** reject loading with an explicit schema/version message, not with partial rendering or silent fallback.
- **Unsupported content types:** report the type and missing renderer capability; do not omit it silently.
- **Course loading failures:** keep the application shell and navigation usable, show an isolated course-load error, and allow retry or selection of another available course.
- **Invalid saved learner progress:** ignore or quarantine records that cannot be associated with a valid stable ID or step, preserve valid unrelated records, and continue with a safe initial position. Reset or migration policies require a product decision.

## 7. Recommended implementation stack

These are recommendations for our platform, not technologies attributed to the reference.

| Layer | Recommendation | Reason |
|---|---|---|
| Application | One React + TypeScript + Vite application with internal Content Layer and Application / Rendering Layer modules | Reusable typed UI and clear dependency boundaries without splitting the product into separate applications or deployments. |
| Authoring | Conditional: an authoring route/feature may be added within the same application, using the shared contract and renderer for preview | A UI is not automatically mandatory for Version 1; file-based authoring remains possible. |
| Routing | React Router with course/lesson/step route segments | Supports deep links, history, and a course namespace; route identity should include course ID. |
| Styling | CSS Modules plus design tokens and logical CSS properties | Keeps the renderer themeable and responsive without requiring course-specific styles. |
| Content | YAML + Markdown for human-authored metadata/prose; JSON/YAML typed payloads for interactions | Readable authoring with machine validation; no executable course source. |
| Validation | JSON Schema 2020-12 + AJV; shared/generated TypeScript types | One contract can be checked in authoring, CI, publishing, and loading. |
| Rich text | `unified`/`remark` pipeline with a constrained plugin set | Converts Markdown to a known block model and supports safe previews. |
| Reference-supported content and examples | Render only through presentation capabilities confirmed in the reference inventory; defer any additional code/command component until verified or approved as a future generic extension | Keeps the Version 1 component set evidence-based and course content separate from renderer logic. |
| Diagrams | Reproduce the reference's observed diagram and animation behavior; finalize renderer and data format against representative scenes | Preserves the reference experience without assuming an additional diagram format or arbitrary primitive set. |
| Course delivery | Versioned JSON/Markdown/assets packages and a catalog managed by the Content Layer; the loader reads them through the contract | Keeps data out of rendering logic and supports content updates through the same application's normal release process. |
| Repository abstraction | A shared repository reads, validates, resolves, and loads published packages; draft create/update/delete operations are included only if Option B is selected | Supports either published build assets or conditional in-app draft persistence without preselecting a database or backend. |
| Progress | One course-aware tracker with learner state stored separately from course files; browser storage is an initial option | Preserves the reference experience and prevents learner completion state from modifying course content. |
| Hosting | One application deployment containing authoring, content access, and learner rendering | Keeps both layers in one cohesive application. The content repository's persistence mechanism is an implementation decision; a separate web app or service is not required. |

## 8. Proposed repository structure

```text
/
├── src/
│   ├── app/                      # one application shell and route composition
│   ├── content-layer/
│   │   ├── authoring/            # optional under Option B; course editor workflows
│   │   ├── contract/             # schema definitions and compatibility checks
│   │   ├── validation/           # schema, link, asset, and locale checks
│   │   ├── repository/           # shared discovery/loading; optional draft persistence
│   │   └── publishing/           # optional under Option B; in-app package/catalog updates
│   ├── application/
│   │   ├── domain/               # route, progress, search, and preference state
│   │   └── rendering/            # shared lesson, block, and visualization renderers
│   └── design-system/            # shared accessible UI primitives and tokens
├── content/                      # illustrative; final package layout is undecided
│   ├── catalog.yaml
│   ├── kubernetes/
│   │   ├── course.yaml           # includes schemaVersion
│   │   ├── modules/
│   │   └── assets/
│   ├── docker/
│   └── signoz/
├── tooling/
│   └── validate-content/
└── tests/
    ├── content-contract/
    └── course-rendering-fixtures/
```

Both layers are modules in the same application project. The repository structure above is conceptual and incomplete: it does not designate the final persistence implementation or prove that draft/published storage is repository-backed. The `authoring/` and `publishing/` directories are workflow-dependent and are needed only if Option B is selected; Option A requires shared validation, published-package discovery/loading, and rendering, but not runtime draft-writing modules. Each independent course folder contains its metadata, modules, lessons, learning material, and assets; the example tree and persistence locations are not final. The Content Layer validates and supplies those files through the shared contract. Learner progress remains separate from course files. Routing, progress behavior, search, responsive layout, and rendering belong to application modules. Course packages are data only and must not import application components or renderer internals.

## 9. Implementation roadmap

1. **Product and authoring decisions:** identify author roles, review/publishing permissions, and localization needs; document course requirements that fall outside the reference-backed framework for a separate future capability decision.
2. **Reference contract decisions:** decide the folder/file structure and define the conceptual course, module, lesson, step, learning-content, visualization, asset, and application-configuration boundaries. Finalize schemas only for content types verified by the reference.
3. **Application foundation:** recreate the reference's shared shell, visual design, course navigation, lesson player, step timeline, guide, interactions, progress presentation, responsive behavior, and accessibility as closely as possible.
4. **Content validation and preview:** implement schema/version checks, reference/asset checks, clear unsupported-capability errors, and preview through the production loader and renderer.
5. **Content Layer MVP:** implement the selected initial authoring workflow, supported content blocks, asset management, draft/published separation, and repository/persistence boundaries inside the same application.
6. **Publishing and discovery:** publish immutable package versions, update the catalog, load published packages, and verify second-course onboarding without core rendering changes. A normal application release may still be needed when content is bundled.
7. **Learning and compatibility:** implement the reusable content types and the reference-aligned progress experience with learner state outside course files. Test that renderer/content extensions do not invalidate existing course packages.
8. **Operational readiness:** add loading/error states, accessibility checks, performance budgets, review workflow where approved, and optional identity/progress sync only if required. Defer migration tooling until a real breaking schema change requires it.

Before dependent implementation begins, record these decision gates:

- **Visualization gate:** complete representative reference scene investigation, including scene structures, state changes, animation lifecycle, controls, responsive behavior, and accessibility, before finalizing the visualization contract or renderer capability list.
- **Authoring/persistence gate:** select Option A or Option B and identify the persistence boundary before implementing the Content Layer MVP. This is a project-owner decision; no database or content service is assumed.
- **Schema gate:** finalize the required Version 1 content types from the reference capability inventory before locking the content schema. Illustrative examples in this document do not themselves open a gate or establish a requirement.

Do not begin with a universal diagram language or a backend CMS. Keep the content format as small as the reference's actual capabilities allow, but do not narrow Version 1 by omitting reference features. Keep the detailed schema open where evidence is incomplete and validate it against representative lessons and scenes.

### 9.1 High-level testing strategy

Testing follows the same boundaries as the architecture:

1. **Content contract validation:** validate representative valid and invalid packages, schema versions, stable IDs, references, supported content types, asset paths, locales, and missing visualization/renderer capabilities.
2. **Course package loading:** test discovery, manifest loading, draft/published separation, package updates, rollback selection, and course loading failures through the repository/persistence adapter.
3. **Representative reference lesson rendering:** test lessons that cover request/data flow, caching/counters, load balancing, ring/partitioning, replication/consensus, queues, storage, and tables/indexes where those capabilities are in scope.
4. **Visualization investigation and behavior:** after reference behavior is established, test step entry and direct restoration, backwards navigation, and the Replay, Pause/Play, Fit, and Fullscreen controls that are confirmed in scope. Test metric transitions, themes, reduced motion, and representative desktop/tablet/mobile layouts only to the extent established by the reference evidence; proposed improvements require separate approval.
5. **Learner progress persistence:** test completion, last/recent position, course/module counts, stable-ID behavior, invalid saved records, and the proposed update policies for added, renamed, reordered, and removed lessons.
6. **Responsive and accessibility behavior:** reproduce verified desktop, tablet, and stack/mobile layouts and complete the reference investigation for intermediate sizes and overflow. Proposed accessibility or responsive improvements are separate decisions, not implicit Version 1 requirements.
7. **Second-course onboarding:** treat a deliberately different second course using existing content types as a fundamental acceptance test. It must be discoverable and renderable by content/package changes only; any missing reusable capability must be implemented as generic framework capability.

## 10. Verified findings, assumptions, and unanswered questions

### Verified findings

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

### Assumptions/recommendations for our design

- Keep the catalog and course repository inside the application boundary; the initial backing store may be versioned files or an app-managed store. A separate content service is not required.
- Keep content package versions compatible with explicit renderer/schema versions.
- Consider file-based authoring as the initial workflow. A structured authoring UI is optional and, if added, must use the Content Layer repository and shared preview path; neither is a separately deployed authoring product.
- Require a second course to pass the no-core-code-change test before declaring the architecture content-driven.
- Use stable progress IDs and do not erase existing completion or current-position records merely because lesson text or ordering changes. The detailed update policy remains a decision for human approval.

### Unanswered questions

#### Project-owner decisions

- What authoring roles, review/approval workflow, and publishing permissions are needed?
- Which persistence adapter should the in-app Content Layer use for creating, updating, and removing course packages?
- Should Version 1 begin with file-based authoring, an internal authoring UI, or both, and how should drafts be stored?
- What catalog/package metadata is required for discovery, environments, locales, and staged publication?
- What final folder/file structure and content format should every course use?
- Which schema versions should the application support, and what compatibility window is needed when the schema changes?
- Should content updates be immediate at runtime or released through staged package versions?
- What is the approved policy for preserving progress when lessons are added, removed, renamed, or reordered, and for changed content in completed lessons?
- How should course/module counts handle removed lessons or packages with stale learner records?
- If a future course needs exercise interactions beyond the reference-backed framework, should they execute commands or only simulate/illustrate them?
- Which translations are required at launch, and who maintains them?
- Is learner progress local-only, exportable, or synchronized across devices?
- What requirements exist for offline use, account access, analytics, and learner data retention?

#### Further technical and reference investigation

- Which visualization types are essential for the first courses, and what accessibility descriptions do they require?
- What exact scene format, state-transition format, animation target model, and renderer registry are required after representative scene inspection?
- How should Fit, replay, pause, and fullscreen be verified at the native interaction level across desktop, tablet, and mobile?
- When should a specialized reusable renderer be approved instead of using generic primitives?
- For the reference, the original source tree, package manifest, formal content schema, course-authoring workflow, exact build/deployment pipeline, complete API surface, response payloads for today's captures, and source-level localization contract remain unavailable or unverified.

## 11. Research references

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

