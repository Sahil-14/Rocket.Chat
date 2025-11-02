# 🔐 Rocket.Chat Authentication Flow Architecture

## Overview
This document details the complete authentication flow in Rocket.Chat, covering user registration, login, admin authentication, and session management.

---

## 📊 Authentication Flow Diagram

```mermaid
graph TD
    A[🌐 User Access Application] --> B{First Time Setup?}
    
    B -->|Yes| C[🔧 Setup Wizard Flow]
    B -->|No| D[👤 Normal Authentication]
    
    C --> C1[Admin Account Creation]
    C1 --> C2[Organization Setup]
    C2 --> C3[Server Registration]
    C3 --> C4[Cloud Account Setup]
    C4 --> C5[✅ Setup Complete]
    
    D --> D1{User Logged In?}
    D1 -->|No| E[🔑 Login Process]
    D1 -->|Yes| F[🎯 Session Validation]
    
    E --> E1[Login Form Display]
    E1 --> E2[Credentials Input]
    E2 --> E3[Client Validation]
    E3 --> E4[Server Authentication]
    
    E4 --> E5{Authentication Method?}
    E5 -->|Password| F1[Password Authentication]
    E5 -->|OAuth| F2[OAuth Authentication]
    E5 -->|SAML| F3[SAML Authentication]
    E5 -->|LDAP| F4[LDAP Authentication]
    E5 -->|2FA| F5[Two-Factor Authentication]
    
    F1 --> G[User Verification]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G
    
    G --> G1{User Exists?}
    G1 -->|Yes| H[Password Verification]
    G1 -->|No| I[Registration Required]
    
    H --> H1{Password Correct?}
    H1 -->|Yes| J[Session Creation]
    H1 -->|No| K[❌ Authentication Failed]
    
    I --> I1[Registration Flow]
    I1 --> I2[User Creation]
    I2 --> J
    
    J --> J1[Token Generation]
    J1 --> J2[Role Assignment]
    J2 --> J3[Permission Loading]
    J3 --> J4[Session Storage]
    J4 --> L[✅ Authentication Success]
    
    F --> F6[Session Check]
    F6 --> F7{Session Valid?}
    F7 -->|Yes| M[🎯 User Dashboard]
    F7 -->|No| N[🔄 Session Refresh]
    
    N --> N1{Refresh Token Valid?}
    N1 -->|Yes| O[New Access Token]
    N1 -->|No| P[🔑 Re-authentication Required]
    
    O --> M
    P --> E
    
    M --> M1{User Role?}
    M1 -->|Admin| Q[👑 Admin Dashboard]
    M1 -->|User| R[💬 User Chat Interface]
    M1 -->|Guest| S[👥 Guest Interface]
    
    Q --> Q1[Admin Settings Access]
    Q1 --> Q2[System Configuration]
    Q2 --> Q3[User Management]
    Q3 --> Q4[Feature Toggles]
    
    R --> R1[Chat Room Access]
    R1 --> R2[Message Permissions]
    R2 --> R3[File Upload Rights]
    R3 --> R4[Voice/Video Permissions]
    
    S --> S1[Limited Access]
    S1 --> S2[Guest Permissions]
    S2 --> S3[Time Restrictions]
    
    K --> K1[Error Message Display]
    K1 --> K2[Retry Options]
    K2 --> E1
    
    C5 --> T[🚀 Application Ready]
    L --> T
    M --> T
```

---

## 🔄 Detailed Authentication Process Flow

### **1. Initial Application Access**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Client as 🌐 Web Client
    participant Router as 🛣️ Router
    participant Auth as 🔐 Auth Service
    participant DB as 🗄️ Database
    participant Session as 📦 Session Store
    
    User->>Client: Access application
    Client->>Router: Check current route
    Router->>Auth: Check authentication status
    
    alt First Time Setup
        Auth->>DB: Check Show_Setup_Wizard setting
        DB-->>Auth: 'pending' status
        Auth-->>Router: Redirect to /setup-wizard
        Router-->>Client: Show setup wizard
    else Normal Flow
        Auth->>Session: Check existing session
        Session-->>Auth: Session data or null
        
        alt Valid Session
            Auth-->>Router: User authenticated
            Router-->>Client: Show dashboard
        else No Session
            Auth-->>Router: Redirect to login
            Router-->>Client: Show login form
        end
    end
