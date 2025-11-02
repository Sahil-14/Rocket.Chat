# Google OAuth Module - OAuth Authentication Integration

## Overview
The `google-oauth/` module provides Google OAuth integration for Rocket.Chat, enabling users to authenticate using their Google accounts. This module includes mobile OAuth support, custom redirect handling, and enhanced security features for seamless Google authentication across web and mobile platforms.

## 🏗️ Architecture

### Core Components

#### 1. **Main Entry Point** (`server/index.js`)
The module entry point that initializes Google OAuth with mobile support:

```javascript
// Google OAuth module initialization with mobile support
Meteor.startup(() => {
    const appRedirectUrl = 'rocketchat://auth';                 // Mobile app redirect URL
    
    // Enhanced OAuth response rendering for mobile compatibility
    const renderEndOfLoginResponse = async (options) => {
        const escape = (s) => {                                 // HTML escaping function for security
            if (!s) {
                return s;                                       // Return as-is if empty
            }
            
            return s
                .replace(/&/g, '&amp;')                         // Escape ampersands
                .replace(/</g, '&lt;')                          // Escape less than
                .replace(/>/g, '&gt;')                          // Escape greater than
                .replace(/\'/g, '&quot;')                       // Escape single quotes
                .replace(/\'/g, '&#x27;')                       // Escape apostrophes
                .replace(/\//g, '&#x2F;');                      // Escape forward slashes
        };
        
        // Configuration object for OAuth response
        const config = {
            setCredentialToken: !!options.setCredentialToken,   // Boolean flag for token setting
            credentialToken: escape(options.credentialToken),   // Escaped credential token
            credentialSecret: escape(options.credentialSecret), // Escaped credential secret
            storagePrefix: escape(OAuth._storageTokenPrefix),   // Escaped storage prefix
            redirectUrl: escape(options.redirectUrl),           // Escaped redirect URL
            isCordova: Boolean(options.isCordova),              // Cordova/mobile flag
        };
        
        let template;
        // Select template based on login style
        if (options.loginStyle === 'popup') {                   // Popup login style
            template = await OAuth._endOfPopupResponseTemplate();
        } else if (options.loginStyle === 'redirect') {         // Redirect login style
            template = await OAuth._endOfRedirectResponseTemplate();
        } else {
            throw new Error(`invalid loginStyle: ${options.loginStyle}`); // Invalid login style error
        }
        
        // Replace template placeholders with configuration
        const result = template
            .replace(/##CONFIG##/, JSON.stringify(config))      // Insert configuration JSON
            .replace(/##ROOT_URL_PATH_PREFIX##/, __meteor_runtime_config__.ROOT_URL_PATH_PREFIX); // Insert path prefix
        
        return `<!DOCTYPE html>\n${result}`;                    // Return complete HTML response
    };
```

#### 2. **OAuth Response Handler**
Custom OAuth response handling with mobile app support:

```javascript
// Custom OAuth response handler for enhanced mobile support
OAuth._endOfLoginResponse = async (res, details) => {
    res.writeHead(200, { 'Content-Type': 'text/html' });      // Set response headers
    let redirectUrl;
    
    if (details.loginStyle === 'redirect') {                    // Handle redirect login style
        redirectUrl = OAuth._stateFromQuery(details.query).redirectUrl; // Extract redirect URL from query
        const appHost = Meteor.absoluteUrl();                   // Get app host URL
        
        // Check if redirect is to mobile app
        if (redirectUrl.startsWith(appRedirectUrl)) {
            redirectUrl = `${appRedirectUrl}?host=${appHost}&type=oauth`; // Build mobile redirect URL
            
            if (details.error) {                                // Handle OAuth errors
                const error = encodeURIComponent(details.error.toString()); // Encode error message
                redirectUrl = `${redirectUrl}&error=${error}`;   // Add error to redirect URL
            }
            
            if (details.credentials) {                          // Handle successful credentials
                const { token, secret } = details.credentials;  // Extract token and secret
                redirectUrl = `${redirectUrl}&credentialToken=${token}&credentialSecret=${secret}`; // Add credentials to URL
            }
        } else if (!Meteor.settings?.packages?.oauth?.disableCheckRedirectUrlOrigin && 
                   OAuth._checkRedirectUrlOrigin(redirectUrl)) { // Check redirect URL origin
            details.error = `redirectUrl (${redirectUrl}) is not on the same host as the app (${appHost})`; // Set origin error
            redirectUrl = appHost;                               // Redirect to app host on error
        }
    }
    
    const isCordova = OAuth._isCordovaFromQuery(details.query); // Check if request is from Cordova
    
    if (details.error) {                                        // Handle OAuth errors
        res.end(
            await renderEndOfLoginResponse({                     // Render error response
                loginStyle: details.loginStyle,                  // Login style
                setCredentialToken: false,                       // Don't set credential token
                redirectUrl,                                     // Redirect URL
                isCordova,                                       // Cordova flag
            }),
            'utf-8',                                            // UTF-8 encoding
        );
        return;
    }
    
    // Handle successful OAuth authentication
    // Report credentials back to parent window for DDP login
    res.end(
        await renderEndOfLoginResponse({                         // Render success response
            loginStyle: details.loginStyle,                      // Login style
            setCredentialToken: true,                            // Set credential token
            credentialToken: details.credentials.token,          // Credential token
            credentialSecret: details.credentials.secret,        // Credential secret
            redirectUrl,                                         // Redirect URL
            isCordova,                                           // Cordova flag
        }),
        'utf-8',                                                // UTF-8 encoding
    );
};
```

## 🔄 OAuth Workflow

### **Web Authentication Flow**
1. **User Initiation**: User clicks Google login button
2. **OAuth Redirect**: Redirect to Google OAuth service
3. **Google Authentication**: User authenticates with Google
4. **Callback Handling**: Google redirects back with authorization code
5. **Token Exchange**: Server exchanges code for access token
6. **User Creation**: Create or link user account
7. **Session Establishment**: Establish user session

### **Mobile Authentication Flow**
1. **App Initiation**: Mobile app initiates OAuth flow
2. **WebView Authentication**: Open Google OAuth in WebView
3. **Custom Redirect**: Redirect to custom app scheme
4. **Credential Extraction**: Extract tokens from redirect URL
5. **DDP Authentication**: Authenticate over DDP using tokens
6. **Session Sync**: Synchronize session with mobile app

## 🔧 Core Functionality

### **HTML Escaping**
Security-focused HTML escaping for OAuth responses:

```javascript
// HTML escaping function for security
const escape = (s) => {
    if (!s) {
        return s;                                               // Return as-is if empty
    }
    
    return s
        .replace(/&/g, '&amp;')                                 // Escape ampersands to prevent HTML injection
        .replace(/</g, '&lt;')                                  // Escape less than to prevent tag injection
        .replace(/>/g, '&gt;')                                  // Escape greater than to prevent tag injection
        .replace(/\'/g, '&quot;')                               // Escape single quotes to prevent attribute injection
        .replace(/\'/g, '&#x27;')                               // Escape apostrophes for consistency
        .replace(/\//g, '&#x2F;');                              // Escape forward slashes to prevent script injection
};

// Security benefits:
// - Prevents XSS attacks
// - Ensures safe HTML output
// - Protects against injection attacks
// - Maintains OAuth security
```

### **Template Processing**
Dynamic template processing for OAuth responses:

```javascript
// Template processing with configuration injection
const result = template
    .replace(/##CONFIG##/, JSON.stringify(config))              // Inject configuration object
    .replace(/##ROOT_URL_PATH_PREFIX##/, __meteor_runtime_config__.ROOT_URL_PATH_PREFIX); // Inject path prefix

// Template processing benefits:
// - Dynamic content generation
// - Configuration-driven responses
// - Flexible OAuth handling
// - Environment-specific customization
```

### **Mobile App Support**
Enhanced mobile app authentication support:

```javascript
// Mobile app redirect URL handling
if (redirectUrl.startsWith(appRedirectUrl)) {
    redirectUrl = `${appRedirectUrl}?host=${appHost}&type=oauth`; // Build mobile redirect URL
    
    if (details.error) {                                        // Handle OAuth errors in mobile
        const error = encodeURIComponent(details.error.toString()); // Encode error for URL safety
        redirectUrl = `${redirectUrl}&error=${error}`;           // Add error to mobile redirect
    }
    
    if (details.credentials) {                                  // Handle successful authentication
        const { token, secret } = details.credentials;          // Extract OAuth credentials
        redirectUrl = `${redirectUrl}&credentialToken=${token}&credentialSecret=${secret}`; // Add credentials to mobile redirect
    }
}

// Mobile support benefits:
// - Native app integration
// - Seamless authentication flow
// - Secure credential transfer
// - Enhanced user experience
```

## 🔐 Security Features

### **Redirect URL Validation**
Comprehensive redirect URL security validation:

```javascript
// Redirect URL origin validation
if (!Meteor.settings?.packages?.oauth?.disableCheckRedirectUrlOrigin && 
    OAuth._checkRedirectUrlOrigin(redirectUrl)) {               // Check if origin validation is enabled
    
    details.error = `redirectUrl (${redirectUrl}) is not on the same host as the app (${appHost})`; // Set origin error
    redirectUrl = appHost;                                       // Redirect to app host for security
}

// Security benefits:
// - Prevents open redirect attacks
// - Ensures same-origin policy compliance
// - Protects against phishing attacks
// - Maintains OAuth security standards
```

### **Credential Protection**
Secure credential handling and transfer:

```javascript
// Secure credential configuration
const config = {
    setCredentialToken: !!options.setCredentialToken,           // Boolean flag for token setting
    credentialToken: escape(options.credentialToken),           // Escaped credential token
    credentialSecret: escape(options.credentialSecret),         // Escaped credential secret
    storagePrefix: escape(OAuth._storageTokenPrefix),           // Escaped storage prefix
    redirectUrl: escape(options.redirectUrl),                   // Escaped redirect URL
    isCordova: Boolean(options.isCordova),                      // Cordova/mobile flag
};

// Credential protection benefits:
// - HTML injection prevention
// - Secure token transmission
// - Protected credential storage
// - Enhanced OAuth security
```

## ⚙️ Configuration & Settings

### **OAuth Settings**
Configurable OAuth behavior through Meteor settings:

```javascript
// OAuth configuration options
const oauthSettings = {
    'packages.oauth.disableCheckRedirectUrlOrigin': false,      // Disable redirect URL origin checking
    'Google_Client_Id': 'your_google_client_id',               // Google OAuth client ID
    'Google_Client_Secret': 'your_google_client_secret',        // Google OAuth client secret
    'Google_Redirect_URL': 'https://yourdomain.com/_oauth/google', // Google OAuth redirect URL
};

// Configuration benefits:
// - Flexible OAuth setup
// - Environment-specific configuration
// - Security policy control
// - Custom redirect handling
```

### **Mobile App Configuration**
Mobile app specific OAuth configuration:

```javascript
// Mobile app OAuth configuration
const mobileConfig = {
    appRedirectUrl: 'rocketchat://auth',                        // Custom app scheme for redirects
    hostParameter: 'host',                                      // Host parameter name
    typeParameter: 'type',                                      // Type parameter name
    errorParameter: 'error',                                    // Error parameter name
    tokenParameter: 'credentialToken',                          // Token parameter name
    secretParameter: 'credentialSecret',                        // Secret parameter name
};
```

## 🚀 Usage Examples

### **Basic Google OAuth Setup**
```javascript
// Enable Google OAuth functionality
import './google-oauth';

// This automatically:
// - Initializes Google OAuth
// - Sets up mobile app support
// - Configures security features
// - Enables custom redirect handling
```

### **Mobile App Integration**
```javascript
// Mobile app OAuth configuration
const mobileOAuthConfig = {
    appScheme: 'rocketchat://auth',                             // Custom app scheme
    redirectHandling: 'custom',                                 // Custom redirect handling
    credentialTransfer: 'url',                                  // URL-based credential transfer
    securityValidation: true,                                   // Enable security validation
};

// This enables:
// - Native app authentication
// - Secure credential transfer
// - Custom redirect handling
// - Enhanced mobile experience
```

