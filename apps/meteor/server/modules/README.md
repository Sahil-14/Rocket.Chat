# Modules Directory Documentation

## 📦 Core Modules Overview

The `modules/` directory contains the **core system modules** that power Rocket.Chat's real-time communication, notifications, and system monitoring. These modules are fundamental to the application's functionality and provide the infrastructure for real-time features.

## 📁 Modules Directory Structure

```
modules/
├── streamer/                    # 🌊 Real-time streaming system
├── notifications/               # 📢 Notification management
├── watchers/                   # 👀 Database change watchers
├── listeners/                  # 🎧 Event listeners
└── core-apps/                  # 🔌 Core application modules
```

## 🔧 Core Modules Documentation

### **1. Streamer Module** (`streamer/`)
**Role**: Powers real-time communication and data broadcasting
- **Functionality**: Real-time data streaming, event broadcasting, client subscriptions
- **Key Features**: 
  - WebSocket-based streaming
  - Room-specific streams
  - User-specific streams
  - Global notification streams
- **Usage**: All real-time updates (messages, notifications, status changes)

#### **Streamer Architecture**
```typescript
// Core streamers
- 'notify-room': Room-specific events
- 'notify-user': User-specific notifications
- 'room-messages': Message updates
- 'notify-all': Global notifications
- 'notify-logged': Logged user notifications
```

#### **Streamer Usage Pattern**
```typescript
// Broadcasting events
StreamerCentral.instances.get('notify-room').emit(roomId, eventData);

// Client subscription
StreamerCentral.instances.get('notify-room').subscribe(roomId, callback);
```

### **2. Notifications Module** (`notifications/`)
**Role**: Manages all notification types and delivery
- **Functionality**: Notification creation, routing, delivery, management
- **Key Features**:
  - Push notifications
  - Email notifications
  - In-app notifications
  - Notification preferences
  - Notification history

#### **Notification Types**
```typescript
// Core notification types
- 'message': New message notifications
- 'mention': User mention notifications
- 'reaction': Message reaction notifications
- 'room': Room-related notifications
- 'user': User status notifications
- 'system': System notifications
```

#### **Notification Flow**
```typescript
// Notification creation
Notifications.createNotification({
    type: 'message',
    userId: targetUserId,
    roomId: roomId,
    data: { messageId, senderId }
});

// Notification delivery
Notifications.sendNotification(notification, channels);
```

### **3. Watchers Module** (`watchers/`)
**Role**: Monitors database changes and triggers events
- **Functionality**: Database change detection, event triggering, reactive updates
- **Key Features**:
  - MongoDB change streams
  - Collection watchers
  - Real-time reactivity
  - Performance optimization

#### **Watcher Types**
```typescript
// Database collection watchers
- Messages collection watcher
- Users collection watcher
- Rooms collection watcher
- Subscriptions collection watcher
- Settings collection watcher
```

#### **Watcher Implementation**
```typescript
// Collection change watcher
const watcher = new CollectionWatcher('messages', {
    onChange: (change) => {
        // Handle document changes
        StreamerCentral.instances.get('room-messages').emit(roomId, change);
    }
});
```

### **4. Listeners Module** (`listeners/`)
**Role**: Handles system events and triggers appropriate actions
- **Functionality**: Event listening, event processing, action triggering
- **Key Features**:
  - System event listeners
  - User action listeners
  - Integration event listeners
  - Custom event handlers

#### **Listener Types**
```typescript
// System event listeners
- User login/logout events
- Room join/leave events
- Message events
- File upload events
- Settings change events
```

#### **Listener Implementation**
```typescript
// Event listener registration
Listeners.add('user.login', async (userId) => {
    // Handle user login
    await updateUserStatus(userId, 'online');
    await notifyUserPresence(userId);
});
```

### **5. Core Apps Module** (`core-apps/`)
**Role**: Manages core application functionality
- **Functionality**: Core app initialization, lifecycle management, feature coordination
- **Key Features**:
  - App framework integration
  - Core feature management
  - App lifecycle hooks
  - Feature coordination

