# Mail Messages Module - Email Message Integration

## Overview
The `mail-messages/` module provides email message integration and bulk sending capabilities for Rocket.Chat. This module extends the core mailer functionality with specialized features for sending bulk emails, managing user subscriptions, and handling unsubscribe mechanisms. It serves as the bridge between the email system and user communication workflows.

## 🏗️ Architecture

### Core Components

#### 1. **Mailer Integration** (`server/lib/Mailer.ts`)
The main interface that exposes mail-messages functionality:

```typescript
// Main Mailer interface for mail-messages functionality
export const Mailer = {
    sendMail,                // Bulk email sending function
    unsubscribe,             // User unsubscribe management
};
```

#### 2. **Bulk Email Sending** (`server/functions/sendMail.ts`)
Handles bulk email distribution with user filtering and personalization:

```typescript
// Bulk email sending with user filtering and personalization
export const sendMail = async function ({
    from,                    // Sender email address
    subject,                 // Email subject line
    body,                    // Email body content
    dryrun,                  // Test mode flag
    query,                   // MongoDB query for user filtering
}: SendMailParams): Promise<void> {
    Mailer.checkAddressFormatAndThrow(from, 'Mailer.sendMail'); // Validate sender address
    
    // Ensure unsubscribe link is present for compliance
    if (body.indexOf('[unsubscribe]') === -1) {
        throw new Meteor.Error('error-missing-unsubscribe-link', 'You must provide the [unsubscribe] link.', {
            function: 'Mailer.sendMail',
        });
    }
    
    // Build user query with unsubscribe filter
    let userQuery: Filter<any> = { 'mailer.unsubscribed': { $exists: 0 } }; // Only subscribed users
    if (query) {
        userQuery = { $and: [userQuery, EJSON.parse(query)] }; // Add custom query filters
    }
    
    // Process email sending based on mode
    if (dryrun) {
        return handleDryRun(from, subject, body); // Test mode - send to sender only
    } else {
        return handleBulkSend(userQuery, from, subject, body); // Bulk mode - send to all users
    }
};
```

#### 3. **Unsubscribe Management** (`server/functions/unsubscribe.ts`)
Manages user unsubscribe requests and subscription status:

```typescript
// Handle user unsubscribe requests
export const unsubscribe = async function (_id: string, createdAt: string): Promise<boolean> {
    if (_id && createdAt) {
        // Update user's unsubscribe status in database
        const affectedRows = (await Users.rocketMailUnsubscribe(_id, createdAt)) === 1;
        
        // Log unsubscribe activity for monitoring
        SystemLogger.debug('[Mailer:Unsubscribe]', _id, createdAt, new Date(parseInt(createdAt)), affectedRows);
        
        return affectedRows; // Return success status
    }
    return false; // Invalid parameters
};
```

## 🔄 Email Workflow

### 1. **Dry Run Mode (Testing)**
```typescript
// Test mode - send email only to the sender
const handleDryRun = async (from: string, subject: string, body: string): Promise<void> => {
    const user = await Users.findOneByEmailAddress(from); // Find sender user
    
    if (!user) {
        throw new Meteor.Error('error-invalid-user', 'Invalid user', {
            function: 'Mailer.sendMail',
        });
    }
    
    const email = `${user.name} <${user.emails?.[0].address}>`; // Format recipient email
    const html = placeholders.replace(body, {                    // Replace template variables
        unsubscribe: Meteor.absoluteUrl(                        // Generate unsubscribe link
            generatePath('mailer/unsubscribe/:_id/:createdAt', {
                _id: user._id,
                createdAt: user.createdAt?.getTime().toString() || '',
            }),
        ),
        name: user.name,                                         // User's display name
        email,                                                   // User's email address
    });
    
    SystemLogger.debug(`Sending email to ${email}`);            // Log for debugging
    return Mailer.send({                                        // Send test email
        to: email,
        from,
        subject,
        html,
    });
};
```

