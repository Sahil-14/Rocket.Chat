# Reactions Module Documentation

## Overview
The **Reactions** module provides Rocket.Chat's comprehensive message reaction system, enabling users to express emotions and responses through emoji reactions (:+1:, :heart:, :laughing:, etc.). This module handles reaction addition/removal, permission validation, real-time synchronization, and integration with the emoji system for a rich interactive messaging experience.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Reaction Engine**
- **`setReaction.ts`** - Main reaction management logic (184 lines)
- **`index.ts`** - Module initialization and exports

### **Client-Side Components (`/client/`)**

#### **Reaction Methods (`/methods/`)**
- Client-side reaction handling and validation
- **`index.ts`** - Client module initialization

---

## ⚡ **Core Reaction System**

### **1. Reaction Management Engine (`setReaction.ts`)**

#### **Reaction Data Structure**
```typescript
// Message reaction structure
interface MessageReactions {
    [emojiName: string]: {
        usernames: string[];  // Users who reacted with this emoji
    };
}

// Extended message interface with reactions
interface IMessageWithReactions extends IMessage {
    reactions?: MessageReactions;
}
```

#### **Remove User Reaction Function**
```typescript
export const removeUserReaction = (message: IMessage, reaction: string, username: string) => {
    if (!message.reactions) {
        return message;
    }

    const idx = message.reactions[reaction].usernames.indexOf(username);

    // User not found in reaction array
    if (idx === -1) {
        return message;
    }

    // Remove user from reaction
    message.reactions[reaction].usernames.splice(idx, 1);
    
    // Clean up empty reactions
    if (!message.reactions[reaction].usernames.length) {
        delete message.reactions[reaction];
    }
    
    return message;
};
```

#### **Main Reaction Setting Function**
```typescript
export async function setReaction(
    room: Pick<IRoom, '_id' | 'muted' | 'unmuted' | 'reactWhenReadOnly' | 'ro' | 'lastMessage' | 'federated'>,
    user: IUser,
    message: IMessage,
    reaction: string,
    userAlreadyReacted?: boolean,
) {
    // Trigger before-reaction callback
    await Message.beforeReacted(message, room);

    // Check if user is muted
    if (Array.isArray(room.muted) && room.muted.includes(user.username as string)) {
        throw new Meteor.Error('error-not-allowed', i18n.t('You_have_been_muted', { lng: user.language }), {
            rid: room._id,
        });
    }

    // Check read-only room permissions
    if (room.ro === true && !room.reactWhenReadOnly && !(await hasPermissionAsync(user._id, 'post-readonly', room._id))) {
        // Unless the user was manually unmuted
        if (!(room.unmuted || []).includes(user.username as string)) {
            throw new Error("You can't send messages because the room is readonly.");
        }
    }

    let isReacted;
    
    if (userAlreadyReacted) {
        // Remove existing reaction
        const oldMessage = JSON.parse(JSON.stringify(message));
        removeUserReaction(message, reaction, user.username as string);
        
        if (Object.keys(message.reactions || {}).length === 0) {
            // No reactions left - remove reactions completely
            delete message.reactions;
            await Messages.unsetReactions(message._id);
            
            // Update room's last message if this is the last message
            if (isTheLastMessage(room, message)) {
                await Rooms.unsetReactionsInLastMessage(room._id);
            }
        } else {
            // Update remaining reactions
            await Messages.setReactions(message._id, message.reactions);
            
            if (isTheLastMessage(room, message)) {
                await Rooms.setReactionsInLastMessage(room._id, message.reactions);
            }
        }
        
        // Trigger after-unset-reaction callback
        void callbacks.run('afterUnsetReaction', message, { user, reaction, shouldReact: false, oldMessage });
        
        isReacted = false;
    } else {
        // Add new reaction
        if (!message.reactions) {
            message.reactions = {};
        }
        
        if (!message.reactions[reaction]) {
            message.reactions[reaction] = {
                usernames: []
            };
        }
        
        // Add user to reaction
        message.reactions[reaction].usernames.push(user.username as string);
        
        // Update message in database
        await Messages.setReactions(message._id, message.reactions);
        
        // Update room's last message if this is the last message
        if (isTheLastMessage(room, message)) {
            await Rooms.setReactionsInLastMessage(room._id, message.reactions);
        }
        
        // Trigger after-set-reaction callback
        void callbacks.run('afterSetReaction', message, { user, reaction, shouldReact: true });
        
        isReacted = true;
    }

    // Trigger Apps Engine events
    if (Apps && Apps.isLoaded()) {
        const reactionData = {
            user,
            message,
            reaction,
            isReacted,
            room
        };

        if (isReacted) {
            void Apps.getBridges()?.getListenerBridge()?.messageEvent('IPostMessageReacted', reactionData);
        } else {
            void Apps.getBridges()?.getListenerBridge()?.messageEvent('IPostMessageUnreacted', reactionData);
        }
    }

    // Notify clients about message change
    notifyOnMessageChange(message);

    return isReacted;
}
```

