# Guest Flow

```mermaid
flowchart TD
    Start([Start: Guest Opens Application]) --> B[Search for digital books]
    B --> C[View book details]
    C --> D{Book status is Active?}

    D -->|No - Unavailable for New E-loan| E[Display 'Book Unavailable / Phased Out']
    E --> F{Continue exploring catalogue?}

    D -->|Yes - Active| G{Is at least 1 copy available?}
    G -->|No - All Copies Checked Out| H[Display 'All Copies Checked Out']
    H --> F

    G -->|Yes - Available| I{Wants to use E-loan?}
    I -->|No| F

    F -->|Yes| B
    F -->|No| EndGuest([End: Guest Exits Application])

    I -->|Yes| J[Register as a Member]
    J --> K[Account created]
    K --> L[Log in]
    L --> M([End Guest Flow: Redirect to Selected Book in Member Flow])
```

**********

### Entity showing all possible states and the Events

```mermaid
stateDiagram-v2
    [*] --> Active: GuestSessionStarted
    Active --> PendingRegistration: GuestELoanIntentRecorded
    PendingRegistration --> Converted: GuestLinkedToMember
    Active --> Expired: SessionTimedOut
    Converted --> [*]
    Expired --> [*]
```

*Note: GuestSession lifecycle and tracking details are proposed and pending further discussion. Session expiration is also undecided.*

## Explanation of Flow

1. The Guest opens the application and searches for digital books.
2. The Guest selects a book and views its details.
3. The system checks the book's status.
   - If the book is **Unavailable for New E-loan**, the system displays **"Book Unavailable / Phased Out"**.
   - The Guest can continue exploring the catalogue.
4. If the book is **Active**, the system checks whether at least one copy is available.
   - If all copies are checked out, the system displays **"All Copies Checked Out"**.
   - The Guest can continue exploring the catalogue.
5. If at least one copy is available, the Guest decides whether to use E-loan.
   - If **No**, the Guest continues exploring the catalogue.
   - If **Yes**, the Guest's selected `bookId` is retained, and the Guest proceeds to register as a Member.
6. After successful registration, the Member logs in and is redirected to the previously selected book in the Member Flow.

## Justification for Decision Sequencing

1. **Book status is checked first:** A phased-out book cannot be borrowed, even if copies are available.
2. **Copy availability is checked next:** An active book can be borrowed only if at least one copy is available.
3. **User intent is checked last:** The Guest is asked to register only when the book is eligible for E-loan and a copy is available.
4. **Avoids unnecessary registration:** The Guest knows whether the book can be borrowed before creating an account.
5. **Provides accurate feedback:** The system distinguishes between a phased-out book and an active book whose copies are temporarily checked out.

## Entities, Events, Triggers and State Changes

### 1. Entities

| Entity | Identity | Description |
| --- | --- | --- |
| GuestSession | `guestId` | A temporary guest session that tracks the Guest's activity and selected book before registration. Tracking mechanism is yet to be finalized. |
| Member | `memberId` | A registered user who can log in and access Member features. |
| Book(read model) | `bookId` | A digital book whose status and available copy count are checked. |

#### GuestSession Properties (Proposed)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `guestId` | String / UUID | Yes (PK) | Unique identifier for the temporary guest session. |
| `status` | Enum | Yes | Tracks the session lifecycle: `Active`, `PendingRegistration`, or `Converted`. `Expired` is pending the expiration discussion. |
| `selectedBookId` | String / UUID | No (initially) | Stores the selected `bookId` when the Guest chooses to proceed with an E-loan. |
| `linkedMemberId` | String / UUID | No | Stores the `memberId` when the GuestSession is linked to the registered Member. |
| `createdAt` | DateTime | Yes | Records when the GuestSession started. |

#### Member Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | String / UUID | Yes (PK) | Unique identifier generated when the Member account is created. |
| `email` | String | Yes | Unique login credential used for authentication and receiving password reset links. |
| `password` | String | Yes | Password used for login verification and updated during password recovery. |
| `userName` | String | Yes | Basic profile name collected during account creation. |
| `registeredAt` | DateTime | Yes | Records when the Member registered. |
| `updatedAt` | DateTime | No | Records when the Member's account details (such as `password`) were last updated. |


#### Book Properties (Read Model)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `bookId` | String / UUID | Yes (PK) | Unique identifier of the digital book. |
| `title` | String | Yes | Book title displayed during catalogue search and book details view. |
| `author` | String | Yes | Author name displayed during catalogue search and book details view. |
| `description` | String | No | Additional book details displayed on the View Book Details screen. |
| `category` | String / Enum | Yes | Category to which the book belongs. |
| `status` | Enum | Yes | Indicates whether the book is `Active`,`All copies checked out` or `UnavailableForNewELoan`. |
| `availableCopiesCount` | Integer | Yes | Number of available copies, checked to determine whether at least one copy is available. |
| `updatedAt` | DateTime | Yes | Timestamp recording when the book's details, status, or copy availability were last updated. |

### 2. Events

| Event | Description |
| --- | --- |
| `GuestSessionStarted` | A new GuestSession has been started. |
| `GuestELoanIntentRecorded` | The Guest has chosen to proceed with an E-loan for a selected book, and the selected `bookId` is retained. |
| `MemberRegistered` | A new Member account has been created. |
| `MemberLoggedIn` | The newly registered Member has successfully logged in. |

### 3. Triggers

| Trigger | Initiated By | Event |
| --- | --- | --- |
| Initialize Guest Session | Guest | `GuestSessionStarted` |
| Proceed with E-loan | Guest | `GuestELoanIntentRecorded` |
| Register as a Member | Guest | `MemberRegistered` |
| Log in | Member | `MemberLoggedIn` |

### 4. State Changes

| Entity | Before State | Event | After State |
| --- | --- | --- | --- |
| GuestSession | Session does not exist | `GuestSessionStarted` | Active (`guestId` assigned) |
| GuestSession | Active | `GuestELoanIntentRecorded` | PendingRegistration (selected `bookId` retained) |
| Member | Account does not exist | `MemberRegistered` | Account created |
| GuestSession | PendingRegistration | `MemberRegistered` | Converted (`memberId` linked) |

**Notes:**

- `GuestSession` and its lifecycle are proposed for discussion; `guestId` tracking and its implementation are not finalized.
- Session expiration and its rules are undecided.
- The selected `bookId` must be retained through registration and login so that the Member can return to the selected book.
- `Book` is a Read Model in this flow. Its status and available copy count are checked without changing either.
- `MemberLoggedIn` is not listed as a database state change because the flow does not specify whether login updates the Member record or creates a separate session.
- No E-loan record is created in the Guest Flow.