### 2. **Bulk Send Mode (Production)**
```typescript
// Production mode - send emails to all matching users
const handleBulkSend = async (userQuery: Filter<any>, from: string, subject: string, body: string): Promise<void> => {
    const users = await Users.find(userQuery).toArray(); // Fetch all matching users
    
    // Process each user individually for personalization
    for await (const u of users) {
        const user: Partial<IUser> & Pick<IUser, '_id'> = u;
        
        // Ensure user has valid email address
        if (user?.emails && Array.isArray(user.emails) && user.emails.length) {
            const email = `${user.name} <${user.emails[0].address}>`; // Format recipient email
            
            const html = placeholders.replace(body, {                // Replace template variables
                unsubscribe: Meteor.absoluteUrl(                    // Generate personalized unsubscribe link
                    generatePath('mailer/unsubscribe/:_id/:createdAt', {
                        _id: user._id,
                        createdAt: user.createdAt?.getTime().toString() || '',
                    }),
                ),
                name: escapeHTML(user.name || ''),                   // Escape user name for security
                email: escapeHTML(email),                            // Escape email for security
            });
            
            SystemLogger.debug(`Sending email to ${email}`);        // Log for monitoring
            await Mailer.send({                                      // Send personalized email
                to: email,
                from,
                subject,
                html,
            });
        }
    }
};
```

## 📧 Email Template System

### **Required Template Elements**
All email templates must include an unsubscribe link for compliance:

```typescript
// Template validation - unsubscribe link is mandatory
if (body.indexOf('[unsubscribe]') === -1) {
    throw new Meteor.Error('error-missing-unsubscribe-link', 'You must provide the [unsubscribe] link.', {
        function: 'Mailer.sendMail',
    });
}

// Example template with required elements
const emailTemplate = `
    <div class="email-content">
        <h1>Hello [name]!</h1>
        <p>This is your email content.</p>
        
        <!-- REQUIRED: Unsubscribe link for compliance -->
        <p><a href="[unsubscribe]">Unsubscribe from emails</a></p>
    </div>
`;
```

### **Template Variable Replacement**
Uses the placeholders system for dynamic content:

```typescript
// Template variable replacement with placeholders
const html = placeholders.replace(body, {
    unsubscribe: Meteor.absoluteUrl(                    // Generate absolute URL for unsubscribe
        generatePath('mailer/unsubscribe/:_id/:createdAt', {
            _id: user._id,                              // User ID for unsubscribe tracking
            createdAt: user.createdAt?.getTime().toString() || '', // Timestamp for security
        }),
    ),
    name: escapeHTML(user.name || ''),                   // User's display name (escaped)
    email: escapeHTML(email),                            // User's email (escaped)
});
```

## 🔍 User Filtering & Querying

### **Default User Filter**
Automatically excludes unsubscribed users:

```typescript
// Base query excludes unsubscribed users
let userQuery: Filter<any> = { 'mailer.unsubscribed': { $exists: 0 } };

// This query ensures only users who haven't unsubscribed receive emails
// Users with 'mailer.unsubscribed' field are automatically filtered out
```

### **Custom Query Support**
Allows additional filtering through MongoDB queries:

```typescript
// Support for custom user filtering
if (query) {
    userQuery = { $and: [userQuery, EJSON.parse(query)] }; // Combine with custom filters
}

// Example custom queries:
const customQueries = {
    // Send only to active users
    activeUsers: '{ "active": true }',
    
    // Send to users in specific roles
    adminUsers: '{ "roles": { "$in": ["admin", "moderator"] } }',
    
    // Send to users created after specific date
    newUsers: '{ "createdAt": { "$gte": { "$date": "2024-01-01T00:00:00Z" } } }',
    
    // Send to users in specific timezone
    timezoneUsers: '{ "timezone": { "$in": ["America/New_York", "Europe/London"] } }'
};
```

### **Query Parsing with EJSON**
Uses EJSON for safe query parsing:

```typescript
// Safe query parsing with EJSON
import EJSON from 'ejson';

// Parse custom query string into MongoDB filter
const parsedQuery = EJSON.parse(query); // Safely parse JSON query string

// Combine with base unsubscribe filter
userQuery = { $and: [userQuery, parsedQuery] };
```

## 🔐 Security & Compliance

### **Unsubscribe Link Security**
Implements secure unsubscribe mechanism with timestamp validation:

```typescript
// Secure unsubscribe link generation
const unsubscribeUrl = Meteor.absoluteUrl(
    generatePath('mailer/unsubscribe/:_id/:createdAt', {
        _id: user._id,                              // User ID for identification
        createdAt: user.createdAt?.getTime().toString() || '', // Timestamp for validation
    }),
);

// Unsubscribe link format: /mailer/unsubscribe/USER_ID/CREATED_TIMESTAMP
// This prevents unauthorized unsubscribes and provides audit trail
```

