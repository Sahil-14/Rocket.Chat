# Lib Module Documentation

## Overview
The **Lib** module serves as the foundational core of Rocket.Chat, containing essential utilities, message handling logic, DDP client functionality, and shared libraries that power the entire messaging platform. This module provides the critical infrastructure for real-time communication, message processing, user management, and system-wide utilities that other modules depend on.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Functions (`/functions/`)**
- **Message Operations**: `sendMessage.ts`, `insertMessage.ts`, `deleteMessage.ts`, `updateMessage.ts`
- **User Management**: `setUsername.ts`, `setUserAvatar.ts`, `deleteUser.ts`, `addUserToRoom.ts`
- **Room Operations**: `createRoom.ts`, `archiveRoom.ts`, `createDirectRoom.ts`
- **Utility Functions**: `validateUsername.ts`, `parseUrlsInMessage.ts`, `loadMessageHistory.ts`

#### **Server Methods (`/methods/`)**
- **Message Methods**: `sendMessage.ts`, `updateMessage.ts`, `getMessages.ts`
- **Room Methods**: `createChannel.ts`, `joinRoom.ts`, `leaveRoom.ts`, `archiveRoom.ts`
- **User Methods**: `setUsername.ts`, `addUserToRoom.ts`, `blockUser.ts`
- **Settings Methods**: `saveSetting.ts`, `saveSettings.ts`

#### **Core Libraries (`/lib/`)**
- **Notification System**: `notifyListener.ts`, `notifyUsersOnMessage.ts`, `sendNotificationsOnMessage.ts`
- **Security**: `passwordPolicy.ts`, `RateLimiter.js`, `validateCustomMessageFields.ts`
- **Utilities**: `debug.js`, `interceptDirectReplyEmails.js`, `afterSaveMessage.ts`

### **Client-Side Components (`/client/`)**

#### **DDP Methods (`/methods/`)**
- **`sendMessage.ts`** - Client-side message sending with optimistic updates

#### **OAuth Proxy**
- **`OAuthProxy.ts`** - OAuth proxy configuration for external authentication

### **Shared Libraries (`/lib/`)**

#### **Message Types**
- **`MessageTypes.ts`** - System message type definitions and registration (402 lines)

---

## 💬 **Core Message Handling System**

### **1. Client-Side Message Flow**

```typescript
// Client sends message with optimistic UI updates
Meteor.methods({
    async sendMessage(message) {
        // Validation and user data enrichment
        const user = Meteor.user();
        message.u = { _id: user._id, username: user.username, name: user.name };
        message.temp = true; // Optimistic UI
        
        // Process and store locally
        await onClientMessageReceived(message).then((message) => {
            Messages.state.store(message);
            return callbacks.run('afterSaveMessage', message, { room });
        });
    }
});
```

### **2. Server-Side Message Processing**

```typescript
export async function executeSendMessage(uid, message, previewUrls) {
    // Timestamp synchronization
    if (message.ts) {
        const tsDiff = Math.abs(moment(message.ts).diff(Date.now()));
        if (tsDiff > 60000) {
            throw new Meteor.Error('error-message-ts-out-of-sync');
        }
    }
    
    // Size validation
    const maxSize = settings.get('Message_MaxAllowedSize');
    if (message.msg && message.msg.length > maxSize) {
        throw new Meteor.Error('error-message-size-exceeded');
    }
    
    // Permission checks
    if (!(await canSendMessageAsync(message.rid, { uid, username: user.username }))) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // Rate limiting
    RateLimiter.limitMethod('sendMessage', 1, 1000, { userId: uid });
    
    return sendMessage(user, message, undefined, previewUrls);
}
```

### **3. Message Types System**

