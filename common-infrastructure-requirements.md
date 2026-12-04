# Common Infrastructure Requirements

## 1. Purpose

This document identifies the common infrastructure requirements of a course authoring and learning platform.

The platform supports two primary users:

- **Author:** Creates and structures course content.
- **Learner:** Accesses the published course and learns from its content.

The system provides the common infrastructure required to manage the course lifecycle, from authoring and validation to storage, publishing, retrieval, and rendering.

The objective is to identify the infrastructure capabilities required by this type of platform without tying them to a particular frontend framework, backend technology, or deployment architecture.

This document also records architectural discussions, scope decisions, assumptions, and pending confirmations so that requirements can be updated as decisions are finalized.

---

## 2. Core System Workflow

```text
          Course Author
                |
                v
        Course Authoring
                |
                v
        Content Validation
                |
                v
         Course Storage
                |
                v
         Course Publishing
                |
                v
         Course Retrieval
                |
                v
         Content Renderer
                |
                v
             Learner
```

### Workflow Explanation

1. The author creates and structures the course using the authoring interface.
2. The system validates the authored content against the agreed content contract.
3. The validated course content is stored.
4. The course is made available to learners through the publishing mechanism.
5. The learner accesses the published course.
6. The application renderer interprets the course content and displays it through the supported UI components.

---

## 3. Common Infrastructure Requirements

### A. Authoring Infrastructure

Infrastructure required to support course creation and management.

| ID | Requirement | Description |
|---|---|---|
| AI-01 | Author Authentication | Provides a mechanism to identify and authenticate course authors. Authoring functionality must be protected from unauthorized access. |
| AI-02 | Course Creation | Provides the ability to create a new course. |
| AI-03 | Draft Course Editing | Allows Content Authors to modify course content and structure while the course is in Draft status. Editing an already published course is not supported in the MVP. |
| AI-04 | Course Structure Management | Manages the organization of courses into sections, steps, and other supported content structures. |
| AI-05 | Draft Management | Supports saving and managing courses that are still being authored and are not yet published. |
| AI-06 | Content Authoring Interface | Provides the interface through which authors create and organize supported course content. |

### B. Content Management Infrastructure

Infrastructure responsible for maintaining the integrity, persistence, and availability of course content.

| ID | Requirement | Description |
|---|---|---|
| CMI-01 | Content Contract | Establishes a common structure and set of rules that authored course content must follow and that the application renderer understands. |
| CMI-02 | Content Validation | Validates authored content against the content contract to ensure that it conforms to the expected structure and supported capabilities. |
| CMI-03 | Course Persistence | Provides persistent storage for course definitions and their associated content. |
| CMI-04 | Course Version Management | Maintains different versions of course content and supports identifying changes between versions. This is an additive requirement and is not included in the current MVP scope. |
| CMI-05 | Publishing Management | Controls the transition of a course from draft to a published state. |
| CMI-06 | Content Retrieval | Provides mechanisms to retrieve the appropriate course content when requested by the learner application. |
| CMI-07 | Asset Management | Manages supporting assets required by course content, such as images, SVGs, and other media resources. Includes asset uploading, storage, and retrieval. |
| CMI-08 | Content Contract Compatibility | Ensures that authored content conforms to the capabilities and expectations of the application renderer. |

### C. Learner Infrastructure

Infrastructure required to make published courses accessible to learners.

| ID | Requirement | Description |
|---|---|---|
| LI-01 | Learner Authentication | Provides a mechanism to identify and authenticate learners. Whether learner authentication is required in the MVP is pending confirmation. |
| LI-02 | Course Discovery | Allows learners to discover and access available courses. |
| LI-03 | Course Retrieval | Retrieves the published course content required for the learner experience. |
| LI-04 | Course Rendering | Provides the application runtime that interprets the authored course content, resolves associated asset references, and displays the course using the supported UI components. |
| LI-05 | Course Progress Indication | Displays the learner's current position and progress within a course. Progress is maintained at the application level and does not require persistent database storage in the MVP. |

