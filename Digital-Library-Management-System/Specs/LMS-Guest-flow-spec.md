# Guest Flow – Software Specification

## 1. Overview

The Guest Flow allows an unregistered visitor (Guest) to search for digital books, view book details, and check whether a book is eligible for a new E-loan. The system checks the book's status first and its available copy count next. If the book is unavailable for a new E-loan or all copies are checked out, the system displays the corresponding message and allows the Guest to continue exploring the catalogue.

When a Guest chooses to proceed with an E-loan for an eligible book, the system retains the selected `bookId` and directs the Guest to Member registration. After successful registration and login, the Member is redirected to the previously selected book in the Member Flow. A proposed `GuestSession` entity represents the Guest's session and preserves the selected book and its association with the newly registered Member. The tracking mechanism is not yet finalized.

## 2. Data Model

The Guest Flow contains three entities: `GuestSession`, `Member`, and `Book` (Read Model in this guest-flow).

### 2.1 GuestSession

Represents a temporary Guest session and retains the selected book.

| Field Name | Data Type | Required | Default | Validation Rules |
| --- | --- | --- | --- | --- |
| `guestId` | UUID | Yes (PK) | Generated when the session starts | Must be a valid, unique UUID. |
| `status` | Enum | Yes | `Active` | Allowed values: `Active`, `PendingRegistration`, `Converted`,`Expired`. |
| `selectedBookId` | UUID | No | `null` | Must reference an existing Book when populated. |
| `linkedMemberId` | UUID | No | `null` | Must reference an existing Member when populated. |
| `createdAt` | Timestamp | Yes | Current timestamp | Must represent a valid session creation time. |

**Relationships**

- One `GuestSession` can reference one selected `Book` through `selectedBookId`.
- One `GuestSession` can be linked to one `Member` through `linkedMemberId`.
- A Member can be associated with a GuestSession through this flow. Whether multiple GuestSessions can be linked to the same Member is [OPEN QUESTION].

**Allowed State Transitions**

| Before State | Event | After State |
| --- | --- | --- | 
| Session does not exist | `GuestSessionStarted` | `Active` | 
| `Active` | `GuestELoanIntentRecorded` | `PendingRegistration` |
| `PendingRegistration` | `MemberRegistered` | `Converted` | 


**Notes:**
- GuestSession tracking and its implementation are proposed and pending discussion.
- The `selectedBookId` must be retained until the Member is redirected to the selected book after login.

### 2.2 Member 

Represents a registered user who can log in and access Member features.

| Field Name | Data Type | Required | Default | Validation Rules |
| --- | --- | --- | --- | --- |
| `memberId` | UUID | Yes (PK) | Generated during registration | Must be a valid, unique UUID. |
| `email` | String | Yes | None | Must follow a valid email format, maximum 254 characters, and be unique. |
| `password` | String (input) / String (hash at rest) | Yes | None | Suggested length: 8–128 characters. The stored password must be securely hashed. |
| `userName` | String | Yes | None | Suggested length: 2–50 characters. Must not contain only whitespace. |
| `registeredAt` | Timestamp | Yes | Current timestamp | Must represent a valid registration time. |

**Relationships**

- A Member is uniquely identified by `memberId`.
- The GuestSession may reference the Member through `linkedMemberId`.
- The Member's email must be unique across registered accounts.

**Notes:**
- Password length and username length are recommended initial validation values, not rules already established in the business flow.
- The Member is created when `MemberRegistered` occurs.
- The Member logs in after successful registration.

### 2.3 Book (Read Model)

Represents a digital book whose details, status, and available copy count are checked during the Guest Flow.

| Field Name | Data Type | Required | Default | Validation Rules |
| --- | --- | --- | --- | --- |
| `bookId` | UUID | Yes (PK) | Generated when the Book is created | Must be a valid, unique UUID. |
| `title` | String | Yes | None | Suggested maximum: 200 characters. Must not be empty. |
| `author` | String | Yes | None | Suggested maximum: 150 characters. Must not be empty. |
| `description` | String | No | `null` | Suggested maximum: 2,000 characters. |
| `category` | String | Yes | None | Must not be empty. Suggested maximum: 100 characters. Allowed category values are [TODO]. |
| `status` | Enum | Yes | `Available` | Allowed values: `Available`, `UnavailableForNewELoan`, `AllCopiesCheckedOut`. |
| `availableCopiesCount` | Integer | Yes | `3` | Minimum: 0. Maximum: 3. |
| `updatedAt` | Timestamp | Yes | Current timestamp | Must represent a valid last-update time. |

