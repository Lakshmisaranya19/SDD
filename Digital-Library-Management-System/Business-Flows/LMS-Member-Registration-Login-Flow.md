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

### 1. Entities

| Entity | Description |
|---|---|
| Member | Represents a registered user of the digital library. |

### 2. Events

| Event | Description |
|---|---|
| Member Registered | A new Member account has been successfully created. |
| Member Logged In | A registered Member has successfully logged in. |

### 3. Triggers

| Trigger | Initiated By | Result |
|---|---|---|
| Register Account | Guest | Member account is created. |
| Login | Registered Member | Credentials are validated. If valid, the Member is logged in. |

### 4. State Changes

| Entity | Before | After | Trigger |
|---|---|---|---|
| Member | Account does not exist | Account created | Register Account |
| Member | Logged out | Logged in | Login with valid credentials |
