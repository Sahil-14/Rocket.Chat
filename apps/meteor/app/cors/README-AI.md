# CORS Module - Cross-Origin Resource Sharing & Security

## Overview
The `cors/` module provides comprehensive Cross-Origin Resource Sharing (CORS) management, security headers, SSL enforcement, and caching control for Rocket.Chat. This module ensures secure communication between the server and clients while maintaining compatibility with various web standards and security requirements.

## 🏗️ Architecture

### Core Components

#### 1. **CORS Middleware** (`server/cors.ts`)
The main CORS and security middleware that provides:
- **Security headers**: XSS protection, content type options, frame options
- **Content Security Policy**: Comprehensive CSP with configurable domains
- **SSL enforcement**: Automatic HTTPS redirection for production
- **Caching control**: Version-based cache management
- **Static file handling**: Optimized static resource delivery

```typescript
// Main CORS middleware with comprehensive security features
WebApp.rawConnectHandlers.use(async (_req: http.IncomingMessage, res: http.ServerResponse, next: NextFunction) => {
    // XSS Protection for old browsers (IE)
    res.setHeader('X-XSS-Protection', '1');                    // Enable XSS protection
    
    // X-Content-Type-Options header to prevent MIME Sniffing
    res.setHeader('X-Content-Type-Options', 'nosniff');        // Prevent MIME type sniffing
    
    // Frame options for iframe security
    if (settings.get('Iframe_Restrict_Access')) {
        res.setHeader('X-Frame-Options', settings.get<string>('Iframe_X_Frame_Options')); // Control iframe embedding
    }
    
    // Content Security Policy configuration
    if (settings.get<boolean>('Enable_CSP')) {
        // Build comprehensive CSP with configurable domains
        const csp = buildContentSecurityPolicy();
        res.setHeader('Content-Security-Policy', csp);          // Apply CSP policy
    }
    
    return next();                                              // Continue to next middleware
});
```

#### 2. **Content Security Policy Builder**
Constructs comprehensive CSP policies with configurable domains:

```typescript
// Build comprehensive Content Security Policy
if (settings.get<boolean>('Enable_CSP')) {
    const legacyZapierAvailable = Boolean(await OAuthApps.findOneById('zapier')); // Check Zapier integration
    
    // CDN prefixes for trusted content sources
    const cdn_prefixes = [
        settings.get<string>('CDN_PREFIX'),                     // Primary CDN prefix
        settings.get<string>('CDN_PREFIX_ALL') ? null : settings.get<string>('CDN_JSCSS_PREFIX'), // CSS/JS CDN
        legacyZapierAvailable && 'https://cdn.zapier.com',      // Zapier CDN if available
    ].filter(Boolean).join(' ');
    
    // Inline script hashes for trusted inline scripts
    const inlineHashes = [
        "'sha256-jqxtvDkBbRAl9Hpqv68WdNOieepg8tJSYu1xIy7zT34='", // CAS login popup
        "'sha256-aui5xYk3Lu1dQcnsPlNZI+qDTdfzdUv3fzsw80VLJgw='", // Livechat demo
    ].filter(Boolean).join(' ');
    
    // External domains for analytics and integrations
    const external = [
        settings.get<boolean>('Accounts_OAuth_Apple') && 'https://appleid.cdn-apple.com', // Apple OAuth
        settings.get<boolean>('PiwikAnalytics_enabled') && settings.get('PiwikAnalytics_url'), // Piwik analytics
        settings.get<boolean>('GoogleAnalytics_enabled') && 'https://www.google-analytics.com', // Google analytics
        legacyZapierAvailable && 'https://zapier.com',          // Zapier integration
        ...settings.get<string>('Extra_CSP_Domains')            // Additional custom domains
            .split(/[ \n\,]/gim)
            .filter((e) => Boolean(e.trim())),
    ].filter(Boolean).join(' ');
    
    // Construct comprehensive CSP policy
    res.setHeader('Content-Security-Policy', [
        `default-src 'self' ${cdn_prefixes}`,                   // Default source policy
        'connect-src *',                                        // Allow all connections
        `font-src 'self' ${cdn_prefixes} data:`,                // Font sources
        'frame-src *',                                          // Frame sources
        'img-src * data: blob:',                                // Image sources
        'media-src * data:',                                    // Media sources
        `script-src 'self' 'unsafe-eval' ${inlineHashes} ${cdn_prefixes} ${external}`, // Script sources
        `style-src 'self' 'unsafe-inline' ${cdn_prefixes}`,     // Style sources
    ].join('; '));
}
```

