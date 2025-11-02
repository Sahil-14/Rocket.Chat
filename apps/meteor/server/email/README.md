# Email Directory Documentation

## 📧 Email System Overview

The `email/` directory contains **email functionality and processing** for Rocket.Chat, including IMAP interception for email-to-message conversion and email processing features. This system enables email integration and communication.

## 📁 Email Directory Structure

```
email/
└── IMAPInterceptor.ts             # 📥 IMAP email interception
```

## 🔧 Core Email Components Documentation

### **1. IMAP Interceptor** (`IMAPInterceptor.ts`)
**Role**: Intercepts and processes incoming emails
- **Functionality**: Email-to-message conversion, IMAP monitoring, email processing
- **Key Features**:
  - IMAP email monitoring
  - Email-to-message conversion
  - Email parsing and processing
  - Room-based email routing

#### **IMAP Interceptor Implementation**
```typescript
// IMAP interceptor for email processing
import { ImapFlow } from 'imapflow';

class IMAPInterceptor {
    private client: ImapFlow;
    private isRunning: boolean = false;
    private checkInterval: number = 30000; // 30 seconds
    
    constructor() {
        this.initializeIMAPClient();
    }
    
    // Initialize IMAP client
    private initializeIMAPClient() {
        const imapConfig = {
            host: settings.get('Email_IMAP_Host'),
            port: settings.get('Email_IMAP_Port') || 993,
            secure: settings.get('Email_IMAP_Secure') || true,
            auth: {
                user: settings.get('Email_IMAP_User'),
                pass: settings.get('Email_IMAP_Password')
            }
        };
        
        this.client = new ImapFlow(imapConfig);
    }
    
    // Start email interception
    async startInterception() {
        if (this.isRunning) {
            Logger.warn('IMAP interceptor already running');
            return;
        }
        
        try {
            await this.client.connect();
            Logger.info('IMAP interceptor connected successfully');
            
            this.isRunning = true;
            this.startEmailMonitoring();
        } catch (error) {
            Logger.error('Failed to start IMAP interceptor:', error);
            throw error;
        }
    }
    
    // Stop email interception
    async stopInterception() {
        if (!this.isRunning) {
            return;
        }
        
        this.isRunning = false;
        await this.client.logout();
        Logger.info('IMAP interceptor stopped');
    }
    
    // Start email monitoring
    private startEmailMonitoring() {
        setInterval(async () => {
            if (!this.isRunning) return;
            
            try {
                await this.checkNewEmails();
            } catch (error) {
                Logger.error('Email monitoring error:', error);
            }
        }, this.checkInterval);
    }
    
    // Check for new emails
    private async checkNewEmails() {
        const lock = await this.client.getMailboxLock('INBOX');
        
        try {
            // Search for unread emails
            const messages = await this.client.search({
                unseen: true,
                since: new Date(Date.now() - 24 * 60 * 60 * 1000) // Last 24 hours
            });
            
            for (const message of messages) {
                await this.processEmail(message);
            }
        } finally {
            lock.release();
        }
    }
    
    // Process individual email
    private async processEmail(message: any) {
        try {
            // Fetch email content
            const emailData = await this.fetchEmailContent(message);
            
            // Parse email
            const parsedEmail = await this.parseEmail(emailData);
            
            // Convert to message
            const messageData = await this.convertEmailToMessage(parsedEmail);
            
            // Send to appropriate room
            await this.sendEmailToRoom(messageData);
            
            // Mark email as read
            await this.markEmailAsRead(message);
            
            Logger.info('Email processed successfully', {
                messageId: message.uid,
                subject: parsedEmail.subject
            });
        } catch (error) {
            Logger.error('Failed to process email:', error);
        }
    }
    
    // Fetch email content
    private async fetchEmailContent(message: any) {
        const { content } = await this.client.download(message.uid);
        
        return {
            uid: message.uid,
            envelope: message.envelope,
            content: content.toString()
        };
    }
    
    // Parse email content
    private async parseEmail(emailData: any) {
        const parsed = {
            uid: emailData.uid,
            from: emailData.envelope.from[0]?.address || '',
            to: emailData.envelope.to[0]?.address || '',
            subject: emailData.envelope.subject || '',
            date: emailData.envelope.date,
            content: this.extractEmailContent(emailData.content),
            attachments: await this.extractAttachments(emailData.content)
        };
        
        return parsed;
    }
    
    // Extract email content
    private extractEmailContent(emailContent: string) {
        // Parse MIME content
        const lines = emailContent.split('\n');
        let inBody = false;
        let body = '';
        
        for (const line of lines) {
            if (line.trim() === '') {
                inBody = true;
                continue;
            }
            
            if (inBody && !line.startsWith('--')) {
                body += line + '\n';
            }
        }
        
        return body.trim();
    }
    
    // Extract email attachments
    private async extractAttachments(emailContent: string) {
        const attachments = [];
        
        // Parse MIME parts for attachments
        const parts = this.parseMIMEParts(emailContent);
        
        for (const part of parts) {
            if (part.contentDisposition && part.contentDisposition.type === 'attachment') {
                attachments.push({
                    filename: part.contentDisposition.params.filename,
                    contentType: part.contentType,
                    content: part.content
                });
            }
        }
        
        return attachments;
    }
    
    // Convert email to message
    private async convertEmailToMessage(parsedEmail: any) {
        // Determine target room based on email address
        const targetRoom = await this.determineTargetRoom(parsedEmail.to);
        
        // Create message content
        const messageContent = this.createMessageContent(parsedEmail);
        
        // Create message object
        const message = {
            rid: targetRoom._id,
            msg: messageContent,
            ts: parsedEmail.date,
            u: {
                _id: 'email-system',
                username: 'email',
                name: 'Email System'
            },
            emailMetadata: {
                from: parsedEmail.from,
                subject: parsedEmail.subject,
                originalUid: parsedEmail.uid
            }
        };
        
        return message;
    }
    
    // Determine target room based on email address
    private async determineTargetRoom(emailAddress: string) {
        // Check for room-specific email addresses
        const roomEmail = await Rooms.findOne({
            'email.address': emailAddress
        });
        
        if (roomEmail) {
            return roomEmail;
        }
        
        // Check for channel email addresses
        const channelEmail = await Rooms.findOne({
            'email.address': emailAddress,
            t: 'c'
        });
        
        if (channelEmail) {
            return channelEmail;
        }
        
        // Default to general email room
        return await Rooms.findOne({
            'email.address': settings.get('Email_Default_Room')
        });
    }
    
    // Create message content from email
    private createMessageContent(parsedEmail: any) {
        let content = '';
        
        // Add email header
        content += `**Email from:** ${parsedEmail.from}\n`;
        content += `**Subject:** ${parsedEmail.subject}\n`;
        content += `**Date:** ${parsedEmail.date.toLocaleString()}\n\n`;
        
        // Add email body
        content += parsedEmail.content;
        
        // Add attachment information
        if (parsedEmail.attachments.length > 0) {
            content += '\n\n**Attachments:**\n';
            for (const attachment of parsedEmail.attachments) {
                content += `- ${attachment.filename}\n`;
            }
        }
        
        return content;
    }
    
    // Send email to room
    private async sendEmailToRoom(messageData: any) {
        try {
            // Insert message
            const messageId = await Messages.insert(messageData);
            
            // Process attachments
            if (messageData.emailMetadata.attachments) {
                await this.processEmailAttachments(messageId, messageData.emailMetadata.attachments);
            }
            
            // Update room last message
            await Rooms.update(messageData.rid, {
                $set: {
                    lastMessage: messageData,
                    lm: messageData.ts
                }
            });
            
            // Broadcast to room
            StreamerCentral.instances.get('notify-room').emit(messageData.rid, {
                type: 'message',
                data: { ...messageData, _id: messageId }
            });
            
            Logger.info('Email sent to room', {
                messageId,
                roomId: messageData.rid,
                subject: messageData.emailMetadata.subject
            });
        } catch (error) {
            Logger.error('Failed to send email to room:', error);
            throw error;
        }
    }
    
    // Process email attachments
    private async processEmailAttachments(messageId: string, attachments: any[]) {
        for (const attachment of attachments) {
            try {
                // Upload attachment
                const fileId = await this.uploadEmailAttachment(attachment);
                
                // Add attachment to message
                await Messages.update(messageId, {
                    $push: {
                        attachments: {
                            id: fileId,
                            name: attachment.filename,
                            type: attachment.contentType
                        }
                    }
                });
            } catch (error) {
                Logger.error('Failed to process email attachment:', error);
            }
        }
    }
    
    // Upload email attachment
    private async uploadEmailAttachment(attachment: any) {
        const fileData = {
            name: attachment.filename,
            type: attachment.contentType,
            size: attachment.content.length,
            buffer: Buffer.from(attachment.content, 'base64')
        };
        
        // Use UFS to upload file
        const uploadResult = await ufsSystem.uploadFile(fileData, {
            store: 'email-attachments'
        });
        
        return uploadResult.id;
    }
    
    // Mark email as read
    private async markEmailAsRead(message: any) {
        await this.client.addFlags(message.uid, ['\\Seen']);
    }
    
    // Parse MIME parts
    private parseMIMEParts(emailContent: string) {
        const parts = [];
        const boundary = this.extractBoundary(emailContent);
        
        if (boundary) {
            const sections = emailContent.split(`--${boundary}`);
            
            for (const section of sections) {
                if (section.trim() && !section.includes('--')) {
                    const part = this.parseMIMEPart(section);
                    if (part) {
                        parts.push(part);
                    }
                }
            }
        }
        
        return parts;
    }
    
    // Extract MIME boundary
    private extractBoundary(emailContent: string) {
        const boundaryMatch = emailContent.match(/boundary="([^"]+)"/);
        return boundaryMatch ? boundaryMatch[1] : null;
    }
    
    // Parse MIME part
    private parseMIMEPart(section: string) {
        const lines = section.split('\n');
        const headers = {};
        let content = '';
        let inContent = false;
        
        for (const line of lines) {
            if (line.trim() === '') {
                inContent = true;
                continue;
            }
            
            if (!inContent) {
                const colonIndex = line.indexOf(':');
                if (colonIndex > 0) {
                    const key = line.substring(0, colonIndex).trim();
                    const value = line.substring(colonIndex + 1).trim();
                    headers[key.toLowerCase()] = value;
                }
            } else {
                content += line + '\n';
            }
        }
        
        return {
            contentType: headers['content-type'] || 'text/plain',
            contentDisposition: this.parseContentDisposition(headers['content-disposition']),
            content: content.trim()
        };
    }
    
    // Parse content disposition
    private parseContentDisposition(disposition: string) {
        if (!disposition) return null;
        
        const parts = disposition.split(';');
        const type = parts[0].trim();
        const params = {};
        
        for (let i = 1; i < parts.length; i++) {
            const part = parts[i].trim();
            const equalIndex = part.indexOf('=');
            if (equalIndex > 0) {
                const key = part.substring(0, equalIndex).trim();
                const value = part.substring(equalIndex + 1).trim().replace(/"/g, '');
                params[key] = value;
            }
        }
        
        return { type, params };
    }
}
```

