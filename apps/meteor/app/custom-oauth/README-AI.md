# Custom OAuth Module - OAuth Provider Integration

## Overview
The `custom-oauth/` module provides a flexible and extensible OAuth integration system for Rocket.Chat, enabling integration with custom OAuth providers and identity services. This module supports various OAuth flows, identity transformation, user mapping, and seamless authentication integration with external identity providers.

## 🏗️ Architecture

### Core Components

#### 1. **CustomOAuth Server Class** (`server/custom_oauth_server.js`)
The main server-side OAuth implementation that provides:
- **OAuth flow management**: Authorization code flow with token exchange
- **Identity retrieval**: User information fetching from OAuth providers
- **User mapping**: Flexible field mapping and transformation
- **Service registration**: Integration with Meteor's OAuth system
- **Access token management**: Token storage and refresh handling

```javascript
// Main CustomOAuth class for server-side OAuth integration
export class CustomOAuth {
    constructor(name, options) {
        logger.debug('Init CustomOAuth', name, options);        // Log initialization
        
        this.name = name;                                       // OAuth service name
        if (!Match.test(this.name, String)) {
            throw new Meteor.Error('CustomOAuth: Name is required and must be String'); // Validate name
        }
        
        if (Services[this.name]) {                              // Check if service already exists
            Services[this.name].configure(options);              // Reconfigure existing service
            return;
        }
        
        Services[this.name] = this;                             // Store service instance
        this.configure(options);                                // Configure service options
        
        this.userAgent = 'Meteor';                              // Set user agent
        if (Meteor.release) {
            this.userAgent += `/${Meteor.release}`;             // Add Meteor version
        }
        
        Accounts.oauth.registerService(this.name);              // Register with Meteor OAuth
        this.registerService();                                 // Register OAuth service
        this.addHookToProcessUser();                            // Add user processing hooks
        this.registerAccessTokenService(this.name, this.accessTokenParam); // Register token service
    }
}
```

#### 2. **OAuth Configuration System**
Flexible configuration for various OAuth providers:

```javascript
// OAuth service configuration with validation
configure(options) {
    if (!Match.test(options, Object)) {
        throw new Meteor.Error('CustomOAuth: Options is required and must be Object'); // Validate options
    }
    
    if (!Match.test(options.serverURL, String)) {
        throw new Meteor.Error('CustomOAuth: Options.serverURL is required and must be String'); // Validate server URL
    }
    
    // Set default values for optional parameters
    if (!Match.test(options.tokenPath, String)) {
        options.tokenPath = '/oauth/token';                     // Default token endpoint
    }
    
    if (!Match.test(options.identityPath, String)) {
        options.identityPath = '/me';                           // Default identity endpoint
    }
    
    if (!Match.test(options.accessTokenParam, String)) {
        options.accessTokenParam = 'access_token';              // Default token parameter
    }
    
    // Store configuration values
    this.serverURL = options.serverURL;                        // OAuth server base URL
    this.tokenPath = options.tokenPath;                        // Token exchange endpoint
    this.identityPath = options.identityPath;                  // User identity endpoint
    this.tokenSentVia = options.tokenSentVia;                  // How token is sent (header/body)
    this.identityTokenSentVia = options.identityTokenSentVia;  // How identity token is sent
    this.keyField = options.keyField;                          // User identifier field
    this.usernameField = (options.usernameField || '').trim(); // Username field mapping
    this.emailField = (options.emailField || '').trim();       // Email field mapping
    this.nameField = (options.nameField || '').trim();         // Display name field mapping
    this.avatarField = (options.avatarField || '').trim();     // Avatar URL field mapping
    this.mergeUsers = options.mergeUsers;                      // User merging behavior
    this.mergeUsersDistinctServices = options.mergeUsersDistinctServices; // Service-specific merging
    this.rolesClaim = options.rolesClaim || 'roles';           // Roles claim field
    this.accessTokenParam = options.accessTokenParam;          // Access token parameter name
    this.channelsAdmin = options.channelsAdmin || 'rocket.cat'; // Default admin user
    
    // Set identity token method (defaults to token method if not specified)
    if (this.identityTokenSentVia == null || this.identityTokenSentVia === 'default') {
        this.identityTokenSentVia = this.tokenSentVia;
    }
    
    // Build full URLs if relative paths provided
    if (!isURL(this.tokenPath)) {
        this.tokenPath = this.serverURL + this.tokenPath;      // Construct full token URL
    }
    
    if (!isURL(this.identityPath)) {
        this.identityPath = this.serverURL + this.identityPath; // Construct full identity URL
    }
}
```

