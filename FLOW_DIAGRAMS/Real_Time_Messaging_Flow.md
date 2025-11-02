# 💬 Rocket.Chat Real-time Messaging Flow Architecture

## Overview
This document details the complete real-time messaging system in Rocket.Chat, covering message composition, sending, storage, and real-time distribution to all connected clients.

---

## 📊 Real-time Messaging Flow Diagram

```mermaid
graph TD
    A[📱 User Types Message] --> B[Client-side Processing]
    B --> B1[onClientBeforeSendMessage Hook]
    B --> B2[Message Validation]
    B --> B3[E2E Encryption Check]
    
    B3 --> C{E2E Enabled?}
    C -->|Yes| C1[Encrypt Message Content]
    C -->|No| C2[Plain Message]
    
    C1 --> D[DDP Method Call]
    C2 --> D
    
    D --> E[Server: sendMessage Method]
    E --> E1[User Authentication]
    E --> E2[Room Permission Check]
    E --> E3[Message Size Validation]
    
    E3 --> F[App Engine Processing]
    F --> F1[IPreMessageSentPrevent]
    F --> F2[IPreMessageSentModify]
    F --> F3[IPreMessageSentExtend]
    
    F3 --> G[Message Storage]
    G --> G1[Messages Collection Insert]
    G --> G2[Room lastMessage Update]
    G --> G3[User Subscription Update]
    
    G3 --> H[Database Change Streams]
    H --> H1[Watch Messages Collection]
    H --> H2[Watch Subscriptions Collection]
    H --> H3[Watch Rooms Collection]
    
    H3 --> I[Notifications & Broadcasting]
    I --> I1[StreamerCentral Broadcast]
    I --> I2[notify-room Stream]
    I --> I3[notify-user Stream]
    I --> I4[room-messages Stream]
    
    I4 --> J[Real-time Distribution]
    J --> J1[WebSocket Clients]
    J --> J2[Push Notifications]
    J --> J3[Email Notifications]
    
    J1 --> K[Client Updates]
    K --> K1[Message Store Update]
    K --> K2[UI Re-render]
    K --> K3[Unread Counter Update]
    K --> K4[Sound Notification]
    
    J2 --> L[Mobile Push]
    J3 --> M[Email Alerts]
    
    K --> N[✅ Message Delivered]
    L --> N
    M --> N
```

---

## 🔄 Detailed Message Processing Flow

### **1. Client-Side Message Composition**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Composer as 📝 Message Composer
    participant Hooks as 🔗 Client Hooks
    participant Validation as ✅ Validation
    participant E2E as 🔐 E2E Encryption
    participant SDK as 🔌 SDK Client
    
    User->>Composer: Type message
    Composer->>Composer: Real-time preview
    Composer->>Validation: Validate message format
    
    Validation->>Validation: Check message length
    Validation->>Validation: Validate special characters
    Validation->>Validation: Check room permissions
    
    alt Message Valid
        Validation-->>Composer: Validation passed
        Composer->>Hooks: Trigger onClientBeforeSendMessage
        Hooks->>Hooks: Process message hooks
        
        alt E2E Encryption Enabled
            Hooks->>E2E: Encrypt message content
            E2E->>E2E: Generate encryption key
            E2E->>E2E: Encrypt message with AES
            E2E-->>Hooks: Encrypted message
        else E2E Disabled
            Hooks-->>Hooks: Plain message
        end
        
        Hooks-->>Composer: Processed message
        Composer->>SDK: sdk.call('sendMessage', message)
        SDK->>SDK: DDP method call
        SDK-->>Composer: Message sent confirmation
    else Message Invalid
        Validation-->>Composer: Show error message
        Composer->>Composer: Prevent sending
    end
```

### **2. Server-Side Message Processing**

```mermaid
sequenceDiagram
    participant SDK as 🔌 SDK Client
    participant Server as 🖥️ Server
    participant Auth as 🔐 Authentication
    participant Permissions as 🔑 Permissions
    participant AppEngine as ⚙️ App Engine
    participant DB as 🗄️ Database
    participant Streamer as 📡 Streamer
    
    SDK->>Server: sendMessage method call
    Server->>Auth: Authenticate user
    Auth->>Auth: Verify user session
    Auth-->>Server: User authenticated
    
    Server->>Permissions: Check room permissions
    Permissions->>Permissions: Verify send-messages permission
    Permissions->>Permissions: Check room access
    Permissions-->>Server: Permission granted
    
    Server->>Server: Validate message size
    Server->>Server: Sanitize message content
    Server->>AppEngine: Process with app engine
    
    AppEngine->>AppEngine: IPreMessageSentPrevent
    AppEngine->>AppEngine: IPreMessageSentModify
    AppEngine->>AppEngine: IPreMessageSentExtend
    
    AppEngine-->>Server: Processed message
    Server->>DB: Insert message into Messages collection
    DB-->>Server: Message stored successfully
    
    Server->>DB: Update room lastMessage
    Server->>DB: Update user subscriptions
    DB-->>Server: Updates completed
    
    Server->>Streamer: Broadcast message to room
    Streamer->>Streamer: notify-room stream
    Streamer->>Streamer: room-messages stream
    Streamer-->>Server: Broadcasting complete
    
    Server-->>SDK: Message sent successfully
    SDK-->>SDK: Update client state
