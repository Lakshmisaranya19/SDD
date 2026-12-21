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

### 1. Entities

| Entity | Description |
| --- | --- |
| Book | A digital book whose status and available copy count are checked. |
| Member | A registered user who can log in and access Member features. |

### 2. Events

| Event | Description |
| --- | --- |
| MemberRegistered | A new Member account has been created. |
| MemberLoggedIn | The newly registered Member has successfully logged in. |

### 3. Triggers

| Trigger | Initiated By | Event |
| --- | --- | --- |
| Register as a Member | Guest | MemberRegistered, when account creation succeeds. |
| Log in | Member | MemberLoggedIn, when login succeeds. |

### 4. State Changes

| Entity | Before | After | Event |
| --- | --- | --- | --- |
| Member | Account does not exist | Account created | MemberRegistered |

After `MemberLoggedIn`, the Member is logged in and can access Member
features. The flow does not specify whether this updates the Member
record or creates a session, so no database change is listed for login.

No Book state changes occur. The system checks the book status and
available copy count without changing either. No e-lending record is
created in the Guest Flow.