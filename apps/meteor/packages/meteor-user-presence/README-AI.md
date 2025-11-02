# Meteor User Presence Package - Rocket.Chat Meteor Package

## Overview

The `meteor-user-presence` package is a sophisticated user presence tracking system designed for Meteor applications. It provides real-time monitoring of user online/offline status, away detection, and presence state management. This package is essential for chat applications like Rocket.Chat, enabling users to see who is currently online and their activity status.

## What This Package Does

### Primary Purpose
- **User Status Tracking**: Monitors and tracks user online/offline status in real-time
- **Away Detection**: Automatically detects when users become inactive or away
- **Presence Management**: Manages user presence states and transitions
- **Real-time Updates**: Provides reactive presence updates to all connected clients
- **Activity Monitoring**: Tracks user activity through various interaction events

### Key Features
- **Automatic Away Detection**: Configurable timeout-based away detection
- **Activity Event Handling**: Monitors mouse, keyboard, and touch interactions
- **Window Focus Management**: Tracks window focus/blur events
- **Connection Status Monitoring**: Integrates with Meteor's connection status
- **Debounced Status Updates**: Prevents excessive status update calls
- **Callback System**: Extensible callback system for status changes

## How It Works

### Architecture Overview
```mermaid
graph TD
    A[User Activity] --> B[Event Listeners]
    B --> C[Activity Detection]
    C --> D[Timer Management]
    D --> E[Status Update]
    E --> F[Meteor Method Call]
    F --> G[Server Update]
    G --> H[Client Notification]
    
    I[Connection Status] --> J[Tracker Autorun]
    J --> K[Connection Monitoring]
    K --> L[Status Synchronization]
    
    M[Window Events] --> N[Focus/Blur Detection]
    N --> O[Status Change]
    O --> E
```

### Core Components

#### 1. Package Configuration (`package.js`)
- **Dependencies**: Uses `tracker`, `check`, and `ecmascript`
- **Client-Side Only**: Only runs on the client side
- **NPM Dependencies**: Includes `colors` package for status coloring

#### 2. Client Implementation (`client/client.js`)
- **UserPresence Object**: Main API for presence management
- **Event Listeners**: DOM event monitoring for user activity
- **Timer Management**: Away detection timer system
- **Meteor Methods**: Server communication for status updates

#### 3. Utility Functions (`client/utils.js`)
- **Debounce Function**: Prevents excessive function calls
- **Performance Optimization**: Efficient event handling

## Detailed Flow

### 1. User Presence Initialization Flow
```mermaid
sequenceDiagram
    participant User as User
    participant Client as Client
    participant UserPresence as UserPresence
    participant Server as Server
    participant Timer as Timer System
    
    User->>Client: Start application
    Client->>UserPresence: Initialize presence
    UserPresence->>UserPresence: Setup event listeners
    UserPresence->>Timer: Start away timer
    UserPresence->>Server: Set initial status
    Timer->>UserPresence: Timer expires
    UserPresence->>Server: Update to away status
```

### 2. Activity Detection Flow
```mermaid
sequenceDiagram
    participant Event as User Event
    participant Listener as Event Listener
    participant UserPresence as UserPresence
    participant Timer as Timer
    participant Server as Server
    
    Event->>Listener: Mouse/Keyboard/Touch
    Listener->>UserPresence: Activity detected
    UserPresence->>Timer: Restart timer
    UserPresence->>Server: Update to online
    Timer->>UserPresence: Timer running
    Timer->>UserPresence: Timer expires
    UserPresence->>Server: Update to away
```

### 3. Connection Status Flow
```mermaid
graph LR
    A[Connection Change] --> B[Tracker Autorun]
    B --> C[Status Update]
    C --> D[Timer Management]
    D --> E[Server Sync]
    E --> F[Client Update]
```

## Core Implementation