```

### **3. Real-time Message Distribution**

```mermaid
sequenceDiagram
    participant DB as 🗄️ Database
    participant ChangeStream as 📊 Change Stream
    participant Streamer as 📡 Streamer
    participant WebSocket as 🔌 WebSocket
    participant Client1 as 👤 Client 1
    participant Client2 as 👤 Client 2
    participant Client3 as 👤 Client 3
    participant Push as 📱 Push Service
    participant Email as 📧 Email Service
    
    DB->>ChangeStream: Message inserted
    ChangeStream->>ChangeStream: Detect database change
    ChangeStream->>Streamer: Trigger streamer notification
    
    Streamer->>Streamer: Process notify-room event
    Streamer->>Streamer: Process room-messages event
    Streamer->>WebSocket: Broadcast to connected clients
    
    WebSocket->>Client1: Send message update
    WebSocket->>Client2: Send message update
    WebSocket->>Client3: Send message update
    
    Client1->>Client1: Update message store
    Client1->>Client1: Re-render UI
    Client1->>Client1: Update unread counter
    
    Client2->>Client2: Update message store
    Client2->>Client2: Re-render UI
    Client2->>Client2: Play notification sound
    
    Client3->>Client3: Update message store
    Client3->>Client3: Show desktop notification
    
    Streamer->>Push: Send push notification
    Push->>Push: Process for mobile devices
    
    Streamer->>Email: Send email notification
    Email->>Email: Process email alerts
```

---

## 🏗️ Messaging Architecture Components

### **Key Files & Their Roles**

#### **Client-Side Message Handling**
```typescript
// File: client/lib/chats/flows/sendMessage.ts
export const process = async (chat: ChatAPI, message: IMessage): Promise<void> => {
    // 1. Process reactions
    if (await processSetReaction(chat, message)) {
        return;
    }
    
    // 2. Process slash commands
    if (isSlashCommandAllowed && (await processSlashCommand(chat, message))) {
        return;
    }
    
    // 3. Process message editing
    if (await processMessageEditing(chat, message, previewUrls)) {
        return;
    }
    
    // 4. Send message to server
    await sdk.call('sendMessage', message, previewUrls);
};
```

#### **Server-Side Message Processing**
```typescript
// File: app/lib/server/functions/sendMessage.ts
export const sendMessage = async (userId: string, message: IMessage): Promise<IMessage> => {
    // 1. Authenticate user
    const user = await Users.findOneById(userId);
    if (!user) {
        throw new Meteor.Error('error-user-not-found');
    }
    
    // 2. Check permissions
    if (!(await hasPermissionAsync(userId, 'send-messages', message.rid))) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // 3. Process with app engine
    const processedMessage = await Apps.triggerEvent('IPreMessageSentPrevent', message);
    if (processedMessage) {
        throw new Meteor.Error('error-message-prevented');
    }
    
    // 4. Store message
    const messageId = await Messages.insertOne({
        ...message,
        ts: new Date(),
        u: {
            _id: userId,
            username: user.username,
            name: user.name
        }
    });
    
    // 5. Update room
    await Rooms.updateLastMessageById(message.rid, message);
    
    // 6. Broadcast to clients
    await StreamerCentral.emit('notify-room', message.rid, 'message', {
        _id: messageId,
        ...message
    });
    
    return message;
};
```

#### **Real-time Stream Management**
```typescript
// File: server/modules/streamer/streamer.module.ts
export class StreamerModule {
    async broadcastMessage(roomId: string, message: IMessage): Promise<void> {
        // 1. Get room subscribers
        const subscribers = await this.getRoomSubscribers(roomId);
        
        // 2. Broadcast to each subscriber
        for (const subscriber of subscribers) {
            await this.sendToUser(subscriber.userId, 'room-messages', {
                roomId,
                message
            });
        }
        
        // 3. Send push notifications
        await this.sendPushNotifications(roomId, message);
    }
}
```

---

## 📡 Real-time Communication Architecture

### **DDP (Distributed Data Protocol) Flow**

```mermaid
graph TD
    A[🌐 WebSocket Connection] --> B[DDP Protocol Layer]
    B --> C[Method Calls]
    B --> D[Publications]
    B --> E[Real-time Updates]
    
    C --> C1[sendMessage Method]
    C --> C2[joinRoom Method]
    C --> C3[updateUser Method]
    
    D --> D1[Room Messages Publication]
    D --> D2[User Status Publication]
    D --> D3[Room List Publication]
    
    E --> E1[Database Change Streams]
    E --> E2[Streamer Notifications]
    E --> E3[App Engine Events]
    
    E1 --> F[Client State Updates]
    E2 --> F
    E3 --> F
    
    F --> G[React Component Re-render]
    G --> H[UI Updates]
    H --> I[User Experience]
