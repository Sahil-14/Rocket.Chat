# Pinned Messages System Documentation

## Overview

The **Pinned Messages System** in Rocket.Chat allows users with appropriate permissions to **pin important messages** to rooms, making them permanently visible and easily accessible to all room members. Unlike starred messages (which are personal), pinned messages are **public and shared** across the entire room, serving as announcements, important notices, or reference material.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Pinned Messages Architecture                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  User Action    │───►│   Pin Message   │───►│   Room-Wide     │     │
│  │  (Pin/Unpin)    │    │   Processing    │    │   Visibility    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Permission    │    │ • Validation    │    │ • Public Access │     │
│  │   Check         │    │ • Metadata      │    │ • System Message│     │
│  │ • UI Controls   │    │   Update        │    │ • Pin List      │     │
│  │ • Moderation    │    │ • Event Trigger │    │ • Quick Access  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Database & History    │                         │
│                    │ • Pin Metadata          │                         │
│                    │ • System Messages       │                         │
│                    │ • Read Receipts         │                         │
│                    │ • Audit Trail           │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
message-pin/
└── server/                        # Server-side pin processing
    ├── pinMessage.ts             # Core pin/unpin logic
    └── index.ts                  # Module initialization
```

## 🎯 Core Functionality

### 1. **Pin Message Processing**

The pinning system provides room-wide message visibility with comprehensive permission checking and audit trails:

#### **Core Pin Message Implementation:**

```typescript
// Main function to pin a message
export async function pinMessage(message: IMessage, userId: string, pinnedAt?: Date) {
    // Step 1: Retrieve and validate the original message
    let originalMessage = await Messages.findOneById(message._id);
    if (!originalMessage?.rid) {
        throw new Meteor.Error('error-invalid-message', 'Message you are pinning was not found', {
            method: 'pinMessage',
            action: 'Message_pinning',
        });
    }

    // Step 2: Check if message pinning is globally enabled
    if (!settings.get('Message_AllowPinning')) {
        throw new Meteor.Error('error-action-not-allowed', 'Message pinning not allowed', {
            method: 'pinMessage',
            action: 'Message_pinning',
        });
    }

    // Step 3: Verify user has pin permission in this room
    if (!(await hasPermissionAsync(userId, 'pin-message', originalMessage.rid))) {
        throw new Meteor.Error('not-authorized', 'Not Authorized', { method: 'pinMessage' });
    }

    // Step 4: Get room information and verify access
    const room = await Rooms.findOneById(originalMessage.rid);
    if (!room || !(await canAccessRoomAsync(room, { _id: userId }))) {
        throw new Meteor.Error('not-authorized', 'Not Authorized', { method: 'pinMessage' });
    }

    // Step 5: Check if message is already pinned
    if (originalMessage.pinned) {
        return originalMessage;  // Already pinned, return existing
    }

    // Step 6: Get user information for audit trail
    const me = await Users.findOneById(userId);
    if (!me) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'pinMessage' });
    }

    // Step 7: Update message with pin metadata
    originalMessage.pinned = true;
    originalMessage.pinnedAt = pinnedAt || new Date();
    originalMessage.pinnedBy = {
        _id: userId,
        username: me.username,
    };

    // Step 8: Process message through beforeSave hooks
    originalMessage = await Message.beforeSave({ 
        message: originalMessage, 
        room, 
        user: me 
    });

    // Step 9: Update message in database
    await Messages.setPinnedByIdAndUserId(
        originalMessage._id, 
        originalMessage.pinnedBy, 
        originalMessage.pinned
    );

    // Step 10: Update read receipts if enabled
    if (settings.get('Message_Read_Receipt_Store_Users')) {
        await ReadReceipts.setPinnedByMessageId(originalMessage._id, originalMessage.pinned);
    }

    // Step 11: Handle last message special case
    if (isTheLastMessage(room, originalMessage)) {
        await Rooms.setLastMessagePinned(
            room._id, 
            originalMessage.pinnedBy, 
            originalMessage.pinned
        );
        void notifyOnRoomChangedById(room._id);
    }

    // Step 12: Process message attachments for system message
    const attachments: MessageAttachment[] = [];
    if (Array.isArray(originalMessage.attachments)) {
        originalMessage.attachments.forEach((attachment) => {
            if (!isQuoteAttachment(attachment) || shouldAdd(attachments, attachment)) {
                attachments.push(attachment);
            }
        });
    }

    // Step 13: Trigger app framework events
    await Apps.self?.triggerEvent(
        AppEvents.IPostMessagePinned, 
        originalMessage, 
        await Meteor.userAsync(), 
        originalMessage.pinned
    );

    // Step 14: Create system message to announce the pin
    const pinMessageType = originalMessage.t === 'e2e' ? 'message_pinned_e2e' : 'message_pinned';

    return Message.saveSystemMessage(pinMessageType, originalMessage.rid, '', me, {
        attachments: [
            {
                text: originalMessage.msg,
                author_name: originalMessage.u.username,
                author_icon: getUserAvatarURL(originalMessage.u.username),
                ts: originalMessage.ts,
                attachments: attachments.map(recursiveRemove),
            },
        ],
    });
}
```

#### **Unpin Message Implementation:**

```typescript
// Function to unpin a message
export const unpinMessage = async (userId: string, message: IMessage) => {
    // Step 1: Validate pinning is enabled
    if (!settings.get('Message_AllowPinning')) {
        throw new Meteor.Error('error-action-not-allowed', 'Message pinning not allowed', {
            method: 'unpinMessage',
            action: 'Message_pinning',
        });
    }

    // Step 2: Find and validate the original message
    let originalMessage = await Messages.findOneById(message._id);
    if (!originalMessage?._id) {
        throw new Meteor.Error('error-invalid-message', 'Message you are unpinning was not found', {
            method: 'unpinMessage',
            action: 'Message_pinning',
        });
    }

    // Step 3: Verify user subscription to room
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(
        originalMessage.rid, 
        userId, 
        { projection: { _id: 1 } }
    );
    if (!subscription) {
        throw new Meteor.Error('error-invalid-message', 'Message you are unpinning was not found', {
            method: 'unpinMessage',
            action: 'Message_pinning',
        });
    }

    // Step 4: Check unpin permissions
    if (!(await hasPermissionAsync(userId, 'pin-message', originalMessage.rid))) {
        throw new Meteor.Error('not-authorized', 'Not Authorized', { method: 'unpinMessage' });
    }

    // Step 5: Get user and room information
    const me = await Users.findOneById(userId);
    if (!me) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'unpinMessage' });
    }

    // Step 6: Save history if enabled
    if (settings.get('Message_KeepHistory') && isRegisterUser(me)) {
        await Messages.cloneAndSaveAsHistoryById(originalMessage._id, me);
    }

    // Step 7: Update message to unpinned state
    originalMessage.pinned = false;
    originalMessage.pinnedBy = {
        _id: userId,
        username: me.username,
    };

    // Step 8: Verify room access
    const room = await Rooms.findOneById(originalMessage.rid, { 
        projection: { ...roomAccessAttributes, lastMessage: 1 } 
    });
    if (!room || !(await canAccessRoomAsync(room, { _id: userId }))) {
        throw new Meteor.Error('not-authorized', 'Not Authorized', { method: 'unpinMessage' });
    }

    // Step 9: Process through beforeSave hooks
    originalMessage = await Message.beforeSave({ 
        message: originalMessage, 
        room, 
        user: me 
    });

    // Step 10: Handle last message special case
    if (isTheLastMessage(room, message)) {
        await Rooms.setLastMessagePinned(
            room._id, 
            originalMessage.pinnedBy, 
            originalMessage.pinned
        );
        void notifyOnRoomChangedById(room._id);
    }

    // Step 11: Trigger app framework events
    await Apps.self?.triggerEvent(
        AppEvents.IPostMessagePinned, 
        originalMessage, 
        await Meteor.userAsync(), 
        originalMessage.pinned
    );

    // Step 12: Update database
    await Messages.setPinnedByIdAndUserId(
        originalMessage._id, 
        originalMessage.pinnedBy, 
        originalMessage.pinned
    );

    // Step 13: Update read receipts
    if (settings.get('Message_Read_Receipt_Store_Users')) {
        await ReadReceipts.setPinnedByMessageId(originalMessage._id, originalMessage.pinned);
    }

    // Step 14: Notify UI components
    void notifyOnMessageChange({ id: message._id });

    return true;
};
```

### 2. **Permission System Integration**

#### **Pin Permission Validation:**

```typescript
// Comprehensive permission checking for pin operations
const PinPermissions = {
    // Check if user can pin messages in room
    async canPinMessage(userId: string, roomId: string): Promise<boolean> {
        // Check global setting first
        if (!settings.get('Message_AllowPinning')) {
            return false;
        }

        // Check room-specific pin permission
        return await hasPermissionAsync(userId, 'pin-message', roomId);
    },

    // Check if user can unpin messages
    async canUnpinMessage(userId: string, message: IMessage): Promise<boolean> {
        // Check global setting
        if (!settings.get('Message_AllowPinning')) {
            return false;
        }

        // Check pin permission (same as pin)
        if (!(await hasPermissionAsync(userId, 'pin-message', message.rid))) {
            return false;
        }

        // Additional check: can user unpin others' pins?
        if (message.pinnedBy && message.pinnedBy._id !== userId) {
            return await hasPermissionAsync(userId, 'unpin-others-message', message.rid);
        }

        return true;
    },

    // Room type specific pin rules
    async validateRoomTypePinning(room: IRoom, userId: string): Promise<void> {
        switch (room.t) {
            case 'c':  // Public channel
                if (!(await hasPermissionAsync(userId, 'pin-message', room._id))) {
                    throw new Meteor.Error('error-not-authorized', 'Cannot pin in this channel');
                }
                break;
                
            case 'p':  // Private group
                if (!(await hasPermissionAsync(userId, 'pin-message', room._id))) {
                    throw new Meteor.Error('error-not-authorized', 'Cannot pin in this group');
                }
                break;
                
            case 'd':  // Direct message
                // Usually no pinning in DMs, but configurable
                if (!(await hasPermissionAsync(userId, 'pin-message-dm'))) {
                    throw new Meteor.Error('error-not-authorized', 'Cannot pin in direct messages');
                }
                break;
                
            case 'l':  // Livechat
                if (!(await hasPermissionAsync(userId, 'pin-livechat-message', room._id))) {
                    throw new Meteor.Error('error-not-authorized', 'Cannot pin livechat messages');
                }
                break;
        }
    }
};
```

### 3. **System Message Generation**

#### **Pin Announcement System:**

```typescript
// System message creation for pin/unpin actions
const PinSystemMessages = {
    // Create pin announcement message
    async createPinSystemMessage(
        originalMessage: IMessage, 
        room: IRoom, 
        pinnedBy: IUser
    ): Promise<IMessage> {
        // Determine message type based on encryption
        const messageType = originalMessage.t === 'e2e' ? 'message_pinned_e2e' : 'message_pinned';

        // Process attachments for display
        const attachments = this.processAttachmentsForPin(originalMessage);

        // Create system message with original message preview
        return Message.saveSystemMessage(messageType, room._id, '', pinnedBy, {
            attachments: [
                {
                    text: originalMessage.msg,
                    author_name: originalMessage.u.username,
                    author_icon: getUserAvatarURL(originalMessage.u.username),
                    ts: originalMessage.ts,
                    message_link: `/channel/${room.name}?msg=${originalMessage._id}`,
                    attachments: attachments,
                    color: '#FFC107',  // Pin color
                    fields: [
                        {
                            title: 'Pinned by',
                            value: pinnedBy.username,
                            short: true
                        },
                        {
                            title: 'Pinned at',
                            value: new Date().toISOString(),
                            short: true
                        }
                    ]
                }
            ]
        });
    },

    // Process attachments for pin preview
    processAttachmentsForPin(message: IMessage): MessageAttachment[] {
        const attachments: MessageAttachment[] = [];
        
        if (Array.isArray(message.attachments)) {
            message.attachments.forEach((attachment) => {
                // Include non-quote attachments or unique quotes
                if (!isQuoteAttachment(attachment) || this.shouldIncludeAttachment(attachments, attachment)) {
                    attachments.push(this.sanitizeAttachment(attachment));
                }
            });
        }

        return attachments;
    },

    // Check if attachment should be included
    shouldIncludeAttachment(existingAttachments: MessageAttachment[], newAttachment: MessageAttachment): boolean {
        if (!isQuoteAttachment(newAttachment)) {
            return true;
        }

        // Avoid duplicate quote attachments
        return !existingAttachments.some(existing => 
            isQuoteAttachment(existing) && 
            existing.message_link === newAttachment.message_link
        );
    },

    // Sanitize attachment for pin preview
    sanitizeAttachment(attachment: MessageAttachment): MessageAttachment {
        // Remove sensitive fields or large data
        const sanitized = { ...attachment };
        
        // Limit text length
        if (sanitized.text && sanitized.text.length > 300) {
            sanitized.text = sanitized.text.substring(0, 300) + '...';
        }

        // Remove potentially large fields
        delete sanitized.fields;
        delete sanitized.actions;

        return sanitized;
    }
};
```

## 🔄 Pin Message Workflow

### 1. **Pin Action Flow**

```
User Clicks Pin Button on Message
                ↓
        Check Message_AllowPinning Setting
                ↓
        Verify Pin Permission in Room
                ↓
        Validate Message Exists
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Pin Processing Steps:                          │
    │  1. Check if already pinned                     │
    │  2. Update message metadata                     │
    │  3. Save pin information                        │
    │  4. Update read receipts                        │
    │  5. Handle last message case                    │
    │  6. Create system announcement                  │
    │  7. Trigger app events                          │
    │  8. Notify UI components                        │
    └─────────────────────────────────────────────────┘
                ↓
        Pin visible to all room members
