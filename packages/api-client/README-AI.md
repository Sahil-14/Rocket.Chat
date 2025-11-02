# @rocket.chat/api-client

## Overview

The `api-client` package is the **type-safe HTTP client foundation** for Rocket.Chat, providing a comprehensive REST API client with full TypeScript support, automatic request/response validation, and seamless integration with Rocket.Chat's API endpoints. This package implements a modern HTTP client with middleware support, file upload capabilities, and robust error handling while maintaining type safety throughout all API interactions.

## 🎯 **Purpose & Role**

### **1. Type-Safe API Client**
- Provides fully typed HTTP client for Rocket.Chat REST APIs
- Ensures compile-time validation of request/response structures
- Maintains API contract consistency with rest-typings package
- Enables automatic IntelliSense and error detection

### **2. HTTP Client Foundation**
- Implements modern HTTP client with fetch API support
- Provides middleware system for request/response processing
- Supports file uploads and multipart form data
- Handles authentication and credential management

### **3. Error Handling & Recovery**
- Comprehensive error handling for API failures
- Two-factor authentication support with challenge handling
- Automatic retry mechanisms and timeout management
- Detailed error information and debugging support

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client Apps   │◄──►│   API Client     │◄──►│   Rocket.Chat   │
│   (Type Safe)   │    │   (HTTP Client)  │    │   REST APIs     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Middleware System   │
                    │   • Authentication    │
                    │   • Request/Response  │
                    │   • Error Handling    │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **Full TypeScript Support** with comprehensive type definitions
- **Middleware System** for request/response processing
- **File Upload Support** with progress tracking
- **Two-Factor Authentication** with challenge handling
- **Automatic Retry** and timeout management

## 🔧 **Core Components**

### **1. RestClient Class (`src/index.ts`)**
Main HTTP client implementation:

```typescript
export class RestClient implements RestClientInterface {
  private baseUrl: string;
  private headers: Record<string, string> = {};
  private credentials: Credentials | undefined;
  private twoFactorHandler?: TwoFactorHandler;
  
  constructor({ 
    baseUrl, 
    credentials, 
    headers = {} 
  }: {
    baseUrl: string;
    credentials?: Credentials;
    headers?: Record<string, string>;
  }) {
    this.baseUrl = `${baseUrl}/api`;
    this.setCredentials(credentials);
    this.headers = headers;
  }
  
  // Type-safe HTTP methods
  async get<TPath extends PathFor<'GET'>>(
    endpoint: TPath,
    params?: ParamsFor<'GET', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'GET', TPath>>>;
  
  async post<TPath extends PathFor<'POST'>>(
    endpoint: TPath,
    params?: ParamsFor<'POST', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'POST', TPath>>>;
  
  async put<TPath extends PathFor<'PUT'>>(
    endpoint: TPath,
    params?: ParamsFor<'PUT', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'PUT', TPath>>>;
  
  async delete<TPath extends PathFor<'DELETE'>>(
    endpoint: TPath,
    params?: ParamsFor<'DELETE', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'DELETE', TPath>>>;
  
  // File upload support
  upload(
    endpoint: string,
    params: Record<string, any>,
    events?: UploadEvents,
    options?: RequestInit
  ): Promise<Response>;
  
  // Middleware support
  use(middleware: Middleware<RestClientInterface['send']>): void;
  
  // Two-factor authentication
  handleTwoFactorChallenge(callback: TwoFactorHandler): void;
}
```

### **2. RestClientInterface (`src/RestClientInterface.ts`)**
Interface definition for HTTP client:

```typescript
export interface RestClientInterface {
  // Core HTTP methods
  get<TPath extends PathFor<'GET'>>(
    endpoint: TPath,
    params?: ParamsFor<'GET', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'GET', TPath>>>;
  
  post<TPath extends PathFor<'POST'>>(
    endpoint: TPath,
    params?: ParamsFor<'POST', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'POST', TPath>>>;
  
  put<TPath extends PathFor<'PUT'>>(
    endpoint: TPath,
    params?: ParamsFor<'PUT', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'PUT', TPath>>>;
  
  delete<TPath extends PathFor<'DELETE'>>(
    endpoint: TPath,
    params?: ParamsFor<'DELETE', TPath>,
    options?: Omit<RequestInit, 'method'>
  ): Promise<Serialized<OperationResult<'DELETE', TPath>>>;
  
  // File upload
  upload(
    endpoint: string,
    params: Record<string, any>,
    events?: UploadEvents,
    options?: RequestInit
  ): Promise<Response>;
  
  // Credential management
  getCredentials(): Credentials | undefined;
  setCredentials(credentials: Credentials | undefined): void;
  
  // Middleware
  use(middleware: Middleware<RestClientInterface['send']>): void;
  
  // Low-level send method
  send(endpoint: string, method: string, options?: Omit<RequestInit, 'method'>): Promise<Response>;
}
```