**Book Status Rules**

| Status | Condition | Guest Flow Behaviour |
| --- | --- | --- |
| `Available` | `availableCopiesCount` is greater than 0 | The system proceeds to the E-loan intent decision. |
| `UnavailableForNewELoan` | Book is unavailable for new E-loans | Display "Book Unavailable / Phased Out". |
| `AllCopiesCheckedOut` | `availableCopiesCount` is 0 | Display "All Copies Checked Out". |

**Available Copy Count Rules**

- Initially, a Book has 3 available copies.
- When a Member successfully takes an E-loan, the available copy count decreases by one.
- Example: `3 → 2`, `2 → 1`, `1 → 0`.
- When the available copy count reaches 0, the Book status is `AllCopiesCheckedOut`.
- When copies are available and the Book is eligible for new E-loans, its status is `Available`.

**Examples:**

1. A Book has `availableCopiesCount = 2` and status `Available`. The Guest can proceed to the E-loan intent decision.
2. A Book has `availableCopiesCount = 0` and status `AllCopiesCheckedOut`. The Guest sees "All Copies Checked Out".
3. A Book has `availableCopiesCount = 3` but status `UnavailableForNewELoan`. The Guest sees "Book Unavailable / Phased Out". Even though three copies are available, the Guest cannot proceed with an E-loan because the book is not eligible for new E-loans.

**Relationships**

- A GuestSession can reference a Book through `selectedBookId`.
- Book is a Read Model in this flow. The Guest Flow reads its properties but does not modify them.
- Book copy-count updates during Member E-loan processing belong to the Member Flow.

## Book Status & Copy Availability Synchronization Rules

`Book.status` and `Book.availableCopiesCount` are synchronized using three explicit statuses:
- **`Available`**: The book is eligible for E-lending and has at least 1 copy available (`availableCopiesCount >= 1`).
- **`All Copies Checked Out`**: The book is still in circulation, but all copies are temporarily borrowed (`availableCopiesCount == 0`).
- **`Unavailable for New E-loan`**: The book is administratively phased out; new E-loans are blocked regardless of `availableCopiesCount`.

### Synchronization Rules Across All Scenarios

| Scenario / Triggering Event | `availableCopiesCount` Change | `Book.status` Change | Resulting UI / System Behavior |
| --- | --- | --- | --- |
| **1. Member borrows a copy (copies still remain)** (`ELoanCreated` / `BookCopyCheckedOut`) | Decrements by `1` (`availableCopiesCount >= 1`) | **Unchanged** (remains `Available`) | Book remains borrowable for other members. |
| **2. Member borrows the last available copy** (`ELoanCreated` / `BookCopyCheckedOut`) | Decrements from `1` → `0` | Changes `Available` → `All Copies Checked Out` | UI displays **"All Copies Checked Out"** and blocks new E-loans until a copy is returned. |
| **3. Copy becomes available again (book was NOT phased out)** (`ELoanReturned` or `ELoanExpired`) | Increments by `1` (e.g., `0` → `1`) | Changes `All Copies Checked Out` → `Available` *(if already `Available`, remains `Available`)* | Book automatically becomes borrowable again. |
| **4. Copy becomes available again (book WAS phased out)** (`ELoanReturned` or `ELoanExpired`) | Increments by `1` | **Unchanged** (remains `Unavailable for New E-loan`) | Copy returns to inventory, but new E-loans remain blocked because of administrative phase-out. |
| **5. Librarian phases out a book** (`BookMarkedUnavailableForNewELoan`) | **Unchanged** (existing active loans continue until due or returned) | Changes `Available` or `All Copies Checked Out` → `Unavailable for New E-loan` | Immediately blocks new E-loans regardless of `availableCopiesCount`, displaying **"Book Unavailable / Phased Out"**. |
| **6. Librarian reactivates a phased-out book** (`BookReactivated`) | **Unchanged** | Changes `Unavailable for New E-loan` → `Available` *(if `availableCopiesCount >= 1`)* OR `All Copies Checked Out` *(if `availableCopiesCount == 0`)* | Status aligns immediately with current copy inventory upon reactivation. |
| **7. Librarian adds/removes licenses** (`BookCopiesUpdated`) | Adjusted by delta (`+N` or `-N`, clamped `>= 0`) | If not `Unavailable for New E-loan`: sets `All Copies Checked Out` when `0`, or `Available` when `>= 1` | Keeps `Book.status` synchronized with updated license capacity. |

