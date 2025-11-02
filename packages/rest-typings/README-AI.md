# @rocket.chat/rest-typings

## Overview

The `rest-typings` package is the **REST API type definition foundation** for Rocket.Chat, providing comprehensive TypeScript interfaces for all REST API endpoints, request/response structures, and validation schemas. This package ensures type safety across the entire API layer, from client applications to server implementations, while maintaining consistency with Rocket.Chat's API design patterns and validation requirements.

## 🎯 **Purpose & Role**

### **1. API Type Safety Foundation**
- Provides TypeScript interfaces for all REST API endpoints
- Ensures compile-time validation of request/response structures
- Maintains API contract consistency across client and server
- Enables automatic API documentation generation

### **2. Schema Validation Integration**
- Integrates with AJV for runtime request validation
- Provides comprehensive validation schemas for all endpoints
- Ensures data integrity and security at the API layer
- Supports custom validation rules and error handling

### **3. API Documentation Generation**
- Auto-generates OpenAPI/Swagger documentation from types
- Provides clear API contract definitions for developers
- Enables IDE support with IntelliSense and auto-completion
- Maintains API versioning and backward compatibility

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client Apps   │◄──►│   REST Typings   │◄──►│   Server APIs   │
│   (Type Safe)   │    │   (Contracts)    │    │   (Validation)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   AJV Validation      │
                    │   • Request Schema    │
                    │   • Response Schema   │
                    │   • Error Handling    │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **100+ API Endpoints** with complete type definitions
- **AJV Integration** for runtime schema validation
- **OpenAPI Compatible** schema generation
- **Version-specific APIs** (v1, v2, etc.)
- **Comprehensive Coverage** of all Rocket.Chat features

## 🔧 **Core Components**

### **1. API Endpoint Types (`src/v1/`)**
Comprehensive type definitions for all API endpoints:

```typescript
// User management endpoints
interface IUsersEndpoints {
  // Get user information
  'GET /v1/users.info': {
    request: {
      userId?: string;
      username?: string;
    };
    response: {
      user: IUser;
      success: boolean;
    };
  };
  
  // Create user
  'POST /v1/users.create': {
    request: {
      email: string;
      name: string;
      password: string;
      username: string;
      active?: boolean;
      roles?: string[];
    };
    response: {
      user: IUser;
      success: boolean;
    };
  };
  
  // Update user
  'POST /v1/users.update': {
    request: {
      userId: string;
      data: Partial<IUser>;
    };
    response: {
      user: IUser;
      success: boolean;
    };
  };
}
```

### **2. Room Management Types (`src/v1/rooms.ts`)**
Complete room and channel API definitions:

```typescript
interface IRoomsEndpoints {
  // Get room information
  'GET /v1/rooms.info': {
    request: {
      roomId?: string;
      roomName?: string;
    };
    response: {
      room: IRoom;
      success: boolean;
    };
  };
  
  // Create channel
  'POST /v1/channels.create': {
    request: {
      name: string;
      members?: string[];
      readOnly?: boolean;
      extraData?: Record<string, any>;
    };
    response: {
      channel: IRoom;
      success: boolean;
    };
  };
  
  // Join channel
  'POST /v1/channels.join': {
    request: {
      roomId: string;
      joinCode?: string;
    };
    response: {
      channel: IRoom;
      success: boolean;
    };
  };
}
```

### **3. Message API Types (`src/v1/chat.ts`)**
Message handling and chat functionality:

```typescript
interface IChatEndpoints {
  // Send message
  'POST /v1/chat.sendMessage': {
    request: {
      roomId: string;
      text: string;
      alias?: string;
      avatar?: string;
      emoji?: string;
      attachments?: IMessageAttachment[];
    };
    response: {
      message: IMessage;
      success: boolean;
    };
  };
  
  // Update message
  'POST /v1/chat.update': {
    request: {
      roomId: string;
      msgId: string;
      text: string;
    };
    response: {
      message: IMessage;
      success: boolean;
    };
  };
  
  // Delete message
  'POST /v1/chat.delete': {
    request: {
      roomId: string;
      msgId: string;
      asUser?: boolean;
    };
    response: {
      success: boolean;
    };
  };
}
```

