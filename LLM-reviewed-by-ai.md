# Library Management System — Requirements Review & Event Modelling Preparation

## 1. Purpose of This Document

This document reviews the Library Management System requirements from the perspectives of the Reader, Staff, and Boss.

The purpose is to:

- Understand what each persona wants to accomplish.
- Identify the features required for the system.
- Document the confirmed business rules.
- Understand how the main activities flow between personas and the system.
- Separate MVP features from additional/future features.
- Identify unresolved business decisions (hotspots).
- Establish boundaries for the next step: Event Modelling.

**Important:** This document describes the expected business behaviour. It does not prescribe the technical architecture, database design, or implementation.

---

## 2. Personas

### 2.1 Reader

The Reader is the person who uses the library to find and borrow books.

**What the Reader wants:**
- Find a book.
- Borrow an available book.
- Know which books they have borrowed.
- Know when each book must be returned.
- Return books on time.
- Renew a book when permitted.
- Check and pay outstanding fines.

**Main system interactions:**
- Sign up and log in.
- Search for books by title, author, or category.
- Check book availability.
- View borrowed books.
- View return dates and copy barcodes.
- Request renewal.
- View fines and payment status.
- Edit profile details.

### 2.2 Staff

Staff handle both the Librarian and Book Arranger responsibilities. These are responsibilities, not necessarily separate system roles.

**Librarian responsibilities:**
- Help readers.
- Issue books.
- Accept returned books.
- Register readers.
- Collect fines.
- Review renewal requests.

**Book Arranger responsibilities:**
- Add new books and copies.
- Update book information.
- Maintain book categories.
- Manage copy status.
- Remove unusable books from the active catalogue.
- Generate barcode stickers.

### 2.3 Boss / Admin

The Boss is responsible for managing library rules and overseeing library operations.

**What the Boss wants:**
- Define borrowing rules.
- Configure late fees.
- Manage Staff accounts.
- Block readers when necessary.
- View library reports.
- Perform Staff operations when required.

**Important:** The Boss has full access to Staff operations, but the consequences and rules surrounding reader blocking still need clarification.

---

## 3. Features by Persona

### 3.1 Reader Features

| Feature | Description | Scope |
|---|---|---|
| Sign Up | Create a reader account | MVP |
| Log In | Access an existing account | MVP |
| Search Books | Search by title, author, or category | MVP |
| Check Availability | See whether a book is available or borrowed | MVP |
| View Borrowed Books | View currently borrowed books | MVP |
| Check Return Dates | View the due date of each borrowed copy | MVP |
| View Barcode | Identify the exact borrowed copy using its barcode | MVP |
| Renew a Book | Submit a renewal request for Staff approval | MVP |
| See Fines | View outstanding fines | MVP |
| Pay Fines | Pay outstanding fines | MVP |
| Edit Profile | Update phone number, email, or password | MVP |
| Save a Book | Bookmark a book for personal reference | Future |
| Reserve a Book | Ask the library to keep a book aside | Future |

### 3.2 Staff Features

| Feature | Description | Scope |
|---|---|---|
| Register Readers | Help new readers create accounts | MVP |
| Issue Books | Scan a copy's barcode and assign it to a reader | MVP |
| Return Books | Scan the exact returned copy's barcode | MVP |
| Review Renewal Requests | Approve or reject reader renewal requests | MVP |
| Renew at the Desk | Handle renewal requests in person | MVP |
| Collect Fines | Collect outstanding fine payments | MVP |
| Add Book Titles | Add new titles to the catalogue | MVP |
| Add Copies | Create individual physical copies with unique barcodes | MVP |
| Update Book Details | Correct title, author, category, and other details | MVP |
| Update Copy Status | Mark a copy as Lost, Damaged, or Available, as applicable | MVP |
| Remove Unusable Books | Remove a title from the active catalogue when no usable copies remain | MVP |
| Group Books by Topic | Organise books into categories | MVP |
| Print Barcode Stickers | Generate barcode stickers for new copies | MVP |
| Handle Reservations | Manage readers' reserved books | Future |

