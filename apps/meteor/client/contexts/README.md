# Contexts Module Documentation

## Overview
The `contexts` folder contains React Context providers and hooks that manage global application state across the Rocket.Chat client. These contexts provide centralized state management for various application features including calls, apps, emoji picker, omnichannel, and image gallery functionality.

## Role and Purpose
- **Primary Role**: Provides global state management through React Context API
- **Purpose**: Centralizes application state and provides consistent data access patterns
- **Integration**: Enables components throughout the application to access shared state without prop drilling

## Folder Structure

```
contexts/
├── hooks/
│   ├── useAppsReload.ts
│   └── useAppsResult.ts
├── AppsContext.tsx
├── CallContext.ts
├── EmojiPickerContext.ts
├── ImageGalleryContext.ts
└── OmnichannelContext.ts
```

## Key Contexts

### 1. CallContext (`CallContext.ts`)
**Purpose**: Manages VoIP call state and functionality across the application

**Key Features**:
- **Call State Management**: Tracks call status (enabled, ready, error states)
- **Audio Device Control**: Manages microphone and speaker selection
- **Call Actions**: Provides mute, unmute, hold, resume, end call functions
- **Queue Management**: Handles call queue status and counter
- **Network Status**: Monitors online/offline connectivity
- **Room Management**: Handles call room creation and closure

**State Types**:
- `CallContextDisabled`: When VoIP is not enabled
- `CallContextReady`: When VoIP is ready for use
- `CallContextError`: When VoIP encounters errors
- `CallContextEnabled`: When VoIP is enabled but not ready

**Key Hooks**:
- `useIsCallEnabled()`: Check if calls are enabled
- `useIsCallReady()`: Check if call system is ready
- `useCallActions()`: Access call control functions
- `useCallerInfo()`: Get current caller information
- `useVoipOutboundStates()`: Check outbound call permissions
- `useVoipNetworkStatus()`: Get network connectivity status

### 2. AppsContext (`AppsContext.tsx`)
**Purpose**: Manages Rocket.Chat apps marketplace and installed apps state

**Key Features**:
- **App Management**: Handles installed, marketplace, and private apps
- **App Orchestration**: Provides app installation, updates, and configuration
- **Marketplace Integration**: Manages app discovery and installation
- **Settings Management**: Handles app-specific settings
- **Permission Management**: Manages app permissions and grants

**State Structure**:
```typescript
type AppsContextValue = {
  installedApps: AsyncState<{ apps: App[] }>;
  marketplaceApps: AsyncState<{ apps: App[] }>;
  privateApps: AsyncState<{ apps: App[] }>;
  reload: () => Promise<void>;
  orchestrator?: IAppsOrchestrator;
  privateAppsEnabled: boolean;
};
```

**Key Hooks**:
- `useAppsReload()`: Reload apps data
- `useAppsResult()`: Access complete apps context

### 3. EmojiPickerContext (`EmojiPickerContext.ts`)
**Purpose**: Manages emoji picker state and functionality

**Key Features**:
- **Emoji Selection**: Handles emoji picker open/close state
- **Recent Emojis**: Manages recently used emojis
- **Category Management**: Handles emoji category navigation
- **Preview Functionality**: Provides emoji preview capabilities
- **Tone Selection**: Manages skin tone preferences
- **Quick Reactions**: Handles quick reaction emojis

**State Structure**:
```typescript
type EmojiPickerContextValue = {
  open: (ref: Element, callback: (emoji: string) => void) => void;
  isOpen: boolean;
  close: () => void;
  emojiToPreview: { emoji: string; name: string } | null;
  handlePreview: (emoji: string, name: string) => void;
  handleRemovePreview: () => void;
  addRecentEmoji: (emoji: string) => void;
  emojiListByCategory: EmojiPickerItem[];
  recentEmojis: string[];
  setRecentEmojis: (emoji: string[]) => void;
  actualTone: number;
  currentCategory: string;
  setCurrentCategory: (category: string) => void;
  customItemsLimit: number;
  setCustomItemsLimit: (limit: number) => void;
  setActualTone: (tone: number) => void;
  quickReactions: { emoji: string; image: string }[];
  categoriesIndexes: CategoriesIndexes;
};
```

**Key Hooks**:
- `useEmojiPicker()`: Access picker open/close functions
- `usePreviewEmoji()`: Access emoji preview functionality
- `useEmojiPickerData()`: Access emoji data and state

### 4. OmnichannelContext (`OmnichannelContext.ts`)
**Purpose**: Manages omnichannel (live chat) functionality and state

