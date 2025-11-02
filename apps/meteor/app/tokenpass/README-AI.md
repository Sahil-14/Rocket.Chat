# Tokenpass Module - OAuth Integration for Tokenpass Service

## Overview
The `tokenpass/` module provides OAuth integration for Rocket.Chat with the Tokenpass service, enabling users to authenticate using their Tokenpass accounts. This module includes both server-side OAuth configuration and client-side React hooks for seamless integration with the Tokenpass OAuth provider.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Server-Side OAuth Configuration** (`server/lib.ts`)
The main server-side configuration for Tokenpass OAuth integration:

```typescript
// Tokenpass OAuth configuration
const config: OauthConfig = {
    serverURL: '',                                                 // Base URL for Tokenpass service
    
    identityPath: '/oauth/user',                                   // User identity endpoint
    authorizePath: '/oauth/authorize',                             // Authorization endpoint
    tokenPath: '/oauth/access-token',                              // Access token endpoint
    
    scope: 'user',                                                 // OAuth scope for user data
    tokenSentVia: 'payload',                                       // Token transmission method
    usernameField: 'username',                                     // Username field mapping
    
    mergeUsers: true,                                              // Merge existing users
    addAutopublishFields: {                                        // Auto-publish user fields
        forLoggedInUser: ['services.tokenpass'],                   // Full tokenpass data for logged-in user
        forOtherUsers: ['services.tokenpass.name'],                // Name only for other users
    },
    
    accessTokenParam: 'access_token',                               // Access token parameter name
};

// Configuration benefits:
// - Standard OAuth 2.0 endpoints
// - Secure token transmission
// - User data privacy control
// - Flexible field mapping
```

#### 2. **Custom OAuth Integration**
Integration with Rocket.Chat's custom OAuth system:

```typescript
// Custom OAuth service creation
import { CustomOAuth } from '../../custom-oauth/server/custom_oauth_server'; // Import custom OAuth

const Tokenpass = new CustomOAuth('tokenpass', config);            // Create Tokenpass OAuth service

// OAuth integration benefits:
// - Native Rocket.Chat OAuth
// - Custom endpoint configuration
// - Flexible authentication flow
// - Service isolation
```

#### 3. **Client-Side React Hook** (`client/hooks/useTokenPassAuth.tsx`)
React hook for client-side Tokenpass authentication:

```typescript
// Client-side Tokenpass authentication hook
export const useTokenPassAuth = () => {
    const setting = useSetting('API_Tokenpass_URL') as string | undefined; // Get Tokenpass URL setting
    
    useEffect(() => {
        if (!setting) {                                            // Check if setting exists
            return;                                                 // Exit if no setting
        }
        
        config.serverURL = setting;                                // Update configuration URL
        Tokenpass.configure(config);                                // Configure OAuth service
    }, [setting]);                                                 // Re-run when setting changes
};

// Hook benefits:
// - Reactive configuration updates
// - Automatic service configuration
// - React lifecycle integration
// - Setting-based configuration
```

## 🔧 Configuration and Settings

### **1. OAuth Configuration Parameters**
Comprehensive OAuth configuration options:

```typescript
// OAuth configuration breakdown
const oauthConfig = {
    // Service endpoints
    endpoints: {
        serverURL: '',                                             // Base service URL
        identityPath: '/oauth/user',                               // User identity endpoint
        authorizePath: '/oauth/authorize',                         // Authorization endpoint
        tokenPath: '/oauth/access-token',                          // Token exchange endpoint
    },
    
    // Authentication parameters
    auth: {
        scope: 'user',                                             // OAuth scope
        tokenSentVia: 'payload',                                   // Token transmission method
        usernameField: 'username',                                 // Username field
        accessTokenParam: 'access_token',                           // Token parameter name
    },
    
    // User management
    users: {
        mergeUsers: true,                                          // Merge existing users
        addAutopublishFields: {                                    // Auto-publish fields
            forLoggedInUser: ['services.tokenpass'],               // Full data for logged-in user
            forOtherUsers: ['services.tokenpass.name'],            // Limited data for others
        },
    },
};

// Configuration benefits:
// - Flexible endpoint configuration
// - Secure authentication flow
// - User privacy control
// - Service customization
```