### **2. Reaction Validation and Security**

#### **Permission Checks**
```typescript
// Comprehensive reaction validation
export const validateReactionPermissions = async (
    user: IUser,
    room: IRoom,
    message: IMessage,
    reaction: string
): Promise<void> => {
    // Check room access
    if (!(await canAccessRoomAsync(room, user))) {
        throw new Meteor.Error('error-not-allowed', 'User cannot access room');
    }

    // Check if user is muted
    if (Array.isArray(room.muted) && room.muted.includes(user.username)) {
        throw new Meteor.Error('error-not-allowed', 'User is muted in this room');
    }

    // Check read-only permissions
    if (room.ro && !room.reactWhenReadOnly) {
        const hasPostPermission = await hasPermissionAsync(user._id, 'post-readonly', room._id);
        const isUnmuted = (room.unmuted || []).includes(user.username);
        
        if (!hasPostPermission && !isUnmuted) {
            throw new Meteor.Error('error-not-allowed', 'Cannot react in read-only room');
        }
    }

    // Validate emoji exists
    const isValidEmoji = await validateEmojiReaction(reaction);
    if (!isValidEmoji) {
        throw new Meteor.Error('error-invalid-emoji', 'Invalid emoji reaction');
    }

    // Check message age restrictions (if configured)
    const maxReactionAge = settings.get('Message_Reaction_Max_Age');
    if (maxReactionAge > 0) {
        const messageAge = Date.now() - message.ts.getTime();
        if (messageAge > maxReactionAge) {
            throw new Meteor.Error('error-message-too-old', 'Message too old for reactions');
        }
    }
};

// Validate emoji reaction
const validateEmojiReaction = async (reaction: string): Promise<boolean> => {
    // Check if it's a standard emoji
    if (emoji.hasEmoji(reaction)) {
        return true;
    }

    // Check if it's a custom emoji
    const customEmoji = await EmojiCustom.findOneByNameOrAlias(reaction);
    return !!customEmoji;
};
```

### **3. Reaction Aggregation and Display**

