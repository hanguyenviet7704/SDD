# User Module — Flows

> Module: `user`  
> Version: v1.0

---

## 1. Profile Update Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant S3 as AWS S3
    participant DB as PostgreSQL

    User->>FE: Edit profile info
    FE->>FE: Client-side validation
    FE->>API: PUT /users/me
    API->>DB: Update user record
    API-->>FE: 200 Updated user
    FE-->>User: Toast "Profile updated"

    opt Upload Avatar
        User->>FE: Select image
        FE->>FE: Crop 1:1, resize
        FE->>API: POST /users/me/avatar (multipart)
        API->>API: Validate size ≤5MB, type JPG/PNG
        API->>S3: Upload to S3
        API->>DB: Update avatar_url
        API-->>FE: 200 { avatarUrl }
        FE-->>User: Display new avatar
    end
```

## 2. Email Change Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant Email as Email Service

    User->>FE: Enter new email
    FE->>API: POST /users/me/request-email-change
    API->>API: Check email unique
    API->>Email: Send OTP to NEW email
    API-->>FE: 200 "OTP sent to new email"
    
    User->>FE: Enter OTP
    FE->>API: POST /users/me/change-email
    API->>API: Verify OTP
    API->>DB: Update email
    API-->>FE: 200 Updated user
    FE-->>User: "Email updated successfully"
```

## 3. Account Deletion Flow

```mermaid
flowchart TD
    A[User opens Account Settings] --> B[Click 'Delete Account']
    B --> C[Show warning dialog]
    C --> D[User types 'DELETE' + password]
    D --> E{Correct password?}
    E -->|Wrong| F[Show error]
    E -->|Correct| G[Soft delete: status → deleted]
    G --> H[Revoke all tokens]
    H --> I[Auto logout]
    I --> J[Redirect Homepage]
    
    Note over G: Order history is retained
```

## 4. Address Management Flow

```mermaid
flowchart TD
    A[User opens Address Book] --> B{Has addresses?}
    B -->|No| C[Empty state: 'No addresses yet']
    B -->|Yes| D[Show list, default first]
    
    C --> E[Click 'Add Address']
    D --> E
    E --> F[Open modal form]
    F --> G{Already have 10 addresses?}
    G -->|Yes| H[Show max limit error]
    G -->|No| I[Submit form]
    I --> J[API create address]
    J --> K[Update list]
    
    D --> L[Click 'Set as Default']
    L --> M[API set default]
    M --> N[Update badge]
```
