## Member Registration and Login Flow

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

## Entities, Events, Triggers and State Changes

### 1. Entities

| Entity | Description |
| --- | --- |
| Member | Represents a registered user of the digital library. |

### 2. Events

| Event | Description |
| --- | --- |
| MemberRegistered | A new Member account has been successfully created. |
| MemberLoggedIn | A registered Member has successfully logged in. |

### 3. Triggers

| Trigger | Initiated By | Event |
| --- | --- | --- |
| Register Account | Guest | MemberRegistered, when registration succeeds. |
| Log In | Member | MemberLoggedIn, when the submitted credentials are valid. |

A user who is not yet a registered Member is treated as a Guest until
registration succeeds.

### 4. State Changes

| Entity | Before | After | Event |
| --- | --- | --- | --- |
| Member | Account does not exist | New Member account created | MemberRegistered |

### 5. Login Outcome

- After MemberLoggedIn, the Member can access Member features.
- If the credentials are invalid, the system displays a login error
  and allows the user to enter the credentials again.
- Invalid credentials do not result in a MemberLoggedIn event.

The flow does not specify a persistent data change for login.