```typescript
// System message types for different events
MessageTypes.registerType({
    id: 'r',
    system: true,
    message: 'Room_name_changed_to',
    data(message) { return { room_name: message.msg }; }
});

MessageTypes.registerType({
    id: 'au',
    system: true,
    message: 'User_added_to',
    data(message) { return { user_added: message.msg }; }
});

MessageTypes.registerType({
    id: 'file',
    system: false,
    message: 'File_uploaded',
    data(message) { return { file: message.file, attachments: message.attachments }; }
});
```

---

## 🔧 **Core Infrastructure**

### **1. Rate Limiting**

```javascript
export class RateLimiter {
    static limitMethod(methodName, numRequests, timeInterval, options = {}) {
        const rateLimiter = new DDPRateLimiter();
        rateLimiter.addRule({
            type: 'method',
            name: methodName,
            ...options
        }, numRequests, timeInterval);
    }
    
    static limitByUser(methodName, numRequests, timeInterval) {
        this.limitMethod(methodName, numRequests, timeInterval, {
            userId: function() { return this.userId; }
        });
    }
}

// Default limits
RateLimiter.limitMethod('sendMessage', 1, 1000); // 1 msg/sec
RateLimiter.limitMethod('createChannel', 1, 60000); // 1 channel/min
```

### **2. Real-time Notifications**

```typescript
// Broadcast system events to connected clients
export const notifyOnMessageChange = (message) => {
    void api.broadcast('watch.messages', { 
        clientAction: 'changed', 
        id: message._id,
        message 
    });
};

export const notifyOnRoomChangedById = (roomId) => {
    void api.broadcast('watch.rooms', { 
        clientAction: 'changed', 
        id: roomId 
    });
};

export const notifyOnUserChangedById = (userId) => {
    void api.broadcast('watch.users', { 
        clientAction: 'updated', 
        id: userId 
    });
};
```

### **3. Security & Validation**

```typescript
// Password policy enforcement
export const passwordPolicy = {
    validate(password, user) {
        const errors = [];
        const minLength = settings.get('Accounts_Password_Policy_MinLength') || 4;
        
        if (password.length < minLength) {
            errors.push(`Password must be at least ${minLength} characters`);
        }
        
        if (settings.get('Accounts_Password_Policy_AtLeastOneLowercase') && !/[a-z]/.test(password)) {
            errors.push('Password must contain lowercase letter');
        }
        
        return { valid: errors.length === 0, errors };
    }
};

// Message field validation
export const validateCustomMessageFields = (message) => {
    if (!message.customFields) return message;
    
    const allowedFields = settings.get('Message_CustomFields_Enabled');
    if (!allowedFields) {
        delete message.customFields;
        return message;
    }
    
    // Validate each custom field against configuration
    const customFieldsSettings = JSON.parse(allowedFields || '{}');
    const validatedFields = {};
    
    Object.keys(message.customFields).forEach(fieldName => {
        const fieldConfig = customFieldsSettings[fieldName];
        if (fieldConfig && validateFieldType(message.customFields[fieldName], fieldConfig)) {
            validatedFields[fieldName] = message.customFields[fieldName];
        }
    });
    
    message.customFields = Object.keys(validatedFields).length > 0 ? validatedFields : undefined;
    return message;
};
```

---

## 🚀 **User & Room Management**

### **1. Username Management**

```typescript
export const setUsername = async function(userId, username, user) {
    // Validation
    username = s.trim(username);
    if (!username) {
        throw new Meteor.Error('error-invalid-username');
    }
    
    // Check availability
    await validateUsername(username);
    await checkUsernameAvailability(username, userId);
    
    // Apps Engine integration
    if (Apps?.isLoaded()) {
        const prevent = await Apps.getBridges()?.getListenerBridge()?.userEvent(
            'IPreUserUpdated', { ...user, username }
        );
        if (prevent) {
            throw new Meteor.Error('error-app-prevented');
        }
    }
    
    // Update in database
    await Users.setUsername(userId, username);
    await Messages.updateUsernameOfEditedByUserId(userId, username);
    await Subscriptions.updateUserDisplayNameByUserId(userId, user.name, username);
    
    // Notify clients
    notifyOnUserChangedById(userId);
};
```