```

### 2. **Pin Display Flow**

```
Room Loads with Pinned Messages
                ↓
        Query Pinned Messages in Room
                ↓
        Sort by Pin Date
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Display Processing:                            │
    │  1. Load pinned message metadata                │
    │  2. Check user permissions to view              │
    │  3. Format message for pin list                 │
    │  4. Add pin controls for authorized users       │
    │  5. Show pin indicators in message stream       │
    └─────────────────────────────────────────────────┘
                ↓
        Pinned messages visible in UI
```

## 🎨 User Interface Integration

### 1. **Pin Button Component**

```typescript
// React component for pin button
const PinButton: React.FC<{
    messageId: string;
    roomId: string;
    isPinned: boolean;
    canPin: boolean;
    canUnpin: boolean;
}> = ({ messageId, roomId, isPinned, canPin, canUnpin }) => {
    const [isLoading, setIsLoading] = useState(false);
    const [pinned, setPinned] = useState(isPinned);

    const canPerformAction = pinned ? canUnpin : canPin;

    const handleClick = async () => {
        if (!canPerformAction || isLoading) return;
        
        setIsLoading(true);
        
        try {
            if (pinned) {
                await Meteor.call('unpinMessage', { _id: messageId });
                setPinned(false);
                showToast('Message unpinned', 'success');
            } else {
                await Meteor.call('pinMessage', { _id: messageId });
                setPinned(true);
                showToast('Message pinned', 'success');
            }
            
            // Track analytics
            Analytics.track(pinned ? 'message_unpinned' : 'message_pinned', {
                messageId,
                roomId
            });
            
        } catch (error) {
            console.error('Pin action error:', error);
            showToast(`Failed to ${pinned ? 'unpin' : 'pin'} message: ${error.reason}`, 'error');
        } finally {
            setIsLoading(false);
        }
    };

    if (!canPerformAction) {
        return null; // Hide button if user can't perform action
    }

    return (
        <button
            className={`pin-button ${pinned ? 'pinned' : ''} ${isLoading ? 'loading' : ''}`}
            onClick={handleClick}
            disabled={isLoading}
            aria-pressed={pinned}
            aria-label={pinned ? 'Unpin message' : 'Pin message'}
            title={pinned ? 'Unpin this message' : 'Pin this message to the room'}
        >
            <Icon name={pinned ? 'pin-filled' : 'pin'} size="small" />
            {isLoading && <Spinner size="tiny" />}
        </button>
    );
};
```

### 2. **Pinned Messages List**

```typescript
// Component for displaying pinned messages list
const PinnedMessagesList: React.FC<{ roomId: string }> = ({ roomId }) => {
    const [pinnedMessages, setPinnedMessages] = useState<IMessage[]>([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        loadPinnedMessages();
    }, [roomId]);

    const loadPinnedMessages = async () => {
        try {
            const messages = await Meteor.call('getPinnedMessages', roomId);
            setPinnedMessages(messages);
        } catch (error) {
            console.error('Error loading pinned messages:', error);
        } finally {
            setLoading(false);
        }
    };

    const handleUnpin = async (messageId: string) => {
        try {
            await Meteor.call('unpinMessage', { _id: messageId });
            setPinnedMessages(prev => prev.filter(msg => msg._id !== messageId));
        } catch (error) {
            console.error('Error unpinning message:', error);
        }
    };

    if (loading) {
        return <PinnedMessagesListSkeleton />;
    }

    if (pinnedMessages.length === 0) {
        return (
            <div className="pinned-messages-empty">
                <Icon name="pin" size="large" />
                <p>No pinned messages in this room</p>
            </div>
        );
    }

    return (
        <div className="pinned-messages-list">
            <div className="pinned-messages-header">
                <h3>Pinned Messages ({pinnedMessages.length})</h3>
            </div>
            
            <div className="pinned-messages-content">
                {pinnedMessages.map(message => (
                    <PinnedMessageItem
                        key={message._id}
                        message={message}
                        roomId={roomId}
                        onUnpin={handleUnpin}
                    />
                ))}
            </div>
        </div>
    );
};
```

### 3. **Pin Styling System**

```css
/* Pin button styling */
.pin-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 28px;
    height: 28px;
    border: none;
    background: transparent;
    border-radius: 4px;
    cursor: pointer;
    color: #6b7280;
    transition: all 0.2s ease;
}

