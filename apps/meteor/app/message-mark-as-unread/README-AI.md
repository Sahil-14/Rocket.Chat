# Unread Message Management System Documentation

## Overview

The **Unread Message Management System** in Rocket.Chat provides users with **granular control over their read/unread status** for messages, allowing them to manually mark messages as unread for follow-up or attention. This system enhances productivity by enabling users to maintain personal reminders and organize their workflow around important conversations.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  Unread Message Management Architecture                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  User Action    │───►│  Unread Mark    │───►│  Subscription   │     │
│  │  (Mark Unread)  │    │  Processing     │    │  Management     │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Context Menu  │    │ • Validation    │    │ • Last Seen     │     │
│  │ • Keyboard      │    │ • Message       │    │   Update        │     │
│  │   Shortcut      │    │   Timestamp     │    │ • Badge Count   │     │
│  │ • Bulk Actions  │    │ • Room Check    │    │ • UI Refresh    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Notification System   │                         │
│                    │ • Unread Indicators     │                         │
│                    │ • Badge Updates         │                         │
│                    │ • Room List Sync        │                         │
│                    │ • Real-time Updates     │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
message-mark-as-unread/
└── server/                        # Server-side unread processing
    ├── unreadMessages.ts         # Core unread marking logic
    ├── logger.ts                 # Logging utilities
    └── index.ts                  # Module initialization
```

## 🎯 Core Functionality

### 1. **Unread Message Processing**

The unread system allows users to manipulate their read status for better message management:

#### **Core Unread Implementation:**

```typescript
// Main function to mark messages as unread
export const unreadMessages = async (
    userId: string, 
    firstUnreadMessage?: Pick<IMessage, '_id'>, 
    room?: IRoom['_id']
): Promise<void> => {
    // Method 1: Mark entire room as unread (from latest message)
    if (room && typeof room === 'string') {
        // Find the latest message in the room
        const lastMessage = (
            await Messages.findVisibleByRoomId(room, {
                limit: 1,
                sort: { ts: -1 },  // Most recent first
            }).toArray()
        )[0];

        // Validate that there are messages to mark unread
        if (!lastMessage) {
            throw new Meteor.Error('error-no-message-for-unread', 
                'There are no messages to mark unread', {
                method: 'unreadMessages',
                action: 'Unread_messages',
            });
        }

        // Update subscription to mark from latest message timestamp
        const setAsUnreadResponse = await Subscriptions.setAsUnreadByRoomIdAndUserId(
            lastMessage.rid, 
            userId, 
            lastMessage.ts
        );

        // Notify UI if subscription was updated
        if (setAsUnreadResponse.modifiedCount) {
            void notifyOnSubscriptionChangedByRoomIdAndUserId(lastMessage.rid, userId);
        }

        return;
    }

    // Method 2: Mark from specific message
    if (typeof firstUnreadMessage?._id !== 'string') {
        throw new Meteor.Error('error-action-not-allowed', 'Not allowed', {
            method: 'unreadMessages',
            action: 'Unread_messages',
        });
    }

    // Retrieve the target message
    const originalMessage = await Messages.findOneById(firstUnreadMessage._id, {
        projection: {
            u: 1,      // Message author
            rid: 1,    // Room ID
            ts: 1,     // Timestamp
        },
    });

    // Validate message exists and user is not marking their own message
    if (!originalMessage || userId === originalMessage.u._id) {
        throw new Meteor.Error('error-action-not-allowed', 'Not allowed', {
            method: 'unreadMessages',
            action: 'Unread_messages',
        });
    }

    // Get user's current last seen timestamp for the room
    const lastSeen = (await Subscriptions.findOneByRoomIdAndUserId(
        originalMessage.rid, 
        userId
    ))?.ls;

    if (!lastSeen) {
        throw new Meteor.Error('error-action-not-allowed', 'Not allowed', {
            method: 'unreadMessages',
            action: 'Unread_messages',
        });
    }

    // Check if message is already unread (timestamp is after last seen)
    if (originalMessage.ts >= lastSeen) {
        return logger.debug('Provided message is already marked as unread');
    }

    // Update subscription to mark from this message timestamp
    logger.debug(`Updating unread message of ${originalMessage.ts} as the first unread`);
    const setAsUnreadResponse = await Subscriptions.setAsUnreadByRoomIdAndUserId(
        originalMessage.rid, 
        userId, 
        originalMessage.ts
    );

    // Notify UI components about subscription change
    if (setAsUnreadResponse.modifiedCount) {
        void notifyOnSubscriptionChangedByRoomIdAndUserId(originalMessage.rid, userId);
    }
};
```

#### **Meteor Method Integration:**

```typescript
// Meteor method wrapper for client-server communication
Meteor.methods<ServerMethods>({
    async unreadMessages(firstUnreadMessage, room) {
        const userId = Meteor.userId();
        
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user', {
                method: 'unreadMessages',
            });
        }

        return unreadMessages(userId, firstUnreadMessage, room);
    }
});