### **4. Omnichannel Types (`src/v1/omnichannel.ts`)**
Customer service and livechat functionality:

```typescript
interface IOmnichannelEndpoints {
  // Get livechat information
  'GET /v1/omnichannel.info': {
    request: {
      token: string;
    };
    response: {
      visitor: ILivechatVisitor;
      room: ILivechatRoom;
      agent?: ILivechatAgent;
      success: boolean;
    };
  };
  
  // Send livechat message
  'POST /v1/omnichannel.sendMessage': {
    request: {
      token: string;
      rid: string;
      msg: string;
      agent?: {
        agentId: string;
        username: string;
      };
    };
    response: {
      message: IMessage;
      success: boolean;
    };
  };
  
  // Transfer livechat
  'POST /v1/omnichannel.transfer': {
    request: {
      roomId: string;
      userId: string;
      departmentId?: string;
    };
    response: {
      success: boolean;
    };
  };
}
```

## 📁 **API Categories**

### **👤 User Management**
- **User CRUD**: Create, read, update, delete users
- **User Status**: Online/offline status management
- **User Roles**: Role assignment and permission management
- **User Profile**: Profile information and preferences
- **User Authentication**: Login, logout, token management

### **🏠 Room Management**
- **Channel Operations**: Create, join, leave channels
- **Direct Messages**: DM creation and management
- **Group Management**: Private group operations
- **Room Settings**: Room configuration and permissions
- **Room Members**: Member management and roles

### **💬 Messaging System**
- **Message Sending**: Send messages to rooms
- **Message Editing**: Update existing messages
- **Message Deletion**: Remove messages
- **Message Reactions**: Add/remove reactions
- **Message Threading**: Thread creation and management

### **🎧 Omnichannel & Livechat**
- **Visitor Management**: Livechat visitor operations
- **Agent Operations**: Agent assignment and management
- **Chat Routing**: Automatic chat routing
- **Department Management**: Department configuration
- **Transcript Management**: Chat history and exports

### **⚙️ System Administration**
- **Settings Management**: System configuration
- **License Management**: License validation and updates
- **Statistics**: Usage analytics and metrics
- **Integrations**: External service connections
- **Import/Export**: Data migration tools

### **🔐 Security & Authentication**
- **OAuth Applications**: Third-party app management
- **LDAP Integration**: External authentication
- **E2E Encryption**: End-to-end encryption
- **Permission Management**: Access control
- **Audit Logs**: Security event tracking

## 🚀 **Usage Examples**

### **Basic API Client Setup**
```typescript
import type { 
  IUsersEndpoints, 
  IRoomsEndpoints,
  IChatEndpoints 
} from '@rocket.chat/rest-typings';

// Type-safe API client
class RocketChatAPI {
  private baseUrl: string;
  private authToken: string;
  
  constructor(baseUrl: string, authToken: string) {
    this.baseUrl = baseUrl;
    this.authToken = authToken;
  }
  
  // Get user information with type safety
  async getUserInfo(userId: string): Promise<IUsersEndpoints['GET /v1/users.info']['response']> {
    const response = await fetch(`${this.baseUrl}/api/v1/users.info?userId=${userId}`, {
      headers: {
        'Authorization': `Bearer ${this.authToken}`,
        'Content-Type': 'application/json'
      }
    });
    
    return response.json();
  }
  
  // Create channel with validation
  async createChannel(name: string, members?: string[]): Promise<IRoomsEndpoints['POST /v1/channels.create']['response']> {
    const response = await fetch(`${this.baseUrl}/api/v1/channels.create`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.authToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ name, members })
    });
    
    return response.json();
  }
  
  // Send message with type safety
  async sendMessage(roomId: string, text: string): Promise<IChatEndpoints['POST /v1/chat.sendMessage']['response']> {
    const response = await fetch(`${this.baseUrl}/api/v1/chat.sendMessage`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.authToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ roomId, text })
    });
    
    return response.json();
  }
}
```

