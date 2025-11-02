# Notifications Module Documentation

## Overview
The **Notifications** module provides Rocket.Chat's real-time notification system, enabling instant delivery of updates across all connected clients. This module implements a comprehensive streaming architecture using DDP (Distributed Data Protocol) and WebSocket connections to ensure users receive immediate notifications for messages, presence changes, room updates, and system events.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Notification System (`/lib/`)**
- **`Notifications.ts`** - Main notification orchestrator and DDP stream integration (41 lines)
- **`Presence.ts`** - User presence management and broadcasting (104 lines)

#### **Notification Index (`/server/`)**
- **`index.ts`** - Module initialization and configuration

### **Client-Side Components (`/client/`)**

#### **Notification Handling (`/lib/`)**
- Client-side notification subscription and processing
- Real-time UI updates based on notification streams

#### **Client Index (`/client/`)**
- **`index.ts`** - Client-side notification system initialization

---

## 🔄 **Core Notification Architecture**

### **1. Notification Streaming System (`/server/lib/Notifications.ts`)**

#### **Stream Integration with DDP**
```typescript
import { api } from '@rocket.chat/core-services';
import { DDPCommon } from 'meteor/ddp-common';
import { Meteor } from 'meteor/meteor';
import { NotificationsModule } from '../../../../server/modules/notifications/notifications.module';
import { Streamer } from '../../../../server/modules/streamer/streamer.module';

// Custom Stream class extending Streamer for notifications
class Stream extends Streamer<'local'> {
    // Register Meteor publications for real-time subscriptions
    registerPublication(name: string, fn: (eventName: string, options: boolean | { useCollection?: boolean; args?: any }) => void): void {
        Meteor.publish(name, function (eventName, options) {
            return fn.call(this, eventName, options);
        });
    }

    // Register Meteor methods for client-server communication
    registerMethod(methods: Partial<ServerMethods>): void {
        Meteor.methods(methods);
    }

    // Create DDP payload for real-time updates
    changedPayload(collection: string, id: string, fields: Record<string, any>): string | false {
        return DDPCommon.stringifyDDP({
            msg: 'changed',
            collection,
            id,
            fields,
        });
    }
}

// Initialize notifications module with streaming capabilities
const notifications = new NotificationsModule(Stream);
notifications.configure();

// Bridge local streams with API broadcasts
notifications.streamLocal.on('broadcast', ({ eventName, args }) => {
    void api.broadcastLocal(eventName, ...args);
});

export default notifications;
```

### **2. User Presence System (`/server/lib/Presence.ts`)**

#### **Real-time Presence Management**
```typescript
import { api } from '@rocket.chat/core-services';
import { Presence } from '@rocket.chat/core-services';
import type { IUser } from '@rocket.chat/core-typings';
import { Meteor } from 'meteor/meteor';

// User presence tracking and broadcasting
export class PresenceManager {
    private static activeUsers: Map<string, {
        userId: string;
        status: 'online' | 'away' | 'busy' | 'offline';
        connectionId: string;
        lastActivity: Date;
    }> = new Map();

    // Set user presence status
    static async setPresence(userId: string, status: 'online' | 'away' | 'busy' | 'offline', connectionId?: string): Promise<void> {
        const presence = {
            userId,
            status,
            connectionId: connectionId || '',
            lastActivity: new Date()
        };

        this.activeUsers.set(userId, presence);

        // Update presence in core services
        await Presence.setStatus(userId, status);

        // Broadcast presence change to all connected clients
        void api.broadcast('user.presence', {
            userId,
            status,
            lastActivity: presence.lastActivity
        });

        // Update user's subscribed rooms about presence change
        await this.notifyUserRoomsOfPresenceChange(userId, status);
    }

    // Handle user connection
    static async onConnection(connectionId: string, userId?: string): Promise<void> {
        if (!userId) return;

        // Set user as online
        await this.setPresence(userId, 'online', connectionId);

        // Track connection for cleanup
        this.trackConnection(connectionId, userId);
    }

    // Handle user disconnection
    static async onDisconnection(connectionId: string): Promise<void> {
        const userId = this.getUserIdByConnection(connectionId);
        if (!userId) return;

        // Check if user has other active connections
        const hasOtherConnections = await this.hasOtherActiveConnections(userId, connectionId);
        
        if (!hasOtherConnections) {
            // Set user as offline after grace period
            setTimeout(async () => {
                const stillDisconnected = !(await this.hasActiveConnections(userId));
                if (stillDisconnected) {
                    await this.setPresence(userId, 'offline');
                }
            }, 10000); // 10 second grace period
        }

        this.untrackConnection(connectionId);
    }

    // Get user's current presence status
    static getPresence(userId: string): 'online' | 'away' | 'busy' | 'offline' {
        const presence = this.activeUsers.get(userId);
        return presence?.status || 'offline';
    }

    // Notify all rooms user is subscribed to about presence change
    private static async notifyUserRoomsOfPresenceChange(userId: string, status: string): Promise<void> {
        const userSubscriptions = await Subscriptions.find({ 'u._id': userId }).toArray();
        
        userSubscriptions.forEach(subscription => {
            void api.broadcast(`room-user-presence`, {
                roomId: subscription.rid,
                userId,
                status
            });
        });
    }

    // Periodic cleanup of stale presence data
    static startPresenceCleanup(): void {
        setInterval(() => {
            const now = new Date();
            const staleThreshold = 5 * 60 * 1000; // 5 minutes

            this.activeUsers.forEach((presence, userId) => {
                if (now.getTime() - presence.lastActivity.getTime() > staleThreshold) {
                    void this.setPresence(userId, 'offline');
                    this.activeUsers.delete(userId);
                }
            });
        }, 60000); // Run every minute
    }
}

// Start presence cleanup on server startup
Meteor.startup(() => {
    PresenceManager.startPresenceCleanup();
});
```