### Package Configuration
```javascript
// Package.js configuration
Package.describe({
    name: 'rocketchat:user-presence',    // Package identifier
    summary: 'Track user status',        // Package description
    version: '2.6.3',                   // Package version
    git: 'https://github.com/Konecty/meteor-user-presence', // Source repository
});

Package.onUse(function (api) {
    // Use tracker for reactivity
    api.use('tracker');
    
    // Use check for parameter validation
    api.use('check');
    
    // Use ecmascript for modern JavaScript support
    api.use('ecmascript');
    
    // Set client/client.js as the main module (client-side only)
    api.mainModule('client/client.js', 'client');
});

// NPM dependencies
Npm.depends({
    colors: '1.3.2',                    // Color utilities for status display
});
```

### UserPresence Object Implementation
```javascript
// Main UserPresence object with configuration and methods
export const UserPresence = {
    // Configuration options
    awayTime: 60000,                    // Away timeout in milliseconds (1 minute)
    awayOnWindowBlur: false,            // Set away when window loses focus
    callbacks: [],                      // Array of status change callbacks
    connected: true,                    // Current connection status
    started: false,                     // Whether presence tracking has started
    userId: null,                       // Current user ID

    /**
     * Register a callback for status changes
     * The callback will receive the following parameters: user, status
     */
    onSetUserStatus(callback) {
        // Add callback to the callbacks array
        this.callbacks.push(callback);
    },

    /**
     * Execute all registered callbacks with user and status
     */
    runCallbacks(user, status) {
        // Iterate through all callbacks and execute them
        this.callbacks.forEach(function (callback) {
            callback.call(null, user, status);
        });
    },

    /**
     * Start the away detection timer
     */
    startTimer() {
        // Stop any existing timer first
        UserPresence.stopTimer();
        
        // Only start timer if awayTime is configured
        if (!UserPresence.awayTime) {
            return;
        }
        
        // Set timeout to trigger away status
        timer = setTimeout(UserPresence.setAway, UserPresence.awayTime);
    },

    /**
     * Stop the away detection timer
     */
    stopTimer() {
        // Clear the existing timer
        clearTimeout(timer);
    },

    /**
     * Restart the away detection timer
     */
    restartTimer() {
        // Stop current timer and start a new one
        UserPresence.startTimer();
    },

    // Timer callback functions
    setAway: () => setUserPresence('away'),      // Set user status to away
    setOnline: () => setUserPresence('online'),  // Set user status to online

    /**
     * Start presence tracking for a user
     * @param {string} userId - The user ID to track
     */
    start(userId) {
        // After first call, overwrite start function to only call startTimer
        // This prevents multiple initializations
        this.start = () => {
            this.startTimer();
        };
        
        // Store the user ID
        this.userId = userId;

        // Register a tracker on connection status
        // This automatically updates when connection status changes
        Tracker.autorun(() => {
            const { connected } = Meteor.status();
            this.connected = connected;
            
            if (connected) {
                // Connection restored, start timer and set online
                this.startTimer();
                status = 'online';
                return;
            }
            
            // Connection lost, stop timer and set offline
            this.stopTimer();
            status = 'offline';
        });

        // Add event listeners for user activity
        // These events indicate the user is active
        ['mousemove', 'mousedown', 'touchend', 'keydown'].forEach((key) => {
            document.addEventListener(key, this.setOnline);
        });

        // Monitor window focus events
        window.addEventListener('focus', this.setOnline);

        // Optionally set away when window loses focus
        if (this.awayOnWindowBlur === true) {
            window.addEventListener('blur', this.setAway);
        }
    },
};
```

### Status Update Function with Debouncing
```javascript
// Debounced function for updating user presence status
// This prevents excessive server calls during rapid user activity
const setUserPresence = debounce(async (newStatus) => {
    // Don't update if not connected or status hasn't changed
    if (!UserPresence.connected || newStatus === status) {
        UserPresence.startTimer();
        return;
    }
    
    // Update status based on the new status
    switch (newStatus) {
        case 'online':
            // Call server method to set user online
            await Meteor.callAsync('UserPresence:online', UserPresence.userId);
            break;
            
        case 'away':
            // Call server method to set user away
            await Meteor.callAsync('UserPresence:away', UserPresence.userId);
            // Stop the timer when user is away
            UserPresence.stopTimer();
            break;
            
        default:
            // Unknown status, do nothing
            return;
    }
    
    // Update local status
    status = newStatus;
}, 1000); // 1 second debounce delay
```