.pin-button:hover {
    background-color: rgba(99, 102, 241, 0.1);
    color: #6366f1;
}

.pin-button.pinned {
    color: #6366f1;
    background-color: rgba(99, 102, 241, 0.15);
}

.pin-button.pinned:hover {
    background-color: rgba(99, 102, 241, 0.25);
}

.pin-button:active {
    transform: scale(0.95);
}

/* Pinned message indicator */
.message.pinned {
    position: relative;
    background-color: rgba(99, 102, 241, 0.02);
    border-left: 3px solid #6366f1;
}

.message.pinned::after {
    content: '📌';
    position: absolute;
    top: 8px;
    right: 8px;
    font-size: 12px;
    opacity: 0.6;
}

/* Pinned messages list */
.pinned-messages-list {
    background: #ffffff;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    overflow: hidden;
}

.pinned-messages-header {
    padding: 16px;
    background-color: #f8fafc;
    border-bottom: 1px solid #e2e8f0;
}

.pinned-message-item {
    padding: 12px 16px;
    border-bottom: 1px solid #e2e8f0;
    transition: background-color 0.2s ease;
}

.pinned-message-item:hover {
    background-color: #f8fafc;
}

.pinned-message-item:last-child {
    border-bottom: none;
}

/* Pin system message styling */
.system-message.pin-message {
    background-color: rgba(99, 102, 241, 0.05);
    border-left: 3px solid #6366f1;
    padding: 12px;
    margin: 8px 0;
    border-radius: 0 6px 6px 0;
}

