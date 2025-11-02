# Push Notifications Module Documentation

## Overview
The **Push Notifications** module provides Rocket.Chat's comprehensive mobile and web push notification system, delivering instant notifications to users across iOS, Android, and web browsers. This module integrates with Firebase Cloud Messaging (FCM), Apple Push Notification Service (APNS), and Web Push APIs to ensure reliable message delivery with customizable notification preferences and intelligent delivery optimization.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Push System (`/lib/`)**
- **`PushNotification.ts`** - Main push notification engine and configuration (155 lines)

#### **User Preference Management (`/methods/`)**
- **`saveNotificationSettings.ts`** - Notification preference management (171 lines)

#### **Server Index (`/server/`)**
- **`index.ts`** - Module initialization and configuration

---

## 📱 **Core Push Notification System**

### **1. Push Notification Engine (`PushNotification.ts`)**

#### **Push Notification Data Structure**
```typescript
type PushNotificationData = {
    rid: string;               // Room ID
    uid: string;               // User ID
    mid: string;               // Message ID
    roomName: string;          // Display room name
    username: string;          // Sender username
    message: string;           // Message content
    payload: Record<string, any>; // Additional data
    badge: number;             // Badge count
    category: string;          // Notification category
};

type NotificationPayload = {
    message: IMessage;
    notification: IPushNotificationConfig;
};
```

#### **Main Push Notification Class**
```typescript
class PushNotification {
    // Generate unique notification ID for grouping
    getNotificationId(roomId: string): number {
        const serverId = settings.get('uniqueID');
        return hash(`${serverId}|${roomId}`);
    }

    // Create notification configuration
    private getNotificationConfig({
        rid,
        uid: userId,
        mid: messageId,
        roomName,
        username,
        message,
        payload,
        badge = 1,
        category,
        idOnly = false,
    }: GetNotificationConfigParam): IPushNotificationConfig {
        
        // Configure title and text based on privacy settings
        const title = idOnly ? '' : roomName || username;
        const text = !idOnly && roomName !== '' ? `${username}: ${message}` : message;

        return {
            from: 'push',
            badge,
            sound: 'default',
            priority: 10,
            title,
            text,
            payload: {
                host: Meteor.absoluteUrl(),
                messageId,
                notificationType: idOnly ? 'message-id-only' : 'message',
                ...(!idOnly && { rid, ...payload }),
            },
            userId,
            notId: this.getNotificationId(rid),
            
            // Android-specific configuration (FCM)
            gcm: {
                style: 'inbox',
                image: RocketChatAssets.getURL('Assets_favicon_192'),
            },
            
            // iOS-specific configuration (APNS)
            ...(category !== '' ? { apn: { category } } : {}),
        };
    }
```

#### **Push Delivery System**
```typescript
    // Send push notification to user
    async send({ 
        rid, uid, mid, roomName, username, message, payload, badge = 1, category 
    }: PushNotificationData): Promise<void> {
        
        // Get notification configuration
        const config = this.getNotificationConfig({
            rid, uid, mid, roomName, username, message, payload, badge, category, idOnly: false
        });

        // Record metrics
        metrics.notificationsSent.inc({ notification_type: 'mobile' });
        
        // Send via Push service (FCM/APNS)
        await Push.send(config);
    }

    // Prepare notification for specific message and user
    async getNotificationForMessageId({
        receiver,
        message,
        room,
    }: {
        receiver: IUser;
        message: IMessage;
        room: IRoom;
    }): Promise<NotificationPayload> {
        
        // Get message sender information
        const sender = await Users.findOneById(message.u._id, { 
            projection: { username: 1, name: 1 } 
        });
        
        if (!sender) {
            throw new Error('Message sender not found');
        }

        // Process notification message content
        let notificationMessage = await callbacks.run('beforeSendMessageNotifications', message.msg);
        
        // Replace mentions with real names if enabled
        if (message.mentions && Object.keys(message.mentions).length > 0 && settings.get('UI_Use_Real_Name')) {
            notificationMessage = replaceMentionedUsernamesWithFullNames(message.msg, message.mentions);
        }
        
        // Parse message text per user preferences
        notificationMessage = await parseMessageTextPerUser(notificationMessage, message, receiver);

        // Get push-specific data
        const pushData = await getPushData({
            room,
            message,
            userId: receiver._id,
            receiver,
            senderUsername: sender.username,
            senderName: sender.name,
            notificationMessage,
            shouldOmitMessage: false,
        });

        return {
            message,
            notification: this.getNotificationConfig({
                ...pushData,
                rid: message.rid,
                uid: message.u._id,
                mid: message._id,
                idOnly: false,
            }),
        };
    }
}

export default new PushNotification();
```

