# Rocket.Chat API System

## Overview

The Rocket.Chat API system provides a comprehensive REST API framework that enables external applications and services to interact with Rocket.Chat. Built on top of the `@rocket.chat/http-router` package, it offers type-safe endpoints, built-in authentication, rate limiting, and extensive customization options.

## Architecture

The API system follows a layered architecture pattern with clear separation of concerns:

```
app/api/
├── server/
│   ├── index.ts              # Main API initialization and setup
│   ├── ApiClass.ts           # Core API class with routing and middleware
│   ├── router.ts             # Custom router implementation
│   ├── definition.ts         # Type definitions and interfaces
│   ├── api.ts                # API helper functions
│   ├── api.helpers.ts        # Authentication and permission helpers
│   ├── ajv.ts                # JSON schema validation
│   ├── middlewares/          # Custom middleware implementations
│   ├── helpers/              # Utility helper functions
│   ├── lib/                  # Core library functions
│   ├── v1/                   # API version 1 endpoints
│   └── default/              # Default API configurations
```

## Core Components

### 1. API Class (`ApiClass.ts`)

The central class that manages all API operations, routing, and middleware.

**Key Features:**
- Type-safe route registration
- Built-in authentication and authorization
- Rate limiting and throttling
- Request/response validation
- Error handling and logging

**Code Example:**
```typescript
export class APIClass<
    TBasePath extends string = '',
    TOperations extends { [x: string]: unknown } = {},
> {
    public typedRoutes: Record<string, Record<string, Route>> = {};
    protected apiPath?: string;
    readonly version?: string;
    
    constructor({ useDefaultAuth, ...properties }: IAPIProperties) {
        // Initializes API with authentication and configuration
        this._initAuth();
        this.router = new RocketChatAPIRouter<TBasePath, TOperations>();
    }
    
    // Registers GET endpoints with type safety
    get<TSubPathPattern extends string, TOptions extends TypedOptions>(
        subpath: TSubPathPattern,
        options: TOptions,
        action: TypedAction<TOptions, TSubPathPattern>,
    ): APIClass<TBasePath, TOperations | Prettify<ConvertToRoute<TOptions>>> {
        // Implementation for GET route registration
        return this;
    }
}
```

**Explanation:** The `APIClass` is the foundation of the API system. It provides type-safe methods for registering routes (`get`, `post`, `put`, `delete`) and manages the overall API lifecycle including authentication, validation, and routing.

### 2. Router Implementation (`router.ts`)

Custom router implementation that extends the base HTTP router with Rocket.Chat-specific functionality.

**Code Example:**
```typescript
export class RocketChatAPIRouter<
    TBasePath extends string,
    TOperations extends { [x: string]: unknown } = NonNullable<unknown>,
> extends Router<TBasePath, TOperations, APIActionHandler> {
    
    protected convertActionToHandler(action: APIActionHandler): (c: HonoContext) => Promise<ResponseSchema<TypedOptions>> {
        return async (c: HonoContext): Promise<ResponseSchema<TypedOptions>> => {
            const { req, res } = c;
            const queryParams = this.parseQueryParams(req);
            const bodyParams = await this.parseBodyParams<{ bodyParamsOverride: Record<string, any> }>({
                request: req,
                extra: { bodyParamsOverride: c.var['bodyParams-override'] || {} },
            });
            
            // Creates context with parsed parameters and request information
            const context = {
                requestIp: c.get('remoteAddress'),
                urlParams: req.param(),
                queryParams,
                bodyParams,
                request: req.raw.clone(),
                path: req.path,
                response: res,
                route: req.routePath,
            } as APIActionContext;
            
            return action.apply(context, [req.raw.clone()]);
        };
    }
}
```

**Explanation:** This router extends the base HTTP router to provide Rocket.Chat-specific context and parameter parsing. It automatically extracts query parameters, body parameters, and request metadata to create a rich context for API handlers.

### 3. API Definition System (`definition.ts`)

Comprehensive type definitions that ensure type safety across the entire API system.

