# Digital Library Management System
## Requirements Review & Event Modelling Preparation

## 1. Purpose

The Digital Library Management System allows users to search for digital books and access them through an e-lending process.

The system supports:
- Guest users searching and exploring the digital book catalogue.
- Members accessing available digital books through e-lending.
- Members viewing their active e-lendings and expiry dates.
- Members initiating renewal when eligible.
- Members manually ending active e-lending before the expiry date.
- Automatic expiry and revocation of access when the expiry date is reached.
- Librarians managing the digital book catalogue and digital copies.
- Librarians setting e-lending policies.
- Librarians viewing Member information and e-lending activities.
- Notifications about e-lending expiry and renewal activities.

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
- Can request new e-lending for available books, subject to eligibility.
- Can view their active e-lendings.
- Can view e-lending expiry dates.
- Can initiate renewal when the renewal option is available.
- Can manually end active e-lending before its expiry date.
- Can manage their profile.
- Can receive notifications related to e-lending.

### 2.2 Librarian

The Librarian manages the digital library's operations.

Responsibilities include:

**Catalogue and Digital Copy Management**
- Adding new digital books to the catalogue.
- Updating existing book information.
- Removing books from the catalogue.
- Marking books as unavailable for new e-lending when they are being phased out.

**E-lending Policy Configuration**
- Setting the default e-lending duration.
- Setting the maximum active e-lending limit.
- Setting the expiry reminder timing.

**Member Account Oversight**
- Viewing registered Members.
- Viewing Member e-lending status.

**Operational Visibility**
- Viewing active e-lendings.
- Viewing past e-lending records.
- Viewing basic library summary information.

## 3. Features by Persona

### 3.1 Guest Features

| Feature | Description |
|---|---|
| Search Books | Search for books using title, author, or category. |
| View Book Details | View information about a selected book. |
| Check Availability | See whether a digital book is available for new e-lending. |
| Register | Create a Member account. |

### 3.2 Member Features

| Feature | Description |
|---|---|
| Login | Log in to an existing account. |
| Search Books | Search the digital book catalogue. |
| View Availability | Check whether a book is available for new e-lending. |
| E-lend a Book | Request new e-lending for an available digital book if eligible. |
| View Active E-lendings | View currently active e-lendings. |
| View Expiry Date | Check when each active e-lending expires. |
| Renew E-lending | Initiate renewal when the renewal option is available. |
| End E-lending | Manually end active e-lending before the expiry date. |
| Manage Profile | View and update profile information. |
| Receive Notifications | Receive notifications before e-lending expiry, after successful renewal, and when e-lending expires. |

### 3.3 Librarian Features

| Feature | Description |
|---|---|
| Add a Digital Book | Add a new digital book with its basic details and digital copy identifier. |
| Update Book Information | Edit the details of an existing digital book. |
| Remove or Unlist a Digital Book | Remove a book immediately or mark it as unavailable for new e-lending when it has an active e-lending. |
| Configure E-lending Duration | Set the standard e-lending period. The new duration applies only to new e-lending records. |
| Configure Maximum Active E-lending Limit | Set the maximum number of books a Member can actively e-lend at the same time. |
| Configure Expiry Reminder Timing | Set how many days before expiry the system sends a reminder notification. |
| View Registered Members | Search and view registered Members and their current e-lending status. |
| View Active E-lendings | View currently active e-lendings, including the Member, book, and expiry date. |
| View E-lending History | View completed, manually ended, and expired e-lending records. |
| View Library Overview | View basic operational counts, including catalogue books, available books, active e-lendings, and registered Members. |

## 4. Confirmed Business Rules

### 4.1 Digital Book Catalogue and Availability

- Members and Guests can search for digital books.
- Books can be searched by title, author, and category.
- Users can view book details.
- Users can check whether a book is available for new e-lending.
- Only books available for new e-lending can be e-lent.
- The system follows a **one copy – one user** model.
- A digital copy can be actively e-lent to only one Member at a time.
- A book can be marked as **Unavailable for New E-lending** by the Librarian when it is being phased out of the catalogue.
- A book marked as Unavailable for New E-lending cannot be e-lent by new Members.
- A Member with an active e-lending can continue accessing the book until the current e-lending expiry date.
- When a book is marked Unavailable for New E-lending while an active e-lending exists, that active e-lending becomes **Unavailable for Renewal**.
- The Member can continue accessing the book until the current expiry date, but cannot renew the active e-lending.
- Once the active e-lending ends or expires, the system revokes access and the book is removed from the catalogue.