```

### **2. Login Process Flow**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Client as 🌐 Client
    participant API as 🔌 REST API
    participant Auth as 🔐 Auth Service
    participant DB as 🗄️ Database
    participant Session as 📦 Session Store
    participant Permissions as 🔑 Permissions
    
    User->>Client: Enter credentials
    Client->>Client: Validate input format
    Client->>API: POST /v1/login
    
    API->>Auth: Process login request
    Auth->>DB: Find user by email/username
    
    alt User Found
        DB-->>Auth: User data
        Auth->>Auth: Verify password hash
        Auth->>Auth: Check account status
        
        alt Account Active
            Auth->>Auth: Generate JWT token
            Auth->>Session: Store session data
            Auth->>Permissions: Load user permissions
            Permissions-->>Auth: Permission list
            
            Auth-->>API: Success response with token
            API-->>Client: Authentication success
            Client->>Client: Store token in localStorage
            Client->>Client: Redirect to dashboard
        else Account Inactive
            Auth-->>API: Account disabled error
            API-->>Client: Show error message
        end
    else User Not Found
        Auth-->>API: Invalid credentials error
        API-->>Client: Show error message
    end
```

### **3. Admin Authentication & Authorization**

```mermaid
sequenceDiagram
    participant Admin as 👑 Admin User
    participant Client as 🌐 Client
    participant API as 🔌 REST API
    participant Auth as 🔐 Auth Service
    participant Roles as 🎭 Role Service
    participant Settings as ⚙️ Settings Service
    participant DB as 🗄️ Database
    
    Admin->>Client: Login as admin
    Client->>API: POST /v1/login
    API->>Auth: Process admin login
    
    Auth->>DB: Find admin user
    DB-->>Auth: Admin user data
    Auth->>Auth: Verify admin credentials
    Auth->>Roles: Check admin role
    
    Roles->>DB: Query user roles
    DB-->>Roles: Admin role data
    Roles-->>Auth: Admin permissions
    
    alt Admin Role Confirmed
        Auth->>Auth: Generate admin token
        Auth->>Settings: Load admin settings
        Settings->>DB: Query system settings
        DB-->>Settings: Settings data
        Settings-->>Auth: Admin configuration
        
        Auth-->>API: Admin authentication success
        API-->>Client: Admin dashboard access
        Client->>Client: Load admin interface
        
        Note over Client: Admin can now:
        Note over Client: - Modify system settings
        Note over Client: - Manage users
        Note over Client: - Configure features
        Note over Client: - Access admin panels
    else Not Admin
        Auth-->>API: Insufficient permissions
        API-->>Client: Access denied
    end
```

---

## 🏗️ Authentication Architecture Components

### **Key Files & Their Roles**

#### **Client-Side Authentication**
```typescript
// File: client/providers/UserProvider/UserProvider.tsx
const UserProvider = ({ children }) => {
    const user = useReactiveValue(getUser);
    const userId = useReactiveValue(getUserId);
    
    // Authentication state management
    const contextValue = {
        userId,
        user,
        logout: async () => Meteor.logout(),
        onLogout: (cb) => ee.on('logout', cb),
    };
    
    return <UserContext.Provider value={contextValue}>{children}</UserContext.Provider>;
};
```

#### **Server-Side Authentication**
```typescript
// File: server/services/authentication/service.ts
export class AuthenticationService {
    async login(credentials: LoginCredentials): Promise<AuthResult> {
        // 1. Validate credentials
        const user = await this.validateCredentials(credentials);
        
        // 2. Check account status
        if (!user.active) {
            throw new Meteor.Error('error-user-disabled');
        }
        
        // 3. Generate session
        const session = await this.createSession(user);
        
        // 4. Load permissions
        const permissions = await this.loadUserPermissions(user._id);
        
        return { user, session, permissions };
    }
}
```

#### **Permission System**
```typescript
// File: app/authorization/server/functions/hasPermission.ts
export const hasPermission = async (
    userId: string,
    permission: string,
    scope?: string
): Promise<boolean> => {
    // 1. Get user roles
    const userRoles = await Roles.findByUserId(userId);
    
    // 2. Check role permissions
    const hasPermission = userRoles.some(role => 
        role.permissions.includes(permission)
    );
    
    // 3. Check scope-specific permissions
    if (scope) {
        return await checkScopePermission(userId, permission, scope);
    }
    
    return hasPermission;
};
```

