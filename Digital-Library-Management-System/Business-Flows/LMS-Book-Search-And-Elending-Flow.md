# Book Search and E-loan Flow

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 70, 'rankSpacing': 60}}}%%
flowchart TD
    Start([Start: Member Logged In]) --> B[Search for digital books]
    B --> C[View Book A details]
    C --> D{Book A status is Available?}

    D -->|No - Unavailable for New E-loan| E[Display 'Book Unavailable / Phased Out']
    E --> F{Continue exploring catalogue?}

    D -->|Yes - Available| G{Is at least 1 copy of Book A available?}
    G -->|No - All Copies Checked Out| H[Display 'All Copies Checked Out']
    H --> F

    G -->|Yes - Available| I{Wants to use E-loan for Book A?}
    I -->|No - Skip| F
    I -->|Yes - Proceed| J{Member already has Book A active?}

    J -->|Yes| K[Display 'Already Actively E-loaned' message]
    K --> F

    J -->|No| L{Maximum active limit reached?}
    L -->|No| N[Grant new E-loan for Book A]
    L -->|Yes| M[Display 'Limit Reached: End an active E-loan early to borrow Book A']

    M --> M1{Wants to terminate an active E-loan?}
    M1 -->|No| F
    M1 -->|Yes| T1

    subgraph EarlyTermination [Manual Early Termination of Existing Book B]
        direction TB
        T1[View active E-loans & select Book B] --> T2[Choose End E-loan & ask confirmation]
        T2 --> T3{Member confirms?}
        T3 -->|No| T4[Keep Book B E-loan active]
        T3 -->|Yes| T5[Revoke access & mark Book B ELoan Terminated]
        T5 --> T6{Book B marked Unavailable for New E-loan?}
        T6 -->|Yes| T7{Any other active users holding Book B?}
        T7 -->|Yes| T8[Keep Book B status as Unavailable for New E-loan]
        T7 -->|No| T9[Remove Book B from catalogue]
        T6 -->|No| T10[Increment Book B availableCopiesCount & set status to Available if All Copies Checked Out]
        T8 --> T11[Return to Book A]
        T9 --> T11
        T10 --> T11
    end

    T4 --> F
    T11 --> I

    F -->|Yes| B
    F -->|No| EndMember([End Flow: Return to Member Dashboard])

    N --> O[Create new ELoan record]
    O --> P[Set renewal count to 0 of 2]
    P --> Q[Assign expiry date & decrement Book A available copies]
    Q --> R([End E-loan Flow: Member Accesses Book A])
