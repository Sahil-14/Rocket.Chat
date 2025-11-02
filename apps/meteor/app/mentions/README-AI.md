# Mentions System Documentation (@username)

## Overview

The **Mentions System** in Rocket.Chat provides sophisticated **@username notification functionality** that enables users to directly notify and reference other users, teams, or special groups within messages. This system includes intelligent parsing, notification delivery, permission handling, and user experience enhancements for effective communication.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Mentions System Architecture                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  Message Input  │───►│   Mentions      │───►│   Notification  │     │
│  │   (Client)      │    │   Parser        │    │    System       │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Autocomplete  │    │ • Regex Parsing │    │ • Push Alerts   │     │
│  │ • Syntax Check  │    │ • User Lookup   │    │ • Email Notify  │     │
│  │ • Visual Hints  │    │ • Permission    │    │ • Badge Updates │     │
│  │ • Type Detect   │    │   Validation    │    │ • Sound Alerts  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │    HTML Rendering &     │                         │
│                    │    Message Storage      │                         │
│                    │ • Styled Links          │                         │
│                    │ • Clickable References  │                         │
│                    │ • Search Indexing       │                         │
│                    │ • History Tracking      │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
mentions/
├── lib/                           # Shared parsing and utility logic
│   └── MentionsParser.ts         # Core mention parsing engine
└── server/                       # Server-side mention processing
    ├── Mentions.ts               # Main server-side mention handler
    ├── methods/                  # Meteor methods for client communication
    │   └── getUserMentionsByChannel.ts  # Retrieve user mentions history
    └── index.ts                  # Module initialization
```

## 🎯 Core Functionality

### 1. **Mention Types and Recognition**

The system supports multiple types of mentions with different behaviors and styling:

#### **User Mentions (@username)**
```typescript
// Individual user mentions
@john.doe        // Mentions user with username 'john.doe'
@marketing-team  // Mentions team named 'marketing-team'

// Special group mentions
@all            // Mentions all users in the room
@here           // Mentions only online users in the room
```

#### **Channel Mentions (#channel)**
```typescript
// Room/channel references
#general        // References the 'general' channel
#project-alpha  // References 'project-alpha' room
```

### 2. **MentionsParser - The Parsing Engine**

The `MentionsParser` class is the core component that handles mention detection, validation, and HTML rendering:

#### **Core Parser Implementation:**

```typescript
export class MentionsParser {
    // Core properties for mention processing
    me: () => string;                    // Current user identifier
    pattern: () => string;               // Mention pattern configuration
    useRealName: () => boolean;          // Display real names vs usernames
    getUserMentions: (str: string) => string[];  // Extract user mentions
    
    // Template functions for HTML generation
    userTemplate: (params: {
        prefix: string;
        className: string;
        mention: string;
        label: string;
        type: 'username' | 'team' | 'group';
        title?: string;
    }) => string;
    
    channelTemplate: (params: {
        prefix: string;
        className: string;
        mention: string;
        label: string;
    }) => string;

    // Regular expressions for different mention types
    get userMentionRegex(): RegExp {
        // Matches @username patterns with word boundaries
        const pattern = this.pattern();
        return new RegExp(`(^|\\s|>)@(${pattern})`, 'gm');
    }

    get channelMentionRegex(): RegExp {
        // Matches #channel patterns
        return new RegExp(`(^|\\s|>)#([\\w.-]+)`, 'gm');
    }
}
```

#### **User Mention Processing Logic:**

```typescript
// Core user mention replacement logic with comprehensive handling
replaceUsers = (msg: string, { mentions, temp }: IMessage, me: string) =>
    msg.replace(this.userMentionRegex, (match, prefix, mention) => {
        const classNames = ['mention-link'];

        // Special mention type detection and classification
        if (mention === 'all') {
            classNames.push('mention-link--all');     // Style for @all mentions
            classNames.push('mention-link--group');   // Group mention styling
        } else if (mention === 'here') {
            classNames.push('mention-link--here');    // Style for @here mentions
            classNames.push('mention-link--group');   // Group mention styling
        } else if (mention === me) {
            classNames.push('mention-link--me');      // Self-mention styling
            classNames.push('mention-link--user');    // User mention styling
        } else {
            classNames.push('mention-link--user');    // Regular user mention
        }

        const className = classNames.join(' ');

        // Handle special group mentions (@all, @here)
        if (mention === 'all' || mention === 'here') {
            return this.userTemplate({ 
                prefix, 
                className, 
                mention, 
                label: mention, 
                type: 'group' 
            });
        }

        // Filter and find the mentioned user or team from message metadata
        const filterUser = ({ username, type }) => 
            (!type || type === 'user') && username === mention;
        const filterTeam = ({ name, type }) => 
            type === 'team' && name === mention;

        const [mentionObj] = (mentions || []).filter(m => 
            m && (filterUser(m) || filterTeam(m))
        );

        // Determine display label (real name vs username based on settings)
        const label = temp
            ? mention && escapeHTML(mention)  // Temporary message - show raw mention
            : mentionObj && escapeHTML(
                (mentionObj.type === 'team' || this.useRealName() 
                    ? mentionObj.name      // Use real name or team name
                    : mentionObj.username  // Use username
                ) || ''
            );

        if (!label) {
            return match;  // Return original if no valid mention found
        }

        // Generate final HTML for the mention
        return this.userTemplate({
            prefix,
            className,
            mention,
            label,
            type: mentionObj?.type === 'team' ? 'team' : 'username',
            title: this.useRealName() ? mention : label,  // Tooltip text
        });
    });
