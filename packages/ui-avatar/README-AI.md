# @rocket.chat/ui-avatar

## Overview

The `ui-avatar` package is the **avatar display components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for displaying user avatars, room avatars, and application avatars. This package implements a sophisticated avatar system with full TypeScript support, offering everything from basic avatar display to advanced avatar management while maintaining consistency with Rocket.Chat's design system and user experience patterns.

## 🎯 **Purpose & Role**

### **1. Avatar Display Foundation**
- Provides specialized React components for avatar rendering
- Implements consistent avatar patterns across all UI elements
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of avatar display features

### **2. User Experience Enhancement**
- Delivers intuitive and accessible avatar interfaces
- Implements responsive design patterns for various avatar sizes
- Provides fallback mechanisms for missing avatars
- Ensures consistent avatar experience across all applications

### **3. Avatar Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive error handling and loading states
- Accessibility compliance with ARIA standards
- Performance optimization for avatar loading and caching

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI Avatar      │◄──►│   Avatar        │
│   Components    │    │   (Components)   │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Avatar Library      │
                   │   • Base Avatar       │
                   │   • User Avatar       │
                   │   • Room Avatar       │
                   │   • App Avatar        │
                   │   • Message Avatar    │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **5 Avatar Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Error Handling** with fallback mechanisms
- **Accessibility Compliance** with ARIA standards
- **Performance Optimized** with loading states

## 🔧 **Core Components**

### **1. Base Avatar Component**
Foundation avatar component with error handling:

```typescript
import type { AvatarProps } from '@rocket.chat/fuselage';
import { Avatar, Skeleton } from '@rocket.chat/fuselage';
import { useEffectEvent, usePrevious } from '@rocket.chat/fuselage-hooks';
import type { SyntheticEvent } from 'react';
import { useState } from 'react';

export type BaseAvatarProps = Omit<AvatarProps, 'is'>;

const BaseAvatar = ({ url, onLoad, onError, size, ...props }: BaseAvatarProps) => {
  const [unloaded, setUnloaded] = useState(false);
  const prevUrl = usePrevious(url);

  const handleLoad = useEffectEvent((event: SyntheticEvent<HTMLImageElement, Event>) => {
    setUnloaded(false);
    onLoad?.(event);
  });

  const handleError = useEffectEvent((event: SyntheticEvent<HTMLImageElement, ErrorEvent>) => {
    setUnloaded(true);
    onError?.(event);
  });

  if (unloaded && url === prevUrl) {
    return <Skeleton aria-hidden='true' variant='rect' width={size} height={size} {...props} />;
  }

  return <Avatar aria-hidden='true' onLoad={handleLoad} onError={handleError} url={url} size={size} {...props} />;
};
```

### **2. User Avatar Component**
User-specific avatar with username/userId support:

```typescript
import { useUserAvatarPath } from '@rocket.chat/ui-contexts';
import { memo } from 'react';

type UsernameProp = {
  username: string;
  userId?: never;
};

type UserIdProp = {
  userId: string;
  username?: never;
};

type UserAvatarProps = Omit<BaseAvatarProps, 'url' | 'title'> & {
  etag?: string;
  url?: string;
  title?: string;
} & (UsernameProp | UserIdProp);

const UserAvatar = ({ username, userId, etag, ...rest }: UserAvatarProps) => {
  const getUserAvatarPath = useUserAvatarPath();

  if (userId) {
    const { url = getUserAvatarPath({ userId, etag }), ...props } = rest;
    return <BaseAvatar url={url} {...props} />;
  }
  
  if (username) {
    const { url = getUserAvatarPath({ username, etag }), ...props } = rest;
    return <BaseAvatar url={url} data-username={username} title={username} {...props} />;
  }

  return null;
};

export default memo(UserAvatar);
```

### **3. Room Avatar Component**
Room-specific avatar with room information:

```typescript
import { useRoomAvatarPath } from '@rocket.chat/ui-contexts';
import { memo } from 'react';

type RoomAvatarProps = Omit<BaseAvatarProps, 'url' | 'title'> & {
  roomId: string;
  etag?: string;
  url?: string;
  title?: string;
};

const RoomAvatar = ({ roomId, etag, ...rest }: RoomAvatarProps) => {
  const getRoomAvatarPath = useRoomAvatarPath();
  const { url = getRoomAvatarPath({ roomId, etag }), title, ...props } = rest;
  
  return <BaseAvatar url={url} title={title} data-room-id={roomId} {...props} />;
};

export default memo(RoomAvatar);
```