// TypeScript interface for method definition
declare module '@rocket.chat/ddp-client' {
    interface ServerMethods {
        unreadMessages(
            firstUnreadMessage?: Pick<IMessage, '_id'>, 
            room?: IRoom['_id']
        ): void;
    }
}
```

### 2. **Subscription-Based Unread Tracking**

#### **How Unread Status Works:**

The unread system operates on the principle of tracking a user's "last seen" timestamp (`ls`) in their room subscription:

```typescript
// Subscription schema for unread tracking
interface ISubscription {
    _id: string;
    rid: string;           // Room ID
    u: {                   // User information
        _id: string;
        username: string;
    };
    ls: Date;              // Last Seen timestamp - key for unread logic
    unread: number;        // Count of unread messages
    userMentions: number;  // Count of unread mentions
    groupMentions: number; // Count of unread @all/@here mentions
    // ... other fields
}
```

**Unread Logic Explanation:**
- **Read Messages:** Messages with `ts <= subscription.ls` are considered read
- **Unread Messages:** Messages with `ts > subscription.ls` are considered unread
- **Mark as Unread:** Sets `subscription.ls` to the timestamp just before the target message

#### **Subscription Update Operations:**

```typescript
// Database operations for unread management
const UnreadOperations = {
    // Set specific timestamp as last seen
    async setAsUnreadByTimestamp(
        roomId: string, 
        userId: string, 
        timestamp: Date
    ): Promise<UpdateResult> {
        return Subscriptions.updateOne(
            { 
                rid: roomId, 
                'u._id': userId 
            },
            { 
                $set: { 
                    ls: new Date(timestamp.getTime() - 1)  // Just before target message
                }
            }
        );
    },

    // Mark entire room as unread from latest message
    async setRoomAsUnread(
        roomId: string, 
        userId: string
    ): Promise<void> {
        // Get latest message timestamp
        const latestMessage = await Messages.findOne(
            { rid: roomId },
            { 
                sort: { ts: -1 }, 
                projection: { ts: 1 } 
            }
        );

        if (latestMessage) {
            await this.setAsUnreadByTimestamp(roomId, userId, latestMessage.ts);
        }
    },

    // Get unread message count for user in room
    async getUnreadCount(roomId: string, userId: string): Promise<number> {
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(
            roomId, 
            userId, 
            { projection: { ls: 1 } }
        );

        if (!subscription?.ls) {
            return 0;
        }

        // Count messages newer than last seen
        return Messages.countDocuments({
            rid: roomId,
            ts: { $gt: subscription.ls }
        });
    },

    // Get first unread message for user in room
    async getFirstUnreadMessage(
        roomId: string, 
        userId: string
    ): Promise<IMessage | null> {
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(
            roomId, 
            userId, 
            { projection: { ls: 1 } }
        );

        if (!subscription?.ls) {
            return null;
        }

        // Find first message after last seen
        return Messages.findOne({
            rid: roomId,
            ts: { $gt: subscription.ls }
        }, {
            sort: { ts: 1 }  // Oldest first
        });
    }
};
```

### 3. **Unread Status Validation**

#### **Business Logic Validation:**

```typescript
// Validation rules for unread operations
const UnreadValidation = {
    // Validate user can mark message as unread
    async validateUnreadAction(
        userId: string, 
        messageId: string
    ): Promise<{
        message: IMessage;
        subscription: ISubscription;
        canMarkUnread: boolean;
        reason?: string;
    }> {
        // Get message details
        const message = await Messages.findOneById(messageId);
        if (!message) {
            return {
                message: null as any,
                subscription: null as any,
                canMarkUnread: false,
                reason: 'Message not found'
            };
        }

        // Check if user is trying to mark their own message
        if (message.u._id === userId) {
            return {
                message,
                subscription: null as any,
                canMarkUnread: false,
                reason: 'Cannot mark own messages as unread'
            };
        }

        // Get user's subscription to the room
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(
            message.rid,
            userId
        );

        if (!subscription) {
            return {
                message,
                subscription: null as any,
                canMarkUnread: false,
                reason: 'User not subscribed to room'
            };
        }

        // Check if message is already unread
        if (subscription.ls && message.ts > subscription.ls) {
            return {
                message,
                subscription,
                canMarkUnread: false,
                reason: 'Message is already unread'
            };
        }

        return {
            message,
            subscription,
            canMarkUnread: true
        };
    },

    // Validate room-wide unread action
    async validateRoomUnreadAction(
        userId: string, 
        roomId: string
    ): Promise<{
        canMarkUnread: boolean;
        reason?: string;
        messageCount?: number;
    }> {
        // Check user subscription
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(roomId, userId);
        if (!subscription) {
            return {
                canMarkUnread: false,
                reason: 'User not subscribed to room'
            };
        }

        // Count messages in room
        const messageCount = await Messages.countDocuments({ rid: roomId });
        if (messageCount === 0) {
            return {
                canMarkUnread: false,
                reason: 'No messages in room to mark unread'
            };
        }

        return {
            canMarkUnread: true,
            messageCount
        };
    }
};
```

## 🔄 Unread Message Workflow

### 1. **Mark Message as Unread Flow**

```
User Right-clicks Message → "Mark as Unread"
                ↓
        Validate User Permissions
                ↓
        Check Message is Not User's Own
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Unread Processing Steps:                       │
    │  1. Get message timestamp                       │
    │  2. Verify message is currently read            │
    │  3. Update subscription last seen               │
    │  4. Recalculate unread counts                   │
    │  5. Update UI indicators                        │
    │  6. Notify subscription changes                 │
    └─────────────────────────────────────────────────┘
                ↓
        Message marked as unread in room
