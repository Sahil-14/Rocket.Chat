# Rocket.Chat UI System

## Overview
The UI system provides the foundational user interface components and utilities for Rocket.Chat. It manages chat message handling, user interactions, and core UI functionality that powers the entire application.

## Architecture

```
UI System
├── ChatMessages (Core chat functionality)
├── UserAction (User activity management)
├── CodeMirror (Code editing components)
└── RecorderJS (Audio recording capabilities)
```

## Core Components

### 1. ChatMessages Class
The central component that manages all chat-related functionality including message editing, reactions, and user interactions.

**Key Features:**
- Message editing and navigation
- Reaction management
- Slash command processing
- File upload handling
- Read state management

**Core Methods:**
```typescript
// Manages the composer API for message input
public setComposerAPI = (composer?: ComposerAPI): void => {
    this.composer?.release();           // Safely release previous composer
    this.composer = composer;           // Set new composer instance
};

// Handles message editing navigation to previous messages
public messageEditing: ChatAPI['messageEditing'] = {
    toPreviousMessage: async () => {
        if (!this.composer) return;     // Early return if no composer
        
        if (!this.currentEditing) {     // Start editing mode if not currently editing
            let lastMessage = await this.data.findPreviousOwnMessage();
            
            // Skip video conference messages (they cannot be edited)
            if (lastMessage && isVideoConfMessage(lastMessage)) {
                lastMessage = await this.data.findPreviousOwnMessage(lastMessage);
            }
            
            if (lastMessage) {
                await this.data.saveDraft(undefined, this.composer.text);  // Save current draft
                await this.messageEditing.editMessage(lastMessage);        // Edit the previous message
            }
        }
        // ... handle existing editing state
    }
};
```

**Usage Flow:**
1. **Initialization**: Create ChatMessages instance with room ID and user ID
2. **Composer Setup**: Set composer API for message input handling
3. **Message Operations**: Use flows for editing, reactions, and commands
4. **Cleanup**: Call release() when done to free resources

### 2. UserAction System
Manages real-time user activities like typing, recording, uploading, and playing across different rooms.

**Activity Types:**
```typescript
export const USER_ACTIVITIES = {
    USER_RECORDING: 'user-recording',    // Audio/video recording
    USER_TYPING: 'user-typing',          // Text input activity
    USER_UPLOADING: 'user-uploading',    // File upload progress
    USER_PLAYING: 'user-playing',        // Media playback
};
```

**Core Functionality:**
```typescript
// Starts a user activity with automatic timeout
start(rid: string, activityType: string, extras: IExtras = {}): void {
    const trid = extras?.tmid || rid;    // Handle thread IDs
    const key = `${activityType}-${trid}`;
    
    if (activityTimeouts.get(key)) return;  // Prevent duplicate activities
    
    // Set timeout to automatically stop activity
    const timeout = setTimeout(() => this.stop(rid, activityType, extras), TIMEOUT);
    activityTimeouts.set(key, timeout);
    
    // Emit activity to other users in the room
    this.emitActivity(rid, activityType, extras);
}

// Performs continuous activity (e.g., recording, uploading)
performContinuously(rid: string, activityType: string, extras: IExtras = {}): void {
    const trid = extras?.tmid || rid;
    const key = `${activityType}-${trid}`;
    
    if (continuingIntervals.get(key)) return;  // Already performing
    
    // Set up continuous interval for ongoing activities
    const interval = setInterval(() => {
        this.emitActivity(rid, activityType, extras);
    }, RENEW);
    
    continuingIntervals.set(key, interval);
}
```

**Activity Management Flow:**
1. **Start Activity**: User begins typing/recording/uploading
2. **Broadcast**: Activity is sent to other room participants
3. **Timeout**: Activity automatically stops after 15 seconds
4. **Cleanup**: Resources are freed when activity ends

### 3. CodeMirror Integration
Provides advanced code editing capabilities with syntax highlighting and formatting.

**Features:**
- Syntax highlighting for multiple languages
- Code formatting and indentation
- Auto-completion and error detection
- Custom themes and configurations

### 4. RecorderJS Integration
Handles audio recording functionality for voice messages and audio notes.

**Capabilities:**
- Audio capture from microphone
- Recording format configuration
- Audio processing and compression
- Integration with message system

## Working Flows

### Message Editing Flow
```
User starts editing → ChatMessages.toPreviousMessage() → 
Find previous message → Save current draft → 
Switch to edit mode → Update composer
```

### User Activity Flow
```
User action detected → UserAction.start() → 
Broadcast to room → Set timeout → 
Activity continues → UserAction.stop() → 
Cleanup resources
```

### Composer Management Flow
```
Composer created → setComposerAPI() → 
Composer active → Message operations → 
Composer released → Resources freed
```

## Integration Points

- **Chat System**: Integrates with message flows and editing
- **Room Management**: Connects to room history and subscriptions
- **User Management**: Links to user preferences and settings
- **File System**: Handles uploads and media processing
- **Real-time**: Uses Meteor streams for live updates

## Best Practices

1. **Resource Management**: Always call release() on ChatMessages instances
2. **Activity Cleanup**: Properly stop user activities to prevent memory leaks
3. **Error Handling**: Wrap operations in try-catch blocks
4. **Performance**: Use debouncing for frequent operations like typing
5. **State Management**: Maintain consistent state across UI components

## Configuration

The UI system respects user preferences and settings:
- `UI_Use_Real_Name`: Display real names vs usernames
- Activity timeouts and renewal intervals
- Composer behavior and message limits
- Theme and styling preferences

## Troubleshooting

**Common Issues:**
- **Memory Leaks**: Ensure proper cleanup of ChatMessages instances
- **Activity Stuck**: Check for proper activity stopping
- **Composer Issues**: Verify composer API setup
- **Performance**: Monitor activity broadcasting frequency

**Debug Tips:**
- Check browser console for activity logs
- Monitor Meteor streams for real-time updates
- Verify user permissions and room access
- Check network connectivity for real-time features 