```

### **Streamer System Architecture**

```mermaid
graph LR
    A[🗄️ Database Changes] --> B[📊 Change Streams]
    B --> C[📡 StreamerCentral]
    C --> D[🔌 WebSocket Server]
    D --> E[👤 Connected Clients]
    
    C --> F[📱 Push Notifications]
    C --> G[📧 Email Notifications]
    C --> H[🔔 Desktop Notifications]
    
    E --> I[💬 Message Updates]
    E --> J[👥 User Status Updates]
    E --> K[🏠 Room Updates]
    E --> L[📊 Unread Counters]
    
    F --> M[Mobile Devices]
    G --> N[Email Clients]
    H --> O[Desktop Apps]
```

---

## 🔄 Message Types & Processing

### **Message Type Flow**

```mermaid
graph TD
    A[📝 Message Input] --> B{Message Type?}
    
    B -->|Text| C[Text Message]
    B -->|File| D[File Message]
    B -->|Image| E[Image Message]
    B -->|Video| F[Video Message]
    B -->|Audio| G[Audio Message]
    B -->|Slash Command| H[Command Message]
    B -->|Reaction| I[Reaction Message]
    B -->|Thread Reply| J[Thread Message]
    
    C --> K[Text Processing]
    D --> L[File Upload Processing]
    E --> M[Image Processing]
    F --> N[Video Processing]
    G --> O[Audio Processing]
    H --> P[Command Processing]
    I --> Q[Reaction Processing]
    J --> R[Thread Processing]
    
    K --> S[Message Storage]
    L --> S
    M --> S
    N --> S
    O --> S
    P --> S
    Q --> S
    R --> S
    
    S --> T[Real-time Broadcasting]
    T --> U[Client Updates]
```

### **Message Processing Pipeline**

```mermaid
sequenceDiagram
    participant Input as 📝 Input
    participant Validation as ✅ Validation
    participant Processing as ⚙️ Processing
    participant Storage as 💾 Storage
    participant Broadcast as 📡 Broadcast
    participant Client as 👤 Client
    
    Input->>Validation: Raw message
    Validation->>Validation: Check format
    Validation->>Validation: Validate permissions
    Validation->>Validation: Check size limits
    Validation-->>Processing: Validated message
    
    Processing->>Processing: Sanitize content
    Processing->>Processing: Process mentions
    Processing->>Processing: Process URLs
    Processing->>Processing: Process emojis
    Processing->>Processing: Add metadata
    Processing-->>Storage: Processed message
    
    Storage->>Storage: Insert into database
    Storage->>Storage: Update room data
    Storage->>Storage: Update user data
    Storage-->>Broadcast: Stored message
    
    Broadcast->>Broadcast: Notify room members
    Broadcast->>Broadcast: Send push notifications
    Broadcast->>Broadcast: Update unread counters
    Broadcast-->>Client: Real-time update
    
    Client->>Client: Update message list
    Client->>Client: Re-render UI
    Client->>Client: Play notification sound
```

---

## 🔐 E2E Encryption Integration

### **Encrypted Message Flow**

```mermaid
graph TD
    A[📝 Plain Message] --> B{E2E Enabled?}
    
    B -->|Yes| C[🔐 E2E Processing]
    B -->|No| D[📤 Send Plain Message]
    
    C --> C1[Get Room Key]
    C1 --> C2[Encrypt Message]
    C2 --> C3[Add Key ID]
    C3 --> E[📤 Send Encrypted Message]
    
    D --> F[Server Processing]
    E --> F
    
    F --> G[💾 Store Message]
    G --> H[📡 Broadcast Message]
    H --> I[👤 Client Receives]
    
    I --> J{Message Encrypted?}
    J -->|Yes| K[🔓 Decrypt Message]
    J -->|No| L[📖 Display Plain Message]
    
    K --> K1[Get Decryption Key]
    K1 --> K2[Decrypt Content]
    K2 --> L
    
    L --> M[🎯 Display Message]
