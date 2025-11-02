# @rocket.chat/apps-engine

## Overview

The `apps-engine` package is the **plugin framework foundation** for Rocket.Chat, providing a comprehensive runtime environment for third-party applications to extend and enhance the platform's functionality. This package implements a sophisticated event-driven architecture that allows apps to hook into every aspect of Rocket.Chat's operation, from message processing to user management, while maintaining security, performance, and type safety.

## 🎯 **Purpose & Role**

### **1. Plugin Framework Foundation**
- Provides a complete runtime environment for Rocket.Chat Apps
- Implements event-driven architecture for seamless integration
- Offers secure sandboxing and permission management
- Enables third-party developers to extend platform functionality

### **2. Multi-Runtime Support**
- Supports both Node.js and Deno runtime environments
- Provides unified API across different execution contexts
- Enables cross-platform app development and deployment
- Maintains consistent behavior regardless of runtime

### **3. Event System Architecture**
- Implements comprehensive event handling for all platform operations
- Provides pre/post event hooks for data modification and validation
- Enables real-time event processing and broadcasting
- Supports custom event creation and handling

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Apps Engine    │◄──►│   Third-Party   │
│   Core System   │    │   (Runtime)      │    │   Applications  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Event System        │
                    │   • Pre/Post Hooks    │
                    │   • Data Validation   │
                    │   • Security Checks   │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **Dual Runtime Support**: Node.js and Deno environments
- **100+ Event Types** covering all platform operations
- **Type-safe APIs** with full TypeScript support
- **Security-first design** with sandboxing and permissions
- **Performance optimized** with efficient event processing

## 🔧 **Core Components**

### **1. App Runtime (`src/server/`)**
The core runtime environment that manages app execution:

```typescript
export class AppManager {
  // App lifecycle management
  loadApp(app: IApp): Promise<void>;
  enableApp(appId: string): Promise<void>;
  disableApp(appId: string): Promise<void>;
  unloadApp(appId: string): Promise<void>;
  
  // Event system management
  registerEvent(event: AppEvent): void;
  triggerEvent(event: AppEvent): Promise<void>;
  
  // Security and permissions
  validatePermission(appId: string, permission: string): boolean;
  checkAppStatus(appId: string): AppStatus;
}
```

### **2. Event System (`src/server/events/`)**
Comprehensive event handling for all platform operations:

```typescript
// Message events
IPreMessageSentPrevent    // Prevent message from being sent
IPreMessageSentExtend     // Add data to message before sending
IPreMessageSentModify     // Modify message content before sending
IPostMessageSent          // Handle message after it's sent

// Room events
IPreRoomCreatePrevent     // Prevent room creation
IPreRoomCreateExtend      // Add data to room before creation
IPreRoomCreateModify      // Modify room data before creation
IPostRoomCreated          // Handle room after creation

// User events
IPreUserCreatePrevent     // Prevent user creation
IPreUserCreateExtend      // Add data to user before creation
IPreUserCreateModify      // Modify user data before creation
IPostUserCreated          // Handle user after creation
```

### **3. Bridge System (`src/server/bridges/`)**
Bridges that connect apps to Rocket.Chat's core systems:

```typescript
// Communication bridges
IMessageBridge            // Message creation and management
IRoomBridge              // Room operations and management
IUserBridge              // User operations and management
ILivechatBridge          // Livechat operations
IUploadBridge            // File upload management
IHttpBridge              // HTTP request handling
IPersistenceBridge       // Data persistence
IAppSettingsBridge       // App configuration management
```

### **4. Storage System (`src/server/storage/`)**
Data persistence and management for apps:

```typescript
export interface IAppStorage {
  // Key-value storage
  get(key: string): Promise<any>;
  set(key: string, value: any): Promise<void>;
  remove(key: string): Promise<void>;
  
  // Bulk operations
  getByKeys(keys: string[]): Promise<{ [key: string]: any }>;
  setByKeys(keyValuePairs: { [key: string]: any }): Promise<void>;
  
  // Data querying
  find(query: object): Promise<{ [key: string]: any }[]>;
  removeByKeys(keys: string[]): Promise<void>;
}
```