---

## 📡 **Real-time Event Streams**

### **1. Core Event Types**

#### **Message Events**
```typescript
// Real-time message notifications
const messageEvents = {
    // New message in room
    'room-messages': {
        eventName: 'room-messages',
        scope: 'room',
        handler: (roomId: string, message: IMessage) => {
            notifications.streamRoom.emit(roomId, 'message', message);
        }
    },

    // Message updated/edited
    'message-updated': {
        eventName: 'message-updated',
        scope: 'room',
        handler: (roomId: string, message: IMessage) => {
            notifications.streamRoom.emit(roomId, 'messageUpdate', message);
        }
    },

    // Message deleted
    'message-deleted': {
        eventName: 'message-deleted',
        scope: 'room',
        handler: (roomId: string, messageId: string) => {
            notifications.streamRoom.emit(roomId, 'messageDelete', { _id: messageId });
        }
    },

    // Typing indicators
    'typing': {
        eventName: 'typing',
        scope: 'room',
        handler: (roomId: string, username: string, isTyping: boolean) => {
            notifications.streamRoomMessage.emit(roomId, 'typing', { username, typing: isTyping });
        }
    }
};
```

#### **Room Events**
```typescript
// Room-related notifications
const roomEvents = {
    // Room settings changed
    'room-changed': {
        eventName: 'room-changed',
        scope: 'room',
        handler: (roomId: string, room: IRoom) => {
            notifications.streamRoomMessage.emit(roomId, 'roomChanged', room);
        }
    },

    // User joined/left room
    'room-user-joined': {
        eventName: 'room-user-joined',
        scope: 'room',
        handler: (roomId: string, user: IUser) => {
            notifications.streamRoom.emit(roomId, 'userJoined', user);
        }
    },

    'room-user-left': {
        eventName: 'room-user-left',
        scope: 'room',
        handler: (roomId: string, user: IUser) => {
            notifications.streamRoom.emit(roomId, 'userLeft', user);
        }
    },

    // Room archived/unarchived
    'room-archived': {
        eventName: 'room-archived',
        scope: 'room',
        handler: (roomId: string, archivedBy: IUser) => {
            notifications.streamRoom.emit(roomId, 'archived', { archivedBy });
        }
    }
};
```

#### **User Events**
```typescript
// User-related notifications
const userEvents = {
    // User status/presence changes
    'user-status': {
        eventName: 'user-status',
        scope: 'user',
        handler: (userId: string, status: UserStatus) => {
            notifications.streamUser.emit(userId, 'statusChanged', status);
        }
    },

    // User roles changed
    'user-roles-changed': {
        eventName: 'user-roles-changed',
        scope: 'user',
        handler: (userId: string, roles: string[]) => {
            notifications.streamUser.emit(userId, 'rolesChanged', roles);
        }
    },

    // User avatar changed
    'user-avatar-changed': {
        eventName: 'user-avatar-changed',
        scope: 'user',
        handler: (userId: string, avatarUrl: string) => {
            notifications.streamUser.emit(userId, 'avatarChanged', { avatarUrl });
        }
    },

    // User settings updated
    'user-settings-changed': {
        eventName: 'user-settings-changed',
        scope: 'user',
        handler: (userId: string, settings: any) => {
            notifications.streamUser.emit(userId, 'settingsChanged', settings);
        }
    }
};
```