### **3. Error Handling (`src/errors.ts`)**
Comprehensive error handling utilities:

```typescript
// Error type definitions
export interface APIError {
  error: string;
  errorType: string;
  details?: any;
  statusCode: number;
}

// Two-factor authentication errors
export const isTotpRequiredError = (error: any): boolean => {
  return error?.error === 'totp-required';
};

export const isTotpInvalidError = (error: any): boolean => {
  return error?.error === 'totp-invalid';
};

export const hasRequiredTwoFactorMethod = (error: any): boolean => {
  return error?.error === '2fa-required';
};

// Error handling utilities
export class RestClientError extends Error {
  constructor(
    public statusCode: number,
    public error: APIError,
    public endpoint: string
  ) {
    super(`API Error ${statusCode}: ${error.error}`);
    this.name = 'RestClientError';
  }
}
```

### **4. Credentials Management (`src/Credentials.ts`)**
Authentication credential handling:

```typescript
export interface Credentials {
  'X-Auth-Token'?: string;
  'X-User-Id'?: string;
  'X-2FA-Code'?: string;
  'X-2FA-Method'?: 'totp' | 'email' | 'password';
}

export type TwoFactorHandler = (args: {
  method: 'totp' | 'email' | 'password';
  emailOrUsername?: string;
  invalidAttempt?: boolean;
}) => Promise<string>;
```

## 📁 **HTTP Method Support**

### **🔍 GET Requests**
- **User Information**: Get user details and profiles
- **Room Data**: Retrieve room information and settings
- **System Status**: Get server status and statistics
- **Configuration**: Retrieve system configuration
- **Search Results**: Search for users, rooms, and messages

### **📝 POST Requests**
- **User Management**: Create and update users
- **Message Sending**: Send messages to rooms
- **Room Operations**: Create channels and groups
- **Authentication**: Login and logout operations
- **File Uploads**: Upload files and attachments

### **✏️ PUT Requests**
- **User Updates**: Update user profiles and settings
- **Room Settings**: Modify room configuration
- **System Configuration**: Update system settings
- **Status Updates**: Update user and room status

### **🗑️ DELETE Requests**
- **User Removal**: Delete user accounts
- **Message Deletion**: Remove messages from rooms
- **Room Cleanup**: Delete rooms and channels
- **Data Cleanup**: Remove system data

## 🚀 **Usage Examples**

### **Basic API Client Setup**
```typescript
import { RestClient } from '@rocket.chat/api-client';
import type { 
  IUsersEndpoints, 
  IRoomsEndpoints,
  IChatEndpoints 
} from '@rocket.chat/rest-typings';

// Create API client instance
const client = new RestClient({
  baseUrl: 'https://your-rocketchat-server.com',
  headers: {
    'Content-Type': 'application/json'
  }
});

// Set authentication credentials
client.setCredentials({
  'X-Auth-Token': 'your-auth-token',
  'X-User-Id': 'your-user-id'
});

// Type-safe API calls
const getUserInfo = async (userId: string) => {
  const response = await client.get('/v1/users.info', { userId });
  return response.user;
};

const createChannel = async (name: string, members?: string[]) => {
  const response = await client.post('/v1/channels.create', {
    name,
    members
  });
  return response.channel;
};

const sendMessage = async (roomId: string, text: string) => {
  const response = await client.post('/v1/chat.sendMessage', {
    message: { rid: roomId, msg: text }
  });
  return response.message;
};
```

