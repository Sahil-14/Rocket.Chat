# Push Notification Infrastructure Documentation

## Overview

The **Push Notification Infrastructure** in Rocket.Chat delivers **real-time mobile notifications** to iOS and Android devices through Apple Push Notification service (APNs) and Firebase Cloud Messaging (FCM). This system ensures users stay connected with **instant message alerts**, **badge updates**, and **rich notification content** even when the app is not actively in use.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Push Notification Architecture                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   Message       │───►│   Push Service  │───►│   Device        │     │
│  │   Events        │    │   Processing    │    │   Delivery      │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • New Messages  │    │ • Token         │    │ • APNs (iOS)    │     │
│  │ • Mentions      │    │   Management    │    │ • FCM (Android) │     │
│  │ • Direct        │    │ • Payload       │    │ • Badge Updates │     │
│  │   Messages      │    │   Formation     │    │ • Sound Alerts  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Gateway Services      │                         │
│                    │ • Native Push APIs      │                         │
│                    │ • Custom Gateway        │                         │
│                    │ • Retry Logic           │                         │
│                    │ • Delivery Tracking     │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
push/
└── server/                        # Server-side push notification system
    ├── push.ts                    # Main Push class and orchestration
    ├── apn.ts                     # Apple Push Notifications (iOS)
    ├── fcm.ts                     # Firebase Cloud Messaging (Android)
    ├── definition.ts              # TypeScript interfaces and types
    ├── logger.ts                  # Push-specific logging
    └── startup.ts                 # Push system initialization
```

## 🎯 Core Functionality

### 1. **Push Notification Engine**

The central Push class manages the entire notification delivery pipeline:

#### **Main Push Service Class:**

```typescript
// Central push notification service that handles all platforms
class PushClass {
    options: PushOptions = {
        uniqueId: '', // Unique identifier for this Rocket.Chat instance
    };

    isConfigured = false; // Flag to prevent multiple configuration calls

    // Configure the push service with platform-specific settings
    public configure(options: PushOptions): void {
        this.options = {
            sendTimeout: 60000, // Default timeout for notification delivery (60 seconds)
            ...options,
        };

        // Prevent multiple configuration calls which could cause issues
        if (this.isConfigured) {
            throw new Error('Configure should not be called more than once!');
        }

        this.isConfigured = true;
        logger.debug('Push service configured', this.options);

        // Initialize Apple Push Notifications if credentials provided
        if (this.options.apn) {
            initAPN({ 
                options: this.options as RequiredField<PushOptions, 'apn'>, 
                absoluteUrl: Meteor.absoluteUrl() 
            });
        }
    }

    // Main method to send push notifications to a user
    public async send(options: IPushNotificationConfig) {
        // Create notification object with all required fields
        const notification: PendingPushNotification = {
            createdAt: new Date(),
            createdBy: '<SERVER>', // Indicates server-generated notification
            sent: false,
            sending: 0,

            // Extract core notification fields using safe property picking
            ...pick(options, 'from', 'title', 'text', 'userId', 'payload', 'badge', 'sound', 'notId', 'priority'),

            // Add iOS-specific configuration if provided
            ...(this.hasApnOptions(options)
                ? {
                        apn: {
                            ...pick(options.apn, 'category'), // iOS notification category
                        },
                    }
                : {}),
            
            // Add Android-specific configuration if provided
            ...(this.hasGcmOptions(options)
                ? {
                        gcm: {
                            ...pick(options.gcm, 'image', 'style'), // Android notification styling
                        },
                    }
                : {}),
        };

        // Validate notification data before sending
        this._validateDocument(notification);

        try {
            // Send the notification through the delivery pipeline
            await this.sendNotification(notification);
        } catch (error: any) {
            logger.debug(`Could not send notification to user "${notification.userId}", Error: ${error.message}`);
            logger.debug(error.stack);
        }
    }

