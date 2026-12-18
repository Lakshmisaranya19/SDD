# Digital Library Management System
## Requirements Review & Event Modelling Preparation

## 1. Purpose

The Digital Library Management System allows users to search for digital books and access them through an e-lending process.

The system supports:
- Guest users searching and exploring the digital book catalogue.
- Members accessing available digital books through e-lending.
- Members viewing their currently e-lent books and expiry dates.
- Members initiating renewal when eligible.
- Members manually ending e-lending before the expiry date.
- Automatic expiry and revocation of access when the expiry date is reached.
- Librarians managing the digital book catalogue and determining the e-lending duration.

The purpose of this document is to identify the system requirements, business rules, important workflows, and areas that need clarification before Event Modelling.

## 2. Personas

The system has two main personas.

### 2.1 Library User

A Library User can interact with the system in two ways.

**Guest**
- A user who has not registered or logged in.
- Can explore and search the digital book catalogue.
- Can view book details and availability.
- Must register and log in to use e-lending functionality.

**Member**
- A registered user who has logged in.
- Can search for digital books.
- Can e-lend available books, subject to eligibility.
- Can view currently e-lent books.
- Can view e-lending expiry dates.
- Can initiate renewal when the renewal option is available.
- Can manually end e-lending before its expiry date.
- Can manage their profile.

### 2.2 Librarian

The Librarian manages the digital library's operations.

Responsibilities include:
- Managing the digital book catalogue.
- Adding new digital books.
- Updating book information.
- Removing books from the catalogue when required.
- Determining the e-lending duration.
- Configuring the maximum active e-lending limit.
- Handling member-related issues within authorised responsibilities.

## 3. Features by Persona

### 3.1 Guest Features

| Feature | Description |
|---|---|
| Search Books | Search for books using title, author, or category. |
| View Book Details | View information about a selected book. |
| Check Availability | See whether a digital book is available for e-lending. |
| Register | Create a Member account. |

### 3.2 Member Features

| Feature | Description |
|---|---|
| Login | Log in to an existing account. |
| Search Books | Search the digital book catalogue. |
| View Availability | Check whether a book is available. |
| E-lend a Book | Access an available digital book if eligible. |
| View E-lent Books | View currently e-lent books. |
| View Expiry Date | Check when the e-lending period expires. |
| Renew E-lending | Initiate renewal when the renewal option is available. |
| End E-lending | Manually end e-lending before the expiry date. |
| Manage Profile | View and update profile information. |
| Receive Notifications	| Receive notifications before e-lending expiry, after successful renewal, and when e-lending expires. |

### 3.3 Librarian Features

| Feature | Description |
|---|---|
| Manage Catalogue | Add, update, and remove digital books. |
| Determine E-lending Duration | Decide the duration for which a digital book can be e-lent. |
| Configure Maximum Active E-lending Limit | Configure the maximum number of active e-lent books a Member can have. |
| Manage Members | Handle member-related issues within authorised responsibilities. |

## 4. Confirmed Business Rules

### 4.1 Digital Book Catalogue and Availability

- Members and guests can search for digital books.
- Books can be searched by title, author, and category.
- Users can view book details.
- Users can check whether a book is available for e-lending.
- Only available books can proceed through the e-lending process.
- The system follows a **one copy – one user** model.
- A digital copy can be actively e-lent to only one Member at a time.

### 4.2 Maximum Active E-lending Limit

- A Member can have a maximum of 3 active e-lent books.
- The limit applies globally to each Member.
- A Member who has already reached the limit cannot e-lend another book.
- The Member must end an existing e-lending period or wait for an existing one to expire before accessing another book, if the limit has been reached.
- The Librarian has the authority to configure the maximum active e-lending limit.

### 4.3 E-lending Eligibility

Before granting e-lending, the system checks:

1. Whether the Member has reached the maximum active e-lending limit.
2. Whether the selected digital book is available.

If both conditions are satisfied:
- The system grants e-lending.
- An e-lending record is created.
- An e-lending expiry date is assigned.
- The Member can access the digital book.

If either condition fails, e-lending is not granted.

