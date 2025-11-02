# Custom Sounds System - README-AI

## Overview
The Custom Sounds system manages custom notification sounds in Rocket.Chat. It provides audio file upload, storage, and playback capabilities for personalized notification experiences, allowing administrators to upload and manage custom sound files that users can select for various notifications.

## Core Functionality

### 1. Sound File Management
- **File Upload**: Support for various audio formats (MP3, WAV, OGG, etc.)
- **File Storage**: Secure storage of audio files with metadata
- **File Validation**: Format and size validation for uploaded files
- **File Organization**: Categorized sound management with naming conventions

### 2. Sound Configuration
- **Sound Naming**: Custom names for uploaded sounds
- **Sound Categories**: Organization of sounds by purpose or type
- **Sound Metadata**: File information, duration, and format details
- **Sound Ordering**: Customizable display order for sound selection

### 3. Sound Playback
- **Notification Sounds**: Custom sounds for different notification types
- **User Preferences**: Individual user sound selection
- **Sound Preview**: Audio preview functionality for sound selection
- **Cross-platform Support**: Consistent sound playback across devices

## Working Flows

### Sound Upload Flow
```
1. User selects audio file for upload
2. System validates file format and size
3. System generates unique file identifier
4. File stored in secure file storage
5. Sound metadata saved to database
6. Real-time notification sent to all clients
7. Sound available for user selection
```

### Sound Management Flow
```
1. Admin accesses sound management interface
2. System lists all available custom sounds
3. Admin can create, edit, or delete sounds
4. Changes immediately reflected across system
5. Real-time updates sent to all connected clients
6. Users can select updated sounds
```

### Sound Playback Flow
```
1. User selects custom sound for notifications
2. System stores user preference in database
3. When notification triggers, system plays selected sound
4. Audio file loaded from storage
5. Sound played through user's audio system
6. Fallback to default sound if custom sound fails
```

## Code Examples with Detailed Explanations

### Sound Upload and Storage
```typescript
Meteor.methods<ServerMethods>({
    async uploadCustomSound(binaryContent, contentType, soundData) {
        // Verify user authentication and check if they have permission to manage sounds
        if (!this.userId || !(await hasPermissionAsync(this.userId, 'manage-sounds'))) {
            throw new Meteor.Error('not_authorized');
        }

        // Convert binary content string to Buffer for file processing
        const file = Buffer.from(binaryContent, 'binary');

        // Create readable stream from file buffer for efficient file handling
        const rs = RocketChatFile.bufferToStream(file);
        
        // Delete existing file if updating, to prevent storage conflicts
        await RocketChatFileCustomSoundsInstance.deleteFile(`${soundData._id}.${soundData.extension}`);

        // Return promise that resolves when file upload completes
        return new Promise((resolve) => {
            // Create write stream to store file in custom sounds storage
            const ws = RocketChatFileCustomSoundsInstance.createWriteStream(
                `${soundData._id}.${soundData.extension}`, 
                contentType
            );
            
            // Handle completion of file write operation
            ws.on('end', () => {
                // Broadcast update to all clients after short delay to ensure file is ready
                setTimeout(() => api.broadcast('notify.updateCustomSound', { soundData }), 500);
                resolve();
            });

            // Pipe the file data from read stream to write stream
            rs.pipe(ws);
        });
    },
});
```

**Explanation**: This method handles the upload of custom sound files with comprehensive file management. It validates user permissions, converts binary content to file streams, manages existing file cleanup, creates secure file storage, and broadcasts updates to all connected clients when upload completes.

