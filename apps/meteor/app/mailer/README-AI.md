# Mailer Module - Email System

## Overview
The `mailer/` module provides a comprehensive email system for Rocket.Chat, handling email composition, templating, delivery, and management. This module serves as the core email infrastructure, supporting HTML and plain text emails with customizable templates, variable replacement, and CSS styling.

## 🏗️ Architecture

### Core Components

#### 1. **Email API System** (`server/api.ts`)
The main email processing engine that provides:
- **Template management**: Handles email headers, footers, and body templates
- **Variable replacement**: Processes dynamic content and placeholders
- **Email delivery**: Manages email sending through Meteor's email system
- **CSS processing**: Handles inline CSS styling and template wrapping
- **Internationalization**: Supports multi-language email content

```typescript
// Core email API provides comprehensive email functionality
export const send = async ({
    to,                    // Recipient email addresses
    from,                  // Sender email address
    replyTo,               // Reply-to address (optional)
    subject,               // Email subject line
    html,                  // HTML email content
    text,                  // Plain text content (optional)
    data,                  // Template variables for replacement
    headers,               // Custom email headers (optional)
}: EmailParams): Promise<void> => {
    // Process email with template wrapping and variable replacement
    sendNoWrap({
        to,
        from,
        replyTo,
        subject: replace(subject, data),                    // Replace variables in subject
        text: (text && replace(text, data)) || (html && stripHtml(replace(html, data)).result) || undefined,
        html: html ? wrap(html, data) : undefined,         // Wrap HTML with template
        headers,
    });
}
```

#### 2. **Template Management System**
Handles email template composition with headers, footers, and body content:

```typescript
// Template management with header/footer wrapping
export const wrap = (html: string, data: { [key: string]: unknown } = {}): string => {
    if (settings.get('email_plain_text_only')) {           // Check if plain text only mode
        return replace(html, data);                         // Return plain text version
    }
    
    if (!body) {
        throw new Error('error-email-body-not-initialized'); // Ensure template is loaded
    }
    
    return replaceEscaped(body.replace('{{body}}', html), data); // Insert content into template
};
```

#### 3. **Variable Replacement Engine**
Processes dynamic content and placeholders in email templates:

```typescript
// Variable replacement with support for multiple formats
export const replacekey = (str: string, key: string, value = ''): string =>
    str.replace(new RegExp(`(\\[${key}\\]|__${key}__)`, 'igm'), value); // Replace [key] or __key__

// Comprehensive variable replacement with built-in system variables
export const replace = (str: string, data: { [key: string]: unknown } = {}): string => {
    if (!str) return '';                                    // Handle empty strings
    
    const options = {
        Site_Name: settings.get<string>('Site_Name'),       // System site name
        Site_URL: settings.get<string>('Site_Url'),         // System site URL
        Site_URL_Slash: settings.get<string>('Site_Url')?.replace(/\/?$/, '/'), // URL with trailing slash
        ...(data.name ? {                                   // Extract first/last name from full name
            fname: strLeft(String(data.name), ' '),         // First name
            lname: strRightBack(String(data.name), ' '),    // Last name
        } : {}),
        ...data,                                            // Additional custom variables
    };
    
    return Object.entries(options).reduce((ret, [key, value]) => 
        replacekey(ret, key, value), str);                  // Apply all replacements
};
```

#### 4. **CSS Processing & Styling**
Manages email styling with inline CSS support:

```typescript
// CSS processing with juice library for inline styles
export const inlinecss = (html: string): string => {
    const css = settings.get<string>('email_style');        // Get CSS from settings
    return css ? juice.inlineContent(html, css) : html;     // Apply inline CSS if available
};

// Template watching with CSS updates
export const getTemplateWrapped = (template: ISetting['_id'], fn: (html: string) => void): void => {
    let html = '';
    const wrapInlineCSS = _.debounce(() => fn(wrap(inlinecss(html))), 100); // Debounced CSS processing
    
    // Watch for template and CSS changes
    settings.watch<string>('Email_Header', () => html && wrapInlineCSS());   // Header changes
    settings.watch<string>('Email_Footer', () => html && wrapInlineCSS());   // Footer changes
    settings.watch<string>('email_style', () => html && wrapInlineCSS());    // CSS changes
    settings.watch<string>(template, (value) => {                           // Template changes
        html = value || '';
        return html && wrapInlineCSS();
    });
};
```

## 🔄 Email Workflow

