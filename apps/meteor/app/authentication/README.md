# Authentication Module Documentation

## Overview
The **Authentication** module is the foundational security system for Rocket.Chat, handling user login, registration, session management, and various authentication methods including OAuth, LDAP, SAML, and multi-factor authentication (2FA/MFA). This module ensures secure user identity verification and session management across all client platforms.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Server Files**
- **`index.ts`** - Main server-side authentication entry point and exports
- **`ILoginAttempt.ts`** - TypeScript interface defining login attempt structure

#### **Startup System (`/startup/`)**
- **`index.js`** - Primary authentication initialization and configuration
  - Meteor Accounts configuration and security policies
  - User creation hooks and validation
  - Login expiration and session management
  - Email verification and password policies
  - Integration with Apps Engine for authentication events

#### **Security & Protection (`/lib/`)**
- **`restrictLoginAttempts.ts`** - Advanced login protection system
  - IP-based and user-based login attempt limiting
  - Automatic blocking after failed attempts
  - Whitelist management for trusted IPs
  - Real-time notifications for security events
  - Integration with audit logging

#### **Authentication Hooks (`/hooks/`)**
- **`login.ts`** - Login event processing and validation
  - Post-login user data synchronization
  - Role assignment and permission validation
  - Session establishment and token management
  - Integration with external authentication providers

---

## 🔐 **Core Functionality**

### **1. User Authentication Flow**

#### **Initial Setup & Configuration**
```javascript
// Server startup configuration
Accounts.config({
    forbidClientAccountCreation: true, // Controlled registration
});

// Login expiration management
Accounts._options.loginExpirationInDays = getLoginExpirationInDays(
    settings.get('Accounts_LoginExpiration')
);
```

#### **Login Attempt Validation**
```javascript
// IP-based protection
export const isValidLoginAttemptByIp = async (ip: string): Promise<boolean> => {
    const whitelist = settings.get('Block_Multiple_Failed_Logins_Ip_Whitelist');
    const blockTime = settings.get('Block_Multiple_Failed_Logins_Time_To_Block_Ip_Minutes');
    const maxAttempts = settings.get('Block_Multiple_Failed_Logins_By_Ip');
    
    return validateAttempts(ip, blockTime, maxAttempts, whitelist);
};

// User-based protection  
export const isValidAttemptByUser = async (loginRequest: ILoginAttempt): Promise<boolean> => {
    const blockTime = settings.get('Block_Multiple_Failed_Logins_Time_To_Block_User_Minutes');
    const maxAttempts = settings.get('Block_Multiple_Failed_Logins_By_User');
    
    return validateUserAttempts(loginRequest.user, blockTime, maxAttempts);
};
```

### **2. User Creation & Registration**

#### **Controlled User Creation Process**
```javascript
// onCreateUser callback - triggered for every new user
Accounts.onCreateUser(async (options, user) => {
    // User validation and data enrichment
    const userData = await enrichUserData(user, options);
    
    // Role assignment based on configuration
    const roles = await getNewUserRoles(userData);
    
    // Avatar assignment from service or default
    await setAvatarFromServiceWithValidation(userData);
    
    // Email verification initiation
    if (requireEmailVerification) {
        await initiateEmailVerification(userData);
    }
    
    return userData;
});
```

#### **Default Channel Assignment**
```javascript
// Automatically join new users to default channels
await joinDefaultChannels(user);

// Role-based channel assignment
await assignRoleBasedChannels(user, roles);
```

### **3. Session Management**

#### **Login Token Management**
```javascript
// Maximum active sessions per user
const maxTokens = getMaxLoginTokens();

// Session cleanup on login
if (user.services?.resume?.loginTokens?.length > maxTokens) {
    await cleanupOldSessions(user);
}

// Session validation and renewal
await validateAndRenewSession(loginToken);
```

#### **Multi-Device Session Control**
- Configurable maximum concurrent sessions per user
- Automatic cleanup of oldest sessions when limit exceeded
- Device fingerprinting for session security
- Session activity tracking and timeout management

### **4. Security Features**

