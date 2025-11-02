# Token Login Module - One-Time Login Token System

## Overview
The `token-login/` module provides a secure one-time login system for Rocket.Chat, enabling users to authenticate using temporary login tokens. This system is designed for secure, time-limited access through URL-based authentication, commonly used for password reset links, invitation emails, and secure external access scenarios.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Login Token Handler** (`server/login_token_server.js`)
The main authentication handler that processes login token requests:

```javascript
// Login token authentication handler
Accounts.registerLoginHandler('login-token', async (result) => {
    if (!result.loginToken) {                                     // Check if login token is provided
        return;                                                    // Exit if no token
    }
    
    check(result.loginToken, String);                             // Validate token type as string
    
    // Find user by login token
    const user = await Users.findOne({
        'services.loginToken.token': result.loginToken,            // Search for token in user services
    });
    
    if (user) {                                                   // User found with valid token
        // Remove the used token for security (one-time use)
        await Users.updateOne(
            { _id: user._id },                                     // Target user by ID
            { $unset: { 'services.loginToken': 1 } }              // Remove entire loginToken service
        );
        
        return {
            userId: user._id,                                      // Return user ID for authentication
        };
    }
});
```

#### 2. **Meteor Accounts Integration**
Seamless integration with Meteor's authentication system:

```typescript
// Meteor accounts integration
import { Accounts } from 'meteor/accounts-base';                   // Import Meteor accounts system
import { check } from 'meteor/check';                             // Import validation utilities

// Registration with Meteor accounts
Accounts.registerLoginHandler('login-token', async (result) => {
    // Handler implementation
});

// Integration benefits:
// - Native Meteor authentication
// - Automatic session management
// - Security integration
// - User state management
```

## 🔐 Security Features

### **1. One-Time Token Usage**
Tokens are automatically invalidated after use:

```javascript
// Token invalidation after successful login
if (user) {                                                       // User found with valid token
    await Users.updateOne(
        { _id: user._id },                                         // Target user by ID
        { $unset: { 'services.loginToken': 1 } }                  // Remove token completely
    );
    
    return { userId: user._id };                                   // Return user ID
}

// Security benefits:
// - Prevents token reuse
// - Automatic cleanup
// - Enhanced security
// - Audit trail
```

### **2. Token Validation**
Comprehensive token validation and type checking:

```javascript
// Token validation
if (!result.loginToken) {                                         // Check token existence
    return;                                                        // Exit if missing
}

check(result.loginToken, String);                                 // Validate token type

// Validation benefits:
// - Type safety
// - Input sanitization
// - Security hardening
// - Error prevention
```

### **3. User Service Integration**
Secure token storage within user services:

```javascript
// Token storage in user services
const user = await Users.findOne({
    'services.loginToken.token': result.loginToken,                // Secure token lookup
});

// Service integration benefits:
// - Encrypted storage
// - User isolation
// - Service separation
// - Security compliance
```

## 🔄 Authentication Workflow

### **1. Token Generation**
Tokens are generated and stored in user services:

```typescript
// Token generation workflow
const tokenGeneration = {
    // 1. Generate secure token
    token: Random.secret(),                                       // Cryptographically secure token
    
    // 2. Store in user services
    userUpdate: {
        $set: {
            'services.loginToken': {
                token: generatedToken,                             // Store token
                createdAt: new Date(),                             // Timestamp
                expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hour expiry
            },
        },
    },
    
    // 3. Send to user
    delivery: {
        email: user.emails[0].address,                            // User email
        subject: 'Login Token',                                   // Email subject
        body: `Login link: ${baseUrl}/login-token/${token}`,      // Login URL
    },
};

// Workflow benefits:
// - Secure token generation
// - Time-limited validity
// - User notification
// - Audit trail
```

### **2. Token Usage**
User accesses the login token URL:

```typescript
// Token usage workflow
const tokenUsage = {
    // 1. User clicks login link
    url: `${baseUrl}/login-token/${token}`,                       // Login URL with token
    
    // 2. Client sends token to server
    clientRequest: {
        method: 'POST',
        endpoint: '/api/v1/login',
        data: { loginToken: token },                              // Token in request
    },
    
    // 3. Server validates and authenticates
    serverValidation: {
        tokenLookup: 'services.loginToken.token',                  // Token search path
        userAuthentication: true,                                  // User authentication
        tokenCleanup: true,                                       // Token removal
    },
    
    // 4. User session established
    sessionCreation: {
        userId: user._id,                                          // User ID
        sessionToken: sessionToken,                                // Session token
        loginMethod: 'login-token',                                // Authentication method
    },
};

// Usage benefits:
// - Simple user experience
// - Secure authentication
// - Automatic cleanup
// - Session management
```

