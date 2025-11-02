# Hooks Directory Documentation

## 🪝 Application Hooks & Monitoring Overview

The `hooks/` directory contains **application hooks and monitoring systems** for Rocket.Chat. These hooks provide event interception, monitoring, and callback mechanisms for various application events.

## 📁 Hooks Directory Structure

```
hooks/
├── index.ts                       # 🚀 Hooks system initialization
└── sauMonitorHooks.ts             # 📊 SAU (Server Activity Usage) monitoring hooks
```

## 🔧 Core Hooks Components Documentation

### **1. Hooks System Initialization** (`index.ts`)
**Role**: Initializes the hooks system
- **Functionality**: Hook registration, event management, callback handling
- **Key Features**:
  - Hook registration
  - Event management
  - Callback handling
  - Hook lifecycle

#### **Hooks System Implementation**
```typescript
// Hooks system initialization
import { sauMonitorHooks } from './sauMonitorHooks';

// Initialize hooks system
const initializeHooks = () => {
    // Register SAU monitoring hooks
    sauMonitorHooks.register();
    
    Logger.info('Hooks system initialized');
};

// Export hooks
export { sauMonitorHooks };
export default initializeHooks;
```

### **2. SAU Monitor Hooks** (`sauMonitorHooks.ts`)
**Role**: Server Activity Usage monitoring hooks
- **Functionality**: Activity tracking, usage monitoring, performance metrics
- **Key Features**:
  - User activity tracking
  - Server usage monitoring
  - Performance metrics collection
  - Activity reporting