#### **Reaction Summary Generation**
```typescript
// Generate reaction summary for UI display
export const generateReactionSummary = (reactions: MessageReactions, currentUser?: string): {
    summary: Array<{
        emoji: string;
        count: number;
        userReacted: boolean;
        usernames: string[];
        displayNames: string[];
    }>;
    totalReactions: number;
    totalUsers: Set<string>;
} => {
    const reactionEntries = Object.entries(reactions || {});
    const totalUsers = new Set<string>();
    
    const summary = reactionEntries.map(([emojiName, reactionData]) => {
        const usernames = reactionData.usernames || [];
        const userReacted = currentUser ? usernames.includes(currentUser) : false;
        
        // Add users to total count
        usernames.forEach(username => totalUsers.add(username));
        
        return {
            emoji: emojiName,
            count: usernames.length,
            userReacted,
            usernames,
            displayNames: usernames // Could be enhanced with real names
        };
    }).sort((a, b) => b.count - a.count); // Sort by count descending

    return {
        summary,
        totalReactions: reactionEntries.length,
        totalUsers
    };
};

// Get popular reactions for quick access
export const getPopularReactions = async (
    roomId?: string,
    limit: number = 6
): Promise<string[]> => {
    const timeframe = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000); // Last 30 days
    
    const pipeline = [
        {
            $match: {
                ...(roomId && { rid: roomId }),
                ts: { $gte: timeframe },
                reactions: { $exists: true, $ne: {} }
            }
        },
        {
            $project: {
                reactionEntries: { $objectToArray: '$reactions' }
            }
        },
        {
            $unwind: '$reactionEntries'
        },
        {
            $group: {
                _id: '$reactionEntries.k',
                totalCount: { $sum: { $size: '$reactionEntries.v.usernames' } },
                messageCount: { $sum: 1 }
            }
        },
        {
            $sort: { totalCount: -1, messageCount: -1 }
        },
        {
            $limit: limit
        }
    ];

    const results = await Messages.aggregate(pipeline).toArray();
    return results.map(result => result._id);
};
```

---

## 🎯 **Client-Side Integration**

### **1. Reaction UI Components**

#### **React Reaction Component**
```typescript
// React component for displaying message reactions
export const MessageReactions: React.FC<{
    message: IMessage;
    onReactionClick: (emoji: string) => void;
}> = ({ message, onReactionClick }) => {
    const currentUser = useUser();
    const reactionSummary = useMemo(() => 
        generateReactionSummary(message.reactions, currentUser?.username), 
        [message.reactions, currentUser?.username]
    );

    if (!reactionSummary.summary.length) {
        return null;
    }

    return (
        <div className="message-reactions">
            {reactionSummary.summary.map(({ emoji, count, userReacted, usernames }) => (
                <button
                    key={emoji}
                    className={`reaction-item ${userReacted ? 'user-reacted' : ''}`}
                    onClick={() => onReactionClick(emoji)}
                    title={`${usernames.join(', ')} reacted with ${emoji}`}
                >
                    <span className="reaction-emoji">{emoji}</span>
                    <span className="reaction-count">{count}</span>
                </button>
            ))}
        </div>
    );
};

// Reaction picker component
export const ReactionPicker: React.FC<{
    onEmojiSelect: (emoji: string) => void;
    popularReactions?: string[];
}> = ({ onEmojiSelect, popularReactions = [] }) => {
    const [showFullPicker, setShowFullPicker] = useState(false);

    const quickReactions = popularReactions.length > 0 
        ? popularReactions 
        : ['👍', '❤️', '😂', '😮', '😢', '😡'];

    return (
        <div className="reaction-picker">
            <div className="quick-reactions">
                {quickReactions.map(emoji => (
                    <button
                        key={emoji}
                        className="quick-reaction-btn"
                        onClick={() => onEmojiSelect(emoji)}
                    >
                        {emoji}
                    </button>
                ))}
                <button
                    className="show-picker-btn"
                    onClick={() => setShowFullPicker(true)}
                >
                    ➕
                </button>
            </div>
            
            {showFullPicker && (
                <EmojiPicker
                    onEmojiSelect={onEmojiSelect}
                    onClose={() => setShowFullPicker(false)}
                />
            )}
        </div>
    );
};
```

### **2. Reaction Methods and API**

