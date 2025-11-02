# Definitions Module Documentation

## Overview
The `definitions` folder contains TypeScript type definitions and interfaces specific to Rocket.Chat's client-side application. This module provides type safety, interface definitions, and global type augmentations that extend existing APIs and frameworks used within the application.

## Role and Purpose
- **Primary Role**: Provides TypeScript type definitions for the client application
- **Purpose**: Ensures type safety and provides intelliSense support for development
- **Integration**: Extends global APIs and provides custom type definitions

## Folder Structure

```
definitions/
├── global.d.ts
├── IRocketChatDesktop.ts
├── IOAuthProvider.ts
├── info.d.ts
├── cron.d.ts
├── css.d.ts
└── html.d.ts
```

## Key Type Definitions

### 1. Global Types (`global.d.ts`)
**Purpose**: Extends global browser APIs and provides compatibility types

**Key Features**:
- **Window Interface Extension**: Extends the Window interface with Rocket.Chat specific properties
- **WebRTC Compatibility**: Provides compatibility types for legacy WebRTC APIs
- **Navigator Extensions**: Extends Navigator interface with deprecated media APIs
- **Audio Context Support**: Provides compatibility for different audio context implementations

**Key Definitions**:
```typescript
interface Window {
  RocketChatDesktop?: IRocketChatDesktop;
  
  // WebRTC compatibility
  mozRTCPeerConnection?: RTCPeerConnection;
  webkitRTCPeerConnection?: RTCPeerConnection;
  
  // Audio context compatibility
  mozAudioContext?: AudioContext;
  webkitAudioContext?: AudioContext;
}

interface Navigator {
  // Legacy getUserMedia methods
  getUserMedia?: (constraints?, onSuccess?, onError?) => void;
  webkitGetUserMedia?: (constraints?, onSuccess?, onError?) => void;
  mozGetUserMedia?: (constraints?, onSuccess?, onError?) => void;
}
```

### 2. Rocket.Chat Desktop Interface (`IRocketChatDesktop.ts`)
**Purpose**: Defines the interface for Rocket.Chat desktop application integration

**Key Features**:
- **Desktop Integration**: Provides desktop app specific functionality
- **Outlook Integration**: Handles Outlook calendar integration
- **Video Chat Windows**: Manages internal video chat windows
- **Document Viewer**: Provides document viewing capabilities

**Interface Definition**:
```typescript
export interface IRocketChatDesktop {
  openInternalVideoChatWindow?: (url: string, options: { providerName: string | undefined }) => void;
  getOutlookEvents?: (date: Date) => Promise<OutlookEventsResponse>;
  setOutlookExchangeUrl?: (url: string, userId: string) => Promise<void>;
  hasOutlookCredentials?: () => Promise<boolean>;
  clearOutlookCredentials?: () => Promise<void> | void;
  openDocumentViewer?: (url: string, format: string, options: any) => void;
}
```

### 3. OAuth Provider Interface (`IOAuthProvider.ts`)
**Purpose**: Defines the interface for OAuth authentication providers

**Key Features**:
- **OAuth Integration**: Standardizes OAuth provider implementations
- **Credential Management**: Handles OAuth credential requests
- **Authentication Flow**: Defines OAuth authentication flow interface

**Interface Definition**:
```typescript
export interface IOAuthProvider {
  readonly name: string;
  requestCredential(
    options: Meteor.LoginWithExternalServiceOptions | undefined,
    credentialRequestCompleteCallback: (credentialTokenOrError?: string | Error) => void,
  ): void;
}
```

### 4. Application Info Types (`info.d.ts`)
**Purpose**: Provides type definitions for application information and metadata

**Features**:
- **App Metadata**: Application version and build information
- **Environment Info**: Environment-specific type definitions
- **Configuration Types**: Configuration and settings type definitions

### 5. Cron Job Types (`cron.d.ts`)
**Purpose**: Provides type definitions for cron job functionality

**Features**:
- **Cron Patterns**: Type definitions for cron expression patterns
- **Job Scheduling**: Scheduling interface type definitions
- **Job Management**: Job lifecycle management types

### 6. CSS Module Types (`css.d.ts`)
**Purpose**: Provides type definitions for CSS modules and styling

**Features**:
- **CSS Modules**: Type definitions for CSS module imports
- **Styled Components**: Styling system type definitions
- **Theme Types**: Theme and styling configuration types

### 7. HTML Types (`html.d.ts`)
**Purpose**: Provides type definitions for HTML-related functionality

**Features**:
- **HTML Elements**: Extended HTML element type definitions
- **Custom Elements**: Custom element type definitions
- **DOM Extensions**: DOM API extensions and enhancements

## Core Functionality