### D. Shared Platform Infrastructure

Infrastructure capabilities that support authoring and learner-facing operations.

| ID | Requirement | Description |
|---|---|---|
| SPI-01 | Backend APIs | Provides interfaces through which authoring and learner applications communicate with backend services. |
| SPI-02 | Database Management | Provides structured and persistent storage for platform data, including course information, metadata, and user information where applicable. PostgreSQL is the planned database technology. |
| SPI-03 | Object Storage | Provides storage for uploaded files and media assets associated with courses. Dynamic author asset uploads to object storage are selected for the current MVP direction. |
| SPI-04 | Authorization | Controls access to platform resources based on user roles and permissions. Authoring operations must be protected. Learner-related authorization requirements depend on the learner authentication decision. |
| SPI-05 | Logging | Records application and system events to support debugging and operational visibility. |
| SPI-06 | Monitoring | Tracks application and infrastructure health, availability, and performance. |
| SPI-07 | Error Handling | Provides consistent handling and reporting of application and infrastructure errors. |
| SPI-08 | Backup and Recovery | Protects persistent course data, application-related data, and learner-related data where applicable against accidental loss or infrastructure failures. The backup strategy depends on the selected storage approach and learner authentication decision. |
| SPI-09 | Deployment and Scaling | Supports deploying the platform and scaling its resources based on usage and workload requirements. |

---

## 4. Architectural Discussions and Decisions

This section records important discussions that affect the infrastructure requirements and their implementation.

### 4.1 Course Version Management

**Related Requirement:** CMI-04

Course version management can help maintain different versions of course content and identify changes between versions.

However, the current objective is to build an MVP.

**Decision:**
- Course version management is considered an additive capability.
- It is not included in the current MVP scope.
- It can be introduced when the need for maintaining multiple course versions is established.

### 4.2 Asset Management and Course Content

**Related Requirements:** CMI-07, LI-04, SPI-03

Assets are part of the overall course content.

For example, a course may contain:
- Text content.
- Images.
- SVG diagrams.
- Other supported media resources.

However, the course document and the actual asset files have different storage responsibilities.

Consider the following example:

```json
{
  "courseTitle": "Understanding Kubernetes",
  "steps": [
    {
      "title": "Kubernetes Architecture",
      "content": [
        {
          "type": "text",
          "value": "Kubernetes manages containerized applications."
        },
        {
          "type": "image",
          "src": "assets/kubernetes-architecture.svg"
        }
      ]
    }
  ]
}
```

In this example:

- The course document contains the image reference.
- The actual SVG file is stored separately.
- The renderer reads the reference and displays the corresponding image.

Therefore, asset management is a separate infrastructure responsibility even though assets are part of the overall course content.

**Responsibility boundaries:**

| Responsibility | Purpose |
|---|---|
| Course Content Management | Maintains the course structure and references to its assets. |
| Asset Management | Handles uploading, storing, and retrieving the actual asset files. |
| Course Rendering | Resolves asset references and displays the corresponding content and assets. |

**Current MVP direction:**

- Authors will upload assets dynamically.
- Uploaded assets will be stored in object storage.
- Course documents will maintain references to the uploaded assets.
- The learner application will resolve those references during course rendering.

### 4.3 PostgreSQL and Object Storage

**Related Requirements:** CMI-03, CMI-07, SPI-02, SPI-03

PostgreSQL is the planned relational database technology.

PostgreSQL supports JSONB, which can be used to store structured course documents.

However, PostgreSQL is not an object-storage service.

Although PostgreSQL supports binary data storage through types such as BYTEA, using it as the primary storage mechanism for uploaded media is not the preferred approach for this architecture.

**Proposed responsibility separation:**

| Storage | Responsibility |
|---|---|
| PostgreSQL | Course documents, structured course information, metadata, and user information where applicable. |
| Object Storage | Actual uploaded assets such as images, SVGs, and other media files. |

The course document stored in PostgreSQL can reference the corresponding assets stored in object storage.