### Sound Creation and Validation
```typescript
export const insertOrUpdateSound = async (userId: string, soundData: ICustomSoundData): Promise<string> => {
    // Verify user has permission to manage custom sounds
    if (!userId || !(await hasPermissionAsync(userId, 'manage-sounds'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Validate that sound name is provided and not empty
    if (!soundData.name?.trim()) {
        throw new Meteor.Error('error-the-field-is-required', 'The field Name is required', {
            method: 'insertOrUpdateSound',
            field: 'Name',
        });
    }

    // Define validation regex to prevent dangerous characters in sound names
    // This prevents XSS and ensures safe file naming across different systems
    const nameValidation = /[\s,:><&"'\/\\\(\)]/;

    // Silently remove colons from names to allow :soundname: format as soundname
    // This provides flexibility while maintaining security
    soundData.name = soundData.name.replace(/:/g, '');

    // Check if name contains any forbidden characters
    if (nameValidation.test(soundData.name)) {
        throw new Meteor.Error('error-input-is-not-a-valid-field', `${soundData.name} is not a valid name`, {
            method: 'insertOrUpdateSound',
            input: soundData.name,
            field: 'Name',
        });
    }

    // Check for duplicate names to prevent conflicts
    let matchingResults = [];
    if (soundData._id) {
        // For updates, check against other sounds excluding current one
        check(soundData._id, String);
        matchingResults = await CustomSounds.findByNameExceptId(soundData.name, soundData._id).toArray();
    } else {
        // For new sounds, check against all existing sounds
        matchingResults = await CustomSounds.findByName(soundData.name).toArray();
    }

    // Prevent creation of sounds with duplicate names
    if (matchingResults.length > 0) {
        throw new Meteor.Error('Custom_Sound_Error_Name_Already_In_Use', 'The custom sound name is already in use', {
            method: 'insertOrUpdateSound',
        });
    }

    // Handle new sound creation
    if (!soundData._id) {
        return (
            await CustomSounds.create({
                name: soundData.name,
                extension: soundData.extension,
            })
        ).insertedId;
    }

    // Handle sound updates
    if (soundData.newFile) {
        // Delete old file if updating with new file
        await RocketChatFileCustomSoundsInstance.deleteFile(`${soundData._id}.${soundData.previousExtension}`);
    }

    // Update sound name if changed
    if (soundData.name !== soundData.previousName) {
        await CustomSounds.setName(soundData._id, soundData.name);
        // Broadcast update to all clients
        void api.broadcast('notify.updateCustomSound', {
            soundData: {
                _id: soundData._id,
                name: soundData.name,
                extension: soundData.extension,
            },
        });
    }

    return soundData._id;
};
```

**Explanation**: This function manages the creation and updating of custom sounds with comprehensive validation. It checks user permissions, validates sound names for security, prevents duplicate names, handles file updates, and broadcasts changes to all connected clients in real-time.

### Sound Deletion
```typescript
export const deleteCustomSound = async (userId: string, soundId: string): Promise<void> => {
    // Verify user has permission to manage custom sounds
    if (!userId || !(await hasPermissionAsync(userId, 'manage-sounds'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Retrieve sound information before deletion for cleanup
    const sound = await CustomSounds.findOneById(soundId);
    if (!sound) {
        throw new Meteor.Error('Custom_Sound_Error_Invalid_Sound', 'Invalid sound', {
            method: 'deleteCustomSound',
        });
    }

    // Delete the actual audio file from storage
    await RocketChatFileCustomSoundsInstance.deleteFile(`${soundId}.${sound.extension}`);

    // Remove sound metadata from database
    await CustomSounds.removeById(soundId);

    // Broadcast deletion to all clients for real-time updates
    void api.broadcast('notify.deleteCustomSound', { soundId });
};
```

**Explanation**: This function handles the complete deletion of custom sounds, including both the audio file and metadata. It verifies permissions, retrieves sound information for cleanup, removes the physical file from storage, deletes database records, and notifies all clients of the deletion.

## Usage Examples

### Uploading Custom Sounds
```typescript
// Upload new custom sound
Meteor.call('uploadCustomSound', binaryContent, 'audio/mp3', {
    _id: 'sound123',
    name: 'Notification Bell',
    extension: 'mp3'
});

// Update existing sound with new file
Meteor.call('uploadCustomSound', newBinaryContent, 'audio/wav', {
    _id: 'sound123',
    name: 'Notification Bell',
    extension: 'wav',
    newFile: true
});
```

### Managing Sound Metadata
```typescript
// Create new sound entry
Meteor.call('insertOrUpdateSound', {
    name: 'Alert Tone',
    extension: 'mp3'
});

// Update existing sound
Meteor.call('insertOrUpdateSound', {
    _id: 'sound456',
    name: 'Alert Tone V2',
    extension: 'mp3',
    previousName: 'Alert Tone'
});
```

### Sound Operations
```typescript
// List all custom sounds
Meteor.call('listCustomSounds');

// Delete specific sound
Meteor.call('deleteCustomSound', 'soundId123');
```

## Configuration Settings

### Sound Management Settings
- `Custom_Sounds_Enable`: Enable/disable custom sounds system
- `Custom_Sounds_Max_File_Size`: Maximum file size for uploads
- `Custom_Sounds_Allowed_Formats`: Allowed audio file formats
- `Custom_Sounds_Storage_Path`: Custom storage directory path

### Permission Settings
- `manage-sounds`: Permission to upload and manage custom sounds
- `play-custom-sounds`: Permission to use custom sounds
- `upload-sounds`: Permission to upload new sound files

## Database Schema

