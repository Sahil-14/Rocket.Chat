# Livechat Module - Customer Support System

## Overview
The `livechat/` module provides a comprehensive customer support system for Rocket.Chat, enabling real-time chat between visitors and agents. This module includes visitor management, agent routing, business hours, analytics, and extensive customization options for enterprise customer support operations.

## 🏗️ Architecture

### Core Components

#### 1. **Main Entry Point** (`server/index.ts`)
The module entry point that initializes all livechat components:

```typescript
// Main livechat module initialization
import './livechat';                                           // Core livechat functionality
import './startup';                                            // Startup procedures
import '../lib/messageTypes';                                  // Custom message types
import './hooks/leadCapture';                                  // Lead capture hooks
import './hooks/markRoomResponded';                            // Response tracking hooks
import './hooks/offlineMessage';                               // Offline message handling
import './hooks/offlineMessageToChannel';                      // Offline message routing
import './hooks/saveAnalyticsData';                            // Analytics data collection
import './hooks/sendToCRM';                                    // CRM integration hooks
import './hooks/processRoomAbandonment';                       // Abandonment processing
import './hooks/saveLastVisitorMessageTs';                     // Last message timestamp
import './hooks/markRoomNotResponded';                         // Response status tracking
import './hooks/sendEmailTranscriptOnClose';                   // Email transcript sending
import './hooks/saveLastMessageToInquiry';                     // Inquiry message saving
import './hooks/afterUserActions';                             // User action hooks
import './hooks/afterAgentRemoved';                            // Agent removal hooks
import './hooks/afterSaveOmnichannelMessage';                  // Message saving hooks
```

#### 2. **Livechat Server** (`server/livechat.ts`)
Handles livechat widget delivery and domain validation:

```typescript
// Livechat widget delivery with domain validation
WebApp.connectHandlers.use('/livechat', (req, res, next) => {
    if (!req.url) {
        return next();                                          // Continue if no URL
    }
    
    const reqUrl = url.parse(req.url);
    if (reqUrl.pathname !== '/') {                             // Only handle root path
        return next();
    }
    
    res.setHeader('content-type', 'text/html; charset=utf-8'); // Set content type
    
    // Domain whitelist validation for security
    const domainWhiteListSetting = settings.get<string>('Livechat_AllowedDomainsList');
    let domainWhiteList = [];
    
    if (req.headers.referer && domainWhiteListSetting.trim()) {
        domainWhiteList = domainWhiteListSetting.split(',').map((domain) => domain.trim()); // Parse allowed domains
        
        const referer = url.parse(req.headers.referer);
        if (referer.host && !domainWhiteList.includes(referer.host)) {
            res.setHeader('Content-Security-Policy', "frame-ancestors 'none'"); // Block unauthorized domains
            return next();
        }
        
        res.setHeader('Content-Security-Policy', `frame-ancestors ${referer.protocol}//${referer.host}`); // Allow authorized domain
    } else {
        res.removeHeader('Content-Security-Policy');             // Remove CSP for development
    }
    
    // Deliver livechat widget with server URL injection
    res.write(memoizedParseExtraAttributes(addServerUrlToIndex(indexHtmlWithServerURL || '')));
    res.end();
});
```

#### 3. **Startup System** (`server/startup.ts`)
Initializes livechat services and sets up callbacks:

```typescript
// Livechat startup and initialization
Meteor.startup(async () => {
    // Set up room coordinator for livechat rooms
    roomCoordinator.setRoomFind('l', async (id) => 
        maybeMigrateLivechatRoom(await LivechatRooms.findOneById(id))); // Handle room migration
    
    // Prevent users from leaving livechat rooms
    beforeLeaveRoomCallback.add(
        (user, room) => {
            if (!isOmnichannelRoom(room)) {                     // Check if room is livechat
                return;
            }
            throw new Meteor.Error(                            // Prevent leaving livechat rooms
                i18n.t('You_cant_leave_a_livechat_room_Please_use_the_close_button', {
                    lng: user.language || settings.get('Language') || 'en',
                }),
            );
        },
        callbacks.priority.LOW,                                // Low priority callback
        'cant-leave-omnichannel-room',                         // Callback identifier
    );
    
    // Control access to livechat rooms
    callbacks.add(
        'beforeJoinRoom',
        async (user, room) => {
            if (isOmnichannelRoom(room) && !(await hasPermissionAsync(user._id, 'view-l-room'))) {
                throw new Meteor.Error('error-user-is-not-agent', 'User is not an Omnichannel Agent', {
                    method: 'beforeJoinRoom',                   // Method name for debugging
                });
            }
            return user;                                        // Allow access for agents
        },
        callbacks.priority.LOW,                                // Low priority callback
        'cant-join-omnichannel-room',                          // Callback identifier
    );
    
    // Initialize agent activity monitoring
    const monitor = new LivechatAgentActivityMonitor();         // Create activity monitor
    
    // Watch for troubleshooting settings
    settings.watch<boolean>('Troubleshoot_Disable_Livechat_Activity_Monitor', async (value) => {
        if (value) {
            return monitor.stop();                              // Stop monitoring if disabled
        }
        await monitor.start();                                  // Start monitoring if enabled
    });
    
    // Create default business hours if they don't exist
    await createDefaultBusinessHourIfNotExists();
    
    // Manage business hour manager based on settings
    settings.watch<boolean>('Livechat_enable_business_hours', async (value) => {
        logger.debug(`Starting business hour manager ${value}`); // Log business hour status
        
        if (value) {
            await businessHourManager.startManager();            // Start business hour manager
            return;
        }
        await businessHourManager.stopManager();                 // Stop business hour manager
    });
    
    // Handle agent logout
    Accounts.onLogout(({ user }: { user?: IUser }) => {
        if (!user?.roles?.includes('livechat-agent') || user?.roles?.includes('bot')) {
            return;                                             // Skip non-agents and bots
        }
        
        // Set agent status to not available on logout
        void setUserStatusLivechatIf(user._id, ILivechatAgentStatus.NOT_AVAILABLE, {}, { 
            livechatStatusSystemModified: true 
        }).catch();
        
        // Notify user change for status update
        void notifyOnUserChange({
            id: user._id,
            clientAction: 'updated',
            diff: {
                statusLivechat: ILivechatAgentStatus.NOT_AVAILABLE,
                livechatStatusSystemModified: true,
            },
        });
    });
});
```

## 🔧 Core Functionality

### **Message Types** (`lib/messageTypes.ts`)
Custom message types for livechat operations:

```typescript
// Livechat navigation history message type
MessageTypes.registerType({
    id: 'livechat_navigation_history',                         // Unique message type identifier
    system: true,                                              // Mark as system message
    message: 'New_visitor_navigation',                         // Message key for internationalization
    data(message: IOmnichannelSystemMessage) {                 // Data processing function
        return {
            history: message.navigation
                ? `${(message.navigation.page.title ? `${message.navigation.page.title} - ` : '') + message.navigation.page.location.href}` // Format navigation history
                : '',
        };
    },
});

