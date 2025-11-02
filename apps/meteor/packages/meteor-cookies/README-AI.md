# Meteor Cookies Package - Rocket.Chat Meteor Package

## Overview

The `meteor-cookies` package is a sophisticated, isomorphic cookie management system designed for Meteor applications. It provides bulletproof cookie handling across server, client, browser, and Cordova environments. This package is essential for Rocket.Chat applications that need reliable cookie management for authentication, user preferences, and session data.

## What This Package Does

### Primary Purpose
- **Isomorphic Cookie Management**: Provides consistent cookie handling across client and server environments
- **Cross-Platform Support**: Works seamlessly in browsers, Cordova, and server environments
- **Secure Cookie Operations**: Implements secure cookie parsing, serialization, and validation
- **Advanced Cookie Features**: Supports complex data types, expiration, and domain management
- **RFC Compliance**: Follows RFC standards for cookie handling and security

### Key Features
- **Universal Compatibility**: Works on client, server, browser, and Cordova
- **Data Type Support**: Handles strings, objects, arrays, and complex data structures
- **Security Features**: Implements secure cookie parsing and validation
- **Performance Optimized**: Efficient cookie operations with minimal overhead
- **Error Handling**: Robust error handling and validation
- **Middleware Integration**: Server-side middleware for cookie processing

## How It Works

### Architecture Overview
```mermaid
graph TD
    A[Client Request] --> B[Cookie Parser]
    B --> C[Cookie Validation]
    C --> D[Cookie Storage]
    D --> E[Client Response]
    
    F[Server Request] --> G[Middleware Handler]
    G --> H[Cookie Processing]
    H --> I[Server Response]
    
    J[Data Types] --> K[Serialization]
    K --> L[Encoding]
    L --> M[Cookie String]
    
    N[Environment Detection] --> O[Platform Specific]
    O --> P[Client/Server Logic]
```

### Core Components

#### 1. Package Configuration (`package.js`)
- **Dependencies**: Uses `ecmascript`, `webapp`, and `fetch`
- **Universal Support**: Runs on both client and server
- **Main Module**: Loads `cookies.js` as the main entry point

#### 2. Core Implementation (`cookies.js`)
- **Cookie Parser**: RFC-compliant cookie parsing
- **Cookie Serializer**: Secure cookie serialization
- **Helper Functions**: Utility functions for data manipulation
- **Platform Detection**: Automatic environment detection

## Detailed Flow

### 1. Cookie Parsing Flow
```mermaid
sequenceDiagram
    participant Request as HTTP Request
    participant Parser as Cookie Parser
    participant Validator as Cookie Validator
    participant Storage as Cookie Storage
    participant Response as HTTP Response
    
    Request->>Parser: Cookie header
    Parser->>Validator: Parse cookies
    Validator->>Storage: Valid cookies
    Storage->>Response: Processed cookies
```

### 2. Cookie Serialization Flow
```mermaid
sequenceDiagram
    participant Data as Cookie Data
    participant Serializer as Cookie Serializer
    participant Encoder as Data Encoder
    participant Validator as Field Validator
    participant Output as Cookie String
    
    Data->>Serializer: Cookie name/value
    Serializer->>Encoder: Encode data
    Encoder->>Validator: Validate fields
    Validator->>Output: RFC-compliant string
```

### 3. Cross-Platform Flow
```mermaid
graph LR
    A[Environment Detection] --> B{Platform Type?}
    B -->|Client| C[Browser/Cordova Logic]
    B -->|Server| D[Server Logic]
    B -->|Universal| E[Shared Logic]
    
    C --> F[Client Cookie Operations]
    D --> G[Server Cookie Operations]
    E --> H[Common Cookie Logic]
```

## Core Implementation

### Package Configuration
```javascript
// Package.js configuration
Package.describe({
    name: 'ostrio:cookies',                    // Package identifier
    version: '2.7.2',                         // Package version
    summary: 'Isomorphic bulletproof Server, Client, Browser, and Cordova cookies', // Description
    git: 'https://github.com/veliovgroup/Meteor-Cookies', // Source repository
    documentation: 'README.md',                // Documentation file
});

Package.onUse((api) => {
    // Use ecmascript for modern JavaScript support on both client and server
    api.use('ecmascript', ['client', 'server']);
    
    // Use webapp for server-side web functionality
    api.use('webapp', 'server');
    
    // Use fetch for client-side HTTP requests
    api.use('fetch', 'client');
    
    // Set cookies.js as the main module for both client and server
    api.mainModule('cookies.js', ['client', 'server']);
});
```

