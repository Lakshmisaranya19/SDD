```mermaid
flowchart TD
    Start([Start: Member Logged In]) --> B[Search for digital books]
    B --> C[View book details]
    C --> D{Book status is Available?}

    D -->|No - Unavailable for New E-loan| E[Display 'Book Unavailable / Phased Out']
    E --> F{Continue exploring catalogue?}

    D -->|Yes - Available| G{Is at least 1 copy available?}
    G -->|No - All Copies Checked Out| H[Display 'All Copies Checked Out']
    H --> F

    G -->|Yes - Available| I{Wants to use E-loan?}
    I -->|No| F

    I -->|Yes| J{Member already has this book active?}
    J -->|Yes| K[Display 'Already Actively E-loaned' message]
    K --> F

    J -->|No| L{Maximum active limit reached?}
    L -->|Yes| M[Display 'Limit Reached: End an active E-loan early to borrow this book']
    M --> M1{Wants to terminate an active E-loan?}
    M1 -->|No| F

    subgraph EarlyTermination [Manual Early Termination]
        direction TB
        T1[Select an active E-loan & choose End E-loan] --> T2{Member confirms?}
        T2 -->|No| T3[Keep E-loan active]
        T2 -->|Yes| T4[Revoke access, mark ELoan Terminated & update book availability]
    end

    M1 -->|Yes| T1
    T3 --> F
    T4 -->|Return to selected book| I

    F -->|Yes| B
    F -->|No| EndMember([End Flow: Return to Member Dashboard])

    L -->|No| N[Grant new E-loan]
    N --> O[Create new ELoan record]
    O --> P[Set renewal count to 0 of 2]
    P --> Q[Assign expiry date & decrement available copies]
    Q --> R([End E-loan Flow: Member Accesses Digital Book])
```