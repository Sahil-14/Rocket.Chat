# Methods Directory Documentation

## 📡 DDP Methods Overview

The `methods/` directory contains all **DDP (Distributed Data Protocol) methods** that handle client-server communication in Rocket.Chat. These methods provide the API for client-side operations like sending messages, managing rooms, user operations, and more.

## 📁 Methods Directory Structure

```
methods/
├── index.ts                     # 🚀 Methods registration orchestrator
├── messageSearch.ts             # 🔍 Message search functionality
├── loadHistory.ts               # 📚 Message history loading
├── loadNextMessages.ts          # ⬇️ Next messages loading
├── loadSurroundingMessages.ts   # 🔄 Surrounding messages
├── loadMissedMessages.ts        # 📱 Missed messages loading
├── readMessages.ts              # 👁️ Message read status
├── readThreads.ts               # 🧵 Thread read status
├── openRoom.ts                  # 🚪 Room opening
├── createDirectMessage.ts       # 💬 Direct message creation
├── channelsList.ts              # 📋 Channels listing
├── browseChannels.ts            # 🔍 Channel browsing
├── addAllUserToRoom.ts          # 👥 Add all users to room
├── addRoomLeader.ts             # 👑 Add room leader
├── addRoomModerator.ts          # 🛡️ Add room moderator
├── addRoomOwner.ts              # 👑 Add room owner
├── removeRoomLeader.ts          # 👑 Remove room leader
├── removeRoomModerator.ts       # 🛡️ Remove room moderator
├── removeRoomOwner.ts           # 👑 Remove room owner
├── removeUserFromRoom.ts        # 👤 Remove user from room
├── muteUserInRoom.ts            # 🔇 Mute user in room
├── unmuteUserInRoom.ts          # 🔊 Unmute user in room
├── hideRoom.ts                  # 🙈 Hide room
├── ignoreUser.ts                # 🚫 Ignore user
├── toggleFavorite.ts            # ⭐ Toggle favorite
├── userPresence.ts              # 👤 User presence
├── setUserActiveStatus.ts       # 🟢 Set user active status
├── userSetUtcOffset.ts          # 🕐 Set user timezone
├── saveUserProfile.ts           # 💾 Save user profile
├── saveUserPreferences.ts       # ⚙️ Save user preferences
├── setUserPassword.ts           # 🔐 Set user password
├── setAvatarFromService.ts      # 🖼️ Set avatar from service
├── resetAvatar.ts               # 🔄 Reset avatar
├── getAvatarSuggestion.ts       # 💡 Get avatar suggestions
├── registerUser.ts              # 📝 User registration
├── deleteUser.ts                # 🗑️ Delete user
├── afterVerifyEmail.ts          # ✅ After email verification
├── sendConfirmationEmail.ts     # 📧 Send confirmation email
├── sendForgotPasswordEmail.ts   # 📧 Send forgot password email
├── logoutCleanUp.ts             # 🧹 Logout cleanup
├── loadLocale.ts                # 🌐 Load locale
├── getSetupWizardParameters.ts  # 🧙 Setup wizard parameters
├── getTotalChannels.ts          # 📊 Get total channels
├── getUsersOfRoom.ts            # 👥 Get room users
├── getRoomById.ts               # 🏠 Get room by ID
├── getRoomIdByNameOrId.ts       # 🏠 Get room ID by name or ID
├── getRoomNameById.ts           # 🏠 Get room name by ID
├── canAccessRoom.ts             # 🔐 Check room access
├── deleteFileMessage.ts         # 🗑️ Delete file message
├── requestDataDownload.ts       # 📥 Request data download
└── OEmbedCacheCleanup.ts       # 🧹 OEmbed cache cleanup
```

## 🔧 Core Methods Documentation

### **1. Message Management Methods**

#### **Message Search** (`messageSearch.ts`)
**Role**: Handles message search functionality
- **Functionality**: Search messages by text, user, date range
- **Key Features**:
  - Text-based search
  - User filtering
  - Date range filtering
  - Room-specific search
  - Search result pagination

```typescript
// Message search method
Meteor.methods({
    'messageSearch': function(text, { rid, uid, limit = 20 }) {
        // Validate user permissions
        if (!hasPermission(this.userId, 'view-room', rid)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Perform search
        return Messages.find({
            rid,
            $text: { $search: text }
        }, {
            limit,
            sort: { ts: -1 }
        }).fetch();
    }
});
```