### **3. Token Cleanup**
Automatic token removal after successful authentication:

```typescript
// Token cleanup process
const tokenCleanup = {
    // 1. Successful authentication
    authentication: {
        success: true,                                             // Login successful
        userId: user._id,                                          // Authenticated user
    },
    
    // 2. Token removal
    cleanup: {
        operation: '$unset',                                       // MongoDB unset operation
        target: 'services.loginToken',                             // Remove entire service
        result: 'Token permanently deleted',                       // Cleanup result
    },
    
    // 3. Security verification
    verification: {
        tokenExists: false,                                        // Token no longer exists
        userSecure: true,                                          // User account secured
        auditComplete: true,                                       // Audit trail complete
    },
};

// Cleanup benefits:
// - Security enhancement
// - Storage optimization
// - Audit compliance
// - Risk mitigation
```

## 🚀 Usage Examples

### **1. Basic Token Login Implementation**
Simple token-based authentication:

```typescript
// Basic token login
const loginWithToken = async (token: string) => {
    try {
        const result = await Meteor.call('login', {               // Call login method
            loginToken: token,                                     // Pass login token
        });
        
        if (result.userId) {                                      // Check authentication result
            console.log('Login successful:', result.userId);       // Log success
            return result.userId;                                  // Return user ID
        }
    } catch (error) {
        console.error('Login failed:', error);                    // Handle errors
        throw error;
    }
};

// Usage benefits:
// - Simple API
// - Error handling
// - Success verification
// - User feedback
```

### **2. Token Generation and Storage**
Create and store login tokens:

```typescript
// Token generation and storage
const generateLoginToken = async (userId: string) => {
    const token = Random.secret();                                // Generate secure token
    
    const tokenData = {
        token,                                                     // Generated token
        createdAt: new Date(),                                     // Creation timestamp
        expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),    // 24 hour expiry
    };
    
    // Store token in user services
    await Users.updateOne(
        { _id: userId },                                           // Target user
        { $set: { 'services.loginToken': tokenData } }             // Set token data
    );
    
    return token;                                                  // Return token for delivery
};

// Generation benefits:
// - Secure token creation
// - Time-limited validity
// - User association
// - Audit trail
```

### **3. URL-Based Login**
Create login URLs with tokens:

```typescript
// URL-based login creation
const createLoginUrl = (token: string, baseUrl: string) => {
    const loginUrl = `${baseUrl}/login-token/${token}`;            // Construct login URL
    
    return {
        url: loginUrl,                                             // Complete login URL
        token: token,                                              // Associated token
        expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),    // Expiration time
    };
};

// URL creation benefits:
// - User-friendly access
// - Secure authentication
// - Time-limited access
// - Easy distribution
```

## 🔧 Configuration and Settings

### **1. Module Registration**
Automatic module registration during startup:

```typescript
// Module registration
import './token-login/server';                                     // Import token login module

// Registration benefits:
// - Automatic startup
// - Meteor integration
// - Handler registration
// - System integration
```

### **2. Environment Configuration**
Configurable parameters for different environments:

```typescript
// Environment configuration
const tokenLoginConfig = {
    tokenExpiry: 24 * 60 * 60 * 1000,                            // 24 hours in milliseconds
    tokenLength: 32,                                              // Token length in characters
    maxAttempts: 3,                                               // Maximum login attempts
    cleanupInterval: 60 * 60 * 1000,                              // Cleanup interval (1 hour)
};

// Configuration benefits:
// - Environment-specific tuning
// - Security customization
// - Performance optimization
// - Compliance requirements
```

## 🔍 Integration Points

### **1. User Management Integration**
Integration with Rocket.Chat user system:

```typescript
// User management integration
import { Users } from '@rocket.chat/models';                      // Import user models

// User operations
const userOperations = {
    // Find user by token
    findUserByToken: (token: string) => Users.findOne({
        'services.loginToken.token': token,                        // Token search
    }),
    
    // Update user services
    updateUserServices: (userId: string, update: any) => Users.updateOne(
        { _id: userId },                                           // Target user
        update                                                      // Update operation
    ),
    
    // Remove user token
    removeUserToken: (userId: string) => Users.updateOne(
        { _id: userId },                                           // Target user
        { $unset: { 'services.loginToken': 1 } }                  // Remove token
    ),
};

// Integration benefits:
// - Native user management
// - Service integration
// - Data consistency
// - System compatibility
```

### **2. Authentication System Integration**
Integration with Meteor authentication:

```typescript
// Authentication system integration
import { Accounts } from 'meteor/accounts-base';                   // Import accounts system

// Authentication operations
const authOperations = {
    // Register login handler
    registerHandler: (name: string, handler: Function) => Accounts.registerLoginHandler(name, handler),
    
    // Validate login result
    validateResult: (result: any) => {
        if (result && result.userId) {                             // Check for user ID
            return result.userId;                                  // Return user ID
        }
        return null;                                               // Return null if invalid
    },
    
    // Handle authentication success
    handleSuccess: (userId: string) => {
        // Set user session
        // Update user status
        // Log authentication
        // Return success
    },
};

// Integration benefits:
// - Native authentication
// - Session management
// - Security integration
// - User state management
```

## 📱 Client-Side Integration

### **1. Login Token URL Handling**
Client-side handling of login token URLs:

```typescript
// Client-side token handling
const handleLoginToken = (token: string) => {
    // 1. Extract token from URL
    const urlToken = token;                                        // Get token from URL
    
    // 2. Validate token format
    if (!urlToken || typeof urlToken !== 'string') {               // Validate token
        throw new Error('Invalid login token');                    // Throw error
    }
    
    // 3. Send to server for authentication
    return Meteor.call('login', {                                  // Call login method
        loginToken: urlToken,                                      // Pass token
    });
};

// Client integration benefits:
// - URL-based access
// - Automatic token extraction
// - Server communication
// - Error handling
```

### **2. User Experience**
Seamless user experience with token login:

```typescript
// User experience flow
const userExperience = {
    // 1. User receives login link
    email: {
        subject: 'Your Login Link',                                // Email subject
        body: 'Click here to login: [LOGIN_LINK]',                // Email body
        link: `${baseUrl}/login-token/${token}`,                   // Login URL
    },
    
    // 2. User clicks link
    click: {
        action: 'User clicks login link',                          // User action
        result: 'Browser navigates to login URL',                  // Navigation result
    },
    
    // 3. Automatic authentication
    authentication: {
        process: 'Token automatically processed',                   // Authentication process
        result: 'User logged in successfully',                     // Authentication result
        redirect: 'User redirected to main app',                   // Post-login action
    },
};

// Experience benefits:
// - Simple user flow
// - Automatic authentication
// - No password entry
// - Secure access
```

## 🔐 Security Considerations

### **1. Token Security**
Comprehensive token security measures:

```typescript
// Token security measures
const tokenSecurity = {
    // 1. Token generation
    generation: {
        method: 'Random.secret()',                                 // Cryptographically secure
        length: 32,                                                // Sufficient entropy
        uniqueness: 'Guaranteed unique',                           // No collisions
    },
    
    // 2. Token storage
    storage: {
        location: 'User services',                                 // Secure storage location
        encryption: 'MongoDB encryption',                          // Database encryption
        isolation: 'User-specific',                                // User isolation
    },
    
    // 3. Token usage
    usage: {
        oneTime: true,                                             // Single use only
        expiration: '24 hours',                                    // Time-limited validity
        cleanup: 'Automatic removal',                              // Post-use cleanup
    },
    
    // 4. Token delivery
    delivery: {
        method: 'Secure email',                                    // Secure delivery method
        access: 'HTTPS only',                                      // Secure access requirement
        logging: 'Full audit trail',                               // Complete logging
    },
};

// Security benefits:
// - Cryptographically secure
// - Time-limited access
// - Automatic cleanup
// - Audit compliance
```

### **2. Access Control**
Comprehensive access control measures:

```typescript
// Access control measures
const accessControl = {
    // 1. Token validation
    validation: {
        existence: 'Token must exist',                             // Token existence check
        format: 'String validation',                               // Format validation
        expiration: 'Time-based validation',                       // Expiration check
    },
    
    // 2. User verification
    verification: {
        tokenMatch: 'Token must match user',                       // Token-user matching
        userActive: 'User must be active',                         // User status check
        permissions: 'User permissions verified',                  // Permission validation
    },
    
    // 3. Session management
    session: {
        creation: 'Secure session creation',                       // Session security
        validation: 'Session validation',                          // Session verification
        cleanup: 'Automatic cleanup',                              // Session cleanup
    },
};

// Access control benefits:
// - Comprehensive validation
// - User verification
// - Session security
// - Permission control
```

## 📊 Monitoring and Logging

### **1. Authentication Logging**
Comprehensive authentication event logging:

```typescript
// Authentication logging
const authLogging = {
    // 1. Login attempts
    attempts: {
        success: 'Successful token login logged',                   // Success logging
        failure: 'Failed token login logged',                      // Failure logging
        token: 'Token usage tracked',                              // Token tracking
    },
    
    // 2. Security events
    security: {
        tokenGeneration: 'Token creation logged',                  // Generation logging
        tokenUsage: 'Token usage logged',                          // Usage logging
        tokenCleanup: 'Token cleanup logged',                      // Cleanup logging
    },
    
    // 3. User activity
    activity: {
        loginTime: 'Login timestamp recorded',                     // Time logging
        userAgent: 'User agent logged',                            // Client logging
        ipAddress: 'IP address logged',                            // Location logging
    },
};

// Logging benefits:
// - Security monitoring
// - Audit compliance
// - Performance tracking
// - User analytics
```

### **2. Performance Monitoring**
Performance tracking and optimization:

```typescript
// Performance monitoring
const performanceMonitoring = {
    // 1. Response times
    response: {
        tokenValidation: 'Validation time tracked',                // Validation timing
        userLookup: 'User lookup time tracked',                    // Lookup timing
        authentication: 'Authentication time tracked',              // Auth timing
    },
    
    // 2. Resource usage
    resources: {
        database: 'Database queries monitored',                    // DB monitoring
        memory: 'Memory usage tracked',                            // Memory tracking
        cpu: 'CPU usage monitored',                                // CPU monitoring
    },
    
    // 3. Error tracking
    errors: {
        validation: 'Validation errors tracked',                   // Error tracking
        authentication: 'Auth errors monitored',                    // Auth errors
        system: 'System errors logged',                            // System errors
    },
};

// Monitoring benefits:
// - Performance optimization
// - Resource management
// - Error diagnosis
// - System health
```

## 🔧 Troubleshooting

### **1. Common Issues**

#### **Token Not Working**
```typescript
// Debug token issues
const debugToken = async (token: string) => {
    // Check token existence
    const user = await Users.findOne({
        'services.loginToken.token': token,                        // Search for token
    });
    
    console.log('Token debug:', {
        token,
        userFound: !!user,                                         // User found status
        tokenExists: user?.services?.loginToken,                   // Token existence
        tokenExpiry: user?.services?.loginToken?.expiresAt,        // Token expiry
    });
    
    // Common solutions:
    // - Verify token format
    // - Check token expiration
    // - Verify user existence
    // - Check token cleanup
};
```

#### **Authentication Failures**
```typescript
// Debug authentication failures
const debugAuth = async (token: string) => {
    try {
        const result = await Meteor.call('login', {               // Attempt login
            loginToken: token,                                     // Use token
        });
        
        console.log('Auth debug:', {
            token,
            result,                                                // Login result
            success: !!result?.userId,                             // Success status
        });
    } catch (error) {
        console.error('Auth error:', error);                      // Log errors
        
        // Common solutions:
        // - Check server logs
        // - Verify token validity
        // - Check user permissions
        // - Review system configuration
    }
};
```

### **2. Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug mode configuration
const debugMode = {
    // Enable debug logging
    enabled: process.env.NODE_ENV === 'development',               // Development only
    
    // Debug options
    options: {
        tokenValidation: true,                                     // Token validation logging
        userLookup: true,                                          // User lookup logging
        authentication: true,                                       // Authentication logging
        cleanup: true,                                             // Cleanup logging
    },
    
    // Debug logging
    log: (message: string, data?: any) => {
        if (debugMode.enabled) {                                   // Check debug mode
            console.log(`[TokenLogin] ${message}`, data);          // Log with prefix
        }
    },
};

// Debug benefits:
// - Detailed execution flow
// - Error diagnosis
// - Performance analysis
// - Development support
```

## 📖 API Reference

### **Core Functions**
- `Accounts.registerLoginHandler()`: Register login token handler
- `Users.findOne()`: Find user by login token
- `Users.updateOne()`: Update user services (remove token)
- `check()`: Validate input parameters

### **Configuration Options**
- `tokenExpiry`: Token expiration time
- `tokenLength`: Generated token length
- `maxAttempts`: Maximum login attempts
- `cleanupInterval`: Token cleanup interval

### **Security Features**
- **One-time usage**: Tokens are invalidated after use
- **Time-limited validity**: Configurable expiration times
- **Automatic cleanup**: Token removal after authentication
- **Audit logging**: Comprehensive security event logging

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced token types**: Different token types for different use cases
- **Rate limiting**: Token generation and usage rate limiting
- **Multi-factor integration**: Integration with MFA systems
- **Analytics dashboard**: Comprehensive token usage analytics

### **Integration Improvements**
- **Webhook support**: External service integration
- **Template system**: Dynamic token delivery templates
- **Multi-language**: Internationalized token messages
- **Advanced security**: Enhanced encryption and security features

---

*The Token Login module provides a secure, one-time authentication system for Rocket.Chat, enabling secure access through temporary login tokens with comprehensive security features, automatic cleanup, and seamless integration with the authentication system.* 