---

## 🔧 **Notification Preferences System**

### **1. User Preference Management (`saveNotificationSettings.ts`)**

#### **Notification Field Types**
```typescript
export type NotificationFieldType =
    | 'desktopNotifications'        // Desktop/web notifications
    | 'mobilePushNotifications'     // Mobile push notifications
    | 'emailNotifications'          // Email notifications
    | 'unreadAlert'                 // Unread message alerts
    | 'disableNotifications'        // Completely disable notifications
    | 'hideUnreadStatus'            // Hide unread indicators
    | 'hideMentionStatus'           // Hide mention indicators
    | 'muteGroupMentions'           // Mute @all/@here mentions
    | 'audioNotificationValue';     // Custom notification sound
```

#### **Preference Value Processing**
```typescript
// Main notification settings method
export const saveNotificationSettingsMethod = async (
    userId: string,
    roomId: string,
    field: NotificationFieldType,
    value: string,
): Promise<boolean> => {
    
    // Process notification preference values
    const getNotificationPrefValue = async (field: string, value: unknown) => {
        if (value === 'default') {
            if (!userId) {
                throw new Meteor.Error('error-invalid-user', 'Invalid user');
            }

            // Get user's global preference
            const userPref = await getUserNotificationPreference(userId, field);
            return userPref?.origin === 'server' ? null : userPref;
        }
        
        // Return subscription-specific preference
        return { value, origin: 'subscription' };
    };
```

#### **Notification Update Handlers**
```typescript
    // Notification preference update methods
    const notifications = {
        // Desktop notifications (web browsers)
        desktopNotifications: {
            updateMethod: async (subscription: ISubscription, value: unknown) =>
                Subscriptions.updateNotificationsPrefById(
                    subscription._id,
                    await getNotificationPrefValue('desktop', value),
                    'desktopNotifications',
                    'desktopPrefOrigin',
                ),
        },

        // Mobile push notifications (iOS/Android)
        mobilePushNotifications: {
            updateMethod: async (subscription: ISubscription, value: unknown) =>
                Subscriptions.updateNotificationsPrefById(
                    subscription._id,
                    await getNotificationPrefValue('mobile', value),
                    'mobilePushNotifications',
                    'mobilePrefOrigin',
                ),
        },

        // Email notifications
        emailNotifications: {
            updateMethod: async (subscription: ISubscription, value: unknown) =>
                Subscriptions.updateNotificationsPrefById(
                    subscription._id,
                    await getNotificationPrefValue('email', value),
                    'emailNotifications',
                    'emailPrefOrigin',
                ),
        },

        // Unread alert settings
        unreadAlert: {
            updateMethod: (subscription: ISubscription, value: string) => 
                Subscriptions.updateUnreadAlertById(subscription._id, value),
        },

        // Complete notification disable
        disableNotifications: {
            updateMethod: (subscription: ISubscription, value: unknown) =>
                Subscriptions.updateDisableNotificationsById(subscription._id, value === '1'),
        },

        // Hide unread status indicators
        hideUnreadStatus: {
            updateMethod: (subscription: ISubscription, value: string) =>
                Subscriptions.updateHideUnreadStatusById(subscription._id, value === '1'),
        },

        // Hide mention status indicators
        hideMentionStatus: {
            updateMethod: (subscription: ISubscription, value: unknown) =>
                Subscriptions.updateHideMentionStatusById(subscription._id, value === '1'),
        },

        // Mute group mentions (@all, @here)
        muteGroupMentions: {
            updateMethod: (subscription: ISubscription, value: unknown) => 
                Subscriptions.updateMuteGroupMentions(subscription._id, value === '1'),
        },

        // Custom notification sound
        audioNotificationValue: {
            updateMethod: (subscription: ISubscription, value: string) => 
                saveAudioNotificationValue(subscription._id, value),
        },
    };
```

