# Models Module Documentation

## Overview
The **Models** module provides Rocket.Chat's client-side data layer architecture, implementing reactive data models for messages, rooms, users, and subscriptions. This module bridges the gap between server-side data storage and client-side UI components, offering efficient caching, real-time synchronization, and state management for optimal user experience.

## 🏗️ **Architecture & Structure**

### **Client-Side Data Models (`/client/models/`)**

#### **Core Models**
- **`Messages.ts`** - Message data model with document store (12 lines)
- **`Rooms.ts`** - Room data model with cached store (10 lines)  
- **`Users.ts`** - User data model with role management (25 lines)
- **`Subscriptions.ts`** - User subscription data model (21 lines)

#### **Advanced Caching Models**
- **`CachedChatRoom.ts`** - Enhanced room caching with merge logic (120 lines)
- **`CachedChatSubscription.ts`** - Subscription caching with room data (99 lines)

#### **Authorization Models**
- **`Permissions.ts`** - Permission and authorization cache (19 lines)
- **`Roles.ts`** - Role management and caching (32 lines)

### **Model Index (`/client/`)**
- **`index.ts`** - Model exports and deprecation notices

---

## 📊 **Data Model Architecture**

### **1. Message Data Model (`Messages.ts`)**

#### **Document Store Implementation**
```typescript
import type { IMessage } from '@rocket.chat/core-typings';
import { createDocumentMapStore } from '../../../../client/lib/cachedCollections/DocumentMapStore';

/** @deprecated prefer fetching data from the REST API, listening to changes via streamer events, and storing the state in a Tanstack Query */
export const Messages = {
    // Document map store for efficient message lookup
    use: createDocumentMapStore<IMessage & { 
        ignored?: boolean; 
        autoTranslateFetching?: boolean; 
        autoTranslateShowInverse?: boolean 
    }>(),
    
    // State accessor for current message collection
    get state() {
        return Messages.use.getState();
    },
};
```

#### **Message Data Structure**
```typescript
interface ExtendedIMessage extends IMessage {
    // UI-specific fields
    ignored?: boolean;                    // Message hidden by user
    autoTranslateFetching?: boolean;      // Translation in progress
    autoTranslateShowInverse?: boolean;   // Show original vs translated
    
    // Optimistic update fields
    temp?: boolean;                       // Temporary message (sending)
    error?: boolean;                      // Failed to send
    
    // Real-time fields
    unread?: boolean;                     // Read receipt status
    groupable?: boolean;                  // Can be grouped with adjacent messages
}
```

#### **Message Operations**
```typescript
// Message store operations
const MessageOperations = {
    // Store message in local cache
    store(message: IMessage): void {
        Messages.state.store(message);
    },
    
    // Get message by ID
    get(messageId: string): IMessage | undefined {
        return Messages.state.get(messageId);
    },
    
    // Update existing message
    update(messageId: string, updates: Partial<IMessage>): void {
        const existing = Messages.state.get(messageId);
        if (existing) {
            Messages.state.store({ ...existing, ...updates });
        }
    },
    
    // Remove message from cache
    remove(messageId: string): void {
        Messages.state.delete(messageId);
    },
    
    // Get messages for a room
    getByRoom(roomId: string): IMessage[] {
        return Messages.state.getState().filter(msg => msg.rid === roomId);
    },
    
    // Mark message as read
    markAsRead(messageId: string): void {
        const message = Messages.state.get(messageId);
        if (message && message.unread) {
            Messages.state.store({ ...message, unread: false });
        }
    }
};
```

### **2. Room Data Model (`Rooms.ts` & `CachedChatRoom.ts`)**

#### **Room Model Interface**
```typescript
/** @deprecated new code should use REST API with Tanstack Query */
export const Rooms = {
    use: CachedChatRoom.store,
    get state() {
        return this.use.getState();
    },
} as const;
```