### 4.4 E-lending a Digital Book

- A Member selects an available digital book.
- The system checks e-lending eligibility.
- If the Member is eligible, e-lending is granted.
- The system creates an e-lending record.
- The system assigns an expiry date based on the configured e-lending duration.
- The Member can access the digital book until the expiry date.

### 4.5 Viewing Currently E-lent Books

- Members can view all their currently e-lent books.
- Members can view the expiry date of each e-lent book.
- Members can identify which books are eligible for renewal.

### 4.6 E-lending Renewal Rules

- A Member can renew an e-lent book only by explicitly selecting the Renew option.
- The renewal option becomes available exactly 2 days before the e-lending expiry date.
- The system allows a maximum of **2 successful renewals per e-lending record**.
- The renewal count is maintained separately for each e-lending record, not permanently against the Member and title combination.
- If the Member has not used both renewals for the current e-lending record, the Member can request a renewal.
- If the current e-lending record has already used 2 renewals, further renewal is not allowed for that record.
- Each successful renewal extends the e-lending period by 7 days from the date the Member initiates the renewal.
- After successful renewal, the system updates the e-lending record and notifies the Member.
- Renewal is never automatic; the Member must initiate it.
- When an e-lending ends or expires, its renewal history remains associated with that completed record.
- If the same Member e-lends the same title again later, a new e-lending record is created and its renewal count starts at **0 of 2**.
- The previous e-lending record's renewal count does not carry forward to the new record.

**Example: How the Renewal Limit Works**

Suppose Title **SS** has a maximum renewal limit of **2 renewals per e-lending record**.

| Action by Member | Renewal Count | System Decision | Result |
|---|---:|---|---|
| Initial E-lending (SS01) | 0 of 2 | Allowed | Digital book access granted for 7 days. |
| 1st Renewal | 1 of 2 | **Allowed (0 < 2)** | Expiry date extended; renewal count becomes 1. |
| 2nd Renewal | 2 of 2 | **Allowed (1 < 2)** | Expiry date extended; renewal count becomes 2. |
| 3rd Renewal Attempt | 2 of 2 | **Blocked (2 = 2)** | Renewal limit reached for this e-lending record. |

**Important:** When this e-lending ends or expires, its renewal history remains with that record. If the Member e-lends Title SS again later, a new e-lending record is created and its renewal count starts fresh at **0 of 2**.

### 4.7 Manual Early Termination

- A Member can manually end e-lending before the expiry date.
- The Member must explicitly choose the End E-lending option.
- The system asks the Member for confirmation before ending e-lending.
- Once the Member confirms, e-lending ends immediately.
- The system revokes the Member's access to the digital book.
- The e-lending record is updated to reflect that e-lending has ended.
- The digital copy becomes available for another Member, subject to the one copy – one user rule.
- If the Member wants to access the same book again, it is treated as a new e-lending.
- The Member must satisfy the e-lending eligibility conditions again.
- The new e-lending record starts with a fresh renewal count of 0 of 2.

### 4.8 Automatic E-lending Expiry and Access Revocation

- Every e-lending record has an expiry date.
- If the Member does not renew the book, e-lending expires when the expiry date is reached.
- The system automatically ends the Member's access to the digital book.
- The system updates the e-lending record to reflect its expired status.
- The digital copy becomes available for another Member, subject to the one copy – one user rule.
- The renewal history remains associated with the completed e-lending record.
- If the Member e-lends the same title again later, a new e-lending record is created with a renewal count of 0 of 2.

**Terminology:**
- **Automatic Access Expiry:** The permitted e-lending period reaches its end date.
- **Automatic Access Revocation:** The system removes the Member's permission to access the digital book.

For this system, when e-lending expires, the system revokes access.

### 4.9 Digital Reading Rules

- The system supports online reading.
- Offline reading is not supported.
- Access is controlled by the system.

### 4.10 E-lending Notifications

The system must notify Members in the following situations:

1. **Before E-lending Expiry:** The system sends a notification to the Member before the e-lending expiry date.
2. **Successful Renewal:** The system sends a notification to the Member after a renewal is successfully completed.
3. **E-lending Expiry:** The system sends a notification to the Member when the e-lending period expires and access is revoked.