### Environment Detection and Imports
```javascript
// Import Meteor core
import { Meteor } from 'meteor/meteor';

// Platform-specific imports
let fetch;
let WebApp;

if (Meteor.isServer) {
    // Server-side: Import WebApp for HTTP handling
    WebApp = require('meteor/webapp').WebApp;
} else {
    // Client-side: Import fetch for HTTP requests
    fetch = require('meteor/fetch').fetch;
}

// Utility constants
const NoOp = () => {};                        // No-operation function
const urlRE = /\/___cookie___\/set/;          // Cookie endpoint regex
const rootUrl = Meteor.isServer
    ? process.env.ROOT_URL                    // Server: environment variable
    : window.__meteor_runtime_config__.ROOT_URL || window.__meteor_runtime_config__.meteorEnv.ROOT_URL || false; // Client: runtime config
const mobileRootUrl = Meteor.isServer
    ? process.env.MOBILE_ROOT_URL             // Server: mobile URL
    : window.__meteor_runtime_config__.MOBILE_ROOT_URL || window.__meteor_runtime_config__.meteorEnv.MOBILE_ROOT_URL || false; // Client: mobile URL
```

### Helper Functions
```javascript
// Utility helper functions for data manipulation
const helpers = {
    // Check if value is undefined
    isUndefined(obj) {
        return obj === void 0;
    },
    
    // Check if value is an array
    isArray(obj) {
        return Array.isArray(obj);
    },
    
    // Clone objects and arrays safely
    clone(obj) {
        if (!this.isObject(obj)) return obj;
        return this.isArray(obj) ? obj.slice() : Object.assign({}, obj);
    },
};

// Dynamically create type checking functions
const _helpers = ['Number', 'Object', 'Function'];
for (let i = 0; i < _helpers.length; i++) {
    helpers['is' + _helpers[i]] = function (obj) {
        // Use Object.prototype.toString for reliable type checking
        return Object.prototype.toString.call(obj) === '[object ' + _helpers[i] + ']';
    };
}
```

### Cookie Parsing Implementation
```javascript
/**
 * Parse a cookie header string into an object
 * @param {String} str - Cookie header string
 * @param {Object} [options] - Parsing options
 * @return {Object} - Parsed cookies object
 */
const parse = (str, options) => {
    // Validate input type
    if (typeof str !== 'string') {
        throw new Meteor.Error(404, 'argument str must be a string');
    }
    
    const obj = {};                           // Result object
    const opt = options || {};                // Options with defaults
    let val, key, eqIndx;                    // Variables for parsing
    
    // Split cookie string by semicolons and process each pair
    str.split(pairSplitRegExp).forEach((pair) => {
        // Find equals sign to separate name and value
        eqIndx = pair.indexOf('=');
        if (eqIndx < 0) {
            return; // Skip invalid pairs
        }
        
        // Extract and decode cookie name
        key = pair.substr(0, eqIndx).trim();
        key = tryDecode(unescape(key), opt.decode || decode);
        
        // Extract and decode cookie value
        val = pair.substr(++eqIndx, pair.length).trim();
        if (val[0] === '"') {
            val = val.slice(1, -1); // Remove quotes
        }
        
        // Store cookie if not already present
        if (void 0 === obj[key]) {
            obj[key] = tryDecode(val, opt.decode || decode);
        }
    });
    
    return obj;
};

/**
 * Try to decode a string using a decoding function
 * @param {String} str - String to decode
 * @param {Function} d - Decoding function
 * @return {String} - Decoded string or original if decoding fails
 */
const tryDecode = (str, d) => {
    try {
        return d(str);
    } catch (e) {
        return str; // Return original string if decoding fails
    }
};
```