### **2. Subscription Management**

#### **Dynamic Subscription System**
```typescript
// Client-side subscription management
export class NotificationSubscriptionManager {
    private subscriptions: Map<string, Meteor.SubscriptionHandle> = new Map();

    // Subscribe to room notifications
    subscribeToRoom(roomId: string): Meteor.SubscriptionHandle {
        const subscriptionKey = `room-${roomId}`;
        
        if (this.subscriptions.has(subscriptionKey)) {
            return this.subscriptions.get(subscriptionKey)!;
        }

        const subscription = Meteor.subscribe('stream-room-messages', roomId, false, {
            onReady: () => {
                console.log(`Subscribed to room notifications: ${roomId}`);
            },
            onError: (error: Error) => {
                console.error(`Failed to subscribe to room ${roomId}:`, error);
            }
        });

        this.subscriptions.set(subscriptionKey, subscription);
        return subscription;
    }

    // Subscribe to user notifications
    subscribeToUser(userId: string): Meteor.SubscriptionHandle {
        const subscriptionKey = `user-${userId}`;
        
        if (this.subscriptions.has(subscriptionKey)) {
            return this.subscriptions.get(subscriptionKey)!;
        }

        const subscription = Meteor.subscribe('stream-notify-user', userId, false, {
            onReady: () => {
                console.log(`Subscribed to user notifications: ${userId}`);
            },
            onError: (error: Error) => {
                console.error(`Failed to subscribe to user ${userId}:`, error);
            }
        });

        this.subscriptions.set(subscriptionKey, subscription);
        return subscription;
    }

    // Subscribe to logged user notifications
    subscribeToLoggedUser(): Meteor.SubscriptionHandle {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Error('No logged user to subscribe to');
        }

        return this.subscribeToUser(userId);
    }

    // Unsubscribe from specific notifications
    unsubscribe(subscriptionKey: string): void {
        const subscription = this.subscriptions.get(subscriptionKey);
        if (subscription) {
            subscription.stop();
            this.subscriptions.delete(subscriptionKey);
        }
    }

    // Unsubscribe from all notifications
    unsubscribeAll(): void {
        this.subscriptions.forEach((subscription, key) => {
            subscription.stop();
        });
        this.subscriptions.clear();
    }
}
```

---

## 🔔 **Notification Processing Pipeline**

### **1. Event Emission and Broadcasting**

