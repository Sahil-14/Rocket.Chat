# @rocket.chat/ddp-client

## Overview

The `ddp-client` package is the **real-time communication foundation** for Rocket.Chat, providing a comprehensive client-side implementation of the DDP (Distributed Data Protocol) that enables seamless real-time communication between clients and the Rocket.Chat server. This package implements a robust WebSocket-based client with automatic reconnection, subscription management, and type-safe method calls while maintaining high performance and reliability.

## 🎯 **Purpose & Role**

### **1. Real-time Communication Client**
- Implements DDP protocol for real-time data synchronization
- Provides WebSocket-based communication with automatic reconnection
- Handles subscription management and data streaming
- Enables real-time updates across all client platforms

### **2. Type-Safe API Client**
- Offers full TypeScript support for all DDP operations
- Provides type-safe method calls and subscription handling
- Implements comprehensive error handling and validation
- Maintains API consistency across different client implementations

### **3. Cross-Platform Compatibility**
- Works seamlessly across web, mobile, and desktop platforms
- Provides platform-specific optimizations and implementations
- Supports different WebSocket implementations and polyfills
- Maintains consistent behavior regardless of platform

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client App    │◄──►│   DDP Client     │◄──►│   Rocket.Chat   │
│   (Web/Mobile)  │    │   (WebSocket)    │    │   Server        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Connection Manager  │
                    │   • Auto-reconnect    │
                    │   • Heartbeat         │
                    │   • Error Recovery    │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **WebSocket-based** real-time communication
- **Automatic reconnection** with exponential backoff
- **Type-safe APIs** with full TypeScript support
- **Cross-platform compatible** across all client platforms
- **High-performance** with minimal overhead

## 🔧 **Core Components**

### **1. Connection Manager (`src/Connection.ts`)**
Handles WebSocket connection and lifecycle:

```typescript
export class Connection {
  private ws: WebSocket;
  private status: ConnectionStatus = 'disconnected';
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 10;
  
  // Connection management
  async connect(url: string): Promise<void>;
  disconnect(): void;
  getStatus(): ConnectionStatus;
  
  // Message handling
  send(message: DDPMessage): void;
  onMessage(handler: (message: DDPMessage) => void): void;
  
  // Reconnection logic
  private handleDisconnect(): void;
  private attemptReconnect(): Promise<void>;
}
```

### **2. Client Stream (`src/ClientStream.ts`)**
Manages DDP subscriptions and data streaming:

```typescript
export class ClientStream {
  private subscriptions = new Map<string, Subscription>();
  private callbacks = new Map<string, (data: any) => void>();
  
  // Subscription management
  subscribe(publication: string, params: any[]): Promise<string>;
  unsubscribe(subscriptionId: string): Promise<void>;
  
  // Data streaming
  onData(handler: (data: StreamData) => void): void;
  onError(handler: (error: DDPError) => void): void;
  
  // Method calls
  call(method: string, params: any[]): Promise<any>;
  callWithId(method: string, params: any[], id: string): Promise<any>;
}
```

### **3. Account Manager (`src/Account.ts`)**
Handles user authentication and account management:

```typescript
export class Account {
  private user: IUser | null = null;
  private token: string | null = null;
  
  // Authentication
  loginWithPassword(username: string, password: string): Promise<IUser>;
  loginWithToken(token: string): Promise<IUser>;
  logout(): Promise<void>;
  
  // User management
  getUser(): IUser | null;
  getToken(): string | null;
  
  // Session management
  refreshToken(): Promise<string>;
  validateSession(): Promise<boolean>;
}
```

### **4. REST Client (`src/RestClient.ts`)**
Provides HTTP API access alongside DDP:

```typescript
export class RestClient {
  private baseUrl: string;
  private headers: Record<string, string> = {};
  
  // HTTP methods
  get(endpoint: string, params?: Record<string, any>): Promise<any>;
  post(endpoint: string, data?: any): Promise<any>;
  put(endpoint: string, data?: any): Promise<any>;
  delete(endpoint: string): Promise<any>;
  
  // Authentication
  setAuthToken(token: string): void;
  clearAuthToken(): void;
  
  // Error handling
  handleError(response: Response): Promise<never>;
}
```