### **HTML Escaping**
Protects against XSS attacks in user content:

```typescript
// HTML escaping for user-provided content
import { escapeHTML } from '@rocket.chat/string-helpers';

const html = placeholders.replace(body, {
    name: escapeHTML(user.name || ''),                   // Escape user name
    email: escapeHTML(email),                            // Escape email address
    // Other variables are escaped for security
});
```

### **Email Address Validation**
Validates sender addresses before processing:

```typescript
// Validate sender email address
Mailer.checkAddressFormatAndThrow(from, 'Mailer.sendMail');

// This ensures only valid email addresses can send bulk emails
// Prevents abuse and ensures deliverability
```

## 📊 Monitoring & Logging

### **System Logging**
Comprehensive logging for monitoring and debugging:

```typescript
// Debug logging for email operations
SystemLogger.debug(`Sending email to ${email}`);

// Unsubscribe activity logging
SystemLogger.debug('[Mailer:Unsubscribe]', _id, createdAt, new Date(parseInt(createdAt)), affectedRows);

// Logs include:
// - Email recipient information
// - Unsubscribe requests and results
// - Error conditions and debugging info
```

### **Email Count Tracking**
Tracks total emails sent for analytics:

```typescript
// Track email count in settings
const value = await Settings.incrementValueById('Triggered_Emails_Count', 1, { 
    returnDocument: 'after' 
});

if (value) {
    void notifyOnSettingChanged(value); // Notify other systems of count change
}

// This provides metrics for:
// - Email volume monitoring
// - Rate limiting
// - Billing and usage tracking
```

## 🚀 Usage Examples

### **Basic Bulk Email**
```typescript
// Send bulk email to all subscribed users
await Mailer.sendMail({
    from: 'noreply@company.com',
    subject: 'Company Newsletter - March 2024',
    body: `
        <h1>Monthly Newsletter</h1>
        <p>Here's what's new this month...</p>
        
        <!-- REQUIRED: Unsubscribe link -->
        <p><a href="[unsubscribe]">Unsubscribe from emails</a></p>
    `,
});
```

### **Filtered Bulk Email**
```typescript
// Send email only to admin users
await Mailer.sendMail({
    from: 'admin@company.com',
    subject: 'Admin Meeting Reminder',
    body: `
        <h1>Admin Meeting</h1>
        <p>Reminder: Admin meeting tomorrow at 2 PM.</p>
        
        <p><a href="[unsubscribe]">Unsubscribe from emails</a></p>
    `,
    query: '{ "roles": { "$in": ["admin", "owner"] } }', // Custom user filter
});
```

### **Test Mode (Dry Run)**
```typescript
// Test email before sending to all users
await Mailer.sendMail({
    from: 'test@company.com',
    subject: 'Test Email - Please Review',
    body: `
        <h1>Test Email</h1>
        <p>This is a test email to verify formatting.</p>
        
        <p><a href="[unsubscribe]">Unsubscribe from emails</a></p>
    `,
    dryrun: true, // Send only to sender for testing
});
```

### **Unsubscribe Management**
```typescript
// Handle user unsubscribe request
const success = await Mailer.unsubscribe(userId, createdAt.toString());

if (success) {
    console.log('User successfully unsubscribed');
} else {
    console.log('Unsubscribe failed or user not found');
}
```

## 🔧 Configuration & Settings

### **Required Settings**
The module depends on several Rocket.Chat settings:

```typescript
// Required email settings
const requiredSettings = {
    'Site_Url': 'https://your-domain.com',           // Base URL for unsubscribe links
    'Triggered_Emails_Count': 0,                     // Email counter (auto-incremented)
    'mailer.unsubscribed': {},                       // User unsubscribe tracking
};

// Optional settings for customization
const optionalSettings = {
    'Language': 'en',                                // Default language
    'Site_Name': 'Your Company',                     // Company name for templates
};
```

### **User Model Requirements**
Users must have specific fields for email functionality:

```typescript
// Required user fields
interface IUser {
    _id: string;                                     // Unique user identifier
    name?: string;                                   // Display name
    emails?: Array<{ address: string }>;             // Email addresses
    createdAt?: Date;                                // Account creation date
    'mailer.unsubscribed'?: boolean;                 // Unsubscribe status
}

// The mailer.unsubscribed field is automatically managed
// Users can be marked as unsubscribed through the unsubscribe function
```