#### **Client-Side Reaction Management**
```typescript
// Client method for setting reactions
export const setMessageReaction = async (
    messageId: string,
    emoji: string,
    shouldReact?: boolean
): Promise<boolean> => {
    try {
        const result = await sdk.call('setReaction', messageId, emoji, shouldReact);
        
        // Update local message cache optimistically
        const message = Messages.findOne(messageId);
        if (message) {
            updateMessageReactionLocally(message, emoji, shouldReact);
        }
        
        return result;
    } catch (error) {
        console.error('Failed to set reaction:', error);
        
        // Show user-friendly error
        dispatchToastMessage({
            type: 'error',
            message: 'Failed to add reaction'
        });
        
        throw error;
    }
};

// Optimistic local update for better UX
const updateMessageReactionLocally = (
    message: IMessage,
    emoji: string,
    shouldReact?: boolean
): void => {
    const currentUser = Meteor.user();
    if (!currentUser?.username) return;

    const username = currentUser.username;
    
    // Clone message reactions
    const reactions = { ...message.reactions };
    
    if (shouldReact === false) {
        // Remove reaction
        if (reactions[emoji]) {
            const usernames = [...reactions[emoji].usernames];
            const index = usernames.indexOf(username);
            if (index > -1) {
                usernames.splice(index, 1);
                if (usernames.length === 0) {
                    delete reactions[emoji];
                } else {
                    reactions[emoji] = { usernames };
                }
            }
        }
    } else {
        // Add reaction
        if (!reactions[emoji]) {
            reactions[emoji] = { usernames: [] };
        }
        
        const usernames = [...reactions[emoji].usernames];
        if (!usernames.includes(username)) {
            usernames.push(username);
            reactions[emoji] = { usernames };
        }
    }
    
    // Update message in local collection
    Messages.update(message._id, {
        $set: { reactions: Object.keys(reactions).length > 0 ? reactions : undefined }
    });
};

// Keyboard shortcuts for quick reactions
export const setupReactionKeyboardShortcuts = () => {
    const quickReactionMap = {
        '1': '👍',
        '2': '❤️', 
        '3': '😂',
        '4': '😮',
        '5': '😢',
        '6': '😡'
    };

    document.addEventListener('keydown', (event) => {
        // Check if user is focused on a message and pressed Alt+Number
        if (event.altKey && quickReactionMap[event.key]) {
            const focusedMessage = getFocusedMessage();
            if (focusedMessage) {
                event.preventDefault();
                const emoji = quickReactionMap[event.key];
                setMessageReaction(focusedMessage._id, emoji);
            }
        }
    });
};
```

---

## 📊 **Reaction Analytics and Insights**

### **1. Reaction Metrics Collection**