```

### Terminology Note (`Book A` vs. `Book B`)

- **Book A (Desired Book):** The digital book from the catalogue that the Member currently wants to borrow via E-loan.
- **Book B (Existing E-loaned Book):** Any book selected by the Member from their current list of active E-loans (`maxELoanLimit = 3`) for manual early termination to free up an E-loan slot.

## Business Justification for the Decision Sequence

### 1. Book A status is Available? (First)
- Prevents new E-loans for books that have been phased out or marked as unavailable for new E-loan.
- Avoids running further eligibility checks for a book that cannot be borrowed.

### 2. Is at least 1 copy of Book A available? (Second)
- Ensures that a Member can borrow Book A only when a copy is available.
- Informs the Member when all copies are temporarily checked out.

### 3. Wants to use E-loan for Book A? (Third)
- Allows Members to explore book details without being interrupted by borrowing eligibility checks.
- Performs Member-specific validation only when the Member chooses to borrow Book A.

### 4. Member already has Book A active? (Fourth)
- Prevents a Member from borrowing another copy of Book A while an active E-loan for it already exists.
- Ensures that available copies are not unnecessarily occupied by the same Member.

### 5. Maximum active limit reached? (Fifth — With Manual Early Termination of Book B)
- Ensures that the Member does not exceed the permitted number of concurrent active E-loans (`maxELoanLimit = 3`).
- Provides an actionable, self-explanatory message guiding the Member to terminate an existing active E-loan (**Book B**) immediately and return directly to the Member desired book **Book A**'s E-loan flow.

### Business Impact Summary

| Decision | Business Goal |
| --- | --- |
| Book A status is Available? | Prevent E-loan of phased-out or unavailable books. |
| Is at least 1 copy of Book A available? | Prevent E-loan beyond available copy inventory. |
| Wants to use E-loan for Book A? | Allow uninterrupted catalogue browsing. |
| Member already has Book A active? | Prevent duplicate active E-loans for the same title. |
| Maximum active limit reached? | Enforce fair copy distribution while enabling immediate self-service recovery via early termination of Book B. |

## Entities, Events, Triggers and State Changes

### 1. Entities

| Entity | Identity | Description |
| --- | --- | --- |
| `Member` | `memberId` | Registered user who searches for books, borrows copies, and manages active E-loans within their allowed limit (`3`). |
| `Book` | `bookId` | Digital book whose status, available copy count, and active user count are checked and updated upon E-loan creation or early termination. |
| `ELoan` | `eLoanId` | Represents an active, terminated, or expired digital book loan issued to a Member, including expiry date and renewal tracking. |

# Digital Library Management System — Entity Properties Reference

### 1. `Member` (Permanent Write Entity)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | String / UUID | Yes (PK) | Unique identifier generated when the Member account is created. |
| `userName` | String | Yes | Basic profile name collected during account creation. |
| `email` | String | Yes | Unique login credential used for authentication and receiving password reset links. |
| `password` | String | Yes | Password used for login verification and updated during password recovery. |
| `maxELoanLimit` | Integer | Yes | Maximum concurrent active E-loans permitted per Member (defaults to `3`). |
| `activeELoanCount` | Integer | Yes | Current count of active E-loans held by the Member (`0` to `3`); starts at `0` on registration, decrements on `ELoanTerminatedEarly`, and increments on `ELoanGranted`. |
| `registeredAt` | DateTime | Yes | Timestamp recording when the Member registered. |
| `updatedAt` | DateTime | No | Timestamp recording when the Member's account details (such as `password`) were last updated. |

---

### 2. `Book` (Digital Book Entity)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `bookId` | String / UUID | Yes (PK) | Unique identifier of the digital book. |
| `title` | String | Yes | Book title displayed during search and details view. |
| `author` | String | Yes | Author name displayed during search and details view. |
| `category` | String / Enum | Yes | Subject or genre category of the book. |
| `description` | String | No | Summary displayed on the View Book Details screen. |
| `status` | Enum | Yes | `Available`, `All Copies Checked Out`, `Unavailable for New E-loan`, or `Removed` (when phased out and `availableCopiesCount == totalCopiesCount`). |
| `totalCopiesCount` | Integer | Yes | Total digital copies/licenses owned by the library for this book; used with `availableCopiesCount` to determine if any active E-loans remain (`availableCopiesCount < totalCopiesCount`). |
| `availableCopiesCount` | Integer | Yes | Number of copies currently available (`0` to `totalCopiesCount`); decremented on `ELoanGranted` and incremented on `ELoanTerminatedEarly` or `ELoanExpired`. |
| `updatedAt` | DateTime | Yes | Timestamp updated whenever `availableCopiesCount`, `totalCopiesCount`, or `status` changes. |

---

### 3. `ELoan` (Write Entity)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `eLoanId` | String / UUID | Yes (PK) | Unique identifier generated when a new E-loan record is created. |
| `memberId` | String / UUID | Yes (FK) | References the borrowing `Member`. |
| `bookId` | String / UUID | Yes (FK) | References the borrowed `Book`. |
| `status` | Enum | Yes | Lifecycle state of the E-loan (`Active`, `Terminated`, or `Expired`). |
| `renewalCount` | Integer | Yes | Number of times the E-loan has been renewed; initialized to `0` upon creation. |
| `maxRenewals` | Integer | Yes | Maximum renewals allowed for the E-loan (set to `2`). |
| `borrowedAt` | DateTime | Yes | Timestamp when the E-loan was granted. |
| `expiresAt` | DateTime | Yes | Expiry date/timestamp assigned when the E-loan is created. |
| `terminatedAt` | DateTime | No | Nullable; populated when the Member manually terminates the E-loan early. |

### 2. Events

| Event | Description |
| --- | --- |
| `ELoanTerminatedEarly` | An existing active `ELoan` (for **Book B**) has been manually terminated by the Member before its expiry date, revoking digital access, freeing a Member E-loan slot, and returning the digital copy. |
| `BookRemovedFromCatalogue` | A phased-out book (**Book B**, marked `Unavailable for New E-loan`) has been removed from the catalogue because its last active E-loan ended and zero active users remain (`availableCopiesCount == totalCopiesCount`). |
| `ELoanGranted` | A new E-loan has been granted to the Member (for **Book A**), creating an active `ELoan` record, decrementing **Book A**'s `availableCopiesCount`, and incrementing the Member's `activeELoanCount`. |

### 3. Triggers

| Trigger | Initiated By | Event |
| --- | --- | --- |
| Confirm Early Termination of Active E-loan (Book B) | Member | `ELoanTerminatedEarly`, when the Member selects active E-loan **Book B** and confirms termination. |
| Remove Phased-Out Book with Zero Active Loans (Book B) | System *(Automated Policy)* | `BookRemovedFromCatalogue`, automatically triggered after `ELoanTerminatedEarly` when **Book B** is `Unavailable for New E-loan` and `availableCopiesCount == totalCopiesCount` (no active users remaining). |
| Request E-loan (Book A) | Member | `ELoanGranted`, when **Book A** is `Available`, at least 1 copy is available, the Member has no active E-loan for **Book A**, and `Member.activeELoanCount < Member.maxELoanLimit`. |

### 4. State Changes

| Entity | Before State | Event | After State |
| --- | --- | --- | --- |
| `ELoan` *(Book B)* | `Active` | `ELoanTerminatedEarly` | `Terminated` (`terminatedAt` recorded; Member digital access to Book B revoked) |
| `Book` *(Book B — not phased out)* | `Available` or `All Copies Checked Out` | `ELoanTerminatedEarly` | `availableCopiesCount` incremented by `1`; status set to `Available` (`updatedAt` updated) |
| `Book` *(Book B — phased out, other active users exist)* | `Unavailable for New E-loan` (`availableCopiesCount < totalCopiesCount - 1`) | `ELoanTerminatedEarly` | `availableCopiesCount` incremented by `1`; remains `Unavailable for New E-loan` (`updatedAt` updated) |
| `Book` *(Book B — phased out, last active user terminated)* | `Unavailable for New E-loan` (`availableCopiesCount == totalCopiesCount`) | `BookRemovedFromCatalogue` | `Removed` (removed from catalogue; `updatedAt` updated) |
| `Member` | `Active` (`activeELoanCount == 3`) | `ELoanTerminatedEarly` | `Active` (`activeELoanCount` decremented by `1`: from `3` to `2`) |
| `ELoan` *(Book A)* | Record does not exist | `ELoanGranted` | `Active` (created with `expiresAt` assigned and `renewalCount = 0` of `2`) |
| `Book` *(Book A)* | `Available` (`availableCopiesCount >= 1`) | `ELoanGranted` | `availableCopiesCount` decremented by `1`; status remains `Available` (if `>= 1`) or becomes `All Copies Checked Out` (if `0`; `updatedAt` updated) |
| `Member` | `Active` (`activeELoanCount < maxELoanLimit`) | `ELoanGranted` | `Active` (`activeELoanCount` incremented by `1`) |

**Notes:**
- If the Member declines confirmation during early termination, no `ELoanTerminatedEarly` event is emitted and Book B's E-loan remains `Active`.