#### 3. **Access Token Exchange**
Handles OAuth authorization code to access token conversion:

```javascript
// Exchange authorization code for access token
async getAccessToken(query) {
    const config = await ServiceConfiguration.configurations.findOneAsync({ service: this.name }); // Get OAuth config
    if (!config) {
        throw new Accounts.ConfigError();                       // Configuration not found
    }
    
    let response = undefined;
    
    // Prepare request headers
    const headers = {
        'Content-Type': 'application/x-www-form-urlencoded',    // Form-encoded request
        'User-Agent': this.userAgent,                          // Set user agent
        'Accept': 'application/json',                          // Expect JSON response
    };
    
    // Prepare request parameters
    const params = new URLSearchParams({
        code: query.code,                                       // Authorization code from OAuth provider
        redirect_uri: OAuth._redirectUri(this.name, config),    // OAuth redirect URI
        grant_type: 'authorization_code',                       // OAuth grant type
        state: query.state,                                     // OAuth state parameter
    });
    
    // Handle client authentication (header vs body)
    if (this.tokenSentVia === 'header') {
        const b64 = Buffer.from(`${config.clientId}:${OAuth.openSecret(config.secret)}`).toString('base64'); // Base64 encode credentials
        headers.Authorization = `Basic ${b64}`;                 // Set Authorization header
    } else {
        params.append('client_secret', config.secret);          // Add client secret to body
        params.append('client_id', config.clientId);            // Add client ID to body
    }
    
    try {
        // Make token exchange request
        const request = await fetch(`${this.tokenPath}`, {
            method: 'POST',
            headers,
            body: params,
        });
        
        if (!request.ok) {
            throw new Error(request.statusText);                // Handle HTTP errors
        }
        
        response = await request.json();                        // Parse JSON response
    } catch (err) {
        const error = new Error(`Failed to complete OAuth handshake with ${this.name} at ${this.tokenPath}. ${err.message}`);
        throw _.extend(error, { response: err.response });      // Enhanced error with response
    }
    
    if (response.error) {
        throw new Error(`Failed to complete OAuth handshake with ${this.name} at ${this.tokenPath}. ${response.error}`); // Handle OAuth errors
    } else {
        return response;                                        // Return successful response
    }
}
```

#### 4. **Identity Retrieval System**
Fetches user information from OAuth providers:

```javascript
// Retrieve user identity from OAuth provider
async getIdentity(accessToken) {
    const params = {};                                          // Query parameters
    const headers = {
        'User-Agent': this.userAgent,                          // Set user agent
        'Accept': 'application/json',                          // Expect JSON response
    };
    
    // Handle token transmission method
    if (this.identityTokenSentVia === 'header') {
        headers.Authorization = `Bearer ${accessToken}`;        // Send token in Authorization header
    } else {
        params[this.accessTokenParam] = accessToken;            // Send token as query parameter
    }
    
    try {
        // Make identity request
        const request = await fetch(`${this.identityPath}`, { 
            method: 'GET', 
            headers, 
            params 
        });
        
        if (!request.ok) {
            throw new Error(request.statusText);                // Handle HTTP errors
        }
        
        const response = await request.json();                  // Parse JSON response
        
        logger.debug({ msg: 'Identity response', response });   // Log response for debugging
        
        return this.normalizeIdentity(response);                // Normalize and return identity
    } catch (err) {
        const error = new Error(`Failed to fetch identity from ${this.name} at ${this.identityPath}. ${err.message}`);
        throw _.extend(error, { response: err.response });      // Enhanced error with response
    }
}
```

## 🔄 OAuth Workflow

### 1. **OAuth Service Registration**
```javascript
// Register OAuth service with Meteor
registerService() {
    const self = this;
    OAuth.registerService(this.name, 2, null, async (query) => {
        const response = await self.getAccessToken(query);      // Exchange code for token
        const identity = await self.getIdentity(response.access_token, query); // Get user identity
        
        const serviceData = {
            _OAuthCustom: true,                                 // Mark as custom OAuth
            serverURL: self.serverURL,                          // Store server URL
            accessToken: response.access_token,                  // Store access token
            expiresAt: response.expires_at,                     // Store expiration time
            refreshToken: response.refresh_token,                // Store refresh token
        };
        
        return {
            serviceData,                                         // Return service data
            options: {                                           // Return user options
                profile: {                                       // User profile information
                    name: self.getName(identity),                // User's display name
                    email: self.getEmail(identity),              // User's email address
                    avatar: self.getAvatarUrl(identity),         // User's avatar URL
                }
            }
        };
    });
}
```