## 🔍 Error Handling

### **OAuth Error Management**
Comprehensive OAuth error handling:

```javascript
// OAuth error handling
if (details.error) {                                            // Check for OAuth errors
    res.end(
        await renderEndOfLoginResponse({                         // Render error response
            loginStyle: details.loginStyle,                      // Login style
            setCredentialToken: false,                           // Don't set credential token
            redirectUrl,                                         // Redirect URL
            isCordova,                                           // Cordova flag
        }),
        'utf-8',                                                // UTF-8 encoding
    );
    return;                                                     // Exit on error
}

// Error handling benefits:
// - Graceful error recovery
// - User-friendly error messages
// - Secure error handling
// - Consistent error responses
```

### **Validation Error Handling**
Input validation and security error handling:

```javascript
// Login style validation
if (options.loginStyle === 'popup') {                           // Popup login style
    template = await OAuth._endOfPopupResponseTemplate();
} else if (options.loginStyle === 'redirect') {                 // Redirect login style
    template = await OAuth._endOfRedirectResponseTemplate();
} else {
    throw new Error(`invalid loginStyle: ${options.loginStyle}`); // Throw error for invalid style
}

// Validation benefits:
// - Input sanitization
// - Security enforcement
// - Consistent error handling
// - Debug information
```

## 📚 Related Modules

### **Dependencies**
- **`oauth/`**: Meteor OAuth system
- **`meteor/`**: Meteor framework
- **`accounts-base/`**: Accounts system

### **Integration Points**
- **`authentication/`**: User authentication
- **`mobile/`**: Mobile app support
- **`api/`**: REST API endpoints
- **`settings/`**: Configuration management

## 🎯 Use Cases

### **Web Authentication**
- **Google login**: OAuth-based authentication
- **Account linking**: Link existing accounts
- **Single sign-on**: Seamless authentication
- **Security**: Enhanced login security

### **Mobile App Support**
- **Native authentication**: Mobile app OAuth
- **Custom redirects**: App-specific redirect handling
- **Credential transfer**: Secure token exchange
- **Enhanced UX**: Improved mobile experience

### **Enterprise Integration**
- **Google Workspace**: Enterprise Google accounts
- **SSO integration**: Single sign-on systems
- **Security compliance**: OAuth security standards
- **Custom branding**: Branded authentication flows

## 🔧 Troubleshooting

### **Common Issues**

#### **OAuth Configuration Errors**
```javascript
// Check OAuth configuration
if (!Meteor.settings?.packages?.oauth) {
    console.error('OAuth package configuration missing');
    // Common solutions:
    // - Verify OAuth package installation
    // - Check Meteor settings configuration
    // - Review Google OAuth app setup
    // - Validate redirect URLs
}
```

#### **Mobile Redirect Issues**
```javascript
// Debug mobile redirect handling
console.log('Mobile redirect configuration:', {
    appRedirectUrl,
    redirectUrl,
    isCordova,
    credentials: !!details.credentials,
});
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```javascript
// Enable debug logging
console.log('Google OAuth operation:', {
    loginStyle: details.loginStyle,
    redirectUrl: details.redirectUrl,
    isCordova: OAuth._isCordovaFromQuery(details.query),
    hasCredentials: !!details.credentials,
    hasError: !!details.error,
});
```

## 📖 API Reference

### **Core Functions**
- `renderEndOfLoginResponse(options)`: Render OAuth response HTML
- `OAuth._endOfLoginResponse(res, details)`: Handle OAuth responses
- `escape(s)`: HTML escape function for security

### **Configuration Options**
- `appRedirectUrl`: Mobile app redirect URL
- `disableCheckRedirectUrlOrigin`: Disable redirect origin checking
- `loginStyle`: OAuth login style (popup/redirect)

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced OAuth flows**: PKCE and OAuth 2.1 support
- **Enhanced mobile support**: Native app authentication
- **Security improvements**: Advanced security features
- **Performance optimization**: Response caching and optimization

---

*The Google OAuth module provides secure and flexible Google authentication for Rocket.Chat, with enhanced mobile app support and comprehensive security features for enterprise OAuth integration.* 