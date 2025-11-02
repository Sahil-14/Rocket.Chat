# Invites System - README-AI

## Overview
The Invites system manages user invitations to Rocket.Chat workspaces and specific rooms. It provides secure invitation links, email notifications, and invitation management capabilities for administrators and room owners.

## Core Functionality

### 1. Invitation Link Generation
- **Secure Tokens**: Unique invitation tokens for each invite
- **Room-specific Invites**: Invite users to specific channels or direct messages
- **Expiration Control**: Configurable expiration dates (1, 7, 15, 30 days or never)
- **Usage Limits**: Configurable maximum usage limits (1, 5, 10, 25, 50, 100 or infinite)

### 2. Email Invitation System
- **Bulk Invitations**: Send multiple invitations simultaneously
- **Template-based Emails**: Customizable email templates
- **Email Validation**: Automatic email format validation
- **Delivery Tracking**: Monitor invitation email delivery status

### 3. Invitation Management
- **Invitation Listing**: View and manage all active invitations
- **Invitation Removal**: Delete expired or unused invitations
- **Usage Tracking**: Monitor how many times each invitation has been used
- **Permission Control**: Role-based access to invitation features

## Working Flows

### Invitation Creation Flow
```
1. User requests invitation creation
2. System validates permissions and room access
3. System checks for existing similar invitations
4. New invitation token generated if needed
5. Invitation stored in database
6. Invitation URL generated and returned
7. Real-time notification sent to all clients
```

### Invitation Usage Flow
```
1. User clicks invitation link
2. System validates invitation token
3. System checks expiration and usage limits
4. User account created or existing user added to room
5. Invitation usage count incremented
6. Invitation marked as used if limit reached
7. User redirected to workspace or room
```

### Email Invitation Flow
```
1. Admin selects users and sends invitations
2. System validates email addresses
3. System checks bulk registration permissions
4. Email template populated with invitation data
5. Emails sent to all valid addresses
6. Delivery status tracked and logged
7. Invitation count incremented for tracking
```

## Code Examples with Detailed Explanations

### Invitation Creation and Management
```typescript
export const findOrCreateInvite = async (
    userId: string, 
    invite: Pick<IInvite, 'rid' | 'days' | 'maxUses'>
) => {
    // Validate user authentication and required parameters
    if (!userId || !invite) {
        return false;
    }

    // Ensure room ID is provided for the invitation
    if (!invite.rid) {
        throw new Meteor.Error('error-the-field-is-required', 'The field rid is required', {
            method: 'findOrCreateInvite',
            field: 'rid',
        });
    }

    // Check if user has permission to create invite links for this room
    if (!(await hasPermissionAsync(userId, 'create-invite-links', invite.rid))) {
        throw new Meteor.Error('not_authorized');
    }

    // Verify user is subscribed to the room they're inviting to
    const subscription = await Subscriptions.findOneByRoomIdAndUserId(invite.rid, userId, {
        projection: { _id: 1 },
    });
    if (!subscription) {
        throw new Meteor.Error('error-invalid-room', 'The rid field is invalid', {
            method: 'findOrCreateInvite',
            field: 'rid',
        });
    }

    // Validate room exists and get room information
    const room = await Rooms.findOneById(invite.rid);
    if (!room) {
        throw new Meteor.Error('error-invalid-room', 'The rid field is invalid', {
            method: 'findOrCreateInvite',
            field: 'rid',
        });
    }

    // Check if room type allows member invitations
    if (!(await roomCoordinator.getRoomDirectives(room.t).allowMemberAction(room, RoomMemberActions.INVITE, userId))) {
        throw new Meteor.Error('error-room-type-not-allowed', 'Cannot create invite links for this room type', {
            method: 'findOrCreateInvite',
        });
    }

    // Extract and validate invitation parameters with defaults
    const { days = 1, maxUses = 0 } = invite;

    // Validate expiration days against allowed values
    if (!possibleDays.includes(days)) {
        throw new Meteor.Error('invalid-number-of-days', 'Invite should expire in 1, 7, 15 or 30 days, or send 0 to never expire.');
    }

    // Validate maximum uses against allowed values
    if (!possibleUses.includes(maxUses)) {
        throw new Meteor.Error('invalid-number-of-uses', 'Invite should be valid for 1, 5, 10, 25, 50, 100 or infinite (0) uses.');
    }

    // Check for existing invitations with same settings to avoid duplicates
    const existing = await Invites.findOneByUserRoomMaxUsesAndExpiration(userId, invite.rid, maxUses, days);

    // Return existing invitation if found, preventing duplicate creation
    if (existing) {
        existing.url = getInviteUrl(existing);
        return existing;
    }
```