#### **SAU Monitor Hooks Implementation**
```typescript
// SAU (Server Activity Usage) monitoring hooks
class SAUMonitorHooks {
    private hooks: Map<string, Function[]> = new Map();
    private metrics: any = {};
    
    constructor() {
        this.initializeMetrics();
    }
    
    // Register all SAU monitoring hooks
    register() {
        this.registerUserActivityHooks();
        this.registerMessageHooks();
        this.registerRoomHooks();
        this.registerServerHooks();
        
        Logger.info('SAU monitoring hooks registered');
    }
    
    // Initialize metrics collection
    private initializeMetrics() {
        this.metrics = {
            userActivity: {
                activeUsers: 0,
                totalLogins: 0,
                averageSessionTime: 0
            },
            messageActivity: {
                totalMessages: 0,
                messagesPerHour: 0,
                averageMessageLength: 0
            },
            roomActivity: {
                totalRooms: 0,
                activeRooms: 0,
                averageRoomMembers: 0
            },
            serverActivity: {
                uptime: 0,
                memoryUsage: 0,
                cpuUsage: 0
            }
        };
    }
    
    // Register user activity hooks
    private registerUserActivityHooks() {
        // User login hook
        this.addHook('user.login', async (user: any) => {
            try {
                await this.trackUserLogin(user);
                Logger.debug('User login tracked', { userId: user._id });
            } catch (error) {
                Logger.error('Failed to track user login:', error);
            }
        });
        
        // User logout hook
        this.addHook('user.logout', async (user: any) => {
            try {
                await this.trackUserLogout(user);
                Logger.debug('User logout tracked', { userId: user._id });
            } catch (error) {
                Logger.error('Failed to track user logout:', error);
            }
        });
        
        // User status change hook
        this.addHook('user.statusChange', async (user: any, status: string) => {
            try {
                await this.trackUserStatusChange(user, status);
                Logger.debug('User status change tracked', { userId: user._id, status });
            } catch (error) {
                Logger.error('Failed to track user status change:', error);
            }
        });
    }
    
    // Register message hooks
    private registerMessageHooks() {
        // Message sent hook
        this.addHook('message.sent', async (message: any) => {
            try {
                await this.trackMessageSent(message);
                Logger.debug('Message sent tracked', { messageId: message._id });
            } catch (error) {
                Logger.error('Failed to track message sent:', error);
            }
        });
        
        // Message edited hook
        this.addHook('message.edited', async (message: any) => {
            try {
                await this.trackMessageEdited(message);
                Logger.debug('Message edited tracked', { messageId: message._id });
            } catch (error) {
                Logger.error('Failed to track message edited:', error);
            }
        });
        
        // Message deleted hook
        this.addHook('message.deleted', async (message: any) => {
            try {
                await this.trackMessageDeleted(message);
                Logger.debug('Message deleted tracked', { messageId: message._id });
            } catch (error) {
                Logger.error('Failed to track message deleted:', error);
            }
        });
    }
    
    // Register room hooks
    private registerRoomHooks() {
        // Room created hook
        this.addHook('room.created', async (room: any) => {
            try {
                await this.trackRoomCreated(room);
                Logger.debug('Room created tracked', { roomId: room._id });
            } catch (error) {
                Logger.error('Failed to track room created:', error);
            }
        });
        
        // User joined room hook
        this.addHook('room.userJoined', async (room: any, user: any) => {
            try {
                await this.trackUserJoinedRoom(room, user);
                Logger.debug('User joined room tracked', { roomId: room._id, userId: user._id });
            } catch (error) {
                Logger.error('Failed to track user joined room:', error);
            }
        });
        
        // User left room hook
        this.addHook('room.userLeft', async (room: any, user: any) => {
            try {
                await this.trackUserLeftRoom(room, user);
                Logger.debug('User left room tracked', { roomId: room._id, userId: user._id });
            } catch (error) {
                Logger.error('Failed to track user left room:', error);
            }
        });
    }
    
    // Register server hooks
    private registerServerHooks() {
        // Server startup hook
        this.addHook('server.startup', async () => {
            try {
                await this.trackServerStartup();
                Logger.debug('Server startup tracked');
            } catch (error) {
                Logger.error('Failed to track server startup:', error);
            }
        });
        
        // Server shutdown hook
        this.addHook('server.shutdown', async () => {
            try {
                await this.trackServerShutdown();
                Logger.debug('Server shutdown tracked');
            } catch (error) {
                Logger.error('Failed to track server shutdown:', error);
            }
        });
        
        // Periodic metrics collection
        setInterval(async () => {
            try {
                await this.collectPeriodicMetrics();
            } catch (error) {
                Logger.error('Failed to collect periodic metrics:', error);
            }
        }, 60000); // Every minute
    }
    
    // Add hook
    addHook(eventName: string, callback: Function) {
        if (!this.hooks.has(eventName)) {
            this.hooks.set(eventName, []);
        }
        
        this.hooks.get(eventName)!.push(callback);
    }
    
    // Execute hooks for event
    async executeHooks(eventName: string, ...args: any[]) {
        const hooks = this.hooks.get(eventName);
        if (!hooks) return;
        
        for (const hook of hooks) {
            try {
                await hook(...args);
            } catch (error) {
                Logger.error(`Hook execution failed for ${eventName}:`, error);
            }
        }
    }
    
    // Track user login
    private async trackUserLogin(user: any) {
        this.metrics.userActivity.totalLogins++;
        this.metrics.userActivity.activeUsers++;
        
        // Store user session start
        await UserSessions.insert({
            userId: user._id,
            startTime: new Date(),
            status: 'active'
        });
    }
    
    // Track user logout
    private async trackUserLogout(user: any) {
        this.metrics.userActivity.activeUsers = Math.max(0, this.metrics.userActivity.activeUsers - 1);
        
        // Update user session
        await UserSessions.update(
            { userId: user._id, status: 'active' },
            {
                $set: {
                    endTime: new Date(),
                    status: 'inactive'
                }
            }
        );
    }
    
    // Track user status change
    private async trackUserStatusChange(user: any, status: string) {
        await UserStatusHistory.insert({
            userId: user._id,
            status,
            timestamp: new Date()
        });
    }
    
    // Track message sent
    private async trackMessageSent(message: any) {
        this.metrics.messageActivity.totalMessages++;
        
        // Calculate average message length
        const currentAvg = this.metrics.messageActivity.averageMessageLength;
        const messageLength = message.msg.length;
        const totalMessages = this.metrics.messageActivity.totalMessages;
        
        this.metrics.messageActivity.averageMessageLength = 
            (currentAvg * (totalMessages - 1) + messageLength) / totalMessages;
    }
    
    // Track message edited
    private async trackMessageEdited(message: any) {
        await MessageEditHistory.insert({
            messageId: message._id,
            editedAt: new Date(),
            originalContent: message.originalContent,
            newContent: message.msg
        });
    }
    
    // Track message deleted
    private async trackMessageDeleted(message: any) {
        await MessageDeleteHistory.insert({
            messageId: message._id,
            deletedAt: new Date(),
            deletedBy: message.deletedBy,
            originalContent: message.msg
        });
    }
    
    // Track room created
    private async trackRoomCreated(room: any) {
        this.metrics.roomActivity.totalRooms++;
        this.metrics.roomActivity.activeRooms++;
    }
    
    // Track user joined room
    private async trackUserJoinedRoom(room: any, user: any) {
        await RoomMembershipHistory.insert({
            roomId: room._id,
            userId: user._id,
            action: 'joined',
            timestamp: new Date()
        });
    }
    
    // Track user left room
    private async trackUserLeftRoom(room: any, user: any) {
        await RoomMembershipHistory.insert({
            roomId: room._id,
            userId: user._id,
            action: 'left',
            timestamp: new Date()
        });
    }
    
    // Track server startup
    private async trackServerStartup() {
        this.metrics.serverActivity.startTime = new Date();
        this.metrics.serverActivity.uptime = 0;
        
        await ServerActivity.insert({
            event: 'startup',
            timestamp: new Date(),
            metrics: this.metrics
        });
    }
    
    // Track server shutdown
    private async trackServerShutdown() {
        const uptime = Date.now() - this.metrics.serverActivity.startTime.getTime();
        this.metrics.serverActivity.uptime = uptime;
        
        await ServerActivity.insert({
            event: 'shutdown',
            timestamp: new Date(),
            metrics: this.metrics
        });
    }
    
    // Collect periodic metrics
    private async collectPeriodicMetrics() {
        // Update server metrics
        this.metrics.serverActivity.memoryUsage = process.memoryUsage();
        this.metrics.serverActivity.cpuUsage = process.cpuUsage();
        
        // Calculate messages per hour
        const oneHourAgo = new Date(Date.now() - 60 * 60 * 1000);
        const recentMessages = await Messages.count({
            ts: { $gte: oneHourAgo }
        });
        this.metrics.messageActivity.messagesPerHour = recentMessages;
        
        // Update active users count
        const activeUsers = await Users.count({
            lastLogin: { $gte: new Date(Date.now() - 15 * 60 * 1000) } // Last 15 minutes
        });
        this.metrics.userActivity.activeUsers = activeUsers;
        
        // Store periodic metrics
        await ServerActivity.insert({
            event: 'periodic',
            timestamp: new Date(),
            metrics: this.metrics
        });
    }
    
    // Get current metrics
    getMetrics() {
        return { ...this.metrics };
    }
    
    // Get metrics history
    async getMetricsHistory(limit: number = 100) {
        return await ServerActivity.find({}, {
            sort: { timestamp: -1 },
            limit
        }).fetch();
    }
}

// Export SAU monitor hooks instance
export const sauMonitorHooks = new SAUMonitorHooks();
```