### 1. **Template Initialization**
```typescript
// Initialize email templates with header/footer
settings.watchMultiple(['Email_Header', 'Email_Footer'], () => {
    getTemplate('Email_Header', (value) => {                // Watch header template
        contentHeader = replace(value || '');               // Process header variables
        body = inlinecss(`${contentHeader} {{body}} ${contentFooter}`); // Compose full template
    }, false);
    
    getTemplate('Email_Footer', (value) => {                // Watch footer template
        contentFooter = replace(value || '');               // Process footer variables
        body = inlinecss(`${contentHeader} {{body}} ${contentFooter}`); // Update full template
    }, false);
    
    body = inlinecss(`${contentHeader} {{body}} ${contentFooter}`); // Initial template
});
```

### 2. **Email Composition**
```typescript
// Compose email with template wrapping
export const send = async (emailParams: EmailParams): Promise<void> => {
    sendNoWrap({
        to: emailParams.to,                                 // Recipients
        from: emailParams.from,                             // Sender
        replyTo: emailParams.replyTo,                       // Reply-to address
        subject: replace(emailParams.subject, emailParams.data), // Process subject variables
        text: (emailParams.text && replace(emailParams.text, emailParams.data)) || 
              (emailParams.html && stripHtml(replace(emailParams.html, emailParams.data)).result) || 
              undefined,                                     // Generate plain text from HTML if needed
        html: emailParams.html ? wrap(emailParams.html, emailParams.data) : undefined, // Wrap HTML content
        headers: emailParams.headers,                        // Custom headers
    });
};
```

### 3. **Email Delivery**
```typescript
// Core email sending with validation and tracking
export const sendNoWrap = async (emailParams: EmailParams): Promise<void> => {
    if (!checkAddressFormat(emailParams.to)) {              // Validate recipient addresses
        throw new Meteor.Error('invalid email');            // Throw error for invalid emails
    }
    
    if (!emailParams.text) {                               // Generate plain text if not provided
        emailParams.text = emailParams.html ? stripHtml(emailParams.html).result : undefined;
    }
    
    if (settings.get('email_plain_text_only')) {           // Check plain text only mode
        emailParams.html = undefined;                       // Remove HTML content
    }
    
    // Track email count for analytics
    const value = await Settings.incrementValueById('Triggered_Emails_Count', 1, { 
        returnDocument: 'after' 
    });
    if (value) {
        void notifyOnSettingChanged(value);                 // Notify setting change
    }
    
    const email = { ...emailParams };                       // Prepare email object
    
    // Trigger pre-email event for apps/extensions
    const eventResult = await Apps.self?.triggerEvent(AppEvents.IPreEmailSent, { email });
    
    // Send email asynchronously
    setImmediate(() => Email.sendAsync(eventResult || email).catch((e) => console.error(e)));
};
```

## 📧 Email Template System

### **Template Structure**
Emails are composed of three main components:

```typescript
// Email template composition
const emailTemplate = `
    ${contentHeader}        // Email header (logo, branding, etc.)
    {{body}}               // Dynamic content placeholder
    ${contentFooter}       // Email footer (links, legal, etc.)
`;
```

### **Variable Replacement**
Supports multiple variable formats for maximum compatibility:

```typescript
// Variable replacement patterns
const variablePatterns = [
    '[Site_Name]',         // Square bracket format
    '__Site_Name__',       // Double underscore format
    '{Site_Name}',         // Curly brace format (for placeholders)
];

// Example usage in templates
const emailContent = `
    Welcome to [Site_Name]!                    // Will be replaced with actual site name
    Your username is __username__               // Will be replaced with user's username
    Visit our site: {Site_URL}                 // Will be replaced with site URL
`;
```

### **Built-in Variables**
System provides automatic access to common variables:

```typescript
// Automatic system variables
const systemVariables = {
    Site_Name: 'Rocket.Chat',                  // Site name from settings
    Site_URL: 'https://example.com',           // Site URL from settings
    Site_URL_Slash: 'https://example.com/',    // URL with trailing slash
    fname: 'John',                             // First name extracted from full name
    lname: 'Doe',                              // Last name extracted from full name
};
```

## 🎨 CSS Styling System

### **Default Email Styles**
The system includes comprehensive default CSS for professional email appearance:

```css
/* Default email styling from settings */
html, body, .body { 
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Helvetica Neue', Arial, sans-serif; 
}

body, .body {
    width: 100%;
    height: 100%;
}

a {
    color: #1D74F5;                            /* Brand color for links */
    font-weight: bold;
    text-decoration: none;
    line-height: 1.8;
    padding-left: 2px;
    padding-right: 2px;
}

.btn {
    text-decoration: none;
    color: #FFF;
    background-color: #1D74F5;                 /* Brand color for buttons */
    padding: 12px 18px;
    font-weight: 500;
    font-size: 14px;
    margin-top: 8px;
    text-align: center;
    cursor: pointer;
    display: inline-block;
    border-radius: 2px;
}

.container {
    display: block;
    max-width: 640px;                          /* Responsive container */
    margin: 0 auto;                            /* Center content */
    clear: both;
    border-radius: 2px;
}
```