    // Internal notification delivery method
    private async sendNotification(notification: PendingPushNotification): Promise<{ apn: string[]; gcm: string[] }> {
        logger.debug('Sending notification', notification);

        const countApn: string[] = []; // Track iOS deliveries
        const countGcm: string[] = []; // Track Android deliveries

        // Validate notification content before processing
        if (notification.from !== String(notification.from)) {
            throw new Error('Push.send: option "from" not a string');
        }
        if (notification.title !== String(notification.title)) {
            throw new Error('Push.send: option "title" not a string');
        }
        if (notification.text !== String(notification.text)) {
            throw new Error('Push.send: option "text" not a string');
        }

        logger.debug(`send message "${notification.title}" to userId`, notification.userId);

        // Query for user's registered device tokens (both iOS and Android)
        const query = {
            userId: notification.userId,
            $or: [
                { 'token.apn': { $exists: true } }, // iOS devices
                { 'token.gcm': { $exists: true } }  // Android devices
            ],
        };

        const appTokens = AppsTokens.find(query);

        // Send notification to each registered device
        for await (const app of appTokens) {
            logger.debug('send to token', app.token);

            // Choose delivery method based on configuration
            if (this.shouldUseGateway()) {
                // Use custom gateway service for delivery
                await this.sendNotificationGateway(app, notification, countApn, countGcm);
                continue;
            }

            // Use native platform APIs for delivery
            await this.sendNotificationNative(app, notification, countApn, countGcm);
        }

        // Log delivery statistics if debug logging enabled
        if (settings.get('Log_Level') === '2') {
            logger.debug(`Sent ${countApn.length} APNs and ${countGcm.length} GCMs`);
        }

        return { apn: countApn, gcm: countGcm };
    }

    // Helper methods to check if platform-specific options are provided
    private hasApnOptions(options: IPushNotificationConfig): options is RequiredField<IPushNotificationConfig, 'apn'> {
        return Match.test(options.apn, Object);
    }

    private hasGcmOptions(options: IPushNotificationConfig): options is RequiredField<IPushNotificationConfig, 'gcm'> {
        return Match.test(options.gcm, Object);
    }
}

// Export singleton instance for global use
export const Push = new PushClass();
```

### 2. **Apple Push Notifications (iOS)**

Handles delivery to iOS devices through Apple's APNs service:

#### **APN Implementation:**

```typescript
// Send push notification to iOS devices using Apple Push Notification service
export const sendAPN = ({
    userToken,
    notification,
    _removeToken,
}: {
    userToken: string; // Device-specific push token from iOS
    notification: PendingPushNotification & { topic: string }; // Notification with app bundle ID
    _removeToken: (token: IAppsTokens['token']) => void; // Callback to remove invalid tokens
}) => {
    // Ensure APN connection is initialized before sending
    if (!apnConnection) {
        throw new Error('Apn Connection not initialized.');
    }

    // Set notification priority (10 = immediate, 5 = power-efficient)
    const priority = notification.priority || notification.priority === 0 ? notification.priority : 10;

    // Create APNs notification object
    const note = new apn.Notification();

    // Configure notification expiration (1 hour from now)
    note.expiry = Math.floor(Date.now() / 1000) + 3600;
    
    // Set badge count if provided (number on app icon)
    if (notification.badge !== undefined) {
        note.badge = notification.badge;
    }

    // Set custom sound if provided
    if (notification.sound !== undefined) {
        note.sound = notification.sound;
    }

    // Enable background processing if requested
    if (notification.contentAvailable != null) {
        note.setContentAvailable(notification.contentAvailable);
    }

    // Set iOS notification category for custom actions
    // This enables interactive notifications with buttons
    note.category = notification.apn?.category;

    // Set the main notification content
    note.body = notification.text;
    note.title = notification.title;

    // Set thread identifier for grouping related notifications
    if (notification.notId != null) {
        note.threadId = String(notification.notId);
    }

    // Add custom payload data for app processing
    note.payload = notification.payload ? { ejson: EJSON.stringify(notification.payload) } : {};
    note.payload.messageFrom = notification.from;
    note.priority = priority;

    // Set the app bundle identifier (topic) for routing
    note.topic = notification.topic;

    // Send notification to Apple's servers
    logger.debug('sendAPN', note);
    
    // The actual sending is handled by the APNs connection
    apnConnection.send(note, userToken).then((response) => {
        // Process APNs response for delivery status
        if (response.failed && response.failed.length > 0) {
            logger.error('APNs delivery failed:', response.failed);
            
            // Remove invalid tokens to prevent future failures
            response.failed.forEach((failure) => {
                if (failure.error && failure.error.code === 'InvalidToken') {
                    _removeToken({ apn: userToken });
                }
            });
        }
    }).catch((error) => {
        logger.error('APNs send error:', error);
    });
};
```

### 3. **Firebase Cloud Messaging (Android)**

Manages push notifications for Android devices through Google's FCM service:

#### **FCM Implementation:**

```typescript
// Prepare FCM message format from notification data
function getFCMMessagesFromPushData(
    userTokens: string[], 
    notification: PendingPushNotification
): { message: FCMMessage }[] {
    // Build base FCM message structure
    const message: FCMMessage = {
        // Android-specific notification payload
        android: {
            priority: 'high', // Ensure immediate delivery
            notification: {
                title: notification.title,
                body: notification.text,
                // Set custom icon and color for brand consistency
                icon: 'notification_icon',
                color: '#1d74f5',
                // Configure notification behavior
                click_action: 'FLUTTER_NOTIFICATION_CLICK',
                channel_id: 'messages', // Android notification channel
            },
            // Add custom data payload
            data: {
                messageFrom: notification.from,
                notificationType: 'message',
                // Include custom payload if provided
                ...(notification.payload && { 
                    payload: JSON.stringify(notification.payload) 
                }),
            },
        },
        
        // Cross-platform notification structure
        notification: {
            title: notification.title,
            body: notification.text,
        },
        
        // Configure notification priority and TTL
        priority: notification.priority === 5 ? 'normal' : 'high',
        ttl: '2419200s', // 28 days time-to-live
    };

    // Add Android-specific styling if provided
    if (notification.gcm?.style) {
        message.android!.notification!.style = notification.gcm.style;
    }

    // Add rich media image if provided
    if (notification.gcm?.image) {
        message.android!.notification!.image = notification.gcm.image;
    }

    // Create individual messages for each device token
    return userTokens.map((token) => ({ 
        message: { ...message, token } 
    }));
}