**Explanation**: This function handles the creation of new invitations with comprehensive validation. It checks user permissions, validates room access, ensures room type compatibility, validates invitation parameters, and prevents duplicate invitations by checking for existing ones with similar settings.

### Email Invitation System
```typescript
export const sendInvitationEmail = async (userId: string, emails: string[]) => {
    // Validate input parameters and ensure emails array is provided
    check(emails, [String]);
    if (!userId) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', {
            method: 'sendInvitationEmail',
        });
    }

    // Check if user has permission to send bulk invitation emails
    if (!(await hasPermissionAsync(userId, 'bulk-register-user'))) {
        throw new Meteor.Error('error-not-allowed', 'Not allowed', {
            method: 'sendInvitationEmail',
        });
    }

    // Filter emails to only include valid email addresses
    const validEmails = emails.filter(Mailer.checkAddressFormat);

    // Ensure at least one valid email address exists
    if (!validEmails || validEmails.length === 0) {
        throw new Meteor.Error('error-email-send-failed', 'No valid email addresses', {
            method: 'sendInvitationEmail',
        });
    }

    // Get invitation email subject from settings
    const subject = settings.get<string>('Invitation_Subject');

    // Ensure email subject is configured
    if (!subject) {
        throw new Meteor.Error('error-email-send-failed', 'No subject', {
            method: 'sendInvitationEmail',
        });
    }

    // Process each email address individually
    for await (const email of validEmails) {
        try {
            // Send invitation email using the mailer service
            await Mailer.send({
                to: email,
                from: settings.get('From_Email'),
                subject,
                html,
                data: {
                    email,
                },
            });

            // Increment invitation email count for tracking purposes
            const value = await Settings.incrementValueById('Invitation_Email_Count', 1, { returnDocument: 'after' });
            if (value) {
                void notifyOnSettingChanged(value);
            }

            continue;
        } catch ({ message }: any) {
            // Handle email sending errors and provide detailed error information
            throw new Meteor.Error('error-email-send-failed', `Error trying to send email: ${message}`, {
                method: 'sendInvitationEmail',
                message,
            });
        }
    }
};
```

**Explanation**: This function handles bulk email invitations with comprehensive error handling. It validates user permissions, filters valid email addresses, retrieves email templates and subjects from settings, sends individual emails, tracks delivery statistics, and provides detailed error reporting for failed deliveries.

### Invitation URL Generation
```typescript
function getInviteUrl(invite: Omit<IInvite, '_updatedAt'>) {
    const { _id } = invite;

    // Determine URL type based on settings (direct or cloud-based)
    const useDirectLink = settings.get<string>('Accounts_Registration_InviteUrlType') === 'direct';

    // Generate appropriate URL based on configuration
    return getURL(
        `invite/${_id}`,
        {
            full: useDirectLink,        // Use full URL for direct links
            cloud: !useDirectLink,      // Use cloud URL for cloud-based links
            cloud_route: 'invite',      // Specify cloud route for invitation
        },
        settings.get<string>('DeepLink_Url'),  // Use deep link URL if configured
    );
}
```

**Explanation**: This function generates invitation URLs based on system configuration. It supports both direct links (full URLs) and cloud-based links, allowing administrators to choose between self-hosted and cloud-hosted invitation systems.

## Usage Examples

### Creating Room Invitations
```typescript
// Create invitation for specific room with 7-day expiration
Meteor.call('findOrCreateInvite', {
    rid: 'roomId123',
    days: 7,
    maxUses: 10
});

// Create invitation for room with no expiration
Meteor.call('findOrCreateInvite', {
    rid: 'roomId456',
    days: 0,
    maxUses: 0
});
```

### Sending Email Invitations
```typescript
// Send invitations to multiple email addresses
Meteor.call('sendInvitationEmail', [
    'user1@example.com',
    'user2@example.com',
    'user3@example.com'
]);
```

### Managing Invitations
```typescript
// List all invitations for current user
Meteor.call('listInvites');

// Remove specific invitation
Meteor.call('removeInvite', 'inviteId123');
```

## Configuration Settings

### Invitation Settings
- `Accounts_Registration_InviteUrlType`: Control invitation URL type (direct/cloud)
- `Invitation_Subject`: Email subject for invitation emails
- `From_Email`: Sender email address for invitations
- `DeepLink_Url`: Deep link URL for mobile app invitations

### Permission Settings
- `create-invite-links`: Permission to create invitation links
- `bulk-register-user`: Permission to send bulk email invitations
- `manage-invites`: Permission to manage all invitations