### 2. **User Processing Hooks**
```javascript
// Add hooks for user processing
addHookToProcessUser() {
    const self = this;
    
    // Hook for processing users from external services
    callbacks.add('beforeValidateNewUser', (user) => {
        if (user.services && user.services[self.name]) {        // Check if user has this OAuth service
            const serviceData = user.services[self.name];        // Get service data
            
            // Set user fields from OAuth data
            if (self.usernameField && serviceData[self.usernameField]) {
                user.username = serviceData[self.usernameField]; // Set username from OAuth
            }
            
            if (self.emailField && serviceData[self.emailField]) {
                user.email = serviceData[self.emailField];       // Set email from OAuth
            }
            
            if (self.nameField && serviceData[self.nameField]) {
                user.name = serviceData[self.nameField];         // Set display name from OAuth
            }
            
            if (self.avatarField && serviceData[self.avatarField]) {
                user.avatar = serviceData[self.avatarField];     // Set avatar from OAuth
            }
        }
        
        return user;                                             // Return processed user
    });
}
```

### 3. **Identity Normalization**
```javascript
// Normalize identity data from various providers
normalizeIdentity(identity) {
    // Apply identity normalizers for common provider formats
    Object.keys(normalizers).forEach((key) => {
        if (normalizers[key]) {
            identity = normalizers[key](identity);               // Apply normalizer
        }
    });
    
    // Rename invalid properties
    identity = renameInvalidProperties(identity);                // Clean up property names
    
    return identity;                                             // Return normalized identity
}
```

## 🔧 Configuration Options

### **Required Configuration**
Essential OAuth provider settings:

```javascript
// Required OAuth configuration
const requiredConfig = {
    serverURL: 'https://oauth.example.com',                     // OAuth server base URL
    tokenPath: '/oauth/token',                                  // Token exchange endpoint
    identityPath: '/me',                                        // User identity endpoint
    clientId: 'your_client_id',                                 // OAuth client ID
    clientSecret: 'your_client_secret',                         // OAuth client secret
};
```

### **Optional Configuration**
Advanced OAuth customization options:

```javascript
// Optional OAuth configuration
const optionalConfig = {
    tokenSentVia: 'header',                                     // How to send client credentials
    identityTokenSentVia: 'header',                             // How to send access token
    keyField: 'id',                                             // User identifier field
    usernameField: 'username',                                  // Username field mapping
    emailField: 'email',                                        // Email field mapping
    nameField: 'name',                                          // Display name field mapping
    avatarField: 'avatar_url',                                  // Avatar URL field mapping
    mergeUsers: true,                                           // Enable user merging
    mergeUsersDistinctServices: false,                          // Service-specific merging
    rolesClaim: 'roles',                                        // Roles claim field
    accessTokenParam: 'access_token',                           // Access token parameter
    channelsAdmin: 'rocket.cat',                                // Default admin user
    addAutopublishFields: {                                     // Auto-publish additional fields
        'profile.name': 1,
        'profile.email': 1,
    },
};
```

### **Field Mapping Examples**
Common field mapping configurations:

```javascript
// GitHub OAuth configuration
const githubConfig = {
    serverURL: 'https://github.com',
    tokenPath: '/login/oauth/access_token',
    identityPath: '/user',
    usernameField: 'login',                                     // GitHub uses 'login' for username
    emailField: 'email',                                        // GitHub email field
    nameField: 'name',                                          // GitHub display name
    avatarField: 'avatar_url',                                  // GitHub avatar URL
};

// GitLab OAuth configuration
const gitlabConfig = {
    serverURL: 'https://gitlab.com',
    tokenPath: '/oauth/token',
    identityPath: '/api/v4/user',
    usernameField: 'username',                                  // GitLab username field
    emailField: 'email',                                        // GitLab email field
    nameField: 'name',                                          // GitLab display name
    avatarField: 'avatar_url',                                  // GitLab avatar URL
};

// Custom OAuth provider configuration
const customConfig = {
    serverURL: 'https://auth.company.com',
    tokenPath: '/oauth2/token',
    identityPath: '/api/user/profile',
    usernameField: 'user_id',                                   // Custom user ID field
    emailField: 'email_address',                                // Custom email field
    nameField: 'full_name',                                     // Custom name field
    avatarField: 'profile_picture',                             // Custom avatar field
};
```

