# Message Threading System Documentation

## Overview

The **Message Threading System** in Rocket.Chat provides organized conversation management by allowing users to create **threaded discussions** from any message. This system enables focused conversations without cluttering the main chat flow, making it ideal for detailed discussions, follow-ups, and maintaining conversation context in busy channels.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Message Threading Architecture                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  Main Message   │───►│   Thread        │───►│   Thread        │     │
│  │   (Parent)      │    │   Creation      │    │   Management    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Original Msg  │    │ • Thread ID     │    │ • Follow/Unfollow│     │
│  │ • Thread Count  │    │   Generation    │    │ • Notification   │     │
│  │ • Reply Preview │    │ • Reply Linking │    │   Management     │     │
│  │ • Participants  │    │ • Parent Ref    │    │ • Read Receipts  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Thread Storage &      │                         │
│                    │   Relationship Mgmt     │                         │
│                    │ • Message Hierarchy     │                         │
│                    │ • Subscription Updates  │                         │
│                    │ • Unread Thread Counts  │                         │
│                    │ • Follower Management   │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
threads/
├── server/                        # Server-side thread processing
│   ├── functions.ts              # Core thread logic and utilities
│   ├── hooks/                    # Event hooks for thread lifecycle
│   │   └── aftersavemessage.ts  # Post-message processing
│   ├── methods/                  # Meteor methods for client communication
│   │   ├── getThreadMessages.ts # Retrieve thread messages
│   │   ├── getThreadsList.ts    # Get user's thread list
│   │   ├── followMessage.ts     # Follow/unfollow thread
│   │   └── unfollowMessage.ts   # Unfollow thread
│   └── index.ts                 # Module initialization and settings
└── README.md                     # Documentation
```

## 🎯 Core Functionality

### 1. **Thread Creation and Linking**

The threading system creates hierarchical message relationships using a parent-child model:

#### **Thread ID Generation:**

```typescript
// Thread creation when user replies to a message
const createThread = (parentMessage: IMessage): string => {
    // Use parent message ID as thread ID (tmid - Thread Message ID)
    const tmid = parentMessage._id;
    
    // Thread messages reference the parent via tmid
    return tmid;
};

// Message structure for thread replies
interface ThreadMessage extends IMessage {
    tmid: string;          // Thread Message ID - links to parent
    replies?: string[];    // Array of user IDs who replied in thread
    tcount?: number;       // Total count of thread replies
    tlm?: Date;           // Thread Last Message timestamp
}
```

#### **Thread Relationship Management:**

```typescript
// Core thread processing function
export async function reply(
    { tmid }: { tmid?: string }, 
    message: IMessage, 
    parentMessage: IMessage, 
    followers: string[]
) {
    if (!tmid || isEditedMessage(message)) {
        return false;
    }

    const { rid, ts, u } = message;

    // Extract mentions from the thread reply
    const { toAll, toHere, mentionIds } = await getMentions(message);

    // Build list of users who should be notified about this thread reply
    const addToReplies = [
        ...new Set([
            ...followers,                    // Existing thread followers
            ...mentionIds,                  // Users mentioned in this reply
            ...(Array.isArray(parentMessage.replies) && parentMessage.replies.length 
                ? [u._id]                   // Current user (if not first reply)
                : [parentMessage.u._id, u._id]  // Parent author + current user (first reply)
            ),
        ]),
    ];

    // Update parent message with thread metadata
    await Messages.updateRepliesByThreadId(tmid, addToReplies, ts);

    // Get thread followers and highlight users for notifications
    const [highlightsUids, threadFollowers] = await Promise.all([
        getUserIdsFromHighlights(rid, message),  // Users with highlight words
        Messages.getThreadFollowsByThreadId(tmid), // Current thread followers
    ]);

    // Filter followers (exclude message sender and mentioned users)
    const threadFollowersUids = threadFollowers?.filter(
        (userId) => userId !== u._id && !mentionIds.includes(userId)
    ) || [];

    // Setup notification options
    const notifyOptions = toAll || toHere ? { groupMention: true } : {};
    const mentionedUsers = [...new Set([...mentionIds, ...highlightsUids])];

    // Process notifications asynchronously
    const promises = [
        ReadReceipts.setAsThreadById(tmid),  // Mark as thread for read receipts
        Subscriptions.addUnreadThreadByRoomIdAndUserIds(
            rid, 
            threadFollowersUids, 
            tmid, 
            notifyOptions
        ),
    ];

    // Add unread notifications for mentioned users
    if (mentionedUsers.length) {
        promises.push(
            Subscriptions.addUnreadThreadByRoomIdAndUserIds(
                rid, 
                mentionedUsers, 
                tmid, 
                { userMention: true }
            )
        );
    }

    // Add unread notifications for highlighted users
    if (highlightsUids.length) {
        promises.push(
            Subscriptions.addUnreadThreadByRoomIdAndUserIds(
                rid, 
                highlightsUids, 
                tmid, 
                { groupMention: false }
            )
        );
    }

    await Promise.all(promises);
    return true;
}
```

### 2. **Thread Message Processing Pipeline**

#### **Complete Thread Processing Workflow:**

```typescript
// Main thread processing function called after message save
export async function processThreads(message: IMessage, room: IRoom) {
    // Only process messages that are part of a thread
    if (!message.tmid) {
        return message;
    }

    // Retrieve the parent message
    const parentMessage = await Messages.findOneById(message.tmid);
    if (!parentMessage) {
        return message;
    }

    // Extract mentioned users from the thread reply
    const { mentionIds } = await getMentions(message);

    // Build comprehensive list of users to notify
    const replies = [
        ...new Set([
            // Include existing thread participants
            ...((!parentMessage.tcount ? [parentMessage.u._id] : parentMessage.replies) || []),
            // Include direct message participants (for DMs)
            ...(!parentMessage.tcount && room.t === 'd' && room.uids ? room.uids : []),
            // Include mentioned users
            ...mentionIds,
        ]),
    ].filter((userId) => userId !== message.u._id);  // Exclude message sender

    // Execute thread processing steps
    await notifyUsersOnReply(message, replies);
    await metaData(message, parentMessage, replies);
    await notification(message, room, replies);
    
    // Notify UI components about thread message change
    void notifyOnMessageChange({
        id: message.tmid,
    });

    return message;
}