**Pending consideration:**

The exact database schema, storage organization, and object-storage provider will be finalized during implementation design.

### 4.4 Caching

**Original Consideration:** Caching as a shared infrastructure requirement.

Caching can be implemented at different levels:

- Browser caching.
- Application-level caching.
- Backend/server-side caching.

The browser can reuse previously retrieved resources when appropriate HTTP caching policies are configured.

However, browser caching does not automatically cache every API response.

**Decision:**

- A separate caching infrastructure requirement is not necessary for the current MVP.
- Appropriate HTTP caching headers and asset caching policies can be configured during implementation.
- Application or server-side caching can be considered later if performance measurements demonstrate a need.

Caching is therefore excluded as a standalone MVP infrastructure requirement.

### 4.5 Learner Authentication

**Related Requirements:** LI-01, SPI-02, SPI-04, SPI-08

Learner authentication is currently pending confirmation.

Two possible scenarios have been identified.

#### Scenario A: No Learner Authentication

In this scenario:

- Learners can access published courses without creating accounts.
- Individual learner identities are not maintained.
- The platform does not need a learner account database.
- Learner-specific persistent information is not maintained.
- Course access is publicly available.

The authoring functionality must still be protected from unauthorized access.

**Author authentication security consideration:**

Author credentials must not be hardcoded into frontend application code.

Frontend code and publicly exposed environment variables can be inspected by users.

Author authentication should use a secure server-side mechanism or an appropriate authentication provider.

**Infrastructure implications:**

| Requirement | Impact |
|---|---|
| Author Authentication | Required if authoring functionality is restricted. |
| Learner Authentication | Not required. |
| Learner Account Database | Not required. |
| Course Persistence | Required. |
| Course Publishing | Required. |
| Course Retrieval | Required. |
| Course Progress Indication | Required in the UI, without persistent learner records. |
| Persistent Learner Progress Tracking | Not required. |
| Backup and Recovery | Required for persistent course data and other runtime data that must be recoverable. |

**Backup and Recovery Consideration:**

Git commits can preserve:
- Application source code.
- Course files maintained in the repository.
- Static assets maintained in the repository.
- Configuration templates and deployment definitions.

However, Git commits do not automatically preserve runtime data stored in PostgreSQL.

If course content is stored in PostgreSQL, a database backup or equivalent recovery mechanism is still required.

If course assets are stored in object storage, those assets also need an appropriate recovery or protection strategy.

Therefore, the backup requirement depends on where the actual data is persisted, even when learner authentication is not introduced.

#### Scenario B: Learner Authentication

In this scenario:

- Learners create accounts and log in.
- The platform maintains learner identities.
- Learner-related information is persisted.
- Authentication and authorization mechanisms must distinguish author and learner responsibilities.

Additional infrastructure implications:

| Requirement | Impact |
|---|---|
| Learner Authentication | Required. |
| User Database | Required, either through an authentication provider or platform-managed user records. |
| Authorization | Must distinguish author and learner permissions. |
| Course Retrieval | May need to identify the authenticated learner. |
| Persistent Learner Progress Tracking | Only required if introduced as a separate capability. |
| Backup and Recovery | Must also cover persistent learner and account-related data. |

**Backup and Recovery Consideration:**

Persistent learner-related information must be protected against data loss.

Managed database backups or scheduled database exports can be considered.

The backup frequency should be decided based on:
- How frequently data changes.
- How much data loss is acceptable.
- How quickly the system must recover.

Daily backups may be a starting point, but the final backup strategy should be based on the required recovery objectives.

**Important distinction:**

Learner authentication does not automatically introduce:
- Persistent learner progress tracking.
- Learning analytics.
- Assessment submissions.
- Grading.
- Certificates.

These must be evaluated as separate requirements if the platform scope expands.

### 4.6 Learner Progress Indication Versus Persistent Progress Tracking

**Related Requirement:** LI-05

The reference learning websites contain UI components that display the learner's progress through a course.