## 📁 **Event Categories**

### **💬 Message Events**
- **Message Sent**: Before/after messages are sent
- **Message Updated**: Before/after messages are edited
- **Message Deleted**: Before/after messages are deleted
- **Message Reactions**: Before/after reactions are added/removed
- **Message Threading**: Before/after threads are created

### **🏠 Room Events**
- **Room Created**: Before/after rooms are created
- **Room Deleted**: Before/after rooms are deleted
- **Room Updated**: Before/after room settings are changed
- **Room Member Added**: Before/after users join rooms
- **Room Member Removed**: Before/after users leave rooms

### **👤 User Events**
- **User Created**: Before/after users are created
- **User Updated**: Before/after user profiles are updated
- **User Deleted**: Before/after users are deleted
- **User Status Changed**: Before/after user status changes
- **User Login/Logout**: Before/after user authentication

### **🎧 Livechat Events**
- **Visitor Created**: Before/after visitors are created
- **Agent Assigned**: Before/after agents are assigned
- **Inquiry Created**: Before/after inquiries are created
- **Chat Transferred**: Before/after chats are transferred
- **Chat Closed**: Before/after chats are closed

### **⚙️ System Events**
- **Setting Changed**: Before/after settings are modified
- **License Updated**: Before/after license changes
- **Server Started**: When server starts up
- **Server Shutdown**: When server shuts down

## 🚀 **Usage Examples**

### **Creating a Simple App**
```typescript
import { App } from '@rocket.chat/apps-engine/definition/App';
import { IPostMessageSent } from '@rocket.chat/apps-engine/definition/events';

export class MyApp extends App implements IPostMessageSent {
  constructor() {
    super({
      id: 'my-app-id',
      name: 'My Custom App',
      version: '1.0.0',
      description: 'A simple app that responds to messages'
    });
  }
  
  async executePostMessageSent(message: IMessage, read: IRead, http: IHttp): Promise<void> {
    // Respond to every message
    if (message.text && message.text.includes('hello')) {
      await this.getAccessors().messageCreator.create({
        text: 'Hello back!',
        room: message.room,
        sender: message.sender
      });
    }
  }
}
```

### **Advanced Event Handling**
```typescript
import { App } from '@rocket.chat/apps-engine/definition/App';
import { IPreMessageSentModify } from '@rocket.chat/apps-engine/definition/events';

export class MessageModifierApp extends App implements IPreMessageSentModify {
  async executePreMessageSentModify(message: IMessage, user: IUser, read: IRead, http: IHttp): Promise<IMessage> {
    // Auto-correct common typos
    const corrections = {
      'teh': 'the',
      'recieve': 'receive',
      'seperate': 'separate'
    };
    
    let modifiedText = message.text;
    for (const [wrong, correct] of Object.entries(corrections)) {
      modifiedText = modifiedText.replace(new RegExp(`\\b${wrong}\\b`, 'gi'), correct);
    }
    
    return {
      ...message,
      text: modifiedText
    };
  }
}
```

### **HTTP Endpoint Registration**
```typescript
import { App } from '@rocket.chat/apps-engine/definition/App';
import { IHttp, IRead } from '@rocket.chat/apps-engine/definition/accessors';

export class WebhookApp extends App {
  async onEnable(): Promise<boolean> {
    // Register HTTP endpoint
    await this.getAccessors().http.post('/webhook', async (request: IHttp, read: IRead) => {
      const { text, room } = request.content;
      
      // Send message to room
      await this.getAccessors().messageCreator.create({
        text: `Webhook received: ${text}`,
        room: { id: room }
      });
      
      return {
        status: 200,
        content: { success: true }
      };
    });
    
    return true;
  }
}
```