**Terminology clarification:** Unavailable for Renewal is the consequence of marking a book Unavailable for New E-lending while an active e-lending exists. It is not a separate Librarian-configured book status.

### 4.2 Maximum Active E-lending Limit

- The default maximum active e-lending limit is 3 books per Member.
- The limit applies globally to each Member.
- The Librarian can change the maximum active e-lending limit.
- A Member who has reached the configured limit cannot request new e-lending for another book.
- The Member must end an active e-lending or wait for one to expire before requesting new e-lending.

**When the Librarian changes the limit:**

- If the Librarian lowers the limit from 3 to 2, Members who currently have 3 active e-lendings can continue accessing those books until their e-lendings end or expire.
- However, they cannot request new e-lending while their active e-lending count is 2 or more.
- Once their active e-lending count drops below 2, they can request new e-lending for another available book, subject to the other eligibility conditions.

### 4.3 E-lending Eligibility

Before granting new e-lending, the system checks:

1. Whether the selected digital book is available for new e-lending.
2. Whether the Member has reached the maximum active e-lending limit.

If both conditions are satisfied:
- The system grants the new e-lending.
- A new e-lending record is created.
- An e-lending expiry date is assigned.
- The Member can access the digital book.

If either condition fails, new e-lending is not granted.

### 4.4 E-lending a Digital Book

- A Member selects an available digital book and requests new e-lending.
- The system checks e-lending eligibility.
- If the Member is eligible, e-lending is granted.
- The system creates a new e-lending record.
- The system assigns an expiry date based on the configured default e-lending duration.
- The Member can access the digital book until the expiry date.
- Every new e-lending record starts with a renewal count of 0 of 2.

### 4.5 Viewing Active E-lendings

- Members can view all their active e-lendings.
- Members can view the expiry date of each active e-lending.
- Members can identify which active e-lendings are eligible for renewal.
- Members can see when an active e-lending is unavailable for renewal because the Librarian has marked the book Unavailable for New E-lending.

### 4.6 E-lending Renewal Rules

- A Member can renew an active e-lending only by explicitly selecting the Renew option.
- The renewal option becomes available exactly 2 days before the e-lending expiry date.
- The system allows a maximum of **2 successful renewals per e-lending record**.
- The renewal count is maintained separately for each e-lending record, not permanently against the Member and title combination.
- If the Member has not used both renewals for the current e-lending record, the Member can request renewal, provided the active e-lending is not Unavailable for Renewal.
- If the current e-lending record has already used 2 renewals, further renewal is not allowed for that record.
- Each successful renewal extends the e-lending period by 7 days from the date the Member initiates the renewal.
- After successful renewal, the system updates the e-lending record and notifies the Member.
- Renewal is never automatic; the Member must initiate it.
- **When the Librarian marks a book as Unavailable for New E-lending, any active e-lending for that book becomes Unavailable for Renewal.** The current Member can continue accessing the book until the current expiry date, but cannot renew it.
- When an e-lending ends or expires, its renewal history remains associated with that completed record.
- If the same Member requests new e-lending for the same title later, a new e-lending record is created and its renewal count starts at 0 of 2.
- The previous e-lending record's renewal count does not carry forward to the new record.

**Example: How the Renewal Limit Works**

Suppose Title **SS** has a maximum renewal limit of **2 renewals per e-lending record**.

| Action by Member | Renewal Count | System Decision | Result |
|---|---:|---|---|
| Initial E-lending (SS01) | 0 of 2 | Allowed | Digital book access granted for the configured duration. |
| 1st Renewal | 1 of 2 | **Allowed (0 < 2)** | Expiry date extended; renewal count becomes 1. |
| 2nd Renewal | 2 of 2 | **Allowed (1 < 2)** | Expiry date extended; renewal count becomes 2. |
| 3rd Renewal Attempt | 2 of 2 | **Blocked (2 = 2)** | Renewal limit reached for this e-lending record. |

**Important:** When this active e-lending ends or expires, its renewal history remains with that record. If the Member requests new e-lending for Title SS later, a new e-lending record is created and its renewal count starts fresh at **0 of 2**.

### 4.7 Manual Early Termination

