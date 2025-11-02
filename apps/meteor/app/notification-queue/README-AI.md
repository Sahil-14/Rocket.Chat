# Notification Queue Module - Asynchronous Notification Processing

## Overview
The `notification-queue/` module provides an asynchronous notification processing system for Rocket.Chat, enabling efficient delivery of push notifications, emails, and other notification types. This module implements a worker-based queue system with intelligent scheduling based on user connection status, batch processing, and error handling for reliable notification delivery.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Notification Queue Class** (`server/NotificationQueue.ts`)
The main notification processing engine that manages the queue and worker processes:

```typescript
// Main notification queue class
class NotificationClass {
    private running = false;                                     // Worker running state flag
    
    private cyclePause = Number(NOTIFICATIONS_WORKER_TIMEOUT);   // Worker cycle pause in milliseconds
    
    private maxBatchSize = Number(NOTIFICATIONS_BATCH_SIZE);     // Maximum notifications per batch
    
    // Schedule delays based on user connection status
    private maxScheduleDelaySeconds: { [key: string]: number } = {
        online: Number(NOTIFICATIONS_SCHEDULE_DELAY_ONLINE),     // 120 seconds for online users
        away: Number(NOTIFICATIONS_SCHEDULE_DELAY_AWAY),          // 0 seconds for away users
        offline: Number(NOTIFICATIONS_SCHEDULE_DELAY_OFFLINE),    // 0 seconds for offline users
    };
```

#### 2. **Environment Configuration**
Configurable parameters for notification processing behavior:

```typescript
// Environment-based configuration
const {
    NOTIFICATIONS_WORKER_TIMEOUT = 2000,                        // Worker timeout in milliseconds
    NOTIFICATIONS_BATCH_SIZE = 100,                             // Maximum batch size for processing
    NOTIFICATIONS_SCHEDULE_DELAY_ONLINE = 120,                  // Delay for online users (seconds)
    NOTIFICATIONS_SCHEDULE_DELAY_AWAY = 0,                      // Delay for away users (seconds)
    NOTIFICATIONS_SCHEDULE_DELAY_OFFLINE = 0,                   // Delay for offline users (seconds)
} = process.env;

// Configuration benefits:
// - Adjustable worker performance
// - Batch size optimization
// - User status-based scheduling
// - Environment-specific tuning
```

## 🔄 Notification Processing Workflow

### **1. Worker Initialization**
The notification worker is started during application startup:

```typescript
// Worker initialization and startup
initWorker(): void {
    this.running = true;                                        // Set worker as running
    this.executeWorkerLater();                                   // Schedule first execution
}

// Application startup integration
Meteor.startup(() => {
    Notification.initWorker();                                   // Initialize notification worker
});

// Worker startup benefits:
// - Automatic notification processing
// - Background queue management
// - Continuous notification delivery
// - System integration
```

### **2. Worker Execution Cycle**
Continuous processing loop with error handling and scheduling:

```typescript
// Worker execution cycle
executeWorkerLater(): void {
    if (!this.running) {                                        // Check if worker should run
        return;
    }
    
    setTimeout(async () => {                                     // Schedule next execution
        try {
            const continueLater = await tracerSpan(              // Performance tracing
                'NotificationWorker',
                {
                    attributes: {
                        workerTime: new Date().toISOString(),     // Worker execution timestamp
                    },
                },
                () => this.worker(),                             // Execute worker logic
            );
            
            if (continueLater) {                                 // Continue if more work available
                this.executeWorkerLater();                        // Schedule next cycle
            }
        } catch (err) {                                          // Error handling
            SystemLogger.error({ msg: 'Error sending notification', err }); // Log errors
            this.executeWorkerLater();                            // Continue despite errors
        }
    }, this.cyclePause);                                        // Wait before next cycle
}

// Worker cycle benefits:
// - Continuous processing
// - Error resilience
// - Performance monitoring
// - Automatic recovery
```