#### **Reaction Analytics System**
```typescript
// Reaction metrics collection
export class ReactionAnalytics {
    
    // Track reaction usage
    static trackReactionUsage(
        emoji: string,
        messageId: string,
        roomId: string,
        userId: string,
        isAdded: boolean
    ): void {
        const event = {
            type: 'reaction',
            action: isAdded ? 'added' : 'removed',
            emoji,
            messageId,
            roomId,
            userId,
            timestamp: new Date()
        };

        // Send to analytics service
        this.sendAnalyticsEvent(event);
        
        // Update local metrics
        this.updateLocalMetrics(emoji, isAdded);
    }

    // Get popular emojis by usage
    static async getPopularEmojis(
        timeframe: 'day' | 'week' | 'month' = 'week',
        roomId?: string
    ): Promise<Array<{ emoji: string; count: number; trend: number }>> {
        const days = timeframe === 'day' ? 1 : timeframe === 'week' ? 7 : 30;
        const startDate = new Date(Date.now() - days * 24 * 60 * 60 * 1000);
        
        const pipeline = [
            {
                $match: {
                    ...(roomId && { rid: roomId }),
                    ts: { $gte: startDate },
                    reactions: { $exists: true, $ne: {} }
                }
            },
            {
                $project: {
                    reactions: { $objectToArray: '$reactions' }
                }
            },
            {
                $unwind: '$reactions'
            },
            {
                $group: {
                    _id: '$reactions.k',
                    count: { $sum: { $size: '$reactions.v.usernames' } }
                }
            },
            {
                $sort: { count: -1 }
            },
            {
                $limit: 20
            }
        ];

        const results = await Messages.aggregate(pipeline).toArray();
        
        // Calculate trends (comparison with previous period)
        const trendsPromises = results.map(async ({ _id: emoji, count }) => {
            const previousCount = await this.getEmojiCountForPeriod(
                emoji, 
                new Date(startDate.getTime() - days * 24 * 60 * 60 * 1000),
                startDate,
                roomId
            );
            
            const trend = previousCount > 0 ? ((count - previousCount) / previousCount) * 100 : 100;
            
            return { emoji, count, trend };
        });

        return Promise.all(trendsPromises);
    }

    // Get reaction sentiment analysis
    static analyzeReactionSentiment(reactions: MessageReactions): {
        positive: number;
        negative: number;
        neutral: number;
        score: number; // -1 to 1
    } {
        const sentimentMap = {
            // Positive emojis
            '👍': 1, '❤️': 1, '😂': 0.8, '😊': 1, '🎉': 1, '👏': 1, '🔥': 1,
            // Negative emojis
            '👎': -1, '😢': -0.8, '😡': -1, '💔': -1, '😠': -1,
            // Neutral emojis
            '😮': 0, '🤔': 0, '😐': 0
        };

        let totalScore = 0;
        let totalReactions = 0;
        let positive = 0;
        let negative = 0;
        let neutral = 0;

        Object.entries(reactions).forEach(([emoji, data]) => {
            const count = data.usernames.length;
            const sentiment = sentimentMap[emoji] || 0;
            
            totalScore += sentiment * count;
            totalReactions += count;
            
            if (sentiment > 0) positive += count;
            else if (sentiment < 0) negative += count;
            else neutral += count;
        });

        return {
            positive,
            negative,
            neutral,
            score: totalReactions > 0 ? totalScore / totalReactions : 0
        };
    }
}
```

---

## 🔧 **Advanced Features and Customization**

### **1. Custom Reaction Behaviors**

#### **Reaction Plugins System**
```typescript
// Plugin system for custom reaction behaviors
export interface ReactionPlugin {
    name: string;
    emoji: string | string[];
    
    onReactionAdded?(message: IMessage, user: IUser, emoji: string): Promise<void>;
    onReactionRemoved?(message: IMessage, user: IUser, emoji: string): Promise<void>;
    shouldAllowReaction?(message: IMessage, user: IUser, emoji: string): Promise<boolean>;
}

export class ReactionPluginManager {
    private static plugins: Map<string, ReactionPlugin> = new Map();

    // Register reaction plugin
    static registerPlugin(plugin: ReactionPlugin): void {
        this.plugins.set(plugin.name, plugin);
    }

    // Handle reaction added with plugins
    static async handleReactionAdded(
        message: IMessage, 
        user: IUser, 
        emoji: string
    ): Promise<void> {
        for (const plugin of this.plugins.values()) {
            if (this.pluginMatchesEmoji(plugin, emoji) && plugin.onReactionAdded) {
                try {
                    await plugin.onReactionAdded(message, user, emoji);
                } catch (error) {
                    console.error(`Reaction plugin ${plugin.name} error:`, error);
                }
            }
        }
    }

    // Check if reaction should be allowed
    static async shouldAllowReaction(
        message: IMessage,
        user: IUser,
        emoji: string
    ): Promise<boolean> {
        for (const plugin of this.plugins.values()) {
            if (this.pluginMatchesEmoji(plugin, emoji) && plugin.shouldAllowReaction) {
                try {
                    const allowed = await plugin.shouldAllowReaction(message, user, emoji);
                    if (!allowed) return false;
                } catch (error) {
                    console.error(`Reaction plugin ${plugin.name} validation error:`, error);
                    return false;
                }
            }
        }
        return true;
    }

    private static pluginMatchesEmoji(plugin: ReactionPlugin, emoji: string): boolean {
        if (Array.isArray(plugin.emoji)) {
            return plugin.emoji.includes(emoji);
        }
        return plugin.emoji === emoji;
    }
}

// Example: Poll reaction plugin
const pollReactionPlugin: ReactionPlugin = {
    name: 'poll',
    emoji: ['1️⃣', '2️⃣', '3️⃣', '4️⃣', '5️⃣'],
    
    async shouldAllowReaction(message, user, emoji) {
        // Only allow one poll reaction per user
        if (!message.reactions) return true;
        
        const pollEmojis = ['1️⃣', '2️⃣', '3️⃣', '4️⃣', '5️⃣'];
        const userPollReactions = Object.entries(message.reactions)
            .filter(([reactionEmoji]) => pollEmojis.includes(reactionEmoji))
            .filter(([, data]) => data.usernames.includes(user.username));
        
        return userPollReactions.length === 0;
    },
    
    async onReactionAdded(message, user, emoji) {
        // Could trigger poll result calculations
        console.log(`Poll vote: ${user.username} voted ${emoji} on message ${message._id}`);
    }
};

ReactionPluginManager.registerPlugin(pollReactionPlugin);
```