#### **Load History** (`loadHistory.ts`)
**Role**: Loads message history for rooms
- **Functionality**: Retrieves historical messages with pagination
- **Key Features**:
  - Message pagination
  - Date-based filtering
  - Unread message tracking
  - Message threading support

```typescript
// Load history method
Meteor.methods({
    'loadHistory': function(rid, end, limit = 20, ls) {
        // Validate room access
        if (!canAccessRoom(rid, this.userId)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Load messages
        return Messages.find({
            rid,
            ts: { $lt: end }
        }, {
            limit,
            sort: { ts: -1 }
        }).fetch();
    }
});
```

#### **Read Messages** (`readMessages.ts`)
**Role**: Marks messages as read
- **Functionality**: Updates read status, unread counts
- **Key Features**:
  - Read status tracking
  - Unread count updates
  - Notification clearing
  - Read receipts

```typescript
// Read messages method
Meteor.methods({
    'readMessages': function(rid, readAt) {
        // Update read status
        Subscriptions.update({
            rid,
            'u._id': this.userId
        }, {
            $set: {
                ls: readAt,
                unreadCount: 0
            }
        });
        
        // Clear notifications
        Notifications.clearRoom(rid, this.userId);
    }
});
```

### **2. Room Management Methods**

#### **Create Direct Message** (`createDirectMessage.ts`)
**Role**: Creates direct message conversations
- **Functionality**: Creates DM rooms, handles user validation
- **Key Features**:
  - User validation
  - Room creation
  - Subscription setup
  - Notification handling

```typescript
// Create DM method
Meteor.methods({
    'createDirectMessage': function(...usernames) {
        // Validate users
        const users = Users.findByUsernames(usernames).fetch();
        
        // Create DM room
        const room = Rooms.createDirectMessage(users);
        
        // Add subscriptions
        users.forEach(user => {
            Subscriptions.insert({
                rid: room._id,
                u: { _id: user._id, username: user.username }
            });
        });
        
        return room;
    }
});
```

#### **Add/Remove Room Roles** (`addRoomLeader.ts`, `removeRoomLeader.ts`, etc.)
**Role**: Manages room roles and permissions
- **Functionality**: Adds/removes room leaders, moderators, owners
- **Key Features**:
  - Role validation
  - Permission checking
  - Role hierarchy
  - Notification broadcasting

```typescript
// Add room leader method
Meteor.methods({
    'addRoomLeader': function(rid, userId) {
        // Check permissions
        if (!hasPermission(this.userId, 'edit-room', rid)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Add leader role
        Rooms.addUserRolesById(rid, userId, ['leader']);
        
        // Broadcast change
        StreamerCentral.instances.get('notify-room').emit(rid, {
            type: 'room-leader-added',
            userId
        });
    }
});
```

### **3. User Management Methods**

#### **Save User Profile** (`saveUserProfile.ts`)
**Role**: Updates user profile information
- **Functionality**: Profile updates, validation, notification
- **Key Features**:
  - Profile validation
  - Avatar handling
  - Status updates
  - Change notifications

```typescript
// Save user profile method
Meteor.methods({
    'saveUserProfile': function(profileData) {
        // Validate profile data
        const validatedData = validateProfileData(profileData);
        
        // Update user profile
        Users.update(this.userId, {
            $set: validatedData
        });
        
        // Broadcast profile change
        StreamerCentral.instances.get('notify-user').emit(this.userId, {
            type: 'profile-updated',
            data: validatedData
        });
    }
});
```

#### **User Registration** (`registerUser.ts`)
**Role**: Handles new user registration
- **Functionality**: User creation, validation, initial setup
- **Key Features**:
  - User validation
  - Password hashing
  - Email verification
  - Welcome message

```typescript
// User registration method
Meteor.methods({
    'registerUser': function(userData) {
        // Validate registration data
        const validatedData = validateRegistrationData(userData);
        
        // Create user
        const userId = Accounts.createUser({
            username: validatedData.username,
            email: validatedData.email,
            password: validatedData.password,
            profile: validatedData.profile
        });
        
        // Send welcome email
        if (validatedData.email) {
            sendWelcomeEmail(validatedData.email);
        }
        
        return userId;
    }
});
```

### **4. System Methods**

#### **Load Locale** (`loadLocale.ts`)
**Role**: Loads user language preferences
- **Functionality**: Locale loading, language switching
- **Key Features**:
  - Language detection
  - Locale caching
  - Translation loading
  - User preferences

#### **Request Data Download** (`requestDataDownload.ts`)
**Role**: Handles GDPR data export requests
- **Functionality**: Data export, privacy compliance
- **Key Features**:
  - Data collection
  - Export formatting
  - Privacy compliance
  - Email delivery