### **3. Notification Processing Logic**
Core notification processing with batch handling and status management:

```typescript
// Main worker processing logic
async worker(counter = 0): Promise<boolean> {
    const notification = await this.getNextNotification();        // Get next notification from queue
    
    if (!notification) {                                         // No notifications available
        return true;                                              // Continue worker
    }
    
    // Flush scheduled notifications for user when processing starts
    const flush = await NotificationQueue.clearScheduleByUserId(notification.uid); // Clear user schedules
    
    // Restart worker if queue was flushed
    if (flush.modifiedCount) {                                   // Check if schedules were cleared
        await NotificationQueue.unsetSendingById(notification._id); // Reset sending status
        return this.worker(counter);                             // Process next notification
    }
    
    try {
        // Process each notification item by type
        for await (const item of notification.items) {            // Iterate through notification items
            switch (item.type) {                                  // Route by notification type
                case 'push':                                      // Push notification
                    await this.push(notification, item);          // Send push notification
                    break;
                case 'email':                                     // Email notification
                    await this.email(item);                       // Send email notification
                    break;
            }
        }
        
        await NotificationQueue.removeById(notification._id);     // Remove processed notification
    } catch (e) {                                                // Error handling
        SystemLogger.error(e);                                   // Log processing errors
        await NotificationQueue.setErrorById(notification._id, e instanceof Error ? e.message : String(e)); // Mark as error
    }
    
    // Check batch size limit
    if (counter >= this.maxBatchSize) {                          // Maximum batch size reached
        return true;                                              // Stop current batch
    }
    
    return this.worker(++counter);                               // Process next notification
}

// Processing benefits:
// - Batch processing efficiency
// - Type-specific routing
// - Error isolation
// - Queue management
```

## 📋 Notification Scheduling System

### **1. Intelligent Scheduling Based on User Status**
Notifications are scheduled based on user connection status:

```typescript
// Notification scheduling with user status awareness
async scheduleItem({
    uid,                                                         // User ID
    rid,                                                         // Room ID
    mid,                                                         // Message ID
    items,                                                       // Notification items
    user,                                                        // User object (optional)
}: {
    uid: string;
    rid: string;
    mid: string;
    items: NotificationItem[];
    user?: Partial<IUser>;
}): Promise<void> {
    // Get user connection status
    const receiver = user || await Users.findOneById<Pick<IUser, 'statusConnection'>>(uid, {
        projection: {
            statusConnection: 1,                                 // Only fetch connection status
        },
    });
    
    if (!receiver) {                                             // User not found
        return;
    }
    
    const { statusConnection = 'offline' } = receiver;           // Default to offline status
    
    let schedule: Date | undefined;                              // Schedule timestamp
    
    const delay = this.maxScheduleDelaySeconds[statusConnection]; // Get delay for user status
    
    if (delay < 0) {                                             // Negative delay means no notification
        return;
    }
    
    if (delay > 0) {                                             // Positive delay means schedule
        schedule = new Date();                                    // Create schedule timestamp
        schedule.setSeconds(schedule.getSeconds() + delay);       // Add delay to current time
    }
    
    // Insert notification into queue
    await NotificationQueue.insertOne({
        uid,                                                     // User ID
        rid,                                                     // Room ID
        mid,                                                     // Message ID
        ts: new Date(),                                          // Current timestamp
        ...(schedule && { schedule }),                           // Schedule if specified
        items,                                                   // Notification items
    });
}

// Scheduling benefits:
// - User status awareness
// - Configurable delays
// - Immediate vs. scheduled delivery
// - Queue optimization
```

### **2. Status-Based Delay Configuration**
Different delays for different user connection states:

```typescript
// Status-based delay configuration
const statusDelays = {
    online: 120,                                                 // 2 minutes for online users
    away: 0,                                                     // Immediate for away users
    offline: 0,                                                  // Immediate for offline users
};

// Delay strategy benefits:
// - Online users: Reduce notification spam
// - Away users: Immediate attention
// - Offline users: No delay needed
// - Configurable behavior
```