## 📁 **DDP Message Types**

### **🔗 Connection Messages**
- **Connect**: Initial connection request
- **Connected**: Successful connection response
- **Failed**: Connection failure response
- **Close**: Connection closure notification

### **📊 Data Messages**
- **Sub**: Subscription request
- **Unsub**: Unsubscription request
- **Added**: Document added to collection
- **Changed**: Document modified in collection
- **Removed**: Document removed from collection
- **Ready**: Subscription ready notification
- **Nosub**: Subscription error response

### **⚡ Method Messages**
- **Method**: Remote method call
- **Result**: Method call result
- **Updated**: Method call updated documents

### **💬 Ping/Pong Messages**
- **Ping**: Heartbeat ping
- **Pong**: Heartbeat pong response

## 🚀 **Usage Examples**

### **Basic Connection Setup**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

// Create and connect to Rocket.Chat server
const sdk = DDPSDK.create('https://your-rocketchat-server.com');

// Connect to the server
await sdk.connection.connect();

// Check connection status
if (sdk.connection.status === 'connected') {
  console.log('Successfully connected to Rocket.Chat!');
}
```

### **User Authentication**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

const sdk = DDPSDK.create('https://your-rocketchat-server.com');
await sdk.connection.connect();

// Login with username and password
const user = await sdk.account.loginWithPassword('username', 'password');
console.log('Logged in as:', user.username);

// Or login with token
const user = await sdk.account.loginWithToken('your-auth-token');
console.log('Logged in as:', user.username);

// Get current user
const currentUser = sdk.account.user;
console.log('Current user:', currentUser);

// Logout
await sdk.account.logout();
```

### **Real-time Data Subscriptions**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

const sdk = DDPSDK.create('https://your-rocketchat-server.com');
await sdk.connection.connect();
await sdk.account.loginWithPassword('username', 'password');

// Subscribe to room messages
const messages = new Map();
const stream = sdk.stream('room-messages', 'room-id', (message) => {
  messages.set(message._id, message);
  console.log('New message:', message.msg);
});

// Subscribe to user presence
const presenceStream = sdk.stream('user-status', (user) => {
  console.log('User status changed:', user.username, user.status);
});

// Subscribe to room updates
const roomStream = sdk.stream('room-changed', 'room-id', (room) => {
  console.log('Room updated:', room.name);
});

// Unsubscribe when done
stream.stop();
presenceStream.stop();
roomStream.stop();
```

### **Method Calls**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

const sdk = DDPSDK.create('https://your-rocketchat-server.com');
await sdk.connection.connect();
await sdk.account.loginWithPassword('username', 'password');

// Call server methods
const result = await sdk.call('sendMessage', {
  rid: 'room-id',
  msg: 'Hello from DDP client!'
});

// Get room information
const room = await sdk.call('getRoomById', 'room-id');

// Update user status
await sdk.call('setUserStatus', {
  status: 'online',
  statusText: 'Available'
});

// Get user list
const users = await sdk.call('getUsersOfRoom', {
  rid: 'room-id',
  type: 'all'
});
```

### **REST API Integration**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

const sdk = DDPSDK.create('https://your-rocketchat-server.com');
await sdk.connection.connect();
await sdk.account.loginWithPassword('username', 'password');

// Use REST API alongside DDP
const channels = await sdk.rest.get('/v1/channels.list');

// Send message via REST
await sdk.rest.post('/v1/chat.sendMessage', {
  message: {
    rid: 'room-id',
    msg: 'Hello via REST API!'
  }
});

// Upload file
const formData = new FormData();
formData.append('file', file);
formData.append('description', 'Uploaded via DDP client');

const upload = await sdk.rest.post('/v1/rooms.upload', formData);
```

### **Error Handling and Reconnection**
```typescript
import { DDPSDK } from '@rocket.chat/ddp-client';

const sdk = DDPSDK.create('https://your-rocketchat-server.com');

// Handle connection events
sdk.connection.on('connected', () => {
  console.log('Connected to server');
});