#### **Advanced Room Caching (`CachedChatRoom.ts`)**
```typescript
class CachedChatRoom extends PrivateCachedStore<IRoom> {
    constructor() {
        super({
            name: 'rooms',
            eventType: 'notify-user',
            store: createDocumentMapStore(),
        });
    }

    // Merge room data with subscription data
    private merge(room: IRoom, sub: SubscriptionWithRoom): SubscriptionWithRoom {
        return {
            ...sub,
            // Room-specific properties
            encrypted: room.encrypted,
            description: room.description,
            topic: room.topic,
            announcement: room.announcement,
            broadcast: room.broadcast,
            archived: room.archived,
            avatarETag: room.avatarETag,
            retention: (room as IRoomWithRetentionPolicy)?.retention,
            
            // User management
            uids: room.uids,
            usernames: room.usernames,
            usersCount: room.usersCount,
            muted: room.muted,
            
            // Team features
            teamId: room.teamId,
            teamMain: room.teamMain,
            
            // Omnichannel features
            v: (room as IOmnichannelRoom)?.v,
            transcriptRequest: (room as IOmnichannelRoom)?.transcriptRequest,
            servedBy: (room as IOmnichannelRoom)?.servedBy,
            onHold: (room as IOmnichannelRoom)?.onHold,
            tags: (room as IOmnichannelRoom)?.tags,
            closedAt: (room as IOmnichannelRoom)?.closedAt,
            metrics: (room as IOmnichannelRoom)?.metrics,
            waitingResponse: (room as IOmnichannelRoom)?.waitingResponse,
            responseBy: (room as IOmnichannelRoom)?.responseBy,
            
            // Priority and SLA
            priorityId: (room as IOmnichannelRoom)?.priorityId,
            priorityWeight: (room as IOmnichannelRoom)?.priorityWeight || LivechatPriorityWeight.NOT_SPECIFIED,
            estimatedWaitingTimeQueue: (room as IOmnichannelRoom)?.estimatedWaitingTimeQueue || DEFAULT_SLA_CONFIG.ESTIMATED_WAITING_TIME_QUEUE,
            slaId: (room as IOmnichannelRoom)?.slaId,
            
            // Additional data
            livechatData: (room as IOmnichannelRoom)?.livechatData,
            departmentId: (room as IOmnichannelRoom)?.departmentId,
            source: (room as IOmnichannelRoom)?.source,
            queuedAt: (room as IOmnichannelRoom)?.queuedAt,
            federated: room.federated,
            
            // Timestamp resolution
            ts: room.ts ?? sub.ts,
            
            // Name resolution
            name: room.name || sub.name,
            fname: room.fname || sub.fname || (room.name || sub.name),
        };
    }
}
```

#### **Room Operations**
```typescript
const RoomOperations = {
    // Get room by ID
    getRoom(roomId: string): IRoom | undefined {
        return Rooms.state.get(roomId);
    },
    
    // Get room type
    getRoomType(room: IRoom): string {
        const typeMap = {
            'c': 'channel',      // Public channel
            'p': 'group',        // Private group
            'd': 'direct',       // Direct message
            'l': 'livechat',     // Livechat
            'v': 'voip',         // VoIP call
            'discussion': 'discussion'
        };
        return typeMap[room.t] || 'unknown';
    },
    
    // Check if room is encrypted
    isEncrypted(roomId: string): boolean {
        const room = Rooms.state.get(roomId);
        return room?.encrypted === true;
    },
    
    // Check if room is archived
    isArchived(roomId: string): boolean {
        const room = Rooms.state.get(roomId);
        return room?.archived === true;
    },
    
    // Get room display name
    getDisplayName(room: IRoom): string {
        return room.fname || room.name || room._id;
    },
    
    // Check if user can write to room
    canWrite(room: IRoom): boolean {
        return !room.ro && !room.archived;
    }
};
```

### **3. User Data Model (`Users.ts`)**

#### **User Collection with Role Management**
```typescript
class UsersCollection extends MinimongoCollection<IUser> {
    // Check if user has specific role
    isUserInRole(uid: IUser['_id'], roleId: IRole['_id']): boolean {
        const user = this.findOne({ _id: uid }, { fields: { roles: 1 } });
        return user && Array.isArray(user.roles) && user.roles.includes(roleId);
    }

    // Find users with specific roles
    findUsersInRoles(roles: IRole['_id'][] | IRole['_id'], _scope: string, options: any) {
        roles = Array.isArray(roles) ? roles : [roles];

        return this.find(
            {
                roles: { $in: roles },
            },
            options,
        );
    }
    
    // Get user display name
    getDisplayName(user: IUser): string {
        return user.name || user.username || user._id;
    }
    
    // Check if user is online
    isUserOnline(user: IUser): boolean {
        return user.status === 'online';
    }
    
    // Get user avatar URL
    getAvatarUrl(user: IUser): string {
        return `/avatar/${user.username}?etag=${user.avatarETag || ''}`;
    }
}

/** @deprecated prefer REST API with Tanstack Query */
export const Users = new UsersCollection();
```

