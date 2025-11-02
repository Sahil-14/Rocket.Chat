# Rocket.Chat UI Master System

## Overview
The UI Master system manages the core HTML structure, head injections, and master layout of Rocket.Chat. It handles dynamic HTML modifications, meta tag management, and script injections that affect the entire application.

## Architecture

```
UI Master System
├── HTML Injection (Dynamic head/body modifications)
├── Meta Tag Management (SEO and browser meta tags)
├── Script Injection (Dynamic script loading)
├── Theme Integration (Dynamic theme application)
└── Asset Management (Favicon and asset injection)
```

## Core Components

### 1. HTML Injection System
Manages dynamic HTML modifications to the document head and body.

**Key Features:**
- Head tag injections (meta tags, styles, scripts)
- Body tag injections (scripts, content)
- Dynamic HTML modification
- Injection lifecycle management

**Core Implementation:**
```typescript
// Manages head tag injections with automatic HTML modification
export const headInjections = {
    all: () => headInjectionsMap,                    // Get all active injections
    
    // Adds content to document head
    add: (key: string, content: string) => {
        headInjectionsMap.set(key, content);         // Store injection content
        headInjections.emit('change', key, content); // Notify listeners of change
    },
    
    // Removes content from document head
    remove: (key: string) => {
        headInjectionsMap.delete(key);               // Remove injection content
        headInjections.emit('change', key, null);    // Notify listeners of removal
    }
};

// Applies all head injections to the HTML document
export const applyHeadInjections = (injections: string[]): string => {
    if (injections.length === 0) return '';          // No injections to apply
    
    // Combine all injections into single HTML string
    return injections.join('\n');
};
```

**Injection Flow:**
1. **Registration**: Content is registered with a unique key
2. **Storage**: Injection content is stored in memory map
3. **Notification**: Listeners are notified of changes
4. **Application**: HTML is modified when injections change

### 2. Meta Tag Management
Handles dynamic meta tag injection for SEO, browser compatibility, and social media.

**Meta Tag Types:**
```typescript
// Manages referrer policy meta tag
settings.watch<string>('Default_Referrer_Policy', (value) => {
    if (!value) {
        // Default to same-origin policy for security
        return injectIntoHead('noreferrer', '<meta name="referrer" content="same-origin" />');
    }
    
    // Inject custom referrer policy
    injectIntoHead('noreferrer', `<meta name="referrer" content="${value}" />`);
});

// Manages site name meta tags
settings.watch<string>('Site_Name', (value = 'Rocket.Chat') => {
    const escapedValue = escapeHTML(value);          // Prevent XSS attacks
    
    // Inject multiple meta tags for site identification
    injectIntoHead('Site_Name', 
        `<title>${escapedValue}</title>` +                    // Page title
        `<meta name="application-name" content="${escapedValue}">` +  // App name
        `<meta name="apple-mobile-web-app-title" content="${escapedValue}">`  // iOS app title
    );
});

// Manages language meta tags
settings.watch<string>('Meta_language', (value = '') => {
    const escapedValue = escapeHTML(value);          // Sanitize language value
    
    // Inject language identification meta tags
    injectIntoHead('Meta_language', 
        `<meta http-equiv="content-language" content="${escapedValue}">` +  // HTTP language header
        `<meta name="language" content="${escapedValue}">`                  // Language meta tag
    );
});
```

**Meta Tag Categories:**
- **SEO Tags**: Title, description, keywords
- **Browser Tags**: Referrer policy, language, robots
- **Social Tags**: Open Graph, Twitter Card
- **Security Tags**: CSP, referrer policy
- **Mobile Tags**: Viewport, app-specific

### 3. Script Injection System
Manages dynamic script loading and execution.

**Script Management:**
```typescript
// Manages script injection and execution
export const injectScript = (scriptContent: string): void => {
    const script = document.createElement('script');   // Create script element
    script.textContent = scriptContent;              // Set script content
    script.type = 'text/javascript';                 // Set script type
    
    document.head.appendChild(script);                // Inject into document head
};

// Handles external script loading
export const injectExternalScript = (src: string): Promise<void> => {
    return new Promise((resolve, reject) => {
        const script = document.createElement('script');  // Create script element
        script.src = src;                               // Set script source
        
        script.onload = () => resolve();                // Resolve on successful load
        script.onerror = () => reject(new Error(`Failed to load script: ${src}`));  // Reject on error
        
        document.head.appendChild(script);               // Inject into document head
    });
};
```