// Livechat transfer history message type
MessageTypes.registerType({
    id: 'livechat_transfer_history',                           // Transfer message identifier
    system: true,                                              // System message flag
    message: 'New_chat_transfer',                              // Transfer message key
    data(message: IOmnichannelSystemMessage) {                 // Transfer data processing
        if (!message.transferData) {                           // Check if transfer data exists
            return { transfer: '' };                            // Return empty if no data
        }
        
        const { comment } = message.transferData;               // Extract transfer comment
        const commentLabel = comment && comment !== '' ? '_with_a_comment' : ''; // Comment label
        
        const from = message.transferData.transferredBy && 
            (message.transferData.transferredBy.name || message.transferData.transferredBy.username); // Transfer initiator
        
        // Transfer type handlers
        const transferTypes = {
            agent: (): string =>                                // Agent transfer
                t(`Livechat_transfer_to_agent${commentLabel}`, {
                    from,
                    to: message?.transferData?.transferredTo?.name || message?.transferData?.transferredTo?.username || '',
                    ...(comment && { comment }),                 // Include comment if present
                }),
            department: (): string =>                           // Department transfer
                t(`Livechat_transfer_to_department${commentLabel}`, {
                    from,
                    to: message?.transferData?.nextDepartment?.name || '',
                    ...(comment && { comment }),                 // Include comment if present
                }),
            queue: (): string =>                                // Queue return
                t(`Livechat_transfer_return_to_the_queue${commentLabel}`, {
                    from,
                    ...(comment && { comment }),                 // Include comment if present
                }),
        };
        
        return {
            transfer: transferTypes[message.transferData.scope](), // Return formatted transfer message
        };
    },
});
```

### **Widget Customization**
Dynamic widget customization with additional scripts and styles:

```typescript
// Parse extra attributes for widget customization
function parseExtraAttributes(widgetData: string): string {
    const liveChatAdditionalScripts = settings.get<string>('Livechat_AdditionalWidgetScripts'); // Get additional scripts
    const additionalClass = settings.get<string>('Livechat_WidgetLayoutClasses');               // Get additional CSS classes
    
    if (liveChatAdditionalScripts == null || additionalClass == null) {
        return widgetData;                                      // Return original if no customization
    }
    
    const domParser = new jsdom.JSDOM(widgetData);             // Parse HTML with JSDOM
    const doc = domParser.window.document;                      // Get document object
    const head = doc.querySelector('head');                      // Get head element
    const body = doc.querySelector('body');                      // Get body element
    
    // Add additional scripts
    liveChatAdditionalScripts.split(',').forEach((script) => {
        const scriptElement = doc.createElement('script');       // Create script element
        scriptElement.src = script;                             // Set script source
        body?.appendChild(scriptElement);                        // Append to body
    });
    
    // Add additional CSS
    additionalClass.split(',').forEach((css) => {
        const linkElement = doc.createElement('link');            // Create link element
        linkElement.rel = 'stylesheet';                         // Set as stylesheet
        linkElement.href = css;                                 // Set CSS source
        head?.appendChild(linkElement);                          // Append to head
    });
    
    return doc.documentElement.innerHTML;                        // Return modified HTML
}