#### **User Operations**
```typescript
const UserOperations = {
    // Get current user
    getCurrentUser(): IUser | null {
        return Meteor.user();
    },
    
    // Get user by ID
    getUser(userId: string): IUser | undefined {
        return Users.findOne(userId);
    },
    
    // Get user by username
    getUserByUsername(username: string): IUser | undefined {
        return Users.findOne({ username });
    },
    
    // Check user permissions
    hasRole(userId: string, role: string): boolean {
        return Users.isUserInRole(userId, role);
    },
    
    // Check if user is admin
    isAdmin(userId: string): boolean {
        return Users.isUserInRole(userId, 'admin');
    },
    
    // Get user's roles
    getUserRoles(userId: string): string[] {
        const user = Users.findOne(userId, { fields: { roles: 1 } });
        return user?.roles || [];
    }
};
```

### **4. Subscription Data Model (`Subscriptions.ts` & `CachedChatSubscription.ts`)**

#### **Subscription with Room Data Integration**
```typescript
class CachedChatSubscription extends PrivateCachedCollection<SubscriptionWithRoom, ISubscription> {
    constructor() {
        super({
            name: 'subscriptions',
            eventType: 'notify-user',
        });
    }

    // Map subscription to include room data
    protected override mapRecord(subscription: ISubscription): SubscriptionWithRoom {
        const room = CachedChatRoom.store.getState().find((r) => r._id === subscription.rid);
        const lastRoomUpdate = room?.lm || subscription.ts || room?.ts;

        return {
            ...subscription,
            // Name processing for search and display
            lowerCaseName: String(!subscription.prid ? subscription.name : (subscription.fname || subscription.name)).toLowerCase(),
            lowerCaseFName: String(subscription.fname || subscription.name).toLowerCase(),
            
            // Room data integration
            encrypted: room?.encrypted,
            description: room?.description,
            topic: room?.topic,
            announcement: room?.announcement,
            broadcast: room?.broadcast,
            archived: room?.archived,
            avatarETag: room?.avatarETag,
            retention: (room as IRoomWithRetentionPolicy)?.retention,
            lastMessage: room?.lastMessage,
            
            // Team integration
            teamId: room?.teamId,
            teamMain: room?.teamMain,
            
            // User management
            uids: room?.uids,
            usernames: room?.usernames,
            usersCount: room?.usersCount,
            
            // Omnichannel features
            v: (room as IOmnichannelRoom)?.v,
            transcriptRequest: (room as IOmnichannelRoom)?.transcriptRequest,
            servedBy: (room as IOmnichannelRoom)?.servedBy,
            tags: (room as IOmnichannelRoom)?.tags,
            closedAt: (room as IOmnichannelRoom)?.closedAt,
            metrics: (room as IOmnichannelRoom)?.metrics,
            
            // Priority and SLA
            priorityId: (room as IOmnichannelRoom)?.priorityId,
            priorityWeight: (room as IOmnichannelRoom)?.priorityWeight || LivechatPriorityWeight.NOT_SPECIFIED,
            estimatedWaitingTimeQueue: (room as IOmnichannelRoom)?.estimatedWaitingTimeQueue || DEFAULT_SLA_CONFIG.ESTIMATED_WAITING_TIME_QUEUE,
            slaId: (room as IOmnichannelRoom)?.slaId,
            
            // Additional data
            livechatData: (room as IOmnichannelRoom)?.livechatData,
            departmentId: (room as IOmnichannelRoom)?.departmentId,
            source: (room as IOmnichannelRoom)?.source,
            queuedAt: (room as IOmnichannelRoom)?.queuedAt,
            federated: room?.federated,
            
            // Timestamp resolution
            lm: lastRoomUpdate,
        };
    }
}
```