These notifications keep Members informed about their e-lending status and important expiry-related updates.

## 5. Important Business Flows

### 5.1 Guest Flow

```mermaid
flowchart TD
    A[Guest opens the application] --> B[Search for digital books]
    B --> C[View book details]
    C --> D[Check book availability]
    D --> E{Wants to use e-lending?}
    E -->|No| F[Continue exploring catalogue]
    E -->|Yes| G[Register as a Member]
    G --> H[Account created]
    H --> I[Log in]
    I --> J[Access Member features]
```

### 5.2 Member Registration and Login Flow

```mermaid
flowchart TD
    A[User opens the application] --> B{Existing member?}
    B -->|No| C[Register account]
    C --> D[Account created]
    B -->|Yes| E[Enter login credentials]
    D --> E
    E --> F{Credentials valid?}
    F -->|Yes| G[Member logged in]
    F -->|No| H[Display login error]
    H --> E
    G --> I[Access Member features]
```

### 5.3 Book Search and E-lending Flow

```mermaid
flowchart TD
    A[Member logs in] --> B[Search for a digital book]
    B --> C[View book details]
    C --> D{Book available?}
    D -->|No| E[Display unavailable status]
    D -->|Yes| F[Check e-lending eligibility]
    F --> G{Maximum active limit reached?}
    G -->|Yes| H[Display limit reached message]
    G -->|No| I[Grant e-lending]
    I --> J[Create new e-lending record]
    J --> K[Set renewal count to 0 of 2]
    K --> L[Assign expiry date]
    L --> M[Member accesses digital book]
```

### 5.4 E-lending Renewal Flow

```mermaid
flowchart TD
    A[Member views currently e-lent books] --> B[Selects a book]
    B --> C{Exactly 2 days before expiry?}
    C -->|No| D[Renewal option unavailable]
    C -->|Yes| E[Member chooses Renew]
    E --> F{Has this e-lending record used 2 renewals?}
    F -->|Yes| G[Renewal not allowed]
    F -->|No| H[Approve renewal]
    H --> I[Increase renewal count by 1]
    I --> J[Set expiry to 7 days from renewal date]
    J --> K[Update e-lending record]
    K --> L[Notify Member]
```

### 5.5 Manual Early Termination Flow

```mermaid
flowchart TD
    A[Member views currently e-lent books] --> B[Selects a book]
    B --> C[Chooses End E-lending]
    C --> D[System asks for confirmation]
    D --> E{Member confirms?}
    E -->|No| F[Keep e-lending active]
    E -->|Yes| G[End e-lending]
    G --> H[Revoke Member access]
    H --> I[Update e-lending record]
    I --> J[Make digital copy available]
```

### 5.6 Automatic E-lending Expiry Flow

```mermaid
flowchart TD
    A[E-lending is active] --> B[Expiry date is reached]
    B --> C[System ends e-lending]
    C --> D[Revoke Member access]
    D --> E[Notify Member about expiry]
    E --> F[Make digital copy available] 
```

### 5.7 Digital Book Catalogue Management Flow

```mermaid
flowchart TD
    A[Librarian opens catalogue management] --> B{Select operation}
    B -->|Add| C[Enter digital book details]
    C --> D[Add book to catalogue]
    B -->|Update| E[Select existing book]
    E --> F[Update book details]
    B -->|Remove - Hotspot| G[Select book]
    G --> H[Remove book from catalogue]
```

## 6. Persona-Based Application Flows

### 6.1 Guest Flow

1. Guest opens the application.
2. Guest searches for digital books.
3. Guest views book details.
4. Guest checks book availability.
5. Guest can continue exploring the catalogue.
6. If the Guest wants to use e-lending, they register to become a Member.
7. After registration, the user can log in and access Member features.

### 6.2 Member Flow