- A Member can manually end active e-lending before the expiry date.
- The Member must explicitly choose the End E-lending option.
- The system asks the Member for confirmation before ending e-lending.
- Once the Member confirms, e-lending ends immediately.
- The system revokes the Member's access to the digital book.
- The e-lending record is updated to reflect that e-lending has ended.
- The digital copy becomes available for another Member, subject to the one copy – one user rule.
- If the book has been marked Unavailable for New E-lending, it is removed from the catalogue after the active e-lending ends.
- If the Member wants to access the same book again, a new e-lending request is required, provided the book is still available for new e-lending.
- The Member must satisfy the e-lending eligibility conditions again.
- A new e-lending record starts with a fresh renewal count of 0 of 2.

### 4.8 Automatic E-lending Expiry and Access Revocation

- Every e-lending record has an expiry date.
- If the Member does not renew the active e-lending, it expires when the expiry date is reached.
- The system automatically ends the Member's access to the digital book.
- The system updates the e-lending record to reflect its expired status.
- The digital copy becomes available for another Member, subject to the one copy – one user rule, if the book is still available for new e-lending.
- The renewal history remains associated with the completed e-lending record.
- If the Member requests new e-lending for the same title later, a new e-lending record is created with a renewal count of 0 of 2.
- If the book was marked Unavailable for New E-lending, the system removes it from the catalogue after the active e-lending expires instead of making it available for another Member.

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

1. **Before E-lending Expiry:** The system sends a notification to the Member before the e-lending expiry date. The Librarian sets how many days before expiry the reminder is sent.
2. **Successful Renewal:** The system sends a notification to the Member after a renewal is successfully completed.
3. **E-lending Expiry:** The system sends a notification to the Member when the e-lending period expires and access is revoked.

These notifications keep Members informed about their e-lending status and important expiry-related updates.

### 4.11 Catalogue Removal and Unlisting Rules

The Librarian can remove or unlist a digital book depending on whether it has an active e-lending.

**If the book has no active e-lending:**
- The Librarian can remove the book from the catalogue immediately.

**If the book has an active e-lending:**
- The Librarian marks the book as **Unavailable for New E-lending**.
- The book is no longer available for new Members to e-lend.
- The active e-lending becomes **Unavailable for Renewal**.
- The current Member can continue reading until the current expiry date.
- The current Member cannot renew the active e-lending.
- When the active e-lending ends or expires, the system revokes access and removes the book from the catalogue.

This allows the current Member to complete their active e-lending period while preventing new e-lendings and renewal of the active e-lending for a book being phased out.

### 4.12 E-lending Policy Configuration Rules

**Default E-lending Duration**
- The Librarian sets the default number of days for which a digital book can be e-lent.
- The Librarian can update this duration at any time.
- A new duration applies only to new e-lending records.
- Active e-lendings retain their original expiry dates.

**Maximum Active E-lending Limit**
- The Librarian sets the global maximum number of books a Member can actively e-lend at the same time.
- The default limit is 3.
- If the Librarian lowers the limit, active e-lendings are not ended automatically.
- Members who are at or above the new limit cannot request new e-lending until their active count drops below the configured limit.

**Expiry Reminder Timing**
- The Librarian sets how many days before expiry the system sends the expiry reminder notification.
- The system uses this setting when sending reminders to Members.

## 4.13 Book Addition and Update Management

### 4.13.1 Add a New Digital Book

The Librarian can add a new digital book to the catalogue.

**Flow:**

1. The Librarian opens Catalogue Management.
2. The Librarian selects Add New Book.
3. The system displays the book creation form.
4. The Librarian enters the book information and uploads the digital content.
5. The Librarian submits the information.
6. The system validates the submitted information and uploaded content.
7. If validation fails, the system displays the errors and allows the Librarian to correct them.
8. If validation succeeds, the system creates a new Book record.
9. The digital book is added to the catalogue.
10. The book becomes Available for New E-lending.
11. The system confirms successful addition.

**Flowchart:**

```mermaid
flowchart TD
    A[Librarian opens Catalogue Management] --> B[Selects Add New Book]
    B --> C[System displays book creation form]
    C --> D[Librarian enters book information and uploads digital content]
    D --> E[Librarian submits the information]
    E --> F{Is the submitted information valid?}
    F -->|No| G[Display validation errors]
    G --> D
    F -->|Yes| H[Create Book record]
    H --> I[Add digital book to catalogue]
    I --> J[Set status to Available for New E-lending]
    J --> K[Confirm successful addition]
```

### 4.13.2 Update an Existing Digital Book

When updating an existing digital book, the Librarian can perform different types of updates. The system must handle each update according to its impact on Members who currently have Active E-lendings.

The following update scenarios are covered:

#### A. Metadata Updates