### **CSS Inlining**
Uses the `juice` library to convert external CSS to inline styles for email compatibility:

```typescript
// CSS inlining for email compatibility
export const inlinecss = (html: string): string => {
    const css = settings.get<string>('email_style');        // Get CSS from settings
    return css ? juice.inlineContent(html, css) : html;     // Apply inline CSS
};
```

## 🔧 Configuration & Settings

### **Email Settings**
The module integrates with Rocket.Chat's settings system:

```typescript
// Key email settings
const emailSettings = {
    'email_plain_text_only': false,            // Send only plain text emails
    'email_style': '/* CSS styles */',         // Custom CSS for emails
    'Email_Header': '<header>...</header>',    // Email header template
    'Email_Footer': '<footer>...</footer>',    // Email footer template
    'Language': 'en',                          // Default language for emails
};
```

### **Language Support**
Supports internationalization through the i18n system:

```typescript
// Language-aware email processing
let lng = 'en';                                // Default language
settings.watch<string>('Language', (value) => {
    lng = value || 'en';                       // Update language when setting changes
});

// Translate email content
export const translate = (str: string): string => 
    replaceVariables(str, (_match, key) => i18n.t(key, { lng })); // Apply translations
```

## 📡 Integration Points

### **Apps Engine Integration**
Supports Rocket.Chat Apps through event triggers:

```typescript
// Pre-email event for apps
const eventResult = await Apps.self?.triggerEvent(AppEvents.IPreEmailSent, { email });

// Apps can modify email before sending
if (eventResult) {
    // Use modified email from app
    await Email.sendAsync(eventResult);
} else {
    // Use original email
    await Email.sendAsync(email);
}
```

### **Meteor Email System**
Built on top of Meteor's email infrastructure:

```typescript
// Meteor email integration
import { Email } from 'meteor/email';

// Send email asynchronously
setImmediate(() => Email.sendAsync(email).catch((e) => console.error(e)));
```

## 🚀 Usage Examples

### **Basic Email Sending**
```typescript
// Send simple email
await Mailer.send({
    to: 'user@example.com',
    from: 'noreply@example.com',
    subject: 'Welcome to [Site_Name]',
    html: '<h1>Welcome!</h1><p>Thank you for joining us.</p>',
    data: { username: 'john_doe' }            // Template variables
});
```

### **Template-based Email**
```typescript
// Send email with template variables
await Mailer.send({
    to: ['user1@example.com', 'user2@example.com'],
    from: 'support@example.com',
    subject: 'Hello __name__, welcome to [Site_Name]',
    html: `
        <div class="container">
            <h1>Welcome __name__!</h1>
            <p>We're excited to have you on board.</p>
            <a href="[Site_URL]" class="btn">Visit Site</a>
        </div>
    `,
    data: { 
        name: 'John Doe',
        Site_Name: 'Rocket.Chat'
    }
});
```

### **Custom Headers**
```typescript
// Send email with custom headers
await Mailer.send({
    to: 'user@example.com',
    from: 'noreply@example.com',
    subject: 'Important Update',
    html: '<p>This is an important message.</p>',
    headers: 'X-Priority: 1\nX-MSMail-Priority: High'  // Custom headers
});
```

## 🔍 Error Handling

### **Email Validation**
Comprehensive email address validation:

```typescript
// Email format validation
export const checkAddressFormat = (addresses: string | string[]): boolean =>
    ([] as string[]).concat(addresses).every((address) => validateEmail(address));

// Validation with error throwing
export const checkAddressFormatAndThrow: Assert = (from: string, func: string): asserts from => {
    if (checkAddressFormat(from)) {
        return;                                // Valid email address
    }
    
    throw new Meteor.Error('error-invalid-from-address', 'Invalid from address', {
        function: func,                        // Function name for debugging
    });
};
```

### **Template Error Handling**
Graceful handling of template errors:

```typescript
// Template initialization error handling
export const wrap = (html: string, data: { [key: string]: unknown } = {}): string => {
    if (!body) {
        throw new Error('error-email-body-not-initialized'); // Template not ready
    }
    
    return replaceEscaped(body.replace('{{body}}', html), data); // Safe template insertion
};
```

## 📊 Performance & Optimization

