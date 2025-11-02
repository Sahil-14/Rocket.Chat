# 🎣 Rocket.Chat Custom Hooks Architecture

## Overview
The `hooks/` directory is the **utility belt of Rocket.Chat's React components**. This is where all the custom React hooks live - reusable logic that components can use to access state, perform actions, and manage complex behaviors. Think of this as the "toolbox" that provides ready-to-use functionality for building the UI.

---

## 🎯 **Core Purpose & Responsibilities**

### **Primary Functions:**
1. **State Access Hooks** - Provide easy access to global state
2. **Action Hooks** - Provide functions for common actions
3. **Real-time Hooks** - Handle real-time data and updates
4. **UI Hooks** - Manage UI state and interactions
5. **Utility Hooks** - Provide common utility functions
6. **Integration Hooks** - Connect with external services
7. **Performance Hooks** - Optimize component performance

---

## 🏗️ **Directory Structure & Architecture**

```
hooks/
├── useUser.ts              # User data and actions
├── useSettings.ts          # Settings access and management
├── useAuthorization.ts     # Permission and role hooks
├── useTranslation.ts       # Internationalization hooks
├── useReactiveValue.ts     # Reactive data hooks
├── useLocalStorage.ts      # Local storage management
├── useDebounce.ts          # Debounced value hooks
├── useThrottle.ts          # Throttled action hooks
├── useClickOutside.ts      # Click outside detection
├── useKeyboardShortcuts.ts # Keyboard shortcut handling
├── useMediaQuery.ts        # Media query hooks
├── useIntersectionObserver.ts # Intersection observer
├── useLivechatInquiryStore.ts # Livechat inquiry state
├── useMessageSelection.ts  # Message selection state
├── useRoom.ts              # Room data and actions
├── useMessage.ts           # Message data and actions
├── useFileUpload.ts        # File upload hooks
├── useE2E.ts              # E2E encryption hooks
├── useNotifications.ts     # Notification hooks
├── useConnection.ts        # Connection status hooks
└── utils/                  # Hook utilities
    ├── createHook.ts       # Hook creation utilities
    ├── hookTypes.ts        # Hook type definitions
    └── hookUtils.ts        # Hook helper functions
```

---

## 🔄 **Hook Architecture & Data Flow**

### **Hook Hierarchy:**

```mermaid
graph TD
    A[🎨 Component] --> B[🎣 Custom Hook]
    B --> C[🎯 Provider Context]
    C --> D[📡 Real-time Data]
    D --> E[🖥️ Server]
    
    B --> F[⚙️ Local State]
    B --> G[🔄 Side Effects]
    B --> H[📊 Performance]
    
    F --> I[State Management]
    G --> J[API Calls]
    H --> K[Optimization]
    
    I --> L[UI Updates]
    J --> M[Data Fetching]
    K --> N[Performance Monitoring]
```

### **Hook Data Flow:**

```mermaid
sequenceDiagram
    participant Component as 🎨 Component
    participant Hook as 🎣 Custom Hook
    participant Context as 🎯 Context
    participant Server as 🖥️ Server
    participant UI as 🖥️ UI
    
    Component->>Hook: Use hook
    Hook->>Context: Get data from context
    Context->>Context: Process data
    Context-->>Hook: Return processed data
    Hook->>Hook: Apply local logic
    Hook-->>Component: Return hook value
    
    Component->>Component: Use hook data
    Component->>UI: Update UI
    
    alt Real-time Update
        Server->>Context: Send update
        Context->>Hook: Notify hook
        Hook->>Component: Update component
        Component->>UI: Update UI
    end
```

---

## 🎯 **Key Hooks & Their Roles**

### **1. State Access Hooks**

#### **useUser Hook (`useUser.ts`)**
**Purpose:** Provide easy access to user data and user-related actions.

**How it Works:**
1. **User Data Access** - Get current user information
2. **User Actions** - Provide user-related functions
3. **Real-time Updates** - Update when user data changes
4. **Permission Checks** - Check user permissions
5. **Session Management** - Handle user sessions

**Key Features:**
- **Current User** - Get current user data
- **User Actions** - Login, logout, update profile
- **Permission Checks** - Check user permissions
- **Real-time Updates** - Update user data live

**Usage Example:**
```typescript
const { user, userId, logout, hasPermission } = useUser();
```

**File References:**
- `useUser.ts` - User data and actions hook
- `useAuthorization.ts` - Permission checking hook

#### **useSettings Hook (`useSettings.ts`)**
**Purpose:** Provide access to application settings and configuration.