// Notification processing for thread replies
const notification = async (message: IMessage, room: IRoom, replies: string[]) => {
    if (isEditedMessage(message)) {
        return message;
    }

    // Send notifications to all thread participants
    await sendMessageNotifications(message, room, replies);
    return message;
};

// Update thread metadata
const metaData = async (message: IMessage, parentMessage: IMessage, replies: string[]) => {
    // Update parent message with thread statistics
    await Messages.updateOne(
        { _id: parentMessage._id },
        {
            $set: {
                replies: replies,
                tcount: (parentMessage.tcount || 0) + 1,
                tlm: message.ts,  // Thread Last Message timestamp
            }
        }
    );
};
```

### 3. **Thread Following System**

#### **Follow/Unfollow Thread Management:**

```typescript
// Follow a thread to receive notifications
export const followMessage = async (userId: string, messageId: string): Promise<boolean> => {
    // Validate message exists
    const message = await Messages.findOneById(messageId);
    if (!message) {
        throw new Meteor.Error('error-invalid-message', 'Invalid message', {
            method: 'followMessage',
        });
    }

    // Determine thread ID (either the message itself or its parent)
    const tmid = message.tmid || message._id;

    // Verify user has access to the room
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(
        message.rid, 
        userId, 
        { projection: { _id: 1 } }
    );
    
    if (!subscription) {
        throw new Meteor.Error('error-not-allowed', 'Not allowed', {
            method: 'followMessage',
        });
    }

    // Add user to thread followers
    await Messages.addThreadFollowerByThreadId(tmid, userId);
    
    // Mark thread as read for this user
    await Subscriptions.removeUnreadThreadByRoomIdAndUserId(
        message.rid, 
        userId, 
        tmid
    );

    return true;
};

