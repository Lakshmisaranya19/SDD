## Book Search and E-lending Flow

```mermaid
flowchart TD
    A[Member logs in] --> B[Search for digital books]
    B --> C[View book details]
    C --> D{Book status is Active?}
    D -->|No - Unavailable for New E-lending| E[Display 'Book Unavailable / Phased Out']
    E --> F[Continue exploring catalogue]
    D -->|Yes - Active| G{Is at least 1 copy available?}
    G -->|No - All Copies Checked Out| H[Display 'All Copies Checked Out']
    H --> F
    G -->|Yes - Available| I{Wants to use e-lending?}
    I -->|No| F
    I -->|Yes| J{Member already has this book active?}
    J -->|Yes| K[Display 'Already Actively E-lent' message]
    K --> F
    J -->|No| L{Maximum active limit reached?}
    L -->|Yes| M[Display 'Limit Reached' message]
    M --> F
    L -->|No| N[Grant new e-lending]
    N --> O[Create new e-lending record]
    O --> P[Set renewal count to 0 of 2]
    P --> Q[Assign expiry date & decrement available copies]
    Q --> R[Member accesses digital book]
```
## Business Justification for the Decision Sequence

### 1. Book status is Active? (First)

- Prevents new e-lendings for books that have been phased out or marked as unavailable for new e-lending.
- Avoids checking for a book that cannot be borrowed.

### 2. Is at least 1 copy available? (Second)

- Ensures that a member can borrow a book only when a copy is available.
- Informs the member when all copies are checked out.

### 3. Wants to use e-lending? (Third)

- Allows members to explore book details without being interrupted by borrowing eligibility checks.
- Performs further checks only when the member chooses to borrow the book.

### 4. Member already has this book active? (Fourth)

- Prevents a member from borrowing another copy of the same book while an active e-lending exists.
- Ensures that available copies are not unnecessarily occupied by the same member.

### 5. Maximum active limit reached? (Fifth)

- Ensures that the member does not exceed the permitted number of active e-lendings.
- Checks the limit only after confirming that the book is active, a copy is available, and the member does not already have an active e-lending for the same book.

### Business Impact Summary

| Decision | Business Goal |
| --- | --- |
| Book status is Active? | Prevent e-lending of unavailable books. |
| Is at least 1 copy available? | Prevent e-lending beyond available copies. |
| Wants to use e-lending? | Allow uninterrupted catalogue browsing. |
| Member already has this book active? | Prevent duplicate active e-lendings. |
| Maximum active limit reached? | Maintain fair distribution of available copies. |

## 5.3 Entities, Events, Triggers and State Changes

### 1. Entities

| Entity | Description |
| --- | --- |
| Member | Borrows digital books. |
| Book | Maintains the book status and available copy count. |
| E-lending | Records the member's e-lending of a book, expiry date and renewal count. |

### 2. Events and Triggers

| Event | Trigger |
| --- | --- |
| ELendingGranted | The member requests e-lending, and all the conditions are satisfied (the book is Active, at least one copy is available, the member does not already have an active e-lending for the same book, and the maximum active e-lending limit has not been reached). |

### 3. State Changes

| Event | Entity | State Change |
| --- | --- | --- |
| ELendingGranted | E-lending | A new active e-lending record is created with the member, book, expiry date and renewal count set to 0 of 2. |
| ELendingGranted | Book | Available copy count is decreased by 1. |

### 4. Scenarios Without State Changes

| Scenario | Result |
| --- | --- |
| Member searches for books. | No state change. |
| Member views book details. | No state change. |
| Book is unavailable for new e-lending. | Display the unavailable message. |
| All copies are checked out. | Display the availability message. |
| Member does not choose e-lending. | No state change. |
| Member already has an active e-lending for the same book. | Display the duplicate e-lending message. |
| Member has reached the maximum active e-lending limit. | Display the limit reached message. |

In all the above scenarios, no new e-lending record is created, and the available copy count remains unchanged.