### Cookie Serialization Implementation
```javascript
/**
 * Serialize data into a cookie header string
 * @param {String} key - Cookie name
 * @param {Mixed} val - Cookie value
 * @param {Object} [options] - Cookie options
 * @return {Object} - { cookieString: String, sanitizedValue: Mixed }
 */
const serialize = (key, val, opt = {}) => {
    let name;
    
    // Validate and escape cookie name if necessary
    if (!fieldContentRegExp.test(key)) {
        name = escape(key);
    } else {
        name = key;
    }
    
    let sanitizedValue = val;
    let value = val;
    
    // Handle different data types
    if (!helpers.isUndefined(value)) {
        if (helpers.isObject(value) || helpers.isArray(value)) {
            // Serialize complex data types
            const stringified = antiCircular(value);
            value = encode(`JSON.parse(${stringified})`);
            sanitizedValue = JSON.parse(stringified);
        } else {
            // Handle primitive values
            value = encode(value);
            if (value && !fieldContentRegExp.test(value)) {
                value = escape(value);
            }
        }
    } else {
        value = '';
    }
    
    // Build cookie string with name=value
    const pairs = [`${name}=${value}`];
    
    // Add cookie options
    if (helpers.isNumber(opt.maxAge)) {
        pairs.push(`Max-Age=${opt.maxAge}`);
    }
    
    if (opt.domain) {
        pairs.push(`Domain=${opt.domain}`);
    }
    
    if (opt.path) {
        pairs.push(`Path=${opt.path}`);
    }
    
    if (opt.expires) {
        pairs.push(`Expires=${opt.expires.toUTCString()}`);
    }
    
    if (opt.httpOnly) {
        pairs.push('HttpOnly');
    }
    
    if (opt.secure) {
        pairs.push('Secure');
    }
    
    if (opt.sameSite) {
        pairs.push(`SameSite=${opt.sameSite}`);
    }
    
    // Join all parts with semicolon and space
    return {
        cookieString: pairs.join('; '),
        sanitizedValue: sanitizedValue
    };
};
```

### Anti-Circular Reference Function
```javascript
/**
 * Prevent circular references when serializing objects
 * @param {Object} _obj - Object to serialize
 * @return {String} - JSON string without circular references
 */
const antiCircular = (_obj) => {
    const object = helpers.clone(_obj);       // Clone object to avoid mutations
    const cache = new Map();                  // Track visited objects
    
    return JSON.stringify(object, (key, value) => {
        if (typeof value === 'object' && value !== null) {
            if (cache.get(value)) {
                return void 0; // Skip circular references
            }
            cache.set(value, true);           // Mark as visited
        }
        return value;
    });
};
```

### Main Cookies Class
```javascript
/**
 * Main Cookies class for managing cookies across platforms
 */
class __cookies {
    constructor(options = {}) {
        // Initialize with options
        this.runOnServer = options.runOnServer !== false;  // Default to true
        this.allowQueryStringCookies = options.allowQueryStringCookies || false;
        
        // Platform-specific initialization
        if (Meteor.isServer) {
            this.cookies = {};
            this.runOnServer = true;
        } else {
            // Client-side: parse existing cookies
            this.cookies = parse(document.cookie);
            this.runOnServer = options.runOnServer !== false;
        }
    }
    
    /**
     * Set a cookie with the given name and value
     * @param {String} key - Cookie name
     * @param {Mixed} value - Cookie value
     * @param {Object} [options] - Cookie options
     */
    set(key, value, options = {}) {
        if (!key) {
            throw new Meteor.Error(400, 'Cookie key is required');
        }
        
        // Serialize cookie
        const { cookieString, sanitizedValue } = serialize(key, value, options);
        
        if (Meteor.isServer) {
            // Server-side: store in memory
            this.cookies[key] = sanitizedValue;
        } else {
            // Client-side: set in document
            document.cookie = cookieString;
            this.cookies[key] = sanitizedValue;
        }
        
        return sanitizedValue;
    }
    
    /**
     * Get a cookie value by name
     * @param {String} key - Cookie name
     * @return {Mixed} - Cookie value
     */
    get(key) {
        if (!key || !this.cookies) {
            return void 0;
        }
        return this.cookies[key];
    }
    
    /**
     * Remove a cookie by name
     * @param {String} key - Cookie name
     * @param {Object} [options] - Cookie options
     */
    remove(key, options = {}) {
        if (!key) {
            return false;
        }
        
        // Set expiration to past date to remove cookie
        const removeOptions = {
            ...options,
            expires: new Date(0),
            maxAge: 0
        };
        
        this.set(key, '', removeOptions);
        delete this.cookies[key];
        
        return true;
    }
    
    /**
     * Check if a cookie exists
     * @param {String} key - Cookie name
     * @return {Boolean} - True if cookie exists
     */
    has(key) {
        if (!key || !this.cookies) {
            return false;
        }
        return this.cookies.hasOwnProperty(key);
    }
    
    /**
     * Get all cookie names
     * @return {Array} - Array of cookie names
     */
    keys() {
        if (this.cookies) {
            return Object.keys(this.cookies);
        }
        return [];
    }
    
    /**
     * Send cookies to server via XHR (client-only)
     * @param {Function} cb - Callback function
     */
    send(cb = NoOp) {
        if (Meteor.isServer) {
            cb(new Meteor.Error(400, "Can't run `.send()` on server, it's Client only method!"));
            return;
        }
        
        if (this.runOnServer) {
            // Build cookie endpoint URL
            let path = `${
                window.__meteor_runtime_config__.ROOT_URL_PATH_PREFIX || 
                window.__meteor_runtime_config__.meteorEnv.ROOT_URL_PATH_PREFIX || ''
            }/___cookie___/set`;
            
            let query = '';
            
            // Handle Cordova-specific cookie handling
            if (Meteor.isCordova && this.allowQueryStringCookies) {
                const cookiesKeys = this.keys();
                const cookiesArray = [];
                
                // Build cookie string for query parameter
                for (let i = 0; i < cookiesKeys.length; i++) {
                    const { sanitizedValue } = serialize(cookiesKeys[i], this.get(cookiesKeys[i]));
                    const pair = `${cookiesKeys[i]}=${sanitizedValue}`;
                    if (!cookiesArray.includes(pair)) {
                        cookiesArray.push(pair);
                    }
                }
                
                if (cookiesArray.length) {
                    path = Meteor.absoluteUrl('___cookie___/set');
                    query = `?___cookies___=${encodeURIComponent(cookiesArray.join('; '))}`;
                }
            }
            
            // Send cookies via fetch
            fetch(`${path}${query}`, {
                credentials: 'include',
                type: 'cors',
            })
                .then((response) => {
                    cb(void 0, response);
                })
                .catch(cb);
        } else {
            cb(new Meteor.Error(400, "Can't send cookies on server when `runOnServer` is false."));
        }
    }
}
```