## 🔄 Email Flow Patterns

### **Email Processing Pattern**
```typescript
// Email processing pattern
const emailProcessingPattern = async (emailData: any) => {
    // 1. Parse email
    const parsedEmail = await parseEmail(emailData);
    
    // 2. Validate email
    const validationResult = await validateEmail(parsedEmail);
    if (!validationResult.valid) {
        throw new Error(validationResult.reason);
    }
    
    // 3. Determine target room
    const targetRoom = await determineTargetRoom(parsedEmail);
    
    // 4. Convert to message
    const messageData = await convertEmailToMessage(parsedEmail, targetRoom);
    
    // 5. Send to room
    await sendEmailToRoom(messageData);
    
    // 6. Process attachments
    if (parsedEmail.attachments.length > 0) {
        await processEmailAttachments(messageData._id, parsedEmail.attachments);
    }
    
    return messageData;
};
```

### **Email Validation Pattern**
```typescript
// Email validation pattern
const validateEmail = async (parsedEmail: any) => {
    const errors = [];
    
    // Check required fields
    if (!parsedEmail.from) {
        errors.push('Missing sender email');
    }
    
    if (!parsedEmail.to) {
        errors.push('Missing recipient email');
    }
    
    // Check email format
    if (!isValidEmail(parsedEmail.from)) {
        errors.push('Invalid sender email format');
    }
    
    // Check content length
    if (parsedEmail.content.length > 10000) {
        errors.push('Email content too long');
    }
    
    // Check for spam indicators
    if (isSpamEmail(parsedEmail)) {
        errors.push('Email flagged as spam');
    }
    
    return {
        valid: errors.length === 0,
        errors
    };
};
```