### Meteor Methods for Server Communication
```javascript
// Server-side methods for updating user presence
Meteor.methods({
    /**
     * Set the default status for a user
     * @param {string} status - The status to set as default
     */
    async 'UserPresence:setDefaultStatus'(status) {
        // Validate the status parameter
        check(status, String);
        
        // Update user's default status in the database
        await Meteor.users.updateAsync(
            { _id: Meteor.userId() }, 
            { $set: { status, statusDefault: status } }
        );
    },

    /**
     * Set user status to online
     */
    async 'UserPresence:online'() {
        // Get current user
        const user = await Meteor.userAsync();
        
        // Only update if user exists and status needs changing
        if (user && user.status !== 'online' && user.statusDefault === 'online') {
            await Meteor.users.updateAsync(
                { _id: Meteor.userId() }, 
                { $set: { status: 'online' } }
            );
        }
        
        // Execute callbacks with user and online status
        UserPresence.runCallbacks(user, 'online');
    },

    /**
     * Set user status to away
     */
    async 'UserPresence:away'() {
        // Get current user
        const user = await Meteor.userAsync();
        
        // Execute callbacks with user and away status
        UserPresence.runCallbacks(user, 'away');
    },
});
```

### Utility Functions
```javascript
// Debounce utility function to prevent excessive function calls
export function debounce(func, wait) {
    let timeout;  // Store timeout reference

    // Return debounced function
    return (...args) => {
        // Clear existing timeout
        if (timeout) clearTimeout(timeout);
        
        // Set new timeout
        timeout = setTimeout(() => func(...args), wait);
    };
}
```

## Usage Examples

### 1. Basic Implementation
```javascript
// Import the UserPresence object
import { UserPresence } from 'meteor/rocketchat:user-presence';

// Start presence tracking for the current user
UserPresence.start(Meteor.userId());

// Register callback for status changes
UserPresence.onSetUserStatus((user, status) => {
    console.log(`User ${user.username} is now ${status}`);
    
    // Update UI based on status
    if (status === 'online') {
        showOnlineIndicator(user);
    } else if (status === 'away') {
        showAwayIndicator(user);
    }
});
```

### 2. Custom Configuration
```javascript
// Customize presence behavior
UserPresence.awayTime = 300000;        // 5 minutes away timeout
UserPresence.awayOnWindowBlur = true;  // Set away when window loses focus

// Start tracking
UserPresence.start(Meteor.userId());
```

### 3. Advanced Status Handling
```javascript
// Custom status change handling
UserPresence.onSetUserStatus((user, status) => {
    // Update user list in real-time
    updateUserStatus(user._id, status);
    
    // Show notifications for important status changes
    if (status === 'online' && user._id === 'importantUserId') {
        showNotification(`${user.username} is now online`);
    }
    
    // Update presence indicators
    updatePresenceIndicators(user._id, status);
    
    // Log status changes for analytics
    logStatusChange(user._id, status, new Date());
});

// Custom status update function
function updateUserStatus(userId, status) {
    // Update local user collection
    const user = Users.findOne(userId);
    if (user) {
        Users.update(userId, { $set: { status } });
    }
    
    // Update UI components
    updateUserList();
    updateChatStatus();
}
```

### 4. Integration with UI Components
```javascript
// React component example
import React, { useState, useEffect } from 'react';
import { UserPresence } from 'meteor/rocketchat:user-presence';

function UserStatusIndicator({ userId }) {
    const [status, setStatus] = useState('offline');
    
    useEffect(() => {
        // Register callback for this specific user
        const callback = (user, userStatus) => {
            if (user._id === userId) {
                setStatus(userStatus);
            }
        };
        
        UserPresence.onSetUserStatus(callback);
        
        // Cleanup callback on unmount
        return () => {
            const index = UserPresence.callbacks.indexOf(callback);
            if (index > -1) {
                UserPresence.callbacks.splice(index, 1);
            }
        };
    }, [userId]);
    
    return (
        <div className={`status-indicator ${status}`}>
            <span className="status-dot"></span>
            <span className="status-text">{status}</span>
        </div>
    );
}
```