#### **Subscription Operations**
```typescript
const SubscriptionOperations = {
    // Get user's subscriptions
    getUserSubscriptions(userId: string): ISubscription[] {
        return Subscriptions.find({ 'u._id': userId }).fetch();
    },
    
    // Get subscription for room
    getSubscription(roomId: string, userId: string): ISubscription | undefined {
        return Subscriptions.findOne({ rid: roomId, 'u._id': userId });
    },
    
    // Check if user is subscribed to room
    isSubscribed(roomId: string, userId: string): boolean {
        return !!Subscriptions.findOne({ rid: roomId, 'u._id': userId });
    },
    
    // Get unread count for subscription
    getUnreadCount(subscription: ISubscription): number {
        return subscription.unread || 0;
    },
    
    // Check if subscription has mentions
    hasMentions(subscription: ISubscription): boolean {
        return (subscription.userMentions || 0) > 0;
    },
    
    // Get notification preferences
    getNotificationPreferences(subscription: ISubscription): {
        desktop: string;
        mobile: string;
        email: string;
    } {
        return {
            desktop: subscription.desktopNotifications || 'default',
            mobile: subscription.mobilePushNotifications || 'default',
            email: subscription.emailNotifications || 'default'
        };
    }
};
```

---

## 🔄 **Caching and Synchronization**

### **1. Document Map Store**

#### **Efficient Document Storage**
```typescript
// Document map store for fast lookups
export const createDocumentMapStore = <T extends { _id: string }>() => {
    const store = new Map<string, T>();
    const listeners = new Set<(data: T[]) => void>();
    
    return {
        // Store document
        store(document: T): void {
            store.set(document._id, document);
            this.notifyListeners();
        },
        
        // Get document by ID
        get(id: string): T | undefined {
            return store.get(id);
        },
        
        // Get all documents
        getState(): T[] {
            return Array.from(store.values());
        },
        
        // Delete document
        delete(id: string): boolean {
            const deleted = store.delete(id);
            if (deleted) {
                this.notifyListeners();
            }
            return deleted;
        },
        
        // Clear all documents
        clear(): void {
            store.clear();
            this.notifyListeners();
        },
        
        // Subscribe to changes
        subscribe(listener: (data: T[]) => void): () => void {
            listeners.add(listener);
            return () => listeners.delete(listener);
        },
        
        // Notify listeners of changes
        notifyListeners(): void {
            const data = this.getState();
            listeners.forEach(listener => listener(data));
        }
    };
};
```

### **2. Real-time Synchronization**

#### **Streamer Integration**
```typescript
// Automatic synchronization with server events
export class ModelSynchronizer {
    private subscriptions: Map<string, Meteor.SubscriptionHandle> = new Map();
    
    // Initialize synchronization for all models
    init(): void {
        this.syncMessages();
        this.syncRooms();
        this.syncUsers();
        this.syncSubscriptions();
    }
    
    // Synchronize messages
    private syncMessages(): void {
        // Listen to message streams
        notifications.onRoom('message', (message: IMessage) => {
            Messages.state.store(message);
        });
        
        notifications.onRoom('messageUpdate', (message: IMessage) => {
            Messages.state.store(message);
        });
        
        notifications.onRoom('messageDelete', (data: { _id: string }) => {
            Messages.state.delete(data._id);
        });
    }
    
    // Synchronize rooms
    private syncRooms(): void {
        notifications.onUser('rooms-changed', (data: { type: string; room: IRoom }) => {
            switch (data.type) {
                case 'inserted':
                case 'updated':
                    Rooms.state.store(data.room);
                    break;
                case 'removed':
                    Rooms.state.delete(data.room._id);
                    break;
            }
        });
    }
    
    // Synchronize users
    private syncUsers(): void {
        notifications.onUser('users-changed', (data: { type: string; user: IUser }) => {
            switch (data.type) {
                case 'inserted':
                case 'updated':
                    Users.upsert(data.user._id, data.user);
                    break;
                case 'removed':
                    Users.remove(data.user._id);
                    break;
            }
        });
    }
    
    // Synchronize subscriptions
    private syncSubscriptions(): void {
        const subscription = Meteor.subscribe('stream-notify-user', Meteor.userId(), false);
        this.subscriptions.set('user-notifications', subscription);
        
        notifications.onUser('subscriptions-changed', (data: { type: string; subscription: ISubscription }) => {
            switch (data.type) {
                case 'inserted':
                case 'updated':
                    Subscriptions.upsert(data.subscription._id, data.subscription);
                    break;
                case 'removed':
                    Subscriptions.remove(data.subscription._id);
                    break;
            }
        });
    }
    
    // Cleanup subscriptions
    cleanup(): void {
        this.subscriptions.forEach(sub => sub.stop());
        this.subscriptions.clear();
    }
}
```