```

#### **Channel Mention Processing:**

```typescript
// Channel mention replacement with room validation
replaceChannels = (msg: string, { temp, channels }: IMessage) =>
    msg.replace(/&#39;/g, "'").replace(this.channelMentionRegex, (match, prefix, mention) => {
        if (!temp) {
            // Validate channel exists in message metadata
            const channel = channels?.find(c => c.name === mention);
            if (!channel) {
                return match;  // Return original if channel not found
            }
        }

        // Generate styled channel link
        return this.channelTemplate({
            prefix,
            className: 'mention-link mention-link--room',
            mention,
            label: mention
        });
    });
```

### 3. **Server-Side Mention Processing**

The `MentionsServer` class extends the parser with server-specific functionality:

#### **Server-Side Implementation:**

```typescript
export class MentionsServer extends MentionsParser {
    messageMaxAll: () => number;           // Max users for @all mentions
    getUsers: (usernames: string[]) => Promise<IUser[]>;  // User lookup
    getChannels: (channels: string[]) => Promise<IRoom[]>; // Channel lookup
    getTotalChannelMembers: (rid: string) => Promise<number>; // Member count
    onMaxRoomMembersExceeded: (params: {   // Callback for @all limits
        sender: IUser;
        rid: string;
    }) => Promise<void>;

    constructor(args: MentionsServerArgs) {
        super();
        // Initialize server-specific configuration
        this.messageMaxAll = args.messageMaxAll;
        this.getUsers = args.getUsers;
        this.getChannels = args.getChannels;
        this.getTotalChannelMembers = args.getTotalChannelMembers;
        this.onMaxRoomMembersExceeded = args.onMaxRoomMembersExceeded || (() => {});
    }

    // Process user mentions and return metadata for notifications
    async getUsersByMentions(message: IMessage): Promise<IMessage['mentions']> {
        const { msg, rid, u: sender, e2eMentions } = message;

        // Extract mentions from message text or E2E mention data
        const mentions = isE2EEMessage(message) && e2eMentions?.e2eUserMentions?.length > 0
            ? e2eMentions.e2eUserMentions
            : this.getUserMentions(msg);

        const mentionsAll: { _id: string; username: string }[] = [];
        const userMentions = [];

        // Process each mention found
        for await (const m of mentions) {
            const mention = m.trim().substr(1);  // Remove @ prefix
            
            if (mention !== 'all' && mention !== 'here') {
                userMentions.push(mention);
                continue;
            }

            // Handle @all and @here mentions with room size limits
            if (this.messageMaxAll() > 0 && 
                (await this.getTotalChannelMembers(rid)) > this.messageMaxAll()) {
                await this.onMaxRoomMembersExceeded({ sender, rid });
                continue;
            }

            mentionsAll.push({
                _id: mention,
                username: mention,
            });
        }

        // Combine special mentions with user lookups
        return [
            ...mentionsAll, 
            ...(userMentions.length ? await this.getUsers(userMentions) : [])
        ];
    }