## 🔍 Queue Management and Retrieval

### **1. Next Notification Selection**
Intelligent selection of next notification to process:

```typescript
// Get next notification from queue
getNextNotification(): Promise<INotification | null> {
    const expired = new Date();                                  // Create expiration timestamp
    expired.setMinutes(expired.getMinutes() - 5);                // 5 minutes ago
    
    // Find next notification that's ready or expired
    return NotificationQueue.findNextInQueueOrExpired(expired);  // Query with expiration
}

// Selection criteria:
// - Not currently being sent
// - Scheduled time reached or expired
// - No previous errors
// - Oldest first (FIFO)
```

### **2. Queue Flushing and Status Management**
Efficient queue management for user-specific operations:

```typescript
// Clear user schedules when processing starts
const flush = await NotificationQueue.clearScheduleByUserId(notification.uid); // Remove scheduled notifications

// Reset sending status
await NotificationQueue.unsetSendingById(notification._id);       // Clear sending flag

// Error handling
await NotificationQueue.setErrorById(notification._id, errorMessage); // Mark as error

// Queue management benefits:
// - Prevent duplicate processing
// - Status tracking
// - Error isolation
// - User-specific operations
```

## 📱 Notification Type Processing

### **1. Push Notification Processing**
Handles mobile and desktop push notifications:

```typescript
// Push notification processing
async push({ uid, rid, mid }: INotification, item: INotificationItemPush): Promise<void> {
    await PushNotification.send({                                // Send push notification
        rid,                                                     // Room ID
        uid,                                                     // User ID
        mid,                                                     // Message ID
        ...item.data,                                            // Push notification data
    });
}

// Push notification benefits:
// - Mobile app integration
// - Desktop notifications
// - Real-time delivery
// - Platform-specific formatting
```

### **2. Email Notification Processing**
Handles email notification delivery:

```typescript
// Email notification processing
async email(item: INotificationItemEmail): Promise<void> {
    return sendEmailFromData(item.data);                         // Send email notification
}

// Email notification benefits:
// - Offline user communication
// - Digest notifications
// - Rich content support
// - Delivery confirmation
```

## 🗄️ Database Integration

### **1. Notification Queue Model**
MongoDB-based queue storage with optimized indexes:

```typescript
// Database indexes for performance
protected modelIndexes(): IndexDescription[] {
    return [
        { key: { uid: 1 } },                                     // User ID index for user-specific queries
        { key: { ts: 1 }, expireAfterSeconds: 2 * 60 * 60 },     // Timestamp index with 2-hour TTL
        { key: { schedule: 1 }, sparse: true },                   // Schedule index for scheduled notifications
        { key: { sending: 1 }, sparse: true },                    // Sending status index
        { key: { error: 1 }, sparse: true },                      // Error status index
    ];
}

// Index benefits:
// - Fast user queries
// - Automatic cleanup
// - Schedule optimization
// - Status tracking
```

### **2. Queue Operations**
Efficient database operations for queue management:

```typescript
// Queue operation methods
const queueOperations = {
    // Clear user schedules
    clearScheduleByUserId: (uid: string) => NotificationQueue.clearScheduleByUserId(uid),
    
    // Reset sending status
    unsetSendingById: (_id: string) => NotificationQueue.unsetSendingById(_id),
    
    // Mark as error
    setErrorById: (_id: string, error: any) => NotificationQueue.setErrorById(_id, error),
    
    // Remove processed notification
    removeById: (_id: string) => NotificationQueue.removeById(_id),
    
    // Clear user queue
    clearQueueByUserId: (uid: string) => NotificationQueue.clearQueueByUserId(uid),
};

// Operation benefits:
// - Atomic updates
// - Status management
// - Error handling
// - Queue cleanup
```

## 🔧 Integration Points

