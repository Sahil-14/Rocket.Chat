# @rocket.chat/tracing

## Overview

The `tracing` package is the **distributed tracing foundation** for Rocket.Chat, providing comprehensive observability and performance monitoring capabilities using OpenTelemetry. This package implements a sophisticated tracing system that enables end-to-end request tracking, performance analysis, and debugging across all Rocket.Chat services while maintaining minimal overhead and seamless integration with existing code.

## 🎯 **Purpose & Role**

### **1. Distributed Tracing System**
- Provides end-to-end request tracing across all services
- Implements OpenTelemetry standards for observability
- Enables performance analysis and bottleneck identification
- Supports distributed debugging and troubleshooting

### **2. Performance Monitoring**
- Tracks database query performance and optimization
- Monitors method execution times and call patterns
- Provides detailed span information for debugging
- Enables automatic instrumentation of critical paths

### **3. Observability Integration**
- Integrates with OpenTelemetry ecosystem and tools
- Supports various trace exporters (Jaeger, Zipkin, etc.)
- Provides context propagation across service boundaries
- Enables correlation of traces with logs and metrics

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Tracing        │◄──►│   Observability │
│   Services      │    │   (OpenTelemetry)│    │   Tools         │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Trace Pipeline      │
                    │   • Span Creation     │
                    │   • Context Prop      │
                    │   • Export Pipeline   │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **OpenTelemetry Integration** with full API support
- **Automatic Instrumentation** for database calls and methods
- **Context Propagation** across service boundaries
- **Multiple Exporters** support (OTLP, Jaeger, Zipkin)
- **Minimal Performance Impact** with configurable sampling

## 🔧 **Core Components**

### **1. Tracing Initialization (`src/index.ts`)**
Main tracing setup and configuration:

```typescript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace-base';

export const startTracing = ({ 
  service, 
  db 
}: { 
  service: string; 
  db: MongoClient; 
}) => {
  if (!isTracingEnabled()) {
    return;
  }

  const exporter = new OTLPTraceExporter();
  
  const sdk = new NodeSDK({
    traceExporter: exporter,
    instrumentations: [],
    serviceName: service,
    spanProcessors: [new BatchSpanProcessor(exporter)],
  });
  
  sdk.start();
  tracer = trace.getTracer(service);
  
  // Initialize database tracing
  initDatabaseTracing(tracer, db);
};
```

### **2. Span Management (`src/index.ts`)**
Span creation and management utilities:

```typescript
export function tracerSpan<F extends (span?: Span) => ReturnType<F>>(
  name: string,
  options: SpanOptions,
  fn: F,
  optl?: unknown,
): ReturnType<F> {
  if (!isTracingEnabled()) {
    return fn();
  }

  if (!tracer) {
    throw new Error('Tracing is enabled but not started');
  }

  const computeResult = (span: Span) => {
    try {
      const result = fn(span);
      
      if (result instanceof Promise) {
        result
          .catch((err) => {
            span.recordException(err);
            span.setStatus({
              code: SpanStatusCode.ERROR,
              message: err.message,
            });
          })
          .finally(() => span.end());

        return result;
      }

      span.end();
      return result;
    } catch (err: any) {
      span.recordException(err);
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: err.message,
      });
      span.end();
      throw err;
    }
  };

  if (optl) {
    const activeContext = propagation.extract(context.active(), optl);
    return tracer.startActiveSpan(name, options, activeContext, computeResult);
  }

  return tracer.startActiveSpan(name, options, computeResult);
}
```

### **3. Database Tracing (`src/traceDatabaseCalls.ts`)**
Automatic database query instrumentation:

```typescript
export function initDatabaseTracing(tracer: Tracer, db: MongoClient) {
  // Instrument MongoDB operations
  const originalFind = db.collection.prototype.find;
  const originalFindOne = db.collection.prototype.findOne;
  const originalInsertOne = db.collection.prototype.insertOne;
  const originalUpdateOne = db.collection.prototype.updateOne;
  const originalDeleteOne = db.collection.prototype.deleteOne;

  // Wrap find operations
  db.collection.prototype.find = function(...args) {
    return tracerSpan(
      'mongodb.find',
      { attributes: { collection: this.collectionName, query: args[0] } },
      (span) => {
        const result = originalFind.apply(this, args);
        span.setAttributes({
          'db.operation': 'find',
          'db.collection': this.collectionName,
          'db.query': JSON.stringify(args[0])
        });
        return result;
      }
    );
  };

  // Wrap findOne operations
  db.collection.prototype.findOne = function(...args) {
    return tracerSpan(
      'mongodb.findOne',
      { attributes: { collection: this.collectionName, query: args[0] } },
      (span) => {
        const result = originalFindOne.apply(this, args);
        span.setAttributes({
          'db.operation': 'findOne',
          'db.collection': this.collectionName,
          'db.query': JSON.stringify(args[0])
        });
        return result;
      }
    );
  };
}
```

### **4. Method Tracing (`src/traceInstanceMethods.ts`)**
Automatic method instrumentation:

```typescript
export function traceMethod<T extends object>(
  target: T,
  methodName: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const originalMethod = descriptor.value;

  descriptor.value = function(...args: any[]) {
    return tracerActiveSpan(
      `${target.constructor.name}.${methodName}`,
      { attributes: { method: methodName, args: JSON.stringify(args) } },
      (span) => {
        const result = originalMethod.apply(this, args);
        
        if (result instanceof Promise) {
          return result.then((value) => {
            span.setAttributes({ 'method.result': JSON.stringify(value) });
            return value;
          });
        }
        
        span.setAttributes({ 'method.result': JSON.stringify(result) });
        return result;
      }
    );
  };

  return descriptor;
}
```

## 📁 **Tracing Categories**

### **🔍 Database Operations**
- **Query Tracing**: MongoDB find, findOne, aggregate operations
- **Write Operations**: Insert, update, delete operations
- **Connection Tracing**: Database connection and pool management
- **Query Performance**: Execution time and optimization analysis

### **⚡ Method Execution**
- **Service Methods**: Business logic method tracing
- **API Endpoints**: HTTP request/response tracing
- **Background Jobs**: Scheduled task and job tracing
- **Event Handlers**: Event processing and handler tracing

### **🌐 Network Operations**
- **HTTP Requests**: Outgoing HTTP call tracing
- **WebSocket Events**: Real-time communication tracing
- **External APIs**: Third-party service integration tracing
- **File Operations**: File upload/download tracing

### **🔧 System Operations**
- **Authentication**: Login/logout and session tracing
- **Authorization**: Permission and access control tracing
- **Configuration**: Settings and configuration tracing
- **Error Handling**: Exception and error tracing

## 🚀 **Usage Examples**

### **Basic Tracing Setup**
```typescript
import { startTracing, tracerSpan } from '@rocket.chat/tracing';
import { MongoClient } from 'mongodb';

// Initialize tracing
const db = new MongoClient('mongodb://localhost:27017/rocketchat');
await db.connect();

startTracing({
  service: 'rocketchat-server',
  db
});

// Trace a function execution
const getUserInfo = async (userId: string) => {
  return tracerSpan(
    'getUserInfo',
    { attributes: { userId } },
    async (span) => {
      // Add custom attributes
      span.setAttributes({
        'user.operation': 'get',
        'user.id': userId
      });
      
      const user = await db.collection('users').findOne({ _id: userId });
      
      // Record result
      span.setAttributes({
        'user.found': !!user,
        'user.username': user?.username
      });
      
      return user;
    }
  );
};
```