#### **Preference Validation and Updates**
```typescript
    // Validate notification field
    const isInvalidNotification = !Object.keys(notifications).includes(field);
    
    // Valid values for basic notification types
    const basicValuesForNotifications = ['all', 'mentions', 'nothing', 'default'];
    const fieldsMustHaveBasicValues = ['emailNotifications', 'mobilePushNotifications', 'desktopNotifications'];

    if (isInvalidNotification) {
        throw new Meteor.Error('error-invalid-settings', 'Invalid settings field');
    }

    if (fieldsMustHaveBasicValues.includes(field) && !basicValuesForNotifications.includes(value)) {
        throw new Meteor.Error('error-invalid-settings', 'Invalid settings value');
    }

    // Get user's subscription to the room
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(roomId, userId);
    if (!subscription) {
        throw new Meteor.Error('error-invalid-subscription', 'Invalid subscription');
    }

    // Update the notification preference
    const updateResponse = await notifications[field].updateMethod(subscription, value);
    
    if (updateResponse.modifiedCount) {
        // Notify about subscription change
        void notifyOnSubscriptionChangedById(subscription._id);
    }

    return true;
};
```

---

## 📱 **Mobile Push Integration**

### **1. Firebase Cloud Messaging (FCM) - Android**

#### **FCM Configuration**
```typescript
// FCM-specific notification configuration
const fcmConfig = {
    // Android notification styling
    gcm: {
        style: 'inbox',                          // Notification style
        image: RocketChatAssets.getURL('Assets_favicon_192'), // Notification icon
        color: '#FF6B6B',                        // Accent color
        click_action: 'FLUTTER_NOTIFICATION_CLICK', // Action on tap
        
        // Advanced FCM options
        android_channel_id: 'rocket_chat_messages', // Notification channel
        tag: roomId,                             // Group notifications by room
        notification_priority: 'PRIORITY_HIGH',  // High priority delivery
        content_available: true,                 // Background processing
        
        // Custom data payload
        data: {
            messageId: messageId,
            roomId: roomId,
            roomType: room.t,
            senderId: senderId,
            timestamp: new Date().toISOString(),
        }
    }
};
```

#### **FCM Message Structure**
```typescript
interface FCMMessage {
    to?: string;                    // Device token
    registration_ids?: string[];    // Multiple device tokens
    
    notification: {
        title: string;              // Notification title
        body: string;               // Notification body
        icon?: string;              // Icon URL
        sound?: string;             // Sound file
        badge?: number;             // Badge count
        click_action?: string;      // Action on click
    };
    
    data: {
        // Custom data payload
        messageId: string;
        roomId: string;
        host: string;
        [key: string]: string;
    };
    
    android: {
        priority: 'high' | 'normal';
        notification: {
            channel_id: string;
            color: string;
            icon: string;
            tag: string;
        };
    };
}
```

### **2. Apple Push Notification Service (APNS) - iOS**