---

## 🔧 Setup Wizard Authentication Flow

### **Admin Account Creation Process**

```mermaid
sequenceDiagram
    participant Admin as 👑 Admin
    participant Wizard as 🔧 Setup Wizard
    participant API as 🔌 REST API
    participant Auth as 🔐 Auth Service
    participant DB as 🗄️ Database
    participant Settings as ⚙️ Settings Service
    
    Admin->>Wizard: Access setup wizard
    Wizard->>API: GET /v1/setup-wizard/parameters
    API->>Settings: Check setup status
    Settings->>DB: Query Show_Setup_Wizard
    DB-->>Settings: 'pending' status
    Settings-->>API: Setup required
    API-->>Wizard: Show admin creation form
    
    Admin->>Wizard: Fill admin details
    Wizard->>Wizard: Validate form data
    Wizard->>API: POST /v1/setup-wizard/register-admin
    
    API->>Auth: Create admin user
    Auth->>DB: Insert admin user record
    DB-->>Auth: User created
    Auth->>Auth: Generate admin token
    Auth->>Settings: Set admin email
    Settings->>DB: Update Organization_Email
    DB-->>Settings: Setting updated
    
    Auth-->>API: Admin creation success
    API-->>Wizard: Proceed to next step
    Wizard->>Wizard: Show organization setup
```

### **Organization Setup Process**

```mermaid
sequenceDiagram
    participant Admin as 👑 Admin
    participant Wizard as 🔧 Setup Wizard
    participant API as 🔌 REST API
    participant Settings as ⚙️ Settings Service
    participant DB as 🗄️ Database
    
    Admin->>Wizard: Enter organization details
    Wizard->>Wizard: Validate organization data
    Wizard->>API: POST /v1/setup-wizard/save-organization
    
    API->>Settings: Save organization settings
    Settings->>DB: Update organization settings
    Note over DB: Settings updated:
    Note over DB: - Organization_Name
    Note over DB: - Organization_Industry
    Note over DB: - Organization_Size
    Note over DB: - Country
    DB-->>Settings: Settings saved
    Settings-->>API: Organization setup complete
    API-->>Wizard: Proceed to server registration
    Wizard->>Wizard: Show server registration form
```

---

## 🔐 Session Management & Security

### **Session Lifecycle**

```mermaid
graph TD
    A[🔑 Login Success] --> B[📦 Session Creation]
    B --> C[🔄 Token Generation]
    C --> D[💾 Session Storage]
    D --> E[🎯 Session Validation]
    
    E --> F{Session Valid?}
    F -->|Yes| G[✅ Active Session]
    F -->|No| H[🔄 Token Refresh]
    
    G --> I[🎯 User Actions]
    I --> J[📊 Session Monitoring]
    J --> K{Session Expired?}
    
    K -->|Yes| L[🔑 Re-authentication]
    K -->|No| M[🔄 Continue Session]
    
    H --> N{Refresh Token Valid?}
    N -->|Yes| O[🔄 New Access Token]
    N -->|No| P[🔑 Login Required]
    
    O --> G
    P --> Q[🔑 Login Form]
    Q --> A
    
    M --> J
    L --> Q
```

### **Security Measures**

#### **1. Token Security**
```typescript
// JWT Token Structure
const token = {
    header: {
        alg: 'HS256',
        typ: 'JWT'
    },
    payload: {
        userId: 'user_id',
        roles: ['user', 'admin'],
        permissions: ['send-messages', 'manage-users'],
        exp: Date.now() + (24 * 60 * 60 * 1000), // 24 hours
        iat: Date.now()
    },
    signature: 'HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)'
};
```

#### **2. Permission Checking**
```typescript
// Permission validation on each request
const validatePermission = async (userId: string, action: string, resource?: string) => {
    // 1. Get user permissions
    const userPermissions = await getUserPermissions(userId);
    
    // 2. Check action permission
    if (!userPermissions.includes(action)) {
        throw new Meteor.Error('error-action-not-allowed');
    }
    
    // 3. Check resource-specific permissions
    if (resource) {
        const resourcePermission = await checkResourcePermission(userId, action, resource);
        if (!resourcePermission) {
            throw new Meteor.Error('error-resource-access-denied');
        }
    }
    
    return true;
};
```