#### 3. **Static File Middleware Override**
Customizes static file handling with CORS and caching:

```typescript
// Override static files middleware for enhanced CORS and caching
WebAppInternals.staticFilesMiddleware = function (
    staticFiles: StaticFiles,
    req: http.IncomingMessage & { cookies: Record<string, string> },
    res: http.ServerResponse & { cookie: (cookie: string, value: string) => void },
    next: NextFunction,
) {
    res.setHeader('Access-Control-Allow-Origin', '*');          // Allow all origins for static files
    
    const { arch, path, url } = WebApp.categorizeRequest(req); // Categorize request type
    
    // Cache version management for cache invalidation
    if (cachingVersion && req.cookies.cache_version !== cachingVersion) {
        res.cookie('cache_version', cachingVersion);            // Set new cache version
        res.setHeader('Clear-Site-Data', '"cache"');            // Clear old cache data
    }
    
    // Special handling for meteor_runtime_config.js to prevent client loops
    if (path === '/meteor_runtime_config.js') {
        const hash = getWebAppHash(arch);                       // Get expected hash
        
        if (!hash || hash !== url.query.hash) {                 // Validate hash
            res.writeHead(404);                                 // Return 404 for invalid hash
            return res.end();
        }
        
        res.setHeader('Cache-Control', 'public, max-age=3600'); // Cache for 1 hour
    }
    
    return _staticFilesMiddleware(staticFiles, req, res, next); // Call original middleware
};
```

#### 4. **SSL Enforcement Middleware**
Enforces HTTPS connections in production environments:

```typescript
// SSL enforcement for production environments
WebApp.httpServer.addListener('request', (req, res, ...args) => {
    const next = () => {
        for (const oldListener of oldHttpServerListeners) {      // Call all original listeners
            oldListener.apply(WebApp.httpServer, [req, res, ...args]);
        }
    };
    
    if (settings.get('Force_SSL') !== true) {                  // Check if SSL is enforced
        next();                                                 // Continue without SSL enforcement
        return;
    }
    
    const remoteAddress = req.connection.remoteAddress || req.socket.remoteAddress || '';
    const localhostRegexp = /^\s*(127\.0\.0\.1|::1)\s*$/;      // Localhost detection regex
    
    const isLocal = localhostRegexp.test(remoteAddress) &&      // Check if request is local
        (!req.headers['x-forwarded-for'] || 
         (req.headers['x-forwarded-for'] as string).split(',').every(localhostRegexp.test));
    
    const isSsl = req.connection.pair ||                        // Check SSL connection
        (req.headers['x-forwarded-proto'] && 
         req.headers['x-forwarded-proto'].indexOf('https') !== -1);
    
    // Redirect non-SSL requests to HTTPS (except localhost)
    if (!isLocal && !isSsl) {
        let host = req.headers.host || url.parse(Meteor.absoluteUrl()).hostname || '';
        host = host.replace(/:\d+$/, '');                       // Remove port number
        
        res.writeHead(302, {                                    // Redirect to HTTPS
            Location: `https://${host}${req.url}`,
        });
        res.end();
        return;
    }
    
    return next();                                              // Continue with SSL request
});
```

## 🔒 Security Features

### **Security Headers**
Comprehensive security header configuration:

```typescript
// Security headers for enhanced protection
res.setHeader('X-XSS-Protection', '1');                        // Enable XSS protection
res.setHeader('X-Content-Type-Options', 'nosniff');            // Prevent MIME sniffing

// Frame options for iframe security
if (settings.get('Iframe_Restrict_Access')) {
    res.setHeader('X-Frame-Options', settings.get<string>('Iframe_X_Frame_Options'));
}

// Security benefits:
// - X-XSS-Protection: Prevents XSS attacks in older browsers
// - X-Content-Type-Options: Prevents MIME type confusion attacks
// - X-Frame-Options: Controls iframe embedding for clickjacking protection
```

### **Content Security Policy**
Advanced CSP with configurable domains and inline script support:

```typescript
// CSP policy structure with multiple directives
const cspPolicy = [
    `default-src 'self' ${cdn_prefixes}`,                       // Default source restriction
    'connect-src *',                                            // Allow all connections
    `font-src 'self' ${cdn_prefixes} data:`,                    // Font sources with data URI support
    'frame-src *',                                              // Frame sources for iframes
    'img-src * data: blob:',                                    // Image sources with data and blob support
    'media-src * data:',                                        // Media sources
    `script-src 'self' 'unsafe-eval' ${inlineHashes} ${cdn_prefixes} ${external}`, // Script sources
    `style-src 'self' 'unsafe-inline' ${cdn_prefixes}`,         // Style sources with inline support
].join('; ');