    // Process channel mentions and return room metadata
    async getChannelbyMentions(message: IMessage) {
        const { msg, e2eMentions } = message;

        // Extract channel mentions from message
        const channels = isE2EEMessage(message) && e2eMentions?.e2eChannelMentions?.length > 0
            ? e2eMentions.e2eChannelMentions
            : this.getChannelMentions(msg);

        return channels.length ? await this.getChannels(channels) : [];
    }
}
```

### 4. **Notification System Integration**

#### **Mention Processing Flow:**

```typescript
// Complete mention processing workflow
const processMentions = async (message: IMessage, room: IRoom) => {
    // Step 1: Parse and extract mentions from message
    const mentionsServer = new MentionsServer({
        messageMaxAll: () => settings.get('Message_MaxAll'),
        getUsers: (usernames) => Users.findByUsernames(usernames).toArray(),
        getChannels: (channels) => Rooms.findByNames(channels).toArray(),
        getTotalChannelMembers: (rid) => Subscriptions.countByRoomId(rid),
        onMaxRoomMembersExceeded: async ({ sender, rid }) => {
            // Log warning about @all usage in large rooms
            logger.warn(`User ${sender.username} tried to use @all in room ${rid} with too many members`);
        }
    });

    // Step 2: Get user and channel metadata
    const [userMentions, channelMentions] = await Promise.all([
        mentionsServer.getUsersByMentions(message),
        mentionsServer.getChannelbyMentions(message)
    ]);

    // Step 3: Update message with mention metadata
    await Messages.updateOne(
        { _id: message._id },
        {
            $set: {
                mentions: userMentions,
                channels: channelMentions
            }
        }
    );

    // Step 4: Process notifications for mentioned users
    if (userMentions?.length) {
        await sendMentionNotifications(message, userMentions, room);
    }

    return { userMentions, channelMentions };
};
```

#### **Notification Delivery:**

```typescript
// Send notifications to mentioned users
const sendMentionNotifications = async (
    message: IMessage, 
    mentions: IMessage['mentions'], 
    room: IRoom
) => {
    for (const mention of mentions || []) {
        // Skip special mentions (@all, @here) - handled separately
        if (mention.username === 'all' || mention.username === 'here') {
            continue;
        }

        // Get user subscription to the room
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(
            room._id, 
            mention._id
        );

        if (!subscription) {
            continue;  // User not subscribed to room
        }

        // Create notification based on user preferences
        await NotificationQueue.insertOne({
            uid: mention._id,
            rid: room._id,
            mid: message._id,
            ts: new Date(),
            type: 'mention',
            title: `${message.u.username} mentioned you in ${room.name}`,
            text: message.msg,
            payload: {
                mentionId: mention._id,
                messageId: message._id,
                roomId: room._id,
                sender: message.u
            }
        });

        // Update subscription with unread mention
        await Subscriptions.incUnreadForRoomIdAndUserIds(
            room._id, 
            [mention._id], 
            1, 
            { userMention: true }
        );
    }
};
```

## 🔄 Mention Workflow

### 1. **Message Input Flow**

```
User types @username in message composer
                ↓
        Client-side autocomplete suggests users
                ↓
        User selects or completes mention
                ↓
    ┌─────────────────────────────────────────────────────┐
    │  Message Processing Steps:                          │
    │  1. Extract mentions from message text              │
    │  2. Validate mentioned users/teams exist            │
    │  3. Check room permissions and limits               │
    │  4. Generate mention metadata                       │
    │  5. Create notification entries                     │
    │  6. Update UI with styled mentions                  │
    └─────────────────────────────────────────────────────┘
                ↓
        Message saved with mention data
                ↓
        Notifications delivered to mentioned users
```

### 2. **Mention Rendering Flow**

```
Message with mentions loaded from database
                ↓
        MentionsParser processes message text
                ↓
        Regex patterns match @username and #channel
                ↓
    ┌─────────────────────────────────────────────────────┐
    │  Rendering Steps:                                   │
    │  1. Apply mention-specific CSS classes              │
    │  2. Replace text with clickable HTML links          │
    │  3. Add tooltips and interaction handlers           │
    │  4. Style based on mention type and user status     │
    │  5. Handle special cases (self-mentions, @all)      │
    └─────────────────────────────────────────────────────┘
                ↓
        Styled message displayed in chat