### **Database Query Tracing**
```typescript
import { tracerSpan } from '@rocket.chat/tracing';

// Automatic database tracing is enabled
const findActiveUsers = async () => {
  return tracerSpan(
    'findActiveUsers',
    { attributes: { operation: 'query' } },
    async (span) => {
      const users = await db.collection('users')
        .find({ active: true })
        .toArray();
      
      span.setAttributes({
        'query.result_count': users.length,
        'query.collection': 'users',
        'query.filter': JSON.stringify({ active: true })
      });
      
      return users;
    }
  );
};

// Complex aggregation tracing
const getUserStatistics = async (userId: string) => {
  return tracerSpan(
    'getUserStatistics',
    { attributes: { userId } },
    async (span) => {
      const pipeline = [
        { $match: { 'u._id': userId } },
        { $group: {
          _id: null,
          messageCount: { $sum: 1 },
          roomCount: { $addToSet: '$rid' }
        }}
      ];
      
      const result = await db.collection('messages')
        .aggregate(pipeline)
        .toArray();
      
      span.setAttributes({
        'aggregation.pipeline': JSON.stringify(pipeline),
        'aggregation.result': JSON.stringify(result[0])
      });
      
      return result[0];
    }
  );
};
```

### **Method Instrumentation**
```typescript
import { traceMethod } from '@rocket.chat/tracing';

// Automatically trace class methods
class UserService {
  @traceMethod
  async createUser(userData: CreateUserData): Promise<User> {
    // Method execution will be automatically traced
    const user = await this.usersModel.insertOne(userData);
    return user;
  }
  
  @traceMethod
  async updateUserStatus(userId: string, status: UserStatus): Promise<void> {
    // Method execution will be automatically traced
    await this.usersModel.updateUserStatus(userId, status);
  }
  
  @traceMethod
  async getUserWithRooms(userId: string): Promise<{ user: User; rooms: Room[] }> {
    // Complex method with multiple operations
    const user = await this.usersModel.findOneById(userId);
    const rooms = await this.roomsModel.findUserRooms(userId);
    
    return { user, rooms };
  }
}
```

### **HTTP Request Tracing**
```typescript
import { tracerSpan, injectCurrentContext } from '@rocket.chat/tracing';

// Trace HTTP requests
const makeAPIRequest = async (url: string, options: RequestInit) => {
  return tracerSpan(
    'http.request',
    { 
      attributes: { 
        'http.url': url,
        'http.method': options.method || 'GET'
      } 
    },
    async (span) => {
      // Inject tracing context into headers
      const headers = {
        ...options.headers,
        ...injectCurrentContext()
      };
      
      const response = await fetch(url, { ...options, headers });
      
      span.setAttributes({
        'http.status_code': response.status,
        'http.status_text': response.statusText,
        'http.response_size': response.headers.get('content-length')
      });
      
      return response;
    }
  );
};

// Trace API client calls
class APIClient {
  async getUserInfo(userId: string) {
    return tracerSpan(
      'api.getUserInfo',
      { attributes: { userId } },
      async (span) => {
        const response = await makeAPIRequest(
          `/api/v1/users.info?userId=${userId}`,
          { method: 'GET' }
        );
        
        const data = await response.json();
        
        span.setAttributes({
          'api.response.success': data.success,
          'api.response.user_id': data.user?._id
        });
        
        return data;
      }
    );
  }
}
```

### **Background Job Tracing**
```typescript
import { tracerSpan } from '@rocket.chat/tracing';

// Trace background jobs and scheduled tasks
const processUserCleanup = async () => {
  return tracerSpan(
    'background.userCleanup',
    { attributes: { job: 'userCleanup' } },
    async (span) => {
      const startTime = Date.now();
      
      // Find inactive users
      const inactiveUsers = await db.collection('users')
        .find({ 
          lastLogin: { $lt: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) }
        })
        .toArray();
      
      span.setAttributes({
        'job.inactive_users_found': inactiveUsers.length
      });
      
      // Process users in batches
      const batchSize = 100;
      let processedCount = 0;
      
      for (let i = 0; i < inactiveUsers.length; i += batchSize) {
        const batch = inactiveUsers.slice(i, i + batchSize);
        
        await tracerSpan(
          'background.userCleanup.batch',
          { attributes: { batch_index: i / batchSize } },
          async (batchSpan) => {
            await Promise.all(
              batch.map(user => 
                db.collection('users').updateOne(
                  { _id: user._id },
                  { $set: { status: 'inactive' } }
                )
              )
            );
            
            processedCount += batch.length;
            batchSpan.setAttributes({
              'batch.processed_count': batch.length,
              'batch.total_processed': processedCount
            });
          }
        );
      }
      
      const duration = Date.now() - startTime;
      span.setAttributes({
        'job.total_processed': processedCount,
        'job.duration_ms': duration
      });
    }
  );
};
```