#### **APNS Configuration**
```typescript
// APNS-specific notification configuration  
const apnsConfig = {
    apn: {
        category: category,                    // Notification category for actions
        badge: badge,                         // App badge count
        sound: 'default',                     // Notification sound
        'mutable-content': 1,                 // Enable notification extensions
        'content-available': 1,               // Background app refresh
        
        // Custom payload
        payload: {
            aps: {
                alert: {
                    title: title,
                    body: text,
                    'title-loc-key': 'NEW_MESSAGE_TITLE',
                    'title-loc-args': [roomName],
                    'loc-key': 'NEW_MESSAGE_BODY',
                    'loc-args': [username, message]
                },
                badge: badge,
                sound: 'default',
                category: category,
                'thread-id': roomId,              // Group notifications by room
            },
            
            // Custom data
            messageId: messageId,
            roomId: roomId,
            host: Meteor.absoluteUrl(),
            timestamp: new Date().toISOString(),
        }
    }
};
```

#### **APNS Message Categories**
```typescript
// Notification categories for interactive actions
const APNS_CATEGORIES = {
    MESSAGE: 'MESSAGE_CATEGORY',
    MENTION: 'MENTION_CATEGORY', 
    DIRECT_MESSAGE: 'DIRECT_MESSAGE_CATEGORY',
    GROUP_MENTION: 'GROUP_MENTION_CATEGORY',
};

// Category actions
const MESSAGE_ACTIONS = {
    REPLY: {
        identifier: 'REPLY_ACTION',
        title: 'Reply',
        activationMode: 'foreground',
        authenticationRequired: false,
        destructive: false,
        behavior: 'textInput',
        textInputButtonTitle: 'Send',
        textInputPlaceholder: 'Type your reply...'
    },
    
    MARK_READ: {
        identifier: 'MARK_READ_ACTION',
        title: 'Mark as Read',
        activationMode: 'background',
        authenticationRequired: false,
        destructive: false
    }
};
```

### **3. Web Push Notifications**

#### **Web Push Configuration**
```typescript
// Web Push notification configuration
const webPushConfig = {
    // Notification options
    title: roomName || username,
    body: message,
    icon: '/images/logo/1024.png',
    badge: '/images/logo/512.png',
    image: attachmentImageUrl,                    // Large image (if available)
    
    // Interaction options
    requireInteraction: false,                    // Auto-dismiss
    silent: false,                               // Play sound
    vibrate: [200, 100, 200],                   // Vibration pattern
    
    // Visual styling
    dir: 'auto',                                 // Text direction
    lang: 'en-US',                              // Language
    renotify: true,                             // Replace previous notifications
    tag: roomId,                                // Group by room
    
    // Action buttons
    actions: [
        {
            action: 'reply',
            title: 'Reply',
            icon: '/images/icons/reply.png'
        },
        {
            action: 'mark-read',
            title: 'Mark as Read',
            icon: '/images/icons/check.png'
        }
    ],
    
    // Custom data
    data: {
        messageId: messageId,
        roomId: roomId,
        url: `${Meteor.absoluteUrl()}direct/${roomName}`,
        timestamp: Date.now()
    }
};
```

---

## 🔔 **Intelligent Notification Delivery**

### **1. Notification Filtering and Targeting**

#### **User Notification Eligibility**
```typescript
// Determine if user should receive push notification
export const shouldSendPushNotification = async (
    user: IUser,
    message: IMessage,
    room: IRoom,
    subscription: ISubscription
): Promise<boolean> => {
    
    // Check if notifications are globally disabled
    if (subscription.disableNotifications) {
        return false;
    }

    // Check if user is the message sender
    if (message.u._id === user._id) {
        return false;
    }

    // Check mobile push notification preferences
    const mobilePref = subscription.mobilePushNotifications || 'default';
    
    switch (mobilePref) {
        case 'nothing':
            return false;
            
        case 'all':
            return true;
            
        case 'mentions':
            // Only send for mentions or direct messages
            return room.t === 'd' || 
                   message.mentions?.some(mention => mention._id === user._id) ||
                   subscription.userMentions > 0;
            
        case 'default':
            // Use global user preference
            const globalPref = await getUserNotificationPreference(user._id, 'mobile');
            return await shouldSendBasedOnGlobalPreference(globalPref, message, room, subscription);
            
        default:
            return false;
    }
};
```