**How it Works:**
1. **Settings Access** - Get application settings
2. **Feature Toggles** - Check if features are enabled
3. **Settings Updates** - Update settings values
4. **Real-time Updates** - Update when settings change
5. **Default Values** - Provide default settings

**Key Features:**
- **Settings Access** - Get any application setting
- **Feature Toggles** - Check feature availability
- **Settings Updates** - Update settings
- **Real-time Updates** - Update when settings change

**Usage Example:**
```typescript
const { getSetting, hasSetting, updateSetting } = useSettings();
const isE2EEnabled = getSetting('E2E_Enable');
```

**File References:**
- `useSettings.ts` - Settings access hook
- `useFeatureFlag.ts` - Feature flag hook

### **2. Real-time Hooks**

#### **useReactiveValue Hook (`useReactiveValue.ts`)**
**Purpose:** Subscribe to reactive data and automatically update when data changes.

**How it Works:**
1. **Data Subscription** - Subscribe to reactive data sources
2. **Change Detection** - Detect when data changes
3. **Component Updates** - Update component when data changes
4. **Cleanup** - Clean up subscriptions on unmount
5. **Error Handling** - Handle subscription errors

**Key Features:**
- **Reactive Data** - Subscribe to Meteor reactive data
- **Automatic Updates** - Update when data changes
- **Memory Management** - Clean up subscriptions
- **Error Handling** - Handle subscription errors

**Usage Example:**
```typescript
const user = useReactiveValue(() => Users.findOneById(userId));
const messages = useReactiveValue(() => Messages.find({ rid: roomId }).fetch());
```

**File References:**
- `useReactiveValue.ts` - Reactive data hook
- `useSubscription.ts` - Subscription management hook

#### **useConnection Hook (`useConnection.ts`)**
**Purpose:** Monitor and manage real-time connection status.

**How it Works:**
1. **Connection Monitoring** - Monitor connection status
2. **Reconnection Logic** - Handle reconnection
3. **Connection Health** - Track connection quality
4. **Error Handling** - Handle connection errors
5. **Status Updates** - Update connection status

**Key Features:**
- **Connection Status** - Get current connection status
- **Reconnection** - Handle automatic reconnection
- **Connection Health** - Monitor connection quality
- **Error Recovery** - Recover from connection errors

**Usage Example:**
```typescript
const { connected, connecting, reconnect } = useConnection();
```

**File References:**
- `useConnection.ts` - Connection status hook
- `useReconnection.ts` - Reconnection logic hook

### **3. UI Interaction Hooks**

#### **useClickOutside Hook (`useClickOutside.ts`)**
**Purpose:** Detect clicks outside of a component.

**How it Works:**
1. **Event Listening** - Listen for click events
2. **Target Detection** - Check if click is outside target
3. **Callback Execution** - Execute callback when clicked outside
4. **Cleanup** - Clean up event listeners
5. **Performance** - Optimize event handling

**Key Features:**
- **Click Detection** - Detect clicks outside element
- **Callback Execution** - Execute custom callback
- **Performance** - Optimized event handling
- **Cleanup** - Automatic cleanup

**Usage Example:**
```typescript
const ref = useRef(null);
useClickOutside(ref, () => setIsOpen(false));
```

**File References:**
- `useClickOutside.ts` - Click outside detection
- `useFocusTrap.ts` - Focus trap hook

#### **useKeyboardShortcuts Hook (`useKeyboardShortcuts.ts`)**
**Purpose:** Handle keyboard shortcuts and hotkeys.

**How it Works:**
1. **Key Detection** - Detect key combinations
2. **Shortcut Mapping** - Map keys to actions
3. **Action Execution** - Execute shortcut actions
4. **Conflict Resolution** - Handle shortcut conflicts
5. **Cleanup** - Clean up event listeners

**Key Features:**
- **Key Combinations** - Handle complex key combinations
- **Action Mapping** - Map keys to actions
- **Conflict Resolution** - Handle shortcut conflicts
- **Performance** - Optimized key handling

**Usage Example:**
```typescript
useKeyboardShortcuts({
  'Ctrl+Enter': () => sendMessage(),
  'Escape': () => closeModal(),
});
```

**File References:**
- `useKeyboardShortcuts.ts` - Keyboard shortcuts hook
- `useHotkeys.ts` - Hotkey management hook

### **4. Performance Hooks**

#### **useDebounce Hook (`useDebounce.ts`)**
**Purpose:** Debounce values to prevent excessive updates.