Examples:
- Correcting book information.
- Updating the description.
- Changing the cover image.
- Updating category information.

**Expected behaviour:**

- The Librarian selects an existing book and chooses Update Book.
- The system displays the current book information.
- The Librarian makes the required changes and submits them.
- The system validates and saves the updated information.
- The updated information is reflected in the catalogue immediately.
- Members with Active E-lendings can continue accessing the book without interruption.

Metadata updates do not end, modify, or interrupt Active E-lendings.

#### B. Increase in Digital Copy / Licence Availability

When additional digital licences are acquired, the Librarian can increase the number of digital copies available for e-lending, provided multiple licensed copies are supported by the catalogue's copy-management model.

**Expected behaviour:**

- The Librarian selects the existing book.
- The Librarian initiates an increase in digital copy availability.
- The system validates the additional licensed copy information.
- The additional digital copies are registered.
- Each digital copy follows the one copy – one user rule.
- The additional copies become available for new e-lending.
- Existing Active E-lendings continue without interruption.

**Important:** Increasing digital copy availability does not mean that multiple Members can access the same digital copy simultaneously. Each separately licensed digital copy can be actively e-lent to only one Member at a time.

Reservation and waitlist notifications are not included in this workflow because Reservation is currently future scope.

#### C. Digital File Replacement

The Librarian may replace the current digital file when:
- The publisher releases a corrected or updated edition.
- The existing file contains errors.
- The existing file is corrupted and needs replacement.

The system must handle file replacement differently depending on whether Active E-lendings exist.

**Scenario 1: No Active E-lending Exists**

- The Librarian selects the existing book.
- The Librarian chooses Replace Digital File.
- The Librarian uploads the replacement file.
- The system validates the uploaded file.
- If validation fails, the system displays an error and retains the current file.
- If validation succeeds, the system replaces the current digital file.
- Future Members receive the replacement file when new e-lending is granted.

**Scenario 2: One or More Active E-lendings Exist**

- The Librarian selects the existing book.
- The Librarian chooses Replace Digital File.
- The Librarian uploads the replacement file.
- The system validates the uploaded file.
- If validation fails, the system displays an error and retains the current file.
- If validation succeeds, the system saves the replacement as a new file version.
- The previous file version is retained for Members who already have Active E-lendings associated with it.
- Members with Active E-lendings continue accessing their existing file version until their respective e-lending ends or expires.
- New Members who receive e-lending after the replacement receive the updated file version.

The previous file version can be removed when no Active E-lending depends on it.

**Important:** Replacing a digital file must not unintentionally interrupt Members who are currently accessing the previous version.

#### D. Retiring or Removing a Digital Book

The Librarian may decide to phase out a digital book and remove it from the catalogue.

The system must check whether the book has any Active E-lendings before removing it.

**Scenario 1: No Active E-lending Exists**

- The Librarian selects the book and initiates removal.
- The system confirms that no Active E-lending exists.
- The book is removed from the catalogue.
- The system retains the historical information required by completed E-lending Records.

**Scenario 2: One or More Active E-lendings Exist**

- The Librarian selects the book and initiates removal.
- The system identifies the Active E-lendings associated with the book.
- Instead of removing the book immediately, the system marks it Unavailable for New E-lending.
- No new Member can e-lend the book.
- The existing Active E-lendings become Unavailable for Renewal.
- Members can continue accessing their respective books until their current expiry dates.
- When each Active E-lending ends or expires, the system revokes the respective Member's access.
- Once all Active E-lendings have ended or expired, the book is removed from the catalogue.
- Historical E-lending Records are retained.

**Important:** Removing a book from the catalogue does not mean deleting its historical E-lending Records. Historical records must remain available for reference.

### 4.13.3 Complete Update Existing Book Flow