.system-message.pin-message .attachment {
    background-color: rgba(255, 255, 255, 0.8);
    border-radius: 4px;
    padding: 8px;
    margin-top: 8px;
}
```

## ⚡ Performance Optimizations

### 1. **Efficient Pin Queries**

```typescript
// Optimized database queries for pinned messages
const PinnedMessageQueries = {
    // Get all pinned messages in a room
    async getRoomPinnedMessages(roomId: string): Promise<IMessage[]> {
        return Messages.find({
            rid: roomId,
            pinned: true
        }, {
            sort: { pinnedAt: -1 },  // Most recently pinned first
            projection: {
                _id: 1,
                msg: 1,
                ts: 1,
                u: 1,
                pinned: 1,
                pinnedAt: 1,
                pinnedBy: 1,
                attachments: 1
            }
        }).toArray();
    },

    // Get pinned message count for room
    async getPinnedMessageCount(roomId: string): Promise<number> {
        return Messages.countDocuments({
            rid: roomId,
            pinned: true
        });
    },

    // Check if specific message is pinned
    async isMessagePinned(messageId: string): Promise<boolean> {
        const message = await Messages.findOne({
            _id: messageId
        }, {
            projection: { pinned: 1 }
        });
        
        return !!(message?.pinned);
    },

    // Get recent pin activity across rooms
    async getRecentPinActivity(userId: string, limit: number = 10) {
        // Get rooms user has access to
        const subscriptions = await Subscriptions.find({
            'u._id': userId
        }, {
            projection: { rid: 1 }
        }).toArray();

        const roomIds = subscriptions.map(sub => sub.rid);

        return Messages.find({
            rid: { $in: roomIds },
            pinned: true,
            pinnedAt: { $exists: true }
        }, {
            sort: { pinnedAt: -1 },
            limit: limit,
            projection: {
                _id: 1,
                rid: 1,
                msg: 1,
                u: 1,
                pinnedAt: 1,
                pinnedBy: 1
            }
        }).toArray();
    }
};
```

### 2. **Database Indexing Strategy**

```typescript
// Optimal indexes for pinned messages
const PinIndexes = {
    // Room + pinned status index
    'rid_pinned_pinnedAt': {
        rid: 1,
        pinned: 1,
        pinnedAt: -1
    },
    
    // Pinned status index
    'pinned_pinnedAt': {
        pinned: 1,
        pinnedAt: -1
    },
    
    // Message ID lookup
    '_id_pinned': {
        _id: 1,
        pinned: 1
    }
};

