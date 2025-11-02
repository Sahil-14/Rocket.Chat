# Email System Workflow Diagrams

This document contains Mermaid diagrams that visualize the email system architecture and workflows for Rocket.Chat's mailer and mail-messages modules.

## 🏗️ Email System Architecture

### **Overall System Components**
```mermaid
graph TB
    subgraph "Email System Architecture"
        subgraph "Core Mailer Module"
            A[Email API] --> B[Template Management]
            A --> C[Variable Replacement]
            A --> D[CSS Processing]
            A --> E[Email Delivery]
        end
        
        subgraph "Mail Messages Module"
            F[Bulk Email Sending] --> G[User Filtering]
            F --> H[Personalization]
            F --> I[Unsubscribe Management]
        end
        
        subgraph "External Systems"
            J[Meteor Email] --> K[SMTP Server]
            L[User Database] --> M[User Queries]
            N[Settings] --> O[Configuration]
        end
        
        subgraph "Integration Points"
            P[Apps Engine] --> Q[Event Triggers]
            R[WebSocket] --> S[Real-time Updates]
            T[Logger] --> U[Monitoring]
        end
    end
    
    A --> F
    B --> F
    C --> F
    D --> F
    E --> K
    G --> M
    H --> L
    I --> L
    N --> A
    N --> F
    P --> A
    T --> A
    T --> F
```

## 🔄 Email Workflow

### **Standard Email Flow**
```mermaid
sequenceDiagram
    participant Client as Client
    participant Mailer as Mailer API
    participant Template as Template System
    participant CSS as CSS Processor
    participant Meteor as Meteor Email
    participant SMTP as SMTP Server
    
    Client->>Mailer: send(emailParams)
    Mailer->>Template: wrap(html, data)
    Template->>Template: replace variables
    Template->>CSS: inlinecss(html)
    CSS->>Template: styled HTML
    Template->>Mailer: wrapped email
    Mailer->>Meteor: Email.sendAsync()
    Meteor->>SMTP: Send email
    SMTP-->>Meteor: Delivery status
    Meteor-->>Mailer: Success/Error
    Mailer-->>Client: Completion
```

### **Template Processing Flow**
```mermaid
flowchart TD
    A[Email Content] --> B{Has Template?}
    B -->|Yes| C[Load Header]
    B -->|No| D[Send Raw Email]
    
    C --> E[Load Footer]
    E --> F[Load CSS Styles]
    F --> G[Replace Variables]
    G --> H[Apply CSS Inlining]
    H --> I[Wrap with Template]
    I --> J[Send Email]
    
    B -->|No| J
    D --> J
    
    G --> K{Has Variables?}
    K -->|Yes| L[Process System Variables]
    K -->|No| H
    
    L --> M[Process Custom Variables]
    M --> H
```

## 📧 Bulk Email Workflow

### **Bulk Email Processing**
```mermaid
flowchart TD
    A[Start Bulk Email] --> B[Validate Sender]
    B --> C{Valid Sender?}
    C -->|No| D[Throw Error]
    C -->|Yes| E[Check Template]
    
    E --> F{Has Unsubscribe Link?}
    F -->|No| G[Throw Error]
    F -->|Yes| H[Build User Query]
    
    H --> I[Apply Unsubscribe Filter]
    I --> J{Has Custom Query?}
    J -->|Yes| K[Parse Custom Query]
    J -->|No| L[Fetch Users]
    
    K --> L
    L --> M[Process Each User]
    
    M --> N{User Has Email?}
    N -->|No| O[Skip User]
    N -->|Yes| P[Personalize Content]
    
    P --> Q[Generate Unsubscribe Link]
    Q --> R[Replace Variables]
    R --> S[Send Email]
    
    O --> T{More Users?}
    S --> T
    T -->|Yes| M
    T -->|No| U[Complete]
```

### **User Filtering & Querying**
```mermaid
graph LR
    subgraph "Base Filter"
        A[Unsubscribed Filter] --> B['mailer.unsubscribed': { $exists: 0 }]
    end
    
    subgraph "Custom Filters"
        C[Active Users] --> D['active': true]
        E[Role Filter] --> F['roles': { $in: ['admin'] }]
        G[Date Filter] --> H['createdAt': { $gte: date }]
        I[Timezone Filter] --> J['timezone': { $in: ['UTC'] }]
    end
    
    subgraph "Query Combination"
        K[Base Query] --> L[Custom Query]
        L --> M[EJSON.parse]
        M --> N[Final Query]
    end
    
    B --> K
    D --> L
    F --> L
    H --> L
    J --> L
```

## 🔐 Security & Compliance

### **Unsubscribe Security Flow**
```mermaid
sequenceDiagram
    participant User as User
    participant Email as Email Client
    participant Server as Rocket.Chat
    participant DB as Database
    participant Logger as System Logger
    
    User->>Email: Click Unsubscribe
    Email->>Server: GET /mailer/unsubscribe/:id/:timestamp
    Server->>DB: Validate user and timestamp
    DB-->>Server: User found and timestamp valid
    
    Server->>DB: Update unsubscribe status
    DB-->>Server: Success
    Server->>Logger: Log unsubscribe activity
    Server-->>User: Unsubscribe confirmation
    
    Note over Server,DB: Security measures:<br/>1. User ID validation<br/>2. Timestamp validation<br/>3. Database constraints<br/>4. Audit logging
```