```

---

## 📊 Message State Management

### **Client-Side Message State**

```mermaid
graph LR
    A[📝 Message Input] --> B[⏳ Sending State]
    B --> C[✅ Sent State]
    B --> D[❌ Failed State]
    
    C --> E[📤 Delivered State]
    C --> F[👁️ Read State]
    C --> G[👍 Reacted State]
    C --> H[✏️ Edited State]
    
    D --> I[🔄 Retry State]
    I --> B
    
    E --> F
    F --> G
    G --> H
    
    H --> I[📝 Edit Mode]
    I --> J[💾 Save Edit]
    J --> C
```

### **Server-Side Message Tracking**

```typescript
// File: app/models/server/models/Messages.ts
export class Messages extends BaseCollection<IMessage> {
    async insertMessage(message: IMessage): Promise<string> {
        // 1. Insert message
        const messageId = await this.insertOne({
            ...message,
            _id: Random.id(),
            ts: new Date(),
            rid: message.rid,
            u: message.u,
            msg: message.msg,
            t: message.t || 'text',
            groupable: message.groupable !== false,
            _updatedAt: new Date()
        });
        
        // 2. Update room last message
        await Rooms.updateLastMessageById(message.rid, {
            _id: messageId,
            ts: new Date(),
            u: message.u
        });
        
        // 3. Update user subscription
        await Subscriptions.updateLastMessageForRoomIdAndUserIds(
            message.rid,
            [message.u._id],
            {
                _id: messageId,
                ts: new Date(),
                u: message.u
            }
        );
        
        return messageId;
    }
}
```

---

## 🚀 Performance Optimizations

### **Message Batching & Caching**

```mermaid
graph TD
    A[📝 Multiple Messages] --> B[📦 Message Batching]
    B --> C[⚡ Batch Processing]
    C --> D[💾 Batch Storage]
    D --> E[📡 Batch Broadcasting]
    
    E --> F[👤 Client Receives Batch]
    F --> G[🔄 Batch UI Update]
    G --> H[🎯 Optimized Rendering]
    
    I[📊 Message Cache] --> J[⚡ Cache Hit]
    J --> K[🚀 Fast Retrieval]
    K --> L[💾 Memory Storage]
    
    M[🗄️ Database] --> N[📊 Query Optimization]
    N --> O[🔍 Indexed Queries]
    O --> P[⚡ Fast Reads]
```

### **Real-time Performance Patterns**

```typescript
// File: server/modules/streamer/streamer.module.ts
export class OptimizedStreamer {
    private messageCache = new Map<string, IMessage[]>();
    private batchSize = 10;
    private batchTimeout = 100; // ms
    
    async broadcastMessageOptimized(roomId: string, message: IMessage): Promise<void> {
        // 1. Add to batch
        this.addToBatch(roomId, message);
        
        // 2. Check if batch should be sent
        if (this.shouldSendBatch(roomId)) {
            await this.sendBatch(roomId);
        }
    }
    
    private addToBatch(roomId: string, message: IMessage): void {
        if (!this.messageCache.has(roomId)) {
            this.messageCache.set(roomId, []);
        }
        
        this.messageCache.get(roomId)!.push(message);
    }
    
    private shouldSendBatch(roomId: string): boolean {
        const batch = this.messageCache.get(roomId);
        return batch && (batch.length >= this.batchSize || this.isTimeoutReached(roomId));
    }
}
```

---

## 🔧 Implementation Guidelines

### **1. Real-time Messaging Best Practices**
- Use WebSocket connections for real-time updates
- Implement message batching for performance
- Use database change streams for reactivity
- Implement proper error handling and retry logic
- Cache frequently accessed messages

### **2. Scalability Considerations**
- Use Redis for session management
- Implement message queuing for high load
- Use database indexing for message queries
- Implement horizontal scaling for WebSocket servers

### **3. Security Measures**
- Validate all message inputs
- Implement rate limiting for message sending
- Use E2E encryption for sensitive messages
- Sanitize message content to prevent XSS

This real-time messaging system ensures fast, reliable, and secure communication in Rocket.Chat, with proper handling of different message types and real-time distribution to all connected clients. 