1. Member logs in.
2. Member searches for a digital book.
3. Member checks availability.
4. Member selects a book for e-lending.
5. System checks e-lending eligibility.
6. If eligible, e-lending is granted and a new e-lending record is created with a renewal count of 0 of 2.
7. Member accesses the digital book online.
8. Member views currently e-lent books and expiry dates.
9. Exactly 2 days before expiry, the renewal option becomes available.
10. Member chooses Renew if they want to extend the e-lending period.
11. System checks the renewal count for that specific e-lending record.
12. If fewer than 2 renewals have been used, the system approves the renewal, increases the count by one, and extends e-lending by 7 days from the renewal date.
13. If 2 renewals have already been used, further renewal is not allowed for that record.
14. Member can manually end e-lending before expiry by confirming the action.
15. If the Member does not renew or end e-lending early, access expires and is revoked automatically.
16. If the Member e-lends the same title again later, the new e-lending record starts with a renewal count of 0 of 2.

### 6.3 Librarian Flow

1. Librarian logs in.
2. Librarian manages the digital book catalogue.
3. Librarian sets the e-lending duration.
4. Librarian sets the maximum active e-lending limit.
5. The system uses the configured duration when assigning an expiry date to a new e-lending record.
6. When a Member requests to e-lend a book, the system checks whether the Member has already reached the maximum active e-lending limit set by the Librarian.

## 7. How the Two Personas Interact

| Library User | Librarian |
|---|---|
| Searches for digital books | Manages the digital book catalogue |
| Checks book availability | Updates catalogue information |
| Requests e-lending | System grants e-lending based on eligibility |
| Views currently e-lent books | Sets e-lending duration |
| Initiates renewal | Sets the maximum active e-lending limit |
| Ends e-lending early | No Librarian approval is required for early termination |

The system connects the two personas by processing Member requests and allowing the Librarian to perform the required management activities.

## 8. Additional Features — Future Scope

### 8.1 Save a Book

- Members can save a digital book for future reference.
- Saved books are maintained as a personal list.
- Saving a book does not grant e-lending access.

### 8.2 Reservation

- Members can reserve a digital book that is currently unavailable.
- The reservation allows the Member to request access when the book becomes available.

**Decision still required:** Reservation priority, notification behaviour, and how a reservation becomes an e-lending opportunity.

Reservation is not currently part of the e-lending renewal process.

## 9. Hotspots — Decisions Still Required

These are areas where business rules are not yet clear and need discussion before finalising the Event Model.

### 9.1 Digital Book Availability

- The current model follows one copy – one user.
- What happens if a digital book is removed from the catalogue while a Member has an active e-lending record?
- What happens if the digital book becomes unavailable due to a catalogue or licensing change?

### 9.2 E-lending Duration and Configuration

- The Librarian sets the e-lending duration.
- Can the Librarian change the e-lending duration at any time?
- If the duration changes, does it affect existing active e-lending records or only new ones?

### 9.3 Member Account Management

- Can a Member be blocked or suspended?
- Who can block or unblock a Member?
- What happens to active e-lending records when a Member is blocked?
- How are duplicate Member accounts handled?

### 9.4 Reports and Notifications

- What reports should be available to the Librarian?
- How many days before expiry should the system send the reminder notification?

## 10. Low-Complexity Scenarios

### 10.1 Manual Early Termination

The following scenarios should be considered when modelling manual early termination.

| Scenario | Expected Behaviour |
|---|---|
| Member ends e-lending early | Access is revoked immediately and the digital copy becomes available again. |
| Member accidentally selects End E-lending | The system asks for confirmation before ending e-lending. If the Member cancels, e-lending remains active. |
| Member wants to access the same book again | A new e-lending is created if the digital copy is available and the Member is eligible. |
| Member ends e-lending after renewal | The current e-lending ends. Its previous renewal history is retained. |
| Member ends one book while at the maximum active limit | The active e-lending count decreases by one, allowing the Member to e-lend another available book, subject to eligibility. |

### 10.2 Renewal Count Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Member has not used any renewal for the current e-lending record | Renewal count is 0 of 2. |
| Member successfully renews once | Renewal count becomes 1 of 2. |
| Member successfully renews twice | Renewal count becomes 2 of 2. No further renewal is allowed for that record. |
| Member ends or allows the e-lending to expire after using both renewals | The completed record retains its renewal history. |
| Member e-lends the same title again later | A new e-lending record is created with a renewal count of 0 of 2. |