### 3.3 Boss / Admin Features

| Feature | Description | Scope |
|---|---|---|
| Set Borrowing Limit | Configure the maximum number of active loans per reader | MVP |
| Set Borrowing Duration | Configure the allowed borrowing duration | MVP |
| Set Late Fee Amount | Configure the late fee per day | MVP |
| Manage Staff Accounts | Create and manage Staff accounts | MVP |
| Block Readers | Block a reader's account | MVP, consequences need clarification |
| View Reports | View library activity and financial reports | MVP, report definitions need clarification |
| Full Staff Access | Perform Staff operations | MVP |

---

## 4. Confirmed Business Rules

This section records the decisions agreed during requirements clarification.

### 4.1 Book Titles and Physical Copies

A book title and its physical copies must be treated as different things.

For example:

- Book title: *Clean Code*
- Physical copies: Copy 001, Copy 002, Copy 003

Each physical copy has its own unique barcode.

The system must identify the exact physical copy during borrowing and returning.

**Reader's borrowed-book list should display:**

| Book Title | Return Date | Barcode |
|---|---|---|
| Clean Code | 10 Dec | BC001 |
| Atomic Habits | 15 Dec | BC002 |

The barcode helps Staff identify the exact physical copy associated with a loan.

### 4.2 Copy Status

The following statuses have been identified:

- Available
- Borrowed
- Lost
- Damaged

These are the currently identified status labels. The complete set of permitted statuses and every possible transition have not yet been formally defined.

### 4.3 Removing a Book Title

A title should be removed from the active catalogue when it has no usable physical copies remaining.

Example:

A title has two copies:

- Copy 001 — Lost
- Copy 002 — Damaged

If no usable copies remain, the title is removed from the active catalogue.

After removal:

- Readers cannot find it through the active book search.
- Readers cannot borrow it.
- Historical loan records remain preserved.
- Historical copy statuses and barcode records remain preserved.

This is an active-catalogue removal, not permanent deletion of historical records.

### 4.4 Reactivating a Removed Title

A removed title can be reactivated if a lost copy is found or a damaged copy is repaired.

The Staff member or Admin can:

1. Locate the existing title.
2. Identify the existing physical copy.
3. Change that copy's status to Available.
4. Reactivate the existing title in the active catalogue.

The system must preserve:

- Original barcode.
- Previous copy status history.
- Previous borrowing history.
- Related incident history.

**Do not create a duplicate title or a new copy just because an existing title is being reactivated.**

### 4.5 Borrowing Limit

A reader can have a maximum of **3 active loans**.

The borrowing limit is global. Only Admin can modify it. Different limits cannot be configured for individual readers.

Before issuing a book, the system checks:
1. How many active books the Reader currently has.
2. Whether the Reader has any outstanding unpaid fines.

**Example:**

| Reader | Active Books | Outstanding Fine | Can Borrow Another Book? | Reason |
|---|---:|---:|---|---|
| Reader A | 1 | ₹0 | Yes | Has fewer than 3 active loans and no unpaid fine |
| Reader B | 2 | ₹0 | Yes | Has fewer than 3 active loans and no unpaid fine |
| Reader C | 3 | ₹0 | No | Has already reached the maximum limit of 3 active loans |
| Reader D | 1 | ₹5 | No | Has an outstanding unpaid fine |
| Reader E | 3 | ₹10 | No | Has reached the borrowing limit and has an outstanding unpaid fine |

**Important rules:**
- A Reader can borrow only if they have fewer than 3 active loans.
- A Reader must have zero outstanding unpaid fines.
- If either condition fails, the system automatically rejects the checkout.
- Staff cannot override these restrictions.
- Only Admin can change the global borrowing limit.

The system must perform these checks before creating a new loan.

### 4.6 Outstanding Fine Restriction

Any outstanding unpaid fine blocks additional borrowing, regardless of the amount.

Example:

Reader D has an outstanding fine of ₹5.