## 🔄 Method Flow Patterns

### **Standard Method Pattern**
```typescript
Meteor.methods({
    'methodName': function(params) {
        // 1. Authentication check
        if (!this.userId) {
            throw new Meteor.Error('error-not-logged-in');
        }
        
        // 2. Permission validation
        if (!hasPermission(this.userId, 'permission-name')) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // 3. Input validation
        const validatedParams = validateParams(params);
        
        // 4. Business logic
        const result = performBusinessLogic(validatedParams);
        
        // 5. Database operations
        const dbResult = performDatabaseOperation(result);
        
        // 6. Notifications/events
        broadcastEvent('event-name', dbResult);
        
        // 7. Return result
        return dbResult;
    }
});
```

### **Error Handling Pattern**
```typescript
// Method error handling
Meteor.methods({
    'methodName': function(params) {
        try {
            // Method logic
            return result;
        } catch (error) {
            Logger.error('Method error:', error);
            throw new Meteor.Error('error-method-failed', error.message);
        }
    }
});
```

## 🏗️ Method Architecture Patterns

### **Permission-Based Access Control**
```typescript
// Permission checking pattern
const checkPermission = (userId, permission, roomId) => {
    if (!hasPermission(userId, permission, roomId)) {
        throw new Meteor.Error('error-not-allowed');
    }
};
```

### **Input Validation Pattern**
```typescript
// Input validation pattern
const validateInput = (input, schema) => {
    const validation = schema.validate(input);
    if (!validation.isValid) {
        throw new Meteor.Error('error-invalid-input', validation.errors);
    }
    return validation.value;
};
```

### **Event Broadcasting Pattern**
```typescript
// Event broadcasting pattern
const broadcastEvent = (eventType, data) => {
    StreamerCentral.instances.get('notify-room').emit(roomId, {
        type: eventType,
        data,
        timestamp: new Date()
    });
};
```

## 🔧 Development Guidelines

### **Creating New Methods**
1. **Method Structure**:
   ```typescript
   Meteor.methods({
       'newMethodName': function(params) {
           // Authentication
           if (!this.userId) {
               throw new Meteor.Error('error-not-logged-in');
           }
           
           // Permission check
           if (!hasPermission(this.userId, 'permission-name')) {
               throw new Meteor.Error('error-not-allowed');
           }
           
           // Input validation
           const validatedParams = validateParams(params);
           
           // Business logic
           const result = performBusinessLogic(validatedParams);
           
           // Return result
           return result;
       }
   });
   ```

2. **Method Registration**:
   - Add to `methods/index.ts`
   - Import in main server file
   - Add to client-side method calls

### **Method Best Practices**
- **Authentication**: Always check user authentication
- **Permission Validation**: Validate user permissions
- **Input Validation**: Validate all input parameters
- **Error Handling**: Proper error handling and logging
- **Performance**: Optimize database queries
- **Security**: Sanitize inputs and outputs

## 📊 Method Performance & Monitoring

### **Method Performance Tracking**
```typescript
// Method performance monitoring
const methodMetrics = {
    executionTime: Date.now() - startTime,
    memoryUsage: process.memoryUsage(),
    databaseQueries: queryCount
};

// Log method metrics
Logger.info('Method executed', {
    method: 'methodName',
    metrics: methodMetrics
});
```

### **Method Error Tracking**
```typescript
// Method error tracking
try {
    // Method execution
} catch (error) {
    Logger.error('Method error', {
        method: 'methodName',
        error: error.message,
        userId: this.userId,
        params: params
    });
    throw error;
}
```

## 🔍 Debugging & Troubleshooting

### **Method Debugging**
```typescript
// Enable method debugging
Logger.debug('Method called', {
    method: 'methodName',
    userId: this.userId,
    params: params
});
```

### **Common Method Issues**
1. **Permission Errors**: Check user permissions and roles
2. **Validation Errors**: Verify input validation
3. **Database Errors**: Check database connectivity and queries
4. **Performance Issues**: Monitor method execution time
5. **Security Issues**: Validate all inputs and outputs

## 🎯 Key Takeaways

1. **DDP Protocol**: Methods use Meteor's DDP for client-server communication
2. **Permission-Based**: All methods check user permissions
3. **Input Validation**: All inputs are validated before processing
4. **Error Handling**: Comprehensive error handling and logging
5. **Real-time Updates**: Methods trigger real-time updates via streamers

The methods system provides **secure**, **performant**, and **maintainable** client-server communication in Rocket.Chat. 