## 🔄 Identity Transformation

### **Built-in Normalizers**
Pre-built identity transformers for common providers:

```javascript
// Built-in identity normalizers
export const normalizers = {
    // Fix for Reddit API response format
    redit(identity) {
        if (identity.result) {
            return identity.result;                              // Extract result from Reddit response
        }
    },
    
    // Fix WordPress-like identities with 'ID' instead of 'id'
    wordpress(identity) {
        if (identity.ID && !identity.id) {
            identity.id = identity.ID;                           // Map ID to id
        }
    },
    
    // Fix Auth0-like identities with 'user_id' instead of 'id'
    user_id(identity) {
        if (identity.user_id && !identity.id) {
            identity.id = identity.user_id;                      // Map user_id to id
        }
    },
    
    // Fix Dataporten nested user structure
    dataporten(identity) {
        if (identity.user && identity.user.userid && !identity.id) {
            if (identity.user.userid_sec && identity.user.userid_sec[0]) {
                identity.id = identity.user.userid_sec[0];       // Use secure user ID
            } else {
                identity.id = identity.user.userid;              // Use regular user ID
            }
            identity.email = identity.user.email;                // Extract email
        }
    },
    
    // Fix Keycloak identities with 'sub' instead of 'id'
    keycloak(identity) {
        if (identity.sub && !identity.id) {
            identity.id = identity.sub;                          // Map sub to id
        }
    },
    
    // Fix OpenShift metadata structure
    openshift(identity) {
        if (!identity.id && identity.metadata && identity.metadata.uid) {
            identity.id = identity.metadata.uid;                 // Extract ID from metadata
            identity.name = identity.fullName;                   // Extract name from metadata
        }
    },
    
    // Fix Nextcloud OCS response format
    nextcloud(identity) {
        if (!identity.id && identity.ocs && identity.ocs.data && identity.ocs.data.id) {
            identity.id = identity.ocs.data.id;                  // Extract ID from OCS data
            identity.name = identity.ocs.data.displayname;       // Extract display name
            identity.email = identity.ocs.data.email;            // Extract email
        }
    },
};
```

### **Property Renaming**
Clean up invalid property names:

```javascript
// Rename invalid properties for MongoDB compatibility
export const renameInvalidProperties = (input) => {
    const output = {};
    
    Object.keys(input).forEach((key) => {
        let value = input[key];
        
        // Recursively process nested objects
        if (value !== null && typeof value === 'object') {
            value = renameInvalidProperties(value);
        }
        
        // Rename invalid properties
        if (key.indexOf('$') === 0) {
            output[`_${key}`] = value;                          // Prefix MongoDB operators
        } else if (key.indexOf('.') !== -1) {
            output[key.replace(/\./g, '_')] = value;            // Replace dots with underscores
        } else {
            output[key] = value;                                // Keep valid properties
        }
    });
    
    return output;
};
```

### **Template-based Transformation**
Dynamic field extraction using templates:

```javascript
// Template-based field extraction
export const fromTemplate = (template, data) => {
    if (typeof template === 'string') {
        return template.replace(/\{([^}]+)\}/g, (match, key) => {
            return getNestedValue(key, data) || match;           // Extract nested values
        });
    }
    
    if (typeof template === 'function') {
        return template(data);                                   // Execute function template
    }
    
    return template;                                             // Return template as-is
};

// Nested value extraction
export const getNestedValue = (propertyPath, source) =>
    propertyPath.split('.').reduce((prev, curr) => (prev ? prev[curr] : undefined), source);

// Regex-based extraction
export const getRegexpMatch = (formula, data) => {
    if (typeof formula === 'string') {
        const regex = new RegExp(formula, 'i');                  // Case-insensitive regex
        const match = data.match(regex);                         // Apply regex to data
        
        if (match) {
            return match[1];                                     // Return first capture group
        }
    }
    
    return data;                                                 // Return original data if no match
};
```

## 🚀 Usage Examples

### **Basic OAuth Integration**
```javascript
// Basic OAuth service setup
import { CustomOAuth } from './custom_oauth_server';

// Create OAuth service
const oauthService = new CustomOAuth('example', {
    serverURL: 'https://oauth.example.com',
    tokenPath: '/oauth/token',
    identityPath: '/user',
    clientId: 'your_client_id',
    clientSecret: 'your_client_secret',
});
```