### **Slash Command Registration**
```typescript
import { App } from '@rocket.chat/apps-engine/definition/App';
import { ISlashCommand } from '@rocket.chat/apps-engine/definition/slashcommands';

export class WeatherApp extends App implements ISlashCommand {
  constructor() {
    super({
      id: 'weather-app',
      name: 'Weather App',
      version: '1.0.0'
    });
  }
  
  public command = 'weather';
  public i18nDescription = 'Get weather information';
  public i18nParamsExample = 'weather London';
  public providesPreview = false;
  
  async executor(context: SlashCommandContext, read: IRead, modify: IModify, http: IHttp): Promise<void> {
    const city = context.getArguments().join(' ');
    
    if (!city) {
      await modify.getNotifier().notifyUser(context.getSender(), {
        text: 'Please provide a city name'
      });
      return;
    }
    
    // Call weather API
    const response = await http.get(`https://api.weatherapi.com/v1/current.json?key=YOUR_API_KEY&q=${city}`);
    const weather = response.data;
    
    await modify.getNotifier().notifyUser(context.getSender(), {
      text: `Weather in ${city}: ${weather.current.temp_c}°C, ${weather.current.condition.text}`
    });
  }
}
```

## 🔗 **Bridge Communication Patterns**

### **1. Message Bridge**
```typescript
// Send messages through the bridge
const messageBridge = this.getAccessors().messageBridge;
await messageBridge.create({
  text: 'Hello from app!',
  room: { id: roomId },
  sender: { id: userId }
});

// Get message information
const message = await messageBridge.getById(messageId);
```

### **2. Room Bridge**
```typescript
// Create rooms through the bridge
const roomBridge = this.getAccessors().roomBridge;
const room = await roomBridge.create({
  type: RoomType.CHANNEL,
  creator: { id: userId },
  members: [userId1, userId2],
  name: 'my-channel'
});

// Get room information
const roomInfo = await roomBridge.getById(roomId);
```

### **3. User Bridge**
```typescript
// Get user information through the bridge
const userBridge = this.getAccessors().userBridge;
const user = await userBridge.getById(userId);

// Update user status
await userBridge.update(userId, {
  status: UserStatus.ONLINE,
  statusText: 'Available'
});
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports
├── definition/                 # TypeScript definitions
│   ├── App.ts                 # Base app class
│   ├── events/                # Event interfaces
│   │   ├── IPreMessageSent.ts # Message events
│   │   ├── IRoomEvents.ts     # Room events
│   │   ├── IUserEvents.ts     # User events
│   │   └── [...many more event types]
│   ├── accessors/             # Access interfaces
│   │   ├── IRead.ts           # Read access
│   │   ├── IModify.ts         # Modify access
│   │   ├── IPersistence.ts    # Data persistence
│   │   └── IHttp.ts           # HTTP requests
│   ├── bridges/               # Bridge interfaces
│   │   ├── IMessageBridge.ts  # Message operations
│   │   ├── IRoomBridge.ts     # Room operations
│   │   ├── IUserBridge.ts     # User operations
│   │   └── [...many more bridges]
│   └── slashcommands/         # Slash command interfaces
│       └── ISlashCommand.ts   # Slash command interface
│
├── server/                    # Server-side implementation
│   ├── AppManager.ts          # App lifecycle management
│   ├── AppLogStorage.ts       # Log storage implementation
│   ├── AppStorage.ts          # Data storage implementation
│   ├── events/                # Event system implementation
│   │   ├── AppEvent.ts        # Event base class
│   │   ├── AppEventHandler.ts # Event handling
│   │   └── [...event implementations]
│   ├── bridges/               # Bridge implementations
│   │   ├── MessageBridge.ts   # Message bridge
│   │   ├── RoomBridge.ts      # Room bridge
│   │   ├── UserBridge.ts      # User bridge
│   │   └── [...bridge implementations]
│   ├── storage/               # Storage implementations
│   │   ├── AppStorage.ts      # App data storage
│   │   ├── AppLogStorage.ts   # Log storage
│   │   └── [...storage implementations]
│   └── managers/              # Manager classes
│       ├── AppManager.ts      # App management
│       ├── BridgeManager.ts   # Bridge management
│       └── [...manager implementations]
│
├── client/                    # Client-side implementation
│   ├── AppClient.ts           # Client app interface
│   ├── AppClientManager.ts    # Client app management
│   └── [...client implementations]
│
├── lib/                       # Utility libraries
│   ├── AppCompiler.ts         # App compilation
│   ├── AppSignatureManager.ts # App signature validation
│   ├── AppValidation.ts       # App validation
│   └── [...utility implementations]
│
├── deno-runtime/              # Deno runtime implementation
│   ├── mod.ts                 # Deno module entry
│   ├── runtime.ts             # Deno runtime
│   ├── sandbox.ts             # Sandbox implementation
│   └── [...deno implementations]
│
└── scripts/                   # Build and utility scripts
    ├── bundle.js              # App bundling
    ├── deno-cache.js          # Deno cache management
    └── [...build scripts]