This does not necessarily mean the platform stores that progress in a database.

Two distinct capabilities must be recognized.

**A. Progress Indication**

Displays the learner's current position and progress within a course.

For example, if a course contains 10 steps and the learner completes 4 steps:

```text
Course Progress: 40%

[████████░░░░░░░░░░░░]

4 of 10 steps completed
```

The application can calculate this using frontend state.

\[
Progress =
\frac{Completed\ Steps}{Total\ Steps}
\times 100
\]

No database is required for this calculation.

**B. Persistent Progress Tracking**

Stores learner progress so that it can be retrieved later.

For example:
- Remembering completed steps after browser refresh.
- Retaining progress across different sessions.
- Synchronizing progress across multiple devices.

This requires persistent storage.

**Current MVP decision:**

| Capability | Scope |
|---|---|
| Displaying progress in the learner UI | In scope |
| Maintaining temporary progress using frontend state | In scope |
| Storing progress in a database | Out of scope |
| Synchronizing progress across devices | Out of scope |
| Retaining progress across authenticated sessions | Out of scope |

If progress is maintained only in in-memory frontend state, it will reset when the application state is lost, such as after a browser refresh.

Browser localStorage or sessionStorage can be considered later if retaining progress locally becomes necessary.

**Important architectural distinction:**

The learner application can maintain temporary interaction state without introducing learner accounts or persistent learner-data infrastructure.

### 4.7 Course Interpretation Versus UI Rendering

**Related Requirement:** LI-04

Course interpretation and UI rendering are related responsibilities within the learner application.

They do not necessarily require separate services or modules.

**A. Course Interpretation**

Interpretation means understanding what the authored course content represents.

The application needs to:
1. Read the course document.
2. Identify supported content types.
3. Understand their properties.
4. Resolve references to associated assets.
5. Determine which application components correspond to those content types.

For example:

- `type: text` identifies a text content element.
- `type: image` identifies an image content element.
- `src` identifies the referenced asset.

Interpretation is about understanding the structure and meaning of the course document.

**B. UI Rendering**

Rendering means translating the interpreted content into visible user-interface elements.

| Interpreted Content | UI Rendering |
|---|---|
| Text | Displays a text component. |
| Image | Displays an image component. |
| Heading | Displays a heading component. |
| Diagram | Displays the supported diagram component. |

**Combined responsibility:**

For the current architecture, interpretation and rendering are retained under a single requirement: LI-04 Course Rendering.

The application runtime interprets the authored course content, resolves its associated assets, and renders it using the supported UI components.

### 4.8 Course Editing After Publication

**Related Requirements:** AI-03, AI-05, CMI-05

For the MVP, course editing is permitted only while a course is in Draft status.

Once a course is successfully published:

- The published course becomes available to learners.
- The Content Author cannot edit or modify the published course through the application.
- The application must not provide an Edit action for a Published course.
- Changes to published lessons, course structure, assets, and UI Template configuration are not supported.

**Reason for the decision:**

A learner may be actively consuming a course when its author wants to modify it. Supporting such modifications introduces additional complexity around active learner sessions and the interpretation of previously recorded learner progress.

The MVP therefore does not support editing or republishing already published courses.

This restriction does not prevent authors from correcting validation errors in Draft courses before their first successful publication.

Editing published courses and the associated learner-progress behaviour may be reconsidered as a future scope item.

---

## 5. Responsibility Boundaries

The following responsibilities must remain distinct to maintain a clear system architecture.

| Responsibility | Owned By | Purpose |
|---|---|---|
| Course Definition | Content Author | Defines the actual course content and structure. |
| Content Contract | Platform Architecture | Establishes the expected structure and supported content capabilities. |
| Content Validation | Platform Implementation | Checks whether authored content conforms to the content contract. |
| Course Persistence | Backend Infrastructure | Stores and maintains course content. |
| Course Publishing | Platform Implementation | Makes validated course content available to learners. |
| Asset Management | Backend Infrastructure | Manages uploaded assets and their storage and retrieval. |
| Content Interpretation | Application Renderer | Understands the structure and supported content types in the authored course. |
| UI Rendering | Application Renderer | Displays the course using the supported UI components. |
| Progress Indication | Learner Application | Maintains temporary progress state and displays it in the learner interface. |
| Learning | Learner | Consumes the displayed course content. |