#### **Device Status and Targeting**
```typescript
// Check user's device status for smart delivery
export const getTargetDevices = async (userId: string): Promise<{
    onlineDevices: string[];
    offlineDevices: string[];
    webDevices: string[];
    mobileDevices: string[];
}> => {
    
    const userDevices = await UserDevices.find({ userId }).toArray();
    const currentTime = new Date();
    const offlineThreshold = 5 * 60 * 1000; // 5 minutes
    
    const devices = {
        onlineDevices: [],
        offlineDevices: [],
        webDevices: [],
        mobileDevices: []
    };
    
    userDevices.forEach(device => {
        const isOnline = (currentTime.getTime() - device.lastSeen.getTime()) < offlineThreshold;
        
        if (isOnline) {
            devices.onlineDevices.push(device.deviceId);
        } else {
            devices.offlineDevices.push(device.deviceId);
        }
        
        if (device.platform === 'web') {
            devices.webDevices.push(device.deviceId);
        } else {
            devices.mobileDevices.push(device.deviceId);
        }
    });
    
    return devices;
};
```

### **2. Batch Processing and Optimization**

#### **Notification Batching System**
```typescript
// Batch notifications for efficient delivery
export class NotificationBatcher {
    private batchQueue: Map<string, PushNotificationData[]> = new Map();
    private batchTimers: Map<string, NodeJS.Timeout> = new Map();
    private readonly batchDelay = 2000; // 2 seconds
    private readonly maxBatchSize = 50;

    // Add notification to batch
    addToBatch(userId: string, notification: PushNotificationData): void {
        if (!this.batchQueue.has(userId)) {
            this.batchQueue.set(userId, []);
        }

        const userBatch = this.batchQueue.get(userId)!;
        userBatch.push(notification);

        // Process immediately if batch is full
        if (userBatch.length >= this.maxBatchSize) {
            this.processBatch(userId);
            return;
        }

        // Set timer for delayed processing
        if (!this.batchTimers.has(userId)) {
            const timer = setTimeout(() => {
                this.processBatch(userId);
            }, this.batchDelay);
            
            this.batchTimers.set(userId, timer);
        }
    }

    // Process batched notifications
    private async processBatch(userId: string): Promise<void> {
        const batch = this.batchQueue.get(userId);
        if (!batch || batch.length === 0) {
            return;
        }

        // Clear batch and timer
        this.batchQueue.set(userId, []);
        const timer = this.batchTimers.get(userId);
        if (timer) {
            clearTimeout(timer);
            this.batchTimers.delete(userId);
        }

        try {
            if (batch.length === 1) {
                // Send individual notification
                await PushNotification.send(batch[0]);
            } else {
                // Send batched notification
                await this.sendBatchedNotification(userId, batch);
            }
        } catch (error) {
            console.error('Failed to send batched notifications:', error);
        }
    }

    // Send batched notification with summary
    private async sendBatchedNotification(userId: string, batch: PushNotificationData[]): Promise<void> {
        const roomCounts = new Map<string, number>();
        
        // Count messages per room
        batch.forEach(notification => {
            const count = roomCounts.get(notification.rid) || 0;
            roomCounts.set(notification.rid, count + 1);
        });

        // Create summary notification
        const summaryNotification: PushNotificationData = {
            rid: 'batch',
            uid: userId,
            mid: 'batch',
            roomName: '',
            username: '',
            message: this.createBatchSummary(roomCounts),
            payload: {
                batch: true,
                roomCounts: Array.from(roomCounts.entries()),
                totalMessages: batch.length
            },
            badge: batch.length,
            category: 'BATCH'
        };

        await PushNotification.send(summaryNotification);
    }

    // Create human-readable batch summary
    private createBatchSummary(roomCounts: Map<string, number>): string {
        const totalRooms = roomCounts.size;
        const totalMessages = Array.from(roomCounts.values()).reduce((sum, count) => sum + count, 0);

        if (totalRooms === 1) {
            const [roomName, count] = roomCounts.entries().next().value;
            return `${count} new message${count > 1 ? 's' : ''} in ${roomName}`;
        } else {
            return `${totalMessages} new messages in ${totalRooms} conversations`;
        }
    }
}
```