**How it Works:**
1. **Value Tracking** - Track input values
2. **Timer Management** - Manage debounce timers
3. **Update Delaying** - Delay value updates
4. **Cleanup** - Clean up timers
5. **Performance** - Optimize update frequency

**Key Features:**
- **Value Debouncing** - Debounce any value
- **Timer Management** - Automatic timer cleanup
- **Performance** - Reduce update frequency
- **Customizable** - Configurable delay

**Usage Example:**
```typescript
const debouncedSearch = useDebounce(searchTerm, 300);
```

**File References:**
- `useDebounce.ts` - Debounced value hook
- `useThrottle.ts` - Throttled value hook

#### **useThrottle Hook (`useThrottle.ts`)**
**Purpose:** Throttle function calls to limit execution frequency.

**How it Works:**
1. **Function Tracking** - Track function calls
2. **Rate Limiting** - Limit execution rate
3. **Timer Management** - Manage throttle timers
4. **Cleanup** - Clean up timers
5. **Performance** - Optimize execution frequency

**Key Features:**
- **Function Throttling** - Throttle any function
- **Rate Limiting** - Limit execution rate
- **Timer Management** - Automatic timer cleanup
- **Customizable** - Configurable throttle rate

**Usage Example:**
```typescript
const throttledScroll = useThrottle(handleScroll, 100);
```

**File References:**
- `useThrottle.ts` - Throttled function hook
- `useMemo.ts` - Memoization hook

### **5. Feature-Specific Hooks**

#### **useRoom Hook (`useRoom.ts`)**
**Purpose:** Provide room data and room-related actions.

**How it Works:**
1. **Room Data Access** - Get room information
2. **Room Actions** - Provide room-related functions
3. **Member Management** - Handle room members
4. **Real-time Updates** - Update when room changes
5. **Permission Checks** - Check room permissions

**Key Features:**
- **Room Information** - Get room data
- **Room Actions** - Join, leave, create rooms
- **Member Management** - Handle room members
- **Permission Checks** - Check room permissions

**Usage Example:**
```typescript
const { room, members, joinRoom, leaveRoom } = useRoom(roomId);
```

**File References:**
- `useRoom.ts` - Room data and actions hook
- `useRoomMembers.ts` - Room members hook

#### **useMessage Hook (`useMessage.ts`)**
**Purpose:** Provide message data and message-related actions.

**How it Works:**
1. **Message Data Access** - Get message information
2. **Message Actions** - Provide message-related functions
3. **Message State** - Track message state
4. **Real-time Updates** - Update when message changes
5. **Permission Checks** - Check message permissions

**Key Features:**
- **Message Data** - Get message information
- **Message Actions** - Edit, delete, react to messages
- **Message State** - Track message state
- **Permission Checks** - Check message permissions

**Usage Example:**
```typescript
const { message, editMessage, deleteMessage, reactToMessage } = useMessage(messageId);
```

**File References:**
- `useMessage.ts` - Message data and actions hook
- `useMessageReactions.ts` - Message reactions hook

#### **useFileUpload Hook (`useFileUpload.ts`)**
**Purpose:** Handle file uploads and file-related operations.

**How it Works:**
1. **File Selection** - Handle file selection
2. **Upload Processing** - Process file uploads
3. **Progress Tracking** - Track upload progress
4. **Error Handling** - Handle upload errors
5. **State Management** - Manage upload state

**Key Features:**
- **File Selection** - Handle file picker
- **Upload Processing** - Process file uploads
- **Progress Tracking** - Track upload progress
- **Error Handling** - Handle upload errors

**Usage Example:**
```typescript
const { uploadFile, uploadProgress, uploadError } = useFileUpload();
```

**File References:**
- `useFileUpload.ts` - File upload hook
- `useFilePreview.ts` - File preview hook

---

## 🔄 **Hook Integration Patterns**

### **Hook Composition:**

```mermaid
graph TD
    A[🎨 Component] --> B[🎣 Custom Hook]
    B --> C[🎯 Context Hook]
    C --> D[📡 Real-time Hook]
    D --> E[⚙️ Settings Hook]
    E --> F[👤 User Hook]
    
    B --> G[🔄 Local State]
    B --> H[📊 Performance]
    B --> I[🔧 Utilities]
    
    G --> J[State Management]
    H --> K[Optimization]
    I --> L[Helper Functions]
    
    J --> M[UI Updates]
    K --> N[Performance Monitoring]
    L --> O[Utility Functions]
```

### **Hook Communication:**