```mermaid
flowchart TD
    A[Librarian opens Catalogue Management] --> B[Selects an existing book]
    B --> C[Chooses Update Book]
    C --> D[System displays current book information]
    D --> E[Librarian selects the type of update]

    E --> F[Metadata Update]
    E --> G[Increase Digital Copy Availability]
    E --> H[Replace Digital File]
    E --> I[Retire or Remove Book]

    F --> J[Validate metadata changes]
    J --> K[Save updated book information]
    K --> L[Reflect changes in catalogue]

    G --> M[Validate additional licensed copies]
    M --> N[Register additional digital copies]
    N --> O[Make additional copies available for new e-lending]

    H --> P[Upload replacement file]
    P --> Q{Is the replacement file valid?}
    Q -->|No| R[Display validation error and retain current file]
    R --> P
    Q -->|Yes| S{Are there Active E-lendings?}
    S -->|No| T[Replace current digital file]
    S -->|Yes| U[Save replacement as new file version]
    U --> V[Retain previous version for Active E-lendings]
    T --> W[Use replacement file for future e-lendings]
    V --> W

    I --> X{Are there Active E-lendings?}
    X -->|No| Y[Remove book from catalogue]
    X -->|Yes| Z[Mark Unavailable for New E-lending]
    Z --> AA[Prevent new e-lending and renewal]
    AA --> AB[Allow current Members access until their expiry dates]
    AB --> AC[Wait until all Active E-lendings end or expire]
    AC --> AD[Revoke remaining access]
    AD --> AE[Remove book from catalogue]

    L --> AF[Confirm successful update]
    O --> AF
    W --> AF
    Y --> AF
    AE --> AF
```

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
    C --> D{Book available for new e-lending?}
    D -->|No| E[Display unavailable status]
    D -->|Yes| F[Check Member e-lending eligibility]
    F --> G{Maximum active limit reached?}
    G -->|Yes| H[Display limit reached message]
    G -->|No| I[Grant new e-lending]
    I --> J[Create new e-lending record]
    J --> K[Set renewal count to 0 of 2]
    K --> L[Assign expiry date]
    L --> M[Member accesses digital book]
```

### 5.4 E-lending Renewal Flow

```mermaid
flowchart TD
    A[Member views active e-lendings] --> B[Selects an active e-lending]
    B --> C{Has the Librarian marked this book as unavailable for renewal of active e-lending?}
    C -->|Yes| D[Renewal not allowed]
    C -->|No| E{Exactly 2 days before expiry?}
    E -->|No| F[Renewal option unavailable]
    E -->|Yes| G[Member chooses Renew]
    G --> H{Has this e-lending record used 2 renewals?}
    H -->|Yes| I[Renewal not allowed]
    H -->|No| J[Approve renewal]
    J --> K[Increase renewal count by 1]
    K --> L[Set expiry to 7 days from renewal date]
    L --> M[Update e-lending record]
    M --> N[Notify Member]
```

### 5.5 Manual Early Termination Flow

```mermaid
flowchart TD
    A[Member views active e-lendings] --> B[Selects an active e-lending]
    B --> C[Chooses End E-lending]
    C --> D[System asks for confirmation]
    D --> E{Member confirms?}
    E -->|No| F[Keep e-lending active]
    E -->|Yes| G[End e-lending]
    G --> H[Revoke Member access for the selected active e-lending]
    H --> I[Update e-lending record]
    I --> J{Book marked Unavailable for New E-lending?}
    J -->|Yes| K[Remove book from catalogue]
    J -->|No| L[Make digital copy available]
```

### 5.6 Automatic E-lending Expiry Flow

```mermaid
flowchart TD
    A[Active e-lending] --> B[Expiry date is reached]
    B --> C[System ends e-lending]
    C --> D[Revoke Member access for that e-lending]
    D --> E[Update e-lending record]
    E --> F[Notify Member about expiry]
    F --> G{Book marked Unavailable for New E-lending?}
    G -->|Yes| H[Remove book from catalogue]
    G -->|No| I[Make digital copy available]
```

### 5.7 Digital Book Catalogue Management Flow

```mermaid
flowchart TD
    A[Librarian opens catalogue management] --> B{Select operation}
    B -->|Add| C[Enter book details and digital copy identifier]
    C --> D[Add book to catalogue]
    B -->|Update| E[Select existing book]
    E --> F[Update book information]
    B -->|Remove or Unlist| G[Select book]
    G --> H{Has active e-lending?}
    H -->|No| I[Remove book immediately]
    H -->|Yes| J[Mark Unavailable for New E-lending]
    J --> K[Allow current Member access until current expiry]
    K --> L[Prevent new e-lending and renewal of active e-lending]
    L --> M[After active e-lending ends or expires, revoke access]
    M --> N[Remove book from catalogue]