```

### 2. **Room-Wide Unread Flow**

```
User Clicks "Mark Room as Unread"
                ↓
        Find Latest Message in Room
                ↓
        Validate Room Has Messages
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Room Unread Processing:                        │
    │  1. Get latest message timestamp                │
    │  2. Set as new unread baseline                  │
    │  3. Update subscription last seen               │
    │  4. Refresh unread badge                        │
    │  5. Update room list sorting                    │
    └─────────────────────────────────────────────────┘
                ↓
        Entire room marked as unread
```

## 🎨 User Interface Integration

### 1. **Context Menu Integration**

```typescript
// Context menu for mark as unread
const MessageContextMenu: React.FC<{
    message: IMessage;
    onClose: () => void;
}> = ({ message, onClose }) => {
    const currentUserId = Meteor.userId();
    const isOwnMessage = message.u._id === currentUserId;
    
    // Don't show unread option for own messages
    if (isOwnMessage) {
        return null;
    }

    const handleMarkUnread = async () => {
        try {
            await Meteor.call('unreadMessages', { _id: message._id });
            showToast('Message marked as unread', 'success');
            onClose();
            
            // Optional: scroll to unread indicator
            scrollToUnreadIndicator();
            
        } catch (error) {
            console.error('Error marking as unread:', error);
            showToast(`Failed to mark as unread: ${error.reason}`, 'error');
        }
    };

    return (
        <ContextMenuItem
            icon="eye-off"
            label="Mark as unread"
            onClick={handleMarkUnread}
        />
    );
};
```

### 2. **Room Header Actions**

```typescript
// Room header action for marking entire room unread
const RoomHeaderActions: React.FC<{ roomId: string }> = ({ roomId }) => {
    const [isLoading, setIsLoading] = useState(false);

    const handleMarkRoomUnread = async () => {
        setIsLoading(true);
        
        try {
            await Meteor.call('unreadMessages', undefined, roomId);
            showToast('Room marked as unread', 'success');
            
            // Track analytics
            Analytics.track('room_marked_unread', {
                roomId: roomId
            });
            
        } catch (error) {
            console.error('Error marking room as unread:', error);
            showToast(`Failed to mark room as unread: ${error.reason}`, 'error');
        } finally {
            setIsLoading(false);
        }
    };

    return (
        <DropdownMenuItem
            onClick={handleMarkRoomUnread}
            disabled={isLoading}
        >
            <Icon name="eye-off" />
            Mark room as unread
            {isLoading && <Spinner size="tiny" />}
        </DropdownMenuItem>
    );
};
```

### 3. **Keyboard Shortcut Support**

```typescript
// Keyboard shortcut handler
const useUnreadShortcuts = (roomId: string) => {
    useEffect(() => {
        const handleKeyboard = (event: KeyboardEvent) => {
            // Ctrl/Cmd + Shift + U = Mark as unread
            if ((event.ctrlKey || event.metaKey) && event.shiftKey && event.key === 'U') {
                event.preventDefault();
                
                // Mark entire room as unread
                Meteor.call('unreadMessages', undefined, roomId).catch(error => {
                    console.error('Keyboard shortcut unread error:', error);
                });
            }
        };

        document.addEventListener('keydown', handleKeyboard);
        return () => document.removeEventListener('keydown', handleKeyboard);
    }, [roomId]);
};
```

### 4. **Unread Indicator Styling**

```css
/* Unread message indicators */
.unread-indicator {
    position: absolute;
    left: -8px;
    top: 50%;
    transform: translateY(-50%);
    width: 6px;
    height: 20px;
    background-color: #ef4444;
    border-radius: 3px;
    opacity: 0.8;
}