Even though the amount is small, Reader D cannot borrow another book until the entire outstanding fine balance is paid.

The system must automatically reject the checkout when this condition is not satisfied.

Staff cannot override this restriction.

### 4.7 Borrowing Eligibility Check

When Staff scans a copy's barcode to issue it, the system checks:

1. Does the reader have fewer than 3 active loans?
2. Does the reader have zero outstanding unpaid fines?
3. Is the scanned physical copy available and borrowable?

If all checks pass, the system can create the loan.

If any check fails, the checkout is rejected.

### 4.8 Exact Copy Identification

**Book Issue:**

- Staff scans the physical copy's barcode.
- The system identifies the exact copy.
- The system associates that copy with the reader through a loan.

**Book Return:**

- Staff scans the returned physical copy's barcode.
- The system identifies the exact copy.
- The system processes the return for that copy.

When a Reader returns a book, Staff must identify **which specific physical copy is being returned**, not just the book's title.

### Example

Imagine the library has three physical copies of the same title:

| Title | Barcode | Status |
|---|---|---|
| Harry Potter | HP001 | Borrowed |
| Harry Potter | HP002 | Borrowed |
| Harry Potter | HP003 | Available |

Reader A borrowed the physical copy with barcode `HP001`.

When Reader A returns the book, Staff must scan barcode `HP001`.

### What happens in the system?

1. The system identifies the exact physical copy using its barcode.
2. It finds the active loan linked to barcode `HP001`.
3. It marks that loan as returned.
4. It updates the status of copy `HP001` to **Available**.

### Why is the barcode necessary?

All three physical copies have the same title. If Staff simply selects "Harry Potter", the system won't know which physical copy was returned.

**In simple terms:**

- **Title** identifies the book.
- **Barcode** identifies the individual physical copy.

### 4.9 Renewal Rules

Staff make the final decision to approve or reject a renewal request.

**Example:**

The following rules are confirmed:

1. A Reader can submit an in-app renewal request only before the final three-day window.
2. For a book due on December 10, December 7 is not allowed for an in-app renewal request.
3. The in-app renewal option is disabled on December 7, 8, 9, and 10.
4. During this period, the Reader must visit the library in person.
5. A submitted renewal request remains Pending until Staff makes a decision.
6. The original due date remains unchanged while the request is Pending.
7. If the request is approved, the due date is extended.
8. If the request is rejected, the original due date remains applicable.
9. If the book passes its due date without an approved renewal, standard late fines apply immediately.

**Example:**

Suppose the original due date is December 10.

| Date | In-app Renewal | Reader Notification |
|---|---|---|
| December 6 | Allowed, subject to other rules | No final-window notification |
| December 7 | Disabled | Visit the library |
| December 8 | Disabled | Visit the library |
| December 9 | Disabled | Visit the library |
| December 10 | Disabled | Visit the library |

The final-window notification dates are recorded as December 7–10 inclusive, following the agreed rule.

### 4.10 Pending Renewal Notifications

There are two separate notification conditions:

**Condition 1 — Final renewal window**

During the final renewal window, December 7–10 in the example above, the Reader receives a notification asking them to visit the library.

**Condition 2 — Pending request reminder**

The system calculates the time from the exact date and time when the Reader submitted the renewal request.

If the request remains Pending for 3 days, the system notifies the Reader to visit the library.

These are two different triggers and should be modelled separately.

### 4.11 Fine Rules

The following rules are confirmed:

- A late fine starts after the due date.
- Admin configures the late fee amount per day.
- A replacement charge applies if a Reader loses or damages a borrowed book.
- Outstanding unpaid fines block further borrowing until fully paid.

The detailed calculation and payment rules are listed under Hotspots because they have not yet been finalised.

### 4.12 Reader Registration

Staff can help a new Reader register.

A physical library card is optional because a Reader may lose the card.

The system must still be able to identify the Reader when Staff performs operations such as issuing a book.

---

## 5. Important Business Flows

These are the main business processes identified from the requirements.