## 🔄 Hooks Flow Patterns

### **Hook Registration Pattern**
```typescript
// Hook registration pattern
const hookRegistrationPattern = (eventName: string, callback: Function) => {
    // Validate event name
    if (!eventName || typeof eventName !== 'string') {
        throw new Error('Invalid event name');
    }
    
    // Validate callback
    if (typeof callback !== 'function') {
        throw new Error('Callback must be a function');
    }
    
    // Register hook
    hooks.addHook(eventName, callback);
    
    Logger.debug('Hook registered', { eventName });
};
```

### **Hook Execution Pattern**
```typescript
// Hook execution pattern
const hookExecutionPattern = async (eventName: string, ...args: any[]) => {
    const startTime = Date.now();
    
    try {
        // Execute hooks
        await hooks.executeHooks(eventName, ...args);
        
        Logger.debug('Hooks executed successfully', {
            eventName,
            duration: Date.now() - startTime
        });
    } catch (error) {
        Logger.error('Hook execution failed', {
            eventName,
            error: error.message,
            duration: Date.now() - startTime
        });
        
        throw error;
    }
};
```

## 🏗️ Hooks Architecture Patterns

### **Hook Manager Pattern**
```typescript
// Hook manager pattern
class HookManager {
    private hooks: Map<string, Function[]> = new Map();
    private middleware: Map<string, Function[]> = new Map();
    
    // Register hook
    registerHook(eventName: string, callback: Function) {
        if (!this.hooks.has(eventName)) {
            this.hooks.set(eventName, []);
        }
        
        this.hooks.get(eventName)!.push(callback);
    }
    
    // Register middleware
    registerMiddleware(eventName: string, middleware: Function) {
        if (!this.middleware.has(eventName)) {
            this.middleware.set(eventName, []);
        }
        
        this.middleware.get(eventName)!.push(middleware);
    }
    
    // Execute hooks with middleware
    async executeHooks(eventName: string, data: any) {
        // Execute middleware
        let processedData = data;
        const middlewareList = this.middleware.get(eventName) || [];
        
        for (const middleware of middlewareList) {
            processedData = await middleware(processedData);
        }
        
        // Execute hooks
        const hooks = this.hooks.get(eventName) || [];
        const results = [];
        
        for (const hook of hooks) {
            try {
                const result = await hook(processedData);
                results.push(result);
            } catch (error) {
                Logger.error('Hook execution failed:', error);
            }
        }
        
        return results;
    }
}
```