---

## 🔒 **Authorization Models**

### **1. Permissions Model (`Permissions.ts`)**

```typescript
import { createDocumentMapStore } from '../../../../client/lib/cachedCollections/DocumentMapStore';

// Permission cache for authorization checks
export const Permissions = {
    state: createDocumentMapStore<IPermission>(),
    
    // Check if permission exists
    hasPermission(permissionId: string): boolean {
        return !!this.state.get(permissionId);
    },
    
    // Get permission roles
    getPermissionRoles(permissionId: string): string[] {
        const permission = this.state.get(permissionId);
        return permission?.roles || [];
    }
};

// Authorization cache collection
export const AuthzCachedCollection = {
    ready: new ReactiveVar(false),
    
    // Set cache as ready
    setReady(): void {
        this.ready.set(true);
    },
    
    // Check if cache is ready
    isReady(): boolean {
        return this.ready.get();
    }
};
```

### **2. Roles Model (`Roles.ts`)**

```typescript
import { createDocumentMapStore } from '../../../../client/lib/cachedCollections/DocumentMapStore';

// Role management
export const Roles = {
    state: createDocumentMapStore<IRole>(),
    
    // Get role by ID
    getRole(roleId: string): IRole | undefined {
        return this.state.get(roleId);
    },
    
    // Get role scope
    getRoleScope(roleId: string): string | undefined {
        const role = this.state.get(roleId);
        return role?.scope;
    },
    
    // Check if role is system role
    isSystemRole(roleId: string): boolean {
        const systemRoles = ['admin', 'moderator', 'user', 'bot', 'guest'];
        return systemRoles.includes(roleId);
    },
    
    // Get all roles
    getAllRoles(): IRole[] {
        return this.state.getState();
    }
};
```

---

## ⚡ **Performance Optimization**

### **1. Efficient Queries**

```typescript
// Optimized query patterns for models
export class ModelQueries {
    
    // Get recent messages for room (optimized)
    static getRecentMessages(roomId: string, limit: number = 50): IMessage[] {
        return Messages.state.getState()
            .filter(msg => msg.rid === roomId)
            .sort((a, b) => b.ts.getTime() - a.ts.getTime())
            .slice(0, limit);
    }
    
    // Get unread subscriptions (optimized)
    static getUnreadSubscriptions(userId: string): ISubscription[] {
        return Subscriptions.find({
            'u._id': userId,
            unread: { $gt: 0 }
        }).fetch();
    }
    
    // Get user's rooms (optimized with caching)
    static getUserRooms(userId: string): IRoom[] {
        const subscriptions = Subscriptions.find({ 'u._id': userId }).fetch();
        const roomIds = subscriptions.map(sub => sub.rid);
        
        return roomIds
            .map(roomId => Rooms.state.get(roomId))
            .filter(Boolean) as IRoom[];
    }
}
```

### **2. Memory Management**