sdk.connection.on('disconnected', () => {
  console.log('Disconnected from server');
});

sdk.connection.on('reconnecting', (attempt) => {
  console.log(`Reconnecting... Attempt ${attempt}`);
});

sdk.connection.on('reconnected', () => {
  console.log('Reconnected to server');
});

// Handle errors
sdk.connection.on('error', (error) => {
  console.error('Connection error:', error);
});

// Connect with error handling
try {
  await sdk.connection.connect();
  await sdk.account.loginWithPassword('username', 'password');
} catch (error) {
  console.error('Failed to connect or login:', error);
}
```

## 🔗 **Client Communication Patterns**

### **1. Real-time Data Synchronization**
```typescript
// Real-time data synchronization pattern
class RealTimeDataManager {
  private sdk: DDPSDK;
  private subscriptions = new Map();
  
  constructor(sdk: DDPSDK) {
    this.sdk = sdk;
  }
  
  // Subscribe to room messages with caching
  async subscribeToRoomMessages(roomId: string) {
    const cache = new Map();
    
    const stream = this.sdk.stream('room-messages', roomId, (message) => {
      cache.set(message._id, message);
      this.notifyMessageUpdate(message);
    });
    
    this.subscriptions.set(`messages-${roomId}`, stream);
    return cache;
  }
  
  // Subscribe to user presence
  async subscribeToUserPresence() {
    const presenceMap = new Map();
    
    const stream = this.sdk.stream('user-status', (user) => {
      presenceMap.set(user._id, user);
      this.notifyPresenceUpdate(user);
    });
    
    this.subscriptions.set('presence', stream);
    return presenceMap;
  }
  
  // Cleanup subscriptions
  cleanup() {
    this.subscriptions.forEach(stream => stream.stop());
    this.subscriptions.clear();
  }
}
```

### **2. Method Call Patterns**
```typescript
// Method call patterns with error handling
class MethodCallManager {
  private sdk: DDPSDK;
  
  constructor(sdk: DDPSDK) {
    this.sdk = sdk;
  }
  
  // Send message with retry logic
  async sendMessage(roomId: string, message: string, retries = 3): Promise<any> {
    try {
      return await this.sdk.call('sendMessage', {
        rid: roomId,
        msg: message
      });
    } catch (error) {
      if (retries > 0) {
        console.log(`Retrying sendMessage... ${retries} attempts left`);
        await this.delay(1000);
        return this.sendMessage(roomId, message, retries - 1);
      }
      throw error;
    }
  }
  