**Key Interfaces:**
```typescript
// Defines the structure for API options
export interface TypedOptions {
    authRequired?: boolean;           // Whether authentication is required
    permissions?: string[];           // Required permissions for access
    rateLimiterOptions?: RateLimiterOptions | boolean; // Rate limiting configuration
    validateParams?: ValidateFunction; // Parameter validation function
    response?: Record<string, any>;   // Response schema definition
}

// Defines the structure for API actions
export type TypedAction<TOptions extends TypedOptions, TPathPattern extends string> = 
    (this: TypedThis<TOptions>, request: Request) => Promise<ResponseSchema<TOptions>>;
```

**Explanation:** These type definitions provide compile-time safety for API endpoints. They ensure that route options, parameters, and responses are properly typed and validated.

## API Endpoint Registration

### 1. Basic Route Registration

**Code Example:**
```typescript
// Registers a simple GET endpoint
api.get('/users', {
    authRequired: true,
    permissions: ['view-user-administration'],
}, async function() {
    const users = await Users.find({}).toArray();
    return this.success(users);
});

// Registers a POST endpoint with body validation
api.post('/users', {
    authRequired: true,
    permissions: ['create-user'],
    validateParams: userSchema, // JSON schema for validation
}, async function() {
    const userData = this.bodyParams;
    const newUser = await Users.create(userData);
    return this.success(newUser, 201);
});
```

**Explanation:** The API system provides fluent methods for registering routes. Each method (`get`, `post`, `put`, `delete`) takes a path, options object, and action handler. The options object configures authentication, permissions, validation, and other behaviors.

### 2. Advanced Route Configuration

**Code Example:**
```typescript
// Registers a route with custom rate limiting
api.post('/messages', {
    authRequired: true,
    permissions: ['post-message'],
    rateLimiterOptions: {
        numRequestsAllowed: 10,
        intervalTimeInMS: 60000, // 1 minute
    },
}, async function() {
    const message = this.bodyParams;
    const result = await Messages.create(message);
    return this.success(result);
});

// Registers a route with custom response handling
api.get('/stats', {
    authRequired: true,
    permissions: ['view-statistics'],
    response: {
        200: statsResponseSchema,
        404: errorResponseSchema,
    },
}, async function() {
    const stats = await getSystemStats();
    if (!stats) {
        return this.notFound('Statistics not available');
    }
    return this.success(stats);
});
```

**Explanation:** Advanced route configuration allows for fine-grained control over API behavior. Rate limiting prevents abuse, custom response schemas ensure consistent API responses, and permission checks enforce access control.

## Authentication and Authorization

### 1. Built-in Authentication

The API system provides multiple authentication methods out of the box.

**Code Example:**
```typescript
// Adds custom authentication method
api.addAuthMethod(async function(request: Request): Promise<IUser | null> {
    const token = request.headers.get('X-API-Key');
    if (!token) {
        return null;
    }
    
    // Validates API key and returns user
    const user = await validateApiKey(token);
    return user;
});

// Registers a route with custom authentication
api.get('/admin/stats', {
    authRequired: true,
    permissions: ['view-admin-stats'],
}, async function() {
    // This.user is automatically populated by the auth system
    const adminUser = this.user;
    const stats = await getAdminStats(adminUser._id);
    return this.success(stats);
});
```

**Explanation:** The authentication system automatically validates requests and populates the `this.user` context. Custom authentication methods can be added to support different authentication schemes like API keys, OAuth tokens, or custom headers.

### 2. Permission System

**Code Example:**
```typescript
// Checks permissions for the current user
const hasPermission = await checkPermissionsForInvocation(
    this.userId,
    ['manage-users', 'view-user-administration'],
    this.connection
);

if (!hasPermission) {
    return this.forbidden('Insufficient permissions');
}

// Alternative: Use the permissions option for automatic checking
api.get('/users', {
    authRequired: true,
    permissions: ['view-user-administration'],
}, async function() {
    // Permission check happens automatically
    const users = await Users.find({}).toArray();
    return this.success(users);
});
```

**Explanation:** The permission system integrates with Rocket.Chat's role-based access control. It automatically checks if the authenticated user has the required permissions before executing the endpoint logic.

## Request/Response Handling

### 1. Parameter Parsing