// Send FCM notifications to Android devices
export const sendFCM = function ({ 
    userTokens, 
    notification, 
    _removeToken, 
    options 
}: NativeNotificationParameters): void {
    // Normalize tokens to array format
    const tokens = typeof userTokens === 'string' ? [userTokens] : userTokens;
    
    if (!tokens.length) {
        logger.log('sendFCM no push tokens found');
        return;
    }

    logger.debug('sendFCM', tokens, notification);

    // Convert notification to FCM message format
    const messages = getFCMMessagesFromPushData(tokens, notification);
    
    // Prepare HTTP headers for FCM API
    const headers = {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${options.gcm.apiKey}`, // FCM server key
        'access_token_auth': true,
    } as Record<string, any>;

    // Validate project configuration
    if (!options.gcm.projectNumber.trim()) {
        logger.error('sendFCM error: GCM project number is missing');
        return;
    }

    // Build FCM API endpoint URL
    const url = `https://fcm.googleapis.com/v1/projects/${options.gcm.projectNumber}/messages:send`;

    // Send notification to each device
    for (const fcmRequest of messages) {
        logger.debug('sendFCM message', fcmRequest);

        // Create token removal callback for failed deliveries
        const removeToken = () => {
            const { token } = fcmRequest.message;
            token && _removeToken({ gcm: token });
        };

        // Send HTTP request to FCM with retry logic
        const response = fetchWithRetry(url, removeToken, { 
            method: 'POST', 
            headers, 
            body: JSON.stringify(fcmRequest) 
        });

        // Handle response asynchronously
        response.catch((err) => {
            logger.error('sendFCM error', err);
        });
    }
};

// HTTP request with automatic retry for failed deliveries
async function fetchWithRetry(
    url: string, 
    removeToken: () => void, 
    options: RequestInit,
    maxRetries: number = 3
): Promise<Response> {
    for (let attempt = 0; attempt < maxRetries; attempt++) {
        try {
            const response = await fetch(url, options);
            
            // Handle specific FCM error responses
            if (!response.ok) {
                const errorData = await response.text();
                
                // Remove invalid tokens to prevent future failures
                if (response.status === 404 || response.status === 410) {
                    removeToken();
                }
                
                throw new Error(`FCM request failed: ${response.status} ${errorData}`);
            }
            
            return response;
            
        } catch (error) {
            logger.warn(`FCM attempt ${attempt + 1} failed:`, error);
            
            // Don't retry on authentication errors
            if (error.message.includes('401') || error.message.includes('403')) {
                throw error;
            }
            
            // Wait before retrying (exponential backoff)
            if (attempt < maxRetries - 1) {
                await new Promise(resolve => setTimeout(resolve, Math.pow(2, attempt) * 1000));
            }
        }
    }
    
    throw new Error('FCM request failed after all retries');
}
```

### 4. **Device Token Management**

Manages registration and lifecycle of device push tokens:

#### **Token Registration System:**

```typescript
// Device token management for push notifications
class DeviceTokenManager {
    // Register a new device token for push notifications
    async registerToken(userId: string, tokenData: {
        token: string;
        type: 'apn' | 'gcm';
        appName: string;
        deviceId: string;
    }): Promise<void> {
        const { token, type, appName, deviceId } = tokenData;

        // Validate token format based on platform
        if (!this.isValidToken(token, type)) {
            throw new Error(`Invalid ${type} token format`);
        }

        // Check if token already exists to prevent duplicates
        const existingToken = await AppsTokens.findOne({
            [`token.${type}`]: token,
        });

        if (existingToken) {
            // Update existing token with new user if different
            if (existingToken.userId !== userId) {
                await AppsTokens.updateOne(
                    { _id: existingToken._id },
                    { 
                        $set: { 
                            userId,
                            updatedAt: new Date(),
                        } 
                    }
                );
            }
            return;
        }

        // Create new token record
        const tokenRecord = {
            userId,
            appName,
            deviceId,
            token: {
                [type]: token,
            },
            createdAt: new Date(),
            updatedAt: new Date(),
            enabled: true,
        };

        await AppsTokens.insertOne(tokenRecord);
        logger.info(`Registered ${type} token for user ${userId}`);
    }

    // Remove invalid or expired tokens
    async removeToken(tokenData: { 
        apn?: string; 
        gcm?: string; 
    }): Promise<void> {
        const query: any = {};

        // Build query for token removal
        if (tokenData.apn) {
            query['token.apn'] = tokenData.apn;
        }
        if (tokenData.gcm) {
            query['token.gcm'] = tokenData.gcm;
        }

        // Remove the token from database
        const result = await AppsTokens.deleteOne(query);
        
        if (result.deletedCount > 0) {
            logger.info('Removed invalid push token', tokenData);
        }
    }

    // Validate token format for each platform
    private isValidToken(token: string, type: 'apn' | 'gcm'): boolean {
        if (!token || typeof token !== 'string') {
            return false;
        }

        switch (type) {
            case 'apn':
                // iOS tokens are 64-character hex strings
                return /^[a-f0-9]{64}$/i.test(token);
            case 'gcm':
                // FCM tokens are variable length alphanumeric with special chars
                return /^[A-Za-z0-9:_-]+$/.test(token) && token.length > 10;
            default:
                return false;
        }
    }

    // Clean up old and invalid tokens periodically
    async cleanupTokens(): Promise<void> {
        const cutoffDate = new Date(Date.now() - 90 * 24 * 60 * 60 * 1000); // 90 days ago

        // Remove tokens that haven't been updated in 90 days
        const result = await AppsTokens.deleteMany({
            updatedAt: { $lt: cutoffDate },
        });

        if (result.deletedCount > 0) {
            logger.info(`Cleaned up ${result.deletedCount} old push tokens`);
        }
    }
}

// Global token manager instance
export const deviceTokenManager = new DeviceTokenManager();
```

## 🔄 Push Notification Workflow

### 1. **Message-to-Push Flow**

```
New Message Created in Rocket.Chat
                ↓
        Check if User Should Receive Push
                ↓
        Build Notification Content
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Notification Processing:                       │
    │  1. Validate user's push preferences            │
    │  2. Check user's online status                  │
    │  3. Determine notification content              │
    │  4. Query user's device tokens                  │
    │  5. Format platform-specific payloads          │
    │  6. Send to APNs/FCM                           │
    │  7. Handle delivery responses                   │
    │  8. Update badge counts                         │
    └─────────────────────────────────────────────────┘
                ↓
        Push Notification Delivered to Device
```

### 2. **Token Registration Flow**

```
Mobile App Starts Up
                ↓
        Request Push Permission from OS
                ↓
        Receive Device Token from Platform
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Token Registration:                            │
    │  1. App receives token from iOS/Android         │
    │  2. Validate token format                       │
    │  3. Send token to Rocket.Chat server            │
    │  4. Store token with user association           │
    │  5. Remove any duplicate tokens                 │
    │  6. Enable push notifications                   │
    └─────────────────────────────────────────────────┘
                ↓
        Device Ready to Receive Push Notifications
```

## 🎨 Configuration Management

### 1. **Push Configuration Interface**

```typescript
// Configuration interface for push notification setup
interface PushConfigurationManager {
    // Configure Apple Push Notifications
    configureAPN(config: {
        certPath: string;        // Path to APNs certificate file
        keyPath: string;         // Path to APNs private key file
        passphrase: string;      // Certificate passphrase
        production: boolean;     // Use production APNs servers
        bundleId: string;        // iOS app bundle identifier
    }): Promise<void>;

    // Configure Firebase Cloud Messaging
    configureFCM(config: {
        serverKey: string;       // FCM server key from Firebase console
        projectNumber: string;   // Firebase project number
        senderId: string;        // FCM sender ID
    }): Promise<void>;

    // Test push configuration
    testConfiguration(userId: string): Promise<{
        apn: { success: boolean; error?: string };
        fcm: { success: boolean; error?: string };
    }>;
}

// Implementation of configuration management
class PushConfigManager implements PushConfigurationManager {
    async configureAPN(config: {
        certPath: string;
        keyPath: string;
        passphrase: string;
        production: boolean;
        bundleId: string;
    }): Promise<void> {
        try {
            // Validate certificate files exist and are readable
            await this.validateCertificateFiles(config.certPath, config.keyPath);

            // Configure push service with APN settings
            Push.configure({
                apn: {
                    cert: config.certPath,
                    key: config.keyPath,
                    passphrase: config.passphrase,
                    gateway: config.production 
                        ? 'gateway.push.apple.com' 
                        : 'gateway.sandbox.push.apple.com',
                },
                production: config.production,
            });

            // Save configuration to settings
            await settings.updateById('Push_apn_cert', config.certPath);
            await settings.updateById('Push_apn_key', config.keyPath);
            await settings.updateById('Push_production', config.production);

            logger.info('APN configuration updated successfully');

        } catch (error) {
            logger.error('Failed to configure APN:', error);
            throw new Error('APN configuration failed: ' + error.message);
        }
    }

    async configureFCM(config: {
        serverKey: string;
        projectNumber: string;
        senderId: string;
    }): Promise<void> {
        try {
            // Validate FCM credentials by making a test request
            await this.validateFCMCredentials(config);

            // Configure push service with FCM settings
            Push.configure({
                gcm: {
                    apiKey: config.serverKey,
                    projectNumber: config.projectNumber,
                },
            });

            // Save configuration to settings
            await settings.updateById('Push_gcm_api_key', config.serverKey);
            await settings.updateById('Push_gcm_project_number', config.projectNumber);

            logger.info('FCM configuration updated successfully');

        } catch (error) {
            logger.error('Failed to configure FCM:', error);
            throw new Error('FCM configuration failed: ' + error.message);
        }
    }

    // Helper method to validate certificate files
    private async validateCertificateFiles(certPath: string, keyPath: string): Promise<void> {
        const fs = require('fs').promises;

        try {
            await fs.access(certPath, fs.constants.R_OK);
            await fs.access(keyPath, fs.constants.R_OK);
        } catch (error) {
            throw new Error('Certificate files not found or not readable');
        }
    }

    // Helper method to validate FCM credentials
    private async validateFCMCredentials(config: {
        serverKey: string;
        projectNumber: string;
    }): Promise<void> {
        // Make a test request to FCM to validate credentials
        const testUrl = `https://fcm.googleapis.com/v1/projects/${config.projectNumber}/messages:send`;
        
        try {
            const response = await fetch(testUrl, {
                method: 'POST',
                headers: {
                    'Authorization': `Bearer ${config.serverKey}`,
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify({
                    message: {
                        token: 'test-token', // This will fail but validates auth
                        notification: {
                            title: 'Test',
                            body: 'Test',
                        },
                    },
                }),
            });

            // We expect a 400 error with invalid token, which means auth worked
            if (response.status === 401 || response.status === 403) {
                throw new Error('Invalid FCM server key');
            }

        } catch (error) {
            if (error.message.includes('Invalid FCM server key')) {
                throw error;
            }
            // Other errors (like network) are acceptable for validation
        }
    }
}

// Global configuration manager
export const pushConfigManager = new PushConfigManager();
```

## ⚡ Performance & Reliability Features

### 1. **Delivery Retry Logic**

```typescript
// Robust retry system for failed push deliveries
class PushDeliveryManager {
    private readonly maxRetries = 3;
    private readonly retryDelays = [1000, 5000, 15000]; // 1s, 5s, 15s

    // Send notification with automatic retry on failure
    async sendWithRetry(
        notification: PendingPushNotification,
        deviceToken: string,
        platform: 'apn' | 'fcm'
    ): Promise<boolean> {
        for (let attempt = 0; attempt < this.maxRetries; attempt++) {
            try {
                // Attempt to send notification
                const success = await this.attemptSend(notification, deviceToken, platform);
                
                if (success) {
                    // Log successful delivery
                    logger.debug(`Push delivered successfully on attempt ${attempt + 1}`);
                    return true;
                }

            } catch (error) {
                logger.warn(`Push attempt ${attempt + 1} failed:`, error.message);

                // Don't retry on certain permanent failures
                if (this.isPermanentFailure(error)) {
                    logger.error('Permanent failure, not retrying:', error.message);
                    return false;
                }

                // Wait before retrying if not the last attempt
                if (attempt < this.maxRetries - 1) {
                    await this.delay(this.retryDelays[attempt]);
                }
            }
        }

        logger.error(`Push delivery failed after ${this.maxRetries} attempts`);
        return false;
    }

    // Attempt single notification send
    private async attemptSend(
        notification: PendingPushNotification,
        deviceToken: string,
        platform: 'apn' | 'fcm'
    ): Promise<boolean> {
        switch (platform) {
            case 'apn':
                return this.sendAPN(notification, deviceToken);
            case 'fcm':
                return this.sendFCM(notification, deviceToken);
            default:
                throw new Error(`Unsupported platform: ${platform}`);
        }
    }

    // Check if error indicates permanent failure (don't retry)
    private isPermanentFailure(error: any): boolean {
        const permanentErrors = [
            'InvalidToken',      // Token is invalid
            'BadDeviceToken',    // Malformed token
            'Unregistered',      // App uninstalled
            'InvalidRegistration', // FCM registration issue
        ];

        return permanentErrors.some(errorType => 
            error.message.includes(errorType) || error.code === errorType
        );
    }

    // Utility method for delays
    private delay(ms: number): Promise<void> {
        return new Promise(resolve => setTimeout(resolve, ms));
    }
}
```

### 2. **Batch Processing System**

```typescript
// Efficient batch processing for high-volume push notifications
class PushBatchProcessor {
    private batchSize = 100;      // Process 100 notifications at once
    private batchDelay = 1000;    // 1 second between batches
    private pendingQueue: PendingPushNotification[] = [];

    // Add notification to processing queue
    queueNotification(notification: PendingPushNotification): void {
        this.pendingQueue.push(notification);
        
        // Start processing if queue reaches batch size
        if (this.pendingQueue.length >= this.batchSize) {
            this.processBatch();
        }
    }

    // Process a batch of notifications
    private async processBatch(): Promise<void> {
        if (this.pendingQueue.length === 0) {
            return;
        }

        // Extract batch from queue
        const batch = this.pendingQueue.splice(0, this.batchSize);
        logger.debug(`Processing push batch of ${batch.length} notifications`);

        // Group notifications by user to optimize token lookups
        const notificationsByUser = this.groupByUser(batch);

        // Process each user's notifications
        const batchPromises = Object.entries(notificationsByUser).map(
            ([userId, notifications]) => this.processUserNotifications(userId, notifications)
        );

        try {
            // Wait for all batch operations to complete
            await Promise.all(batchPromises);
            logger.debug('Push batch processing completed successfully');

        } catch (error) {
            logger.error('Batch processing failed:', error);
        }

        // Add delay between batches to prevent rate limiting
        if (this.pendingQueue.length > 0) {
            setTimeout(() => this.processBatch(), this.batchDelay);
        }
    }

    // Group notifications by user ID for efficient processing
    private groupByUser(notifications: PendingPushNotification[]): Record<string, PendingPushNotification[]> {
        return notifications.reduce((groups, notification) => {
            const userId = notification.userId;
            if (!groups[userId]) {
                groups[userId] = [];
            }
            groups[userId].push(notification);
            return groups;
        }, {} as Record<string, PendingPushNotification[]>);
    }

    // Process all notifications for a specific user
    private async processUserNotifications(
        userId: string, 
        notifications: PendingPushNotification[]
    ): Promise<void> {
        // Get all device tokens for this user once
        const userTokens = await AppsTokens.find({
            userId: userId,
            $or: [
                { 'token.apn': { $exists: true } },
                { 'token.gcm': { $exists: true } }
            ],
        }).toArray();

        if (userTokens.length === 0) {
            logger.debug(`No push tokens found for user ${userId}`);
            return;
        }

        // Send each notification to all user's devices
        for (const notification of notifications) {
            const sendPromises = userTokens.map(tokenDoc => 
                this.sendToDevice(notification, tokenDoc)
            );

            await Promise.allSettled(sendPromises);
        }
    }

    // Send notification to a specific device
    private async sendToDevice(
        notification: PendingPushNotification,
        tokenDoc: any
    ): Promise<void> {
        const deliveryPromises = [];

        // Send to iOS if token exists
        if (tokenDoc.token.apn) {
            deliveryPromises.push(
                sendAPN({
                    userToken: tokenDoc.token.apn,
                    notification: notification as any,
                    _removeToken: (token) => deviceTokenManager.removeToken(token),
                })
            );
        }

        // Send to Android if token exists
        if (tokenDoc.token.gcm) {
            deliveryPromises.push(
                sendFCM({
                    userTokens: [tokenDoc.token.gcm],
                    notification,
                    _removeToken: (token) => deviceTokenManager.removeToken(token),
                    options: Push.options as any,
                })
            );
        }

        await Promise.allSettled(deliveryPromises);
    }
}

// Global batch processor instance
export const pushBatchProcessor = new PushBatchProcessor();
```

## 📊 Analytics and Monitoring

### 1. **Push Delivery Analytics**

```typescript
// Comprehensive analytics for push notification performance
const PushAnalytics = {
    // Track push notification delivery attempt
    async trackDeliveryAttempt(data: {
        userId: string;
        platform: 'apn' | 'fcm';
        success: boolean;
        errorType?: string;
        deliveryTime?: number;
    }) {
        await Analytics.track('push_delivery_attempt', {
            userId: data.userId,
            platform: data.platform,
            success: data.success,
            errorType: data.errorType,
            deliveryTime: data.deliveryTime,
            timestamp: new Date(),
        });
    },

    // Get push delivery statistics
    async getDeliveryStats(timeRange: { from: Date; to: Date }) {
        const pipeline = [
            {
                $match: {
                    event: 'push_delivery_attempt',
                    timestamp: {
                        $gte: timeRange.from,
                        $lte: timeRange.to,
                    },
                },
            },
            {
                $group: {
                    _id: null,
                    totalAttempts: { $sum: 1 },
                    successfulDeliveries: {
                        $sum: { $cond: ['$success', 1, 0] },
                    },
                    failedDeliveries: {
                        $sum: { $cond: ['$success', 0, 1] },
                    },
                    avgDeliveryTime: { $avg: '$deliveryTime' },
                    platformBreakdown: {
                        $push: {
                            platform: '$platform',
                            success: '$success',
                        },
                    },
                },
            },
        ];

        const result = await Analytics.aggregate(pipeline).toArray();
        return result[0] || {
            totalAttempts: 0,
            successfulDeliveries: 0,
            failedDeliveries: 0,
            avgDeliveryTime: 0,
            platformBreakdown: [],
        };
    },

    // Track token registration and lifecycle
    async trackTokenRegistration(data: {
        userId: string;
        platform: 'apn' | 'fcm';
        action: 'registered' | 'removed' | 'updated';
    }) {
        await Analytics.track('push_token_lifecycle', {
            userId: data.userId,
            platform: data.platform,
            action: data.action,
            timestamp: new Date(),
        });
    },
};
```

## 🔧 Configuration and Settings

### 1. **Push System Settings**

```typescript
// System-wide push notification settings
export const createPushSettings = () =>
    settingsRegistry.addGroup('Push', async function () {
        await this.section('General', async function () {
            await this.add('Push_enable', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Enable push notifications',
            });

            await this.add('Push_production', false, {
                type: 'boolean',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'Use production push servers',
            });

            await this.add('Push_test_push', 'Push to user', {
                type: 'action',
                actionText: 'Send test push',
                enableQuery: { _id: 'Push_enable', value: true },
            });
        });

        await this.section('Apple Push Notifications', async function () {
            await this.add('Push_apn_cert', '', {
                type: 'string',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'APN certificate path',
            });

            await this.add('Push_apn_key', '', {
                type: 'string',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'APN private key path',
            });

            await this.add('Push_apn_passphrase', '', {
                type: 'password',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'APN certificate passphrase',
            });
        });

        await this.section('Firebase Cloud Messaging', async function () {
            await this.add('Push_gcm_api_key', '', {
                type: 'password',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'FCM server key',
            });

            await this.add('Push_gcm_project_number', '', {
                type: 'string',
                public: false,
                enableQuery: { _id: 'Push_enable', value: true },
                i18nDescription: 'FCM project number',
            });
        });
    });
```

## 📚 API Reference

### **TypeScript Interfaces**

```typescript
// Core push notification interfaces
interface PushOptions {
    sendTimeout?: number;          // Timeout for push delivery
    production?: boolean;          // Use production servers
    apn?: {                       // iOS configuration
        passphrase: string;
        key: string;
        cert: string;
        gateway?: string;
    };
    gcm?: {                       // Android configuration
        apiKey: string;
        projectNumber: string;
    };
    uniqueId: string;             // Instance identifier
}

interface IPushNotificationConfig {
    from: string;                 // Sender identifier
    title: string;                // Notification title
    text: string;                 // Notification body
    userId: string;               // Target user
    badge?: number;               // Badge count
    sound?: string;               // Sound file
    payload?: Record<string, any>; // Custom data
    apn?: {                       // iOS-specific options
        category?: string;
    };
    gcm?: {                       // Android-specific options
        style?: string;
        image?: string;
    };
}
```

### **Main API Methods**

```typescript
// Push service API methods
interface PushAPI {
    // Configure push service
    configure(options: PushOptions): void;

    // Send push notification
    send(options: IPushNotificationConfig): Promise<void>;

    // Register device token
    registerToken(userId: string, tokenData: {
        token: string;
        type: 'apn' | 'gcm';
        appName: string;
    }): Promise<void>;

    // Test push configuration
    testPush(userId: string): Promise<boolean>;
}
```

## 🔗 Integration Points

### **With User Preferences**
- User-controlled push notification settings
- Channel-specific notification preferences
- Do not disturb scheduling and quiet hours

### **With Message System**
- Message event triggers for push notifications
- Rich notification content from message attachments
- Thread and reaction context in notifications

### **With Authentication System**
- User session management for push targeting
- Multi-device token management per user
- Secure token registration and validation

### **With Mobile Apps**
- Native mobile app integration for token management
- Deep linking from notifications to specific content
- Background notification processing and app state management

This comprehensive push notification infrastructure ensures reliable, scalable, and feature-rich mobile notifications while maintaining excellent performance and user experience across iOS and Android platforms.