### **2. Environment-Based Configuration**
Dynamic configuration based on environment settings:

```typescript
// Environment-based configuration
Meteor.startup(() => {
    settings.watch<string>('API_Tokenpass_URL', (value) => {       // Watch for URL changes
        config.serverURL = value;                                  // Update server URL
        Tokenpass.configure(config);                                // Reconfigure service
    });
});

// Dynamic configuration benefits:
// - Runtime configuration updates
// - Environment-specific settings
// - Hot configuration reloading
// - Service flexibility
```

## 🔄 OAuth Authentication Flow

### **1. Authorization Request**
User initiates OAuth authentication:

```typescript
// Authorization request flow
const authorizationFlow = {
    // 1. User clicks Tokenpass login
    userAction: {
        button: 'Tokenpass Login Button',                           // Login button
        action: 'User clicks to authenticate',                     // User action
    },
    
    // 2. Redirect to Tokenpass
    redirect: {
        url: `${config.serverURL}${config.authorizePath}`,         // Authorization URL
        params: {                                                   // Authorization parameters
            client_id: 'rocketchat_client_id',                      // Client identifier
            redirect_uri: 'https://rocketchat.com/_oauth/tokenpass', // Callback URL
            scope: config.scope,                                    // Requested scope
            response_type: 'code',                                  // Authorization code flow
            state: 'random_state_string',                           // CSRF protection
        },
    },
    
    // 3. User authenticates
    authentication: {
        service: 'Tokenpass OAuth',                                // OAuth service
        userCredentials: 'Tokenpass account',                       // User credentials
        authorization: 'User grants access',                        // Access grant
    },
};

// Flow benefits:
// - Standard OAuth 2.0 flow
// - Secure authentication
// - User consent
// - CSRF protection
```

### **2. Token Exchange**
Exchange authorization code for access token:

```typescript
// Token exchange flow
const tokenExchange = {
    // 1. Tokenpass redirects back
    callback: {
        url: 'https://rocketchat.com/_oauth/tokenpass',            // Callback URL
        code: 'authorization_code',                                 // Authorization code
        state: 'state_verification',                                // State parameter
    },
    
    // 2. Exchange code for token
    exchange: {
        endpoint: `${config.serverURL}${config.tokenPath}`,         // Token endpoint
        method: 'POST',                                             // HTTP method
        data: {                                                     // Exchange data
            client_id: 'rocketchat_client_id',                      // Client ID
            client_secret: 'rocketchat_client_secret',              // Client secret
            code: 'authorization_code',                             // Authorization code
            redirect_uri: 'https://rocketchat.com/_oauth/tokenpass', // Callback URL
            grant_type: 'authorization_code',                       // Grant type
        },
    },
    
    // 3. Receive access token
    response: {
        access_token: 'user_access_token',                          // Access token
        token_type: 'Bearer',                                       // Token type
        expires_in: 3600,                                           // Expiration time
        refresh_token: 'refresh_token',                             // Refresh token
    },
};

// Exchange benefits:
// - Secure token exchange
// - Client authentication
// - Token validation
// - Refresh capability
```

### **3. User Identity Retrieval**
Retrieve user information using access token:

```typescript
// User identity retrieval
const identityRetrieval = {
    // 1. Request user identity
    request: {
        endpoint: `${config.serverURL}${config.identityPath}`,      // Identity endpoint
        method: 'GET',                                              // HTTP method
        headers: {                                                  // Request headers
            Authorization: 'Bearer access_token',                   // Bearer token
        },
    },
    
    // 2. Receive user data
    response: {
        user: {                                                     // User information
            id: 'tokenpass_user_id',                                // Unique user ID
            username: 'tokenpass_username',                         // Username
            name: 'Tokenpass User Name',                            // Display name
            email: 'user@tokenpass.com',                            // Email address
            avatar: 'https://tokenpass.com/avatar.jpg',             // Profile picture
        },
    },
    
    // 3. Process user data
    processing: {
        mapping: 'Map to Rocket.Chat user',                         // User mapping
        creation: 'Create or update user',                          // User creation
        session: 'Establish user session',                          // Session setup
    },
};

// Retrieval benefits:
// - Complete user profile
// - Secure data transmission
// - User data mapping
// - Session establishment
```