## 🏗️ Email Architecture Patterns

### **Email Routing Pattern**
```typescript
// Email routing pattern
class EmailRouter {
    // Route email to appropriate room
    static async routeEmail(parsedEmail: any) {
        // Check for direct room routing
        const directRoom = await this.findDirectRoom(parsedEmail.to);
        if (directRoom) {
            return directRoom;
        }
        
        // Check for channel routing
        const channelRoom = await this.findChannelRoom(parsedEmail.to);
        if (channelRoom) {
            return channelRoom;
        }
        
        // Check for user routing
        const userRoom = await this.findUserRoom(parsedEmail.from);
        if (userRoom) {
            return userRoom;
        }
        
        // Default routing
        return await this.getDefaultRoom();
    }
    
    // Find direct room by email address
    private static async findDirectRoom(emailAddress: string) {
        return await Rooms.findOne({
            'email.address': emailAddress,
            t: 'd'
        });
    }
    
    // Find channel by email address
    private static async findChannelRoom(emailAddress: string) {
        return await Rooms.findOne({
            'email.address': emailAddress,
            t: 'c'
        });
    }
    
    // Find user room by sender email
    private static async findUserRoom(senderEmail: string) {
        const user = await Users.findOne({ 'emails.address': senderEmail });
        if (!user) return null;
        
        // Create or find DM room with email system
        return await this.createOrFindEmailRoom(user._id);
    }
}
```