### 5.1 Book Borrowing Flow

```mermaid
flowchart TD
    A[Reader visits library] --> B[Reader selects a book]
    B --> C[Staff identifies Reader]
    C --> D[Staff scans copy barcode]
    D --> E[System checks Reader eligibility]
    E --> F{Eligibility passed?}
    F -- No --> G[Checkout rejected]
    F -- Yes --> H{Copy available?}
    H -- No --> I[Checkout rejected]
    H -- Yes --> J[Create loan]
    J --> K[Associate copy with Reader]
    K --> L[Calculate due date]
    L --> M[Copy becomes Borrowed]
    M --> N[Reader can view borrowed book]
```

**Key validations:**
- Active loan count must be below the configured limit.
- Outstanding unpaid fine balance must be zero.
- Scanned copy must be available and borrowable.

### 5.2 Book Return Flow

```mermaid
flowchart TD
    A[Reader returns book] --> B[Staff scans barcode]
    B --> C[System identifies physical copy]
    C --> D[System finds active loan]
    D --> E[Process return]
    E --> F[Check due date]
    F --> G{Returned after due date?}
    G -- Yes --> H[Calculate applicable late fine]
    G -- No --> I[No late fine]
    H --> J[Update copy status]
    I --> J
    J --> K[Close loan]
    K --> L[Update Reader loan list]
```

**Note:** The exact fine calculation and the handling of Lost or Damaged copies are not fully decided. This diagram shows the normal return path.

### 5.3 Renewal Flow

```mermaid
flowchart TD
    A[Reader views borrowed books] --> B[Reader selects a book]
    B --> C{In-app request allowed?}
    C -- No --> D[Notify Reader to visit library]
    C -- Yes --> E[Submit renewal request]
    E --> F[Request status becomes Pending]
    F --> G[Original due date remains unchanged]
    G --> H[Notify Staff]
    H --> I[Staff reviews request]
    I --> J{Staff decision}
    J -- Approve --> K[Extend due date]
    J -- Reject --> L[Keep original due date]
    K --> M[Notify Reader]
    L --> M

    F --> N{Pending for 3 days from exact submission time without a decision?}
    N -- Yes --> O[Notify Reader to visit library]
    N -- No --> I
```

**Additional notification triggers:**

- During the final renewal window, notify the Reader to visit the library instead of allowing an in-app renewal request.
- If a renewal request remains Pending (neither approved nor rejected) for 3 days from its exact submission date and time, notify the Reader to visit the library.

**Important:** The 3-day notification does not automatically approve or reject the renewal request. The request remains Pending until Staff makes a decision.

The outcome of a Pending request when its original due date arrives is still unresolved.

### 5.4 Fine Payment Flow

```mermaid
flowchart TD
    A[Reader has an outstanding fine] --> B[Reader views fine details]
    B --> C[Reader makes payment]
    C --> D[Payment is processed]
    D --> E{Payment successful?}
    E -- Yes --> F[Update outstanding balance]
    E -- No --> G[Keep outstanding balance]
    F --> H{Outstanding balance zero?}
    H -- Yes --> I[Borrowing restriction removed]
    H -- No --> J[Borrowing remains blocked]
    G --> J
```

**Note:** This is a conceptual flow. Payment methods, confirmation, partial payments, and failure handling still need to be defined.

### 5.5 Book Catalogue and Copy Lifecycle

```mermaid
flowchart TD
    A[Staff adds a book title] --> B[Add physical copies]
    B --> C[Assign unique barcode to each copy]
    C --> D[Title appears in active catalogue]
    D --> E[Copies are managed individually]
    E --> F{Any usable copies remaining?}
    F -- Yes --> G[Keep title active]
    F -- No --> H[Remove title from active catalogue]
    H --> I[Preserve historical records]
    I --> J{Lost copy found or damaged copy repaired?}
    J -- Yes --> K[Locate existing title and copy]
    K --> L[Change existing copy status to Available]
    L --> M[Reactivate existing title]
    J -- No --> N[Keep title inactive]
```