// Memoized parsing for performance optimization
const memoizedParseExtraAttributes = mem(parseExtraAttributes, { 
    maxAge: process.env.TEST_MODE === 'true' ? 1 : 60000       // 1 minute cache, 1 second in test mode
});
```

## 🔄 Livechat Workflow

### **Visitor Journey**
1. **Widget Loading**: Domain-validated widget delivery
2. **Connection Setup**: Visitor establishes chat connection
3. **Agent Routing**: Automatic or manual agent assignment
4. **Chat Session**: Real-time messaging between visitor and agent
5. **Session End**: Chat closure with transcript options

### **Agent Operations**
1. **Status Management**: Available, busy, away status
2. **Inquiry Handling**: Accept and manage incoming chats
3. **Chat Transfer**: Move chats between agents/departments
4. **Response Tracking**: Monitor response times and quality
5. **Analytics**: Performance metrics and reporting

## ⚙️ Configuration & Settings

### **Core Settings**
```typescript
// Key livechat configuration settings
const livechatSettings = {
    'Livechat_AllowedDomainsList': 'example.com,app.example.com', // Domain whitelist
    'Livechat_AdditionalWidgetScripts': 'https://cdn.example.com/script.js', // Additional scripts
    'Livechat_WidgetLayoutClasses': 'https://cdn.example.com/style.css',     // Additional CSS
    'Livechat_enable_business_hours': true,                     // Business hours enablement
    'Troubleshoot_Disable_Livechat_Activity_Monitor': false,    // Activity monitoring
};
```

### **Business Hours**
```typescript
// Business hour management
settings.watch<boolean>('Livechat_enable_business_hours', async (value) => {
    if (value) {
        await businessHourManager.startManager();                // Start business hour manager
        return;
    }
    await businessHourManager.stopManager();                     // Stop business hour manager
});
```

## 🚀 Usage Examples

### **Basic Livechat Setup**
```typescript
// Enable livechat functionality
import './livechat';

// This automatically:
// - Sets up livechat routes
// - Initializes agent monitoring
// - Configures business hours
// - Sets up room access control
```

### **Custom Widget Customization**
```typescript
// Configure additional widget features
settings.set('Livechat_AdditionalWidgetScripts', 'https://cdn.example.com/custom.js');
settings.set('Livechat_WidgetLayoutClasses', 'https://cdn.example.com/custom.css');

// This adds:
// - Custom JavaScript functionality
// - Additional styling options
// - Enhanced widget features
// - Brand customization
```

## 🔐 Security Features

### **Domain Validation**
```typescript
// Domain whitelist validation
if (req.headers.referer && domainWhiteListSetting.trim()) {
    domainWhiteList = domainWhiteListSetting.split(',').map((domain) => domain.trim()); // Parse allowed domains
    
    const referer = url.parse(req.headers.referer);
    if (referer.host && !domainWhiteList.includes(referer.host)) {
        res.setHeader('Content-Security-Policy', "frame-ancestors 'none'"); // Block unauthorized domains
        return next();
    }
    
    res.setHeader('Content-Security-Policy', `frame-ancestors ${referer.protocol}//${referer.host}`); // Allow authorized domain
}
```

### **Room Access Control**
```typescript
// Prevent unauthorized room access
callbacks.add('beforeJoinRoom', async (user, room) => {
    if (isOmnichannelRoom(room) && !(await hasPermissionAsync(user._id, 'view-l-room'))) {
        throw new Meteor.Error('error-user-is-not-agent', 'User is not an Omnichannel Agent');
    }
    return user;
});
```

## 📚 Related Modules

### **Dependencies**
- **`authorization/`**: Permission checking
- **`lib/`**: Core library functions
- **`models/`**: Livechat data access
- **`callbacks/`**: Event hook system

### **Integration Points**
- **`business-hour/`**: Business hours management
- **`statistics/`**: Analytics and reporting
- **`routing/`**: Agent routing algorithms
- **`api/`**: REST API endpoints

## 🎯 Use Cases

### **Customer Support**
- **Real-time chat**: Instant customer assistance
- **Agent routing**: Efficient agent assignment
- **Business hours**: Scheduled availability
- **Analytics**: Performance monitoring

### **Enterprise Features**
- **Department management**: Organized support structure
- **Custom fields**: Flexible data collection
- **Transcripts**: Chat history preservation
- **CRM integration**: External system connectivity

---

*The Livechat module provides a comprehensive customer support solution for Rocket.Chat, enabling real-time communication between visitors and agents with advanced routing, analytics, and customization capabilities.* 