#### **Login Attempt Protection**
```javascript
// Rate limiting configuration
const PROTECTION_SETTINGS = {
    maxAttemptsByIp: 50,          // Max attempts per IP
    maxAttemptsByUser: 10,        // Max attempts per user
    blockDurationMinutes: 60,     // Block duration
    notificationChannel: '#security', // Alert channel
};

// Automatic blocking with notifications
await notifyFailedLogin(ipOrUsername, blockedUntil, failedAttempts);
```

#### **Email Verification System**
- Mandatory email verification for new accounts
- Customizable verification email templates
- Automatic cleanup of unverified accounts
- Resend verification with rate limiting

#### **Password Policies**
- Minimum password length enforcement
- Complexity requirements (uppercase, numbers, symbols)
- Password history to prevent reuse
- Forced password reset for security events

---

## 🌐 **Authentication Methods**

### **1. Local Authentication**
- **Username/Email + Password**: Traditional login method
- **Password Reset**: Secure token-based password recovery
- **Email Verification**: Mandatory account activation

### **2. OAuth Integration**
- **Google OAuth**: Google Workspace integration
- **GitHub**: Developer authentication
- **GitLab**: Code collaboration authentication
- **Custom OAuth**: Configurable OAuth2 providers

### **3. Enterprise Authentication**
- **LDAP/Active Directory**: Enterprise user directory integration
- **SAML**: Single Sign-On with enterprise identity providers
- **Custom Authentication**: Plugin-based authentication methods

### **4. Multi-Factor Authentication (2FA/MFA)**
- **TOTP (Time-based One-Time Password)**: Google Authenticator, Authy support
- **Email OTP**: Email-based one-time passwords
- **SMS OTP**: Mobile phone verification (with external providers)
- **Backup Codes**: Recovery codes for device loss scenarios

---

## 🔧 **Configuration & Settings**

### **Key Authentication Settings**

#### **Account Security**
```javascript
const SECURITY_SETTINGS = {
    // Registration Control
    'Accounts_RegistrationForm': 'Public|Disabled|Secret', 
    'Accounts_RequireNameForSignUp': true,
    'Accounts_RequireEmailVerification': true,
    
    // Login Security
    'Accounts_LoginExpiration': 90, // Days
    'Accounts_MaxLoginHashedTokens': 10,
    'Accounts_TwoFactorAuthentication_Enabled': true,
    
    // Protection Settings
    'Block_Multiple_Failed_Logins_Enabled': true,
    'Block_Multiple_Failed_Logins_By_Ip': 50,
    'Block_Multiple_Failed_Logins_By_User': 10,
};
```

#### **Email Configuration**
```javascript
const EMAIL_SETTINGS = {
    'From_Email': 'noreply@yourdomain.com',
    'Site_Name': 'Your Rocket.Chat Instance',
    'Site_Url': 'https://chat.yourdomain.com',
    'Accounts_Enrollment_Email_Subject': 'Welcome to Rocket.Chat',
};
```

---

## 🚀 **Integration Points**

### **1. Apps Engine Integration**
```javascript
// Authentication events for apps
Apps.triggerEvent(AppEvents.IPreUserCreated, user);
Apps.triggerEvent(AppEvents.IPostUserCreated, user);
Apps.triggerEvent(AppEvents.IPreUserLogin, loginAttempt);
Apps.triggerEvent(AppEvents.IPostUserLogin, user);
```

### **2. Audit Logging**
```javascript
// Security event logging
await ServerEvents.insertOne({
    type: ServerEventType.FAILED_LOGIN_ATTEMPT,
    ip: getClientAddress(connection),
    userId: loginAttempt.user?._id,
    timestamp: new Date(),
    data: { reason: 'invalid_credentials' }
});
```

### **3. External Service Integration**
- **Mailer Service**: Email verification and notifications
- **SMS Service**: Mobile verification (via integrations)
- **LDAP Service**: Enterprise directory synchronization
- **OAuth Providers**: Third-party authentication

---

## 📱 **Client-Side Integration**

### **Login State Management**
```javascript
// Reactive login state
Tracker.autorun(() => {
    const user = Meteor.user();
    const loggingIn = Meteor.loggingIn();
    
    if (user && !loggingIn) {
        // User successfully authenticated
        initializeUserSession(user);
    }
});
```

### **Authentication Helpers**
```javascript
// Check if user is authenticated
const isAuthenticated = () => !!Meteor.userId();

// Get current user safely
const getCurrentUser = () => Meteor.user();

// Login with email/password
await Meteor.loginWithPassword(email, password);

// OAuth login
await Meteor.loginWith[Provider](options);
```