### Key Invariants & Projection Rules

1. **Zero-Copy Transition:** Whenever `availableCopiesCount` drops to `0` on a book that is not administratively phased out, `Book.status` automatically transitions from `Available` to `All Copies Checked Out`.
2. **Return Transition Guard:** When a copy is returned or expires (`availableCopiesCount` increments from `0` to `1`), `Book.status` transitions back to `Available` **only if** its current status is `All Copies Checked Out` (never overriding `Unavailable for New E-loan`).
3. **Borrow Eligibility Rule:** A book can be E-loaned if and only if:
   - `Book.status == Available` *(which guarantees `availableCopiesCount >= 1`)*
4. **Timestamp Synchronization:** Any event that modifies `Book.status` or `availableCopiesCount` updates `Book.updatedAt` in the Read Model.


## 3. Features and Behaviors

### 3.1 Initialize Guest Session

**Trigger:** Guest opens the application.

**Input:**
- Guest application access.
- Guest tracking information [TODO: tracking mechanism not finalized].

**Behavior / Processing:**
1. The system initializes a GuestSession.
2. The `GuestSessionStarted` event occurs.
3. A GuestSession is created with:
   - `guestId`
   - `status = Active`
   - `selectedBookId = null`
   - `linkedMemberId = null`
   - `createdAt = current timestamp`

**State Change:**

`GuestSession`: Session does not exist → `GuestSessionStarted` → `Active`.

**Output:**
- Guest can access the book catalogue.

**Error Behavior:**
- Session initialization failure: [TODO].
- Tracking mechanism failure: [TODO].

### 3.2 Search for Digital Books

**Trigger:** Guest selects the book search option.

**Inputs:**
- Search criteria [TODO: supported search fields are not specified].

**Behavior / Processing:**
1. The system retrieves matching digital books from the catalogue.
2. The system displays available book information.
3. The Guest can select a book to view its details.

**Output:**
- Matching book information is displayed.

**Error Behavior:**
- No matching books: [TODO: define whether an empty result message is required].
- Search request failure: [TODO].

### 3.3 View Book Details and Check Eligibility

**Trigger:** Guest selects a Book from the catalogue.

**Input:**
- `bookId` (UUID).

**Behavior / Processing:**

The system retrieves the selected Book and checks its status in the following order.

**Step 1: Check Book Status**

- If status is `UnavailableForNewELoan`, display "Book Unavailable / Phased Out".
- The Guest can choose to continue exploring the catalogue.
- If status is `Available`, proceed to the copy availability check.

**Step 2: Check Available Copies**

- If `availableCopiesCount = 0`, display "All Copies Checked Out".
- The Guest can choose to continue exploring the catalogue.
- If `availableCopiesCount >= 1`, proceed to the E-loan intent decision.

**Examples:**

1. Book status is `UnavailableForNewELoan`, and available copies are 3. The system displays "Book Unavailable / Phased Out".
2. Book status is `Available`, and available copies are 0. The system displays "All Copies Checked Out".
3. Book status is `Available`, and available copies are 2. The Guest can proceed with the E-loan decision.

**Output:**
- Book details are displayed.
- The appropriate availability message is displayed when the Book is ineligible.

**Error Behavior:**
- Referenced `bookId` does not exist: [TODO: define user-facing message].
- Book details retrieval failure: [TODO].

### 3.4 Continue Exploring the Catalogue

**Trigger:** Guest chooses to continue exploring after viewing a Book or receiving an availability message.

**Input:**
- Guest's continue-exploring decision.

**Behavior / Processing:**
1. The system returns the Guest to the catalogue search.
2. The Guest can search for another Book and view its details.
3. The Guest Flow continues until the Guest exits or chooses to proceed with an E-loan.

**Output:**
- Book catalogue is displayed again.

**Error Behavior:**
- Catalogue retrieval failure: [TODO].

### 3.5 Record E-loan Intent

**Trigger:** Guest chooses to use E-loan for a Book that is `Available` and has at least one available copy.

**Inputs:**
- `guestId` (UUID) [tracking mechanism pending].
- `bookId` (UUID).

