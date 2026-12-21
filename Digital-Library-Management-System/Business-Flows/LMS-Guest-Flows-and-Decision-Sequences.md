## Guest Flow

```mermaid
flowchart TD
    A[Guest opens the application] --> B[Search for digital books]
    B --> C[View book details]
    C --> D{Book status is Active?}
    D -->|No - Unavailable for New E-lending| E[Display 'Book Unavailable / Phased Out']
    E --> F[Continue exploring catalogue]
    D -->|Yes - Active| G{Is at least 1 copy available?}
    G -->|No - All Copies Checked Out| H[Display 'All Copies Checked Out']
    H --> F
    G -->|Yes - Available| I{Wants to use e-lending?}
    I -->|No| F
    I -->|Yes| J[Register as a Member]
    J --> K[Account created]
    K --> L[Log in]
    L --> M[Access Member features]
```

## Explanation of Flow

1. The Guest opens the application and searches for digital books.
2. The Guest selects a book and views its details.
3. The system checks the book's status.
   - If the book is **Unavailable for New E-lending**, the system displays **"Book Unavailable / Phased Out"**.
   - The Guest can continue exploring the catalogue.
4. If the book is **Active**, the system checks whether at least one copy is available.
   - If all copies are checked out, the system displays **"All Copies Checked Out"**.
   - The Guest can continue exploring the catalogue.
5. If at least one copy is available, the Guest decides whether to use e-lending.
   - If **No**, the Guest continues exploring the catalogue.
   - If **Yes**, the Guest proceeds to register as a Member.
6. After successful registration, the Member logs in and accesses Member features.

## Justification for Decision Sequencing

1. **Book status is checked first:** A phased-out book cannot be borrowed, even if copies are available.
2. **Copy availability is checked next:** An active book can be borrowed only if at least one copy is available.
3. **User intent is checked last:** The Guest is asked to register only when the book is eligible for e-lending and a copy is available.
4. **Avoids unnecessary registration:** The Guest knows whether the book can be borrowed before creating an account.
5. **Provides accurate feedback:** The system distinguishes between a phased-out book and an active book whose copies are temporarily checked out.

## Entities, Events, Triggers and State Changes

The following are limited to the Guest Flow described in the document.

### 1. Entities

| Entity | Description |
|---|---|
| Guest | A user who has not logged in and can explore the catalogue. |
| Book | A digital book whose status determines whether it is eligible for new e-lending. |
| Copy | A copy of a digital book that may be available or checked out. |
| Member | A registered user who can log in and access Member features. |

### 2. Events and Triggers

| Event | Trigger |
|---|---|
| Application opened | Guest opens the application. |
| Book search initiated | Guest searches for digital books. |
| Book details viewed | Guest selects a book. |
| Book status checked | Guest views the book details. |
| Copy availability checked | The selected book is Active. |
| Book unavailable message displayed | The book is Unavailable for New E-lending. |
| All copies checked out message displayed | The book is Active, but no copy is available. |
| Catalogue exploration continued | The book is unavailable, all copies are checked out, or the Guest chooses not to use e-lending. |
| Member registration initiated | The book is Active, at least one copy is available, and the Guest wants to use e-lending. |
| Account created | Registration is successful. |
| Member logged in | The registered Member successfully logs in. |
| Member features accessed | The Member is successfully logged in. |

### 3. State Changes

| Entity | Before | After | Trigger |
|---|---|---|---|
| Guest | Unregistered | Registered Member | Account created successfully. |
| Member | Not logged in | Logged in | Successful login. |

**No Book or Copy state changes occur in the Guest Flow.** The system only checks the book status and copy availability. Borrowing a book belongs to the Member Flow.