### **1. Message Notification Integration**
Integration with the message notification system:

```typescript
// Integration with sendNotificationsOnMessage
import { Notification } from '../../../notification-queue/server/NotificationQueue';

// Schedule notifications for messages
await Notification.scheduleItem({
    uid: subscription.u._id,                                     // User ID
    rid: subscription.rid,                                       // Room ID
    mid: message._id,                                            // Message ID
    items: notificationItems,                                    // Notification items
    user: receiver,                                              // User object
});

// Integration benefits:
// - Automatic notification scheduling
// - Message-driven notifications
// - User preference handling
// - Real-time integration
```

### **2. Thread and Read Receipt Integration**
Integration with thread management and read receipts:

```typescript
// Thread notification integration
import { NotificationQueue } from '@rocket.chat/models';

// Clear user notifications when reading messages
await NotificationQueue.clearQueueByUserId(userId);               // Clear user queue

// Integration benefits:
// - Read receipt synchronization
// - Thread notification management
// - User activity tracking
// - Queue optimization
```

## 📊 Performance and Monitoring

### **1. Performance Tracing**
Built-in performance monitoring with tracing:

```typescript
// Performance tracing with tracerSpan
const continueLater = await tracerSpan(
    'NotificationWorker',                                        // Span name for identification
    {
        attributes: {
            workerTime: new Date().toISOString(),                 // Worker execution timestamp
        },
    },
    () => this.worker(),                                         // Worker execution function
);

// Tracing benefits:
// - Performance monitoring
// - Execution time tracking
// - Debug information
// - Performance optimization
```

### **2. Error Handling and Logging**
Comprehensive error handling and logging:

```typescript
// Error handling and logging
try {
    // Process notification items
    for await (const item of notification.items) {
        // Process by type
    }
    
    await NotificationQueue.removeById(notification._id);         // Remove on success
} catch (e) {                                                    // Error handling
    SystemLogger.error(e);                                       // Log error details
    await NotificationQueue.setErrorById(notification._id, e instanceof Error ? e.message : String(e)); // Mark as error
}

// Error handling benefits:
// - Error isolation
// - Detailed logging
// - Queue integrity
// - Recovery mechanisms
```

## ⚙️ Configuration and Tuning

### **1. Environment Variables**
Configurable parameters for different environments:

```typescript
// Environment configuration
const config = {
    NOTIFICATIONS_WORKER_TIMEOUT: 2000,                          // Worker cycle timeout (ms)
    NOTIFICATIONS_BATCH_SIZE: 100,                               // Maximum batch size
    NOTIFICATIONS_SCHEDULE_DELAY_ONLINE: 120,                    // Online user delay (seconds)
    NOTIFICATIONS_SCHEDULE_DELAY_AWAY: 0,                        // Away user delay (seconds)
    NOTIFICATIONS_SCHEDULE_DELAY_OFFLINE: 0,                     // Offline user delay (seconds)
};

// Configuration benefits:
// - Environment-specific tuning
// - Performance optimization
// - User experience customization
// - Scalability control
```

### **2. Performance Tuning**
Optimization strategies for different workloads:

```typescript
// Performance tuning options
const tuningOptions = {
    workerTimeout: 2000,                                         // Adjust worker responsiveness
    batchSize: 100,                                              // Balance memory and throughput
    onlineDelay: 120,                                            // Reduce online user spam
    awayDelay: 0,                                                // Immediate away user attention
    offlineDelay: 0,                                             // No offline user delay
};

// Tuning benefits:
// - Load-based optimization
// - Resource management
// - User experience balance
// - System scalability
```

## 🚀 Usage Examples

### **1. Basic Notification Scheduling**
Schedule a simple notification:

```typescript
// Schedule basic notification
await Notification.scheduleItem({
    uid: 'user123',                                              // Target user ID
    rid: 'room456',                                              // Room ID
    mid: 'message789',                                           // Message ID
    items: [                                                     // Notification items
        {
            type: 'push',                                        // Push notification
            data: {                                              // Push data
                title: 'New Message',                            // Notification title
                body: 'You have a new message',                  // Notification body
                badge: 1,                                        // Badge count
            },
        },
        {
            type: 'email',                                       // Email notification
            data: {                                              // Email data
                to: 'user@example.com',                          // Recipient email
                subject: 'New Message',                          // Email subject
                html: '<p>You have a new message</p>',           // Email content
            },
        },
    ],
});

// Usage benefits:
// - Simple API
// - Multiple notification types
// - Automatic scheduling
// - User status awareness
```

### **2. Advanced Notification with User Object**
Schedule notification with user context:

```typescript
// Schedule notification with user context
const user = await Users.findOneById('user123', {
    projection: { statusConnection: 1 },                         // Get user status
});

await Notification.scheduleItem({
    uid: 'user123',                                              // User ID
    rid: 'room456',                                              // Room ID
    mid: 'message789',                                           // Message ID
    items: notificationItems,                                    // Notification items
    user,                                                        // User object for status
});

// Advanced usage benefits:
// - User status optimization
// - Reduced database queries
// - Performance improvement
// - Context awareness
```

## 🔍 Troubleshooting

### **1. Common Issues**

#### **Worker Not Starting**
```typescript
// Debug worker startup
console.log('Worker status:', Notification.running);              // Check running state
console.log('Environment config:', {
    timeout: process.env.NOTIFICATIONS_WORKER_TIMEOUT,
    batchSize: process.env.NOTIFICATIONS_BATCH_SIZE,
});

// Common solutions:
// - Check Meteor startup sequence
// - Verify environment variables
// - Review startup logs
// - Ensure database connectivity
```

#### **Notifications Not Processing**
```typescript
// Debug notification processing
const nextNotification = await Notification.getNextNotification(); // Get next notification
console.log('Next notification:', nextNotification);              // Log notification details

// Common solutions:
// - Check queue content
// - Verify user status
// - Review scheduling logic
// - Check error logs
```

### **2. Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug logging configuration
const debugConfig = {
    workerCycles: true,                                          // Log worker cycles
    notificationProcessing: true,                                 // Log notification processing
    scheduling: true,                                            // Log scheduling decisions
    errors: true,                                                // Log all errors
};

// Debug benefits:
// - Detailed execution flow
// - Performance analysis
// - Error diagnosis
// - Queue monitoring
```

## 📖 API Reference

### **Core Methods**
- `initWorker()`: Start the notification worker
- `stopWorker()`: Stop the notification worker
- `scheduleItem()`: Schedule a notification for delivery
- `worker()`: Process notifications from the queue

### **Configuration Options**
- `NOTIFICATIONS_WORKER_TIMEOUT`: Worker cycle timeout
- `NOTIFICATIONS_BATCH_SIZE`: Maximum batch size
- `NOTIFICATIONS_SCHEDULE_DELAY_ONLINE`: Online user delay
- `NOTIFICATIONS_SCHEDULE_DELAY_AWAY`: Away user delay
- `NOTIFICATIONS_SCHEDULE_DELAY_OFFLINE`: Offline user delay

### **Notification Types**
- **Push**: Mobile and desktop push notifications
- **Email**: Email notifications with rich content

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced scheduling**: Cron-based scheduling and recurring notifications
- **Priority queuing**: Priority-based notification processing
- **Rate limiting**: User and system-level rate limiting
- **Analytics**: Comprehensive notification delivery analytics

### **Integration Improvements**
- **Webhook support**: External service integration
- **Template system**: Dynamic notification templates
- **Multi-language**: Internationalized notification content
- **A/B testing**: Notification delivery optimization

---

*The Notification Queue module provides a robust, scalable, and intelligent notification processing system for Rocket.Chat, enabling efficient delivery of various notification types with user status awareness, batch processing, and comprehensive error handling.* 