**Code Example:**
```typescript
// Accessing different types of parameters
api.get('/search/:type', {
    authRequired: true,
}, async function() {
    // URL parameters (e.g., /search/users -> type = "users")
    const type = this.urlParams.type;
    
    // Query parameters (e.g., /search/users?q=john&limit=10)
    const query = this.queryParams.q;
    const limit = parseInt(this.queryParams.limit) || 10;
    
    // Body parameters (for POST/PUT requests)
    const bodyData = this.bodyParams;
    
    // Request metadata
    const ipAddress = this.requestIp;
    const userAgent = this.request.headers.get('User-Agent');
    
    // Perform search based on parameters
    const results = await performSearch(type, query, limit);
    return this.success(results);
});
```

**Explanation:** The API system automatically parses and provides access to different types of request parameters. URL parameters are extracted from the route path, query parameters from the URL query string, and body parameters from the request body.

### 2. Response Handling

**Code Example:**
```typescript
// Different response types
api.get('/users/:id', {
    authRequired: true,
}, async function() {
    const userId = this.urlParams.id;
    const user = await Users.findOneById(userId);
    
    if (!user) {
        return this.notFound('User not found');
    }
    
    if (!this.user.hasPermission('view-user-administration')) {
        return this.forbidden('Access denied');
    }
    
    // Success responses
    return this.success(user);                    // 200 OK
    return this.success(user, 201);              // 201 Created
    return this.redirect(302, '/users');         // 302 Redirect
    
    // Error responses
    return this.failure('Operation failed', 'validation-error');
    return this.unauthorized('Invalid credentials');
    return this.tooManyRequests('Rate limit exceeded');
});
```

**Explanation:** The API system provides standardized response methods for different HTTP status codes and scenarios. This ensures consistent API responses and proper HTTP semantics.

## Rate Limiting

### 1. Built-in Rate Limiting

**Code Example:**
```typescript
// Enables rate limiting for specific routes
api.post('/messages', {
    authRequired: true,
    rateLimiterOptions: {
        numRequestsAllowed: 5,        // 5 requests allowed
        intervalTimeInMS: 60000,      // per minute
    },
}, async function() {
    const message = this.bodyParams;
    const result = await Messages.create(message);
    return this.success(result);
});

// Global rate limiting for all routes
api.addRoute(['/api/v1/*'], {
    authRequired: false,
    rateLimiterOptions: {
        numRequestsAllowed: 100,
        intervalTimeInMS: 60000,
    },
});
```

**Explanation:** Rate limiting prevents API abuse by restricting the number of requests a client can make within a specified time window. The system tracks requests by IP address and user ID, providing both global and per-route rate limiting options.

### 2. Custom Rate Limiting

**Code Example:**
```typescript
// Custom rate limiting based on user roles
api.post('/admin/actions', {
    authRequired: true,
    permissions: ['admin'],
    rateLimiterOptions: {
        numRequestsAllowed: 50,       // Higher limit for admins
        intervalTimeInMS: 60000,
    },
}, async function() {
    // Admin action logic
});

// Dynamic rate limiting based on user status
api.post('/messages', {
    authRequired: true,
}, async function() {
    // Custom rate limiting logic
    const user = this.user;
    const isPremium = user.roles.includes('premium');
    
    const rateLimit = isPremium ? 20 : 5; // Premium users get higher limits
    
    // Apply custom rate limiting
    await this.enforceRateLimit({
        userId: user._id,
        numRequestsAllowed: rateLimit,
        intervalTimeInMS: 60000,
    });
    
    // Continue with message creation
    const result = await Messages.create(this.bodyParams);
    return this.success(result);
});
```

**Explanation:** Custom rate limiting allows for sophisticated control over API usage patterns. Different user roles can have different rate limits, and the system can dynamically adjust limits based on user behavior or system conditions.

## Validation and Error Handling

### 1. Request Validation

**Code Example:**
```typescript
// JSON schema validation for request parameters
const userSchema = {
    type: 'object',
    properties: {
        username: { type: 'string', minLength: 3, maxLength: 20 },
        email: { type: 'string', format: 'email' },
        password: { type: 'string', minLength: 8 },
    },
    required: ['username', 'email', 'password'],
};

api.post('/users', {
    authRequired: true,
    permissions: ['create-user'],
    validateParams: userSchema,
}, async function() {
    // Parameters are automatically validated against the schema
    const userData = this.bodyParams;
    
    // If validation fails, an error is automatically thrown
    const newUser = await Users.create(userData);
    return this.success(newUser, 201);
});
```