```

## 🎨 User Experience Features

### 1. **Autocomplete System**

```typescript
// Client-side mention autocomplete implementation
const MentionAutocomplete = {
    // Trigger autocomplete when user types @
    trigger: /@([a-zA-Z0-9._-]*)$/,
    
    // Search for matching users in current room
    async getMatches(query: string, roomId: string): Promise<AutocompleteItem[]> {
        const users = await Meteor.call('getUsersAutocomplete', {
            selector: { 
                term: query,
                roomId: roomId 
            }
        });

        return users.map(user => ({
            _id: user._id,
            username: user.username,
            name: user.name,
            avatar: getUserAvatarURL(user.username),
            type: 'user'
        }));
    },

    // Insert completed mention into message
    insertMention(item: AutocompleteItem, currentText: string): string {
        return currentText.replace(
            this.trigger, 
            `@${item.username} `
        );
    }
};
```

### 2. **Visual Styling System**

```css
/* Mention styling system for different mention types */
.mention-link {
    background-color: rgba(29, 116, 245, 0.1);
    border-radius: 2px;
    color: #1d74f5;
    padding: 0 2px;
    text-decoration: none;
    font-weight: 500;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.mention-link:hover {
    background-color: rgba(29, 116, 245, 0.2);
}

/* Self-mention highlighting */
.mention-link--me {
    background-color: rgba(255, 193, 7, 0.15);
    color: #ffc107;
}

/* Group mention styling (@all, @here) */
.mention-link--group {
    background-color: rgba(220, 53, 69, 0.1);
    color: #dc3545;
    font-weight: 600;
}

.mention-link--all {
    background-color: rgba(220, 53, 69, 0.15);
}

.mention-link--here {
    background-color: rgba(255, 193, 7, 0.15);
}

/* Team mention styling */
.mention-link--team {
    background-color: rgba(111, 66, 193, 0.1);
    color: #6f42c1;
}

/* Channel mention styling */
.mention-link--room {
    background-color: rgba(40, 167, 69, 0.1);
    color: #28a745;
    font-weight: 500;
}
```

### 3. **Permission and Privacy Controls**

```typescript
// Mention permission validation system
const MentionPermissions = {
    // Check if user can mention others in room
    async canMentionUsers(userId: string, roomId: string): Promise<boolean> {
        // Check basic room access
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(roomId, userId);
        if (!subscription) return false;

        // Check room-specific mention permissions
        const room = await Rooms.findOneById(roomId);
        if (!room) return false;

        // Apply room type specific rules
        switch (room.t) {
            case 'c':  // Channel
                return await hasPermission(userId, 'mention-all', roomId);
            case 'p':  // Private group
                return await hasPermission(userId, 'mention-all', roomId);
            case 'd':  // Direct message
                return true;  // Always allowed in DMs
            default:
                return false;
        }
    },

    // Check @all usage limits
    async canUseAllMention(userId: string, roomId: string): Promise<boolean> {
        const maxAllUsers = settings.get('Message_MaxAll');
        if (maxAllUsers === 0) return true;  // No limit

        const memberCount = await Subscriptions.countByRoomId(roomId);
        if (memberCount > maxAllUsers) {
            // Check if user has override permission
            return await hasPermission(userId, 'mention-all-unlimited', roomId);
        }

        return true;
    }
};
```

## 📊 Performance Optimizations

### 1. **Caching Strategy**

```typescript
// Mention processing cache for performance
const MentionCache = {
    userCache: new Map<string, IUser>(),
    roomCache: new Map<string, IRoom>(),
    
    // Cache user lookups to avoid repeated database queries
    async getCachedUser(username: string): Promise<IUser | null> {
        if (this.userCache.has(username)) {
            return this.userCache.get(username)!;
        }

        const user = await Users.findOneByUsername(username);
        if (user) {
            this.userCache.set(username, user);
            // Auto-expire cache entries after 5 minutes
            setTimeout(() => this.userCache.delete(username), 5 * 60 * 1000);
        }
        
        return user;
    },

    // Cache room lookups
    async getCachedRoom(name: string): Promise<IRoom | null> {
        if (this.roomCache.has(name)) {
            return this.roomCache.get(name)!;
        }

        const room = await Rooms.findOneByName(name);
        if (room) {
            this.roomCache.set(name, room);
            setTimeout(() => this.roomCache.delete(name), 5 * 60 * 1000);
        }
        
        return room;
    }
};
```

### 2. **Batch Processing**

```typescript
// Batch mention processing for performance
const BatchMentionProcessor = {
    async processBatchMentions(messages: IMessage[]): Promise<void> {
        // Extract all unique mentions from batch
        const allUserMentions = new Set<string>();
        const allChannelMentions = new Set<string>();

        messages.forEach(message => {
            const userMentions = this.getUserMentions(message.msg);
            const channelMentions = this.getChannelMentions(message.msg);
            
            userMentions.forEach(mention => allUserMentions.add(mention));
            channelMentions.forEach(mention => allChannelMentions.add(mention));
        });

        // Batch lookup all users and channels
        const [users, channels] = await Promise.all([
            Users.findByUsernames([...allUserMentions]).toArray(),
            Rooms.findByNames([...allChannelMentions]).toArray()
        ]);

        // Create lookup maps for fast access
        const userMap = new Map(users.map(u => [u.username, u]));
        const channelMap = new Map(channels.map(r => [r.name, r]));

        // Process each message with cached data
        await Promise.all(messages.map(message => 
            this.processMessageMentions(message, userMap, channelMap)
        ));
    }
};
```

## 🔧 Configuration and Settings

### 1. **System Settings**

```typescript
// Mention-related system settings
const MentionSettings = {
    'Message_MaxAll': 100,                    // Max users for @all mentions
    'Message_AllowMentioning': true,          // Enable/disable mentions
    'UI_Use_Real_Name': false,               // Show real names vs usernames
    'Mentions_ShowEmail': false,             // Show email in autocomplete
    'Mentions_Autocomplete_Max': 10,         // Max autocomplete results
    'Mentions_Notification_Sound': true,     // Play sound for mentions
    'Mentions_Email_Notification': true,     // Send email for mentions
    'Mentions_Mobile_Push': true,            // Send push notifications
};
```

### 2. **User Preferences**

```typescript
// Per-user mention preferences
interface UserMentionPreferences {
    emailOnMention: boolean;           // Receive email notifications
    pushOnMention: boolean;            // Receive push notifications
    soundOnMention: boolean;           // Play notification sound
    highlightMentions: boolean;        // Highlight mentioned messages
    showMentionBadge: boolean;         // Show unread mention badge
    mentionNotificationFrequency: 'immediate' | 'hourly' | 'daily';
}
```

## 🐛 Error Handling and Edge Cases

### 1. **Validation and Sanitization**

```typescript
// Comprehensive mention validation
const MentionValidator = {
    // Validate mention format and content
    validateMention(mention: string): boolean {
        // Check length limits
        if (mention.length > 50) return false;
        
        // Check for valid characters
        if (!/^[a-zA-Z0-9._-]+$/.test(mention)) return false;
        
        // Prevent mention flooding
        if (mention.includes('..')) return false;
        
        return true;
    },

    // Sanitize mention content
    sanitizeMention(mention: string): string {
        return mention
            .replace(/[<>]/g, '')  // Remove potential HTML
            .replace(/\s+/g, '')   // Remove whitespace
            .toLowerCase()         // Normalize case
            .substring(0, 50);     // Enforce length limit
    },

    // Detect mention abuse patterns
    detectMentionAbuse(message: string): boolean {
        const mentions = this.getUserMentions(message);
        
        // Too many mentions in one message
        if (mentions.length > 10) return true;
        
        // Repeated mentions of same user
        const uniqueMentions = new Set(mentions);
        if (mentions.length > uniqueMentions.size * 2) return true;
        
        return false;
    }
};
```

## 📚 API Reference

### **Server Methods**

```typescript
// Get user mentions in a specific channel
Meteor.call('getUserMentionsByChannel', {
    roomId: string,
    options?: {
        limit?: number;
        skip?: number;
        startDate?: Date;
        endDate?: Date;
    }
}): Promise<IMessage[]>
```

### **Client Helpers**

```typescript
// Client-side mention utilities
Template.helpers({
    // Check if message mentions current user
    mentionsMe(message: IMessage): boolean {
        const currentUser = Meteor.user();
        return message.mentions?.some(m => m._id === currentUser?._id) || false;
    },

    // Get mention count for current user
    unreadMentions(): number {
        return Subscriptions.find({
            'u._id': Meteor.userId(),
            'userMentions': { $gt: 0 }
        }).count();
    }
});
```

## 🔗 Integration Points

### **With Notification System**
- Automatic notification creation for mentioned users
- Integration with user notification preferences
- Push notification and email delivery

### **With Search System**
- Mention-aware message indexing
- Search by mentioned users
- Mention history and analytics

### **With Apps Framework**
- App event hooks for mention processing
- Custom mention handling in apps
- External system integration via webhooks

This comprehensive mentions system provides robust, scalable, and user-friendly @username functionality that enhances communication effectiveness in Rocket.Chat while maintaining performance and security standards.