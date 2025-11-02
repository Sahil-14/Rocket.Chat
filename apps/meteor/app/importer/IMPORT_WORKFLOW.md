# Import Workflow Diagrams

## Base Importer Framework Workflow

```mermaid
graph TD
    A[Import Request] --> B[File Upload]
    B --> C[File Validation]
    C --> D[Progress: UPLOADING]
    
    D --> E[File Processing]
    E --> F[Progress: PREPARING_STARTED]
    
    F --> G{File Type}
    G -->|Users| H[Progress: PREPARING_USERS]
    G -->|Channels| I[Progress: PREPARING_CHANNELS]
    G -->|Messages| J[Progress: PREPARING_MESSAGES]
    G -->|Contacts| K[Progress: PREPARING_CONTACTS]
    
    H --> L[User Data Conversion]
    I --> M[Channel Data Conversion]
    J --> N[Message Data Conversion]
    K --> O[Contact Data Conversion]
    
    L --> P[Progress: IMPORTING_STARTED]
    M --> P
    N --> P
    O --> P
    
    P --> Q[Progress: IMPORTING_USERS]
    Q --> R[Progress: IMPORTING_CHANNELS]
    R --> S[Progress: IMPORTING_MESSAGES]
    S --> T[Progress: IMPORTING_CONTACTS]
    T --> U[Progress: IMPORTING_FILES]
    U --> V[Progress: FINISHING]
    
    V --> W{Success?}
    W -->|Yes| X[Progress: DONE]
    W -->|No| Y[Progress: ERROR]
    W -->|Cancelled| Z[Progress: CANCELLED]
    
    X --> AA[Settings Restored]
    Y --> BB[Error Logging]
    Z --> CC[Cleanup]
    
    style A fill:#e1f5fe
    style X fill:#c8e6c9
    style Y fill:#ffcdd2
    style Z fill:#fff3e0
```

## CSV Importer Specific Workflow

```mermaid
graph TD
    A[ZIP File Upload] --> B[Extract ZIP Contents]
    B --> C[Validate File Structure]
    
    C --> D{File Found}
    D -->|users.csv| E[Parse Users CSV]
    D -->|channels.csv| F[Parse Channels CSV]
    D -->|contacts.csv| G[Parse Contacts CSV]
    D -->|messages.csv| H[Parse Messages CSV]
    
    E --> I[Extract: username, email, name]
    F --> J[Extract: channel, creator, privacy, members]
    G --> K[Extract: name, email, phone, company, position]
    H --> L[Extract: username, timestamp, text]
    
    I --> M[Add Users to Converter]
    J --> N[Add Channels to Converter]
    K --> O[Add Contacts to Converter]
    L --> P[Add Messages to Converter]
    
    M --> Q[Update Progress: PREPARING_USERS]
    N --> R[Update Progress: PREPARING_CHANNELS]
    O --> S[Update Progress: PREPARING_CONTACTS]
    P --> T[Update Progress: PREPARING_MESSAGES]
    
    Q --> U[User Count Tracking]
    R --> V[Channel Count Tracking]
    S --> W[Contact Count Tracking]
    T --> X[Message Count Tracking]
    
    U --> Y[Progress: IMPORTING_STARTED]
    V --> Y
    W --> Y
    X --> Y
    
    Y --> Z[Database Import]
    Z --> AA[Progress: DONE]
    
    style A fill:#e1f5fe
    style AA fill:#c8e6c9
```

## Data Flow Architecture

```mermaid
graph LR
    A[External Data Source] --> B[File Upload]
    B --> C[Importer Framework]
    
    C --> D[File Parser]
    D --> E[Data Converter]
    E --> F[Validation Engine]
    F --> G[Database Import]
    
    H[Progress Tracker] --> I[WebSocket Updates]
    I --> J[Client UI]
    
    C --> H
    G --> K[Import Complete]
    
    style A fill:#e1f5fe
    style C fill:#fff3e0
    style G fill:#c8e6c9
    style K fill:#c8e6c9
```

## Error Handling Flow

```mermaid
graph TD
    A[Import Operation] --> B{Error Occurs?}
    B -->|No| C[Continue Processing]
    B -->|Yes| D[Log Error Details]
    
    D --> E{Error Type}
    E -->|File Error| F[Mark as ERROR]
    E -->|Data Error| G[Skip Invalid Data]
    E -->|System Error| H[Rollback Changes]
    
    F --> I[Notify User]
    G --> J[Continue with Valid Data]
    H --> K[Restore Settings]
    
    I --> L[Import Failed]
    J --> M[Partial Import Success]
    K --> N[Import Cancelled]
    
    style A fill:#e1f5fe
    style L fill:#ffcdd2
    style M fill:#fff3e0
    style N fill:#fff3e0
```

## Progress States Flow

```mermaid
graph LR
    A[NEW] --> B[UPLOADING]
    B --> C[DOWNLOADING_FILE]
    C --> D[FILE_LOADED]
    
    D --> E[PREPARING_STARTED]
    E --> F[PREPARING_USERS]
    F --> G[PREPARING_CHANNELS]
    G --> H[PREPARING_MESSAGES]
    H --> I[PREPARING_CONTACTS]
    
    I --> J[USER_SELECTION]
    J --> K[IMPORTING_STARTED]
    K --> L[IMPORTING_USERS]
    L --> M[IMPORTING_CHANNELS]
    M --> N[IMPORTING_MESSAGES]
    N --> O[IMPORTING_CONTACTS]
    O --> P[IMPORTING_FILES]
    P --> Q[FINISHING]
    
    Q --> R{DONE}
    Q --> S{ERROR}
    Q --> T{CANCELLED}
    
    style A fill:#e1f5fe
    style R fill:#c8e6c9
    style S fill:#ffcdd2
    style T fill:#fff3e0
```

---

*These diagrams illustrate the complete import workflow from file upload to completion, showing the various stages, error handling paths, and data flow through the system.* 