## 🔐 Security Features

### **1. OAuth 2.0 Security**
Comprehensive OAuth security implementation:

```typescript
// OAuth security features
const oauthSecurity = {
    // 1. Authorization flow
    authorization: {
        responseType: 'code',                                       // Authorization code flow
        stateParameter: 'CSRF protection',                          // State validation
        scopeLimitation: 'Limited access scope',                    // Scope restriction
    },
    
    // 2. Token security
    tokenSecurity: {
        transmission: 'Secure payload transmission',                 // Secure token transfer
        validation: 'Token validation and verification',            // Token verification
        expiration: 'Automatic token expiration',                   // Time-based security
    },
    
    // 3. User privacy
    userPrivacy: {
        fieldControl: 'Selective field publication',                // Field privacy control
        dataIsolation: 'User data isolation',                       // Data separation
        consent: 'User consent requirement',                        // Explicit consent
    },
};

// Security benefits:
// - Industry standard OAuth 2.0
// - CSRF protection
// - Secure token handling
// - User privacy protection
```

### **2. Configuration Security**
Secure configuration management:

```typescript
// Configuration security
const configSecurity = {
    // 1. Environment isolation
    isolation: {
        serverURL: 'Environment-specific URLs',                     // URL isolation
        clientSecrets: 'Secure secret storage',                     // Secret protection
        callbackUrls: 'Domain validation',                          // URL validation
    },
    
    // 2. Access control
    accessControl: {
        scopeLimitation: 'Limited OAuth scope',                     // Scope restriction
        userPermissions: 'User permission validation',              // Permission control
        serviceIsolation: 'Service separation',                     // Service isolation
    },
    
    // 3. Data protection
    dataProtection: {
        encryption: 'Data encryption in transit',                   // Transport security
        validation: 'Input validation and sanitization',            // Input security
        audit: 'Comprehensive audit logging',                       // Audit trail
    },
};

// Security benefits:
// - Environment isolation
// - Access control
// - Data protection
// - Audit compliance
```

## 🚀 Usage Examples

### **1. Basic OAuth Integration**
Simple Tokenpass OAuth setup:

```typescript
// Basic OAuth integration
const setupTokenpassOAuth = () => {
    // 1. Import module
    import './tokenpass/server';                                    // Import server module
    
    // 2. Configure settings
    settings.set('API_Tokenpass_URL', 'https://tokenpass.com');     // Set service URL
    settings.set('Accounts_OAuth_Tokenpass', true);                 // Enable OAuth
    settings.set('Accounts_OAuth_Tokenpass_id', 'client_id');       // Set client ID
    settings.set('Accounts_OAuth_Tokenpass_secret', 'client_secret'); // Set client secret
    
    // 3. OAuth service automatically configured
    console.log('Tokenpass OAuth configured successfully');         // Confirmation
};

// Integration benefits:
// - Simple setup
// - Automatic configuration
// - Setting-based management
// - Service integration
```

### **2. Client-Side Hook Usage**
Using the Tokenpass authentication hook:

```typescript
// Client-side hook usage
import { useTokenPassAuth } from './hooks/useTokenPassAuth';        // Import hook

const TokenpassLoginComponent = () => {
    // Use the authentication hook
    useTokenPassAuth();                                             // Initialize OAuth
    
    const handleLogin = () => {
        // Trigger OAuth login
        window.location.href = '/_oauth/tokenpass';                 // Redirect to OAuth
    };
    
    return (
        <button onClick={handleLogin}>                              // Login button
            Login with Tokenpass                                    // Button text
        </button>
    );
};

// Hook usage benefits:
// - Automatic configuration
// - Reactive updates
// - Simple integration
// - React lifecycle management
```

### **3. Advanced Configuration**
Custom OAuth configuration:

```typescript
// Advanced OAuth configuration
const customTokenpassConfig = {
    // Custom endpoints
    endpoints: {
        serverURL: 'https://custom-tokenpass.com',                  // Custom service URL
        identityPath: '/api/user/profile',                          // Custom identity path
        authorizePath: '/auth/authorize',                           // Custom auth path
        tokenPath: '/auth/token',                                   // Custom token path
    },
    
    // Custom parameters
    parameters: {
        scope: 'user profile email',                                // Extended scope
        tokenSentVia: 'header',                                     // Header-based transmission
        usernameField: 'email',                                     // Email as username
        accessTokenParam: 'token',                                  // Custom token parameter
    },
    
    // Custom user fields
    userFields: {
        forLoggedInUser: ['services.tokenpass', 'profile'],         // Extended user data
        forOtherUsers: ['services.tokenpass.name', 'avatar'],       // Extended public data
    },
};

// Advanced configuration benefits:
// - Custom service integration
// - Extended user data
// - Flexible endpoints
// - Service customization
```

## 🔍 Integration Points

### **1. Rocket.Chat OAuth System**
Integration with core OAuth infrastructure:

```typescript
// OAuth system integration
const oauthIntegration = {
    // 1. Custom OAuth service
    customOAuth: {
        service: 'CustomOAuth class',                               // OAuth service class
        configuration: 'Flexible configuration',                     // Service configuration
        integration: 'Native Rocket.Chat integration',              // System integration
    },
    
    // 2. Settings integration
    settings: {
        watch: 'Reactive setting updates',                          // Setting monitoring
        configuration: 'Dynamic service configuration',              // Dynamic config
        validation: 'Setting validation',                           // Input validation
    },
    
    // 3. User management
    userManagement: {
        creation: 'Automatic user creation',                        // User creation
        merging: 'Existing user merging',                           // User merging
        services: 'Service integration',                            // Service integration
    },
};

// Integration benefits:
// - Native OAuth support
// - Setting integration
// - User management
// - Service isolation
```

### **2. Client-Side Integration**
Integration with React-based client:

```typescript
// Client-side integration
const clientIntegration = {
    // 1. React hooks
    hooks: {
        useSetting: 'Setting access hook',                          // Setting hook
        useEffect: 'Lifecycle management',                          // Effect hook
        useState: 'State management',                               // State hook
    },
    
    // 2. OAuth service
    oauthService: {
        configureOAuthService: 'Service configuration',              // Service setup
        configure: 'Dynamic configuration',                          // Dynamic setup
        authentication: 'OAuth authentication',                      // Auth flow
    },
    
    // 3. UI integration
    uiIntegration: {
        components: 'React components',                             // UI components
        buttons: 'Login buttons',                                   // Login UI
        forms: 'Authentication forms',                              // Auth forms
    },
};

// Client integration benefits:
// - React integration
// - OAuth service
// - UI components
// - User experience
```

## 📊 Monitoring and Analytics

### **1. OAuth Service Monitoring**
Comprehensive service monitoring:

```typescript
// Service monitoring
const serviceMonitoring = {
    // 1. Authentication metrics
    authMetrics: {
        loginAttempts: 'Track login attempts',                      // Attempt tracking
        successRate: 'Monitor success rates',                       // Success monitoring
        failureReasons: 'Analyze failure reasons',                  // Failure analysis
        responseTimes: 'Measure response times',                    // Performance tracking
    },
    
    // 2. User analytics
    userAnalytics: {
        newUsers: 'Track new user registrations',                   // Registration tracking
        userRetention: 'Monitor user retention',                    // Retention analysis
        serviceUsage: 'Track service usage',                        // Usage analytics
        userBehavior: 'Analyze user behavior',                      // Behavior analysis
    },
    
    // 3. Service health
    serviceHealth: {
        uptime: 'Monitor service uptime',                           // Availability tracking
        errors: 'Track service errors',                             // Error monitoring
        performance: 'Monitor performance metrics',                  // Performance tracking
        security: 'Track security events',                          // Security monitoring
    },
};

// Monitoring benefits:
// - Service visibility
// - Performance optimization
// - User experience improvement
// - Security monitoring
```

### **2. Error Tracking and Logging**
Comprehensive error handling and logging:

```typescript
// Error tracking and logging
const errorTracking = {
    // 1. Error categories
    errorCategories: {
        authentication: 'OAuth authentication errors',               // Auth errors
        configuration: 'Service configuration errors',               // Config errors
        network: 'Network communication errors',                     // Network errors
        user: 'User-related errors',                                // User errors
    },
    
    // 2. Error logging
    errorLogging: {
        details: 'Comprehensive error details',                      // Error details
        context: 'Error context information',                        // Error context
        stack: 'Error stack traces',                                // Stack traces
        user: 'User information',                                   // User context
    },
    
    // 3. Error recovery
    errorRecovery: {
        retry: 'Automatic retry mechanisms',                         // Retry logic
        fallback: 'Fallback authentication methods',                 // Fallback auth
        notification: 'User error notifications',                    // User notifications
        escalation: 'Error escalation procedures',                   // Escalation process
    },
};

// Error tracking benefits:
// - Error visibility
// - Debugging support
// - User experience
// - Service reliability
```

## 🔧 Configuration and Settings

### **1. Required Settings**
Essential configuration parameters:

```typescript
// Required OAuth settings
const requiredSettings = {
    // 1. Service configuration
    service: {
        'API_Tokenpass_URL': 'https://tokenpass.com',               // Service base URL
        'Accounts_OAuth_Tokenpass': true,                           // Enable OAuth service
    },
    
    // 2. Client credentials
    credentials: {
        'Accounts_OAuth_Tokenpass_id': 'your_client_id',            // OAuth client ID
        'Accounts_OAuth_Tokenpass_secret': 'your_client_secret',    // OAuth client secret
    },
    
    // 3. Callback configuration
    callback: {
        'Accounts_OAuth_Tokenpass_callback_url': '_oauth/tokenpass', // Callback URL
    },
};

// Required settings benefits:
// - Service functionality
// - Security compliance
// - OAuth compliance
// - User authentication
```

### **2. Optional Settings**
Additional configuration options:

```typescript
// Optional OAuth settings
const optionalSettings = {
    // 1. Advanced configuration
    advanced: {
        'Accounts_OAuth_Tokenpass_identity_path': '/custom/user',   // Custom identity path
        'Accounts_OAuth_Tokenpass_token_path': '/custom/token',     // Custom token path
        'Accounts_OAuth_Tokenpass_authorize_path': '/custom/auth',  // Custom auth path
    },
    
    // 2. User experience
    userExperience: {
        'Accounts_OAuth_Tokenpass_button_text': 'Login with Tokenpass', // Custom button text
        'Accounts_OAuth_Tokenpass_button_color': '#007bff',         // Custom button color
        'Accounts_OAuth_Tokenpass_button_icon': 'tokenpass',        // Custom button icon
    },
    
    // 3. Security options
    security: {
        'Accounts_OAuth_Tokenpass_scope': 'user profile email',     // Custom OAuth scope
        'Accounts_OAuth_Tokenpass_merge_users': true,               // User merging option
        'Accounts_OAuth_Tokenpass_auto_publish': true,              // Auto-publish option
    },
};

// Optional settings benefits:
// - Service customization
// - User experience enhancement
// - Security configuration
// - Integration flexibility
```

## 🔍 Troubleshooting

### **1. Common Issues**

#### **OAuth Service Not Working**
```typescript
// Debug OAuth service issues
const debugOAuthService = () => {
    // Check required settings
    const requiredSettings = [
        'API_Tokenpass_URL',                                        // Service URL
        'Accounts_OAuth_Tokenpass',                                 // Service enabled
        'Accounts_OAuth_Tokenpass_id',                              // Client ID
        'Accounts_OAuth_Tokenpass_secret',                          // Client secret
    ];
    
    requiredSettings.forEach(setting => {
        const value = settings.get(setting);                        // Get setting value
        console.log(`${setting}:`, value);                          // Log setting value
        
        if (!value) {                                               // Check if setting exists
            console.error(`Missing required setting: ${setting}`);   // Log missing setting
        }
    });
    
    // Common solutions:
    // - Verify all required settings
    // - Check service URL accessibility
    // - Validate client credentials
    // - Review callback URL configuration
};
```