---

## 🛡️ **Security Best Practices**

### **1. Password Security**
- **Strong Password Policies**: Enforce complexity requirements
- **Password Hashing**: Secure bcrypt hashing with salt
- **Password History**: Prevent password reuse
- **Secure Recovery**: Token-based password reset

### **2. Session Security**
- **Secure Tokens**: Cryptographically secure session tokens
- **Token Rotation**: Regular token refresh for long sessions
- **Device Tracking**: Monitor and control device access
- **Automatic Logout**: Timeout-based session termination

### **3. Attack Prevention**
- **Rate Limiting**: Prevent brute force attacks
- **IP Blocking**: Automatic malicious IP blocking
- **Account Lockout**: Temporary account suspension
- **CSRF Protection**: Cross-site request forgery prevention

### **4. Monitoring & Alerting**
```javascript
// Real-time security monitoring
const securityAlerts = {
    'multiple_failed_logins': notifySecurityTeam,
    'suspicious_login_pattern': flagForReview,
    'password_breach_attempt': lockAccount,
    'unusual_device_access': requireVerification,
};
```

---

## 🔍 **Troubleshooting & Debugging**

### **Common Authentication Issues**

#### **1. Login Failures**
```bash
# Check user account status
db.users.findOne({username: "problematic_user"});

# Verify email verification status
db.users.findOne({emails: {$elemMatch: {address: "user@domain.com"}}});

# Check for account locks
db.serverEvents.find({type: "FAILED_LOGIN_ATTEMPT", userId: "user_id"});
```

#### **2. Session Problems**
```bash
# Check active sessions
db.users.findOne({_id: "user_id"}, {services: 1});

# Clear stuck sessions
Meteor.users.update({_id: "user_id"}, {
    $unset: {"services.resume.loginTokens": 1}
});
```

#### **3. Email Verification Issues**
```bash
# Resend verification email
Accounts.sendVerificationEmail("user_id");

# Manually verify email
Meteor.users.update(
    {"emails.address": "user@domain.com"},
    {$set: {"emails.$.verified": true}}
);
```

### **Debug Logging**
```javascript
// Enable authentication debugging
Logger.level = 'debug';

// Monitor authentication events
Logger.debug('Authentication attempt', {
    userId: user._id,
    ip: clientIP,
    userAgent: request.headers['user-agent'],
    timestamp: new Date()
});
```

---

## 📈 **Performance Considerations**

### **1. Database Optimization**
```javascript
// Indexes for authentication queries
db.users.createIndex({"emails.address": 1});
db.users.createIndex({"username": 1});
db.users.createIndex({"services.resume.loginTokens.when": 1});
db.serverEvents.createIndex({"ip": 1, "timestamp": -1});
```

### **2. Caching Strategy**
- **User Session Caching**: Redis-based session storage
- **Permission Caching**: In-memory role/permission cache
- **Rate Limit Caching**: Distributed rate limiting
- **OAuth Token Caching**: Secure token storage

### **3. Scalability**
- **Horizontal Scaling**: Session storage in external Redis
- **Load Balancing**: Sticky sessions for WebSocket connections
- **Database Sharding**: User collection sharding by region
- **CDN Integration**: Static authentication assets

---

## 🔮 **Future Enhancements**

### **1. Advanced Security Features**
- **Biometric Authentication**: WebAuthn/FIDO2 support
- **Risk-Based Authentication**: Behavioral analysis
- **Zero-Trust Security**: Continuous authentication
- **Passwordless Login**: Magic links and authenticator apps

### **2. Enterprise Features**
- **Advanced SSO**: Multiple concurrent SAML providers
- **Directory Sync**: Real-time LDAP synchronization
- **Compliance**: SOC2, HIPAA, GDPR compliance features
- **Audit**: Comprehensive authentication audit trails

### **3. User Experience**
- **Social Login**: Additional OAuth providers
- **Mobile Optimization**: Native app authentication
- **Progressive Registration**: Gradual profile completion
- **Self-Service**: Password reset, 2FA management

---

*This authentication module serves as the security foundation for the entire Rocket.Chat platform, ensuring robust user identity management and secure access control across all features and integrations.*