### **Schema Validation Integration**
```typescript
import { Ajv } from '@rocket.chat/rest-typings';
import type { IUsersEndpoints } from '@rocket.chat/rest-typings';

// Create AJV instance with validation schemas
const ajv = new Ajv({
  allErrors: true,
  coerceTypes: true,
  useDefaults: true
});

// Validate user creation request
const validateCreateUser = (data: any): IUsersEndpoints['POST /v1/users.create']['request'] => {
  const schema = {
    type: 'object',
    required: ['email', 'name', 'password', 'username'],
    properties: {
      email: { type: 'string', format: 'email' },
      name: { type: 'string', minLength: 1 },
      password: { type: 'string', minLength: 6 },
      username: { type: 'string', pattern: '^[a-zA-Z0-9._-]+$' },
      active: { type: 'boolean', default: true },
      roles: { type: 'array', items: { type: 'string' } }
    }
  };
  
  const validate = ajv.compile(schema);
  const isValid = validate(data);
  
  if (!isValid) {
    throw new Error(`Validation failed: ${ajv.errorsText(validate.errors)}`);
  }
  
  return data;
};

// Usage with validation
const createUser = async (userData: any) => {
  const validatedData = validateCreateUser(userData);
  
  const response = await fetch('/api/v1/users.create', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(validatedData)
  });
  
  return response.json();
};
```

### **OpenAPI Documentation Generation**
```typescript
import type { 
  IUsersEndpoints, 
  IRoomsEndpoints,
  IChatEndpoints 
} from '@rocket.chat/rest-typings';

// Generate OpenAPI specification from types
const generateOpenAPISpec = () => {
  const spec = {
    openapi: '3.0.0',
    info: {
      title: 'Rocket.Chat REST API',
      version: '1.0.0',
      description: 'Rocket.Chat REST API with type safety'
    },
    paths: {
      '/v1/users.info': {
        get: {
          summary: 'Get user information',
          parameters: [
            {
              name: 'userId',
              in: 'query',
              schema: { type: 'string' }
            },
            {
              name: 'username',
              in: 'query',
              schema: { type: 'string' }
            }
          ],
          responses: {
            200: {
              description: 'User information',
              content: {
                'application/json': {
                  schema: {
                    type: 'object',
                    properties: {
                      user: { $ref: '#/components/schemas/User' },
                      success: { type: 'boolean' }
                    }
                  }
                }
              }
            }
          }
        }
      },
      '/v1/channels.create': {
        post: {
          summary: 'Create a new channel',
          requestBody: {
            required: true,
            content: {
              'application/json': {
                schema: {
                  type: 'object',
                  required: ['name'],
                  properties: {
                    name: { type: 'string' },
                    members: { 
                      type: 'array', 
                      items: { type: 'string' } 
                    },
                    readOnly: { type: 'boolean' }
                  }
                }
              }
            }
          },
          responses: {
            200: {
              description: 'Channel created',
              content: {
                'application/json': {
                  schema: {
                    type: 'object',
                    properties: {
                      channel: { $ref: '#/components/schemas/Room' },
                      success: { type: 'boolean' }
                    }
                  }
                }
              }
            }
          }
        }
      }
    },
    components: {
      schemas: {
        User: {
          type: 'object',
          properties: {
            _id: { type: 'string' },
            username: { type: 'string' },
            name: { type: 'string' },
            email: { type: 'string' },
            active: { type: 'boolean' }
          }
        },
        Room: {
          type: 'object',
          properties: {
            _id: { type: 'string' },
            name: { type: 'string' },
            t: { type: 'string' },
            usersCount: { type: 'number' }
          }
        }
      }
    }
  };
  
  return spec;
};
```

### **Error Handling with Types**
```typescript
import type { 
  IUsersEndpoints,
  IAPIError 
} from '@rocket.chat/rest-typings';

// Type-safe error handling
class APIError extends Error {
  constructor(
    public statusCode: number,
    public error: IAPIError,
    public endpoint: string
  ) {
    super(`API Error ${statusCode}: ${error.error}`);
    this.name = 'APIError';
  }
}

// API client with error handling
class SafeRocketChatAPI {
  async getUserInfo(userId: string): Promise<IUsersEndpoints['GET /v1/users.info']['response']> {
    try {
      const response = await fetch(`/api/v1/users.info?userId=${userId}`);
      
      if (!response.ok) {
        const errorData: IAPIError = await response.json();
        throw new APIError(response.status, errorData, 'GET /v1/users.info');
      }
      
      return response.json();
    } catch (error) {
      if (error instanceof APIError) {
        // Handle API-specific errors
        console.error(`API Error: ${error.endpoint}`, error.error);
      } else {
        // Handle network or other errors
        console.error('Network error:', error);
      }
      throw error;
    }
  }
}
```