// Unfollow a thread to stop receiving notifications
export const unfollowMessage = async (userId: string, messageId: string): Promise<boolean> => {
    const message = await Messages.findOneById(messageId);
    if (!message) {
        throw new Meteor.Error('error-invalid-message', 'Invalid message', {
            method: 'unfollowMessage',
        });
    }

    const tmid = message.tmid || message._id;

    // Remove user from thread followers
    await Messages.removeThreadFollowerByThreadId(tmid, userId);

    return true;
};
```

### 4. **Thread Data Retrieval**

#### **Get Thread Messages:**

```typescript
// Retrieve all messages in a thread
export const getThreadMessages = async (
    userId: string,
    { tmid, limit = 50, skip = 0 }: {
        tmid: string;
        limit?: number;
        skip?: number;
    }
): Promise<IMessage[]> => {
    // Verify parent message exists
    const parentMessage = await Messages.findOneById(tmid);
    if (!parentMessage) {
        throw new Meteor.Error('error-invalid-message', 'Invalid message', {
            method: 'getThreadMessages',
        });
    }

    // Check user has access to the room
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(
        parentMessage.rid,
        userId,
        { projection: { _id: 1 } }
    );

    if (!subscription) {
        throw new Meteor.Error('error-not-allowed', 'Not allowed', {
            method: 'getThreadMessages',
        });
    }

    // Get all thread messages including the parent
    const messages = await Messages.find({
        $or: [
            { _id: tmid },           // Parent message
            { tmid: tmid }           // Thread replies
        ]
    }, {
        sort: { ts: 1 },         // Chronological order
        limit: limit,
        skip: skip
    }).toArray();

    return messages;
};
```

#### **Get User's Threads List:**

```typescript
// Get list of threads user is participating in
export const getThreadsList = async (
    userId: string,
    { rid, limit = 50, skip = 0, type = 'all' }: {
        rid?: string;           // Optional: filter by room
        limit?: number;
        skip?: number;
        type?: 'all' | 'unread' | 'following';
    }
): Promise<{
    threads: IMessage[];
    total: number;
}> => {
    // Base query for threads user is involved in
    let query: any = {
        $or: [
            { 'replies': userId },              // User replied in thread
            { 'u._id': userId, tcount: { $exists: true } }, // User started thread
        ]
    };

    // Filter by room if specified
    if (rid) {
        query.rid = rid;
        
        // Verify user has access to the room
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(rid, userId);
        if (!subscription) {
            throw new Meteor.Error('error-not-allowed', 'Not allowed', {
                method: 'getThreadsList',
            });
        }
    }

    // Filter by type
    switch (type) {
        case 'unread':
            // Get threads with unread messages for this user
            const unreadThreads = await Subscriptions.find({
                'u._id': userId,
                ...(rid && { rid }),
                'unreadThreads': { $exists: true, $ne: {} }
            }).toArray();
            
            const unreadThreadIds = unreadThreads.flatMap(sub => 
                Object.keys(sub.unreadThreads || {})
            );
            
            query._id = { $in: unreadThreadIds };
            break;
            
        case 'following':
            // Get only threads user is explicitly following
            query[`threadFollowers.${userId}`] = { $exists: true };
            break;
    }

    // Execute query with pagination
    const [threads, total] = await Promise.all([
        Messages.find(query, {
            sort: { tlm: -1 },      // Sort by last thread message
            limit: limit,
            skip: skip,
            projection: {
                _id: 1,
                rid: 1,
                msg: 1,
                ts: 1,
                u: 1,
                tcount: 1,
                tlm: 1,
                replies: 1,
                threadFollowers: 1
            }
        }).toArray(),
        Messages.countDocuments(query)
    ]);

    return { threads, total };
};
```

## 🔄 Thread Workflow and User Experience

### 1. **Thread Creation Flow**

```
User Action: Click "Reply in Thread" on a message
                        ↓
              Generate Thread ID (tmid)
                        ↓
           Create Reply Message with tmid reference
                        ↓
    ┌─────────────────────────────────────────────────────┐
    │  Thread Processing Steps:                           │
    │  1. Link reply to parent message                    │
    │  2. Update parent message reply count               │
    │  3. Add user to thread followers                    │
    │  4. Create notification subscriptions               │
    │  5. Update UI with thread indicator                 │
    └─────────────────────────────────────────────────────┘
                        ↓
              Thread becomes visible in UI
