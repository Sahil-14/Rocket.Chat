# Bot Helpers Module - Bot Development Utilities

## Overview
The `bot-helpers/` module provides comprehensive utilities and helper functions for bot development in Rocket.Chat. This module offers a structured approach to bot interactions, providing shortcuts for common operations like user management, role management, and user data retrieval. It's designed to simplify bot development by abstracting complex operations into simple method calls.

## 🏗️ Architecture

### Core Components

#### 1. **BotHelpers Class** (`server/index.ts`)
The main bot utilities class that provides:
- **User management**: Add/remove users from rooms and roles
- **User data retrieval**: Access to user information with configurable fields
- **Reactive cursors**: MongoDB cursors that stay reactive to data changes
- **Permission validation**: Role-based access control for bot operations
- **Method abstraction**: Simplified interface for common bot operations

```typescript
// Main BotHelpers class for bot development utilities
class BotHelpers {
    private queries: {
        online: Filter<IUser>;                              // Query for online users
        users: Filter<IUser>;                               // Query for all users (excluding bots)
    };

    private userFields: Record<string, 1>;                   // Configurable user fields to retrieve
    private _allUsers: FindCursor<IUser>;                    // Cursor for all users
    private _onlineUsers: FindCursor<IUser>;                 // Cursor for online users

    constructor() {
        this.queries = {
            online: { status: { $ne: UserStatus.OFFLINE } }, // Users not offline
            users: { roles: { $not: { $all: ['bot'] } } },   // Users without bot role
        };
    }
}
```

#### 2. **Cursor Management System**
Manages reactive MongoDB cursors for efficient data access:

```typescript
// Setup collection cursors with configurable fields
setupCursors(fieldsSetting: string | string[]) {
    this.userFields = {};                                    // Initialize field projection
    
    if (typeof fieldsSetting === 'string') {
        fieldsSetting = fieldsSetting.split(',');             // Split comma-separated fields
    }
    
    // Build field projection object
    fieldsSetting.forEach((n) => {
        this.userFields[n.trim()] = 1;                       // Include field in projection
    });
    
    // Create reactive cursors with field projection
    this._allUsers = Users.find(this.queries.users, { projection: this.userFields });           // All users cursor
    this._onlineUsers = Users.find({ $and: [this.queries.users, this.queries.online] }, { projection: this.userFields }); // Online users cursor
}

// Benefits of cursor management:
// - Reactive data updates
// - Configurable field projection
// - Memory-efficient data access
// - Real-time data synchronization
```

#### 3. **Request Method System**
Provides a unified interface for accessing bot helper properties and methods:

```typescript
// Generic request method for accessing properties or calling methods
async request(prop: keyof this, ...params: unknown[]): Promise<any> {
    const p = this[prop];                                    // Get property or method
    
    if (typeof p === 'undefined') {
        return null;                                          // Property doesn't exist
    }
    
    if (typeof p === 'function') {
        return p(...params);                                  // Call method with parameters
    }
    
    return p;                                                 // Return property value
}

// This enables:
// - Dynamic property access
// - Method invocation with parameters
// - Unified interface for all bot helpers
// - Flexible bot request handling
```

## 🔧 Core Functionality

### **User Management Operations**
Comprehensive user management capabilities:

```typescript
// Add user to role
async addUserToRole(userName: string, roleId: string, userId: string): Promise<void> {
    await addUserToRole(userId, roleId, userName);            // Add user to specified role
}

// Remove user from role
async removeUserFromRole(userName: string, roleId: string, userId: string): Promise<void> {
    await removeUserFromRole(userId, roleId, userName);       // Remove user from specified role
}

// Add user to room
async addUserToRoom(userName: string, room: string): Promise<void> {
    const foundRoom = await Rooms.findOneByIdOrName(room);    // Find room by ID or name
    
    if (!foundRoom) {
        throw new Meteor.Error('invalid-channel');            // Room not found
    }
    
    const userId = Meteor.userId();                           // Get current user ID
    if (!userId) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'addUserToRoom' });
    }
    
    await addUsersToRoomMethod(userId, {                      // Add user to room
        rid: foundRoom._id,
        users: [userName],
    });
}

// Remove user from room
async removeUserFromRoom(userName: string, room: string) {
    const foundRoom = await Rooms.findOneByIdOrName(room);    // Find room by ID or name
    
    if (!foundRoom) {
        throw new Meteor.Error('invalid-channel');            // Room not found
    }
    
    const userId = Meteor.userId();                           // Get current user ID
    if (!userId) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user');
    }
    
    await removeUserFromRoomMethod(userId, { rid: foundRoom._id, username: userName }); // Remove user from room
}
```

### **User Data Retrieval**
Configurable user data access with field projection:

```typescript
// Getter for all users with configurable fields
get allUsers() {
    if (!Object.keys(this.userFields).length) {               // Check if fields are configured
        this.requestError();                                  // Throw error if no fields configured
        return false;
    }
    return this._allUsers.toArray();                          // Return all users as array
}

// Getter for online users with configurable fields
get onlineUsers() {
    if (!Object.keys(this.userFields).length) {               // Check if fields are configured
        this.requestError();                                  // Throw error if no fields configured
        return false;
    }
    return this._onlineUsers.toArray();                       // Return online users as array
}

// Getter for all usernames
get allUsernames() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('username')) {    // Check if username field is enabled
            this.requestError();                              // Throw error if username not available
            return false;
        }
        return (await this._allUsers.toArray()).map((user) => user.username); // Extract usernames
    })();
}

// Getter for online usernames
get onlineUsernames() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('username')) {    // Check if username field is enabled
            this.requestError();                              // Throw error if username not available
            return false;
        }
        return (await this._onlineUsers.toArray()).map((user) => user.username); // Extract online usernames
    })();
}

// Getter for all user names
get allNames() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('name')) {        // Check if name field is enabled
            this.requestError();                              // Throw error if name not available
            return false;
        }
        return (await this._allUsers.toArray()).map((user) => user.name); // Extract display names
    })();
}

// Getter for online user names
get onlineNames() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('name')) {        // Check if name field is enabled
            this.requestError();                              // Throw error if name not available
            return false;
        }
        return (await this._onlineUsers.toArray()).map((user) => user.name); // Extract online display names
    })();
}

// Getter for all user IDs with usernames
get allIDs() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('_id') || !this.userFields.hasOwnProperty('username')) {
            this.requestError();                              // Throw error if required fields not available
            return false;
        }
        return (await this._allUsers.toArray()).map((user) => ({ id: user._id, name: user.username })); // Extract ID and username
    })();
}

// Getter for online user IDs with usernames
get onlineIDs() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('_id') || !this.userFields.hasOwnProperty('username')) {
            this.requestError();                              // Throw error if required fields not available
            return false;
        }
        return (await this._onlineUsers.toArray()).map((user) => ({ id: user._id, name: user.username })); // Extract online ID and username
    })();
}
```

## 🔄 Bot Request System

### **Meteor Method Integration**
Integrates with Meteor's method system for secure bot operations:

```typescript
// Bot request method for accessing bot helpers
Meteor.methods<ServerMethods>({
    async botRequest(...args) {
        const userID = Meteor.userId();                       // Get current user ID
        
        if (userID && (await hasRoleAsync(userID, 'bot'))) {  // Check if user has bot role
            return botHelpers.request(...args, userID);       // Execute bot helper request
        }
        
        throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'botRequest' }); // Throw error for non-bot users
    },
});

// Server methods interface
interface ServerMethods {
    botRequest: (prop: keyof BotHelpers, ...params: unknown[]) => Promise<unknown>; // Bot request method signature
}
```

### **Error Handling**
Comprehensive error handling for bot operations:

```typescript
// Generic error for insufficient property access
requestError() {
    throw new Meteor.Error('error-not-allowed', 'Bot request not allowed', {
        method: 'botRequest',                                 // Method name for debugging
        action: 'bot_request',                                // Action identifier
    });
}

// Error handling features:
// - Permission validation
// - Field availability checking
// - Method access control
// - Detailed error messages
```

## ⚙️ Configuration & Settings

### **User Fields Configuration**
Configurable user fields through Rocket.Chat settings:

```typescript
// Watch for user fields setting changes
settings.watch<string>('BotHelpers_userFields', (value) => {
    botHelpers.setupCursors(value);                          // Update cursors when setting changes
});

// Example field configurations:
const fieldExamples = {
    basic: 'username,name,status',                           // Basic user information
    detailed: 'username,name,status,emails,roles',           // Detailed user information
    minimal: 'username',                                     // Username only
    complete: 'username,name,status,emails,roles,lastLogin', // Complete user profile
};

// Field configuration benefits:
// - Memory optimization
// - Performance tuning
// - Data privacy control
// - Customizable bot responses
```

### **Query Configuration**
Predefined queries for different user categories:

```typescript
// Query definitions for user filtering
this.queries = {
    online: { status: { $ne: UserStatus.OFFLINE } },         // Users not offline
    users: { roles: { $not: { $all: ['bot'] } } },           // Users without bot role
};

// Query benefits:
// - Automatic bot exclusion
// - Online status filtering
// - Role-based filtering
// - Consistent data access
```

## 🚀 Usage Examples