## Usage Examples

### 1. Basic Cookie Operations
```javascript
// Import the cookies package
import { __cookies } from 'meteor/ostrio:cookies';

// Create cookies instance
const cookies = new __cookies();

// Set a simple cookie
cookies.set('user_preference', 'dark_theme');

// Get cookie value
const theme = cookies.get('user_preference'); // 'dark_theme'

// Check if cookie exists
if (cookies.has('user_preference')) {
    console.log('User preference cookie found');
}

// Remove cookie
cookies.remove('user_preference');
```

### 2. Advanced Cookie Options
```javascript
// Set cookie with advanced options
cookies.set('session_token', 'abc123', {
    expires: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
    path: '/',
    secure: true,
    httpOnly: false,
    sameSite: 'strict'
});

// Set cookie with domain restriction
cookies.set('analytics_id', 'user123', {
    domain: '.example.com',
    maxAge: 365 * 24 * 60 * 60 // 1 year
});
```

### 3. Complex Data Types
```javascript
// Store objects and arrays
const userSettings = {
    theme: 'dark',
    language: 'en',
    notifications: true
};

cookies.set('user_settings', userSettings);

// Retrieve and use complex data
const settings = cookies.get('user_settings');
console.log(settings.theme); // 'dark'

// Store arrays
const recentSearches = ['javascript', 'meteor', 'cookies'];
cookies.set('recent_searches', recentSearches);
```

### 4. Server-Side Cookie Handling
```javascript
// Server-side cookie operations
if (Meteor.isServer) {
    const serverCookies = new __cookies({ runOnServer: true });
    
    // Set server-side cookie
    serverCookies.set('server_token', 'xyz789', {
        httpOnly: true,
        secure: true
    });
    
    // Get server-side cookie
    const token = serverCookies.get('server_token');
}
```

### 5. Client-Server Cookie Synchronization
```javascript
// Client-side: send cookies to server
const clientCookies = new __cookies();

// Set cookies on client
clientCookies.set('client_data', 'important_info');

// Send cookies to server
clientCookies.send((error, response) => {
    if (error) {
        console.error('Failed to send cookies:', error);
    } else {
        console.log('Cookies sent successfully');
    }
});
```

## Configuration Options

### Constructor Options
```javascript
const cookies = new __cookies({
    runOnServer: true,                    // Enable server-side operation
    allowQueryStringCookies: false        // Disable query string cookies
});
```

### Cookie Options
```javascript
const cookieOptions = {
    expires: new Date('2024-12-31'),     // Expiration date
    maxAge: 3600,                        // Max age in seconds
    domain: '.example.com',              // Domain restriction
    path: '/api',                        // Path restriction
    secure: true,                        // HTTPS only
    httpOnly: false,                     // JavaScript accessible
    sameSite: 'strict'                   // Same-site policy
};
```

## Error Handling and Debugging

### Common Issues
1. **Cookie Not Set**: Check browser security settings
2. **Domain Issues**: Verify domain configuration
3. **Secure Flag**: Ensure HTTPS for secure cookies
4. **Size Limits**: Monitor cookie size (4KB limit)