### **Error Handling with Tracing**
```typescript
import { tracerSpan } from '@rocket.chat/tracing';

// Comprehensive error tracing
const safeDatabaseOperation = async (operation: () => Promise<any>) => {
  return tracerSpan(
    'database.safeOperation',
    { attributes: { operation: 'safe' } },
    async (span) => {
      try {
        const result = await operation();
        
        span.setAttributes({
          'operation.success': true,
          'operation.result_type': typeof result
        });
        
        return result;
      } catch (error) {
        // Record detailed error information
        span.recordException(error);
        span.setStatus({
          code: SpanStatusCode.ERROR,
          message: error.message
        });
        
        span.setAttributes({
          'operation.success': false,
          'error.type': error.constructor.name,
          'error.message': error.message,
          'error.stack': error.stack
        });
        
        throw error;
      }
    }
  );
};

// Usage with error handling
const getUserSafely = async (userId: string) => {
  return safeDatabaseOperation(async () => {
    const user = await db.collection('users').findOne({ _id: userId });
    
    if (!user) {
      throw new Error(`User not found: ${userId}`);
    }
    
    return user;
  });
};
```

## 🔗 **Tracing Integration Patterns**

### **1. Service Layer Tracing**
```typescript
// Service layer with comprehensive tracing
class TracedUserService {
  constructor(private usersModel: IUsersModel) {}
  
  async createUserWithTracing(userData: CreateUserData): Promise<User> {
    return tracerSpan(
      'service.createUser',
      { attributes: { username: userData.username } },
      async (span) => {
        // Validate user data
        await tracerSpan(
          'service.validateUserData',
          { attributes: { validation: 'userData' } },
          async () => {
            // Validation logic
            if (!userData.username) {
              throw new Error('Username is required');
            }
          }
        );
        
        // Create user
        const user = await this.usersModel.insertOne(userData);
        
        span.setAttributes({
          'user.created_id': user.insertedId,
          'user.username': userData.username
        });
        
        return user;
      }
    );
  }
  
  async getUserWithRelations(userId: string): Promise<UserWithRelations> {
    return tracerSpan(
      'service.getUserWithRelations',
      { attributes: { userId } },
      async (span) => {
        // Get user
        const user = await this.usersModel.findOneById(userId);
        
        // Get user rooms
        const rooms = await tracerSpan(
          'service.getUserRooms',
          { attributes: { userId } },
          async () => this.roomsModel.findUserRooms(userId)
        );
        
        // Get user settings
        const settings = await tracerSpan(
          'service.getUserSettings',
          { attributes: { userId } },
          async () => this.settingsModel.findUserSettings(userId)
        );
        
        span.setAttributes({
          'user.found': !!user,
          'user.rooms_count': rooms.length,
          'user.has_settings': !!settings
        });
        
        return { user, rooms, settings };
      }
    );
  }
}
```