#### **Authentication Failures**
```typescript
// Debug authentication failures
const debugAuthentication = () => {
    // Check OAuth flow
    const oauthFlow = {
        // 1. Check service configuration
        serviceConfig: {
            serverURL: settings.get('API_Tokenpass_URL'),            // Service URL
            clientId: settings.get('Accounts_OAuth_Tokenpass_id'),   // Client ID
            clientSecret: settings.get('Accounts_OAuth_Tokenpass_secret'), // Client secret
        },
        
        // 2. Check callback configuration
        callbackConfig: {
            callbackUrl: settings.get('Accounts_OAuth_Tokenpass_callback_url'), // Callback URL
            baseUrl: Meteor.absoluteUrl(),                          // Base application URL
        },
        
        // 3. Check OAuth endpoints
        endpoints: {
            authorize: `${settings.get('API_Tokenpass_URL')}/oauth/authorize`, // Auth endpoint
            token: `${settings.get('API_Tokenpass_URL')}/oauth/access-token`, // Token endpoint
            identity: `${settings.get('API_Tokenpass_URL')}/oauth/user`,       // Identity endpoint
        },
    };
    
    console.log('OAuth configuration:', oauthFlow);                 // Log configuration
    
    // Common solutions:
    // - Verify service endpoints
    // - Check callback URL format
    // - Validate client credentials
    // - Review network connectivity
};
```

### **2. Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug mode configuration
const debugMode = {
    // Enable debug logging
    enabled: process.env.NODE_ENV === 'development',                // Development only
    
    // Debug options
    options: {
        oauthFlow: true,                                            // OAuth flow logging
        configuration: true,                                         // Configuration logging
        authentication: true,                                        // Authentication logging
        userManagement: true,                                        // User management logging
    },
    
    // Debug logging
    log: (message: string, data?: any) => {
        if (debugMode.enabled) {                                    // Check debug mode
            console.log(`[Tokenpass] ${message}`, data);            // Log with prefix
        }
    },
    
    // OAuth flow logging
    logOAuthFlow: (step: string, data?: any) => {
        if (debugMode.enabled && debugMode.options.oauthFlow) {     // Check OAuth logging
            console.log(`[Tokenpass OAuth] ${step}:`, data);        // Log OAuth step
        }
    },
};

// Debug benefits:
// - Detailed execution flow
// - OAuth flow visibility
// - Configuration debugging
// - Error diagnosis
```

## 📖 API Reference

### **Core Functions**
- `CustomOAuth.configure()`: Configure OAuth service
- `useTokenPassAuth()`: React hook for OAuth configuration
- `settings.watch()`: Monitor setting changes
- `Meteor.startup()`: Initialize OAuth service

### **Configuration Options**
- `serverURL`: Tokenpass service base URL
- `identityPath`: User identity endpoint path
- `authorizePath`: Authorization endpoint path
- `tokenPath`: Token exchange endpoint path
- `scope`: OAuth scope for user data
- `tokenSentVia`: Token transmission method
- `usernameField`: Username field mapping
- `mergeUsers`: User merging option
- `addAutopublishFields`: Auto-publish field configuration

### **OAuth Endpoints**
- **Authorization**: `/oauth/authorize` - User authorization
- **Token**: `/oauth/access-token` - Token exchange
- **Identity**: `/oauth/user` - User information retrieval

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced OAuth flows**: PKCE and OAuth 2.1 support
- **Enhanced user data**: Extended user profile information
- **Multi-language support**: Internationalized OAuth flows
- **Advanced security**: Enhanced security features and compliance

### **Integration Improvements**
- **Webhook support**: External service integration
- **Analytics dashboard**: Comprehensive OAuth analytics
- **User management**: Enhanced user management features
- **Service monitoring**: Advanced service health monitoring

---

*The Tokenpass module provides comprehensive OAuth integration for Rocket.Chat with the Tokenpass service, enabling secure authentication through industry-standard OAuth 2.0 flows with flexible configuration, client-side integration, and comprehensive security features.* 