.unread-indicator.pulse {
    animation: unread-pulse 2s infinite;
}

@keyframes unread-pulse {
    0% { opacity: 0.8; }
    50% { opacity: 1; }
    100% { opacity: 0.8; }
}

/* Unread count badge */
.unread-count-badge {
    background-color: #ef4444;
    color: white;
    border-radius: 10px;
    padding: 2px 6px;
    font-size: 11px;
    font-weight: 600;
    min-width: 16px;
    text-align: center;
    line-height: 1.2;
}

/* Room list unread styling */
.room-list-item.has-unread {
    background-color: rgba(239, 68, 68, 0.05);
    border-left: 3px solid #ef4444;
    font-weight: 600;
}

.room-list-item.has-unread .room-name {
    color: #1f2937;
}

/* Message list unread separator */
.unread-separator {
    display: flex;
    align-items: center;
    margin: 16px 0;
    color: #ef4444;
    font-size: 12px;
    font-weight: 600;
    text-transform: uppercase;
}

.unread-separator::before,
.unread-separator::after {
    content: '';
    flex: 1;
    height: 1px;
    background-color: #ef4444;
    opacity: 0.3;
}

.unread-separator::before {
    margin-right: 12px;
}

.unread-separator::after {
    margin-left: 12px;
}
```

## ⚡ Performance Optimizations

### 1. **Efficient Unread Queries**

```typescript
// Optimized unread counting
const UnreadQueries = {
    // Get unread counts for multiple rooms
    async getMultipleRoomUnreadCounts(
        userId: string, 
        roomIds: string[]
    ): Promise<Record<string, number>> {
        // Get user's subscriptions with last seen timestamps
        const subscriptions = await Subscriptions.find({
            'u._id': userId,
            rid: { $in: roomIds }
        }, {
            projection: { rid: 1, ls: 1 }
        }).toArray();

        // Build aggregation pipeline for efficient counting
        const unreadCounts: Record<string, number> = {};
        
        await Promise.all(subscriptions.map(async (sub) => {
            if (sub.ls) {
                const count = await Messages.countDocuments({
                    rid: sub.rid,
                    ts: { $gt: sub.ls }
                });
                unreadCounts[sub.rid] = count;
            } else {
                unreadCounts[sub.rid] = 0;
            }
        }));

        return unreadCounts;
    },

    // Get total unread count for user
    async getTotalUnreadCount(userId: string): Promise<number> {
        const subscriptions = await Subscriptions.find({
            'u._id': userId,
            ls: { $exists: true }
        }, {
            projection: { rid: 1, ls: 1 }
        }).toArray();

        let totalUnread = 0;
        
        await Promise.all(subscriptions.map(async (sub) => {
            const count = await Messages.countDocuments({
                rid: sub.rid,
                ts: { $gt: sub.ls }
            });
            totalUnread += count;
        }));

        return totalUnread;
    }
};
```

### 2. **Real-time Subscription Updates**

```typescript
// Reactive unread count system
const UnreadReactivity = {
    // Subscribe to unread count changes
    subscribeToUnreadCounts(userId: string) {
        return Meteor.subscribe('userUnreadCounts', userId);
    },

    // Reactive helper for unread count
    getReactiveUnreadCount(roomId: string): number {
        const subscription = Subscriptions.findOne({
            'u._id': Meteor.userId(),
            rid: roomId
        }, {
            fields: { ls: 1 }
        });

        if (!subscription?.ls) {
            return 0;
        }

        return Messages.find({
            rid: roomId,
            ts: { $gt: subscription.ls }
        }).count();
    },

    // Watch for unread changes
    watchUnreadChanges(roomId: string, callback: (count: number) => void) {
        const computation = Tracker.autorun(() => {
            const count = this.getReactiveUnreadCount(roomId);
            callback(count);
        });

        return () => computation.stop();
    }
};
```

## 📊 Analytics and Monitoring

### 1. **Unread Usage Analytics**

```typescript
// Unread analytics collection
const UnreadAnalytics = {
    // Track unread action
    async trackUnreadAction(
        userId: string, 
        roomId: string, 
        type: 'message' | 'room',
        messageId?: string
    ) {
        await Analytics.track('message_marked_unread', {
            userId: userId,
            roomId: roomId,
            type: type,
            messageId: messageId,
            timestamp: new Date()
        });
    },

    // Get unread usage statistics
    async getUnreadStats(userId?: string, roomId?: string) {
        // Implementation for gathering unread usage statistics
        const pipeline: any[] = [];

        // Add match conditions based on parameters
        if (userId || roomId) {
            const match: any = {};
            if (userId) match.userId = userId;
            if (roomId) match.roomId = roomId;
            pipeline.push({ $match: match });
        }

        pipeline.push(
            {
                $group: {
                    _id: null,
                    totalUnreadActions: { $sum: 1 },
                    uniqueUsers: { $addToSet: '$userId' },
                    uniqueRooms: { $addToSet: '$roomId' },
                    messageUnreads: {
                        $sum: { $cond: [{ $eq: ['$type', 'message'] }, 1, 0] }
                    },
                    roomUnreads: {
                        $sum: { $cond: [{ $eq: ['$type', 'room'] }, 1, 0] }
                    }
                }
            }
        );

        const result = await Analytics.aggregate(pipeline).toArray();
        return result[0] || {
            totalUnreadActions: 0,
            uniqueUsers: [],
            uniqueRooms: [],
            messageUnreads: 0,
            roomUnreads: 0
        };
    }
};
```

## 🔧 Configuration and Settings

### 1. **Unread System Settings**

```typescript
// Unread-related system settings
export const createUnreadSettings = () =>
    settingsRegistry.addGroup('Message', async function () {
        await this.section('Unread', async function () {
            await this.add('Message_AllowUnreadManagement', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Allow users to manually mark messages as unread'
            });

            await this.add('Message_UnreadIndicator_Enabled', true, {
                type: 'boolean',
                public: true,
                enableQuery: { _id: 'Message_AllowUnreadManagement', value: true },
                i18nDescription: 'Show unread indicators in message list'
            });

            await this.add('Message_UnreadSeparator_Enabled', true, {
                type: 'boolean',
                public: true,
                enableQuery: { _id: 'Message_AllowUnreadManagement', value: true },
                i18nDescription: 'Show unread separator line in messages'
            });
        });
    });