## Database Schema

### Invites Collection
```typescript
interface IInvite {
    _id: string;              // Unique invitation identifier
    rid: string;              // Room ID for the invitation
    days: number;             // Expiration days (0 = never expire)
    maxUses: number;          // Maximum usage limit (0 = unlimited)
    uses: number;             // Current usage count
    userId: string;           // User who created the invitation
    createdAt: Date;          // Creation timestamp
    expires?: Date;           // Expiration timestamp
    _updatedAt: Date;         // Last update timestamp
}
```

## Integration Points

### 1. Authorization System
- **Purpose**: Controls access to invitation features
- **Permissions**: `create-invite-links`, `bulk-register-user`, `manage-invites`
- **Integration**: All invitation operations check user permissions

### 2. Room Management System
- **Purpose**: Validates room access and permissions
- **Integration**: Checks room subscriptions and room type permissions
- **Data Flow**: Room validation → Permission check → Invitation creation

### 3. Email System
- **Purpose**: Sends invitation notifications
- **Integration**: Uses mailer service for email delivery
- **Templates**: Customizable email templates for invitations

### 4. User Registration System
- **Purpose**: Processes invitation usage
- **Integration**: Creates accounts and adds users to rooms
- **Validation**: Verifies invitation validity and limits

## Error Handling

### Common Error Scenarios
1. **Permission Denied**: User lacks required permissions
2. **Invalid Room**: Room doesn't exist or user not subscribed
3. **Room Type Not Allowed**: Room type doesn't support invitations
4. **Invalid Parameters**: Expiration days or usage limits not allowed
5. **Email Send Failed**: Email delivery issues or invalid addresses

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
- **Room Index**: Fast lookup for room-specific invitations
- **User Index**: Efficient filtering by invitation creator
- **Expiration Index**: Quick queries for expired invitations

### 2. Caching Strategy
- **Invitation Cache**: Frequently accessed invitations cached in memory
- **Permission Cache**: User permissions cached to reduce database queries
- **Template Cache**: Email templates cached for faster email generation

### 3. Rate Limiting
- **Method Level**: Prevents abuse of invitation creation methods
- **Email Level**: Limits email sending frequency
- **User Level**: Individual user rate limiting for invitations

## Security Features

### 1. Token Security
- **Unique Tokens**: Each invitation has a unique identifier
- **Expiration Control**: Automatic expiration prevents long-term access
- **Usage Limits**: Prevents unlimited invitation usage

### 2. Permission Control
- **Role-based Access**: Different permissions for different user roles
- **Room-level Permissions**: Room-specific invitation permissions
- **Audit Logging**: Tracks all invitation activities

### 3. Input Validation
- **Email Validation**: Ensures valid email addresses
- **Parameter Validation**: Validates expiration and usage parameters
- **Room Validation**: Ensures valid room access

## Troubleshooting

### Common Issues
1. **Invitation Not Working**: Check expiration and usage limits
2. **Permission Errors**: Verify user has required permissions
3. **Email Not Sending**: Check email configuration and permissions
4. **Room Access Issues**: Verify room exists and user is subscribed

### Debug Steps
1. **Check Console Logs**: Look for error messages and stack traces
2. **Verify Permissions**: Confirm user has required permissions
3. **Check Settings**: Ensure relevant settings are configured
4. **Database Queries**: Verify invitation data exists in Invites collection

## Best Practices

### 1. Invitation Management
- Use appropriate expiration dates for different use cases
- Set reasonable usage limits to prevent abuse
- Regular cleanup of expired invitations
- Monitor invitation usage patterns

### 2. Security Implementation
- Always validate user permissions before invitation operations
- Use secure invitation tokens
- Implement rate limiting to prevent abuse
- Log all invitation activities for audit purposes

### 3. Email Configuration
- Use professional email templates
- Include clear instructions in invitation emails
- Monitor email delivery success rates
- Provide alternative invitation methods

## Future Enhancements

### 1. Advanced Invitation Features
- **Invitation Analytics**: Usage statistics and insights
- **Invitation Templates**: Predefined invitation configurations
- **Scheduled Invitations**: Automatic invitation sending

### 2. Integration Improvements
- **Calendar Integration**: Invite users based on calendar events
- **External Platform Integration**: Invite users from external systems
- **Mobile App Integration**: Enhanced mobile invitation experience

### 3. User Experience
- **Invitation Tracking**: Real-time invitation status updates
- **Custom Invitation Messages**: Personalized invitation content
- **Invitation Reminders**: Automatic follow-up for unused invitations 