---

## 🔍 **Notification Analytics and Monitoring**

### **1. Delivery Metrics**

#### **Push Notification Metrics**
```typescript
// Track notification delivery metrics
export class PushMetrics {
    
    // Record notification sent
    static recordSent(type: 'fcm' | 'apns' | 'web', userId: string): void {
        metrics.notificationsSent.inc({
            type,
            platform: this.getPlatform(type)
        });
        
        metrics.notificationsSentPerUser.inc({ userId });
    }

    // Record delivery confirmation
    static recordDelivered(type: 'fcm' | 'apns' | 'web', userId: string, latency: number): void {
        metrics.notificationsDelivered.inc({
            type,
            platform: this.getPlatform(type)
        });
        
        metrics.notificationDeliveryLatency.observe(
            { type, platform: this.getPlatform(type) },
            latency
        );
    }

    // Record delivery failure
    static recordFailed(type: 'fcm' | 'apns' | 'web', error: string, userId: string): void {
        metrics.notificationsFailed.inc({
            type,
            platform: this.getPlatform(type),
            error_type: error
        });
    }

    // Record user interaction
    static recordInteraction(type: 'fcm' | 'apns' | 'web', action: string, userId: string): void {
        metrics.notificationInteractions.inc({
            type,
            platform: this.getPlatform(type),
            action
        });
    }

    private static getPlatform(type: string): string {
        switch (type) {
            case 'fcm': return 'android';
            case 'apns': return 'ios';
            case 'web': return 'web';
            default: return 'unknown';
        }
    }
}
```

### **2. Error Handling and Retry Logic**

#### **Robust Delivery System**
```typescript
// Notification delivery with retry logic
export class NotificationDeliveryService {
    private readonly maxRetries = 3;
    private readonly retryDelays = [1000, 5000, 15000]; // 1s, 5s, 15s

    async sendWithRetry(notification: PushNotificationData, attempt: number = 0): Promise<void> {
        try {
            await PushNotification.send(notification);
            PushMetrics.recordSent('fcm', notification.uid);
            
        } catch (error) {
            console.error(`Push notification failed (attempt ${attempt + 1}):`, error);
            PushMetrics.recordFailed('fcm', error.message, notification.uid);

            if (attempt < this.maxRetries) {
                // Wait before retry
                await new Promise(resolve => setTimeout(resolve, this.retryDelays[attempt]));
                
                // Retry with exponential backoff
                return this.sendWithRetry(notification, attempt + 1);
            } else {
                // All retries exhausted
                await this.handleFinalFailure(notification, error);
            }
        }
    }

    private async handleFinalFailure(notification: PushNotificationData, error: Error): Promise<void> {
        // Log persistent failure
        console.error('Push notification permanently failed:', {
            userId: notification.uid,
            messageId: notification.mid,
            error: error.message
        });

        // Check if device token is invalid
        if (this.isInvalidTokenError(error)) {
            await this.removeInvalidDeviceToken(notification.uid, error);
        }

        // Fallback to email notification if configured
        if (await this.shouldFallbackToEmail(notification.uid)) {
            await this.sendEmailFallback(notification);
        }
    }

    private isInvalidTokenError(error: Error): boolean {
        const invalidTokenErrors = [
            'InvalidRegistration',
            'NotRegistered',
            'InvalidApnsCredentials',
            'BadDeviceToken'
        ];
        
        return invalidTokenErrors.some(errorType => 
            error.message.includes(errorType)
        );
    }

    private async removeInvalidDeviceToken(userId: string, error: Error): Promise<void> {
        // Remove invalid device token from database
        await UserDevices.removeInvalidToken(userId, error.message);
    }
}
```