---

## 🎯 Authentication Integration Points

### **1. Real-time Messaging Authentication**
```typescript
// File: app/lib/server/functions/sendMessage.ts
export const sendMessage = async (userId: string, message: IMessage) => {
    // 1. Authenticate user
    const user = await Users.findOneById(userId);
    if (!user) {
        throw new Meteor.Error('error-user-not-found');
    }
    
    // 2. Check message permissions
    if (!(await hasPermissionAsync(userId, 'send-messages', message.rid))) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // 3. Process message
    // ... message processing logic
};
```

### **2. Admin Settings Authentication**
```typescript
// File: app/api/server/v1/settings.ts
export const saveSetting = async (userId: string, settingId: string, value: any) => {
    // 1. Verify admin permissions
    if (!(await hasPermissionAsync(userId, 'manage-settings'))) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // 2. Validate setting
    const setting = await Settings.findOneById(settingId);
    if (!setting) {
        throw new Meteor.Error('error-setting-not-found');
    }
    
    // 3. Update setting
    await Settings.updateValueById(settingId, value);
    
    // 4. Broadcast change
    await notifyOnSettingChanged(settingId, value);
};
```

### **3. File Upload Authentication**
```typescript
// File: app/file-upload/server/methods/sendFileMessage.ts
export const sendFileMessage = async (userId: string, roomId: string, fileData: any) => {
    // 1. Authenticate user
    const user = await Users.findOneById(userId);
    if (!user) {
        throw new Meteor.Error('error-user-not-found');
    }
    
    // 2. Check upload permissions
    if (!(await hasPermissionAsync(userId, 'upload-file', roomId))) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // 3. Process file upload
    // ... file processing logic
};
```

---

## 🔄 Authentication State Management

### **Client-Side State Flow**

```mermaid
graph LR
    A[🔑 Login Request] --> B[📦 Session Creation]
    B --> C[💾 Local Storage]
    C --> D[🔄 State Update]
    D --> E[🎯 UI Re-render]
    
    E --> F[👤 User Interface]
    F --> G[📊 Permission-based UI]
    G --> H[🔒 Feature Access Control]
    
    H --> I{User Action?}
    I -->|Logout| J[🗑️ Session Cleanup]
    I -->|Token Expired| K[🔄 Token Refresh]
    I -->|Valid Action| L[✅ Action Execution]
    
    J --> M[🔑 Login Form]
    K --> N{Refresh Success?}
    N -->|Yes| L
    N -->|No| M
    
    L --> I
    M --> A
```

### **Server-Side State Management**

```mermaid
graph TD
    A[🔐 Authentication Service] --> B[👥 User Management]
    B --> C[🎭 Role Management]
    C --> D[🔑 Permission System]
    D --> E[📊 Session Tracking]
    
    E --> F[🔄 Real-time Updates]
    F --> G[📡 WebSocket Notifications]
    G --> H[🌐 Client Synchronization]
    
    H --> I[🎯 Feature Access Control]
    I --> J[💬 Messaging Permissions]
    I --> K[📁 File Upload Rights]
    I --> L[📹 Video Call Access]
    I --> M[⚙️ Admin Settings Access]
    
    J --> N[✅ Allowed Actions]
    K --> N
    L --> N
    M --> N
    
    N --> O[🔄 State Persistence]
    O --> P[🗄️ Database Updates]
    P --> Q[📡 Broadcast Changes]
    Q --> F
```

---

## 🚀 Implementation Guidelines

### **1. Authentication Best Practices**
- Use JWT tokens for stateless authentication
- Implement proper session management
- Use role-based access control (RBAC)
- Implement permission-based feature access
- Regular security audits and updates

### **2. Security Considerations**
- Password hashing with bcrypt
- Rate limiting on login attempts
- Session timeout management
- Secure token storage
- HTTPS enforcement

### **3. Scalability Patterns**
- Stateless authentication for horizontal scaling
- Redis for session storage in distributed environments
- Database indexing for user queries
- Caching for permission checks

This authentication flow ensures secure, scalable, and feature-rich user management in Rocket.Chat, with proper separation between normal users and administrators. 