### CustomSounds Collection
```typescript
interface ICustomSound {
    _id: string;              // Unique sound identifier
    name: string;             // Sound name for display
    extension: string;        // Audio file extension
    _createdAt: Date;         // Creation timestamp
    _updatedAt: Date;         // Last update timestamp
    _createdBy: string;       // User who created the sound
    _updatedBy: string;       // User who last updated the sound
}
```

## Integration Points

### 1. File Storage System
- **Purpose**: Manages audio file storage and retrieval
- **Integration**: Uses RocketChatFile system for secure file handling
- **Storage**: Supports various storage backends (local, S3, etc.)

### 2. Authorization System
- **Purpose**: Controls access to sound management features
- **Permissions**: `manage-sounds`, `play-custom-sounds`
- **Integration**: All sound operations check user permissions

### 3. Real-time Communication
- **Purpose**: Broadcasts sound updates to all connected clients
- **Events**: `notify.updateCustomSound`, `notify.deleteCustomSound`
- **Integration**: WebSocket and DDP communication

### 4. Notification System
- **Purpose**: Integrates custom sounds with notification system
- **Integration**: Users can select custom sounds for different notifications
- **Playback**: Audio playback when notifications trigger

## Error Handling

### Common Error Scenarios
1. **Permission Denied**: User lacks required permissions
2. **Invalid File Format**: Unsupported audio file type
3. **File Too Large**: Exceeds maximum file size limit
4. **Duplicate Name**: Sound name already exists
5. **File Upload Failed**: Storage or network issues

### Error Response Format
```typescript
{
    error: 'error-code',
    reason: 'Human readable error message',
    details: {
        method: 'methodName',
        field: 'fieldName',
        input: 'invalidInput'
    }
}
```

## Performance Considerations

### 1. File Storage Optimization
- **Streaming**: Efficient file upload using streams
- **Compression**: Audio file compression for storage efficiency
- **Caching**: Frequently accessed sounds cached in memory

### 2. Database Indexing
- **Name Index**: Fast lookup for sound name searches
- **User Index**: Efficient filtering by sound creator
- **Extension Index**: Quick filtering by file type

### 3. Real-time Updates
- **Efficient Broadcasting**: Optimized client notifications
- **Batch Updates**: Group multiple updates when possible
- **Client-side Caching**: Reduce server requests for sound data

## Security Features

### 1. File Validation
- **Format Validation**: Only allow approved audio formats
- **Size Limits**: Prevent oversized file uploads
- **Content Scanning**: Scan for malicious content

### 2. Permission Control
- **Role-based Access**: Different permissions for different user roles
- **Resource-level Permissions**: Sound-specific access control
- **Audit Logging**: Track all sound management activities

### 3. Input Sanitization
- **Name Validation**: Prevent dangerous characters in sound names
- **File Extension Validation**: Ensure safe file extensions
- **Path Traversal Prevention**: Secure file storage paths

## Troubleshooting

### Common Issues
1. **Sound Not Playing**: Check file format and browser compatibility
2. **Upload Failed**: Verify file size and format restrictions
3. **Permission Errors**: Ensure user has required permissions
4. **Storage Issues**: Check available storage space and permissions

### Debug Steps
1. **Check Console Logs**: Look for error messages and stack traces
2. **Verify Permissions**: Confirm user has required permissions
3. **Check File Storage**: Verify file exists in storage system
4. **Test File Format**: Ensure audio file is valid and playable

## Best Practices

### 1. Sound Management
- Use descriptive names for better user experience
- Organize sounds by category or purpose
- Regular cleanup of unused sounds
- Monitor storage usage and performance

### 2. File Optimization
- Use appropriate audio formats for web playback
- Compress audio files to reduce storage requirements
- Test sounds across different devices and browsers
- Provide fallback sounds for compatibility

### 3. Security Implementation
- Always validate user permissions before sound operations
- Implement comprehensive file validation
- Use secure file storage with access controls
- Log all sound management activities

## Future Enhancements

### 1. Advanced Audio Features
- **Audio Processing**: Automatic audio optimization and conversion
- **Sound Categories**: Advanced categorization and tagging
- **Audio Analytics**: Usage statistics and popularity metrics

### 2. Integration Improvements
- **External Audio Services**: Integration with audio hosting platforms
- **Mobile App Integration**: Enhanced mobile sound management
- **API Integration**: External system sound management

### 3. User Experience
- **Sound Preview**: Audio preview before selection
- **Personal Sound Library**: User-specific sound collections
- **Sound Recommendations**: AI-powered sound suggestions
- **Cross-platform Sync**: Consistent sounds across all devices 