### **Advanced OAuth Configuration**
```javascript
// Advanced OAuth service with custom field mapping
const advancedOAuth = new CustomOAuth('advanced', {
    serverURL: 'https://auth.company.com',
    tokenPath: '/oauth2/token',
    identityPath: '/api/user/profile',
    tokenSentVia: 'header',                                     // Send credentials in header
    identityTokenSentVia: 'header',                             // Send token in header
    usernameField: 'user_id',                                   // Custom username field
    emailField: 'email_address',                                // Custom email field
    nameField: 'full_name',                                     // Custom name field
    avatarField: 'profile_picture',                             // Custom avatar field
    mergeUsers: true,                                           // Enable user merging
    rolesClaim: 'user_roles',                                   // Custom roles field
    addAutopublishFields: {                                     // Auto-publish fields
        'profile.name': 1,
        'profile.email': 1,
        'profile.avatar': 1,
    },
});
```

### **Client-side OAuth Integration**
```typescript
// Client-side OAuth service configuration
import { CustomOAuth } from './CustomOAuth';

// Configure OAuth service on client
const clientOAuth = new CustomOAuth('example', {
    serverURL: 'https://oauth.example.com',
    authorizePath: '/oauth/authorize',
    scope: 'openid profile email',
    responseType: 'code',
});

// This automatically:
// - Registers login method (loginWithExample)
// - Configures OAuth flow
// - Handles credential requests
// - Integrates with 2FA system
```

## 🔐 Security Features

### **Client Authentication**
Secure client credential handling:

```javascript
// Secure client authentication
if (this.tokenSentVia === 'header') {
    const b64 = Buffer.from(`${config.clientId}:${OAuth.openSecret(config.secret)}`).toString('base64'); // Base64 encode credentials
    headers.Authorization = `Basic ${b64}`;                     // Set Authorization header
} else {
    params.append('client_secret', config.secret);              // Add to request body
    params.append('client_id', config.clientId);                // Add to request body
}

// Security benefits:
// - Header method prevents credentials in logs
// - Base64 encoding for HTTP Basic auth
// - Flexible authentication methods
// - Secure credential transmission
```

### **Token Security**
Secure access token handling:

```javascript
// Secure token transmission
if (this.identityTokenSentVia === 'header') {
    headers.Authorization = `Bearer ${accessToken}`;            // Bearer token in header
} else {
    params[this.accessTokenParam] = accessToken;                // Token as parameter
}

// Security features:
// - Bearer token authentication
// - Configurable token transmission
// - Secure token storage
// - Token expiration handling
```

### **User Validation**
Comprehensive user data validation:

```javascript
// User data validation
if (!Match.test(this.name, String)) {
    throw new Meteor.Error('CustomOAuth: Name is required and must be String'); // Validate service name
}

if (!Match.test(options.serverURL, String)) {
    throw new Meteor.Error('CustomOAuth: Options.serverURL is required and must be String'); // Validate server URL
}

// Validation ensures:
// - Required fields are present
// - Data types are correct
// - Configuration is valid
// - Security requirements are met
```

## 📊 Performance & Optimization

### **Service Caching**
Efficient service instance management:

```javascript
// Service instance caching
if (Services[this.name]) {
    Services[this.name].configure(options);                     // Reconfigure existing service
    return;                                                     // Return cached instance
}

Services[this.name] = this;                                     // Cache new service instance

// Benefits:
// - Prevents duplicate service registration
// - Enables service reconfiguration
// - Improves performance
// - Reduces memory usage
```

### **Async Processing**
Non-blocking OAuth operations:

```javascript
// Async OAuth flow
OAuth.registerService(this.name, 2, null, async (query) => {
    const response = await self.getAccessToken(query);          // Async token exchange
    const identity = await self.getIdentity(response.access_token, query); // Async identity fetch
    
    return { serviceData, options };                            // Return OAuth data
});

// Performance benefits:
// - Non-blocking operations
// - Concurrent request handling
// - Improved responsiveness
// - Better resource utilization
```

## 🔍 Error Handling

### **OAuth Error Handling**
Comprehensive error management:

```javascript
// OAuth error handling
try {
    const request = await fetch(`${this.tokenPath}`, {          // Make OAuth request
        method: 'POST',
        headers,
        body: params,
    });
    
    if (!request.ok) {
        throw new Error(request.statusText);                    // Handle HTTP errors
    }
    
    response = await request.json();                            // Parse response
} catch (err) {
    const error = new Error(`Failed to complete OAuth handshake with ${this.name} at ${this.tokenPath}. ${err.message}`);
    throw _.extend(error, { response: err.response });          // Enhanced error with context
}

// Error handling features:
// - HTTP status code checking
// - OAuth error response parsing
// - Enhanced error messages
// - Response context preservation
```