## 🔗 **Type Integration Patterns**

### **1. Client-Server Type Safety**
```typescript
// Shared types between client and server
interface ISharedAPI {
  // Client-side API client
  client: {
    users: {
      getInfo(userId: string): Promise<IUsersEndpoints['GET /v1/users.info']['response']>;
      create(data: IUsersEndpoints['POST /v1/users.create']['request']): Promise<IUsersEndpoints['POST /v1/users.create']['response']>;
      update(userId: string, data: IUsersEndpoints['POST /v1/users.update']['request']): Promise<IUsersEndpoints['POST /v1/users.update']['response']>;
    };
    rooms: {
      getInfo(roomId: string): Promise<IRoomsEndpoints['GET /v1/rooms.info']['response']>;
      create(data: IRoomsEndpoints['POST /v1/channels.create']['request']): Promise<IRoomsEndpoints['POST /v1/channels.create']['response']>;
    };
    chat: {
      sendMessage(data: IChatEndpoints['POST /v1/chat.sendMessage']['request']): Promise<IChatEndpoints['POST /v1/chat.sendMessage']['response']>;
    };
  };
  
  // Server-side API handler
  server: {
    validateRequest<T>(endpoint: string, data: any): T;
    validateResponse<T>(endpoint: string, data: any): T;
  };
}
```

### **2. Schema Validation Pipeline**
```typescript
// Complete validation pipeline
class ValidationPipeline {
  private ajv: Ajv;
  
  constructor() {
    this.ajv = new Ajv({
      allErrors: true,
      coerceTypes: true,
      useDefaults: true
    });
  }
  
  // Validate incoming requests
  validateRequest<T>(endpoint: string, data: any): T {
    const schema = this.getRequestSchema(endpoint);
    const validate = this.ajv.compile(schema);
    
    if (!validate(data)) {
      throw new Error(`Request validation failed: ${this.ajv.errorsText(validate.errors)}`);
    }
    
    return data as T;
  }
  
  // Validate outgoing responses
  validateResponse<T>(endpoint: string, data: any): T {
    const schema = this.getResponseSchema(endpoint);
    const validate = this.ajv.compile(schema);
    
    if (!validate(data)) {
      throw new Error(`Response validation failed: ${this.ajv.errorsText(validate.errors)}`);
    }
    
    return data as T;
  }
  
  private getRequestSchema(endpoint: string) {
    // Return appropriate schema based on endpoint
    return {};
  }
  
  private getResponseSchema(endpoint: string) {
    // Return appropriate schema based on endpoint
    return {};
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports
├── v1/                        # Version 1 API types
│   ├── users.ts               # User management endpoints
│   ├── rooms.ts               # Room management endpoints
│   ├── chat.ts                # Messaging endpoints
│   ├── omnichannel.ts         # Livechat endpoints
│   ├── voip.ts                # Voice over IP endpoints
│   ├── videoConference/       # Video conferencing endpoints
│   ├── teams.ts               # Team management endpoints
│   ├── settings.ts            # System settings endpoints
│   ├── statistics.ts          # Analytics endpoints
│   ├── permissions.ts         # Permission management
│   ├── roles.ts               # Role management
│   ├── auth.ts                # Authentication endpoints
│   ├── cloud.ts               # Cloud service endpoints
│   ├── e2e.ts                 # End-to-end encryption
│   ├── ldap.ts                # LDAP integration
│   ├── oauthapps.ts           # OAuth applications
│   ├── integrations/          # External integrations
│   ├── import/                # Data import endpoints
│   ├── federation/            # Server federation
│   ├── moderation/            # Content moderation
│   ├── mailer/                # Email functionality
│   ├── server-events/         # Server event handling
│   ├── calendar/              # Calendar integration
│   ├── autotranslate/         # Auto-translation
│   ├── dm/                    # Direct messaging
│   ├── channels/              # Channel management
│   └── groups/                # Group management
│
├── helpers/                    # Helper utilities
│   ├── Ajv.ts                 # AJV validation setup
│   ├── schemaGenerator.ts     # Schema generation utilities
│   ├── typeUtils.ts           # Type utility functions
│   └── validation.ts          # Validation helpers
│
├── apps/                       # Apps Engine API types
│   ├── apps.ts                # App management endpoints
│   ├── appLogs.ts             # App logging endpoints
│   └── appSettings.ts         # App settings endpoints
│
├── default/                    # Default API configurations
│   ├── endpoints.ts            # Default endpoint configurations
│   ├── schemas.ts             # Default validation schemas
│   └── responses.ts           # Default response formats
│
└── types/                      # Common type definitions
    ├── APIError.ts            # API error types
    ├── RequestTypes.ts        # Request type definitions
    ├── ResponseTypes.ts       # Response type definitions
    └── ValidationTypes.ts     # Validation type definitions
```