### **2. Context Propagation**
```typescript
// Propagate tracing context across service boundaries
class ContextAwareService {
  async processWithContext(data: any, context?: any) {
    return tracerSpan(
      'service.processWithContext',
      { attributes: { data_type: typeof data } },
      async (span) => {
        // Extract context if provided
        if (context) {
          const activeContext = propagation.extract(context.active(), context);
          return context.with(activeContext, async () => {
            return this.processData(data);
          });
        }
        
        return this.processData(data);
      },
      context // Pass context to span creation
    );
  }
  
  private async processData(data: any) {
    return tracerSpan(
      'service.processData',
      { attributes: { data_size: JSON.stringify(data).length } },
      async (span) => {
        // Processing logic
        const result = await this.transformData(data);
        
        span.setAttributes({
          'processing.result_size': JSON.stringify(result).length
        });
        
        return result;
      }
    );
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main tracing implementation
├── traceDatabaseCalls.ts       # Database instrumentation
├── traceInstanceMethods.ts     # Method instrumentation
│
├── types/                      # TypeScript definitions
│   ├── TracingTypes.ts        # Tracing type definitions
│   ├── SpanTypes.ts           # Span type definitions
│   ├── ContextTypes.ts        # Context type definitions
│   └── ExportTypes.ts         # Exporter type definitions
│
├── utils/                      # Utility functions
│   ├── spanUtils.ts           # Span utility functions
│   ├── contextUtils.ts        # Context utility functions
│   ├── attributeUtils.ts      # Attribute utility functions
│   └── propagationUtils.ts    # Context propagation utilities
│
├── exporters/                  # Trace exporters
│   ├── otlpExporter.ts        # OTLP exporter configuration
│   ├── jaegerExporter.ts      # Jaeger exporter configuration
│   ├── zipkinExporter.ts      # Zipkin exporter configuration
│   └── consoleExporter.ts     # Console exporter for development
│
├── instrumentations/           # Automatic instrumentations
│   ├── database.ts            # Database instrumentation
│   ├── http.ts                # HTTP instrumentation
│   ├── websocket.ts           # WebSocket instrumentation
│   └── background.ts          # Background job instrumentation
│
└── tests/                      # Test files
    ├── tracing.test.ts         # Tracing tests
    ├── database.test.ts        # Database tracing tests
    ├── method.test.ts          # Method tracing tests
    └── context.test.ts         # Context propagation tests
```

## 🔄 **Tracing Lifecycle**

### **1. Tracing Initialization**
```typescript
// Initialize tracing system
startTracing({
  service: 'rocketchat-server',
  db: mongoClient
});
```

### **2. Span Creation**
```typescript
// Create spans for operations
tracerSpan('operation.name', options, async (span) => {
  // Operation logic
  span.setAttributes({ 'custom.attribute': 'value' });
});
```

### **3. Context Propagation**
```typescript
// Propagate context across boundaries
const context = injectCurrentContext();
// Pass context to other services
```

### **4. Span Completion**
```typescript
// Spans are automatically ended when function completes
// or when explicitly called span.end()
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Observability**
- **End-to-End Tracing**: Complete request flow visibility
- **Performance Analysis**: Identify bottlenecks and slow operations
- **Error Tracking**: Detailed error context and stack traces
- **Debugging Support**: Rich debugging information for issues

### **2. Performance**
- **Minimal Overhead**: Configurable sampling and lightweight spans
- **Automatic Instrumentation**: Zero-code changes for common operations
- **Efficient Export**: Batch processing and async export
- **Context Propagation**: Efficient context passing across services

### **3. Developer Experience**
- **Easy Integration**: Simple API for manual instrumentation
- **Automatic Tracing**: Database and method auto-instrumentation
- **Rich Metadata**: Detailed span attributes and context
- **Standard Compliance**: OpenTelemetry standard compatibility

### **4. Production Readiness**
- **Multiple Exporters**: Support for various observability tools
- **Sampling Control**: Configurable sampling rates
- **Error Handling**: Robust error handling and recovery
- **Scalability**: Efficient handling of high-volume traces

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Core Services**: All service layer operations
- **Database Layer**: MongoDB query performance tracking
- **API Layer**: HTTP request/response tracing
- **Real-time**: WebSocket and DDP tracing
- **Background Jobs**: Scheduled task and job tracing

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@opentelemetry/api": "^1.9.0",                    // OpenTelemetry API
    "@opentelemetry/exporter-trace-otlp-grpc": "^0.54.2", // OTLP exporter
    "@opentelemetry/sdk-node": "^0.54.2"               // Node.js SDK
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Observability First**: Comprehensive monitoring and debugging
- **Performance Optimization**: Identify and resolve bottlenecks
- **Developer Experience**: Easy integration and rich debugging
- **Production Readiness**: Robust error handling and scalability
- **Standards Compliance**: OpenTelemetry standard adherence

The `tracing` package is the **foundation that provides comprehensive observability** throughout the Rocket.Chat ecosystem, enabling developers to monitor, debug, and optimize system performance while maintaining minimal overhead and maximum reliability. 