```typescript
// Memory-efficient model management
export class ModelMemoryManager {
    private static readonly MAX_MESSAGES_PER_ROOM = 100;
    private static readonly MAX_CACHED_ROOMS = 50;
    
    // Clean up old messages
    static cleanupMessages(): void {
        const allMessages = Messages.state.getState();
        const messagesByRoom = new Map<string, IMessage[]>();
        
        // Group messages by room
        allMessages.forEach(msg => {
            if (!messagesByRoom.has(msg.rid)) {
                messagesByRoom.set(msg.rid, []);
            }
            messagesByRoom.get(msg.rid)!.push(msg);
        });
        
        // Keep only recent messages per room
        messagesByRoom.forEach((messages, roomId) => {
            if (messages.length > this.MAX_MESSAGES_PER_ROOM) {
                const sorted = messages.sort((a, b) => b.ts.getTime() - a.ts.getTime());
                const toRemove = sorted.slice(this.MAX_MESSAGES_PER_ROOM);
                
                toRemove.forEach(msg => {
                    Messages.state.delete(msg._id);
                });
            }
        });
    }
    
    // Clean up unused room cache
    static cleanupRooms(): void {
        const allRooms = Rooms.state.getState();
        const activeRoomIds = this.getActiveRoomIds();
        
        const inactiveRooms = allRooms.filter(room => !activeRoomIds.has(room._id));
        
        if (inactiveRooms.length > this.MAX_CACHED_ROOMS) {
            const sortedByLastActivity = inactiveRooms.sort((a, b) => 
                (b.lm || b.ts).getTime() - (a.lm || a.ts).getTime()
            );
            
            const toRemove = sortedByLastActivity.slice(this.MAX_CACHED_ROOMS);
            toRemove.forEach(room => {
                Rooms.state.delete(room._id);
            });
        }
    }
    
    private static getActiveRoomIds(): Set<string> {
        const userId = Meteor.userId();
        if (!userId) return new Set();
        
        const subscriptions = Subscriptions.find({ 'u._id': userId }).fetch();
        return new Set(subscriptions.map(sub => sub.rid));
    }
    
    // Start periodic cleanup
    static startCleanup(): void {
        setInterval(() => {
            this.cleanupMessages();
            this.cleanupRooms();
        }, 5 * 60 * 1000); // Every 5 minutes
    }
}
```

---

## 🔮 **Migration to Modern State Management**

### **1. Deprecation Notice**

All models in this module are marked as deprecated in favor of modern state management:

```typescript
/** 
 * @deprecated 
 * New code should:
 * - Fetch data from REST API
 * - Listen to changes via streamer events  
 * - Store state in Tanstack Query
 * - Use React state management patterns
 */
```

### **2. Modern Alternative Pattern**

```typescript
// Modern approach using Tanstack Query
import { useQuery, useQueryClient } from '@tanstack/react-query';

// Modern message fetching
export const useMessages = (roomId: string) => {
    const queryClient = useQueryClient();
    
    // Fetch messages from REST API
    const query = useQuery({
        queryKey: ['messages', roomId],
        queryFn: () => sdk.get(`/api/v1/rooms/${roomId}/messages`),
        staleTime: 30000, // 30 seconds
    });
    
    // Listen to real-time updates
    useEffect(() => {
        const unsubscribe = notifications.onRoom(roomId, 'message', (message) => {
            queryClient.setQueryData(['messages', roomId], (old: any) => ({
                ...old,
                messages: [message, ...old.messages]
            }));
        });
        
        return unsubscribe;
    }, [roomId, queryClient]);
    
    return query;
};

// Modern room data fetching
export const useRoom = (roomId: string) => {
    return useQuery({
        queryKey: ['room', roomId],
        queryFn: () => sdk.get(`/api/v1/rooms.info?roomId=${roomId}`),
        staleTime: 60000, // 1 minute
    });
};
```

---

## 🚀 **Future Migration Strategy**

### **1. Gradual Migration Plan**
1. **Phase 1**: Introduce Tanstack Query alongside existing models
2. **Phase 2**: Migrate high-traffic components to new pattern
3. **Phase 3**: Replace model usage in critical paths
4. **Phase 4**: Remove deprecated models

### **2. Modern State Architecture**
```
┌─────────────────────────────────────┐
│         React Components           │ ← UI Layer
├─────────────────────────────────────┤
│        Tanstack Query              │ ← State Management
├─────────────────────────────────────┤
│         REST API                   │ ← Data Fetching
├─────────────────────────────────────┤
│      Streamer Events               │ ← Real-time Updates
└─────────────────────────────────────┘
```

---

*The Models module provides the essential data layer for Rocket.Chat's client-side architecture, offering efficient caching and real-time synchronization while transitioning toward modern state management patterns for improved performance and maintainability.*