## 🔄 **Type Generation Lifecycle**

### **1. Type Definition**
```typescript
// Define API endpoint types
interface IUsersEndpoints {
  'GET /v1/users.info': {
    request: { userId?: string; username?: string };
    response: { user: IUser; success: boolean };
  };
}
```

### **2. Schema Generation**
```typescript
// Generate AJV schemas from types
const generateSchema = (endpoint: string) => {
  const type = getTypeFromEndpoint(endpoint);
  return convertTypeToSchema(type);
};
```

### **3. Validation Setup**
```typescript
// Set up validation for endpoints
const setupValidation = () => {
  const ajv = new Ajv();
  const schemas = generateAllSchemas();
  
  Object.entries(schemas).forEach(([endpoint, schema]) => {
    ajv.addSchema(schema, endpoint);
  });
  
  return ajv;
};
```

### **4. Documentation Generation**
```typescript
// Generate OpenAPI documentation
const generateDocs = () => {
  const spec = {
    openapi: '3.0.0',
    paths: generatePathsFromTypes(),
    components: generateComponentsFromTypes()
  };
  
  return spec;
};
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Type Safety**
- **Compile-time Validation**: Catch API errors during development
- **IntelliSense Support**: Full auto-completion for API calls
- **Refactoring Safety**: Safe refactoring of API contracts
- **Error Prevention**: Prevent runtime API errors

### **2. Developer Experience**
- **Clear API Contracts**: Self-documenting API interfaces
- **IDE Support**: Rich IntelliSense and error detection
- **Consistent Patterns**: Unified API design across all endpoints
- **Easy Testing**: Type-safe API testing and mocking

### **3. API Quality**
- **Validation**: Runtime request/response validation
- **Documentation**: Auto-generated API documentation
- **Versioning**: Clear API version management
- **Backward Compatibility**: Safe API evolution

### **4. Performance**
- **Compile-time Optimization**: Type information for optimizations
- **Bundle Size**: Tree-shaking of unused types
- **Runtime Efficiency**: Efficient validation schemas
- **Caching**: Schema caching for repeated validations

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **HTTP Router**: Type-safe route definitions
- **API Client**: Type-safe client implementations
- **Server APIs**: Type-safe server implementations
- **Documentation**: Auto-generated API docs
- **Testing**: Type-safe API testing

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@rocket.chat/core-typings": "workspace:^",    // Core type definitions
    "@rocket.chat/message-parser": "workspace:^",   // Message parsing types
    "@rocket.chat/ui-kit": "workspace:~",          // UI component types
    "ajv": "^8.17.1",                              // JSON schema validation
    "ajv-formats": "^3.0.1"                        // Additional AJV formats
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Type Safety First**: All APIs are fully typed
- **Validation by Design**: Runtime validation for all requests/responses
- **Documentation as Code**: Self-documenting API contracts
- **Developer Experience**: Rich IDE support and clear patterns
- **API Evolution**: Safe and backward-compatible API changes

The `rest-typings` package is the **foundation that ensures type safety and consistency** across the entire Rocket.Chat API ecosystem, providing developers with confidence in their API interactions while maintaining high performance and reliability. 