```

### 5.8 E-lending Policy Configuration Flow

```mermaid
flowchart TD
    A[Librarian opens policy settings] --> B{Select setting}
    B -->|E-lending Duration| C[Set default e-lending duration]
    C --> D[Apply to new e-lending records only]
    B -->|Maximum Active Limit| E[Set maximum active e-lending limit]
    E --> F[Apply limit to future eligibility checks]
    B -->|Expiry Reminder Timing| G[Set reminder timing]
    G --> H[Use timing for expiry reminders]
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
3. Member checks whether the book is available for new e-lending.
4. Member selects a book and requests new e-lending.
5. The system checks whether the book is available for new e-lending and whether the Member is within the maximum active e-lending limit.
6. If eligible, e-lending is granted and a new e-lending record is created with a renewal count of 0 of 2.
7. Member accesses the digital book online.
8. Member views active e-lendings and expiry dates.
9. Exactly 2 days before expiry, the renewal option becomes available, provided the active e-lending is not Unavailable for Renewal.
10. Member chooses Renew if they want to extend the e-lending period.
11. The system checks the renewal count for that specific e-lending record.
12. If fewer than 2 renewals have been used and the active e-lending is available for renewal, the system approves the renewal, increases the count by one, and extends e-lending by 7 days from the renewal date.
13. If 2 renewals have already been used, or the active e-lending is Unavailable for Renewal, renewal is not allowed.
14. Member can manually end active e-lending before expiry by confirming the action.
15. If the Member does not renew or end e-lending early, access expires and is revoked automatically.
16. Member receives notifications before expiry, after successful renewal, and when e-lending expires.
17. If the Member requests new e-lending for the same title later, a new e-lending record starts with a renewal count of 0 of 2, provided the title is available for new e-lending.

### 6.3 Librarian Flow

1. Librarian logs in.
2. Librarian manages the digital book catalogue.
3. Librarian adds new digital books with their basic details and digital copy identifiers.
4. Librarian updates existing book information when required.
5. If a book has no active e-lending, the Librarian can remove it immediately.
6. If a book has an active e-lending, the Librarian marks it as Unavailable for New E-lending.
7. The current Member can continue reading until the current expiry date, but the active e-lending cannot be renewed.
8. After the active e-lending ends or expires, the system revokes access and removes the book from the catalogue.
9. Librarian sets the default e-lending duration.
10. Librarian sets the maximum active e-lending limit.
11. Librarian sets the expiry reminder timing.
12. Librarian views registered Members and their e-lending status.
13. Librarian views active e-lendings and past e-lending records.
14. Librarian views the basic library overview.

## 7. How the Two Personas Interact

| Library User | Librarian |
|---|---|
| Searches for digital books | Adds and updates digital books |
| Checks book availability | Removes or unlists digital books |
| Requests new e-lending | Sets e-lending duration |
| Views active e-lendings | Sets maximum active e-lending limit |
| Initiates renewal | Sets expiry reminder timing |
| Ends active e-lending early | Views registered Members |
| Receives e-lending notifications | Views active e-lendings and e-lending history |
| Accesses digital books online | Views the basic library overview |

The system connects the two personas by processing Member requests and allowing the Librarian to manage catalogue information, e-lending policies, and operational activities.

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

### 9.1 Member Account Suspension / Reactivation

- Can the Librarian suspend or reactivate a Member account?
- If a Member account is suspended, can they still finish reading their active e-lent books until expiry, or is access revoked immediately?
- Can a suspended Member renew an active e-lending?

### 9.2 Digital Book Availability

- What happens if a digital book becomes unavailable due to a catalogue or licensing issue that is not part of the Librarian's planned removal process?
- Should any additional notification be sent to a Member if an active e-lent book becomes unavailable for reasons other than planned removal?

### 9.3 Reports and Library Overview

- Are any additional reports required beyond the basic counts and e-lending lists?
- Should the Librarian be able to filter or export e-lending history?

## 10. Low-Complexity Scenarios

### 10.1 Manual Early Termination

| Scenario | Expected Behaviour |
|---|---|
| Member ends active e-lending early | Access is revoked immediately. If the book is still available for new e-lending, the digital copy becomes available again. |
| Member accidentally selects End E-lending | The system asks for confirmation before ending e-lending. If the Member cancels, e-lending remains active. |
| Member wants to access the same book again | A new e-lending request can be made if the book is available for new e-lending and the Member is eligible. |
| Member ends active e-lending after renewal | The active e-lending ends. Its previous renewal history is retained. |
| Member ends one active e-lending while at the maximum active limit | The active e-lending count decreases by one, allowing the Member to request new e-lending for another available book, subject to eligibility. |
| Member ends active e-lending for a book marked Unavailable for New E-lending | Access is revoked and the book is removed from the catalogue. |

