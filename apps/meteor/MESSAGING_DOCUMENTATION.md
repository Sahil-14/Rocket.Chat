# Rocket.Chat Messaging System Documentation

## 💬 Real-time Messaging Overview

Rocket.Chat's messaging system is built on **real-time communication** with support for text messages, file sharing, reactions, threading, and more. The system uses **DDP (Distributed Data Protocol)** for client-server communication and **MongoDB change streams** for real-time updates.

## 🏗️ Messaging Architecture

### **Core Components**
```
Messaging System
├── Client-Side
│   ├── Message Input & Validation
│   ├── E2E Encryption (if enabled)
│   ├── Message Sending Flow
│   └── Real-time Updates
├── Server-Side
│   ├── Message Processing
│   ├── Permission Validation
│   ├── App Engine Integration
│   ├── Database Storage
│   └── Real-time Broadcasting
└── Real-time Infrastructure
    ├── DDP Protocol
    ├── WebSocket Transport
    ├── Streamer System
    └── Database Change Streams
```

## 🔄 Complete Message Flow

### **1. Client-Side Message Processing**

#### **Message Input & Validation**
```typescript
// Client-side message validation
const validateMessage = (message) => {
    // Check message length
    if (message.length > settings.get('Message_MaxAllowedSize')) {
        throw new Error('Message too long');
    }
    
    // Check for empty messages
    if (!message.trim()) {
        throw new Error('Message cannot be empty');
    }
    
    // Check for spam
    if (isSpam(message)) {
        throw new Error('Message flagged as spam');
    }
    
    return message.trim();
};
```

#### **E2E Encryption (if enabled)**
```typescript
// E2E encryption flow
const encryptMessage = async (message, roomId) => {
    if (!settings.get('E2E_Enable')) {
        return message;
    }
    
    // Get room encryption key
    const roomKey = await getRoomEncryptionKey(roomId);
    
    // Encrypt message
    const encryptedMessage = await encryptWithAES(message, roomKey);
    
    // Add encryption metadata
    return {
        encrypted: true,
        keyId: roomKey.id,
        data: encryptedMessage
    };
};
```

#### **Message Sending Flow**
```typescript
// Client-side message sending
const sendMessage = async (message, roomId) => {
    // 1. Validate message
    const validatedMessage = validateMessage(message);
    
    // 2. Check room access
    if (!canAccessRoom(roomId)) {
        throw new Error('Cannot access room');
    }
    
    // 3. Apply client-side hooks
    const processedMessage = await applyClientHooks(validatedMessage);
    
    // 4. Encrypt if E2E enabled
    const encryptedMessage = await encryptMessage(processedMessage, roomId);
    
    // 5. Send via DDP method
    return sdk.call('sendMessage', {
        rid: roomId,
        msg: encryptedMessage,
        ts: new Date()
    });
};
```

### **2. Server-Side Message Processing**

#### **Message Reception & Validation**
```typescript
// Server-side message processing
Meteor.methods({
    'sendMessage': function(messageData) {
        // 1. Authentication check
        if (!this.userId) {
            throw new Meteor.Error('error-not-logged-in');
        }
        
        // 2. Permission validation
        if (!hasPermission(this.userId, 'post-message', messageData.rid)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // 3. Message validation
        const validatedMessage = validateServerMessage(messageData);
        
        // 4. App Engine processing
        const processedMessage = processWithAppEngine(validatedMessage);
        
        // 5. Store message
        const messageId = storeMessage(processedMessage);
        
        // 6. Broadcast to clients
        broadcastMessage(messageId);
        
        return messageId;
    }
});
```

#### **App Engine Integration**
```typescript
// App Engine message processing
const processWithAppEngine = async (message) => {
    // Pre-message hooks
    const prevented = await AppsEngine.executePrevent('IPreMessageSentPrevent', message);
    if (prevented) {
        throw new Meteor.Error('message-prevented');
    }
    
    // Modify message
    const modified = await AppsEngine.executeModify('IPreMessageSentModify', message);
    
    // Extend message
    const extended = await AppsEngine.executeExtend('IPreMessageSentExtend', message);
    
    return extended;
};
```

#### **Message Storage**
```typescript
// Message storage in database
const storeMessage = (messageData) => {
    const message = {
        _id: Random.id(),
        rid: messageData.rid,
        msg: messageData.msg,
        ts: messageData.ts,
        u: {
            _id: messageData.userId,
            username: messageData.username,
            name: messageData.name
        },
        reactions: {},
        attachments: messageData.attachments || [],
        threadId: messageData.threadId,
        editedAt: null,
        editedBy: null,
        createdAt: new Date()
    };
    
    // Insert message
    const messageId = Messages.insert(message);
    
    // Update room last message
    Rooms.update(messageData.rid, {
        $set: {
            lastMessage: message,
            lm: message.ts
        }
    });
    
    // Update user subscriptions
    updateSubscriptions(messageData.rid, messageId);
    
    return messageId;
};
```

### **3. Real-time Broadcasting**

#### **Streamer System**
```typescript
// Real-time message broadcasting
const broadcastMessage = (messageId) => {
    const message = Messages.findOne(messageId);
    const roomId = message.rid;
    
    // Broadcast to room members
    StreamerCentral.instances.get('notify-room').emit(roomId, {
        type: 'message',
        data: message
    });
    
    // Broadcast to message stream
    StreamerCentral.instances.get('room-messages').emit(roomId, message);
    
    // Send push notifications
    sendPushNotifications(message);
    
    // Send email notifications
    sendEmailNotifications(message);
};
```