---

## 🚀 **Integration Examples**

### **1. Custom Push Notification Trigger**

```typescript
// Send custom push notification
export const sendCustomPushNotification = async (
    userId: string,
    title: string,
    message: string,
    customData: Record<string, any> = {}
): Promise<void> => {
    
    // Check if user has push notifications enabled
    const userPreferences = await getUserNotificationPreference(userId, 'mobile');
    if (userPreferences?.value === 'nothing') {
        return; // User disabled push notifications
    }

    // Create custom notification data
    const notificationData: PushNotificationData = {
        rid: 'custom',
        uid: userId,
        mid: Random.id(),
        roomName: title,
        username: 'System',
        message: message,
        payload: {
            type: 'custom',
            ...customData
        },
        badge: 1,
        category: 'SYSTEM'
    };

    // Send notification
    await PushNotification.send(notificationData);
};

// Usage example
await sendCustomPushNotification(
    'user123',
    'Maintenance Notice',
    'The system will be under maintenance in 10 minutes.',
    {
        maintenanceStart: '2024-01-15T02:00:00Z',
        estimatedDuration: '2 hours'
    }
);
```

### **2. Notification Preference Management UI**

```typescript
// Client-side notification preference management
export const updateNotificationPreference = async (
    roomId: string,
    setting: NotificationFieldType,
    value: string
): Promise<void> => {
    
    try {
        const result = await sdk.call('saveNotificationSettings', roomId, setting, value);
        
        if (result) {
            // Update local state
            dispatchToastMessage({
                type: 'success',
                message: 'Notification preferences updated'
            });
            
            // Refresh subscription data
            await refreshSubscriptionData(roomId);
        }
    } catch (error) {
        dispatchToastMessage({
            type: 'error',
            message: 'Failed to update notification preferences'
        });
        
        console.error('Notification preference update failed:', error);
    }
};

// Bulk preference update for multiple rooms
export const updateBulkNotificationPreferences = async (
    roomIds: string[],
    setting: NotificationFieldType,
    value: string
): Promise<void> => {
    
    const results = await Promise.allSettled(
        roomIds.map(roomId => 
            updateNotificationPreference(roomId, setting, value)
        )
    );
    
    const successful = results.filter(result => result.status === 'fulfilled').length;
    const failed = results.filter(result => result.status === 'rejected').length;
    
    if (successful > 0) {
        dispatchToastMessage({
            type: 'success',
            message: `Updated ${successful} room notification preferences`
        });
    }
    
    if (failed > 0) {
        dispatchToastMessage({
            type: 'warning',
            message: `Failed to update ${failed} room preferences`
        });
    }
};
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Smart Scheduling**: AI-powered notification timing based on user behavior
- **Rich Media**: Support for images, videos, and interactive elements in notifications
- **Geofencing**: Location-based notification delivery
- **Biometric Actions**: Fingerprint/Face ID for secure notification actions

### **2. Performance Improvements**
- **Edge Delivery**: CDN-based notification delivery for global reach
- **Predictive Caching**: Pre-cache notifications for faster delivery
- **Bandwidth Optimization**: Compression and delta updates for data efficiency
- **Battery Optimization**: Smart delivery patterns to preserve device battery

### **3. Enhanced Analytics**
- **Delivery Insights**: Detailed analytics on notification performance
- **User Engagement**: Track notification interaction patterns
- **A/B Testing**: Test different notification strategies
- **Real-time Monitoring**: Live dashboards for notification system health

---

*The Push Notifications module ensures reliable, timely delivery of notifications across all platforms, providing users with instant awareness of important messages and events while respecting their preferences and optimizing for performance and battery life.*