These scenarios can be handled using the existing E-lending Renewal and Manual Early Termination flows. A separate permanent renewal counter for a Member and title combination is not required.

## 11. Recommended Event Modelling Boundaries

The following areas can be considered as potential modelling boundaries.

| Area | Main Responsibility |
|---|---|
| Member Management | Registration, login, and Member profile management |
| Digital Book Catalogue | Adding, updating, searching, and removing digital books |
| E-lending Management | Eligibility checks, granting e-lending, and managing active e-lending records |
| E-lending Renewal Management | Member-initiated renewal, renewal eligibility checks, renewal count per e-lending record, and expiry date updates |
| Access Termination Management | Manual early termination, automatic expiry, and revoking access |
| Notification Management | Sending notifications for relevant system events |

These are suggested boundaries for Event Modelling. They are not necessarily separate technical services.

## 12. MVP Scope Summary

The initial version should focus on essential functionality.

| Persona | MVP Features |
|---|---|
| Guest | Search books, view book details, check availability, register |
| Member | Login, search books, e-lend books, view e-lent books, view expiry dates, initiate renewal, manually end e-lending, access digital books online |
| Librarian | Manage digital book catalogue, set e-lending duration, set maximum active e-lending limit |

Other features such as saving books, reservations, advanced reports, and additional account-management capabilities can be considered for future scope.

## 13. Important Modelling Guidelines

When creating the Event Model:

1. Identify commands initiated by the Library User and Librarian.
2. Identify the events that occur after successful commands.
3. Identify the read models required to display information to users.
4. Model e-lending eligibility checks separately from the act of granting e-lending.
5. Model renewal as a Member-initiated action.
6. Model renewal eligibility checks separately from successful renewal.
7. Maintain the renewal count on the individual e-lending record.
8. Create a fresh renewal count for every new e-lending record.
9. Model manual early termination as a Member-initiated action.
10. Model automatic e-lending expiry and access revocation separately from manual termination.
11. Identify notifications triggered by important events.
12. Keep confirmed business rules separate from unresolved decisions.
13. Do not model future-scope features as part of the MVP unless their inclusion is confirmed.

## 14. Current Understanding and Next Step

The Digital Library Management System has two main personas:

- **Library User:** Can be a Guest or a Member.
- **Librarian:** Manages the digital book catalogue, sets the e-lending duration, and sets the maximum active e-lending limit.

The main business process is:

**Search Digital Book → Check Availability → Check E-lending Eligibility → Grant E-lending → Access Digital Book → Member Initiates Renewal (if eligible) → Extend E-lending by 7 Days OR Manually End E-lending OR Access Expires → Revoke Access.**

### Confirmed Renewal Rules

- Renewal is initiated by the Member.
- Renewal becomes available exactly 2 days before expiry.
- A maximum of 2 successful renewals is allowed per e-lending record.
- The renewal count belongs to the individual e-lending record, not permanently to the Member and title combination.
- The system checks the renewal count for the current e-lending record.
- If fewer than 2 renewals have been used, renewal can be approved.
- Each successful renewal extends the e-lending period by 7 days from the renewal date.
- The system updates the e-lending record and notifies the Member.
- A new e-lending record starts with a renewal count of 0 of 2, even if the Member e-lends the same title again later.
- The previous e-lending record retains its renewal history.

### Confirmed Manual Early Termination Rules

- The Member can end e-lending before expiry.
- The system asks for confirmation.
- Once confirmed, access is revoked immediately.
- The digital copy becomes available again.
- Accessing the same book again requires a new e-lending.
- The new e-lending record starts with a fresh renewal count.

### Confirmed Digital Access Rules

- One copy – one user.
- Offline reading is not supported.
- Access expires automatically when the expiry date is reached.
- The system revokes access after expiry.
- Fine Management is not part of the current requirements.

The next step is to resolve the remaining hotspots and then finalise the Event Model based on the agreed requirements.