#### **Server-Side Event Broadcasting**
```typescript
// Centralized notification broadcasting system
export class NotificationBroadcaster {
    
    // Broadcast message notification to room subscribers
    static async broadcastMessage(message: IMessage, room: IRoom): Promise<void> {
        // Get all room subscribers
        const subscriptions = await Subscriptions.find({ rid: room._id }).toArray();
        
        // Filter based on user permissions and settings
        const eligibleUsers = await this.filterEligibleUsers(subscriptions, message, room);
        
        // Broadcast to each eligible user
        eligibleUsers.forEach(subscription => {
            // Room-level notification
            notifications.streamRoomMessage.emit(room._id, 'new-message', {
                message,
                room,
                subscription
            });
            
            // User-specific notification (if enabled)
            if (subscription.desktopNotifications !== 'nothing') {
                notifications.streamUser.emit(subscription.u._id, 'notification', {
                    type: 'message',
                    title: `#${room.name || room.fname}`,
                    text: message.msg,
                    payload: {
                        rid: room._id,
                        mid: message._id,
                        sender: message.u
                    }
                });
            }
        });
    }

    // Broadcast system event to all users
    static async broadcastSystemEvent(event: string, data: any): Promise<void> {
        void api.broadcast('system-event', {
            event,
            data,
            timestamp: new Date()
        });
    }

    // Broadcast presence change to relevant rooms
    static async broadcastPresenceChange(userId: string, status: string): Promise<void> {
        // Get user's subscribed rooms
        const subscriptions = await Subscriptions.find({ 'u._id': userId }).toArray();
        
        // Broadcast to each room
        subscriptions.forEach(subscription => {
            notifications.streamRoom.emit(subscription.rid, 'user-presence', {
                userId,
                status,
                timestamp: new Date()
            });
        });
    }

    // Filter users eligible for notifications based on permissions and settings
    private static async filterEligibleUsers(
        subscriptions: ISubscription[], 
        message: IMessage, 
        room: IRoom
    ): Promise<ISubscription[]> {
        const filtered: ISubscription[] = [];

        for (const subscription of subscriptions) {
            // Skip if user muted notifications
            if (subscription.muteGroupMentions || subscription.ignored) {
                continue;
            }

            // Skip message author
            if (subscription.u._id === message.u._id) {
                continue;
            }

            // Check room permissions
            const canAccess = await canAccessRoom(room, { _id: subscription.u._id });
            if (!canAccess) {
                continue;
            }

            // Check notification preferences
            if (await this.shouldNotifyUser(subscription, message, room)) {
                filtered.push(subscription);
            }
        }

        return filtered;
    }

    // Determine if user should be notified based on their preferences
    private static async shouldNotifyUser(
        subscription: ISubscription, 
        message: IMessage, 
        room: IRoom
    ): Promise<boolean> {
        // Always notify for direct messages
        if (room.t === 'd') {
            return true;
        }

        // Check if user is mentioned
        if (message.mentions?.some(mention => mention._id === subscription.u._id)) {
            return subscription.disableNotifications !== true;
        }

        // Check notification preferences
        const desktopNotifications = subscription.desktopNotifications || 'default';
        
        switch (desktopNotifications) {
            case 'all':
                return true;
            case 'mentions':
                return message.mentions?.some(mention => mention._id === subscription.u._id) || false;
            case 'nothing':
                return false;
            case 'default':
                // Use room's default notification setting
                return room.sysMes !== false;
            default:
                return false;
        }
    }
}
```

### **2. Client-Side Notification Handling**

#### **Notification Event Listeners**
```typescript
// Client-side notification processing
export class ClientNotificationHandler {
    private notificationHandlers: Map<string, Function[]> = new Map();

    // Initialize notification listeners
    init(): void {
        this.setupMessageNotifications();
        this.setupRoomNotifications();
        this.setupUserNotifications();
        this.setupPresenceNotifications();
    }

    // Handle incoming message notifications
    private setupMessageNotifications(): void {
        // Listen for new messages
        notifications.onRoom('message', (message: IMessage) => {
            this.handleNewMessage(message);
        });

        // Listen for message updates
        notifications.onRoom('messageUpdate', (message: IMessage) => {
            this.handleMessageUpdate(message);
        });

        // Listen for message deletions
        notifications.onRoom('messageDelete', (data: { _id: string }) => {
            this.handleMessageDelete(data._id);
        });

        // Listen for typing indicators
        notifications.onRoom('typing', (data: { username: string; typing: boolean }) => {
            this.handleTypingIndicator(data);
        });
    }

    // Handle incoming room notifications
    private setupRoomNotifications(): void {
        // Room settings changed
        notifications.onRoom('roomChanged', (room: IRoom) => {
            this.handleRoomUpdate(room);
        });

        // User joined room
        notifications.onRoom('userJoined', (user: IUser) => {
            this.handleUserJoinedRoom(user);
        });

        // User left room
        notifications.onRoom('userLeft', (user: IUser) => {
            this.handleUserLeftRoom(user);
        });
    }

    // Handle user-specific notifications
    private setupUserNotifications(): void {
        // Desktop notifications
        notifications.onUser('notification', (notification: any) => {
            this.showDesktopNotification(notification);
        });

        // Settings changes
        notifications.onUser('settingsChanged', (settings: any) => {
            this.handleUserSettingsChange(settings);
        });

        // Role changes
        notifications.onUser('rolesChanged', (roles: string[]) => {
            this.handleUserRolesChange(roles);
        });
    }

    // Handle presence notifications
    private setupPresenceNotifications(): void {
        notifications.onUser('statusChanged', (status: UserStatus) => {
            this.updateUserPresenceUI(status);
        });
    }

    // Process new message notification
    private handleNewMessage(message: IMessage): void {
        // Update message store
        Messages.store(message);

        // Update unread counters
        this.updateUnreadCount(message.rid);

        // Play notification sound (if enabled)
        this.playNotificationSound('newMessage');

        // Update browser title with unread count
        this.updateBrowserTitle();

        // Show desktop notification (if appropriate)
        if (this.shouldShowDesktopNotification(message)) {
            this.showDesktopNotification({
                title: `New message in #${message.room?.name}`,
                body: message.msg,
                icon: message.u.avatarUrl,
                onclick: () => {
                    window.focus();
                    // Navigate to room
                    FlowRouter.go('channel', { name: message.room?.name });
                }
            });
        }
    }