---

## 6. Persona-Based Application Flows

The following flows describe what each persona does when using the application.

They are user-journey flows, not event models.

### 6.1 Reader Flow

```mermaid
flowchart TD
    A([Start]) --> B[Sign up or Log in]
    B --> C[Reader Dashboard]
    C --> D[Search Books]
    D --> E[View Book Details]
    E --> F[Check Availability]
    F --> G{Book available?}
    G -- No --> H[View unavailable status]
    G -- Yes --> I[Visit Library]
    I --> J[Staff scans physical copy barcode]
    J --> K[System checks borrowing eligibility]
    K --> L{Eligible?}
    L -- No --> M[Checkout rejected]
    L -- Yes --> N[Book issued]
    N --> O[View Borrowed Books]
    O --> P[View Title, Barcode and Due Date]
    P --> Q{Need renewal?}
    Q -- No --> R[Return book]
    Q -- Yes --> S{In-app renewal allowed?}
    S -- Yes --> T[Submit Renewal Request]
    T --> U[Wait for Staff decision]
    U --> V{Approved?}
    V -- Yes --> W[View updated due date]
    V -- No --> X[Original due date remains]
    S -- No --> Y[Visit library in person]
    W --> R
    X --> R
    Y --> R
    R --> Z[Staff scans returned copy barcode]
    Z --> AA[Return processed]
    AA --> AB[Check outstanding fines]
    AB --> AC[Pay outstanding fines if applicable]
    AC --> AD([End])
```

**Reader's main responsibility:** Find books, borrow them through the library, track due dates, submit renewal requests when allowed, and return books.

### 6.2 Staff Flow

Staff perform both Librarian and Book Arranger responsibilities.

```mermaid
flowchart TD
    A([Start]) --> B[Staff Login]
    B --> C[Staff Dashboard]
    C --> D{Select activity}

    D --> E[Reader Registration]
    E --> F[Create Reader Account]

    D --> G[Book Issue]
    G --> H[Identify Reader]
    H --> I[Scan Copy Barcode]
    I --> J[System Checks Eligibility]
    J --> K{Eligible and copy available?}
    K -- No --> L[Reject Checkout]
    K -- Yes --> M[Create Loan]

    D --> N[Book Return]
    N --> O[Scan Returned Copy Barcode]
    O --> P[Identify Active Loan]
    P --> Q[Process Return]
    Q --> R[Update Loan and Copy Status]

    D --> S[Renewal Management]
    S --> T[View Pending Requests]
    T --> U[Review Request]
    U --> V{Approve?}
    V -- Yes --> W[Extend Due Date]
    V -- No --> X[Reject Request]

    D --> Y[Fine Collection]
    Y --> Z[View Outstanding Fine]
    Z --> AA[Collect Payment]
    AA --> AB[Update Payment Status]

    D --> AC[Catalogue Management]
    AC --> AD[Add or Update Title]
    AC --> AE[Add Physical Copies]
    AE --> AF[Generate Barcode]
    AC --> AG[Update Copy Status]
    AG --> AH[Check Usable Copies]
    AH --> AI{Any usable copies?}
    AI -- Yes --> AJ[Keep Title Active]
    AI -- No --> AK[Remove Title from Active Catalogue]

    F --> C
    L --> C
    M --> C
    R --> C
    W --> C
    X --> C
    AB --> C
    AJ --> C
    AK --> C
```

**Staff's main responsibility:** Handle daily library operations, maintain reader and loan records, manage the catalogue, and review renewal requests.

### 6.3 Boss / Admin Flow