### **Error Handling with Types**
```typescript
import { RestClient, RestClientError } from '@rocket.chat/api-client';
import type { IUsersEndpoints } from '@rocket.chat/rest-typings';

// Comprehensive error handling
class SafeAPIClient {
  constructor(private client: RestClient) {}
  
  async getUserInfo(userId: string): Promise<IUsersEndpoints['GET /v1/users.info']['response']> {
    try {
      return await this.client.get('/v1/users.info', { userId });
    } catch (error) {
      if (error instanceof RestClientError) {
        console.error(`API Error: ${error.endpoint}`, error.error);
        
        // Handle specific error types
        switch (error.statusCode) {
          case 401:
            throw new Error('Authentication required');
          case 403:
            throw new Error('Insufficient permissions');
          case 404:
            throw new Error('User not found');
          default:
            throw new Error(`API Error: ${error.error.error}`);
        }
      }
      
      // Handle network or other errors
      console.error('Network error:', error);
      throw new Error('Failed to connect to server');
    }
  }
  
  async createUser(userData: IUsersEndpoints['POST /v1/users.create']['request']) {
    try {
      return await this.client.post('/v1/users.create', userData);
    } catch (error) {
      if (error instanceof RestClientError) {
        // Handle validation errors
        if (error.statusCode === 400) {
          throw new Error(`Validation failed: ${error.error.details?.message}`);
        }
      }
      throw error;
    }
  }
}
```

### **File Upload with Progress**
```typescript
import { RestClient } from '@rocket.chat/api-client';

// File upload with progress tracking
const uploadFile = async (
  file: File, 
  roomId: string, 
  description?: string
) => {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('rid', roomId);
  if (description) {
    formData.append('description', description);
  }
  
  const response = await client.upload('/v1/rooms.upload', {
    file,
    rid: roomId,
    description
  }, {
    onProgress: (progress) => {
      console.log(`Upload progress: ${progress}%`);
    },
    onSuccess: (result) => {
      console.log('Upload completed:', result);
    },
    onError: (error) => {
      console.error('Upload failed:', error);
    }
  });
  
  return response;
};

// Upload multiple files
const uploadMultipleFiles = async (files: File[], roomId: string) => {
  const uploadPromises = files.map(file => 
    uploadFile(file, roomId)
  );
  
  return Promise.all(uploadPromises);
};
```

### **Two-Factor Authentication**
```typescript
import { RestClient } from '@rocket.chat/api-client';

// Handle two-factor authentication
const setupTwoFactorAuth = (client: RestClient) => {
  client.handleTwoFactorChallenge(async (args) => {
    const { method, emailOrUsername, invalidAttempt } = args;
    
    switch (method) {
      case 'totp':
        // Prompt user for TOTP code
        const totpCode = await promptForTOTP();
        return totpCode;
        
      case 'email':
        // Send email with code
        await sendEmailCode(emailOrUsername);
        const emailCode = await promptForEmailCode();
        return emailCode;
        
      case 'password':
        // Prompt for password
        const password = await promptForPassword();
        return password;
        
      default:
        throw new Error(`Unsupported 2FA method: ${method}`);
    }
  });
};

// Login with 2FA support
const loginWith2FA = async (username: string, password: string) => {
  try {
    const response = await client.post('/v1/login', {
      user: username,
      password
    });
    
    // Set credentials after successful login
    client.setCredentials({
      'X-Auth-Token': response.data.authToken,
      'X-User-Id': response.data.userId
    });
    
    return response;
  } catch (error) {
    if (error?.error === 'totp-required') {
      // Handle TOTP challenge
      const totpCode = await promptForTOTP();
      
      const response = await client.post('/v1/login', {
        user: username,
        password,
        code: totpCode
      });
      
      client.setCredentials({
        'X-Auth-Token': response.data.authToken,
        'X-User-Id': response.data.userId
      });
      
      return response;
    }
    
    throw error;
  }
};
```