### **Email Content Processing Pattern**
```typescript
// Email content processing pattern
class EmailContentProcessor {
    // Process email content
    static async processEmailContent(emailContent: string) {
        // Remove HTML tags
        const plainText = this.removeHTMLTags(emailContent);
        
        // Extract links
        const links = this.extractLinks(emailContent);
        
        // Extract mentions
        const mentions = this.extractMentions(plainText);
        
        // Process markdown
        const processedContent = this.processMarkdown(plainText);
        
        return {
            content: processedContent,
            links,
            mentions
        };
    }
    
    // Remove HTML tags
    private static removeHTMLTags(html: string) {
        return html.replace(/<[^>]*>/g, '');
    }
    
    // Extract links
    private static extractLinks(content: string) {
        const linkRegex = /https?:\/\/[^\s]+/g;
        return content.match(linkRegex) || [];
    }
    
    // Extract mentions
    private static extractMentions(content: string) {
        const mentionRegex = /@(\w+)/g;
        const mentions = [];
        let match;
        
        while ((match = mentionRegex.exec(content)) !== null) {
            mentions.push(match[1]);
        }
        
        return mentions;
    }
    
    // Process markdown
    private static processMarkdown(content: string) {
        // Convert email formatting to markdown
        let processed = content;
        
        // Convert bold
        processed = processed.replace(/\*\*(.*?)\*\*/g, '**$1**');
        
        // Convert italic
        processed = processed.replace(/\*(.*?)\*/g, '*$1*');
        
        // Convert links
        processed = processed.replace(/\[([^\]]+)\]\(([^)]+)\)/g, '[$1]($2)');
        
        return processed;
    }
}
```

## 🔧 Development Guidelines

### **Creating Email Processing**
1. **Email Handler Structure**:
   ```typescript
   // Email handler
   class EmailHandler {
       async processEmail(emailData: any) {
           try {
               // Parse email
               const parsedEmail = await this.parseEmail(emailData);
               
               // Validate email
               const validation = await this.validateEmail(parsedEmail);
               if (!validation.valid) {
                   throw new Error(validation.errors.join(', '));
               }
               
               // Process email
               const result = await this.processEmailContent(parsedEmail);
               
               return result;
           } catch (error) {
               Logger.error('Email processing failed:', error);
               throw error;
           }
       }
   }
   ```

2. **Email Configuration**:
   ```typescript
   // Email configuration
   const emailConfig = {
       imap: {
           host: settings.get('Email_IMAP_Host'),
           port: settings.get('Email_IMAP_Port'),
           secure: settings.get('Email_IMAP_Secure'),
           user: settings.get('Email_IMAP_User'),
           password: settings.get('Email_IMAP_Password')
       },
       processing: {
           checkInterval: settings.get('Email_Check_Interval') || 30000,
           maxContentLength: settings.get('Email_Max_Content_Length') || 10000,
           enableAttachments: settings.get('Email_Enable_Attachments') || true
       }
   };
   ```

### **Email Best Practices**
- **Security**: Validate all incoming emails
- **Performance**: Process emails efficiently
- **Error Handling**: Handle email processing errors gracefully
- **Spam Protection**: Implement spam detection
- **Monitoring**: Monitor email processing performance

## 📊 Email Performance & Monitoring

### **Email Performance Tracking**
```typescript
// Email performance monitoring
const emailMetrics = {
    processedEmails: processedCount,
    failedEmails: failedCount,
    averageProcessingTime: averageProcessingTime,
    attachmentCount: attachmentCount,
    spamDetected: spamCount
};

// Log email metrics
Logger.info('Email processing metrics', {
    metrics: emailMetrics
});
```

### **Email Health Monitoring**
```typescript
// Email health monitoring
const emailHealth = {
    imapConnection: imapConnectionStatus,
    lastEmailProcessed: lastEmailTime,
    processingQueue: queueLength,
    errorRate: errorRate
};
```

## 🔍 Debugging & Troubleshooting

### **Email Debugging**
```typescript
// Enable email debugging
Logger.debug('Email processing', {
    emailId,
    from,
    to,
    subject,
    processingStep
});
```

### **Common Email Issues**
1. **IMAP Connection Issues**: Check IMAP server connectivity and credentials
2. **Email Parsing Errors**: Verify email format and content
3. **Room Routing Issues**: Check email-to-room mapping
4. **Attachment Issues**: Verify attachment processing and storage
5. **Performance Issues**: Monitor email processing time and optimize

## 🎯 Key Takeaways

1. **Email Integration**: Seamless email-to-message conversion
2. **IMAP Monitoring**: Real-time email monitoring and processing
3. **Content Processing**: Intelligent email content processing
4. **Room Routing**: Smart email-to-room routing
5. **Attachment Handling**: Complete attachment processing and storage

The email system provides **integrated**, **intelligent**, and **reliable** email processing for Rocket.Chat. 