**Important distinction:**

The content author defines the course, not the application renderer.

The content contract establishes the agreement between authored content and the application renderer.

The validation mechanism checks that authored content follows this agreement.

The application renderer interprets and displays the content. It does not define or author the course.

---

## 6. Scope Considerations

The requirements identify infrastructure capabilities, not a mandatory list of independent services.

For example:

- Authentication does not necessarily require a separate authentication microservice.
- Course storage and metadata storage do not necessarily require separate databases.
- Asset storage can be provided through an object-storage service.
- Content validation can initially be implemented within the backend application.
- Publishing can initially be a backend operation rather than an independent service.
- Course interpretation and UI rendering can be handled within the same learner application.
- Progress indication can be implemented using frontend state without introducing a learner database.

The actual implementation boundaries should be decided during detailed architecture and design.

### 6.1 Currently In Scope

- Course authoring and editing.
- Course structure management.
- Content contracts and validation.
- Course persistence.
- Course publishing and retrieval.
- Dynamic asset uploading and asset management.
- Learner access to published courses.
- Course interpretation and rendering.
- UI-based course progress indication.
- Shared platform infrastructure.
- PostgreSQL as the planned relational database technology.

### 6.2 Additive Requirements / Future Considerations

The following capabilities are not included in the current MVP scope and can be evaluated separately if the platform requirements expand.

- Course version management.
- Persistent learner progress tracking.
- Synchronization of learner progress across devices.
- Learning analytics.
- Assessments and grading.
- Learner assessment submissions.
- Certificates and course completion.
- Learning management system integrations.
- Collaborative course authoring.
- Application or server-side caching, if performance requirements justify it.

---

## 7. Pending Confirmations and Decisions

This section records decisions that must be finalized before their affected architecture and implementation details can be confirmed.

| ID | Area | Current Position | Pending Decision / Impact |
|---|---|---|---|
| PC-01 | Learner Authentication | Not decided | Confirm whether learners need accounts and must log in. This affects user management, authorization, and backup requirements. |
| PC-02 | Course Content Storage | Not decided | Confirm whether course documents will be stored in PostgreSQL using JSONB or maintained as files in Git. |
| PC-03 | Asset Management | Dynamic object storage selected for the MVP direction | Finalize the object-storage provider and implementation approach. |
| PC-04 | Database Technology | PostgreSQL planned | Confirm the final database design and hosting approach. |
| PC-05 | Backup and Recovery | Required for persistent runtime data | Finalize the backup strategy based on the selected course storage, object storage, and learner authentication decisions. |
| PC-06 | Author Authentication Implementation | Authoring functionality must be protected | Finalize the authentication mechanism and secure credential handling. |

### Dependency Summary

| Decision | Requirements Affected |
|---|---|
| Learner Authentication | LI-01, SPI-02, SPI-04, SPI-08 |
| Course Content Storage | CMI-03, SPI-02, SPI-08 |
| Asset Storage | CMI-07, LI-04, SPI-03, SPI-08 |
| Author Authentication | AI-01, SPI-04 |
| Backup Strategy | SPI-08 |

These pending decisions should be updated as confirmations are received.

---

## 8. Objective

The objective of identifying these common infrastructure requirements is to establish a technology-independent foundation for the platform.

By studying existing open-source course authoring and learning platforms, we can understand how these responsibilities are implemented in practice, identify the infrastructure capabilities required by our system, and make informed architectural decisions.

The MVP should focus on the essential workflow:

**Author creates a course → System validates and manages the content → Learner accesses and learns from the course.**

The architecture should provide the necessary common infrastructure to support this workflow without introducing unnecessary complexity or functionality beyond the current requirements.