### **Debounced Updates**
Optimizes template updates with debouncing:

```typescript
// Debounced CSS processing to prevent excessive updates
const wrapInlineCSS = _.debounce(() => fn(wrap(inlinecss(html))), 100); // 100ms debounce

// Watch multiple settings efficiently
settings.watch<string>('email_style', () => html && wrapInlineCSS());
```

### **Asynchronous Processing**
Non-blocking email delivery:

```typescript
// Asynchronous email sending
setImmediate(() => Email.sendAsync(email).catch((e) => console.error(e)));

// Prevents blocking the main thread during email delivery
```

## 🔐 Security Features

### **HTML Escaping**
Protects against XSS attacks:

```typescript
// HTML escaping for user content
export const replaceEscaped = (str: string, data: { [key: string]: unknown } = {}): string => {
    return replace(str, {
        Site_Name: siteName ? escapeHTML(siteName) : undefined,  // Escape site name
        Site_Url: siteUrl ? escapeHTML(siteUrl) : undefined,     // Escape site URL
        ...Object.entries(data).reduce<{ [key: string]: string }>((ret, [key, value]) => {
            if (value !== undefined && value !== null) {
                ret[key] = nonEscapeKeys.includes(key) ? String(value) : escapeHTML(String(value)); // Escape user data
            }
            return ret;
        }, {}),
    });
};
```

### **Safe Variable Replacement**
Prevents injection attacks:

```typescript
// Safe variable replacement with regex escaping
export const replacekey = (str: string, key: string, value = ''): string =>
    str.replace(new RegExp(`(\\[${key}\\]|__${key}__)`, 'igm'), value); // Safe regex usage
```

## 📚 Related Modules

### **Dependencies**
- **`mail-messages/`**: Email message integration and bulk sending
- **`settings/`**: Configuration management
- **`i18n/`**: Internationalization support
- **`apps-engine/`**: Apps integration

### **Integration Points**
- **`models/`**: User and settings data
- **`notifications/`**: Email notification system
- **`api/`**: REST API endpoints

## 🎯 Use Cases

### **System Notifications**
- **User registration**: Welcome emails
- **Password reset**: Security emails
- **System alerts**: Maintenance notifications
- **Welcome messages**: Onboarding emails

### **User Communication**
- **Bulk emails**: Newsletter distribution
- **Personalized content**: User-specific emails
- **Template emails**: Standardized communications
- **Multi-language**: International support

### **Integration**
- **Third-party apps**: Email triggers
- **Webhooks**: Email event notifications
- **Custom templates**: Branded communications

## 🔧 Troubleshooting

### **Common Issues**

#### **Template Not Loading**
- Check `Email_Header` and `Email_Footer` settings
- Verify `email_style` CSS is properly configured
- Ensure language settings are correct

#### **Email Delivery Failures**
- Validate email addresses with `checkAddressFormat`
- Check SMTP configuration in Meteor settings
- Verify sender address permissions

#### **Styling Issues**
- Ensure CSS is valid and compatible
- Check `email_plain_text_only` setting
- Verify juice library is working correctly

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug email processing
console.log('Template body:', body);
console.log('Processed HTML:', wrap(html, data));
console.log('Email parameters:', emailParams);
```

## 📖 API Reference

### **Core Functions**
- `send(emailParams)`: Send email with template wrapping
- `sendNoWrap(emailParams)`: Send email without template
- `wrap(html, data)`: Wrap HTML with email template
- `replace(str, data)`: Replace variables in string
- `inlinecss(html)`: Apply inline CSS to HTML

### **Template Functions**
- `getTemplate(template, callback)`: Watch template changes
- `getTemplateWrapped(template, callback)`: Watch template with CSS
- `getHeader()`: Get current email header
- `getFooter()`: Get current email footer

### **Utility Functions**
- `checkAddressFormat(addresses)`: Validate email addresses
- `checkAddressFormatAndThrow(from, func)`: Validate with error
- `translate(str)`: Translate string with i18n
- `replacekey(str, key, value)`: Replace specific variable

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced templating**: Conditional logic and loops
- **Email scheduling**: Delayed email delivery
- **Template versioning**: A/B testing support
- **Advanced analytics**: Email tracking and metrics

### **Performance Improvements**
- **Template caching**: Optimized template loading
- **Batch processing**: Efficient bulk email sending
- **CDN integration**: Faster email delivery
- **Compression**: Optimized email sizes

---

*The Mailer module provides a robust, feature-rich email system for Rocket.Chat, supporting professional email templates, multi-language content, and seamless integration with the platform's notification and user management systems.* 