```

### 2. **Thread Navigation and Management**

#### **Getting Thread Messages:**

```typescript
// Method to retrieve all messages in a thread
Meteor.methods<ServerMethods>({
    async getThreadMessages({ tmid, limit, skip }) {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user', {
                method: 'getThreadMessages',
            });
        }

        return getThreadMessages(userId, { tmid, limit, skip });
    },

    // Get paginated list of user's threads
    async getThreadsList(options) {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user', {
                method: 'getThreadsList',
            });
        }

        return getThreadsList(userId, options);
    },

    // Follow a thread for notifications
    async followMessage({ mid }) {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user', {
                method: 'followMessage',
            });
        }

        return followMessage(userId, mid);
    },

    // Unfollow a thread
    async unfollowMessage({ mid }) {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user', {
                method: 'unfollowMessage',
            });
        }

        return unfollowMessage(userId, mid);
    }
});
```

### 3. **Thread Notification System**

#### **Unread Thread Management:**

```typescript
// Thread notification processing
const ThreadNotifications = {
    // Add unread count for thread participants
    async addUnreadThread(
        roomId: string, 
        userIds: string[], 
        threadId: string, 
        options: {
            userMention?: boolean;
            groupMention?: boolean;
        } = {}
    ) {
        // Update subscriptions with unread thread information
        await Subscriptions.updateMany(
            {
                rid: roomId,
                'u._id': { $in: userIds }
            },
            {
                $inc: {
                    [`unreadThreads.${threadId}`]: 1,  // Increment thread unread count
                    ...(options.userMention && { userMentions: 1 }),
                    ...(options.groupMention && { groupMentions: 1 })
                }
            }
        );

        // Notify clients about subscription changes
        await Promise.all(userIds.map(userId =>
            notifyOnSubscriptionChangedByRoomIdAndUserId(roomId, userId)
        ));
    },

    // Remove unread count when user reads thread
    async removeUnreadThread(roomId: string, userId: string, threadId: string) {
        await Subscriptions.updateOne(
            {
                rid: roomId,
                'u._id': userId
            },
            {
                $unset: {
                    [`unreadThreads.${threadId}`]: ""
                }
            }
        );

        // Update UI
        await notifyOnSubscriptionChangedByRoomIdAndUserId(roomId, userId);
    },

    // Get unread thread count for user
    async getUnreadThreadCount(userId: string, roomId?: string): Promise<number> {
        const query: any = {
            'u._id': userId,
            unreadThreads: { $exists: true, $ne: {} }
        };

        if (roomId) {
            query.rid = roomId;
        }

        const subscriptions = await Subscriptions.find(query).toArray();
        
        return subscriptions.reduce((total, sub) => {
            const threadKeys = Object.keys(sub.unreadThreads || {});
            return total + threadKeys.length;
        }, 0);
    }
};
```

## 🎨 User Interface Integration

### 1. **Thread Indicators and UI Elements**

```typescript
// Template helpers for thread UI
Template.registerHelper({
    // Check if message has thread replies
    hasThreadReplies(message: IMessage): boolean {
        return !!(message.tcount && message.tcount > 0);
    },

    // Get thread reply count
    threadReplyCount(message: IMessage): number {
        return message.tcount || 0;
    },

    // Get last thread message time
    threadLastMessage(message: IMessage): Date | undefined {
        return message.tlm;
    },

    // Check if user is following thread
    isFollowingThread(message: IMessage): boolean {
        const userId = Meteor.userId();
        return !!(message.threadFollowers && message.threadFollowers[userId]);
    },

    // Get thread participants
    threadParticipants(message: IMessage): string[] {
        return message.replies || [];
    },

    // Format thread participant list
    threadParticipantNames(message: IMessage): string {
        const replies = message.replies || [];
        const maxShow = 3;
        
        if (replies.length <= maxShow) {
            return replies.join(', ');
        }
        
        return `${replies.slice(0, maxShow).join(', ')} and ${replies.length - maxShow} others`;
    }
});
```

### 2. **Thread CSS Styling**

```css
/* Thread-related UI styling */
.thread-indicator {
    display: flex;
    align-items: center;
    margin-top: 8px;
    padding: 8px 12px;
    background-color: rgba(29, 116, 245, 0.05);
    border-left: 3px solid #1d74f5;
    border-radius: 0 4px 4px 0;
    font-size: 13px;
    color: #6c757d;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.thread-indicator:hover {
    background-color: rgba(29, 116, 245, 0.1);
}

.thread-indicator__icon {
    margin-right: 6px;
    font-size: 16px;
    color: #1d74f5;
}

.thread-indicator__text {
    flex-grow: 1;
}

.thread-indicator__count {
    font-weight: 600;
    color: #1d74f5;
}

.thread-indicator__participants {
    margin-left: 8px;
    font-size: 12px;
    color: #9ca3af;
}