### **Configuration Error Handling**
Validate OAuth configuration:

```javascript
// Configuration validation
if (!config) {
    throw new Accounts.ConfigError();                           // Configuration not found
}

if (response.error) {
    throw new Error(`Failed to complete OAuth handshake with ${this.name} at ${this.tokenPath}. ${response.error}`); // OAuth error
}

// Validation ensures:
// - OAuth configuration exists
// - Required fields are present
// - Error responses are handled
// - User feedback is provided
```

## 📚 Related Modules

### **Dependencies**
- **`oauth/`**: Meteor OAuth system
- **`accounts-base/`**: Meteor accounts system
- **`service-configuration/`**: OAuth configuration storage
- **`callbacks/`**: User processing hooks

### **Integration Points**
- **`models/`**: User and OAuth data
- **`authentication/`**: Login system integration
- **`notifications/`**: User event notifications
- **`api/`**: REST API endpoints

## 🎯 Use Cases

### **Enterprise Integration**
- **Active Directory**: LDAP/AD integration
- **SAML providers**: Enterprise SSO
- **Custom identity**: Company-specific auth
- **Multi-tenant**: Organization-specific auth

### **Social Authentication**
- **Social platforms**: Facebook, Twitter, LinkedIn
- **Developer platforms**: GitHub, GitLab, Bitbucket
- **Cloud providers**: AWS, Google Cloud, Azure
- **Communication**: Slack, Discord, Teams

### **Custom Providers**
- **Legacy systems**: Custom authentication
- **API services**: Third-party integrations
- **Mobile apps**: Mobile authentication
- **IoT devices**: Device authentication

## 🔧 Troubleshooting

### **Common Issues**

#### **OAuth Configuration Errors**
```javascript
// Check OAuth configuration
const config = await ServiceConfiguration.configurations.findOneAsync({ service: this.name });
if (!config) {
    console.error('OAuth configuration not found for service:', this.name);
    throw new Accounts.ConfigError();
}

// Common solutions:
// - Verify OAuth app registration
// - Check client ID and secret
// - Validate redirect URIs
// - Review OAuth provider settings
```

#### **Token Exchange Failures**
```javascript
// Debug token exchange
logger.debug('Token exchange request:', {
    url: this.tokenPath,
    headers: headers,
    params: params.toString(),
});

// Common solutions:
// - Verify client credentials
// - Check redirect URI matching
// - Validate authorization code
// - Review OAuth provider logs
```

#### **Identity Retrieval Issues**
```javascript
// Debug identity retrieval
logger.debug('Identity request:', {
    url: this.identityPath,
    headers: headers,
    params: params,
});

// Common solutions:
// - Verify access token validity
// - Check identity endpoint URL
// - Validate token transmission method
// - Review OAuth provider response
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```javascript
// Enable debug logging
logger.debug('OAuth service initialization:', this.name, options);
logger.debug('Token exchange response:', response);
logger.debug('Identity response:', identity);
logger.debug('User processing:', user);
```

## 📖 API Reference

### **Core Methods**
- `constructor(name, options)`: Create OAuth service
- `configure(options)`: Configure service options
- `getAccessToken(query)`: Exchange code for token
- `getIdentity(accessToken)`: Retrieve user identity
- `registerService()`: Register with Meteor OAuth

### **Configuration Options**
- `serverURL`: OAuth server base URL
- `tokenPath`: Token exchange endpoint
- `identityPath`: User identity endpoint
- `tokenSentVia`: Client credential method
- `identityTokenSentVia`: Access token method

### **Field Mapping**
- `usernameField`: Username field mapping
- `emailField`: Email field mapping
- `nameField`: Display name field mapping
- `avatarField`: Avatar URL field mapping
- `rolesClaim`: Roles claim field

## 🚀 Future Enhancements

### **Planned Features**
- **OAuth 2.1 support**: Latest OAuth standards
- **PKCE support**: Proof Key for Code Exchange
- **Token refresh**: Automatic token renewal
- **Advanced mapping**: Complex field transformations

### **Security Improvements**
- **JWT validation**: JSON Web Token support
- **Scope validation**: OAuth scope enforcement
- **Rate limiting**: Request throttling
- **Audit logging**: Security event tracking

---

*The Custom OAuth module provides a powerful and flexible OAuth integration system for Rocket.Chat, enabling seamless authentication with external identity providers while maintaining security and performance standards.* 