### 10.2 Renewal Count Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Member has not used any renewal for the current e-lending record | Renewal count is 0 of 2. |
| Member successfully renews once | Renewal count becomes 1 of 2. |
| Member successfully renews twice | Renewal count becomes 2 of 2. No further renewal is allowed for that record. |
| Member ends or allows the active e-lending to expire after using both renewals | The completed record retains its renewal history. |
| Member requests new e-lending for the same title later | A new e-lending record is created with a renewal count of 0 of 2, if the book is available for new e-lending. |
| Librarian marks a book Unavailable for New E-lending while a Member has an active e-lending | The active e-lending becomes Unavailable for Renewal. The Member can continue accessing it until the current expiry date. |

### 10.3 Catalogue Removal Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Librarian removes a book with no active e-lending | The book is removed from the catalogue immediately. |
| Librarian tries to remove a book with an active e-lending | The book is marked Unavailable for New E-lending instead of being removed immediately. |
| Member searches for a book marked Unavailable for New E-lending | The book is not available for new e-lending. |
| Current Member reads a book marked Unavailable for New E-lending | The Member can continue reading until the current expiry date. |
| Current Member tries to renew an active e-lending for a book marked Unavailable for New E-lending | Renewal is not allowed because the active e-lending is Unavailable for Renewal. |
| Active e-lending expires | Access is revoked for that e-lending and the book is removed from the catalogue. |
| Current Member ends active e-lending early | Access is revoked and the book is removed from the catalogue. |

These scenarios can be handled using the existing Catalogue Management, E-lending Renewal, and Access Termination flows.

### 10.4 Book Addition and Update Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Librarian adds a new digital book with valid information and content | A new Book record is created and the book is added to the catalogue as Available for New E-lending. |
| Librarian submits invalid book information | The system displays validation errors and allows the Librarian to correct the information. |
| Librarian updates book metadata while Members have Active E-lendings | Metadata is updated immediately without interrupting existing access. |
| Librarian increases digital copy / licence availability | Additional licensed digital copies are registered and made available for new e-lending, with each copy following the one copy – one user rule. |
| Librarian replaces the digital file when no Active E-lending exists | The current digital file is replaced with the new validated file. |
| Librarian replaces the digital file while Members have Active E-lendings | The replacement is saved as a new version. Existing Members continue accessing the previous version until their respective e-lendings end or expire. Future e-lendings use the replacement version. |
| Librarian uploads an invalid replacement file | The system displays a validation error and retains the current file. |
| All Active E-lendings associated with an older file version have ended or expired | The older file version is no longer required for those e-lending records and can be removed. |
| Librarian removes a book with no Active E-lending | The book is removed from the catalogue while historical E-lending Records are retained. |
| Librarian removes a book with one or more Active E-lendings | The book is marked Unavailable for New E-lending. Existing Members can continue accessing it until their respective expiry dates, but cannot renew. |
| All Active E-lendings for a book marked Unavailable for New E-lending have ended or expired | The system revokes any remaining access and removes the book from the catalogue while retaining historical E-lending Records. |

These scenarios are handled through Book Addition, Book Update, Digital File Replacement, and Catalogue Removal workflows.

## 11. Recommended Event Modelling Boundaries

The following areas can be considered as potential modelling boundaries.

| Area | Main Responsibility |
|---|---|
| Member Management | Registration, login, Member profile management, and registered Member information |
| Digital Book Catalogue | Adding, updating, searching, unlisting, and removing digital books |
| E-lending Management | Eligibility checks, granting new e-lending, and managing active e-lending records |
| E-lending Policy Management | Setting default e-lending duration and maximum active e-lending limit |
| E-lending Renewal Management | Member-initiated renewal, renewal eligibility checks, renewal count per e-lending record, and expiry date updates |
| Access Termination Management | Manual early termination, automatic expiry, and revoking access |
| Notification Management | Sending expiry reminders, successful renewal notifications, and e-lending expiry notifications |
| Library Overview and History | Viewing active e-lendings, past e-lending records, registered Members, and basic operational counts |

These are suggested boundaries for Event Modelling. They are not necessarily separate technical services.

## 12. MVP Scope Summary

The initial version should focus on essential functionality.

| Persona | MVP Features |
|---|---|
| Guest | Search books, view book details, check availability, register |
| Member | Login, search books, request new e-lending, view active e-lendings, view expiry dates, initiate renewal, manually end active e-lending, access digital books online, receive e-lending notifications |
| Librarian | Add and update digital books, remove or unlist books, set e-lending duration, set maximum active e-lending limit, set expiry reminder timing, view registered Members, view active e-lendings, view e-lending history, view basic library overview |