    // Show browser desktop notification
    private showDesktopNotification(options: NotificationOptions): void {
        if ('Notification' in window && Notification.permission === 'granted') {
            const notification = new Notification(options.title, {
                body: options.body,
                icon: options.icon,
                tag: options.tag || 'rocket-chat'
            });

            notification.onclick = options.onclick;

            // Auto-close after 5 seconds
            setTimeout(() => {
                notification.close();
            }, 5000);
        }
    }

    // Play notification sound
    private playNotificationSound(type: 'newMessage' | 'newRoom' | 'mention'): void {
        const soundEnabled = getUserPreference('notificationsSoundEnabled');
        if (!soundEnabled) return;

        const soundFile = getUserPreference(`notificationsSound${type.charAt(0).toUpperCase() + type.slice(1)}`);
        if (soundFile && soundFile !== 'none') {
            const audio = new Audio(`/sounds/${soundFile}.mp3`);
            audio.volume = getUserPreference('notificationsSoundVolume') / 100;
            audio.play().catch(console.error);
        }
    }

    // Register custom notification handler
    public on(event: string, handler: Function): void {
        if (!this.notificationHandlers.has(event)) {
            this.notificationHandlers.set(event, []);
        }
        this.notificationHandlers.get(event)!.push(handler);
    }

    // Remove notification handler
    public off(event: string, handler: Function): void {
        const handlers = this.notificationHandlers.get(event);
        if (handlers) {
            const index = handlers.indexOf(handler);
            if (index > -1) {
                handlers.splice(index, 1);
            }
        }
    }
}
```

---

## ⚡ **Performance & Optimization**

### **1. Efficient Subscription Management**

#### **Smart Subscription Strategies**
```typescript
// Optimized subscription management for better performance
export class OptimizedSubscriptionManager {
    private subscriptionCache: Map<string, {
        subscription: Meteor.SubscriptionHandle;
        lastUsed: Date;
        refCount: number;
    }> = new Map();

    // Subscribe with reference counting
    subscribe(name: string, ...args: any[]): Meteor.SubscriptionHandle {
        const key = `${name}-${JSON.stringify(args)}`;
        const cached = this.subscriptionCache.get(key);

        if (cached) {
            // Reuse existing subscription
            cached.refCount++;
            cached.lastUsed = new Date();
            return cached.subscription;
        }

        // Create new subscription
        const subscription = Meteor.subscribe(name, ...args);
        this.subscriptionCache.set(key, {
            subscription,
            lastUsed: new Date(),
            refCount: 1
        });

        return subscription;
    }

    // Unsubscribe with reference counting
    unsubscribe(name: string, ...args: any[]): void {
        const key = `${name}-${JSON.stringify(args)}`;
        const cached = this.subscriptionCache.get(key);

        if (cached) {
            cached.refCount--;
            
            if (cached.refCount <= 0) {
                cached.subscription.stop();
                this.subscriptionCache.delete(key);
            }
        }
    }

    // Cleanup unused subscriptions
    cleanup(maxAge: number = 5 * 60 * 1000): void {
        const now = new Date();
        
        this.subscriptionCache.forEach((cached, key) => {
            if (cached.refCount <= 0 && (now.getTime() - cached.lastUsed.getTime()) > maxAge) {
                cached.subscription.stop();
                this.subscriptionCache.delete(key);
            }
        });
    }

    // Start periodic cleanup
    startCleanup(): void {
        setInterval(() => {
            this.cleanup();
        }, 60000); // Every minute
    }
}
```

### **2. Notification Batching and Throttling**

#### **Batch Processing for High-Volume Notifications**
```typescript
// Batch notifications to improve performance
export class NotificationBatcher {
    private batchQueue: Map<string, any[]> = new Map();
    private batchTimers: Map<string, NodeJS.Timeout> = new Map();
    private readonly batchDelay = 100; // 100ms

    // Add notification to batch
    addToBatch(event: string, data: any): void {
        if (!this.batchQueue.has(event)) {
            this.batchQueue.set(event, []);
        }

        this.batchQueue.get(event)!.push(data);

        // Set timer to flush batch
        if (!this.batchTimers.has(event)) {
            const timer = setTimeout(() => {
                this.flushBatch(event);
            }, this.batchDelay);
            
            this.batchTimers.set(event, timer);
        }
    }