### **Basic Bot Helper Usage**
```typescript
// Basic bot helper setup
import { BotHelpers } from './bot-helpers';

// Create bot helpers instance
const botHelpers = new BotHelpers();

// Setup cursors with specific fields
botHelpers.setupCursors(['username', 'name', 'status']);

// Access user data
const allUsers = botHelpers.allUsers;                        // Get all users
const onlineUsers = botHelpers.onlineUsers;                  // Get online users
const usernames = await botHelpers.allUsernames;             // Get all usernames
```

### **Hubot Integration Example**
```javascript
// Hubot script using bot helpers
robot.hear(/who is online/i, (res) => {
    const promise = robot.adapter.callMethod('botRequest', 'onlineNames');
    
    promise.then((result) => {
        if (result.length > 0) {
            // Format names with proper grammar
            const names = result.join(', ').replace(/,(?=[^,]*$)/, ' and ');
            const verb = result.length === 1 ? 'is' : 'are';
            res.send(`${names} ${verb} currently online`);
        } else {
            res.send("Nobody is currently online... *cricket sound*");
        }
    }).catch((error) => {
        res.send("Uh, sorry I don't know, something's not working");
    });
});
```

### **Advanced Bot Operations**
```typescript
// Advanced bot operations with user management
async function botUserManagement() {
    try {
        // Add user to room
        await botHelpers.addUserToRoom('john_doe', 'general');
        
        // Add user to role
        await botHelpers.addUserToRole('john_doe', 'moderator', 'bot_user_id');
        
        // Get online users for moderation
        const onlineUsers = botHelpers.onlineUsers;
        const onlineUsernames = await botHelpers.onlineUsernames;
        
        console.log(`Online users: ${onlineUsernames.join(', ')}`);
        
    } catch (error) {
        console.error('Bot operation failed:', error);
    }
}
```

## 🔍 Error Handling

### **Permission Validation**
Comprehensive permission checking for bot operations:

```typescript
// Permission validation in bot operations
async addUserToRoom(userName: string, room: string): Promise<void> {
    const foundRoom = await Rooms.findOneByIdOrName(room);    // Validate room exists
    
    if (!foundRoom) {
        throw new Meteor.Error('invalid-channel');            // Room validation error
    }
    
    const userId = Meteor.userId();                           // Validate current user
    if (!userId) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'addUserToRoom' });
    }
    
    // Execute operation with validated parameters
    await addUsersToRoomMethod(userId, {
        rid: foundRoom._id,
        users: [userName],
    });
}

// Error handling features:
// - Room existence validation
// - User authentication checking
// - Method-specific error context
// - Detailed error messages
```

### **Field Availability Checking**
Ensures required fields are available before data access:

```typescript
// Field availability checking in getters
get allUsernames() {
    return (async () => {
        if (!this.userFields.hasOwnProperty('username')) {    // Check username field availability
            this.requestError();                              // Throw error if field not available
            return false;
        }
        return (await this._allUsers.toArray()).map((user) => user.username); // Safe field access
    })();
}

// Field validation benefits:
// - Prevents runtime errors
// - Ensures data consistency
// - Improves error messages
// - Maintains system stability
```

## 📊 Performance & Optimization

### **Reactive Cursors**
Efficient data access with reactive updates:

```typescript
// Reactive cursor setup for real-time data
this._allUsers = Users.find(this.queries.users, { projection: this.userFields });           // All users cursor
this._onlineUsers = Users.find({ $and: [this.queries.users, this.queries.online] }, { projection: this.userFields }); // Online users cursor

// Cursor benefits:
// - Real-time data updates
// - Memory-efficient data access
// - Automatic reactivity
// - Optimized database queries
```

### **Field Projection**
Configurable field projection for performance optimization:

```typescript
// Field projection for optimized data retrieval
setupCursors(fieldsSetting: string | string[]) {
    this.userFields = {};                                    // Initialize projection object
    
    fieldsSetting.forEach((n) => {
        this.userFields[n.trim()] = 1;                       // Include only specified fields
    });
    
    // Create cursors with field projection
    this._allUsers = Users.find(this.queries.users, { projection: this.userFields });
}

// Projection benefits:
// - Reduced memory usage
// - Faster data transfer
// - Network optimization
// - Customizable data access
```

## 🔐 Security Features

### **Role-Based Access Control**
Ensures only bots can access helper functions:

```typescript
// Bot role validation in Meteor method
async botRequest(...args) {
    const userID = Meteor.userId();                           // Get current user ID
    
    if (userID && (await hasRoleAsync(userID, 'bot'))) {     // Validate bot role
        return botHelpers.request(...args, userID);           // Execute bot helper request
    }
    
    throw new Meteor.Error('error-invalid-user', 'Invalid user', { method: 'botRequest' }); // Security error
}

// Security features:
// - Bot role validation
// - User authentication checking
// - Method access control
// - Permission enforcement
```