```mermaid
flowchart TD
    A([Start]) --> B[Admin Login]
    B --> C[Admin Dashboard]
    C --> D{Select activity}

    D --> E[Configure Library Rules]
    E --> F[Set Maximum Borrowing Limit]
    E --> G[Set Borrowing Duration]
    E --> H[Set Late Fee Amount]
    F --> I[Save Rules]
    G --> I
    H --> I
    I --> J[Notify Readers about rule changes]

    D --> K[Manage Staff Accounts]
    K --> L[Create or Manage Staff Account]

    D --> M[Manage Reader Restrictions]
    M --> N[Block Reader Account]
    N --> O[Blocking consequences need clarification]

    D --> P[View Reports]
    P --> Q[Popular Books]
    P --> R[Books Borrowed Today]
    P --> S[Total Fines Collected]

    D --> T[Perform Staff Operations]
    T --> U[Issue, Return, Renew, Fine or Catalogue Operations]

    J --> C
    L --> C
    O --> C
    Q --> C
    R --> C
    S --> C
    U --> C
```

**Admin's main responsibility:** Define library-wide rules, manage Staff accounts, oversee restrictions and reports, and perform Staff operations when needed.

---

## 7. How the Three Personas Interact

The personas are not isolated. Their actions are connected through the same library operations.

```mermaid
flowchart TD
    A[Admin / Boss] --> B[Defines Library Rules]
    A --> C[Manages Staff Accounts]
    A --> D[Views Reports]

    E[Reader] --> F[Searches Books]
    E --> G[Views Borrowed Books]
    E --> H[Submits Renewal Request]
    E --> I[Returns Book]

    F --> J[Library System]
    G --> J
    H --> J
    I --> J

    K[Staff] --> L[Issues Books]
    K --> M[Returns Books]
    K --> N[Reviews Renewal Requests]
    K --> O[Manages Catalogue]
    K --> P[Collects Fines]

    L --> J
    M --> J
    N --> J
    O --> J
    P --> J

    B --> J
    J --> Q[Checks Borrowing Rules]
    J --> R[Maintains Loan and Copy Information]
    J --> S[Sends Notifications]
    J --> T[Provides Reports]

    Q --> L
    R --> G
    S --> E
    T --> D
```

### Interaction Summary

| Persona | Main Interaction | System Responsibility |
|---|---|---|
| Reader | Searches and borrows books | Shows catalogue and borrowing information |
| Reader | Submits renewal request | Records request and notifies Staff |
| Staff | Issues a book | Validates eligibility and creates a loan |
| Staff | Returns a book | Identifies exact copy and processes return |
| Staff | Reviews renewal | Records approval or rejection |
| Staff | Manages catalogue | Maintains titles, copies, barcodes, and statuses |
| Admin | Changes library rules | Applies configured rules |
| Admin | Manages Staff | Maintains Staff accounts |
| Admin | Views reports | Presents library activity and financial information |

---

## 8. Additional Features — Future Scope

These features were identified but are not planned for the current MVP.

### 8.1 Save a Book — Bookmark

Saving a book and reserving a book are two different concepts.

**Save:**
- The Reader bookmarks a book.
- It is for personal reference.
- It does not hold the physical copy.
- It does not prevent another Reader from borrowing it.

### 8.2 Reserve a Book

**Reserve:**
- The Reader intends to visit the library later.
- The Reader requests that the library keep a book aside.
- Staff handles the reservation when the Reader arrives.

Both Save and Reserve are additional features and are excluded from the current MVP.

| Feature | Meaning | MVP |
|---|---|---|
| Save | Bookmark for personal reference | No |
| Reserve | Ask the library to keep a book aside | No |

---

## 9. Hotspots — Decisions Still Required

A hotspot is a business rule or behaviour that has not yet been fully decided.

These items should not be silently assumed during Event Modelling.

### 9.1 Renewal Handling

| Hotspot | What Needs Clarification |
|---|---|
| Pending request reaches due date | Does it remain Pending, expire, or get rejected? |
| Pending request reminder | How frequently should reminders be sent after the 3-day threshold? |
| Final-window notifications | Should a notification be sent every day during December 7–10, or is another frequency intended? |
| Multiple notifications | How should duplicate notifications from the two separate triggers be handled? |

### 9.2 Fine Calculation and Payment