// CSP benefits:
// - Prevents XSS attacks by controlling script sources
// - Protects against clickjacking with frame restrictions
// - Controls resource loading from trusted sources only
// - Supports inline scripts with cryptographic hashes
```

### **SSL Enforcement**
Automatic HTTPS redirection for production security:

```typescript
// SSL enforcement logic
if (settings.get('Force_SSL') === true) {                      // Check SSL enforcement setting
    
    const isLocal = localhostRegexp.test(remoteAddress);        // Detect localhost requests
    const isSsl = req.connection.pair ||                        // Detect SSL connection
        req.headers['x-forwarded-proto']?.indexOf('https') !== -1;
    
    // Redirect non-SSL requests to HTTPS (except localhost)
    if (!isLocal && !isSsl) {
        const host = req.headers.host?.replace(/:\d+$/, '') || 
                    url.parse(Meteor.absoluteUrl()).hostname || '';
        
        res.writeHead(302, {                                    // 302 redirect to HTTPS
            Location: `https://${host}${req.url}`,
        });
        res.end();
        return;
    }
}

// SSL enforcement benefits:
// - Ensures secure communication in production
// - Protects against man-in-the-middle attacks
// - Maintains localhost development flexibility
// - Supports proxy configurations with X-Forwarded-Proto
```

## 📁 Static File Management

### **CORS for Static Files**
Allows cross-origin access to static resources:

```typescript
// CORS headers for static files
res.setHeader('Access-Control-Allow-Origin', '*');              // Allow all origins

// This enables:
// - Cross-origin font loading
// - External image embedding
// - CDN resource access
// - Third-party integrations
```

### **Cache Version Management**
Intelligent cache invalidation system:

```typescript
// Cache version management
export function setCachingVersion(value: string): void {
    cachingVersion = value.trim();                              // Set new cache version
}

// Cache version checking in middleware
if (cachingVersion && req.cookies.cache_version !== cachingVersion) {
    res.cookie('cache_version', cachingVersion);                // Update cache version cookie
    res.setHeader('Clear-Site-Data', '"cache"');                // Clear old cache data
}

// Cache management benefits:
// - Prevents stale resource serving
// - Enables controlled cache invalidation
// - Supports deployment strategies
// - Improves user experience with fresh content
```

### **Runtime Config Protection**
Prevents client loop issues with hash validation:

```typescript
// Special handling for meteor_runtime_config.js
if (path === '/meteor_runtime_config.js') {
    const hash = getWebAppHash(arch);                           // Get expected hash for architecture
    
    if (!hash || hash !== url.query.hash) {                     // Validate hash parameter
        res.writeHead(404);                                     // Return 404 for invalid hash
        return res.end();
    }
    
    res.setHeader('Cache-Control', 'public, max-age=3600');     // Cache for 1 hour
}