// Index creation function
const createPinIndexes = async () => {
    await Messages.createIndex({
        rid: 1,
        pinned: 1,
        pinnedAt: -1
    }, {
        sparse: true,  // Only index pinned messages
        background: true
    });
};
```

## 📊 Analytics and Monitoring

### 1. **Pin Usage Analytics**

```typescript
// Pin analytics collection
const PinAnalytics = {
    // Track pin action
    async trackPinAction(
        userId: string, 
        messageId: string, 
        roomId: string, 
        action: 'pin' | 'unpin'
    ) {
        await Analytics.track(`message_${action}`, {
            userId: userId,
            messageId: messageId,
            roomId: roomId,
            timestamp: new Date()
        });
    },

    // Get pin statistics for room
    async getRoomPinStats(roomId: string) {
        const stats = await Messages.aggregate([
            {
                $match: {
                    rid: roomId,
                    pinned: true
                }
            },
            {
                $group: {
                    _id: null,
                    totalPinnedMessages: { $sum: 1 },
                    uniquePinners: { $addToSet: '$pinnedBy._id' },
                    avgPinsPerUser: { $avg: 1 },
                    oldestPin: { $min: '$pinnedAt' },
                    newestPin: { $max: '$pinnedAt' }
                }
            }
        ]).toArray();

        return stats[0] || {
            totalPinnedMessages: 0,
            uniquePinners: [],
            avgPinsPerUser: 0,
            oldestPin: null,
            newestPin: null
        };
    },

    // Get top pinners
    async getTopPinners(roomId?: string, limit: number = 10) {
        const match: any = { pinned: true };
        if (roomId) match.rid = roomId;

        return Messages.aggregate([
            { $match: match },
            {
                $group: {
                    _id: '$pinnedBy._id',
                    username: { $first: '$pinnedBy.username' },
                    pinCount: { $sum: 1 },
                    lastPinAt: { $max: '$pinnedAt' }
                }
            },
            { $sort: { pinCount: -1 } },
            { $limit: limit }
        ]).toArray();
    }
};
```

## 🔧 Configuration and Settings

### 1. **Pin System Settings**

```typescript
// Pin-related system settings
export const createPinSettings = () =>
    settingsRegistry.addGroup('Message', async function () {
        await this.section('Pinning', async function () {
            await this.add('Message_AllowPinning', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Allow users to pin messages'
            });

            await this.add('Message_MaxPinnedPerRoom', 50, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Message_AllowPinning', value: true },
                i18nDescription: 'Maximum pinned messages per room'
            });

            await this.add('Message_PinSystemMessage', true, {
                type: 'boolean',
                public: false,
                enableQuery: { _id: 'Message_AllowPinning', value: true },
                i18nDescription: 'Create system message when message is pinned'
            });

            await this.add('Message_AllowPinningSystemMessages', false, {
                type: 'boolean',
                public: false,
                enableQuery: { _id: 'Message_AllowPinning', value: true },
                i18nDescription: 'Allow pinning of system messages'
            });
        });
    });
