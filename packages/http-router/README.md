# @rocket.chat/http-router

## Overview

The `http-router` package is a **type-safe HTTP routing solution** for Rocket.Chat that provides a modern, schema-validated API routing system. It bridges the gap between [Hono](https://hono.dev/) (a modern web framework) and Express.js, while adding comprehensive request/response validation and automatic OpenAPI documentation generation.

## Key Features

### 🔒 **Type Safety**
- Full TypeScript support with compile-time type checking
- Automatic inference of request/response types
- Type-safe route parameters, query strings, and request bodies

### ✅ **Schema Validation**
- Request validation using [AJV](https://ajv.js.org/) schemas
- Response validation in test/development environments
- Automatic error responses for invalid requests

### 📚 **Auto-Documentation**
- Automatic OpenAPI/Swagger documentation generation
- Route metadata collection for API documentation
- Tagged routes for organized documentation

### 🚀 **Modern Architecture**
- Built on top of Hono for performance and modern features
- Express.js compatibility through custom adapter
- Middleware support for cross-cutting concerns

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Express.js    │◄──►│  Hono Adapter    │◄──►│   Hono Router   │
│   Application   │    │  (Bridge)        │    │   (Modern)      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                ▲
                                │
                    ┌───────────────────────┐
                    │   AJV Validation      │
                    │   • Query params      │
                    │   • Request body      │
                    │   • Response schema   │
                    └───────────────────────┘
```

## Core Components

### 1. Router Class (`src/Router.ts`)
The main routing class that provides:

- **HTTP Methods**: `get()`, `post()`, `put()`, `delete()`
- **Parameter Parsing**: Query strings, request bodies, URL parameters
- **Validation**: Schema-based validation for requests and responses
- **Middleware Support**: Express-style middleware integration
- **Type Registry**: Automatic collection of route metadata

### 2. Type Definitions (`src/definition.ts`)
Comprehensive TypeScript definitions including:

- **HTTP Status Codes**: Categorized by type (success, redirect, auth, error)
- **Request/Response Types**: Fully typed interfaces
- **Route Options**: Configuration for validation, authentication, licensing

### 3. Express Adapter (`src/middlewares/honoAdapterForExpress.ts`)
A bridge that enables Hono routes to work seamlessly with Express.js:

- Converts Express requests to Hono format
- Handles different content types (JSON, form data, streams)
- Maintains compatibility with existing Express middleware

## Usage Example

```typescript
import { Router } from '@rocket.chat/http-router';

// Create a typed router with base path
const router = new Router('/api/v1');

// Define a GET endpoint with validation
router.get('users/:id', {
  // Query parameter validation
  query: ajvQueryValidator,
  
  // Response schema validation
  response: {
    200: ajvSuccessValidator,
    404: ajvErrorValidator
  },
  
  // Route metadata
  tags: ['users'],
  authRequired: true
}, async (c) => {
  // Type-safe context with validated params
  const userId = c.req.param('id');
  const queryParams = c.get('queryParams');
  
  // Return typed response
  return {
    statusCode: 200,
    body: { user: await findUser(userId) }
  };
});

// Use with Express app
app.use(router.router);
```

## Integration in Rocket.Chat

The http-router package serves as the foundation for Rocket.Chat's API infrastructure:

### 🌐 **REST API**
- All REST endpoints use this router for consistency
- Automatic validation ensures data integrity
- Type safety reduces runtime errors

### 🔌 **Microservices**
- Individual services can create their own typed routers
- Easy integration with the main Express application
- Consistent error handling across services

### 📖 **API Documentation**
- Route metadata is automatically collected
- OpenAPI documentation generation
- Consistent API structure documentation

## Benefits for Rocket.Chat

1. **Developer Experience**: Type safety and auto-completion
2. **Reliability**: Schema validation prevents invalid data
3. **Performance**: Hono's efficient routing under the hood
4. **Maintainability**: Clear separation of concerns
5. **Documentation**: Automatic API documentation generation
6. **Testing**: Built-in response validation in test environments

## File Structure

```
src/
├── index.ts                 # Main exports
├── Router.ts               # Core Router class
├── definition.ts           # TypeScript type definitions
└── middlewares/
    └── honoAdapterForExpress.ts  # Express<->Hono bridge
```

## Dependencies

- **hono**: Modern web framework for routing
- **express**: Traditional web framework integration
- **ajv**: JSON schema validation
- **qs**: Query string parsing (Express compatibility)

This package represents Rocket.Chat's modern approach to API development, combining the best of both traditional Express.js ecosystem and modern web framework innovations.