Other features such as saving books, reservations, advanced reports, and additional account-management capabilities can be considered for future scope.

Fine calculation, fine payments, replacement charges, physical visits, and offline reading are not included in the current digital-library MVP.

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
9. Prevent renewal when an active e-lending is unavailable for renewal because its book has been marked Unavailable for New E-lending.
10. Model manual early termination as a Member-initiated action.
11. Model automatic e-lending expiry and access revocation separately from manual termination.
12. Model immediate removal separately from marking a book Unavailable for New E-lending.
13. Model the removal of an unlisted book after its active e-lending ends or expires.
14. Model Librarian policy changes separately from the e-lending records affected by those policies.
15. Apply changes to the default e-lending duration only to new e-lending records.
16. Apply the current maximum active e-lending limit during Member eligibility checks.
17. Identify notifications triggered by important events.
18. Keep confirmed business rules separate from unresolved decisions.
19. Do not model future-scope features as part of the MVP unless their inclusion is confirmed.

## 14. Current Understanding and Next Step

The Digital Library Management System has two main personas:

- **Library User:** Can be a Guest or a Member.
- **Librarian:** Manages the digital book catalogue, sets e-lending policies, views Member and e-lending information, and monitors basic library operations.

The main business process is:

**Search Digital Book → Check Availability → Check E-lending Eligibility → Grant New E-lending → Access Digital Book → Member Initiates Renewal (if eligible) → Extend E-lending by 7 Days OR Manually End Active E-lending OR Access Expires → Revoke Access.**

### Terminology Reference

| Term | Meaning |
|---|---|
| **New E-lending** | A Member's request to start e-lending a digital book that they are not currently e-lending. |
| **E-lending** | The overall process and access arrangement through which a Member can use a digital book for a defined period. |
| **Active E-lending** | An e-lending that has been granted and is currently in progress. |
| **E-lending Record** | The stored information about an individual e-lending transaction, including its Member, book, dates, status, and renewal count. |
| **Unavailable for New E-lending** | A book catalogue condition that prevents new Members from e-lending the book. |
| **Unavailable for Renewal** | A condition in which an active e-lending cannot be renewed because the Librarian has marked its book Unavailable for New E-lending. |

### Confirmed Renewal Rules

- Renewal is initiated by the Member.
- Renewal becomes available exactly 2 days before expiry.
- A maximum of 2 successful renewals is allowed per e-lending record.
- The renewal count belongs to the individual e-lending record, not permanently to the Member and title combination.
- The system checks the renewal count for the current e-lending record.
- If fewer than 2 renewals have been used, renewal can be approved, provided the active e-lending is not Unavailable for Renewal.
- When the Librarian marks a book Unavailable for New E-lending, its active e-lending becomes Unavailable for Renewal.
- Each successful renewal extends the e-lending period by 7 days from the renewal date.
- The system updates the e-lending record and notifies the Member.
- A new e-lending record starts with a renewal count of 0 of 2, even if the Member requests new e-lending for the same title again later.
- The previous e-lending record retains its renewal history.

### Confirmed Catalogue Removal Rules

- The Librarian can remove a book immediately if it has no active e-lending.
- If the book has an active e-lending, the Librarian marks it Unavailable for New E-lending.
- No new Member can e-lend the book.
- The active e-lending becomes Unavailable for Renewal.
- The current Member can continue reading until the current expiry date.
- The current Member cannot renew the active e-lending.
- When the active e-lending ends or expires, access is revoked and the book is removed from the catalogue.

### Confirmed E-lending Policy Rules

- The Librarian sets the default e-lending duration.
- A change to the default duration applies only to new e-lending records.
- Active e-lendings retain their original expiry dates.
- The Librarian sets the maximum active e-lending limit.
- The default maximum active e-lending limit is 3.
- The Librarian sets the expiry reminder timing.

### Confirmed Notification Rules

- Members receive a notification before e-lending expiry.
- Members receive a notification after successful renewal.
- Members receive a notification when e-lending expires and access is revoked.
- The Librarian sets the number of days before expiry for the reminder notification.

### Confirmed Digital Access Rules

- One copy – one user.
- Offline reading is not supported.
- Access expires automatically when the expiry date is reached.
- The system revokes access after expiry.
- Fine Management is not part of the current requirements.

The next step is to resolve the remaining hotspots and then finalise the Event Model based on the agreed requirements.