**Explanation:** The validation system uses JSON Schema to automatically validate request parameters. If validation fails, the system returns a proper error response without executing the endpoint logic.

### 2. Error Handling

**Code Example:**
```typescript
// Comprehensive error handling
api.get('/users/:id', {
    authRequired: true,
}, async function() {
    try {
        const userId = this.urlParams.id;
        
        // Validate user ID format
        if (!isValidObjectId(userId)) {
            return this.failure('Invalid user ID format', 'validation-error');
        }
        
        const user = await Users.findOneById(userId);
        
        if (!user) {
            return this.notFound('User not found');
        }
        
        // Check if user has access to this data
        if (!this.user.hasPermission('view-user-administration') && 
            this.user._id !== userId) {
            return this.forbidden('Access denied');
        }
        
        return this.success(user);
        
    } catch (error) {
        // Log the error for debugging
        console.error('Error fetching user:', error);
        
        // Return appropriate error response
        if (error.code === 'DB_ERROR') {
            return this.internalError('Database error occurred');
        }
        
        return this.failure('An unexpected error occurred', 'internal-error');
    }
});
```

**Explanation:** The error handling system provides structured error responses with appropriate HTTP status codes. It automatically handles common error scenarios and provides hooks for custom error handling logic.

## API Versioning

### 1. Version Management

**Code Example:**
```typescript
// Creates API instance with specific version
const apiV1 = new APIClass({
    useDefaultAuth: true,
    version: 'v1',
    apiPath: '/api/v1',
});

// Creates API instance with different version
const apiV2 = new APIClass({
    useDefaultAuth: true,
    version: 'v2',
    apiPath: '/api/v2',
});

// Register routes for specific versions
apiV1.get('/users', { authRequired: true }, async function() {
    // V1 implementation
    const users = await Users.find({}).toArray();
    return this.success(users);
});

apiV2.get('/users', { authRequired: true }, async function() {
    // V2 implementation with enhanced features
    const users = await Users.find({}).toArray();
    const enhancedUsers = users.map(user => ({
        ...user,
        lastSeen: user.lastLogin,
        status: user.statusConnection,
    }));
    return this.success(enhancedUsers);
});
```

**Explanation:** API versioning allows for maintaining backward compatibility while introducing new features. Each version can have different implementations, response formats, and validation rules.

### 2. Version-Specific Features

**Code Example:**
```typescript
// V1 API with basic functionality
const apiV1 = new APIClass({
    useDefaultAuth: true,
    version: 'v1',
    apiPath: '/api/v1',
});

// V2 API with enhanced features
const apiV2 = new APIClass({
    useDefaultAuth: true,
    version: 'v2',
    apiPath: '/api/v2',
    enableCors: true,           // Enable CORS for V2
});

// V3 API with breaking changes
const apiV3 = new APIClass({
    useDefaultAuth: true,
    version: 'v3',
    apiPath: '/api/v3',
    enableCors: true,
    // V3 specific configurations
});
```

**Explanation:** Different API versions can have different configurations and capabilities. This allows for gradual feature rollout and maintaining compatibility with existing clients.

## Middleware System

### 1. Built-in Middleware

**Code Example:**
```typescript
// Authentication middleware
api.addAuthMethod(async function(request: Request): Promise<IUser | null> {
    const token = request.headers.get('Authorization')?.replace('Bearer ', '');
    if (!token) {
        return null;
    }
    
    try {
        const user = await validateToken(token);
        return user;
    } catch (error) {
        return null;
    }
});

// Custom middleware for logging
api.addRoute(['/api/*'], {
    authRequired: false,
}, async function() {
    // Log all API requests
    console.log(`${new Date().toISOString()} - ${this.request.method} ${this.path}`);
    
    // Continue with normal processing
    return this.success({ message: 'Request logged' });
});
```

