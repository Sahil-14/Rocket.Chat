# Rocket.Chat Theme System

## Overview
The Theme system provides comprehensive theming capabilities for Rocket.Chat, including CSS variables, color schemes, component styling, and responsive design. It manages the visual appearance and user experience across different themes and color modes.

## Architecture

```
Theme System
├── CSS Variables (Design tokens and color palette)
├── Component Styles (Individual component styling)
├── Responsive Design (Mobile and desktop adaptations)
├── Theme Switching (Light/dark mode support)
├── Legacy Support (Backward compatibility)
└── Asset Integration (Fonts and icons)
```

## Core Components

### 1. CSS Variables System
Centralized design tokens and color palette management using CSS custom properties.

**Color Palette:**
```css
:root {
    /*
    * Color palette - Primary colors for the application
    */
    --color-red: #f5455c;        /* Error and danger states */
    --color-yellow: #ffd21f;     /* Warning and alert states */
    --color-green: #2de0a5;      /* Success and positive states */
    
    /*
    * General Colors - Neutral colors for UI elements
    */
    --color-gray: #9ea2a8;       /* Medium gray for secondary text */
    --color-gray-medium: #cbced1; /* Light gray for borders and dividers */
    --color-gray-lightest: #f2f3f5; /* Very light gray for backgrounds */
    
    /*
    * Semantic Colors - Colors mapped to specific meanings
    */
    --rc-color-error: var(--color-red);      /* Error color alias */
    --rc-color-alert: var(--color-yellow);   /* Alert color alias */
    --rc-color-success: var(--color-green);  /* Success color alias */
    --rc-color-primary-light: var(--color-gray); /* Primary light color */
}
```

**Status Colors:**
```css
/*
* Status Colors - User status indicators
*/
--rc-status-online: var(--rc-color-success);     /* Online status - green */
--rc-status-away: var(--rc-color-alert);        /* Away status - yellow */
--rc-status-busy: var(--rc-color-error);        /* Busy status - red */
--rc-status-invisible: var(--color-gray-medium); /* Invisible status - gray */
```

**Typography Variables:**
```css
/*
* General Typography - Text sizing and font settings
*/
--body-font-family: -apple-system, blinkmacsystemfont, 'Segoe UI', roboto, oxygen, ubuntu, cantarell, 'Helvetica Neue', 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Meiryo UI', arial, sans-serif;

--text-small-size: 0.875rem;     /* Small text size for captions */
```

### 2. Layout and Spacing System
Manages consistent spacing, sizing, and layout across the application.

**Sidebar Dimensions:**
```css
/*
* Sidebar - Navigation panel dimensions and spacing
*/
--sidebar-width: 17.5rem;        /* Default sidebar width */
--sidebar-md-width: 20rem;       /* Medium screen sidebar width */
--sidebar-lg-width: 21rem;       /* Large screen sidebar width */
--sidebar-default-padding: 24px; /* Default sidebar padding */
--sidebar-small-default-padding: 16px; /* Small screen sidebar padding */
```

**Component Spacing:**
```css
/*
* Rooms List - Channel and room list styling
*/
--rooms-list-title-color: var(--rc-color-primary-light); /* Title text color */
--rooms-list-title-text-size: 0.75rem;                   /* Title text size */
--rooms-list-empty-text-color: var(--color-gray);        /* Empty state text color */
--rooms-list-empty-text-size: 0.75rem;                   /* Empty state text size */
```

### 3. Component-Specific Styling
Individual component styling with consistent design patterns.

**Message Box Styling:**
```css
/*
* Message Box - Input area styling
*/
--message-box-text-size: var(--input-font-size); /* Text size for message input */
```

**Flex Navigation:**
```css
/*
* Flex Nav - Flexible navigation styling
*/
--flex-nav-background: var(--color-gray-lightest); /* Navigation background color */
```

**Loading States:**
```css
/*
* Loading - Loading indicator styling
*/
--page-loading-background-light: var(--rcx-color-surface-tint, #f7f8fa); /* Light theme loading background */
--page-loading-background-dark: var(--rcx-color-surface-tint, #1f2329);   /* Dark theme loading background */
--loading-bounce-color-light: var(--rcx-color-font-default, #2f343d);    /* Light theme loading color */
--loading-bounce-color-dark: var(--rcx-color-font-default, #e4e7ea);     /* Dark theme loading color */
```

### 4. Theme Context and Responsiveness
Manages theme-specific styling and responsive behavior.