```mermaid
sequenceDiagram
    participant Component as 🎨 Component
    participant Hook as 🎣 Custom Hook
    participant Context as 🎯 Context
    participant Server as 🖥️ Server
    participant UI as 🖥️ UI
    
    Component->>Hook: Use hook
    Hook->>Context: Get data
    Context->>Context: Process data
    Context-->>Hook: Return data
    Hook->>Hook: Apply logic
    Hook-->>Component: Return value
    
    Component->>Component: Use hook data
    Component->>UI: Update UI
    
    Server->>Context: Send update
    Context->>Hook: Notify hook
    Hook->>Component: Update component
    Component->>UI: Update UI
```

---

## 🔧 **Performance Optimizations**

### **1. Hook Optimization**
- **Memoization** - Cache expensive calculations
- **Selective Updates** - Only update when needed
- **Cleanup** - Clean up resources properly
- **Lazy Loading** - Load data on demand

### **2. State Management**
- **State Normalization** - Use normalized state
- **Update Batching** - Batch multiple updates
- **State Caching** - Cache frequently accessed state
- **Memory Management** - Clean up unused state

### **3. Real-time Efficiency**
- **Selective Subscriptions** - Subscribe only to needed data
- **Debounced Updates** - Batch rapid updates
- **Connection Management** - Handle connection issues
- **Error Recovery** - Recover from errors

---

## 🚀 **Integration Points**

### **1. With Room Views**
- **Room Data** - Provide room information
- **Message Data** - Provide message information
- **User Data** - Provide user information
- **Real-time Updates** - Provide real-time data

### **2. With Chat Library**
- **Message Actions** - Provide message functions
- **File Upload** - Provide upload functions
- **E2E Encryption** - Provide encryption functions
- **Real-time Integration** - Provide real-time functions

### **3. With Providers**
- **State Access** - Access provider state
- **State Updates** - Update provider state
- **Context Integration** - Integrate with contexts
- **Error Handling** - Handle provider errors

### **4. With Settings System**
- **Settings Access** - Access application settings
- **Feature Toggles** - Check feature availability
- **Settings Updates** - Update settings
- **Real-time Updates** - Update when settings change

---

## 🎯 **Key Design Principles**

### **1. Reusability**
- **Generic Design** - Design hooks for reuse
- **Composition** - Compose hooks together
- **Customization** - Allow hook customization
- **Documentation** - Clear hook documentation

### **2. Performance Focused**
- **Efficient Updates** - Minimize unnecessary updates
- **Memory Management** - Clean up resources
- **Caching Strategy** - Cache expensive operations
- **Lazy Loading** - Load data on demand

### **3. Developer Experience**
- **Easy to Use** - Simple hook APIs
- **Type Safety** - Full TypeScript support
- **Error Handling** - Clear error messages
- **Debugging Support** - Easy hook debugging

### **4. Extensible Architecture**
- **Plugin Support** - Easy to add new hooks
- **Custom Hooks** - Support custom hooks
- **Hook Composition** - Compose hooks together
- **API Integration** - Clean integration points

---

## 🔧 **Implementation Guidelines**

### **1. Hook Development**
- **Single Responsibility** - Each hook has one clear purpose
- **Error Handling** - Handle errors gracefully
- **Performance Monitoring** - Monitor hook performance
- **Cleanup** - Clean up resources properly

### **2. State Management**
- **State Normalization** - Use normalized state structure
- **Update Optimization** - Optimize state updates
- **Caching Strategy** - Cache frequently accessed data
- **Memory Management** - Clean up unused state

### **3. Real-time Integration**
- **Connection Management** - Handle connection issues
- **State Synchronization** - Keep state in sync
- **Error Recovery** - Recover from errors
- **Performance Monitoring** - Monitor real-time performance

### **4. Testing Strategy**
- **Unit Tests** - Test individual hooks
- **Integration Tests** - Test hook interactions
- **State Tests** - Test state changes
- **Performance Tests** - Test hook performance

---

## 📊 **Error Handling & Recovery**

### **1. Hook Errors**
- **State Errors** - Handle invalid state
- **Connection Errors** - Handle connection failures
- **Permission Errors** - Handle permission issues
- **API Errors** - Handle API failures

### **2. Recovery Strategies**
- **State Recovery** - Recover from state errors
- **Connection Recovery** - Reconnect on failure
- **Permission Recovery** - Refresh permissions
- **API Recovery** - Retry API calls

### **3. Error Reporting**
- **Error Logging** - Log hook errors
- **User Feedback** - Provide clear error messages
- **Error Analytics** - Track error patterns
- **Performance Impact** - Monitor error impact

This hooks architecture ensures reliable, performant, and maintainable custom hooks while providing excellent developer experience and component reusability. 