### Debug Information
```javascript
// Enable debug logging
const cookies = new __cookies();

// Log all cookies
console.log('All cookies:', cookies.keys());
console.log('Cookie values:', cookies.cookies);

// Test cookie operations
try {
    cookies.set('test_cookie', 'test_value');
    console.log('Cookie set successfully');
    
    const value = cookies.get('test_cookie');
    console.log('Cookie retrieved:', value);
    
    cookies.remove('test_cookie');
    console.log('Cookie removed successfully');
} catch (error) {
    console.error('Cookie operation failed:', error);
}
```

## Performance Considerations

### Memory Management
```javascript
// Clean up cookies when no longer needed
const cleanup = () => {
    const cookies = new __cookies();
    const keys = cookies.keys();
    
    keys.forEach(key => {
        if (key.startsWith('temp_')) {
            cookies.remove(key);
        }
    });
};

// Call cleanup periodically
setInterval(cleanup, 60000); // Every minute
```

### Cookie Size Optimization
```javascript
// Minimize cookie size for better performance
const optimizeCookie = (data) => {
    // Remove unnecessary properties
    const { id, name, essential } = data;
    return { id, name, essential };
};

// Use optimized data
cookies.set('user_data', optimizeCookie(userData));
```

## Testing and Quality Assurance

### Testing Scenarios
1. **Basic Operations**: Set, get, remove cookies
2. **Data Types**: Test different data types
3. **Options**: Test various cookie options
4. **Platforms**: Test client/server behavior
5. **Error Handling**: Test invalid inputs

### Test Implementation
```javascript
// Example test for cookie operations
Tinytest.add('Cookies - Basic Operations', function (test) {
    const cookies = new __cookies();
    
    // Test set and get
    cookies.set('test_key', 'test_value');
    test.equal(cookies.get('test_key'), 'test_value');
    
    // Test has method
    test.isTrue(cookies.has('test_key'));
    
    // Test remove
    cookies.remove('test_key');
    test.isFalse(cookies.has('test_key'));
});
```

## Best Practices

### Development
1. **Security**: Use secure and httpOnly flags appropriately
2. **Size Limits**: Keep cookies under 4KB
3. **Expiration**: Set appropriate expiration times
4. **Validation**: Validate cookie data before use

### Production
1. **HTTPS**: Use secure cookies in production
2. **Domain**: Restrict cookies to necessary domains
3. **Monitoring**: Monitor cookie usage and errors
4. **Cleanup**: Implement cookie cleanup strategies

### Security
1. **Sensitive Data**: Don't store sensitive data in cookies
2. **Validation**: Validate all cookie data
3. **CSRF Protection**: Use same-site policies
4. **Encryption**: Consider encrypting sensitive cookie values

## Troubleshooting

### Common Issues

#### 1. Cookies Not Persisting
```javascript
// Check cookie options
const cookies = new __cookies();
cookies.set('test', 'value', {
    path: '/',           // Ensure correct path
    domain: undefined,   // Check domain settings
    secure: false        // Disable secure for HTTP
});
```

#### 2. Domain Issues
```javascript
// Verify domain configuration
const cookies = new __cookies();
cookies.set('test', 'value', {
    domain: '.example.com',  // Include leading dot for subdomains
    path: '/'
});
```

#### 3. Secure Flag Problems
```javascript
// Handle secure flag based on environment
const isSecure = Meteor.isServer ? true : window.location.protocol === 'https:';
cookies.set('secure_cookie', 'value', {
    secure: isSecure
});
```

### Debug Commands
```bash
# Check package installation
meteor list | grep ostrio:cookies

# View package versions
meteor show ostrio:cookies

# Check browser cookies
# Use browser dev tools to inspect cookies
```

## Future Enhancements

### Planned Features
- **Encryption**: Built-in cookie encryption
- **Compression**: Cookie data compression
- **Validation**: Enhanced data validation
- **Analytics**: Cookie usage analytics

### Integration Improvements
- **Modern Frameworks**: Better React/Vue integration
- **State Management**: Integration with Redux/MobX
- **Performance**: Enhanced performance optimizations
- **Security**: Advanced security features

## Conclusion

The `meteor-cookies` package provides essential cookie management functionality for Rocket.Chat applications. Its isomorphic design, comprehensive feature set, and robust error handling make it an excellent choice for applications requiring reliable cookie operations across different platforms.

Understanding the package's architecture, cookie handling mechanisms, and configuration options is essential for developers working with Rocket.Chat's authentication and user preference systems. The package's ability to handle complex data types and provide secure cookie operations makes it a crucial component for modern web applications.

The package demonstrates a sophisticated approach to cross-platform cookie management, balancing functionality, security, and performance while maintaining compatibility with various environments and use cases. 