### **Event Emitter Pattern**
```typescript
// Event emitter pattern
class EventEmitter {
    private events: Map<string, Function[]> = new Map();
    
    // Add event listener
    on(eventName: string, listener: Function) {
        if (!this.events.has(eventName)) {
            this.events.set(eventName, []);
        }
        
        this.events.get(eventName)!.push(listener);
    }
    
    // Remove event listener
    off(eventName: string, listener: Function) {
        const listeners = this.events.get(eventName);
        if (listeners) {
            const index = listeners.indexOf(listener);
            if (index > -1) {
                listeners.splice(index, 1);
            }
        }
    }
    
    // Emit event
    async emit(eventName: string, ...args: any[]) {
        const listeners = this.events.get(eventName);
        if (!listeners) return;
        
        const promises = listeners.map(listener => {
            try {
                return listener(...args);
            } catch (error) {
                Logger.error('Event listener failed:', error);
                return Promise.resolve();
            }
        });
        
        await Promise.all(promises);
    }
}
```

## 🔧 Development Guidelines

### **Creating Custom Hooks**
1. **Hook Structure**:
   ```typescript
   // Custom hook implementation
   class CustomHook {
       register() {
           // Register hooks
           this.addHook('custom.event', this.handleCustomEvent.bind(this));
       }
       
       private async handleCustomEvent(data: any) {
           try {
               // Process event
               await this.processEvent(data);
               
               Logger.debug('Custom event processed', { data });
           } catch (error) {
               Logger.error('Custom event processing failed:', error);
           }
       }
       
       private async processEvent(data: any) {
           // Event processing logic
       }
   }
   ```

2. **Hook Registration**:
   ```typescript
   // Register custom hook
   const customHook = new CustomHook();
   customHook.register();
   ```

### **Hook Best Practices**
- **Error Handling**: Always handle errors in hooks
- **Performance**: Keep hooks lightweight and efficient
- **Logging**: Log hook execution and errors
- **Testing**: Test hooks thoroughly
- **Documentation**: Document hook behavior and requirements

## 📊 Hooks Performance & Monitoring

### **Hooks Performance Tracking**
```typescript
// Hooks performance monitoring
const hooksMetrics = {
    totalHooks: totalHooks,
    activeHooks: activeHooks,
    averageExecutionTime: averageExecutionTime,
    errorRate: errorRate
};

// Log hooks metrics
Logger.info('Hooks metrics', {
    metrics: hooksMetrics
});
```

### **Hook Health Monitoring**
```typescript
// Hook health monitoring
const hookHealth = {
    registeredHooks: registeredHooks,
    failedHooks: failedHooks,
    averageResponseTime: averageResponseTime,
    successRate: successRate
};
```

## 🔍 Debugging & Troubleshooting

### **Hook Debugging**
```typescript
// Enable hook debugging
Logger.debug('Hook execution', {
    eventName,
    startTime,
    endTime,
    duration,
    success
});
```

### **Common Hook Issues**
1. **Hook Registration**: Check hook registration process
2. **Execution Errors**: Monitor hook execution errors
3. **Performance Issues**: Monitor hook execution time
4. **Memory Leaks**: Ensure proper hook cleanup
5. **Event Conflicts**: Check for event name conflicts

## 🎯 Key Takeaways

1. **Event Monitoring**: Comprehensive event monitoring and tracking
2. **Activity Tracking**: Detailed activity and usage tracking
3. **Performance Metrics**: Real-time performance metrics collection
4. **Error Handling**: Robust error handling for hooks
5. **Extensibility**: Easy to add new hooks and monitoring

The hooks system provides **comprehensive**, **extensible**, and **reliable** event monitoring and tracking for Rocket.Chat. 