| Hotspot | What Needs Clarification |
|---|---|
| Fine calculation timing | Is the fine calculated daily, at return, or through another process? |
| Fine rate changes | If Admin changes the daily fine amount, does it affect existing loans or only future loans? |
| Payment methods | Which payment methods are supported? |
| Payment confirmation | What confirms that a fine has been paid? |
| Partial payments | Are partial payments allowed, or must the full balance be paid at once? |
| Lost book after due date | How should late fines and replacement charges interact? |
| Damaged book after due date | How should late fines and replacement charges interact? |

### 9.3 Lost/Damaged Books and Active Loans

This is an important unresolved area.

The system already has identified copy statuses such as Lost and Damaged, and it must preserve the barcode and historical records.

However, the following behaviour still needs clarification:

- What happens to an active loan when a borrowed book is marked Lost?
- What happens to an active loan when a borrowed book is marked Damaged?
- When should the loan be closed?
- When should a replacement charge be applied?
- What happens if a Lost or Damaged book is later found or repaired while the original loan is still active?

The reactivation rule itself is confirmed: the existing title and copy can be reactivated, with the original barcode and history preserved.

### 9.4 Reader Blocking and Unblocking

Admin can block a Reader, but the following rules are not yet decided:

- Can a blocked Reader log in?
- Can a blocked Reader return borrowed books?
- Can a blocked Reader pay outstanding fines?
- Can a blocked Reader view their borrowing history?
- Who can unblock a Reader?
- Under what conditions can the account be unblocked?

### 9.5 Reports

The Boss wants reports such as:

- Popular books.
- Books borrowed today.
- Total fines collected.

However, the exact definitions and calculations are not yet decided.

For example:
- How is a popular book identified?
- Does "borrowed today" count issued loans only?
- Does total fines collected include only successfully paid fines?

### 9.6 Library Rule Changes

Admin can change the borrowing duration.

The following needs clarification:

- Do changes apply only to future loans?
- Do they also affect existing active loans?

The system should notify Readers when library rules change. The exact notification content and delivery behaviour may need further definition.

### 9.7 Reader Identification and Duplicate Accounts

The system needs a reliable way to identify an existing Reader during registration.

The following needs clarification:

- Is email the unique identifier?
- Is phone number the unique identifier?
- Are multiple attributes used together?
- What should happen if a duplicate Reader is detected?

### 9.8 Other Operational Details

Some additional details may need clarification during detailed design:

- What happens if Staff scans an unknown barcode?
- What happens if Staff scans a copy that is already Borrowed?
- What happens if a return is attempted without a matching active loan?
- What should happen if a barcode is damaged and cannot be scanned?

These should be addressed before finalising the related operational flows.

---

## 10. Recommended Event Modelling Boundaries

The persona flows above explain what each person does.

Event Modelling should go one level deeper and identify the meaningful business changes that happen as a result of those actions.

The focus should be on the business events, not merely the screens or buttons.

### 10.1 Persona Flow vs Event Modelling

| Persona Flow | Event Modelling |
|---|---|
| Reader searches for a book | Book Search Performed (if search activity needs to be recorded) |
| Staff scans a copy | Copy Identified for Checkout |
| Staff issues a book | Loan Created / Book Issued |
| Reader submits renewal | Renewal Request Submitted |
| Staff approves renewal | Renewal Request Approved |
| Staff rejects renewal | Renewal Request Rejected |
| Staff scans returned copy | Book Returned / Loan Closed |
| Reader pays a fine | Fine Payment Recorded |
| Staff adds a new title | Book Title Added |
| Staff adds a copy | Physical Copy Added |
| Admin changes borrowing limit | Borrowing Limit Updated |
| Admin changes late fee | Late Fee Rule Updated |

The names above are illustrative event candidates. The final event names and boundaries should be established during Event Modelling.

### 10.2 Three Important Concepts

**Command**

A command represents an intention to perform an action or change something.

Examples:
- Issue Book
- Return Book
- Submit Renewal Request
- Approve Renewal Request
- Update Borrowing Limit