```

## 📚 API Reference

### **Server Methods**

```typescript
// Unread-related Meteor methods
interface UnreadMethods {
    // Mark messages as unread
    unreadMessages(
        firstUnreadMessage?: Pick<IMessage, '_id'>, 
        room?: IRoom['_id']
    ): Promise<void>;

    // Get unread count for room
    getUnreadCount(roomId: string): Promise<number>;

    // Get first unread message
    getFirstUnreadMessage(roomId: string): Promise<IMessage | null>;
}
```

### **Template Helpers**

```typescript
// Client-side unread helpers
Template.registerHelper({
    // Get unread count for room
    unreadCount(roomId: string): number {
        const userId = Meteor.userId();
        if (!userId) return 0;
        
        return UnreadReactivity.getReactiveUnreadCount(roomId);
    },

    // Check if message is unread
    isMessageUnread(message: IMessage, roomId: string): boolean {
        const subscription = Subscriptions.findOne({
            'u._id': Meteor.userId(),
            rid: roomId
        });
        
        return !!(subscription?.ls && message.ts > subscription.ls);
    },

    // Get total unread across all rooms
    totalUnreadCount(): number {
        const userId = Meteor.userId();
        if (!userId) return 0;
        
        return Subscriptions.find({
            'u._id': userId,
            unread: { $gt: 0 }
        }).count();
    }
});
```

## 🔗 Integration Points

### **With Notification System**
- Unread count updates in real-time
- Push notification triggers for unread thresholds
- Email digest for accumulated unread messages

### **With Search System**
- Search within unread messages
- Filter search results by read/unread status
- Quick access to unread content

### **With Room Management**
- Room sorting by unread status
- Unread indicators in room lists
- Bulk unread management across rooms

### **With Mobile Apps**
- Sync unread status across devices
- Push notifications for unread messages
- Badge count updates on app icons

This unread message management system provides users with powerful tools to organize their attention and workflow while maintaining excellent performance and integration with Rocket.Chat's ecosystem.