// Runtime config protection benefits:
// - Prevents client version mismatch loops
// - Ensures consistent UI version loading
// - Protects against cache poisoning
// - Maintains system stability
```

## ⚙️ Configuration & Settings

### **CORS Settings**
Configurable CORS behavior through Rocket.Chat settings:

```typescript
// Key CORS-related settings
const corsSettings = {
    'Force_SSL': true,                                          // Enforce HTTPS connections
    'Enable_CSP': true,                                         // Enable Content Security Policy
    'Iframe_Restrict_Access': true,                            // Restrict iframe access
    'Iframe_X_Frame_Options': 'SAMEORIGIN',                    // Frame options policy
    'CDN_PREFIX': 'https://cdn.example.com',                   // Primary CDN prefix
    'CDN_JSCSS_PREFIX': 'https://cdn.example.com',             // CSS/JS CDN prefix
    'Extra_CSP_Domains': 'example.com api.example.com',        // Additional CSP domains
};
```

### **Security Settings**
Security configuration options:

```typescript
// Security-related settings
const securitySettings = {
    'Accounts_OAuth_Apple': true,                              // Apple OAuth integration
    'PiwikAnalytics_enabled': false,                           // Piwik analytics
    'GoogleAnalytics_enabled': true,                           // Google analytics
    'CDN_PREFIX_ALL': false,                                   // Use separate CDN for CSS/JS
};
```

## 🔄 Workflow & Processing

### **Request Processing Flow**
```typescript
// Request processing sequence
WebApp.rawConnectHandlers.use(async (req, res, next) => {
    // 1. Set security headers
    res.setHeader('X-XSS-Protection', '1');                    // XSS protection
    res.setHeader('X-Content-Type-Options', 'nosniff');        // MIME sniffing protection
    
    // 2. Configure frame options
    if (settings.get('Iframe_Restrict_Access')) {
        res.setHeader('X-Frame-Options', settings.get<string>('Iframe_X_Frame_Options'));
    }
    
    // 3. Build and apply CSP
    if (settings.get<boolean>('Enable_CSP')) {
        const csp = buildContentSecurityPolicy();               // Build CSP policy
        res.setHeader('Content-Security-Policy', csp);          // Apply CSP
    }
    
    // 4. Continue to next middleware
    return next();
});
```

### **Static File Processing**
```typescript
// Static file processing with CORS and caching
WebAppInternals.staticFilesMiddleware = function (staticFiles, req, res, next) {
    // 1. Set CORS headers
    res.setHeader('Access-Control-Allow-Origin', '*');          // Allow cross-origin access
    
    // 2. Check cache version
    if (cachingVersion && req.cookies.cache_version !== cachingVersion) {
        res.cookie('cache_version', cachingVersion);            // Update cache version
        res.setHeader('Clear-Site-Data', '"cache"');            // Clear old cache
    }
    
    // 3. Handle special files
    if (path === '/meteor_runtime_config.js') {
        const hash = getWebAppHash(arch);                       // Validate hash
        if (!hash || hash !== url.query.hash) {
            res.writeHead(404);                                 // Return 404 for invalid hash
            return res.end();
        }
        res.setHeader('Cache-Control', 'public, max-age=3600'); // Set cache headers
    }
    
    // 4. Call original middleware
    return _staticFilesMiddleware(staticFiles, req, res, next);
};
```

## 🚀 Usage Examples

### **Basic CORS Configuration**
```typescript
// Enable CORS with default settings
import './cors';

// This automatically:
// - Sets security headers
// - Configures CSP
// - Enables SSL enforcement
// - Manages static file CORS
```

### **Custom CSP Configuration**
```typescript
// Configure additional CSP domains
settings.set('Extra_CSP_Domains', 'api.example.com cdn.example.com');

// This adds domains to the CSP policy:
// - script-src includes the new domains
// - img-src allows images from new domains
// - connect-src allows connections to new domains
```

### **SSL Enforcement**
```typescript
// Enable SSL enforcement
settings.set('Force_SSL', true);

// This automatically:
// - Redirects HTTP to HTTPS
// - Maintains localhost access
// - Supports proxy configurations
// - Ensures secure production environment
```

## 🔍 Error Handling

### **Hash Validation Errors**
```typescript
// Handle invalid runtime config hash
if (path === '/meteor_runtime_config.js') {
    const hash = getWebAppHash(arch);
    
    if (!hash || hash !== url.query.hash) {
        res.writeHead(404);                                     // Return 404 for invalid hash
        return res.end();
    }
}

// This prevents:
// - Client version mismatch loops
// - Cache poisoning attacks
// - Inconsistent UI loading
// - System instability
```

### **SSL Redirect Errors**
```typescript
// Handle SSL redirect failures
if (!isLocal && !isSsl) {
    let host = req.headers.host || url.parse(Meteor.absoluteUrl()).hostname || '';
    host = host.replace(/:\d+$/, '');                           // Clean hostname
    
    res.writeHead(302, {                                        // 302 redirect
        Location: `https://${host}${req.url}`,
    });
    res.end();
    return;
}

// This ensures:
// - Proper HTTPS redirection
// - Clean URL construction
// - Consistent SSL enforcement
// - Production security
```

## 📊 Performance & Optimization

### **Caching Optimization**
```typescript
// Cache version management for performance
export function setCachingVersion(value: string): void {
    cachingVersion = value.trim();                              // Set new cache version
}

// Benefits:
// - Controlled cache invalidation
// - Fresh content delivery
// - Reduced bandwidth usage
// - Improved user experience
```

### **Static File Optimization**
```typescript
// Optimized static file serving
res.setHeader('Access-Control-Allow-Origin', '*');              // Enable CORS
res.setHeader('Cache-Control', 'public, max-age=3600');         // Set cache headers

// Benefits:
// - Cross-origin resource access
// - Efficient caching
// - Reduced server load
// - Faster page loading
```

## 🔐 Security Considerations

### **XSS Protection**
```typescript
// XSS protection headers
res.setHeader('X-XSS-Protection', '1');                        // Enable XSS protection