### **Middleware for Request/Response Processing**
```typescript
import { RestClient } from '@rocket.chat/api-client';

// Request logging middleware
const loggingMiddleware = (next: any) => async (
  endpoint: string,
  method: string,
  options: RequestInit = {}
) => {
  console.log(`[API] ${method} ${endpoint}`, options);
  
  const startTime = Date.now();
  const response = await next(endpoint, method, options);
  const duration = Date.now() - startTime;
  
  console.log(`[API] ${method} ${endpoint} - ${response.status} (${duration}ms)`);
  
  return response;
};

// Authentication middleware
const authMiddleware = (next: any) => async (
  endpoint: string,
  method: string,
  options: RequestInit = {}
) => {
  const credentials = client.getCredentials();
  
  if (credentials) {
    options.headers = {
      ...options.headers,
      ...credentials
    };
  }
  
  return next(endpoint, method, options);
};

// Retry middleware
const retryMiddleware = (maxRetries = 3) => (next: any) => async (
  endpoint: string,
  method: string,
  options: RequestInit = {}
) => {
  let lastError: Error;
  
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await next(endpoint, method, options);
    } catch (error) {
      lastError = error;
      
      if (attempt === maxRetries) {
        throw error;
      }
      
      // Wait before retry (exponential backoff)
      await new Promise(resolve => 
        setTimeout(resolve, Math.pow(2, attempt) * 1000)
      );
    }
  }
  
  throw lastError!;
};

// Apply middleware
client.use(loggingMiddleware);
client.use(authMiddleware);
client.use(retryMiddleware(3));
```

### **Batch Operations**
```typescript
import { RestClient } from '@rocket.chat/api-client';

// Batch API operations
class BatchAPIClient {
  constructor(private client: RestClient) {}
  
  async batchGetUsers(userIds: string[]) {
    const promises = userIds.map(userId =>
      this.client.get('/v1/users.info', { userId })
    );
    
    return Promise.all(promises);
  }
  
  async batchCreateChannels(channels: Array<{ name: string; members?: string[] }>) {
    const promises = channels.map(channel =>
      this.client.post('/v1/channels.create', channel)
    );
    
    return Promise.all(promises);
  }
  
  async batchSendMessages(messages: Array<{ roomId: string; text: string }>) {
    const promises = messages.map(({ roomId, text }) =>
      this.client.post('/v1/chat.sendMessage', {
        message: { rid: roomId, msg: text }
      })
    );
    
    return Promise.all(promises);
  }
}
```

## 🔗 **Client Integration Patterns**

### **1. Service Layer Integration**
```typescript
// Service layer using API client
class UserService {
  constructor(private apiClient: RestClient) {}
  
  async createUser(userData: CreateUserData): Promise<User> {
    const response = await this.apiClient.post('/v1/users.create', userData);
    return response.user;
  }
  
  async updateUser(userId: string, updates: Partial<User>): Promise<User> {
    const response = await this.apiClient.post('/v1/users.update', {
      userId,
      data: updates
    });
    return response.user;
  }
  
  async deleteUser(userId: string): Promise<void> {
    await this.apiClient.post('/v1/users.delete', { userId });
  }
  
  async getUserInfo(userId: string): Promise<User> {
    const response = await this.apiClient.get('/v1/users.info', { userId });
    return response.user;
  }
}

class RoomService {
  constructor(private apiClient: RestClient) {}
  
  async createChannel(name: string, members?: string[]): Promise<Room> {
    const response = await this.apiClient.post('/v1/channels.create', {
      name,
      members
    });
    return response.channel;
  }
  
  async joinChannel(roomId: string, joinCode?: string): Promise<Room> {
    const response = await this.apiClient.post('/v1/channels.join', {
      roomId,
      joinCode
    });
    return response.channel;
  }
  
  async leaveChannel(roomId: string): Promise<void> {
    await this.apiClient.post('/v1/channels.leave', { roomId });
  }
}
```