/* Thread message styling */
.message--thread {
    background-color: rgba(29, 116, 245, 0.02);
    border-left: 2px solid #1d74f5;
    margin-left: 20px;
    padding-left: 16px;
}

.message--thread-parent {
    position: relative;
}

.message--thread-parent::after {
    content: '';
    position: absolute;
    left: -2px;
    top: 0;
    bottom: 0;
    width: 2px;
    background-color: #e9ecef;
}

/* Thread reply composer */
.thread-composer {
    margin-left: 20px;
    padding-left: 16px;
    border-left: 2px solid #e9ecef;
}

/* Unread thread indicator */
.thread-indicator--unread {
    background-color: rgba(220, 53, 69, 0.05);
    border-left-color: #dc3545;
}

.thread-indicator--unread .thread-indicator__icon {
    color: #dc3545;
}

.thread-indicator--unread .thread-indicator__count {
    color: #dc3545;
    background-color: #dc3545;
    color: white;
    padding: 2px 6px;
    border-radius: 10px;
    font-size: 11px;
}
```

## ⚡ Performance Optimizations

### 1. **Thread Data Caching**

```typescript
// Thread data caching for performance
const ThreadCache = {
    threadCache: new Map<string, IMessage>(),
    participantCache: new Map<string, string[]>(),
    
    // Cache thread metadata
    async getCachedThread(threadId: string): Promise<IMessage | null> {
        if (this.threadCache.has(threadId)) {
            return this.threadCache.get(threadId)!;
        }

        const thread = await Messages.findOneById(threadId);
        if (thread) {
            this.threadCache.set(threadId, thread);
            // Auto-expire cache after 5 minutes
            setTimeout(() => this.threadCache.delete(threadId), 5 * 60 * 1000);
        }

        return thread;
    },

    // Cache thread participants
    async getCachedParticipants(threadId: string): Promise<string[]> {
        if (this.participantCache.has(threadId)) {
            return this.participantCache.get(threadId)!;
        }

        const thread = await this.getCachedThread(threadId);
        const participants = thread?.replies || [];
        
        this.participantCache.set(threadId, participants);
        setTimeout(() => this.participantCache.delete(threadId), 5 * 60 * 1000);

        return participants;
    },

    // Invalidate cache when thread is updated
    invalidateThread(threadId: string): void {
        this.threadCache.delete(threadId);
        this.participantCache.delete(threadId);
    }
};
```

### 2. **Efficient Thread Queries**

```typescript
// Optimized database queries for threads
const ThreadQueries = {
    // Get threads with minimal data for list view
    async getThreadsList(userId: string, roomId?: string) {
        const match: any = {
            $or: [
                { 'replies': userId },
                { 'u._id': userId, tcount: { $exists: true } }
            ]
        };

        if (roomId) {
            match.rid = roomId;
        }

        return Messages.aggregate([
            { $match: match },
            {
                $project: {
                    _id: 1,
                    rid: 1,
                    msg: 1,
                    ts: 1,
                    u: 1,
                    tcount: 1,
                    tlm: 1,
                    // Only return first few participants for preview
                    replies: { $slice: ["$replies", 5] }
                }
            },
            { $sort: { tlm: -1 } }
        ]).toArray();
    },

    // Get thread messages with proper indexing
    async getThreadMessages(threadId: string, limit: number, skip: number) {
        // Use compound index on tmid + ts for efficient sorting
        return Messages.find({
            $or: [
                { _id: threadId },
                { tmid: threadId }
            ]
        }, {
            sort: { ts: 1 },
            limit: limit,
            skip: skip,
            hint: { tmid: 1, ts: 1 }  // Use specific index
        }).toArray();
    }
};
```

## 🔒 Security and Permissions

### 1. **Thread Access Control**

```typescript
// Thread permission validation
const ThreadSecurity = {
    // Verify user can access thread
    async canAccessThread(userId: string, threadId: string): Promise<boolean> {
        const thread = await Messages.findOneById(threadId);
        if (!thread) return false;

        // Check room subscription
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(
            thread.rid, 
            userId
        );

        return !!subscription;
    },

    // Verify user can create threads
    async canCreateThread(userId: string, roomId: string): Promise<boolean> {
        // Check if threads are enabled globally
        if (!settings.get('Threads_enabled')) {
            return false;
        }

        // Check room-specific permissions
        return await hasPermission(userId, 'create-thread', roomId);
    },

    // Verify user can reply in thread
    async canReplyInThread(userId: string, threadId: string): Promise<boolean> {
        const canAccess = await this.canAccessThread(userId, threadId);
        if (!canAccess) return false;

        const thread = await Messages.findOneById(threadId);
        if (!thread) return false;

        // Check reply permissions in the room
        return await hasPermission(userId, 'post-readonly', thread.rid);
    }
};
```

### 2. **Thread Moderation**

```typescript
// Thread moderation features
const ThreadModeration = {
    // Lock/unlock thread
    async setThreadLocked(threadId: string, locked: boolean, moderatorId: string) {
        const thread = await Messages.findOneById(threadId);
        if (!thread) {
            throw new Meteor.Error('error-invalid-thread', 'Invalid thread');
        }

        // Verify moderator permissions
        if (!await hasPermission(moderatorId, 'edit-room', thread.rid)) {
            throw new Meteor.Error('error-not-authorized', 'Not authorized');
        }

        // Update thread lock status
        await Messages.updateOne(
            { _id: threadId },
            { 
                $set: { 
                    threadLocked: locked,
                    threadLockedBy: moderatorId,
                    threadLockedAt: new Date()
                }
            }
        );

        // Create system message about lock change
        await Messages.createSystemMessage(
            locked ? 'thread-locked' : 'thread-unlocked',
            thread.rid,
            `Thread ${locked ? 'locked' : 'unlocked'}`,
            await Users.findOneById(moderatorId)
        );
    },

    // Delete thread and all replies
    async deleteThread(threadId: string, moderatorId: string) {
        const thread = await Messages.findOneById(threadId);
        if (!thread) {
            throw new Meteor.Error('error-invalid-thread', 'Invalid thread');
        }

        // Verify delete permissions
        if (!await hasPermission(moderatorId, 'delete-message', thread.rid)) {
            throw new Meteor.Error('error-not-authorized', 'Not authorized');
        }

        // Delete all thread messages
        await Messages.deleteMany({
            $or: [
                { _id: threadId },
                { tmid: threadId }
            ]
        });

        // Remove thread references from subscriptions
        await Subscriptions.removeThreadUnreadCounters(thread.rid, threadId);
    }
};
```

## 📊 Analytics and Monitoring

### 1. **Thread Usage Analytics**

```typescript
// Thread analytics collection
const ThreadAnalytics = {
    // Track thread creation
    async trackThreadCreation(threadId: string, userId: string, roomId: string) {
        await Analytics.track('thread_created', {
            threadId: threadId,
            userId: userId,
            roomId: roomId,
            timestamp: new Date()
        });
    },

    // Track thread engagement
    async trackThreadReply(threadId: string, userId: string) {
        await Analytics.track('thread_reply', {
            threadId: threadId,
            userId: userId,
            timestamp: new Date()
        });
    },

    // Get thread statistics
    async getThreadStats(roomId?: string) {
        const match: any = { tcount: { $exists: true } };
        if (roomId) match.rid = roomId;

        const stats = await Messages.aggregate([
            { $match: match },
            {
                $group: {
                    _id: null,
                    totalThreads: { $sum: 1 },
                    totalReplies: { $sum: "$tcount" },
                    avgRepliesPerThread: { $avg: "$tcount" },
                    maxReplies: { $max: "$tcount" }
                }
            }
        ]).toArray();

        return stats[0] || {
            totalThreads: 0,
            totalReplies: 0,
            avgRepliesPerThread: 0,
            maxReplies: 0
        };
    }
};
```

## 🔧 Configuration and Settings

### 1. **Thread System Settings**

```typescript
// Thread-related system settings
export const createThreadSettings = () =>
    settingsRegistry.addGroup('Message', async function () {
        await this.section('Threads', async function () {
            await this.add('Threads_enabled', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Enable message threading feature'
            });

            await this.add('Threads_Maximum_Replies', 1000, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Threads_enabled', value: true },
                i18nDescription: 'Maximum number of replies allowed in a thread'
            });

            await this.add('Threads_Show_Parent_Preview', true, {
                type: 'boolean',
                public: true,
                enableQuery: { _id: 'Threads_enabled', value: true },
                i18nDescription: 'Show parent message preview in thread view'
            });

            await this.add('Threads_Auto_Follow', true, {
                type: 'boolean',
                public: true,
                enableQuery: { _id: 'Threads_enabled', value: true },
                i18nDescription: 'Automatically follow threads when user replies'
        });
    });
    });