```

### 2. **Permission Configuration**

```typescript
// Pin-related permissions
const PinPermissions = {
    'pin-message': {
        roles: ['admin', 'moderator', 'owner'],
        description: 'Permission to pin messages in rooms'
    },
    'unpin-others-message': {
        roles: ['admin', 'moderator', 'owner'],
        description: 'Permission to unpin messages pinned by others'
    },
    'pin-message-dm': {
        roles: ['admin'],
        description: 'Permission to pin messages in direct messages'
    },
    'pin-livechat-message': {
        roles: ['admin', 'livechat-manager', 'livechat-agent'],
        description: 'Permission to pin messages in livechat rooms'
    },
    'view-pinned-messages': {
        roles: ['user'],
        description: 'Permission to view pinned messages (usually given to all users)'
    }
};
```

## 📚 API Reference

### **Server Methods**

```typescript
// Pin-related Meteor methods
interface PinMethods {
    // Pin a message
    pinMessage(message: IMessage, pinnedAt?: Date): Promise<IMessage | null>;

    // Unpin a message
    unpinMessage(message: IMessage): Promise<boolean>;

    // Get pinned messages in room
    getPinnedMessages(roomId: string): Promise<IMessage[]>;

    // Get pinned message count
    getPinnedMessageCount(roomId: string): Promise<number>;
}
```

### **Template Helpers**

```typescript
// Client-side pin helpers
Template.registerHelper({
    // Check if message is pinned
    isMessagePinned(message: IMessage): boolean {
        return !!(message.pinned);
    },

    // Check if user can pin messages
    canPinMessage(roomId: string): boolean {
        const userId = Meteor.userId();
        return userId && hasPermission(userId, 'pin-message', roomId);
    },

    // Get pinned message count for room
    roomPinnedCount(roomId: string): number {
        return Messages.find({
            rid: roomId,
            pinned: true
        }).count();
    },

    // Format pin date
    formatPinDate(pinnedAt: Date): string {
        return moment(pinnedAt).format('MMM DD, YYYY [at] HH:mm');
    }
});
```

## 🔗 Integration Points

### **With Permission System**
- Room-level pin permissions
- Role-based pin/unpin access
- Granular control over pin actions

### **With Notification System**
- System messages for pin announcements
- Room activity notifications
- Pin-related audit logs

### **With Apps Framework**
- Pin/unpin event hooks for apps
- Custom pin behavior via apps
- Pin data access for external integrations

### **With Search System**
- Search within pinned messages
- Quick access to pinned content
- Pin status in search results

This comprehensive pinned messages system provides room-wide message visibility and organization while maintaining proper access control and integration with Rocket.Chat's ecosystem.