### **Email Validation Flow**
```mermaid
flowchart TD
    A[Email Input] --> B{Check Format}
    B -->|Invalid| C[Throw Error]
    B -->|Valid| D{Check Domain}
    
    D -->|Invalid Domain| E[Throw Error]
    D -->|Valid Domain| F{Check Sender}
    
    F -->|Invalid Sender| G[Throw Error]
    F -->|Valid Sender| H[Process Email]
    
    H --> I[Template Processing]
    I --> J[Variable Replacement]
    J --> K[CSS Inlining]
    K --> L[Send Email]
    
    C --> M[Return Error]
    E --> M
    G --> M
```

## 📊 Performance & Monitoring

### **Email Processing Pipeline**
```mermaid
graph TB
    subgraph "Input Stage"
        A[Email Request] --> B[Validation]
        B --> C[Template Selection]
    end
    
    subgraph "Processing Stage"
        D[Variable Replacement] --> E[CSS Processing]
        E --> F[Template Wrapping]
        F --> G[Content Finalization]
    end
    
    subgraph "Delivery Stage"
        H[Email Queue] --> I[Meteor Email]
        I --> J[SMTP Delivery]
        J --> K[Status Tracking]
    end
    
    subgraph "Monitoring"
        L[Email Counter] --> M[Success Metrics]
        N[Error Logging] --> O[Performance Data]
        P[User Analytics] --> Q[Engagement Metrics]
    end
    
    C --> D
    G --> H
    K --> L
    K --> N
    K --> P
```

### **Error Handling & Recovery**
```mermaid
flowchart TD
    A[Email Processing] --> B{Validation Pass?}
    B -->|No| C[Log Error]
    B -->|Yes| D{Template Load?}
    
    D -->|No| E[Use Default Template]
    D -->|Yes| F[Process Template]
    
    E --> G[Continue Processing]
    F --> G
    
    G --> H{Variable Replacement?}
    H -->|Error| I[Use Fallback Values]
    H -->|Success| J[Continue]
    
    I --> J
    J --> K{Email Send?}
    K -->|Error| L[Retry Logic]
    K -->|Success| M[Update Metrics]
    
    L --> N{Max Retries?}
    N -->|No| K
    N -->|Yes| O[Log Failure]
    
    C --> P[Return Error]
    O --> P
    M --> Q[Success]
```

## 🎨 Template System

### **Template Composition Flow**
```mermaid
graph LR
    subgraph "Template Sources"
        A[Email Header] --> B[Site Branding]
        C[Email Body] --> D[User Content]
        E[Email Footer] --> F[Legal Links]
    end
    
    subgraph "Processing"
        G[Variable Replacement] --> H[System Variables]
        I[CSS Inlining] --> J[Style Application]
        K[Template Assembly] --> L[Final Email]
    end
    
    subgraph "Output"
        M[HTML Email] --> N[Styled Content]
        O[Plain Text] --> P[Fallback Version]
    end
    
    B --> G
    D --> G
    F --> G
    
    H --> I
    I --> K
    K --> M
    K --> O
```

### **CSS Processing Pipeline**
```mermaid
flowchart TD
    A[Raw HTML] --> B{Has CSS?}
    B -->|No| C[Return HTML]
    B -->|Yes| D[Load CSS Settings]
    
    D --> E[Parse CSS Rules]
    E --> F[Apply Inline Styles]
    F --> G[Optimize for Email]
    G --> H[Return Styled HTML]
    
    C --> I[Final Email]
    H --> I
    
    Note over F,G: Uses juice library for<br/>CSS inlining and email<br/>compatibility optimization
```

## 🔄 Integration Points

### **Apps Engine Integration**
```mermaid
sequenceDiagram
    participant App as Rocket.Chat App
    participant Engine as Apps Engine
    participant Mailer as Mailer System
    participant Email as Email Delivery
    
    App->>Engine: Register Email Hook
    Engine->>Mailer: Pre-email Event
    Mailer->>Engine: Email Data
    
    Engine->>App: Trigger IPreEmailSent
    App->>Engine: Modified Email Data
    
    alt Email Modified
        Engine->>Mailer: Return Modified Email
        Mailer->>Email: Send Modified Email
    else No Modification
        Engine->>Mailer: Return Original Email
        Mailer->>Email: Send Original Email
    end
    
    Email-->>Mailer: Delivery Status
    Mailer-->>Engine: Completion
    Engine-->>App: Event Complete
```

### **Settings Integration**
```mermaid
graph TB
    subgraph "Settings System"
        A[Email Settings] --> B[Template Settings]
        A --> C[Style Settings]
        A --> D[Language Settings]
    end
    
    subgraph "Mailer System"
        E[Template Manager] --> F[CSS Processor]
        G[Variable Engine] --> H[Language Handler]
    end
    
    subgraph "Watching System"
        I[Settings Watcher] --> J[Template Updates]
        K[CSS Updates] --> L[Language Updates]
    end
    
    B --> E
    C --> F
    D --> G
    
    J --> E
    L --> G
    K --> F
```

## 📈 Performance Metrics

### **Email System Metrics**
```mermaid
graph LR
    subgraph "Input Metrics"
        A[Email Requests] --> B[Validation Success]
        C[Template Hits] --> D[Cache Performance]
    end
    
    subgraph "Processing Metrics"
        E[Variable Replacement] --> F[Processing Time]
        G[CSS Processing] --> H[Style Application]
    end
    
    subgraph "Delivery Metrics"
        I[SMTP Success] --> J[Delivery Rate]
        K[Queue Length] --> L[Processing Speed]
    end
    
    subgraph "User Metrics"
        M[Open Rate] --> N[Click Rate]
        O[Unsubscribe Rate] --> P[Engagement Score]
    end
    
    B --> E
    D --> G
    F --> I
    H --> I
    J --> M
    L --> K
```

---

*These diagrams provide a comprehensive visual representation of Rocket.Chat's email system architecture, workflows, and integration points. They help developers understand the system's complexity and data flow patterns.* 