### **2. Reaction Moderation and Management**

#### **Reaction Moderation Tools**
```typescript
// Reaction moderation system
export class ReactionModerator {
    
    // Remove all reactions from a message
    static async clearAllReactions(messageId: string, moderatorId: string): Promise<void> {
        const message = await Messages.findOneById(messageId);
        if (!message) {
            throw new Error('Message not found');
        }

        // Check moderator permissions
        const canModerate = await hasPermissionAsync(moderatorId, 'delete-message', message.rid);
        if (!canModerate) {
            throw new Error('Insufficient permissions');
        }

        // Remove reactions
        await Messages.unsetReactions(messageId);
        
        // Update room's last message if needed
        const room = await Rooms.findOneById(message.rid);
        if (room && isTheLastMessage(room, message)) {
            await Rooms.unsetReactionsInLastMessage(room._id);
        }

        // Log moderation action
        await this.logModerationAction({
            type: 'clear_reactions',
            messageId,
            moderatorId,
            timestamp: new Date()
        });

        // Notify clients
        notifyOnMessageChange({ ...message, reactions: undefined });
    }

    // Remove specific reaction from message
    static async removeReaction(
        messageId: string,
        emoji: string,
        moderatorId: string
    ): Promise<void> {
        const message = await Messages.findOneById(messageId);
        if (!message || !message.reactions?.[emoji]) {
            throw new Error('Reaction not found');
        }

        // Check permissions
        const canModerate = await hasPermissionAsync(moderatorId, 'delete-message', message.rid);
        if (!canModerate) {
            throw new Error('Insufficient permissions');
        }

        // Remove the specific reaction
        delete message.reactions[emoji];
        
        if (Object.keys(message.reactions).length === 0) {
            await Messages.unsetReactions(messageId);
            delete message.reactions;
        } else {
            await Messages.setReactions(messageId, message.reactions);
        }

        // Log action
        await this.logModerationAction({
            type: 'remove_reaction',
            messageId,
            emoji,
            moderatorId,
            timestamp: new Date()
        });

        notifyOnMessageChange(message);
    }

    // Get reaction moderation history
    static async getModerationHistory(
        roomId?: string,
        limit: number = 50
    ): Promise<Array<{
        type: string;
        messageId: string;
        emoji?: string;
        moderatorId: string;
        timestamp: Date;
    }>> {
        // Implementation would query moderation logs
        return [];
    }

    private static async logModerationAction(action: any): Promise<void> {
        // Log to moderation system
        console.log('Reaction moderation action:', action);
    }
}
```

---

## 🚀 **Performance Optimizations**

### **1. Efficient Reaction Processing**