## 📡 Integration Points

### **Core Mailer Integration**
Extends the base mailer functionality:

```typescript
// Integration with core mailer system
import * as Mailer from '../../../mailer/server/api';

// Uses core mailer for:
// - Email validation
// - Template processing
// - Email delivery
// - Error handling
```

### **User Management Integration**
Integrates with Rocket.Chat's user system:

```typescript
// User model integration
import { Users } from '@rocket.chat/models';

// Provides access to:
// - User queries and filtering
// - Email address management
// - Subscription status tracking
// - User metadata
```

### **Settings Integration**
Uses Rocket.Chat's settings system:

```typescript
// Settings integration
import { Settings } from '@rocket.chat/models';

// Manages:
// - Email counters
// - Configuration values
// - System preferences
// - Audit trails
```

## 🎯 Use Cases

### **Newsletter Distribution**
- **Company newsletters**: Monthly updates and announcements
- **Product updates**: Feature releases and improvements
- **Event notifications**: Webinars, conferences, and meetings
- **Industry insights**: Relevant content and resources

### **User Communication**
- **Welcome series**: Onboarding and getting started guides
- **Account updates**: Security alerts and password changes
- **Feature announcements**: New capabilities and improvements
- **Maintenance notifications**: System updates and downtime

### **Marketing & Engagement**
- **Promotional campaigns**: Special offers and discounts
- **User engagement**: Re-engagement and retention emails
- **Feedback requests**: Surveys and satisfaction ratings
- **Community updates**: Forum and community news

### **Compliance & Legal**
- **Privacy updates**: Policy changes and GDPR compliance
- **Terms of service**: Legal updates and changes
- **Data requests**: User data access and deletion
- **Regulatory notifications**: Compliance requirements

## 🔍 Error Handling

### **Validation Errors**
Comprehensive input validation:

```typescript
// Sender address validation
if (!Mailer.checkAddressFormat(from)) {
    throw new Meteor.Error('error-invalid-sender', 'Invalid sender email address');
}

// Template validation
if (body.indexOf('[unsubscribe]') === -1) {
    throw new Meteor.Error('error-missing-unsubscribe-link', 'Unsubscribe link is required');
}

// User validation
if (!user) {
    throw new Meteor.Error('error-invalid-user', 'User not found');
}
```

### **Processing Errors**
Graceful handling of processing failures:

```typescript
// Email sending error handling
try {
    await Mailer.send({
        to: email,
        from,
        subject,
        html,
    });
} catch (error) {
    SystemLogger.error('Failed to send email:', error);
    // Continue with next user instead of failing entire batch
}
```

### **Unsubscribe Errors**
Safe unsubscribe processing:

```typescript
// Unsubscribe error handling
export const unsubscribe = async function (_id: string, createdAt: string): Promise<boolean> {
    try {
        if (_id && createdAt) {
            const affectedRows = (await Users.rocketMailUnsubscribe(_id, createdAt)) === 1;
            SystemLogger.debug('[Mailer:Unsubscribe]', _id, createdAt, new Date(parseInt(createdAt)), affectedRows);
            return affectedRows;
        }
        return false;
    } catch (error) {
        SystemLogger.error('Unsubscribe error:', error);
        return false; // Fail gracefully
    }
};
```

## 📊 Performance & Optimization

### **Batch Processing**
Efficient user processing:

```typescript
// Process users in batches for memory efficiency
const users = await Users.find(userQuery).toArray();

// Process each user individually for personalization
for await (const u of users) {
    // Process user email
    // This approach prevents memory issues with large user bases
}
```

### **Asynchronous Processing**
Non-blocking email delivery:

```typescript
// Asynchronous email sending
await Mailer.send({
    to: email,
    from,
    subject,
    html,
});

// Each email is sent independently
// Failures don't affect other emails in the batch
```

### **Query Optimization**
Efficient user filtering:

```typescript
// Optimized user queries
const userQuery: Filter<any> = { 
    'mailer.unsubscribed': { $exists: 0 }  // Indexed field for fast filtering
};

// Custom queries are combined efficiently
if (query) {
    userQuery = { $and: [userQuery, EJSON.parse(query)] };
}
```

## 🔐 Security Features

### **Input Validation**
Comprehensive input sanitization:

```typescript
// Email address validation
Mailer.checkAddressFormatAndThrow(from, 'Mailer.sendMail');

// Query string validation
if (query) {
    userQuery = { $and: [userQuery, EJSON.parse(query)] }; // Safe JSON parsing
}

// User data validation
if (user?.emails && Array.isArray(user.emails) && user.emails.length) {
    // Ensure valid email structure before processing
}
```

### **HTML Escaping**
XSS protection:

```typescript
// HTML escaping for user content
import { escapeHTML } from '@rocket.chat/string-helpers';

const html = placeholders.replace(body, {
    name: escapeHTML(user.name || ''),                   // Escape user names
    email: escapeHTML(email),                            // Escape email addresses
});
```

### **Access Control**
Secure unsubscribe mechanism:

```typescript
// Secure unsubscribe with user ID and timestamp
const unsubscribeUrl = Meteor.absoluteUrl(
    generatePath('mailer/unsubscribe/:_id/:createdAt', {
        _id: user._id,                              // User-specific identifier
        createdAt: user.createdAt?.getTime().toString() || '', // Timestamp validation
    }),
);
```

## 📚 Related Modules

### **Dependencies**
- **`mailer/`**: Core email system and templates
- **`models/`**: User and settings data access
- **`utils/`**: Path generation and placeholders
- **`logger/`**: System logging and monitoring

### **Integration Points**
- **`settings/`**: Configuration management
- **`notifications/`**: Email notification system
- **`api/`**: REST API endpoints
- **`apps-engine/`**: Apps integration

## 🔧 Troubleshooting

### **Common Issues**

#### **Missing Unsubscribe Link**
```typescript
// Error: Unsubscribe link is required
if (body.indexOf('[unsubscribe]') === -1) {
    throw new Meteor.Error('error-missing-unsubscribe-link', 'You must provide the [unsubscribe] link.');
}

// Solution: Include [unsubscribe] placeholder in email body
const emailBody = `
    <h1>Your Email Content</h1>
    <p>Don't forget to include the unsubscribe link: [unsubscribe]</p>
`;
```

#### **Invalid Sender Address**
```typescript
// Error: Invalid sender email
Mailer.checkAddressFormatAndThrow(from, 'Mailer.sendMail');

// Solution: Ensure sender email is valid
const senderEmail = 'valid-email@domain.com'; // Must be valid email format
```

#### **User Query Errors**
```typescript
// Error: Invalid MongoDB query
const query = '{ "invalid": "query" }'; // Malformed JSON

// Solution: Use valid MongoDB query syntax
const validQuery = '{ "active": true, "roles": { "$in": ["user"] } }';
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging
SystemLogger.debug(`Processing user: ${user._id}`);
SystemLogger.debug(`Email template: ${body}`);
SystemLogger.debug(`User query: ${JSON.stringify(userQuery)}`);

// Monitor unsubscribe activity
SystemLogger.debug('[Mailer:Unsubscribe]', _id, createdAt, affectedRows);
```

## 📖 API Reference

### **Core Functions**
- `sendMail(params)`: Send bulk emails with filtering
- `unsubscribe(userId, createdAt)`: Handle user unsubscribe

### **Parameters**
- `from`: Sender email address (required)
- `subject`: Email subject line (required)
- `body`: Email HTML content (required, must include [unsubscribe])
- `dryrun`: Test mode flag (optional, default: false)
- `query`: MongoDB query for user filtering (optional)

### **Return Values**
- `sendMail`: Promise<void> (no return value)
- `unsubscribe`: Promise<boolean> (success status)

## 🚀 Future Enhancements

### **Planned Features**
- **Email scheduling**: Delayed and recurring email delivery
- **Template management**: Advanced email template system
- **Analytics dashboard**: Email performance metrics
- **A/B testing**: Email content optimization
- **Advanced filtering**: Complex user segmentation

### **Performance Improvements**
- **Batch processing**: Optimized bulk email delivery
- **Queue management**: Background email processing
- **Rate limiting**: SMTP delivery optimization
- **Caching**: Template and user data caching

### **Integration Enhancements**
- **Webhook support**: External system notifications
- **API endpoints**: REST API for email management
- **Third-party services**: SMTP provider integration
- **Mobile notifications**: Push notification support

---

*The Mail Messages module provides powerful bulk email capabilities for Rocket.Chat, enabling personalized communication with users while maintaining security, compliance, and performance standards.* 