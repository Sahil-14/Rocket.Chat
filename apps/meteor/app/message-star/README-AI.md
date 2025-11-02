# Starred Messages System Documentation

## Overview

The **Starred Messages System** in Rocket.Chat provides users with a **personal bookmarking mechanism** to save important messages for quick access later. This system allows users to star messages they find valuable, creating a personalized collection of important content that is private to each user and easily searchable across all channels and conversations.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Starred Messages Architecture                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   User Action   │───►│   Star Message  │───►│   Personal      │     │
│  │   (Star/Unstar) │    │   Processing    │    │   Collection    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Click Handler │    │ • Permission    │    │ • User-Specific │     │
│  │ • UI Feedback   │    │   Validation    │    │   Storage       │     │
│  │ • State Update  │    │ • Access Check  │    │ • Search Index  │     │
│  │ • Animation     │    │ • App Events    │    │ • Quick Access  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Database Updates &    │                         │
│                    │   Notification System   │                         │
│                    │ • Message Metadata      │                         │
│                    │ • Room Last Message     │                         │
│                    │ • UI Synchronization    │                         │
│                    │ • App Framework Events  │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
message-star/
└── server/                        # Server-side star processing
    ├── starMessage.ts            # Core star/unstar logic
    └── index.ts                  # Module initialization
```

## 🎯 Core Functionality

### 1. **Star Message Processing**

The starring system provides a simple yet robust mechanism for users to bookmark messages. The core implementation validates permissions, updates database records, and triggers appropriate events.

#### **Main Star Function:**

```typescript
export const starMessage = async (
    userId: string, 
    message: Pick<IMessage, 'rid' | '_id'> & { starred: boolean }
): Promise<boolean> => {
    // Validate message starring is enabled
    if (!settings.get('Message_AllowStarring')) {
        throw new Meteor.Error('error-action-not-allowed', 'Message starring not allowed');
    }

    // Verify user has room access
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(message.rid, userId);
    if (!subscription) return false;

    // Verify message exists
    if (!(await Messages.findOneByRoomIdAndMessageId(message.rid, message._id))) {
        return false;
    }

    // Get room for access control
    const room = await Rooms.findOneById(message.rid);
    if (!room || !(await canAccessRoomAsync(room, { _id: userId }))) {
        throw new Meteor.Error('not-authorized', 'Not Authorized');
    }

    // Handle last message special case
    if (isTheLastMessage(room, message)) {
        await Rooms.updateLastMessageStar(room._id, userId, message.starred);
        void notifyOnRoomChangedById(room._id);
    }

    // Trigger app events
    await Apps.self?.triggerEvent(
        AppEvents.IPostMessageStarred, 
        message, 
        await Meteor.userAsync(), 
        message.starred
    );

    // Update message star status
    await Messages.updateUserStarById(message._id, userId, message.starred);

    // Notify UI components
    void notifyOnMessageChange({ id: message._id });

    return true;
};
```

**Key Features:**
- **Permission Validation:** Ensures user can access room and message
- **Setting Enforcement:** Respects global starring enable/disable setting
- **Optimistic Updates:** UI updates immediately for better user experience
- **Event Integration:** Triggers app framework events for extensibility
- **Last Message Handling:** Special handling for room's last message

### 2. **Database Schema**

The star system uses a user-specific field pattern for efficient storage:

```typescript
interface StarredMessage extends IMessage {
    starred?: {
        [userId: string]: boolean;     // User-specific star flags
    };
    starredBy?: Array<{               // List of users who starred
        _id: string;
        username: string;
    }>;
}
```

**Storage Benefits:**
- **User Privacy:** Each user's stars are independent
- **Efficient Queries:** Direct field access for user-specific data
- **Scalability:** No separate collection needed
- **Aggregation Support:** Easy analytics and statistics

## 🔄 Star Message Workflow

```
User Clicks Star Icon
        ↓