## 🔄 Module Interaction Flow

### **Real-time Communication Flow**
```mermaid
graph TD
    A[Database Change] --> B[Watchers Module]
    B --> C[Event Trigger]
    C --> D[Listeners Module]
    D --> E[Action Processing]
    E --> F[Notifications Module]
    F --> G[Streamer Module]
    G --> H[Client Updates]
```

### **Notification Flow**
```mermaid
graph TD
    A[Event Occurs] --> B[Notification Creation]
    B --> C[Notification Routing]
    C --> D[Delivery Channels]
    D --> E[Push Notifications]
    D --> F[Email Notifications]
    D --> G[In-app Notifications]
    E --> H[Client Receives]
    F --> H
    G --> H
```

## 🏗️ Module Architecture Patterns

### **Event-Driven Architecture**
```typescript
// Event emission
Modules.emit('user.message', { userId, roomId, messageId });

// Event listening
Modules.on('user.message', async (data) => {
    // Process message event
    await processMessageNotification(data);
});
```

### **Reactive Data Flow**
```typescript
// Database change → Watcher → Streamer → Client
const watcher = new DatabaseWatcher('messages');
watcher.onChange((change) => {
    StreamerCentral.instances.get('room-messages').emit(roomId, change);
});
```

### **Module Communication**
```typescript
// Inter-module communication
const notifications = Modules.get('notifications');
const streamer = Modules.get('streamer');

// Cross-module operations
await notifications.createNotification(data);
streamer.broadcast('notify-user', userId, notification);
```

## 🔧 Module Development Guidelines

### **Creating New Modules**
1. **Module Structure**:
   ```
   modules/new-module/
   ├── index.ts              # Module entry point
   ├── service.ts            # Module service
   ├── types.ts              # Type definitions
   ├── __tests__/            # Tests
   └── README.md             # Documentation
   ```

2. **Module Registration**:
   ```typescript
   // Register module
   Modules.register('new-module', NewModuleService);
   
   // Initialize module
   await Modules.initialize('new-module');
   ```

### **Module Best Practices**
- **Single Responsibility**: Each module has one clear purpose
- **Event-Driven**: Use events for inter-module communication
- **Error Handling**: Proper error handling and logging
- **Performance**: Optimize for real-time performance
- **Testing**: Comprehensive unit and integration tests

## 📊 Module Performance & Monitoring

### **Performance Metrics**
```typescript
// Module performance tracking
const metrics = {
    streamer: {
        connections: activeConnections,
        messagesPerSecond: messageRate,
        latency: averageLatency
    },
    notifications: {
        deliveryRate: successRate,
        queueSize: pendingNotifications
    },
    watchers: {
        changeRate: changesPerSecond,
        memoryUsage: memoryConsumption
    }
};
```

### **Module Health Checks**
```typescript
// Module health monitoring
const healthChecks = {
    streamer: await checkStreamerHealth(),
    notifications: await checkNotificationQueue(),
    watchers: await checkDatabaseWatchers()
};
```

## 🔍 Debugging & Troubleshooting

### **Module Debugging**
```typescript
// Enable module debugging
Modules.setDebugMode(true);

// Debug specific module
Modules.debug('streamer', true);

// Monitor module events
Modules.on('debug', (module, event, data) => {
    console.log(`[${module}] ${event}:`, data);
});
```

### **Common Issues**
1. **Streamer Connection Issues**: Check WebSocket connections and network
2. **Notification Delivery Failures**: Verify notification channels and permissions
3. **Watcher Performance**: Monitor database change stream performance
4. **Module Initialization Errors**: Check module dependencies and configuration

## 🎯 Key Takeaways

1. **Real-time Foundation**: Modules provide the foundation for real-time communication
2. **Event-Driven Design**: All modules communicate via events
3. **Reactive Architecture**: Database changes trigger real-time updates
4. **Scalable Design**: Modules can be optimized independently
5. **Performance Critical**: These modules handle high-frequency operations

The modules architecture ensures **reliable**, **scalable**, and **performant** real-time communication in Rocket.Chat. 