  // Batch method calls
  async batchCall(methods: Array<{ method: string; params: any[] }>): Promise<any[]> {
    const promises = methods.map(({ method, params }) => 
      this.sdk.call(method, params)
    );
    
    return Promise.all(promises);
  }
  
  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

### **3. Connection Management**
```typescript
// Advanced connection management
class ConnectionManager {
  private sdk: DDPSDK;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 10;
  private reconnectDelay = 1000;
  
  constructor(sdk: DDPSDK) {
    this.sdk = sdk;
    this.setupEventHandlers();
  }
  
  private setupEventHandlers() {
    this.sdk.connection.on('disconnected', () => {
      this.handleDisconnect();
    });
    
    this.sdk.connection.on('reconnected', () => {
      this.handleReconnect();
    });
  }
  
  private async handleDisconnect() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      const delay = this.reconnectDelay * Math.pow(2, this.reconnectAttempts - 1);
      
      console.log(`Attempting to reconnect in ${delay}ms...`);
      
      setTimeout(async () => {
        try {
          await this.sdk.connection.connect();
        } catch (error) {
          console.error('Reconnection failed:', error);
        }
      }, delay);
    } else {
      console.error('Max reconnection attempts reached');
    }
  }
  
  private handleReconnect() {
    this.reconnectAttempts = 0;
    console.log('Successfully reconnected');
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports
├── DDPSDK.ts                   # Main SDK class
├── Connection.ts               # Connection management
├── ClientStream.ts             # DDP client stream
├── Account.ts                  # Account management
├── RestClient.ts               # REST API client
├── TimeoutControl.ts           # Timeout management
│
├── types/                      # TypeScript definitions
│   ├── DDPTypes.ts            # DDP message types
│   ├── ConnectionTypes.ts     # Connection types
│   ├── StreamTypes.ts         # Stream types
│   ├── MethodTypes.ts         # Method call types
│   └── RestTypes.ts           # REST API types
│
├── utils/                      # Utility functions
│   ├── messageParser.ts        # DDP message parsing
│   ├── messageBuilder.ts       # DDP message building
│   ├── errorHandler.ts         # Error handling utilities
│   └── validation.ts          # Input validation
│
├── handlers/                   # Event handlers
│   ├── connectionHandler.ts    # Connection event handling
│   ├── streamHandler.ts        # Stream event handling
│   ├── methodHandler.ts        # Method call handling
│   └── errorHandler.ts         # Error event handling
│
├── polyfills/                  # Platform polyfills
│   ├── websocket.ts            # WebSocket polyfill
│   ├── fetch.ts                # Fetch polyfill
│   └── crypto.ts               # Crypto polyfill
│
└── tests/                      # Test files
    ├── connection.test.ts       # Connection tests
    ├── stream.test.ts          # Stream tests
    ├── method.test.ts          # Method call tests
    └── integration.test.ts     # Integration tests
```

## 🔄 **Client Lifecycle**

### **1. SDK Initialization**
```typescript
// Create SDK instance
const sdk = DDPSDK.create('https://server.com');
```

### **2. Connection Establishment**
```typescript
// Connect to server
await sdk.connection.connect();
```

### **3. Authentication**
```typescript
// Authenticate user
await sdk.account.loginWithPassword('username', 'password');
```

### **4. Subscription Management**
```typescript
// Subscribe to data streams
const stream = sdk.stream('publication', params, callback);
```

### **5. Method Calls**
```typescript
// Call server methods
const result = await sdk.call('methodName', params);
```

### **6. Cleanup**
```typescript
// Stop streams and disconnect
stream.stop();
await sdk.connection.disconnect();
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Real-time Communication**
- **Instant Updates**: Real-time data synchronization across all clients
- **Efficient Protocols**: DDP protocol optimized for real-time communication
- **Automatic Reconnection**: Robust connection management with automatic recovery
- **Low Latency**: WebSocket-based communication for minimal latency

### **2. Developer Experience**
- **Type Safety**: Full TypeScript support with comprehensive type definitions
- **Simple API**: Easy-to-use API for common operations
- **Error Handling**: Comprehensive error handling and recovery
- **Documentation**: Clear documentation and examples

### **3. Performance**
- **Efficient Protocols**: Optimized DDP protocol for minimal overhead
- **Connection Pooling**: Efficient connection management
- **Message Batching**: Automatic message batching for improved performance
- **Memory Management**: Proper cleanup and memory management

### **4. Reliability**
- **Automatic Reconnection**: Handles network interruptions gracefully
- **Error Recovery**: Comprehensive error handling and recovery mechanisms
- **Heartbeat Monitoring**: Connection health monitoring
- **Fallback Mechanisms**: Multiple fallback options for different scenarios

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Web Client**: Real-time communication in the browser
- **Mobile Apps**: Real-time updates on mobile devices
- **Desktop App**: Real-time communication in Electron
- **Third-party Apps**: Integration with external applications
- **API Clients**: Real-time data access for API consumers

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@rocket.chat/api-client": "workspace:^",    // API client integration
    "@rocket.chat/core-typings": "workspace:~",  // Type definitions
    "@rocket.chat/rest-typings": "workspace:^"   // REST API types
  },
  "peerDependencies": {
    "@rocket.chat/emitter": "*"                   // Event emitter
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Real-time First**: Optimized for real-time communication
- **Type Safety**: Full TypeScript support throughout
- **Cross-Platform**: Works seamlessly across all platforms
- **Performance**: Efficient protocols and minimal overhead
- **Reliability**: Robust error handling and recovery mechanisms

The `ddp-client` package is the **foundation that enables real-time communication** throughout the Rocket.Chat ecosystem, providing clients with instant access to live data while maintaining performance, reliability, and developer experience excellence. 