**Explanation:** The middleware system allows for custom request processing logic. Middleware can be applied globally or to specific route patterns, enabling features like logging, monitoring, and custom authentication.

### 2. Custom Middleware

**Code Example:**
```typescript
// Request transformation middleware
api.addRoute(['/api/*'], {
    authRequired: false,
}, async function() {
    // Transform request headers
    const userAgent = this.request.headers.get('User-Agent');
    if (userAgent && userAgent.includes('Mobile')) {
        // Add mobile-specific headers
        this.request.headers.set('X-Client-Type', 'mobile');
    }
    
    // Continue with normal processing
    return this.success({ message: 'Request transformed' });
});

// Response modification middleware
api.addRoute(['/api/*'], {
    authRequired: false,
}, async function() {
    // Add response headers
    this.response.headers.set('X-API-Version', '1.0.0');
    this.response.headers.set('X-Response-Time', Date.now().toString());
    
    // Continue with normal processing
    return this.success({ message: 'Response modified' });
});
```

**Explanation:** Custom middleware enables sophisticated request and response processing. It can modify headers, transform data, add logging, or implement custom business logic.

## Testing and Development

### 1. Testing API Endpoints

**Code Example:**
```typescript
// Test file for API endpoints
describe('Users API', () => {
    it('should create a new user', async () => {
        const response = await api.post('/users', {
            authRequired: true,
            permissions: ['create-user'],
        }, async function() {
            const userData = this.bodyParams;
            const newUser = await Users.create(userData);
            return this.success(newUser, 201);
        });
        
        expect(response.statusCode).toBe(201);
        expect(response.body.success).toBe(true);
    });
    
    it('should handle validation errors', async () => {
        const response = await api.post('/users', {
            authRequired: true,
            validateParams: userSchema,
        }, async function() {
            // This should trigger validation error
            return this.success({});
        });
        
        expect(response.statusCode).toBe(400);
        expect(response.body.success).toBe(false);
    });
});
```

**Explanation:** The API system is designed to be easily testable. Endpoints can be tested in isolation, and the testing framework provides utilities for mocking requests and validating responses.

### 2. Development Tools

**Code Example:**
```typescript
// Development mode with enhanced logging
if (process.env.NODE_ENV === 'development') {
    api.addRoute(['/api/*'], {
        authRequired: false,
    }, async function() {
        // Enhanced logging for development
        console.log('API Request:', {
            method: this.request.method,
            path: this.path,
            params: this.urlParams,
            query: this.queryParams,
            body: this.bodyParams,
            user: this.user?._id,
            timestamp: new Date().toISOString(),
        });
        
        // Continue with normal processing
        return this.success({ message: 'Development mode enabled' });
    });
}
```

**Explanation:** Development tools provide enhanced debugging and monitoring capabilities. They can include detailed logging, request/response inspection, and performance monitoring.

## Best Practices

### 1. API Design

- Use consistent naming conventions for endpoints
- Implement proper HTTP status codes
- Provide comprehensive error messages
- Use pagination for large data sets
- Implement proper caching headers

### 2. Security

- Always validate input parameters
- Implement proper rate limiting
- Use HTTPS in production
- Validate authentication tokens
- Implement proper CORS policies

### 3. Performance

- Use database indexes for queries
- Implement response caching
- Optimize database queries
- Use connection pooling
- Monitor API response times

### 4. Documentation

- Document all endpoints with examples
- Provide clear error code documentation
- Include authentication requirements
- Document rate limiting policies
- Provide SDK examples

## Troubleshooting

### Common Issues

1. **Authentication Failures**
   - Check token validity and expiration
   - Verify user permissions
   - Check authentication method configuration

2. **Rate Limiting Issues**
   - Review rate limiting configuration
   - Check for multiple client instances
   - Verify rate limiting keys

3. **Validation Errors**
   - Check request parameter format
   - Verify JSON schema definitions
   - Review required field specifications

4. **Performance Issues**
   - Monitor database query performance
   - Check for N+1 query problems
   - Review caching implementation

## Future Enhancements

- GraphQL support
- WebSocket API endpoints
- Enhanced caching strategies
- API analytics and monitoring
- Automated API documentation generation
- API versioning automation
- Enhanced security features
- Performance optimization tools 