**Key Features**:
- **Inquiry Management**: Handles incoming chat inquiries
- **Agent Availability**: Tracks agent availability status
- **Routing Configuration**: Manages call routing settings
- **Queue Management**: Handles omnichannel queue display
- **Priority Management**: Manages live chat priorities
- **Enterprise Features**: Handles enterprise-specific functionality

**State Structure**:
```typescript
type OmnichannelContextValue = {
  inquiries: Inquiries;
  enabled: boolean;
  isEnterprise: boolean;
  agentAvailable: boolean;
  routeConfig?: OmichannelRoutingConfig;
  showOmnichannelQueueLink: boolean;
  isOverMacLimit: boolean;
  livechatPriorities: {
    data: Serialized<ILivechatPriority>[];
    isLoading: boolean;
    isError: boolean;
    enabled: boolean;
  };
};
```

### 5. ImageGalleryContext (`ImageGalleryContext.ts`)
**Purpose**: Manages image gallery modal state and functionality

**Key Features**:
- **Image Display**: Handles image gallery modal open/close
- **Image Navigation**: Manages current image selection
- **Modal State**: Controls gallery modal visibility

**State Structure**:
```typescript
type ImageGalleryContextValue = {
  imageId: string;
  isOpen: boolean;
  onClose: () => void;
};
```

## Hooks Directory

### useAppsReload.ts
**Purpose**: Provides a hook to reload apps data
**Usage**: `const reload = useAppsReload();`

### useAppsResult.ts
**Purpose**: Provides access to the complete apps context
**Usage**: `const appsContext = useAppsResult();`

## Technical Implementation

### Context Pattern
- Uses React's `createContext` for state creation
- Implements TypeScript for type safety
- Provides custom hooks for easy context consumption
- Implements error boundaries for context usage

### State Management
- **Async State Handling**: Uses `AsyncState` pattern for loading states
- **Error Handling**: Comprehensive error state management
- **Loading States**: Proper loading state indicators
- **Optimistic Updates**: Immediate UI updates with background sync

### Performance Optimizations
- **Context Splitting**: Separate contexts for different features
- **Memoization**: Uses `useMemo` and `useCallback` for performance
- **Selective Updates**: Only updates components that depend on changed state
- **Lazy Loading**: Contexts are loaded only when needed

## Usage Examples

### Using Call Context
```typescript
import { useIsCallEnabled, useCallActions } from '../contexts/CallContext';

const MyComponent = () => {
  const isCallEnabled = useIsCallEnabled();
  const callActions = useCallActions();
  
  const handleMute = () => {
    callActions.mute();
  };
  
  return (
    <div>
      {isCallEnabled && <button onClick={handleMute}>Mute</button>}
    </div>
  );
};
```

### Using Apps Context
```typescript
import { useAppsReload, useAppsResult } from '../contexts/hooks';

const AppsComponent = () => {
  const { installedApps, reload } = useAppsResult();
  const reloadApps = useAppsReload();
  
  const handleReload = () => {
    reloadApps();
  };
  
  return (
    <div>
      {installedApps.value?.apps.map(app => (
        <div key={app.id}>{app.name}</div>
      ))}
    </div>
  );
};
```

### Using Emoji Picker Context
```typescript
import { useEmojiPicker, useEmojiPickerData } from '../contexts/EmojiPickerContext';

const EmojiComponent = () => {
  const { open, isOpen, close } = useEmojiPicker();
  const { addRecentEmoji, recentEmojis } = useEmojiPickerData();
  
  const handleEmojiSelect = (emoji: string) => {
    addRecentEmoji(emoji);
    close();
  };
  
  return (
    <div>
      <button onClick={() => open(element, handleEmojiSelect)}>
        Open Emoji Picker
      </button>
    </div>
  );
};
```

## Error Handling
- **Context Not Found**: Throws errors when contexts are used outside providers
- **Invalid State**: Handles invalid context states gracefully
- **Async Errors**: Proper error handling for async operations
- **Type Safety**: TypeScript ensures type safety across contexts

## Best Practices
- **Provider Hierarchy**: Maintain proper context provider hierarchy
- **Hook Usage**: Always use provided hooks instead of direct context access
- **Error Boundaries**: Wrap context consumers in error boundaries
- **Performance**: Use React.memo for components that consume contexts
- **Testing**: Mock contexts for unit testing components

## Dependencies
- `react`: Core React functionality
- `@rocket.chat/core-typings`: Type definitions
- `@rocket.chat/ui-contexts`: UI context utilities
- `@rocket.chat/apps-engine`: Apps engine integration

## Future Enhancements
- **Context Persistence**: Add persistence layer for context state
- **Context DevTools**: Enhanced debugging tools for context state
- **Context Middleware**: Add middleware support for context actions
- **Context Analytics**: Add analytics tracking for context usage 