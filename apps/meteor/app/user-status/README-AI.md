# User Status System - README-AI

## Overview
The User Status system manages user presence, status types, and custom status messages in Rocket.Chat. It provides real-time status updates, custom status creation, and status management capabilities for administrators and users.

## Core Functionality

### 1. User Status Management
- **Status Types**: online, away, busy, offline
- **Status Text**: Custom status messages with emoji support
- **Real-time Updates**: Live status changes across all connected clients
- **Permission Control**: Role-based access to status management features

### 2. Custom Status System
- **Custom Status Creation**: Administrators can create predefined status options
- **Status Templates**: Reusable status configurations with emoji and messages
- **Status Ordering**: Customizable display order for status options
- **Validation**: Input sanitization and duplicate prevention

### 3. Presence Tracking
- **Automatic Status**: System automatically detects user presence
- **Status Persistence**: Status information stored in database
- **Cross-device Sync**: Status consistent across all user devices

## Working Flows

### User Status Update Flow
```
1. User requests status change
2. System validates permissions and settings
3. Status type updated via Presence service
4. Status text updated in database
5. Real-time broadcast to all clients
6. UI updates across all connected devices
```

### Custom Status Management Flow
```
1. Admin creates/edits custom status
2. System validates input and permissions
3. Status stored in CustomUserStatus collection
4. Real-time broadcast to all clients
5. Status available in user interface
6. Users can select from custom status options
```

## Code Examples with Detailed Explanations

### Status Setting Method
```typescript
export const setUserStatusMethod = async (
    userId: string, 
    statusType: IUser['status'], 
    statusText: IUser['statusText']
): Promise<void> => {
    // Check if status type is provided and validate invisible status permission
    if (statusType) {
        if (statusType === 'offline' && !settings.get('Accounts_AllowInvisibleStatusOption')) {
            throw new Meteor.Error('error-status-not-allowed', 'Invisible status is disabled', {
                method: 'setUserStatus',
            });
        }
        // Update user presence status using the Presence service
        await Presence.setStatus(userId, statusType);
    }

    // Handle custom status text if provided
    if (statusText || statusText === '') {
        check(statusText, String); // Validate input type

        // Check if users are allowed to change status messages
        if (!settings.get('Accounts_AllowUserStatusMessageChange')) {
            throw new Meteor.Error('error-not-allowed', 'Not allowed', {
                method: 'setUserStatus',
            });
        }

        // Update the status text in the database
        await setStatusText(userId, statusText);
    }
};
```

**Explanation**: This method handles both status type and status text updates. It first validates the invisible status permission for offline status, then updates the presence system. For status text, it checks user permissions and validates input before updating the database.

### Custom Status Creation
```typescript
export const insertOrUpdateUserStatus = async (
    userId: string, 
    userStatusData: InsertOrUpdateUserStatus
): Promise<string | boolean> => {
    // Verify user has permission to manage custom statuses
    if (!(await hasPermissionAsync(userId, 'manage-user-status'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Validate that name field is not empty
    if (!trim(userStatusData.name)) {
        throw new Meteor.Error('error-the-field-is-required', 'The field Name is required', {
            method: 'insertOrUpdateUserStatus',
            field: 'Name',
        });
    }

    // Validate name contains no dangerous characters (prevents XSS)
    const nameValidation = /[><&"']/;
    if (nameValidation.test(userStatusData.name)) {
        throw new Meteor.Error('error-input-is-not-a-valid-field', `${userStatusData.name} is not a valid name`, {
            method: 'insertOrUpdateUserStatus',
            input: userStatusData.name,
            field: 'Name',
        });
    }

    // Check for duplicate names to prevent conflicts
    let matchingResults = [];
    if (userStatusData._id) {
        matchingResults = await CustomUserStatus.findByNameExceptId(userStatusData.name, userStatusData._id).toArray();
    } else {
        matchingResults = await CustomUserStatus.findByName(userStatusData.name).toArray();
    }

    if (matchingResults.length > 0) {
        throw new Meteor.Error('Custom_User_Status_Error_Name_Already_In_Use', 'The custom user status name is already in use', {
            method: 'insertOrUpdateUserStatus',
        });
    }

    // Validate status type against allowed values
    const validStatusTypes = ['online', 'away', 'busy', 'offline'];
    if (userStatusData.statusType && validStatusTypes.indexOf(userStatusData.statusType) < 0) {
        throw new Meteor.Error('error-input-is-not-a-valid-field', `${userStatusData.statusType} is not a valid status type`, {
            method: 'insertOrUpdateUserStatus',
            input: userStatusData.statusType,
            field: 'StatusType',
        });
    }
```

**Explanation**: This function creates or updates custom user statuses with comprehensive validation. It checks permissions, validates input fields, prevents XSS attacks through character filtering, ensures unique names, and validates status types against allowed values.

### Rate Limiting Implementation
```typescript
RateLimiter.limitMethod('setUserStatus', 1, 1000, {
    userId: () => true,
});
```

**Explanation**: Implements rate limiting to prevent abuse of the status update method. Users can only call setUserStatus once per second (1000ms), protecting the system from spam and excessive API calls.

## Usage Examples