### **2. Room Creation**

```typescript
export const createRoom = async function(type, name, owner, members = [], readOnly = false, roomExtra = {}) {
    // Validation
    if (!name || name.trim() === '') {
        throw new Meteor.Error('error-invalid-name');
    }
    
    // Check for existing room
    if (type === 'c' || type === 'p') {
        const existing = await Rooms.findOneByNameAndType(name, type);
        if (existing) {
            throw new Meteor.Error('error-duplicate-channel-name');
        }
    }
    
    // Apps Engine pre-creation
    if (Apps?.isLoaded()) {
        const prevent = await Apps.getBridges()?.getListenerBridge()?.roomEvent(
            'IPreRoomCreatePrevent', { type, name, owner, members, readOnly, ...roomExtra }
        );
        if (prevent) {
            throw new Meteor.Error('error-app-prevented');
        }
    }
    
    // Create room
    const room = {
        _id: Random.id(),
        fname: name,
        name: type === 'd' ? undefined : name,
        t: type,
        u: { _id: owner._id, username: owner.username, name: owner.name },
        ts: new Date(),
        ro: readOnly,
        ...roomExtra
    };
    
    await Rooms.insertOne(room);
    
    // Add owner and members
    const subscription = await addUserToRoom(room._id, owner._id, { roles: ['owner'] });
    await Promise.all(members.map(memberId => addUserToRoom(room._id, memberId)));
    
    // Notify clients
    notifyOnRoomChangedById(room._id);
    
    return { room, subscription };
};
```

---

## 🔍 **Integration & Usage Examples**

### **1. Custom Message Types**

```typescript
// Register custom survey message type
MessageTypes.registerType({
    id: 'survey-response',
    system: false,
    message: 'Survey_Response_Submitted',
    data(message) {
        return {
            survey_id: message.customFields?.surveyId,
            responses: message.customFields?.responses
        };
    }
});

// Send survey response
const sendSurveyResponse = async (roomId, surveyId, responses) => {
    const message = {
        rid: roomId,
        t: 'survey-response',
        msg: '',
        customFields: { surveyId, responses }
    };
    await Meteor.call('sendMessage', message);
};
```

### **2. Custom Validation**

```typescript
// Add message validation hook
callbacks.add('beforeSaveMessage', async (message) => {
    if (message.customFields?.priority === 'urgent') {
        const hasPermission = await hasPermissionAsync(message.u._id, 'send-urgent-messages');
        if (!hasPermission) {
            throw new Meteor.Error('error-not-allowed', 'Cannot send urgent messages');
        }
    }
    return message;
}, callbacks.priority.HIGH, 'custom-validation');
```

---

## 🚀 **Settings API**

The Lib module includes a comprehensive settings system:

```javascript
// Create settings group
settingsRegistry.addGroup('Message_Settings', function() {
    this.add('Message_MaxAllowedSize', 5000, { 
        type: 'int', 
        public: true,
        i18nLabel: 'Message_MaxAllowedSize'
    });

    this.section('Custom_Fields', function() {
        this.add('Message_CustomFields_Enabled', '', {
            type: 'string',
            multiline: true,
            enableQuery: {
                _id: 'Message_AllowEditing',
                value: true
            }
        });
    });
});
```

**Setting Types:**
- `string` - Text values (with `multiline` option)
- `int` - Integer values  
- `boolean` - True/false values
- `select` - Dropdown with predefined values
- `color` - Color picker
- `action` - Execute method calls
- `asset` - File upload fields

**Setting Options:**
- `public` - Send to client
- `enableQuery` - Conditional enabling
- `alert` - Show warning messages
- `i18nLabel` - Translation key

---

*The Lib module provides the essential foundation for all Rocket.Chat functionality, ensuring robust message handling, secure user management, and reliable real-time communication infrastructure.*