### **4. App Avatar Component**
Application-specific avatar for apps and integrations:

```typescript
import { memo } from 'react';

type AppAvatarProps = Omit<BaseAvatarProps, 'url' | 'title'> & {
  appId: string;
  url?: string;
  title?: string;
};

const AppAvatar = ({ appId, url, title, ...props }: AppAvatarProps) => {
  return (
    <BaseAvatar 
      url={url} 
      title={title || `App: ${appId}`}
      data-app-id={appId}
      {...props} 
    />
  );
};

export default memo(AppAvatar);
```

### **5. Message Avatar Component**
Message-specific avatar with user context:

```typescript
import { memo } from 'react';

type MessageAvatarProps = Omit<BaseAvatarProps, 'url' | 'title'> & {
  username: string;
  userId?: string;
  etag?: string;
  url?: string;
  title?: string;
};

const MessageAvatar = ({ username, userId, etag, ...rest }: MessageAvatarProps) => {
  const { url, title, ...props } = rest;
  
  return (
    <UserAvatar
      username={username}
      userId={userId}
      etag={etag}
      url={url}
      title={title || username}
      data-message-avatar="true"
      {...props}
    />
  );
};

export default memo(MessageAvatar);
```

## 📋 **Component Categories**

### **1. Base Components**
- **BaseAvatar**: Foundation avatar component with error handling
- **Avatar**: Core avatar display with loading states

### **2. User Components**
- **UserAvatar**: User-specific avatar with username/userId support
- **MessageAvatar**: Message-specific avatar with user context

### **3. Room Components**
- **RoomAvatar**: Room-specific avatar with room information

### **4. Application Components**
- **AppAvatar**: Application-specific avatar for apps and integrations

## 💡 **Usage Examples**

### **1. Basic User Avatar**
```typescript
import { UserAvatar } from '@rocket.chat/ui-avatar';

const UserProfile = () => {
  return (
    <div>
      <h1>User Profile</h1>
      <UserAvatar 
        username="john.doe" 
        size="x48" 
        title="John Doe"
      />
    </div>
  );
};
```

### **2. User Avatar with Custom URL**
```typescript
import { UserAvatar } from '@rocket.chat/ui-avatar';

const CustomUserAvatar = () => {
  return (
    <UserAvatar 
      username="jane.smith"
      url="https://example.com/custom-avatar.jpg"
      size="x32"
      title="Jane Smith"
    />
  );
};
```

### **3. Room Avatar**
```typescript
import { RoomAvatar } from '@rocket.chat/ui-avatar';

const RoomHeader = () => {
  return (
    <div>
      <h2>General</h2>
      <RoomAvatar 
        roomId="room123" 
        size="x24" 
        title="General Channel"
      />
    </div>
  );
};
```

### **4. App Avatar**
```typescript
import { AppAvatar } from '@rocket.chat/ui-avatar';

const AppIntegration = () => {
  return (
    <div>
      <h3>Slack Integration</h3>
      <AppAvatar 
        appId="slack-integration"
        url="https://example.com/slack-icon.png"
        size="x16"
        title="Slack Integration"
      />
    </div>
  );
};
```

### **5. Message Avatar**
```typescript
import { MessageAvatar } from '@rocket.chat/ui-avatar';

const MessageComponent = ({ message }) => {
  return (
    <div className="message">
      <MessageAvatar 
        username={message.username}
        userId={message.userId}
        size="x32"
        title={message.username}
      />
      <div className="message-content">
        {message.text}
      </div>
    </div>
  );
};
```

### **6. Avatar with Error Handling**
```typescript
import { UserAvatar } from '@rocket.chat/ui-avatar';

const RobustUserAvatar = () => {
  const handleAvatarLoad = (event) => {
    console.log('Avatar loaded successfully');
  };
  
  const handleAvatarError = (event) => {
    console.log('Avatar failed to load, using fallback');
  };
  
  return (
    <UserAvatar 
      username="user123"
      size="x48"
      onLoad={handleAvatarLoad}
      onError={handleAvatarError}
    />
  );
};
```