### 4. Theme Integration
Manages dynamic theme application and color scheme injection.

**Theme Management:**
```typescript
// Manages theme color injection for browser UI
settings.watch<string>('theme-color-sidebar-background', (value) => {
    const escapedValue = escapeHTML(value);          // Sanitize color value
    
    // Inject theme color meta tags for browser integration
    injectIntoHead('theme-color-sidebar-background', 
        `<meta name="msapplication-TileColor" content="${escapedValue}" />` +  // Windows tile color
        `<meta name="theme-color" content="${escapedValue}" />`                // Browser theme color
    );
});

// Manages animation disable functionality
if (process.env.DISABLE_ANIMATION) {
    // Inject CSS to disable all animations
    injectIntoHead('disable-animation', `
        <style>
            body, body * {
                animation: none !important;          // Disable CSS animations
            }
        </style>
    `);
}
```

### 5. Asset Management
Handles favicon and asset injection based on settings.

**Favicon Management:**
```typescript
// Manages favicon injection based on SVG support setting
settings.watch<boolean>('Assets_SvgFavicon_Enable', (value) => {
    const standardFavicons = `
        <link rel="icon" sizes="16x16" type="image/png" href=${getURL('assets/favicon_16.png')} />
        <link rel="icon" sizes="32x32" type="image/png" href=${getURL('assets/favicon_32.png')} />`;
    
    if (value) {
        // Include SVG favicon for modern browsers
        injectIntoHead('Assets_SvgFavicon_Enable', 
            `${standardFavicons}
            <link rel="icon" sizes="any" type="image/svg+xml" href=${getURL('assets/favicon.svg')} />`
        );
    } else {
        // Standard PNG favicons only
        injectIntoHead('Assets_SvgFavicon_Enable', standardFavicons);
    }
});
```

## Working Flows

### Head Injection Flow
```
Setting change → settings.watch() → 
injectIntoHead() → headInjections.add() → 
Emit change event → HTML modification
```

### Meta Tag Update Flow
```
User changes setting → Settings update → 
Watch callback triggered → Meta tag injection → 
Browser meta tag update
```

### Script Injection Flow
```
Script request → injectScript() → 
Create script element → Set content/source → 
Append to document → Execute script
```

### Theme Application Flow
```
Theme setting change → Color value update → 
Meta tag injection → Browser UI update → 
Visual theme change
```

## Integration Points

- **Settings System**: Watches for setting changes to trigger injections
- **Asset System**: Integrates with asset URLs and file management
- **Browser API**: Modifies document head and body dynamically
- **Theme System**: Applies theme colors and styling
- **Security System**: Sanitizes HTML content to prevent XSS

## Best Practices

1. **HTML Sanitization**: Always escape HTML content to prevent XSS attacks
2. **Resource Management**: Clean up injections when no longer needed
3. **Performance**: Use debouncing for frequent setting changes
4. **Error Handling**: Handle script loading failures gracefully
5. **Security**: Validate all injected content and sources
6. **Accessibility**: Ensure injected content meets accessibility standards

## Configuration

The UI Master system respects various settings:
- `Default_Referrer_Policy`: Browser referrer policy
- `Assets_SvgFavicon_Enable`: SVG favicon support
- `theme-color-sidebar-background`: Theme color for browser UI
- `Site_Name`: Application name for meta tags
- `Meta_language`: Language specification
- `Meta_robots`: Search engine crawling instructions

## Troubleshooting

**Common Issues:**
- **Meta Tags Not Applied**: Check setting watch callbacks
- **Scripts Not Loading**: Verify script injection logic
- **Theme Not Applied**: Check theme color settings
- **Favicon Issues**: Verify asset paths and SVG support

**Debug Tips:**
- Check browser developer tools for meta tag presence
- Monitor setting change events
- Verify HTML injection in page source
- Check for JavaScript errors in console
- Monitor network requests for external scripts
- Verify asset file existence and permissions

## Security Considerations

- **XSS Prevention**: All user content is escaped before injection
- **Content Validation**: Injected content is validated and sanitized
- **Source Verification**: External script sources are verified
- **CSP Compliance**: Content Security Policy considerations
- **Input Sanitization**: Settings values are properly escaped 