## Configuration Options

### UserPresence Properties
```javascript
// Configurable properties
UserPresence.awayTime = 60000;              // Away timeout (milliseconds)
UserPresence.awayOnWindowBlur = false;      // Away on window blur
UserPresence.callbacks = [];                // Status change callbacks
UserPresence.connected = true;              // Connection status
UserPresence.started = false;               // Tracking started flag
UserPresence.userId = null;                 // Current user ID
```

### Event Listeners
The package automatically monitors these events:
- **Mouse Events**: `mousemove`, `mousedown`
- **Touch Events**: `touchend`
- **Keyboard Events**: `keydown`
- **Window Events**: `focus`, `blur` (optional)

### Timer Configuration
```javascript
// Customize away detection timing
UserPresence.awayTime = 300000;        // 5 minutes
UserPresence.awayTime = 600000;        // 10 minutes
UserPresence.awayTime = 0;             // Disable away detection

// Custom timer behavior
UserPresence.startTimer();              // Start away timer
UserPresence.stopTimer();               // Stop away timer
UserPresence.restartTimer();            // Restart away timer
```

## Performance Considerations

### Event Handling Optimization
```javascript
// The package uses debouncing to prevent excessive server calls
// Status updates are debounced by 1 second by default

// Custom debounce timing
const setUserPresence = debounce(async (newStatus) => {
    // Status update logic
}, 2000); // 2 second debounce
```

### Memory Management
```javascript
// Properly clean up callbacks to prevent memory leaks
const cleanup = () => {
    // Remove specific callback
    const index = UserPresence.callbacks.indexOf(myCallback);
    if (index > -1) {
        UserPresence.callbacks.splice(index, 1);
    }
};

// Clean up on component unmount
useEffect(() => {
    return cleanup;
}, []);
```

### Connection Monitoring
```javascript
// The package automatically handles connection status changes
// No manual connection monitoring required

// Custom connection handling
Tracker.autorun(() => {
    const { connected } = Meteor.status();
    
    if (connected) {
        // Connection restored
        UserPresence.startTimer();
    } else {
        // Connection lost
        UserPresence.stopTimer();
    }
});
```

## Error Handling and Debugging

### Common Issues
1. **Status Not Updating**: Check if UserPresence.start() was called
2. **Callbacks Not Firing**: Verify callback registration
3. **Timer Issues**: Check awayTime configuration
4. **Connection Problems**: Monitor Meteor connection status

### Debug Information
```javascript
// Enable debug logging
UserPresence.onSetUserStatus((user, status) => {
    console.log('Status change:', {
        userId: user._id,
        username: user.username,
        status: status,
        timestamp: new Date(),
        connection: UserPresence.connected
    });
});

// Debug timer behavior
const originalStartTimer = UserPresence.startTimer;
UserPresence.startTimer = function() {
    console.log('Timer started, awayTime:', this.awayTime);
    originalStartTimer.call(this);
};

const originalStopTimer = UserPresence.stopTimer;
UserPresence.stopTimer = function() {
    console.log('Timer stopped');
    originalStopTimer.call(this);
};
```

### Error Handling
```javascript
// Wrap status updates in try-catch
const setUserPresence = debounce(async (newStatus) => {
    try {
        if (!UserPresence.connected || newStatus === status) {
            UserPresence.startTimer();
            return;
        }
        
        switch (newStatus) {
            case 'online':
                await Meteor.callAsync('UserPresence:online', UserPresence.userId);
                break;
            case 'away':
                await Meteor.callAsync('UserPresence:away', UserPresence.userId);
                UserPresence.stopTimer();
                break;
        }
        
        status = newStatus;
    } catch (error) {
        console.error('Status update failed:', error);
        // Implement fallback behavior
    }
}, 1000);
```

## Testing and Quality Assurance