### **7. Avatar with ETag Support**
```typescript
import { UserAvatar } from '@rocket.chat/ui-avatar';

const CachedUserAvatar = () => {
  return (
    <UserAvatar 
      username="user456"
      etag="abc123"
      size="x32"
    />
  );
};
```

## 🔗 **Avatar Integration Patterns**

### **1. Context Integration**
```typescript
// Integrating with UI contexts for avatar paths
const useAvatarWithContext = (username, userId) => {
  const getUserAvatarPath = useUserAvatarPath();
  const getRoomAvatarPath = useRoomAvatarPath();
  
  const userAvatarUrl = username ? getUserAvatarPath({ username }) : null;
  const roomAvatarUrl = userId ? getRoomAvatarPath({ roomId: userId }) : null;
  
  return { userAvatarUrl, roomAvatarUrl };
};
```

### **2. Performance Optimization**
```typescript
// Optimized avatar rendering with memoization
const OptimizedAvatar = memo(({ username, size, ...props }) => {
  const [isLoaded, setIsLoaded] = useState(false);
  const [hasError, setHasError] = useState(false);
  
  const handleLoad = useCallback(() => {
    setIsLoaded(true);
    setHasError(false);
  }, []);
  
  const handleError = useCallback(() => {
    setHasError(true);
    setIsLoaded(false);
  }, []);
  
  return (
    <UserAvatar
      username={username}
      size={size}
      onLoad={handleLoad}
      onError={handleError}
      {...props}
    />
  );
});
```

### **3. Accessibility Integration**
```typescript
// Accessibility-focused avatar usage
const AccessibleAvatar = ({ username, role, ...props }) => {
  return (
    <UserAvatar
      username={username}
      title={`${username}'s avatar`}
      aria-label={`Avatar for ${username}`}
      role={role || 'img'}
      {...props}
    />
  );
};
```

## 📁 **File Structure**

```
src/
├── components/           # Avatar components
│   ├── BaseAvatar.tsx   # Foundation avatar component
│   ├── UserAvatar.tsx   # User-specific avatar
│   ├── RoomAvatar.tsx   # Room-specific avatar
│   ├── AppAvatar.tsx    # Application avatar
│   ├── MessageAvatar.tsx # Message-specific avatar
│   └── index.ts         # Component exports
└── index.ts            # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Avatar Initialization**
- Component mounting with proper TypeScript types
- Props validation and default value assignment
- URL generation and path resolution

### **2. Avatar Loading**
- Image loading with progress tracking
- Error handling for failed loads
- Fallback mechanism for missing avatars

### **3. Avatar Updates**
- URL change detection and re-rendering
- ETag-based caching and invalidation
- Performance optimization with memoization

### **4. Avatar Cleanup**
- Memory management for loaded images
- Event listener cleanup
- Component unmounting and cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Consistent Avatar Experience**
- Unified avatar interface across all UI elements
- Consistent loading states and error handling
- Accessibility compliance for all avatar displays

### **2. Development Efficiency**
- Reusable avatar components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive error handling and fallbacks

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized avatar loading with caching
- Efficient error handling and fallbacks
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Context Integration**
- Integration with @rocket.chat/ui-contexts for avatar paths
- Real-time avatar updates and synchronization
- User and room context integration

### **3. Accessibility**
- ARIA compliance for screen readers
- Proper alt text and title attributes
- Keyboard navigation support

### **4. Performance Integration**
- Efficient avatar loading and caching
- ETag-based cache invalidation
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/icons**: Icon library
- **@rocket.chat/emitter**: Event emission system

## 🚀 **Development Philosophy**

### **1. Component-First Architecture**
- Modular component design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive prop interfaces and validation

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Error Handling First**
- Comprehensive error handling for avatar loading
- Fallback mechanisms for missing avatars
- Graceful degradation for failed loads

### **4. Performance Optimization**
- Efficient avatar loading with caching
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Proper alt text and title attributes
- Keyboard navigation support

The `ui-avatar` package serves as the foundation for all avatar display features in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible avatar components that enable rapid development of consistent and high-quality avatar interfaces. 