### Setting User Status
```typescript
// Set status type only
Meteor.call('setUserStatus', 'away', undefined);

// Set status text only
Meteor.call('setUserStatus', undefined, 'Working from home');

// Set both status type and text
Meteor.call('setUserStatus', 'busy', 'In a meeting');
```

### Creating Custom Status
```typescript
// Create new custom status
Meteor.call('insertOrUpdateUserStatus', {
    name: 'Vacation',
    statusType: 'away',
    emoji: '🏖️',
    message: 'Out of office'
});

// Update existing custom status
Meteor.call('insertOrUpdateUserStatus', {
    _id: 'existingId',
    name: 'Vacation Mode',
    statusType: 'away',
    previousName: 'Vacation'
});
```

## Configuration Settings

### User Status Settings
- `Accounts_AllowInvisibleStatusOption`: Enable/disable invisible status
- `Accounts_AllowUserStatusMessageChange`: Allow users to set custom status messages
- `Accounts_AllowUserStatusMessageChange`: Control who can modify status messages

### Custom Status Settings
- `Custom_User_Status_Enable`: Enable/disable custom status system
- `Custom_User_Status_Max_Length`: Maximum length for status names and messages

## Database Schema

### CustomUserStatus Collection
```typescript
interface ICustomUserStatus {
    _id: string;
    name: string;           // Status name
    statusType: string;     // Associated status type
    status?: string;        // Status text
    emoji?: string;         // Emoji icon
    message?: string;       // Additional message
    order?: number;         // Display order
    _createdAt: Date;       // Creation timestamp
    _updatedAt: Date;       // Last update timestamp
}
```

## Integration Points

### 1. Presence Service
- **Purpose**: Manages real-time user presence
- **Integration**: Status changes trigger presence updates
- **Data Flow**: Status → Presence → Real-time broadcast

### 2. Authorization System
- **Purpose**: Controls access to status management features
- **Permissions**: `manage-user-status`, `set-user-status`
- **Integration**: All status operations check user permissions

### 3. Real-time Communication
- **Purpose**: Broadcasts status changes to all connected clients
- **Events**: `user.updateCustomStatus`, `user.statusChanged`
- **Integration**: WebSocket and DDP communication

## Error Handling

### Common Error Scenarios
1. **Permission Denied**: User lacks required permissions
2. **Invalid Status Type**: Status type not in allowed list
3. **Duplicate Name**: Custom status name already exists
4. **Invalid Characters**: Name contains forbidden characters
5. **Rate Limit Exceeded**: Too many status update requests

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

### 1. Database Indexing
- **Name Index**: Fast lookup for duplicate name checks
- **Status Type Index**: Efficient filtering by status type
- **User Index**: Quick user-specific status queries

### 2. Caching Strategy
- **Status Cache**: Frequently accessed statuses cached in memory
- **Permission Cache**: User permissions cached to reduce database queries
- **Real-time Updates**: Efficient broadcasting using DDP subscriptions

### 3. Rate Limiting
- **Method Level**: Prevents abuse of status update methods
- **User Level**: Individual user rate limiting
- **Global Level**: System-wide rate limiting for status operations

## Security Features

### 1. Input Validation
- **XSS Prevention**: Filters dangerous HTML characters
- **SQL Injection**: Uses parameterized queries
- **Input Sanitization**: Trims whitespace and validates formats

### 2. Permission Control
- **Role-based Access**: Different permissions for different user roles
- **Resource-level Permissions**: Room-specific status permissions
- **Audit Logging**: Tracks all status changes for security monitoring

### 3. Rate Limiting
- **Abuse Prevention**: Limits frequency of status updates
- **Resource Protection**: Prevents system overload
- **User Experience**: Maintains system responsiveness

## Troubleshooting

### Common Issues
1. **Status Not Updating**: Check permissions and rate limiting
2. **Custom Status Not Appearing**: Verify custom status is enabled
3. **Permission Errors**: Ensure user has required role permissions
4. **Real-time Issues**: Check WebSocket connection and DDP subscriptions

### Debug Steps
1. **Check Console Logs**: Look for error messages and stack traces
2. **Verify Permissions**: Confirm user has required permissions
3. **Check Settings**: Ensure relevant settings are enabled
4. **Database Queries**: Verify data exists in CustomUserStatus collection

## Best Practices

### 1. Status Management
- Use descriptive status names for better user experience
- Implement appropriate status types for different scenarios
- Regular cleanup of unused custom statuses

### 2. Performance Optimization
- Implement efficient caching for frequently accessed statuses
- Use database indexes for status queries
- Optimize real-time broadcasting for large user bases

### 3. Security Implementation
- Always validate user permissions before status operations
- Implement comprehensive input validation
- Use rate limiting to prevent abuse
- Log all status changes for audit purposes

## Future Enhancements

### 1. Advanced Status Features
- **Status Scheduling**: Automatic status changes based on time
- **Status Templates**: Predefined status configurations
- **Status Analytics**: Usage statistics and insights

### 2. Integration Improvements
- **Calendar Integration**: Auto-status based on calendar events
- **Slack Integration**: Status synchronization with external platforms
- **Mobile App Integration**: Enhanced mobile status management

### 3. User Experience
- **Status Suggestions**: AI-powered status recommendations
- **Status History**: Track status changes over time
- **Status Sharing**: Share status with specific users or groups 