### Testing Scenarios
1. **Status Transitions**: Test online → away → online transitions
2. **Timer Behavior**: Test away detection timing
3. **Event Handling**: Test user activity detection
4. **Connection Changes**: Test connection loss/recovery
5. **Callback Execution**: Test status change callbacks

### Test Implementation
```javascript
// Example test for presence tracking
Tinytest.add('UserPresence - Status Tracking', function (test) {
    // Test initial state
    test.equal(UserPresence.started, false);
    test.equal(UserPresence.userId, null);
    
    // Test start function
    UserPresence.start('testUserId');
    test.equal(UserPresence.userId, 'testUserId');
    test.equal(UserPresence.started, true);
});

// Test timer functionality
Tinytest.add('UserPresence - Timer Management', function (test) {
    UserPresence.awayTime = 100; // 100ms for testing
    
    // Test timer start
    UserPresence.startTimer();
    test.isTrue(!!timer);
    
    // Test timer stop
    UserPresence.stopTimer();
    test.isTrue(!timer);
});
```

## Best Practices

### Development
1. **Callback Management**: Always clean up callbacks to prevent memory leaks
2. **Error Handling**: Implement proper error handling for status updates
3. **Configuration**: Set appropriate away timeouts for your application
4. **Testing**: Test presence behavior in various scenarios

### Production
1. **Performance Monitoring**: Monitor callback execution performance
2. **Memory Monitoring**: Watch for memory leaks from uncleaned callbacks
3. **Status Validation**: Validate status values before processing
4. **Connection Handling**: Handle connection issues gracefully

### Integration
1. **UI Updates**: Use callbacks to update UI components
2. **State Management**: Integrate with your application's state management
3. **Real-time Features**: Leverage presence for real-time features
4. **User Experience**: Provide clear visual indicators for user status

## Troubleshooting

### Common Issues

#### 1. Status Not Updating
```javascript
// Check if presence tracking is started
if (!UserPresence.started) {
    UserPresence.start(Meteor.userId());
}

// Verify callback registration
console.log('Registered callbacks:', UserPresence.callbacks.length);

// Check connection status
console.log('Connected:', UserPresence.connected);
```

#### 2. Away Detection Not Working
```javascript
// Check away time configuration
console.log('Away time:', UserPresence.awayTime);

// Verify timer is running
console.log('Timer active:', !!timer);

// Test manual away setting
UserPresence.setAway();
```

#### 3. Callbacks Not Executing
```javascript
// Verify callback registration
const callback = (user, status) => console.log('Status:', status);
UserPresence.onSetUserStatus(callback);

// Check if callbacks array contains the callback
console.log('Callbacks:', UserPresence.callbacks);

// Test callback execution
UserPresence.runCallbacks({ username: 'test' }, 'online');
```

### Debug Commands
```bash
# Check package installation
meteor list | grep rocketchat:user-presence

# View package versions
meteor show rocketchat:user-presence

# Check client console for presence logs
# Look for status change messages
```

## Future Enhancements

### Planned Features
- **Custom Status Types**: Support for custom presence statuses
- **Status Persistence**: Persistent status across sessions
- **Advanced Away Detection**: Machine learning-based away detection
- **Mobile Optimization**: Mobile-specific presence handling

### Integration Improvements
- **Modern Frameworks**: Better integration with React, Vue, etc.
- **State Management**: Integration with Redux, MobX, etc.
- **Real-time Systems**: Enhanced real-time presence features
- **Analytics**: Presence analytics and insights

## Conclusion

The `meteor-user-presence` package provides essential user presence tracking functionality for Rocket.Chat applications. Its sophisticated event monitoring, timer management, and real-time status updates make it a crucial component for chat and collaboration applications.

Understanding the package's architecture, event handling, and callback system is essential for developers building real-time applications with user presence features. The package's ability to automatically detect user activity and manage presence states provides the foundation for engaging user experiences.

The package demonstrates a well-designed approach to user presence tracking, balancing performance, reliability, and ease of use. Its integration with Meteor's reactivity system and connection management makes it an excellent choice for applications requiring real-time user status information. 