    // Flush batched notifications
    private flushBatch(event: string): void {
        const batch = this.batchQueue.get(event);
        if (!batch || batch.length === 0) {
            return;
        }

        // Process batch
        this.processBatch(event, batch);

        // Clear batch and timer
        this.batchQueue.set(event, []);
        const timer = this.batchTimers.get(event);
        if (timer) {
            clearTimeout(timer);
            this.batchTimers.delete(event);
        }
    }

    // Process batched notifications
    private processBatch(event: string, batch: any[]): void {
        switch (event) {
            case 'typing':
                this.processTypingBatch(batch);
                break;
            case 'presence':
                this.processPresenceBatch(batch);
                break;
            case 'message-read':
                this.processMessageReadBatch(batch);
                break;
            default:
                // Process individually for other events
                batch.forEach(data => {
                    this.processIndividualNotification(event, data);
                });
        }
    }

    // Process typing indicator batch (only keep latest per user)
    private processTypingBatch(batch: any[]): void {
        const latestByUser = new Map();
        
        batch.forEach(typing => {
            latestByUser.set(typing.userId, typing);
        });

        // Emit only latest typing status for each user
        latestByUser.forEach(typing => {
            notifications.streamRoomMessage.emit(typing.roomId, 'typing', typing);
        });
    }

    // Process presence batch (only keep latest per user)
    private processPresenceBatch(batch: any[]): void {
        const latestByUser = new Map();
        
        batch.forEach(presence => {
            latestByUser.set(presence.userId, presence);
        });

        // Emit only latest presence for each user
        latestByUser.forEach(presence => {
            PresenceManager.setPresence(presence.userId, presence.status);
        });
    }
}
```

---

## 🔧 **Integration Examples**

### **1. Custom Notification Types**

```typescript
// Create custom notification for app events
export const registerAppNotification = (appId: string) => {
    // Register app-specific notification stream
    notifications.registerStream(`app-${appId}`, {
        allowRead: ['all'],
        allowWrite: ['admin'],
        allowEmit: ['admin']
    });

    // Emit app notification
    const emitAppNotification = (event: string, data: any) => {
        notifications.streamApp.emit(appId, event, {
            ...data,
            timestamp: new Date(),
            appId
        });
    };

    return { emitAppNotification };
};

// Usage example
const { emitAppNotification } = registerAppNotification('my-custom-app');
emitAppNotification('webhook-received', { 
    source: 'github',
    data: webhookPayload 
});
```

### **2. Real-time Activity Feed**

```typescript
// Create activity feed notifications
export class ActivityFeedNotifier {
    
    // Notify about file uploads
    static notifyFileUpload(file: IUpload, user: IUser, room: IRoom): void {
        notifications.streamRoom.emit(room._id, 'activity', {
            type: 'file-upload',
            user: {
                _id: user._id,
                username: user.username,
                name: user.name
            },
            file: {
                name: file.name,
                type: file.type,
                size: file.size
            },
            timestamp: new Date()
        });
    }

    // Notify about user status changes
    static notifyStatusChange(userId: string, oldStatus: string, newStatus: string): void {
        void api.broadcast('user-activity', {
            type: 'status-change',
            userId,
            oldStatus,
            newStatus,
            timestamp: new Date()
        });
    }

    // Notify about room events
    static notifyRoomActivity(roomId: string, activity: {
        type: string;
        user: any;
        data?: any;
    }): void {
        notifications.streamRoom.emit(roomId, 'activity', {
            ...activity,
            timestamp: new Date()
        });
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Smart Notification Grouping**: Intelligent batching and summarization
- **Notification Channels**: Multiple notification streams per user
- **Priority Levels**: High/medium/low priority notification handling
- **Delivery Guarantees**: Ensure critical notifications are delivered

### **2. Performance Improvements**
- **Edge Caching**: Cache notifications at CDN edge locations
- **Compression**: Compress notification payloads for bandwidth efficiency
- **Background Sync**: Offline notification synchronization
- **Push Optimization**: Battery-efficient mobile push strategies

### **3. Analytics and Monitoring**
- **Delivery Metrics**: Track notification delivery rates and latency
- **User Engagement**: Monitor notification interaction patterns
- **Performance Monitoring**: Real-time notification system health
- **A/B Testing**: Test different notification strategies

---

*The Notifications module ensures instant, reliable delivery of real-time updates across the entire Rocket.Chat platform, providing the foundation for responsive user experiences and effective communication.*