// Protection features:
// - Browser-level XSS filtering
// - Automatic attack detection
// - Legacy browser support
// - Enhanced security posture
```

### **MIME Sniffing Protection**
```typescript
// MIME sniffing protection
res.setHeader('X-Content-Type-Options', 'nosniff');            // Prevent MIME sniffing

// Protection benefits:
// - Prevents MIME confusion attacks
// - Ensures correct content handling
// - Reduces attack surface
// - Improves security
```

### **Frame Security**
```typescript
// Frame security options
if (settings.get('Iframe_Restrict_Access')) {
    res.setHeader('X-Frame-Options', settings.get<string>('Iframe_X_Frame_Options'));
}

// Security options:
// - SAMEORIGIN: Same origin only
// - DENY: No embedding allowed
// - ALLOW-FROM: Specific origin only
// - Prevents clickjacking attacks
```

## 📚 Related Modules

### **Dependencies**
- **`settings/`**: Configuration management
- **`webapp/`**: Meteor web application framework
- **`oauth/`**: OAuth application management
- **`logger/`**: System logging

### **Integration Points**
- **`models/`**: OAuth apps data access
- **`notifications/`**: Security event notifications
- **`api/`**: REST API endpoints
- **`authentication/`**: Security integration

## 🎯 Use Cases

### **Production Security**
- **HTTPS enforcement**: Automatic SSL redirection
- **Security headers**: XSS and MIME protection
- **CSP policies**: Content security management
- **Frame protection**: Clickjacking prevention

### **Development Flexibility**
- **Localhost access**: Development environment support
- **Cache management**: Version-based invalidation
- **CORS support**: Cross-origin development
- **Debug logging**: Development troubleshooting

### **Integration Support**
- **CDN integration**: External resource management
- **Analytics support**: Third-party service integration
- **OAuth integration**: Authentication service support
- **API access**: Cross-origin API calls

## 🔧 Troubleshooting

### **Common Issues**

#### **CSP Violations**
```typescript
// Check CSP configuration
if (settings.get<boolean>('Enable_CSP')) {
    console.log('CSP enabled with domains:', settings.get<string>('Extra_CSP_Domains'));
}

// Common solutions:
// - Add missing domains to Extra_CSP_Domains
// - Check CDN configuration
// - Verify inline script hashes
// - Review external service integration
```

#### **SSL Redirect Loops**
```typescript
// Debug SSL enforcement
logger.debug('req.url', req.url);
logger.debug('remoteAddress', remoteAddress);
logger.debug('isLocal', isLocal);
logger.debug('isSsl', isSsl);

// Common solutions:
// - Check proxy configuration
// - Verify X-Forwarded-Proto headers
// - Review localhost detection
// - Check SSL certificate validity
```

#### **Cache Issues**
```typescript
// Debug cache version management
console.log('Cache version:', cachingVersion);
console.log('Cookie version:', req.cookies.cache_version);

// Common solutions:
// - Verify cache version setting
// - Check cookie configuration
// - Review cache invalidation logic
// - Monitor cache headers
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging
logger.debug('Request processing:', req.url);
logger.debug('Security headers set');
logger.debug('CSP policy applied');
logger.debug('SSL enforcement status');
```

## 📖 API Reference

### **Core Functions**
- `setInlineScriptsAllowed(allowed)`: Control inline script execution
- `setCachingVersion(value)`: Set cache version for invalidation
- `buildContentSecurityPolicy()`: Build CSP policy dynamically

### **Middleware Functions**
- `WebApp.rawConnectHandlers.use()`: CORS and security middleware
- `WebAppInternals.staticFilesMiddleware`: Static file CORS middleware
- `WebApp.httpServer.addListener()`: SSL enforcement middleware

### **Configuration Options**
- `Force_SSL`: Enable HTTPS enforcement
- `Enable_CSP`: Enable Content Security Policy
- `Iframe_Restrict_Access`: Control iframe embedding
- `Extra_CSP_Domains`: Additional trusted domains

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced CSP**: Dynamic policy generation
- **Rate limiting**: Request throttling
- **Security monitoring**: Attack detection
- **Performance metrics**: CORS performance tracking

### **Security Improvements**
- **HSTS support**: HTTP Strict Transport Security
- **CSP reporting**: Policy violation reporting
- **Advanced filtering**: Request content filtering
- **Threat detection**: Automated threat response

---

*The CORS module provides comprehensive security, CORS management, and SSL enforcement for Rocket.Chat, ensuring secure communication while maintaining flexibility for development and integration scenarios.* 