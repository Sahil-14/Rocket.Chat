# Autoupdate Package - Rocket.Chat Meteor Package

## Overview

The `autoupdate` package is a core Meteor package that provides automatic client-side updates for Rocket.Chat applications. It enables seamless updates to client code without requiring manual page refreshes, improving user experience and reducing downtime during deployments.

## What This Package Does

### Primary Purpose
- **Automatic Client Updates**: Detects when new client code is available on the server
- **Smart Asset Management**: Handles different types of updates (CSS, JavaScript, HTML)
- **Version Control**: Manages client version compatibility and update strategies
- **Seamless Updates**: Updates CSS assets without page reload, handles JavaScript updates gracefully

### Key Features
- **Hard Code Push**: Forces page reload when non-refreshable assets change
- **Soft Code Push**: Updates CSS and other refreshable assets without reload
- **Version Tracking**: Monitors client and server version compatibility
- **Architecture Support**: Handles multiple client architectures (web.browser, web.browser.legacy, web.cordova)
- **Retry Logic**: Implements intelligent retry mechanisms for failed updates

## How It Works

### Architecture Overview
```mermaid
graph TD
    A[Client Browser] --> B[Autoupdate Client]
    C[Server] --> D[Autoupdate Server]
    E[WebApp] --> D
    
    B --> F[Client Versions Collection]
    D --> F
    
    B --> G[Version Comparison]
    G --> H{Version Changed?}
    
    H -->|Yes| I{Asset Type?}
    I -->|CSS/Refreshable| J[Update CSS Assets]
    I -->|JS/Non-refreshable| K[Schedule Page Reload]
    
    J --> L[Remove Old CSS]
    K --> M[Reload Page]
    
    F --> N[meteor_autoupdate_clientVersions]
    O[Client Architecture] --> P[Version Hashing]
    P --> Q[Asset Management]
```

### Core Components

#### 1. Client-Side (`autoupdate_client.js`)
- **Version Monitoring**: Subscribes to server version updates
- **Asset Management**: Handles CSS updates and JavaScript reloads
- **User Experience**: Manages update notifications and timing

#### 2. Server-Side (`autoupdate_server.js`)
- **Version Publishing**: Publishes current client versions
- **Asset Calculation**: Computes version hashes for different asset types
- **Boilerplate Generation**: Updates client boilerplate with new versions

#### 3. Version Management (`client_versions.js`)
- **Version Storage**: Manages version documents in memory
- **Change Detection**: Tracks version changes and triggers callbacks
- **Reactive Updates**: Provides reactive data sources for version changes

## Detailed Flow

### 1. Initialization Flow
```mermaid
sequenceDiagram
    participant Client as Client Browser
    participant Autoupdate as Autoupdate Client
    participant Server as Autoupdate Server
    participant WebApp as WebApp System
    
    Client->>Autoupdate: Initialize
    Autoupdate->>Server: Subscribe to versions
    Server->>WebApp: Get client programs
    WebApp->>Server: Return client hashes
    Server->>Autoupdate: Publish versions
    Autoupdate->>Client: Store versions locally
```

### 2. Update Detection Flow
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Server as Server
    participant Autoupdate as Autoupdate
    participant Client as Client
    
    Dev->>Server: Deploy new code
    Server->>Autoupdate: Calculate new hashes
    Autoupdate->>Client: Publish version changes
    Client->>Client: Compare versions
    Client->>Client: Determine update type
    Client->>Client: Execute update strategy