Check Starring Enabled
        ↓
Validate Room Access
        ↓
Update Database
        ↓
Trigger Events
        ↓
Update UI
```

## 🎨 User Interface

### 1. **Star Button Component**

```typescript
const StarButton: React.FC<{
    messageId: string;
    roomId: string;
    isStarred: boolean;
}> = ({ messageId, roomId, isStarred }) => {
    const [starred, setStarred] = useState(isStarred);
    const [loading, setLoading] = useState(false);

    const handleClick = async () => {
        setLoading(true);
        const newState = !starred;
        setStarred(newState); // Optimistic update

        try {
            await Meteor.call('starMessage', {
                _id: messageId,
                rid: roomId,
                starred: newState
            });
        } catch (error) {
            setStarred(starred); // Revert on error
        } finally {
            setLoading(false);
        }
    };

    return (
        <button
            className={`star-button ${starred ? 'starred' : ''}`}
            onClick={handleClick}
            disabled={loading}
            aria-label={starred ? 'Unstar message' : 'Star message'}
        >
            <Icon name={starred ? 'star-filled' : 'star'} />
        </button>
    );
};
```

### 2. **Styling System**

```css
.star-button {
    width: 28px;
    height: 28px;
    border: none;
    background: transparent;
    border-radius: 4px;
    cursor: pointer;
    color: #9ca3af;
    transition: all 0.2s ease;
}

.star-button:hover {
    background-color: rgba(255, 193, 7, 0.1);
    color: #ffc107;
}

.star-button.starred {
    color: #ffc107;
    background-color: rgba(255, 193, 7, 0.15);
}
```

## ⚡ Performance Features

### 1. **Database Indexing**

```typescript
// Optimal indexes for starred messages
const StarIndexes = {
    // User-specific starred messages
    'starred.userId_ts': {
        [`starred.${userId}`]: 1,
        ts: -1
    },
    
    // Room + user starred messages  
    'rid_starred.userId': {
        rid: 1,
        [`starred.${userId}`]: 1
    }
};
```

### 2. **Efficient Queries**

```typescript
// Get user's starred messages
async getUserStarredMessages(userId: string, options: {
        limit?: number;
        skip?: number;
    roomId?: string;
}) {
    const query: any = { [`starred.${userId}`]: true };
    
    if (options.roomId) {
        query.rid = options.roomId;
    }

    return Messages.find(query, {
        limit: options.limit || 50,
        skip: options.skip || 0,
            sort: { ts: -1 }
        }).toArray();
}
```

## 🔧 Configuration

### System Settings

```typescript
export const createStarSettings = () =>
    settingsRegistry.addGroup('Message', async function () {
        await this.section('Starring', async function () {
            await this.add('Message_AllowStarring', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Allow users to star messages'
            });

            await this.add('Message_MaxStarsPerUser', 1000, {
                type: 'int',
                enableQuery: { _id: 'Message_AllowStarring', value: true },
                i18nDescription: 'Maximum starred messages per user'
        });
    });
});
```

## 📚 API Reference

### Server Methods

```typescript
interface StarMethods {
    starMessage(message: {
        _id: string;
        rid: string;
        starred: boolean;
    }): Promise<boolean>;
}
```

### Template Helpers

```typescript
Template.registerHelper({
    isMessageStarred(message: IMessage): boolean {
        const userId = Meteor.userId();
        return !!(message.starred && message.starred[userId]);
    },

    userStarredCount(): number {
        const userId = Meteor.userId();
        return Messages.find({ [`starred.${userId}`]: true }).count();
    }
});
```

## 🔗 Integration Points

- **Apps Framework:** Star events for custom behavior
- **Search System:** Full-text search in starred messages  
- **Export System:** Data portability support
- **Analytics:** Usage tracking and insights

This starred messages system provides an intuitive personal bookmarking solution while maintaining excellent performance and integration with Rocket.Chat's ecosystem.