**Behavior / Processing:**
1. The system records the Guest's intention to proceed with an E-loan.
2. The selected `bookId` is retained in `GuestSession.selectedBookId`.
3. The `GuestELoanIntentRecorded` event occurs.
4. The GuestSession transitions from `Active` to `PendingRegistration`.
5. The Guest is directed to Member registration.

**State Change:**

`GuestSession`: `Active` → `GuestELoanIntentRecorded` → `PendingRegistration`.

**Output:**
- Guest is directed to Member registration.

**Error Behavior:**
- GuestSession does not exist: [TODO].
- Selected Book no longer exists: [TODO].
- Intent recording failure: [TODO].

### 3.6 Register as a Member

**Trigger:** Guest submits Member registration.

**Inputs:**
- `email`
- `password`
- `userName`
- Existing GuestSession reference [tracking mechanism pending].

**Behavior / Processing:**
1. The system validates the registration inputs.
2. The system checks whether the email is already registered.
3. If validation succeeds, the system creates a Member.
4. The `MemberRegistered` event occurs.
5. The Member receives a unique `memberId`.
6. The GuestSession transitions from `PendingRegistration` to `Converted`.
7. The GuestSession's `linkedMemberId` is assigned the newly created `memberId`.
8. The selected `bookId` remains available for the subsequent login and redirection.

**State Changes:**

`Member`: Account does not exist → `MemberRegistered` → Account created.

`GuestSession`: `PendingRegistration` → `MemberRegistered` → `Converted` (`linkedMemberId` assigned).

**Output:**
- Member account creation confirmation.
- Guest proceeds to login.

**Error Behavior:**
- Missing required registration input: [TODO: display field-level validation errors].
- Invalid email: [TODO].
- Email already registered: [TODO].
- Password does not meet the agreed validation rules: [TODO].
- Member creation failure: [TODO].
- GuestSession linking failure: [TODO].

The registration and GuestSession conversion must be handled consistently. The exact recovery behavior if one succeeds and the other fails is [TODO].

### 3.7 Log in

**Trigger:** Newly registered Member submits login credentials.

**Inputs:**
- `email`
- `password`

**Behavior / Processing:**
1. The system verifies the supplied credentials against the registered Member account.
2. If authentication succeeds, the `MemberLoggedIn` event occurs.
3. The Member is authenticated.
4. The system retrieves the previously selected `bookId` from the associated GuestSession.
5. The Member is redirected to the selected Book in the Member Flow.

**State Change:**

No Member database state change is specified for `MemberLoggedIn`.

**Output:**
- Successful login.
- Redirection to the previously selected Book.

**Error Behavior:**
- Missing login credentials: [TODO].
- Invalid credentials: [TODO].
- Member account not found: [TODO].
- Authentication request failure: [TODO].


## 4. Auth and Permissions

The Guest Flow supports two personas: Guest and Member.

| Action | Guest | Member |
| --- | --- | --- |
| Open application | Allowed | Allowed |
| Search digital books | Allowed | Allowed |
| View Book details | Allowed | Allowed |
| View Book status and available copies | Allowed | Allowed |
| Continue exploring catalogue | Allowed | Allowed |
| Register as a Member | Allowed | Not applicable |
| Log in | Not authenticated; can submit credentials | Allowed for own account |
| Access Member features | Not allowed before successful login | Allowed after successful authentication |
| Access previously selected Book after login | Not applicable before login | Allowed through the associated GuestSession |

**Permission Rules:**

1. Guests can search the catalogue and view Book details without registering.
2. Guests can access and update only their own GuestSession.
3. Members can authenticate using their own registered credentials.
4. Members can access Member features only after successful authentication.
5. A Member can be redirected to the Book selected during their own Guest session.

[TODO]: Finalize how the system identifies and authorizes access to a GuestSession, since the tracking mechanism has not been decided.

## 5. UI/UX Notes (Brief)

1. Display the Book's details before prompting the Guest to register.
2. Display "Book Unavailable / Phased Out" when the Book is unavailable for new E-loans.
3. Display "All Copies Checked Out" when no copies are available.
4. Allow the Guest to return to catalogue search after either availability message.
5. Direct the Guest to Member registration only when the selected Book is eligible for a new E-loan.
6. After successful registration, direct the Member to login.
7. After successful login, redirect the Member to the previously selected Book.