```

### 3. Asset Update Strategies

#### CSS Updates (Soft Code Push)
```javascript
// When refreshable assets change, update CSS without page reload
if (doc.versionRefreshable !== autoupdateVersions.versionRefreshable) {
    // Update the refreshable version
    autoupdateVersions.versionRefreshable = doc.versionRefreshable;
    
    // Get new CSS assets from server
    var newCss = doc.assets || [];
    var oldLinks = [];
    
    // Find existing CSS links to replace
    Array.prototype.forEach.call(document.getElementsByTagName('link'), function (link) {
        if (link.className === '__meteor-css__') {
            oldLinks.push(link);
        }
    });
    
    // Create and load new CSS links
    if (newCss.length > 0) {
        newCss.forEach((css) => {
            const newLink = document.createElement('link');
            newLink.setAttribute('rel', 'stylesheet');
            newLink.setAttribute('type', 'text/css');
            newLink.setAttribute('class', '__meteor-css__');
            newLink.setAttribute('href', css.url);
            
            // Wait for CSS to load before removing old links
            waitUntilCssLoads(newLink, function () {
                Meteor.setTimeout(removeOldLinks, 200);
            });
            
            // Add new link to head
            const head = document.getElementsByTagName('head').item(0);
            head.appendChild(newLink);
        });
    }
}
```

#### JavaScript Updates (Hard Code Push)
```javascript
// When non-refreshable assets change, schedule page reload
if (doc.versionNonRefreshable !== autoupdateVersions.versionNonRefreshable) {
    // Non-refreshable assets have changed, reload required
    if (stop) stop();
    if (Package.reload) {
        // Delay reload in production (60 seconds) vs development (0 seconds)
        const reloadDelayInSeconds = Meteor.isProduction ? 60 : 0;
        
        console.warn(
            'Client version changed from',
            autoupdateVersions.versionNonRefreshable,
            'to',
            doc.versionNonRefreshable,
            `Page will reload in ${reloadDelayInSeconds} seconds`
        );
        
        // Dispatch custom event for other packages to listen to
        document.dispatchEvent(new Event('client_changed'));
    }
    return;
}
```

## Version Types and Asset Categories

### Version Classification
The package manages four distinct version types for each client architecture:

```javascript
// Version structure for each client architecture
{
    version: 'hash_of_all_assets',                    // Combined hash of everything
    versionRefreshable: 'hash_of_css_assets',         // CSS files that can be updated
    versionNonRefreshable: 'hash_of_js_html',         // JS/HTML that requires reload
    versionReplaceable: 'hash_of_hmr_assets',         // Hot Module Replacement assets
    versionHmr: 'hmr_version',                        // HMR-specific version
    assets: ['css1.css', 'css2.css']                  // List of refreshable assets
}
```

### Asset Categories

#### 1. Refreshable Assets (CSS)
- **Update Strategy**: Hot-swap without page reload
- **Examples**: CSS files, stylesheets
- **Behavior**: Seamless updates, no user interruption

#### 2. Non-Refreshable Assets (JavaScript/HTML)
- **Update Strategy**: Schedule page reload
- **Examples**: JavaScript files, HTML templates
- **Behavior**: User notification, delayed reload

#### 3. Replaceable Assets (HMR)
- **Update Strategy**: Hot Module Replacement
- **Examples**: ES6 modules, React components
- **Behavior**: Instant updates, state preservation

## Usage Examples

### 1. Basic Implementation
```javascript
// The package automatically initializes when included
// No additional setup required for basic functionality

// Check if new client is available
if (Autoupdate.newClientAvailable()) {
    console.log('New client version available');
    
    // Optionally show user notification
    showUpdateNotification();
}
```

### 2. Custom Update Handling
```javascript
// Listen for client change events
document.addEventListener('client_changed', function(event) {
    console.log('Client version changed, reload scheduled');
    
    // Custom notification logic
    showReloadNotification();
    
    // Optionally force immediate reload
    // window.location.reload();
});
```

### 3. Environment Variable Control
```bash
# Force specific version for testing
export AUTOUPDATE_VERSION="test-v1.0.0"

# Control update behavior
export APP_ID="my-rocket-chat-app"
```

## Configuration Options

### Package Dependencies
```javascript
// Package.js configuration
Package.onUse(function (api) {
    // Server-side dependencies
    api.use(['webapp', 'check', 'inter-process-messaging'], 'server');
    
    // Client-side dependencies
    api.use(['tracker', 'retry'], 'client');
    
    // Optional reload package (weak dependency)
    api.use('reload', 'client', { weak: true });
    
    // Shared dependencies
    api.use(['ecmascript', 'ddp'], ['client', 'server']);
});
```

### Environment Variables
- **`AUTOUPDATE_VERSION`**: Override automatic version calculation
- **`APP_ID`**: Application identifier for version management
- **`ROOT_URL`**: Base URL for asset loading

## Error Handling and Retry Logic

### Subscription Retry Mechanism
```javascript
// Implement intelligent retry for failed subscriptions
const retry = new Retry({
    minCount: 0,                    // No immediate retries
    baseTimeout: 30 * 1000,         // Start with 30 seconds
});