### **Input Validation**
Comprehensive input validation for bot operations:

```typescript
// Input validation in user management
async addUserToRoom(userName: string, room: string): Promise<void> {
    if (!userName || !room) {                                // Validate input parameters
        throw new Meteor.Error('error-invalid-params', 'Invalid parameters');
    }
    
    const foundRoom = await Rooms.findOneByIdOrName(room);    // Validate room existence
    if (!foundRoom) {
        throw new Meteor.Error('invalid-channel');            // Room validation error
    }
    
    // Continue with validated parameters
}

// Validation benefits:
// - Prevents invalid operations
// - Ensures data integrity
// - Improves error handling
// - Maintains system security
```

## 📚 Related Modules

### **Dependencies**
- **`authorization/`**: Role and permission management
- **`lib/`**: Core library functions
- **`models/`**: User and room data access
- **`settings/`**: Configuration management

### **Integration Points**
- **`meteor/`**: Meteor framework integration
- **`hubot-rocketchat/`**: Hubot adapter integration
- **`bot/`**: Bot system integration
- **`api/`**: REST API endpoints

## 🎯 Use Cases

### **Bot Development**
- **Hubot scripts**: Simplified bot operations
- **Custom bots**: User management utilities
- **Automation**: Automated user operations
- **Moderation**: Bot-assisted moderation

### **User Management**
- **Role management**: Add/remove user roles
- **Room management**: Add/remove users from rooms
- **User queries**: Efficient user data retrieval
- **Status monitoring**: Online user tracking

### **Integration Scenarios**
- **Third-party bots**: External bot integration
- **Workflow automation**: Automated user workflows
- **Administration**: Bot-assisted administration
- **Monitoring**: User activity monitoring

## 🔧 Troubleshooting

### **Common Issues**

#### **Field Configuration Errors**
```typescript
// Check field configuration
if (!Object.keys(this.userFields).length) {
    console.error('No user fields configured');
    this.requestError();
}

// Common solutions:
// - Verify BotHelpers_userFields setting
// - Check field names for typos
// - Ensure fields exist in user schema
// - Review field configuration format
```

#### **Permission Errors**
```typescript
// Check bot role assignment
const userID = Meteor.userId();
const hasBotRole = await hasRoleAsync(userID, 'bot');

if (!hasBotRole) {
    console.error('User does not have bot role');
    throw new Meteor.Error('error-invalid-user', 'Bot role required');
}

// Common solutions:
// - Verify user has bot role
// - Check role assignment
// - Review permission settings
// - Ensure proper authentication
```

#### **Cursor Setup Issues**
```typescript
// Debug cursor setup
console.log('User fields:', this.userFields);
console.log('Queries:', this.queries);
console.log('All users cursor:', this._allUsers);
console.log('Online users cursor:', this._onlineUsers);

// Common solutions:
// - Check field configuration
// - Verify query syntax
// - Review database connectivity
// - Check user permissions
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging
console.log('Bot helpers initialization:', this.name);
console.log('User fields configuration:', this.userFields);
console.log('Query definitions:', this.queries);
console.log('Cursor status:', {
    allUsers: this._allUsers ? 'active' : 'inactive',
    onlineUsers: this._onlineUsers ? 'active' : 'inactive'
});
```

## 📖 API Reference

### **Core Methods**
- `setupCursors(fieldsSetting)`: Configure user field cursors
- `request(prop, ...params)`: Generic request handler
- `addUserToRole(userName, roleId, userId)`: Add user to role
- `removeUserFromRole(userName, roleId, userId)`: Remove user from role
- `addUserToRoom(userName, room)`: Add user to room
- `removeUserFromRoom(userName, room)`: Remove user from room

### **Getter Properties**
- `allUsers`: All users with configured fields
- `onlineUsers`: Online users with configured fields
- `allUsernames`: All usernames array
- `onlineUsernames`: Online usernames array
- `allNames`: All display names array
- `onlineNames`: Online display names array
- `allIDs`: All user IDs with usernames
- `onlineIDs`: Online user IDs with usernames

### **Configuration Options**
- `BotHelpers_userFields`: Comma-separated user fields
- `queries`: User filtering queries
- `userFields`: Field projection configuration

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced queries**: Complex user filtering
- **Batch operations**: Bulk user management
- **Event hooks**: User change notifications
- **Analytics**: User activity metrics

### **Performance Improvements**
- **Cursor optimization**: Enhanced cursor management
- **Field caching**: Intelligent field caching
- **Query optimization**: Advanced query optimization
- **Memory management**: Improved memory usage

---

*The Bot Helpers module provides a powerful and flexible foundation for bot development in Rocket.Chat, offering comprehensive user management utilities, efficient data access, and secure bot operations while maintaining performance and security standards.* 