```

### 2. **Thread Settings Integration**

```typescript
// Settings-based thread behavior
Meteor.startup(() => {
    // Watch for thread settings changes
    settings.watch<boolean>('Threads_enabled', (enabled) => {
        if (enabled) {
            // Enable thread message processing
            addMessageProcessor('threads', processThreads);
        } else {
            // Disable thread processing
            removeMessageProcessor('threads');
        }
    });

    settings.watch<number>('Threads_Maximum_Replies', (maxReplies) => {
        // Update thread reply limits
        ThreadValidator.setMaxReplies(maxReplies);
    });
});
```

## 🐛 Error Handling and Edge Cases

### 1. **Thread Validation**

```typescript
// Comprehensive thread validation
const ThreadValidator = {
    maxReplies: 1000,

    // Validate thread creation
    validateThreadCreation(parentMessage: IMessage, user: IUser): void {
        // Check if parent message exists
        if (!parentMessage) {
            throw new Meteor.Error('error-invalid-parent', 'Parent message not found');
        }

        // Prevent threading system messages
        if (parentMessage.t) {
            throw new Meteor.Error('error-cannot-thread-system', 'Cannot create thread from system message');
        }

        // Prevent nested threads (replying to a reply)
        if (parentMessage.tmid) {
            throw new Meteor.Error('error-nested-thread', 'Cannot create thread from thread reply');
        }

        // Check if thread already has too many replies
        if (parentMessage.tcount && parentMessage.tcount >= this.maxReplies) {
            throw new Meteor.Error('error-thread-full', 'Thread has reached maximum replies');
        }
    },

    // Validate thread reply
    validateThreadReply(message: IMessage, thread: IMessage): void {
        // Check thread exists
        if (!thread) {
            throw new Meteor.Error('error-invalid-thread', 'Thread not found');
        }

        // Check if thread is locked
        if (thread.threadLocked) {
            throw new Meteor.Error('error-thread-locked', 'Thread is locked');
        }

        // Validate reply content
        if (!message.msg || message.msg.trim().length === 0) {
            throw new Meteor.Error('error-empty-message', 'Message cannot be empty');
        }
    },

    setMaxReplies(max: number): void {
        this.maxReplies = max;
    }
};
```

## 📚 API Reference

### **Server Methods**

```typescript
// Thread-related Meteor methods
interface ThreadMethods {
    // Get messages in a thread
    getThreadMessages(params: {
        tmid: string;
        limit?: number;
        skip?: number;
    }): Promise<IMessage[]>;