Autoupdate._retrySubscription = () => {
    Meteor.subscribe('meteor_autoupdate_clientVersions', {
        onError(error) {
            Meteor._debug('autoupdate subscription failed', error);
            failures++;
            
            // Retry with exponential backoff
            retry.retryLater(failures, function () {
                Autoupdate._retrySubscription();
            });
        },
        onReady() {
            // Subscription successful, setup version watching
            setupVersionWatching();
        }
    });
};
```

### Failure Scenarios
1. **Network Issues**: Temporary connection problems
2. **Server Errors**: Server-side subscription failures
3. **Version Mismatches**: Client-server version incompatibility
4. **Asset Loading Failures**: CSS or JavaScript loading issues

## Performance Considerations

### Update Timing
- **Development**: Immediate updates for faster development cycle
- **Production**: 60-second delay to avoid interrupting user sessions
- **CSS Updates**: Instant application without page reload
- **JavaScript Updates**: Scheduled reloads with user notification

### Resource Management
- **Memory Usage**: Efficient version storage and comparison
- **Network Overhead**: Minimal subscription updates
- **Asset Loading**: Parallel CSS loading for faster updates
- **Cleanup**: Proper cleanup of old assets and event listeners

## Integration with Other Packages

### WebApp Integration
```javascript
// Integrates with WebApp for asset management
WebApp.onListening(() => {
    clientArchs.forEach((arch) => {
        const payload = {
            ...Autoupdate.versions[arch],
            assets: WebApp.getRefreshableAssets(arch),  // Get CSS assets
        };
        
        clientVersions.set(arch, payload);
    });
});
```

### Reload Package Integration
```javascript
// Optional integration with reload package
if (Package.reload) {
    // Use reload package for page refresh
    Package.reload.reload();
} else {
    // Fallback to manual reload
    window.location.reload();
}
```

### DDP Integration
```javascript
// Uses DDP for real-time version updates
Meteor.connection.registerStoreClient(
    'meteor_autoupdate_clientVersions', 
    clientVersions.createStore()
);
```

## Testing and Debugging

### Debug Information
```javascript
// Enable debug logging
Meteor._debug('autoupdate subscription failed', error);

// Version comparison logging
console.warn(
    'Client version changed from',
    autoupdateVersions.versionNonRefreshable,
    'to',
    doc.versionNonRefreshable
);
```

### Testing Scenarios
1. **Version Changes**: Test different asset update scenarios
2. **Network Failures**: Simulate subscription failures
3. **Asset Loading**: Test CSS and JavaScript update flows
4. **User Experience**: Verify update notifications and timing

## Best Practices

### Development
1. **Version Management**: Use meaningful version numbers
2. **Asset Organization**: Separate refreshable and non-refreshable assets
3. **Testing**: Test update flows in different environments
4. **Monitoring**: Monitor update success rates and user experience

### Production
1. **Update Timing**: Schedule updates during low-traffic periods
2. **User Communication**: Provide clear update notifications
3. **Rollback Strategy**: Maintain ability to rollback problematic updates
4. **Performance Monitoring**: Track update performance and impact

## Troubleshooting

### Common Issues

#### 1. Updates Not Triggering
```bash
# Check package inclusion
meteor list | grep autoupdate

# Verify subscription status
# Check browser console for errors

# Clear Meteor cache
meteor reset
```

#### 2. CSS Updates Not Working
```javascript
// Verify CSS class naming
// CSS links must have '__meteor-css__' class

// Check asset loading
console.log('Current CSS assets:', autoupdateVersions.assets);
```

#### 3. JavaScript Updates Causing Issues
```javascript
// Check version compatibility
console.log('Current version:', autoupdateVersions.version);
console.log('Server version:', doc.version);

// Verify reload package inclusion
if (Package.reload) {
    console.log('Reload package available');
}
```

### Debug Commands
```bash
# Check Meteor packages
meteor list

# View package versions
meteor show autoupdate

# Check environment variables
echo $AUTOUPDATE_VERSION
echo $APP_ID
```

## Future Enhancements

### Planned Features
- **Progressive Updates**: Incremental asset updates
- **Smart Reload**: Context-aware reload strategies
- **Performance Metrics**: Update performance monitoring
- **User Preferences**: Configurable update behavior

### Integration Improvements
- **Modern Build Tools**: Webpack/Vite integration
- **Service Worker**: Offline update capabilities
- **Push Notifications**: Server-initiated update notifications
- **A/B Testing**: Version testing and rollout strategies

## Conclusion

The `autoupdate` package is a critical component of Rocket.Chat's deployment strategy, enabling seamless client updates and maintaining application reliability. Its intelligent asset management and version control systems ensure that users receive updates with minimal disruption while maintaining application stability.

Understanding the package's architecture, update strategies, and configuration options is essential for developers working with Rocket.Chat deployments and customizing update behavior for specific use cases. 