**Sidebar Theme Context:**
```css
.rcx-sidebar {
    &--main {
        --sidebar-background: var(--rcx-color-surface-tint, #262931); /* Main sidebar background */
    }
}
```

**Scrollbar Styling:**
```css
/*
* Scrollbar - Custom scrollbar appearance
*/
--custom-scrollbar-color: var(--rcx-color-stroke-dark, #6C737A); /* Scrollbar color */
```

## CSS Import Structure

The theme system uses a modular CSS import approach for organized styling:

**Main CSS File:**
```css
/* General - Base styles and variables */
@import url('imports/general/variables.css');    /* CSS variables and design tokens */
@import url('imports/general/reset.css');        /* CSS reset and normalization */
@import url('imports/general/base_old.css');     /* Legacy base styles */
@import url('imports/general/base.css');         /* Modern base styles */
@import url('imports/general/react-root.css');   /* React root styling */

/* Main - Core component styles */
@import url('imports/components/flex-nav.css');      /* Navigation styling */
@import url('imports/components/message-box.css');   /* Message input styling */
@import url('imports/components/emoji.css');         /* Emoji picker styling */
@import url('imports/components/loading.css');       /* Loading indicators */

/* Legacy theming - Backward compatibility */
@import url('imports/general/theme_old.css');        /* Legacy theme styles */
@import url('./vendor/fontello/css/fontello.css');   /* Icon font */
@import url('./rocketchat.font.css');                /* Custom font definitions */
@import url('../../../node_modules/@rocket.chat/fuselage/dist/fuselage.css'); /* Fuselage design system */
```

## Working Flows

### Theme Application Flow
```
CSS Variables defined → Component styles import → 
Theme context applied → Responsive breakpoints → 
Visual rendering
```

### Color Scheme Flow
```
Design tokens defined → Semantic color mapping → 
Component color application → Theme switching → 
Dynamic color updates
```

### Responsive Design Flow
```
Base styles defined → Media query breakpoints → 
Component adaptations → Layout adjustments → 
Responsive rendering
```

## Theme Switching

The theme system supports multiple color schemes:

**Light Theme:**
- Uses light backgrounds and dark text
- Higher contrast for readability
- Professional appearance

**Dark Theme:**
- Uses dark backgrounds and light text
- Reduced eye strain in low-light conditions
- Modern aesthetic

**Custom Themes:**
- User-defined color schemes
- Brand-specific styling
- Accessibility-focused themes

## Integration Points

- **Component System**: Provides styling for all UI components
- **Responsive System**: Adapts to different screen sizes
- **Accessibility**: Ensures proper contrast and readability
- **Design System**: Integrates with Fuselage design tokens
- **User Preferences**: Respects user theme choices

## Best Practices

1. **CSS Variables**: Use CSS custom properties for consistent theming
2. **Semantic Naming**: Name colors and variables by their purpose, not appearance
3. **Responsive Design**: Ensure themes work across all device sizes
4. **Accessibility**: Maintain proper contrast ratios for readability
5. **Performance**: Minimize CSS complexity and avoid deep selectors
6. **Maintainability**: Use consistent naming conventions and organization

## Configuration

The theme system can be configured through:
- CSS variable overrides
- Theme-specific CSS files
- User preference settings
- Brand customization options
- Accessibility settings

## Troubleshooting

**Common Issues:**
- **Colors Not Applied**: Check CSS variable definitions
- **Theme Not Switching**: Verify theme context classes
- **Responsive Issues**: Check media query breakpoints
- **Style Conflicts**: Review CSS specificity and cascade

**Debug Tips:**
- Inspect CSS variables in browser dev tools
- Check CSS import order and dependencies
- Verify theme context class application
- Monitor responsive breakpoint behavior
- Check for CSS conflicts and overrides

## Accessibility Features

- **High Contrast**: Support for high contrast themes
- **Color Blindness**: Color schemes that work for color-blind users
- **Font Scaling**: Responsive text sizing
- **Focus Indicators**: Clear focus states for keyboard navigation
- **Screen Reader**: Proper semantic markup and ARIA labels

## Performance Considerations

- **CSS Optimization**: Minimized and optimized CSS output
- **Critical CSS**: Inline critical styles for above-the-fold content
- **Lazy Loading**: Non-critical styles loaded asynchronously
- **CSS Variables**: Efficient theme switching without style recalculation
- **Responsive Images**: Optimized images for different screen densities 