```

## 🔄 **App Lifecycle**

### **1. App Loading**
```typescript
// App is discovered and loaded
const app = new MyApp();
await appManager.loadApp(app);
```

### **2. App Validation**
```typescript
// App is validated for security and compatibility
await appManager.validateApp(app);
```

### **3. App Installation**
```typescript
// App is installed and configured
await appManager.installApp(app);
```

### **4. App Activation**
```typescript
// App is activated and starts receiving events
await appManager.enableApp(appId);
```

### **5. App Operation**
```typescript
// App processes events and performs operations
await appManager.triggerEvent(event);
```

### **6. App Deactivation**
```typescript
// App is deactivated and stops receiving events
await appManager.disableApp(appId);
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Extensibility**
- **Plugin Ecosystem**: Rich ecosystem of third-party apps
- **Custom Functionality**: Apps can add any custom behavior
- **Integration Support**: Easy integration with external services
- **Workflow Automation**: Apps can automate complex workflows

### **2. Security**
- **Sandboxed Execution**: Apps run in isolated environments
- **Permission System**: Granular permission control
- **Input Validation**: All inputs are validated and sanitized
- **Resource Limits**: Apps have controlled access to resources

### **3. Performance**
- **Event-Driven**: Efficient event processing system
- **Async Operations**: Non-blocking event handling
- **Resource Management**: Controlled resource allocation
- **Caching**: Built-in caching for app data

### **4. Developer Experience**
- **Type Safety**: Full TypeScript support throughout
- **Rich APIs**: Comprehensive APIs for all platform features
- **Debugging Tools**: Built-in debugging and logging
- **Documentation**: Extensive documentation and examples

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Backend Services**: All services can be extended by apps
- **API Layer**: Apps can add custom REST endpoints
- **Real-time Communication**: Apps can handle WebSocket events
- **Mobile Apps**: Apps work across all client platforms
- **Desktop App**: Apps integrate with Electron app

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@msgpack/msgpack": "3.0.0-beta2",    // Message serialization
    "adm-zip": "^0.5.16",                 // ZIP file handling
    "debug": "^4.3.7",                    // Debug logging
    "esbuild": "^0.25.5",                 // Code bundling
    "jose": "^4.15.9",                    // JWT handling
    "jsonrpc-lite": "^2.2.0",             // RPC communication
    "lodash.clonedeep": "^4.5.0",         // Deep cloning
    "semver": "^7.6.3",                   // Version management
    "stack-trace": "0.0.10",              // Error tracking
    "uuid": "~11.0.5"                     // ID generation
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Extensibility First**: Platform designed for easy extension
- **Security by Design**: Sandboxed execution and permission control
- **Performance Optimization**: Efficient event processing and resource management
- **Developer Experience**: Rich APIs and comprehensive documentation
- **Cross-Platform Support**: Works across all Rocket.Chat platforms

The `apps-engine` package is the **foundation that enables Rocket.Chat's vibrant ecosystem of third-party applications**, providing the infrastructure needed to extend and enhance the platform's functionality while maintaining security, performance, and reliability. 