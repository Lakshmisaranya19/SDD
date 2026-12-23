# Member Registration and Login Flow

```mermaid
flowchart TD
    Start([Start: User Opens Application]) --> CheckMember{Existing member?}

    subgraph Registration [New Member Registration]
        direction TB
        RegForm[Enter registration details] --> RegValid{Details valid?}
        RegValid -->|No: Show error| RegForm
        RegValid -->|Yes| AcctCreated[Account created]
    end

    subgraph Login [Member Authentication]
        direction TB
        LoginForm[Enter login credentials] --> ForgotCheck{Forgot password?}
        ForgotCheck -->|No| CredValid{Credentials valid?}
        CredValid -->|No: Show error| LoginForm
        CredValid -->|Yes| LoggedIn[Member logged in]
    end

    subgraph PasswordReset [Password Recovery]
        direction TB
        ReqReset[Enter registered email] --> EmailValid{Email registered?}
        EmailValid -->|No: Show error| ReqReset
        EmailValid -->|Yes| SendLink[Send reset link to registered email]
        SendLink --> UpdatePwd[Open reset link & update password]
    end

    CheckMember -->|No| RegForm
    CheckMember -->|Yes| LoginForm
    AcctCreated --> LoginForm

    ForgotCheck -->|Yes| ReqReset
    UpdatePwd --> LoginForm

    LoggedIn --> EndAuth([End Auth Flow: Transition to Member Features])

```

## Explanation of Flow

1. **Initial Entry:** The User opens the application and indicates whether they are an existing Member.
2. **New Member Registration (If Not an Existing Member):**
   - The User is treated as a Guest and submits registration details (`userName`, `email`, `password`).
   - If the submitted details fail validation (e.g., duplicate email or invalid input), the system displays an error and prompts the User to re-enter valid details.
   - Once validation succeeds, a new `Member` account is created, and the User proceeds to the login screen.
3. **Member Authentication (If an Existing Member or Newly Registered):**
   - The User arrives at the login screen and either enters their login credentials or selects **Forgot Password**.
4. **Password Recovery (If Forgot Password is Selected):**
   - The User enters their registered email address.
   - If the email is not found in the system, an error is displayed and the User can re-enter a valid email.
   - If the email is registered, the system sends a password reset link to that email.
   - The User opens the reset link, updates their password, and returns to the login screen to sign in with the new password.
5. **Login Verification & Completion:**
   - When logging in with credentials (`email` and `password`), the system validates them against the registered `Member` record.
   - If the credentials are invalid, the system displays a login error and allows the User to re-enter their credentials.
   - Once the credentials are verified, the Member is logged in and transitions out of the authentication flow to access Member features.

## Entities, Events, Triggers and State Changes

### 1. Entities

| Entity | Identity | Description |
| --- | --- | --- |
| Member | `memberId` | Represents a registered user of the digital library, including credentials for login and password recovery. |

#### Member Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | String / UUID | Yes (PK) | Unique identifier generated when the Member account is created. |
| `email` | String | Yes | Unique login credential used for authentication and receiving password reset links. |
| `password` | String | Yes | Password used for login verification and updated during password recovery. |
| `userName` | String | Yes | Basic profile name collected during account creation. |
| `registeredAt` | DateTime | Yes | Records when the Member registered. |
| `updatedAt` | DateTime | No | Records when the Member's account details (such as `password`) were last updated. |

*(Note: To avoid over-engineering, password reset link verification is handled as a transient token flow rather than introducing a separate `PasswordResetToken` entity.)*

### 2. Events

| Event | Description |
| --- | --- |
| `MemberRegistered` | A new Member account has been successfully created. |
| `PasswordResetLinkSent` | A password reset link has been sent to the Member's registered email. |
| `MemberPasswordUpdated` | The Member has successfully updated their password via the reset link. |
| `MemberLoggedIn` | A registered Member has successfully logged in. |

### 3. Triggers

| Trigger | Initiated By | Event |
| --- | --- | --- |
| Register Account | Guest | `MemberRegistered`, when registration details are valid. |
| Request Password Reset | Member | `PasswordResetLinkSent`, when the submitted email matches a registered Member. |
| Submit New Password | Member | `MemberPasswordUpdated`, when the reset link is valid and the new password is saved. |
| Log In | Member | `MemberLoggedIn`, when the submitted credentials are valid. |

### 4. State Changes

| Entity | Before State | Event | After State |
| --- | --- | --- | --- |
| Member | Account does not exist | `MemberRegistered` | Active (New Member account created) |
| Member | Active (existing password) | `MemberPasswordUpdated` | Active (`password` and `updatedAt` updated) |

### 5. Outcome & Notes

- A user who is not yet a registered Member is treated as a Guest until registration succeeds.
- `PasswordResetLinkSent` triggers an external email delivery action and does not alter the `Member` entity's stored state.
- If an unregistered email is entered during password recovery, or invalid credentials are entered during login, the system displays an error and allows retry without emitting a domain event.
- After `MemberLoggedIn`, the Member transitions out of the authentication flow to access Member features. `MemberLoggedIn` is not listed as a database state change because the flow does not specify whether login updates the `Member` record or creates a separate persistent session.