    // Get list of user's threads
    getThreadsList(params: {
        rid?: string;
        limit?: number;
        skip?: number;
        type?: 'all' | 'unread' | 'following';
    }): Promise<{
        threads: IMessage[];
        total: number;
    }>;

    // Follow a thread
    followMessage(params: {
        mid: string;
    }): Promise<boolean>;

    // Unfollow a thread
    unfollowMessage(params: {
        mid: string;
    }): Promise<boolean>;
}
```

### **Database Schema**

```typescript
// Thread-related message fields
interface ThreadMessage extends IMessage {
    tmid?: string;           // Thread Message ID (parent message ID)
    tcount?: number;         // Thread reply count
    tlm?: Date;             // Thread last message timestamp
    replies?: string[];      // Array of user IDs who replied
    threadFollowers?: {      // Users following this thread
        [userId: string]: boolean;
    };
    threadLocked?: boolean;  // Whether thread is locked
    threadLockedBy?: string; // User who locked thread
    threadLockedAt?: Date;   // When thread was locked
}
```

## 🔗 Integration Points

### **With Notification System**
- Automatic thread follower notifications
- Mention handling within threads
- Unread thread count management

### **With Search System**
- Thread-aware message indexing
- Search within specific threads
- Thread discovery and navigation

### **With Apps Framework**
- Thread creation and reply hooks
- Custom thread behavior via apps
- Thread moderation app integration

This comprehensive threading system provides organized, scalable conversation management that enhances communication flow while maintaining performance and user experience in Rocket.Chat.