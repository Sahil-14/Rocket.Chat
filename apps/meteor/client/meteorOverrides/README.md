# Meteor Overrides Module Documentation

## Overview
The `meteorOverrides` folder contains customizations and overrides for Meteor framework functionality within Rocket.Chat's client-side application. This module provides enhanced functionality, performance optimizations, and custom implementations that extend or replace default Meteor behaviors.

## Role and Purpose
- **Primary Role**: Overrides and enhances default Meteor framework functionality
- **Purpose**: Provides custom implementations for improved performance and functionality
- **Integration**: Works at the framework level to modify core Meteor behaviors

## Folder Structure

```
meteorOverrides/
├── login/
├── ddpOverREST.ts
├── index.ts
├── oauthRedirectUri.ts
├── totpOnCall.ts
├── unstoreLoginToken.ts
└── userAndUsers.ts
```

## Key Components

### 1. DDP Over REST (`ddpOverREST.ts`)
**Purpose**: Replaces DDP (Distributed Data Protocol) with REST API calls for better performance

**Key Features**:
- **Performance Optimization**: Uses REST instead of DDP for method calls
- **Reduced Latency**: Faster response times for API calls
- **Better Caching**: Improved caching capabilities with REST
- **Error Handling**: Enhanced error handling for API calls

**Implementation**:
```typescript
const withDDPOverREST = (_send) => {
  return function _sendOverREST(this, message, ...args) {
    if (shouldBypass(message)) {
      return _send.call(this, message, ...args);
    }
    
    const endpoint = Tracker.nonreactive(() => 
      (!Meteor.userId() ? 'method.callAnon' : 'method.call')
    );
    
    return sdk.rest.post(`/v1/${endpoint}/${method}`, restParams);
  };
};
```

### 2. OAuth Redirect URI (`oauthRedirectUri.ts`)
**Purpose**: Customizes OAuth redirect URI handling for authentication

**Features**:
- **Custom Redirect Handling**: Custom OAuth redirect logic
- **Security Enhancements**: Enhanced security for OAuth flows
- **URI Validation**: Validates OAuth redirect URIs
- **Error Recovery**: Handles OAuth redirect errors

### 3. TOTP On Call (`totpOnCall.ts`)
**Purpose**: Implements Time-based One-Time Password (TOTP) functionality

**Features**:
- **Two-Factor Authentication**: TOTP-based 2FA implementation
- **Security Enhancement**: Additional security layer for sensitive operations
- **Custom TOTP Logic**: Custom TOTP generation and validation
- **Integration**: Seamless integration with authentication flow

### 4. Unstore Login Token (`unstoreLoginToken.ts`)
**Purpose**: Custom login token management and cleanup

**Features**:
- **Token Cleanup**: Proper cleanup of login tokens
- **Security**: Secure token management
- **Custom Logic**: Custom token storage/removal logic
- **Memory Management**: Prevents token memory leaks

### 5. User and Users (`userAndUsers.ts`)
**Purpose**: Overrides user-related Meteor functionality

**Features**:
- **User Data Management**: Custom user data handling
- **Performance Optimization**: Optimized user data operations
- **Custom User Logic**: Extended user functionality
- **Data Synchronization**: Enhanced user data sync

### 6. Login Overrides (`login/`)
**Purpose**: Custom login functionality and authentication overrides

**Features**:
- **Custom Authentication**: Enhanced authentication logic
- **Login Flow**: Custom login flow implementation
- **Error Handling**: Improved login error handling
- **Security**: Enhanced login security measures

## Core Functionality

### Performance Optimization
- **DDP Replacement**: Replace DDP with REST for better performance
- **Caching**: Improved caching mechanisms
- **Request Optimization**: Optimized API requests
- **Memory Management**: Better memory usage patterns

### Authentication Enhancement
- **Custom OAuth**: Enhanced OAuth implementation
- **TOTP Integration**: Two-factor authentication support
- **Token Management**: Improved token handling
- **Security**: Enhanced authentication security

### Framework Customization
- **Meteor Overrides**: Custom Meteor functionality
- **API Enhancements**: Enhanced API capabilities
- **Error Handling**: Improved error handling
- **Data Management**: Better data management patterns

## Technical Implementation

### Override Pattern
```typescript
// Example override pattern
const originalMethod = Meteor.originalMethod;
Meteor.originalMethod = function customMethod(...args) {
  // Custom logic before
  const result = originalMethod.apply(this, args);
  // Custom logic after
  return result;
};
```

### REST Over DDP
```typescript
// Replace DDP calls with REST
const methodCall = (method, ...params) => {
  if (useREST) {
    return sdk.rest.post(`/v1/method.call/${method}`, { params });
  }
  return Meteor.call(method, ...params);
};
```

### Integration Points
- **Meteor Core**: Direct integration with Meteor framework
- **Authentication System**: Integration with auth system
- **API Layer**: Integration with REST API
- **WebSocket Layer**: Integration with WebSocket communication

## Usage Examples

### Using DDP Over REST
```typescript
import './meteorOverrides/ddpOverREST';

// Now all Meteor.call() will use REST instead of DDP
const result = await Meteor.call('sendMessage', messageData);
```

### Custom Authentication
```typescript
import { customLoginHandler } from './meteorOverrides/login';

const handleLogin = async (credentials) => {
  try {
    const result = await customLoginHandler(credentials);
    return result;
  } catch (error) {
    console.error('Login failed:', error);
  }
};
```

### TOTP Integration
```typescript
import { verifyTOTP } from './meteorOverrides/totpOnCall';

const handleTOTPVerification = async (token) => {
  const isValid = await verifyTOTP(token);
  if (isValid) {
    // Proceed with authenticated action
  }
};
```

## Dependencies
- `@rocket.chat/core-typings`: Type definitions
- `meteor/meteor`: Meteor framework
- `meteor/accounts-base`: Meteor accounts system
- `@rocket.chat/ddp-client`: DDP client utilities

## Error Handling
- **Framework Errors**: Handle Meteor framework errors
- **API Errors**: Handle REST API errors
- **Authentication Errors**: Handle authentication failures
- **Network Errors**: Handle network connectivity issues

## Security Considerations
- **Token Security**: Secure token management
- **Authentication Security**: Enhanced authentication security
- **API Security**: Secure API communications
- **Data Protection**: Protected user data handling

## Performance Considerations
- **REST Optimization**: Optimized REST API usage
- **Memory Management**: Efficient memory usage
- **Caching**: Improved caching strategies
- **Request Batching**: Batched API requests

## Future Enhancements
- **Advanced Caching**: More sophisticated caching mechanisms
- **GraphQL Integration**: GraphQL support for data fetching
- **WebSocket Optimization**: Enhanced WebSocket performance
- **Progressive Loading**: Progressive data loading strategies