### **2. React Hook Integration**
```typescript
// React hook for API client
import { useState, useEffect } from 'react';
import { RestClient } from '@rocket.chat/api-client';

const useAPIClient = (baseUrl: string) => {
  const [client] = useState(() => new RestClient({ baseUrl }));
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  
  useEffect(() => {
    // Check if user is authenticated
    const credentials = client.getCredentials();
    setIsAuthenticated(!!credentials);
  }, [client]);
  
  const login = async (username: string, password: string) => {
    try {
      const response = await client.post('/v1/login', {
        user: username,
        password
      });
      
      client.setCredentials({
        'X-Auth-Token': response.data.authToken,
        'X-User-Id': response.data.userId
      });
      
      setIsAuthenticated(true);
      return response;
    } catch (error) {
      throw error;
    }
  };
  
  const logout = async () => {
    try {
      await client.post('/v1/logout', {});
      client.setCredentials(undefined);
      setIsAuthenticated(false);
    } catch (error) {
      console.error('Logout failed:', error);
    }
  };
  
  return {
    client,
    isAuthenticated,
    login,
    logout
  };
};
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main RestClient implementation
├── RestClientInterface.ts      # Interface definitions
├── errors.ts                   # Error handling utilities
├── Credentials.ts              # Credential type definitions
│
├── types/                      # TypeScript definitions
│   ├── APITypes.ts            # API type definitions
│   ├── ErrorTypes.ts          # Error type definitions
│   ├── UploadTypes.ts         # Upload type definitions
│   └── MiddlewareTypes.ts     # Middleware type definitions
│
├── utils/                      # Utility functions
│   ├── requestBuilder.ts      # Request building utilities
│   ├── responseParser.ts      # Response parsing utilities
│   ├── errorHandler.ts        # Error handling utilities
│   └── validation.ts          # Request validation utilities
│
├── middleware/                 # Middleware implementations
│   ├── auth.ts                # Authentication middleware
│   ├── logging.ts             # Logging middleware
│   ├── retry.ts               # Retry middleware
│   └── cache.ts               # Caching middleware
│
└── tests/                      # Test files
    ├── RestClient.test.ts      # RestClient tests
    ├── errors.test.ts          # Error handling tests
    ├── upload.test.ts          # Upload functionality tests
    └── middleware.test.ts      # Middleware tests
```

## 🔄 **Client Lifecycle**

### **1. Client Initialization**
```typescript
// Create client instance
const client = new RestClient({
  baseUrl: 'https://server.com',
  headers: { 'Content-Type': 'application/json' }
});
```

### **2. Authentication Setup**
```typescript
// Set credentials
client.setCredentials({
  'X-Auth-Token': 'token',
  'X-User-Id': 'userId'
});
```

### **3. Middleware Configuration**
```typescript
// Apply middleware
client.use(loggingMiddleware);
client.use(authMiddleware);
client.use(retryMiddleware);
```

### **4. API Operations**
```typescript
// Make API calls
const user = await client.get('/v1/users.info', { userId });
const channel = await client.post('/v1/channels.create', { name: 'test' });
```

### **5. Error Handling**
```typescript
// Handle errors
try {
  const result = await client.get('/v1/users.info', { userId });
} catch (error) {
  if (error instanceof RestClientError) {
    // Handle API errors
  }
}
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Type Safety**
- **Compile-time Validation**: Catch API errors during development
- **IntelliSense Support**: Full auto-completion for API calls
- **Refactoring Safety**: Safe refactoring of API operations
- **Error Prevention**: Prevent runtime API errors

### **2. Developer Experience**
- **Clear API Contracts**: Self-documenting API interfaces
- **IDE Support**: Rich IntelliSense and error detection
- **Consistent Patterns**: Unified API access patterns
- **Easy Testing**: Type-safe API testing and mocking

### **3. API Quality**
- **Validation**: Runtime request/response validation
- **Error Handling**: Comprehensive error handling and recovery
- **Middleware**: Extensible request/response processing
- **File Uploads**: Robust file upload with progress tracking

### **4. Performance**
- **Efficient Requests**: Optimized HTTP request handling
- **Caching**: Built-in caching capabilities
- **Retry Logic**: Automatic retry with exponential backoff
- **Connection Pooling**: Efficient connection management

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Web Client**: HTTP API calls in the browser
- **Mobile Apps**: API communication on mobile devices
- **Desktop App**: API integration in Electron
- **Third-party Apps**: External API consumers
- **Testing**: API testing and mocking

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@rocket.chat/core-typings": "workspace:^",    // Core type definitions
    "@rocket.chat/rest-typings": "workspace:^",    // REST API types
    "filter-obj": "^3.0.0",                        // Object filtering
    "query-string": "^7.1.3",                      // Query string handling
    "split-on-first": "^3.0.0",                    // String splitting
    "strict-uri-encode": "^2.0.0"                  // URI encoding
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Type Safety First**: All API operations are fully typed
- **Developer Experience**: Rich IDE support and clear patterns
- **Error Handling**: Comprehensive error handling and recovery
- **Performance**: Efficient HTTP request handling
- **Extensibility**: Middleware system for customization

The `api-client` package is the **foundation that provides type-safe HTTP communication** throughout the Rocket.Chat ecosystem, enabling developers to interact with APIs confidently while maintaining high performance and reliability. 