#### **Batch Reaction Updates**
```typescript
// Batch reaction processing for performance
export class ReactionBatcher {
    private batchQueue: Map<string, Array<{
        messageId: string;
        emoji: string;
        userId: string;
        isAdding: boolean;
    }>> = new Map();
    
    private batchTimers: Map<string, NodeJS.Timeout> = new Map();
    private readonly batchDelay = 100; // 100ms

    // Add reaction to batch
    addToBatch(
        roomId: string,
        messageId: string,
        emoji: string,
        userId: string,
        isAdding: boolean
    ): void {
        if (!this.batchQueue.has(roomId)) {
            this.batchQueue.set(roomId, []);
        }

        this.batchQueue.get(roomId)!.push({
            messageId,
            emoji,
            userId,
            isAdding
        });

        // Set timer for batch processing
        if (!this.batchTimers.has(roomId)) {
            const timer = setTimeout(() => {
                this.processBatch(roomId);
            }, this.batchDelay);
            
            this.batchTimers.set(roomId, timer);
        }
    }

    // Process batched reactions
    private async processBatch(roomId: string): Promise<void> {
        const batch = this.batchQueue.get(roomId);
        if (!batch || batch.length === 0) {
            return;
        }

        // Clear batch and timer
        this.batchQueue.set(roomId, []);
        const timer = this.batchTimers.get(roomId);
        if (timer) {
            clearTimeout(timer);
            this.batchTimers.delete(timer);
        }

        // Group by message ID
        const messageGroups = new Map<string, typeof batch>();
        batch.forEach(item => {
            if (!messageGroups.has(item.messageId)) {
                messageGroups.set(item.messageId, []);
            }
            messageGroups.get(item.messageId)!.push(item);
        });

        // Process each message's reactions
        await Promise.all(
            Array.from(messageGroups.entries()).map(([messageId, reactions]) =>
                this.processMessageReactions(messageId, reactions)
            )
        );
    }

    private async processMessageReactions(
        messageId: string,
        reactions: Array<{ emoji: string; userId: string; isAdding: boolean }>
    ): Promise<void> {
        const message = await Messages.findOneById(messageId);
        if (!message) return;

        let messageReactions = { ...message.reactions } || {};

        // Apply all reaction changes
        reactions.forEach(({ emoji, userId, isAdding }) => {
            if (isAdding) {
                if (!messageReactions[emoji]) {
                    messageReactions[emoji] = { usernames: [] };
                }
                if (!messageReactions[emoji].usernames.includes(userId)) {
                    messageReactions[emoji].usernames.push(userId);
                }
            } else {
                if (messageReactions[emoji]) {
                    const index = messageReactions[emoji].usernames.indexOf(userId);
                    if (index > -1) {
                        messageReactions[emoji].usernames.splice(index, 1);
                        if (messageReactions[emoji].usernames.length === 0) {
                            delete messageReactions[emoji];
                        }
                    }
                }
            }
        });

        // Update database
        if (Object.keys(messageReactions).length === 0) {
            await Messages.unsetReactions(messageId);
        } else {
            await Messages.setReactions(messageId, messageReactions);
        }

        // Notify clients
        notifyOnMessageChange({
            ...message,
            reactions: Object.keys(messageReactions).length > 0 ? messageReactions : undefined
        });
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Animated Reactions**: Support for animated emoji reactions
- **Reaction Threads**: Allow discussions on specific reactions
- **Reaction Insights**: Advanced analytics and user behavior insights
- **Custom Reaction Packs**: User-defined reaction sets

### **2. Performance Improvements**
- **Real-time Optimization**: WebSocket-based reaction streaming
- **Caching Strategy**: Intelligent reaction data caching
- **Mobile Optimization**: Efficient mobile reaction interfaces
- **Bulk Operations**: Mass reaction management tools

### **3. Integration Features**
- **External Emoji**: Support for external emoji services
- **Reaction Bots**: Automated reaction responses
- **Workflow Integration**: Reaction-triggered workflows
- **Analytics Dashboard**: Comprehensive reaction insights

---

*The Reactions module provides a comprehensive, performant, and extensible system for user engagement through emoji reactions, enabling rich interactive communication experiences while maintaining security and moderation capabilities.*