### Type Safety
- **Compile-time Validation**: Ensures type safety at compile time
- **IntelliSense Support**: Provides rich IDE support with autocompletion
- **Error Prevention**: Prevents type-related runtime errors
- **API Documentation**: Self-documenting code through types

### Browser Compatibility
- **Legacy API Support**: Provides types for legacy browser APIs
- **Cross-browser Compatibility**: Ensures compatibility across different browsers
- **Polyfill Support**: Type definitions for polyfills and shims
- **Progressive Enhancement**: Supports progressive enhancement patterns

### Integration Support
- **Desktop App**: Types for desktop application integration
- **OAuth Providers**: Standardized OAuth provider types
- **External Services**: Types for external service integrations
- **Plugin System**: Types for plugin and extension development

## Technical Implementation

### Module Declaration Pattern
```typescript
// Global module augmentation
declare global {
  interface Window {
    customProperty: CustomType;
  }
}

// Module-specific exports
export interface CustomInterface {
  property: string;
}
```

### Compatibility Handling
```typescript
// Deprecated API support
interface Navigator {
  /** @deprecated use navigator.mediaDevices.getUserMedia */
  getUserMedia?: LegacyGetUserMediaFunction;
}
```

### Extension Pattern
```typescript
// Extending existing interfaces
interface RTCPeerConnection {
  /** @deprecated use getReceivers() */
  getRemoteStreams(): MediaStream[];
}
```

## Usage Examples

### Using Desktop Integration Types
```typescript
import type { IRocketChatDesktop } from '../definitions/IRocketChatDesktop';

const useDesktopIntegration = () => {
  const desktop: IRocketChatDesktop | undefined = window.RocketChatDesktop;
  
  const openVideoChat = (url: string, provider: string) => {
    desktop?.openInternalVideoChatWindow?.(url, { providerName: provider });
  };
  
  const getOutlookEvents = async (date: Date) => {
    return await desktop?.getOutlookEvents?.(date);
  };
  
  return { openVideoChat, getOutlookEvents };
};
```

### Using OAuth Provider Types
```typescript
import type { IOAuthProvider } from '../definitions/IOAuthProvider';
import type { Meteor } from 'meteor/meteor';

class CustomOAuthProvider implements IOAuthProvider {
  readonly name = 'custom-oauth';
  
  requestCredential(
    options: Meteor.LoginWithExternalServiceOptions | undefined,
    callback: (credentialTokenOrError?: string | Error) => void
  ): void {
    // Implementation for OAuth credential request
  }
}
```

### Using Global Types
```typescript
// Using extended Window interface
if (window.RocketChatDesktop) {
  window.RocketChatDesktop.openDocumentViewer(url, format, options);
}

// Using WebRTC compatibility types
const RTCPeerConnection = window.RTCPeerConnection || 
  window.webkitRTCPeerConnection || 
  window.mozRTCPeerConnection;
```

## Best Practices

### Type Definition
- **Comprehensive Types**: Provide comprehensive type definitions
- **Documentation**: Include JSDoc comments for complex types
- **Deprecation**: Mark deprecated APIs appropriately
- **Versioning**: Version type definitions when APIs change

### Compatibility
- **Legacy Support**: Maintain support for legacy APIs
- **Progressive Enhancement**: Design for progressive enhancement
- **Fallback Handling**: Provide fallback type definitions
- **Cross-platform**: Consider cross-platform compatibility

### Maintenance
- **Regular Updates**: Keep type definitions up to date
- **Dependency Management**: Manage type definition dependencies
- **Breaking Changes**: Handle breaking changes carefully
- **Documentation**: Maintain comprehensive documentation

## Dependencies
- `meteor/meteor`: Meteor framework types
- `@types/node`: Node.js type definitions
- TypeScript compiler for type checking

## Error Handling
- **Type Validation**: Compile-time type validation
- **Runtime Checks**: Runtime type checking where necessary
- **Fallback Types**: Fallback types for unknown scenarios
- **Error Messages**: Clear error messages for type mismatches

## Security Considerations
- **Type Safety**: Ensures type safety for security-sensitive operations
- **API Validation**: Validates API interfaces and contracts
- **Input Validation**: Type-based input validation
- **Access Control**: Type definitions for access control

## Performance Considerations
- **Compile-time Only**: Type definitions don't affect runtime performance
- **Tree Shaking**: Compatible with tree shaking optimizations
- **Bundle Size**: No impact on bundle size
- **Development Speed**: Improves development speed with better tooling

## Future Enhancements
- **Advanced Types**: More sophisticated type definitions
- **Generic Types**: Enhanced generic type support
- **Utility Types**: Additional utility type definitions
- **Tool Integration**: Better integration with development tools
- **API Evolution**: Support for evolving APIs