**Event**

An event records that something has happened successfully.

Examples:
- Book Issued
- Book Returned
- Renewal Request Submitted
- Renewal Request Approved
- Borrowing Limit Updated

**Query**

A query retrieves information without changing business state.

Examples:
- Search Books
- View Borrowed Books
- Check Return Date
- View Outstanding Fines
- View Popular Books

### 10.3 Suggested Areas for Event Modelling

The initial Event Modelling exercise can be divided into these business areas:

1. Reader Registration and Profile Management
2. Book Catalogue Management
3. Physical Copy and Barcode Management
4. Book Issue and Borrowing Eligibility
5. Book Return and Loan Closure
6. Renewal Request and Approval
7. Fine Calculation and Payment
8. Library Rule Management
9. Staff Account Management
10. Reader Blocking and Restrictions
11. Reports and Notifications

The unresolved hotspots should remain visible during modelling rather than being converted into assumed behaviour.

---

## 11. MVP Scope Summary

| Area | Included in MVP? | Notes |
|---|---|---|
| Reader Registration and Login | Yes | Reader account management |
| Book Search | Yes | Search by title, author, and category |
| Book Availability | Yes | Active catalogue |
| Physical Copy Tracking | Yes | Unique barcode for each copy |
| Book Issue | Yes | Barcode scan and eligibility checks |
| Book Return | Yes | Exact copy identified by barcode |
| Borrowing Limit | Yes | Maximum 3 active loans; Admin configurable |
| Unpaid Fine Restriction | Yes | Any unpaid balance blocks borrowing |
| Renewal Request | Yes | Staff approval required |
| Renewal Notifications | Yes | Final window and pending-request triggers |
| Fine Management | Yes | Detailed calculation/payment rules need clarification |
| Catalogue Management | Yes | Add, update, remove, and reactivate titles/copies |
| Copy Status Management | Yes | Preserve history and barcode |
| Staff Account Management | Yes | Admin managed |
| Reader Blocking | Yes | Consequences need clarification |
| Reports | Yes | Definitions need clarification |
| Save / Bookmark | No | Future feature |
| Book Reservation | No | Future feature |

---

## 12. Important Modelling Guidelines

1. Do not treat a Book Title and a Physical Copy as the same thing.
2. Every physical copy has its own unique barcode.
3. A loan associates a specific physical copy with a specific Reader.
4. Book return must identify the exact physical copy.
5. A Reader cannot borrow if they already have 3 active loans.
6. A Reader cannot borrow while any unpaid fine remains.
7. Staff cannot override the borrowing restrictions.
8. Staff makes the final renewal approval/rejection decision.
9. A Pending renewal request does not change the original due date.
10. A title removed from the active catalogue must retain its historical records.
11. Reactivating a title must reuse the existing title and physical copy records.
12. Saving a book and reserving a book are different features.
13. Save and Reserve are outside the current MVP.
14. Do not assume unresolved hotspot behaviour.
15. Keep the Reader, Staff, and Admin flows connected to the same library business operations.

---

## 13. Current Understanding and Next Step

The current requirements establish the main responsibilities of the three personas and the core library operations.

The most important business rules are now identified:

- Individual physical copies are tracked using unique barcodes.
- Borrowing is restricted by the global active-loan limit and outstanding unpaid fines.
- Staff controls the final renewal decision.
- Fine rules are configurable by Admin.
- Lost and Damaged copies have to be handled without losing historical records.
- Titles with no usable copies are removed from the active catalogue and can later be reactivated.
- Save and Reserve are future features, not MVP requirements.

The remaining hotspots should be kept visible and resolved before their related business behaviour is finalised.

**Recommended next step:**

Start Event Modelling with the core borrowing journey:

**Reader → Search Book → Staff Scans Copy → System Validates Eligibility → Loan Created → Reader Borrows Book.**

This journey touches the Reader, Staff, physical copy, barcode, borrowing rules, and loan records. It provides a practical starting point for identifying commands, events, queries, validations, and notifications.