#### **Database Change Streams**
```typescript
// Database change stream watcher
const watchMessages = () => {
    const changeStream = Messages.watch([], {
        fullDocument: 'updateLookup'
    });
    
    changeStream.on('change', (change) => {
        if (change.operationType === 'insert') {
            const message = change.fullDocument;
            broadcastNewMessage(message);
        } else if (change.operationType === 'update') {
            const messageId = change.documentKey._id;
            broadcastMessageUpdate(messageId, change.updateDescription);
        }
    });
};
```

## 📊 Message Types & Features

### **1. Text Messages**
```typescript
// Basic text message
const textMessage = {
    rid: 'roomId',
    msg: 'Hello, world!',
    ts: new Date(),
    u: { _id: 'userId', username: 'username' }
};
```

### **2. File Messages**
```typescript
// File attachment message
const fileMessage = {
    rid: 'roomId',
    msg: '',
    attachments: [{
        title: 'document.pdf',
        type: 'file',
        size: 1024,
        url: '/file-upload/document.pdf'
    }],
    ts: new Date(),
    u: { _id: 'userId', username: 'username' }
};
```

### **3. Thread Messages**
```typescript
// Thread message
const threadMessage = {
    rid: 'roomId',
    msg: 'This is a thread reply',
    threadId: 'parentMessageId',
    ts: new Date(),
    u: { _id: 'userId', username: 'username' }
};
```

### **4. Reactions**
```typescript
// Message reactions
const messageWithReactions = {
    _id: 'messageId',
    rid: 'roomId',
    msg: 'Hello!',
    reactions: {
        ':smile:': {
            usernames: ['user1', 'user2']
        },
        ':heart:': {
            usernames: ['user3']
        }
    }
};
```

## 🔧 Message Processing Hooks

### **Client-Side Hooks**
```typescript
// Client-side message hooks
const clientHooks = {
    'onClientBeforeSendMessage': (message) => {
        // Pre-send processing
        return message;
    },
    
    'onClientMessageReceived': (message) => {
        // Post-receive processing
        return message;
    }
};
```

### **Server-Side Hooks**
```typescript
// Server-side message hooks
const serverHooks = {
    'beforeSaveMessage': (message) => {
        // Pre-save processing
        return message;
    },
    
    'afterSaveMessage': (message) => {
        // Post-save processing
        return message;
    }
};
```

## 🏗️ Message Architecture Patterns

### **Permission-Based Access Control**
```typescript
// Message permission checking
const checkMessagePermissions = (userId, roomId, messageType) => {
    // Check basic posting permission
    if (!hasPermission(userId, 'post-message', roomId)) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // Check room-specific permissions
    const room = Rooms.findOne(roomId);
    if (room.t === 'd' && !isDirectMessageParticipant(userId, roomId)) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // Check message type permissions
    if (messageType === 'file' && !hasPermission(userId, 'upload-file', roomId)) {
        throw new Meteor.Error('error-not-allowed');
    }
};
```

### **Message Validation Pattern**
```typescript
// Message validation
const validateMessage = (messageData) => {
    const errors = [];
    
    // Check message length
    if (messageData.msg.length > settings.get('Message_MaxAllowedSize')) {
        errors.push('Message too long');
    }
    
    // Check for empty messages
    if (!messageData.msg.trim() && !messageData.attachments?.length) {
        errors.push('Message cannot be empty');
    }
    
    // Check for spam
    if (isSpam(messageData.msg)) {
        errors.push('Message flagged as spam');
    }
    
    if (errors.length > 0) {
        throw new Meteor.Error('validation-error', errors.join(', '));
    }
    
    return messageData;
};
```

### **Real-time Update Pattern**
```typescript
// Real-time message updates
const broadcastMessageUpdate = (messageId, updateData) => {
    const message = Messages.findOne(messageId);
    
    // Broadcast to room
    StreamerCentral.instances.get('notify-room').emit(message.rid, {
        type: 'message-updated',
        messageId,
        data: updateData
    });
    
    // Update client subscriptions
    updateClientSubscriptions(messageId, updateData);
};
```

## 📊 Message Performance & Monitoring

### **Message Performance Metrics**
```typescript
// Message performance tracking
const messageMetrics = {
    sendTime: Date.now() - startTime,
    processingTime: processingDuration,
    broadcastTime: broadcastDuration,
    totalTime: totalDuration
};

// Log message metrics
Logger.info('Message sent', {
    messageId,
    roomId,
    userId,
    metrics: messageMetrics
});
```

### **Message Rate Limiting**
```typescript
// Message rate limiting
const checkRateLimit = (userId, roomId) => {
    const recentMessages = Messages.find({
        'u._id': userId,
        rid: roomId,
        ts: { $gte: new Date(Date.now() - 60000) } // Last minute
    }).count();
    
    const maxMessages = settings.get('Message_MaxAllowedPerMinute') || 60;
    
    if (recentMessages >= maxMessages) {
        throw new Meteor.Error('rate-limit-exceeded');
    }
};
```

## 🔍 Debugging & Troubleshooting

### **Message Debugging**
```typescript
// Enable message debugging
Logger.debug('Message processing', {
    messageId,
    userId,
    roomId,
    messageType,
    processingStep
});
```

### **Common Message Issues**
1. **Permission Errors**: Check user permissions and room access
2. **Validation Errors**: Verify message content and format
3. **E2E Issues**: Check encryption key availability
4. **Performance Issues**: Monitor message processing time
5. **Delivery Issues**: Check real-time broadcasting

## 🎯 Key Takeaways

1. **Real-time First**: Built for instant message delivery
2. **Permission-Based**: Comprehensive access control
3. **Extensible**: App Engine integration for custom processing
4. **Secure**: E2E encryption support
5. **Scalable**: Efficient broadcasting to multiple clients

The messaging system provides **fast**, **secure**, and **reliable** real-time communication in Rocket.Chat. 