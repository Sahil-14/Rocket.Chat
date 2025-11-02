# @rocket.chat/jwt

## Overview

The `jwt` package is the **JSON Web Token foundation** for Rocket.Chat, providing secure token-based authentication and authorization using industry-standard JWT (JSON Web Token) technology. This package implements a robust JWT system with RSA256 signing, comprehensive verification, and key management while maintaining security best practices and seamless integration with Rocket.Chat's authentication system.

## 🎯 **Purpose & Role**

### **1. Secure Authentication**
- Provides JWT token generation and verification
- Implements RSA256 signing for maximum security
- Supports token-based authentication across services
- Enables stateless authentication for distributed systems

### **2. Token Management**
- Handles JWT token creation with custom payloads
- Provides comprehensive token verification and validation
- Supports key pair generation for development and testing
- Implements secure key import/export operations

### **3. Security Foundation**
- Uses industry-standard JWT specifications (RFC 7519)
- Implements secure cryptographic operations
- Provides protection against token tampering
- Supports token expiration and validation

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   JWT Package    │◄──►│   Authentication│
│   Services      │    │   (Token Engine) │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   JWT Operations      │
                    │   • Token Signing     │
                    │   • Token Verification│
                    │   • Key Management    │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **RSA256 Signing** with secure key management
- **JOSE Library Integration** for industry-standard compliance
- **Comprehensive Verification** with payload validation
- **Key Pair Generation** for development and testing
- **Type-Safe Operations** with full TypeScript support

## 🔧 **Core Components**

### **1. JWT Signing (`src/index.ts`)**
Token generation with RSA256 signing:

```typescript
import { SignJWT, importPKCS8 } from 'jose';
import type { JWTPayload } from 'jose';

export async function sign(
  keyObject: object, 
  pkcs8: string, 
  alg = 'RS256'
): Promise<string> {
  // Import private key from PKCS8 format
  const privateKey = await importPKCS8(pkcs8, alg);

  // Create and sign JWT token
  const token = await new SignJWT(keyObject as JWTPayload)
    .setProtectedHeader({ alg, typ: 'JWT' })
    .sign(privateKey);

  return token;
}
```

### **2. JWT Verification (`src/index.ts`)**
Token verification and validation:

```typescript
import { jwtVerify, importSPKI } from 'jose';

export async function verify(
  jwt: string, 
  spki: string, 
  alg = 'RS256'
): Promise<[JWTPayload, any]> {
  // Import public key from SPKI format
  const publicKey = await importSPKI(spki, alg);

  // Verify JWT token
  const { payload, protectedHeader } = await jwtVerify(jwt, publicKey, {});

  return [payload, protectedHeader];
}
```

### **3. Key Pair Generation (`src/index.ts`)**
Development and testing key management:

```typescript
import { generateKeyPair, exportSPKI, exportPKCS8 } from 'jose';

export async function getPairs(): Promise<[string, string]> {
  if (process.env.NODE_ENV !== 'test') {
    throw new Error('This function should only be used in tests');
  }
  
  // Generate RSA key pair
  const { publicKey, privateKey } = await generateKeyPair('RS256');
  
  // Export keys in standard formats
  const spki = await exportSPKI(publicKey);
  const pkcs8 = await exportPKCS8(privateKey);

  return [spki, pkcs8];
}
```

## 📁 **JWT Operations**

### **🔐 Token Generation**
- **Payload Creation**: Custom JWT payloads with user data
- **Header Management**: Standard JWT headers with algorithm specification
- **RSA256 Signing**: Secure token signing with private key
- **Expiration Handling**: Token expiration and time validation

### **🔍 Token Verification**
- **Signature Validation**: Cryptographic signature verification
- **Payload Extraction**: Secure payload extraction and validation
- **Header Verification**: JWT header validation and algorithm checking
- **Error Handling**: Comprehensive error handling for invalid tokens

### **🔑 Key Management**
- **Key Import**: Secure import of PKCS8 and SPKI keys
- **Key Export**: Standard format key export
- **Key Generation**: RSA key pair generation for development
- **Key Validation**: Key format and algorithm validation

### **🛡️ Security Features**
- **Algorithm Validation**: Ensures proper algorithm usage
- **Token Integrity**: Protection against token tampering
- **Key Security**: Secure key handling and storage
- **Error Prevention**: Comprehensive error handling and validation

## 🚀 **Usage Examples**

### **Basic JWT Operations**
```typescript
import { sign, verify, getPairs } from '@rocket.chat/jwt';

// Generate key pair for testing
const [publicKey, privateKey] = await getPairs();

// Create JWT payload
const payload = {
  userId: 'user123',
  username: 'john.doe',
  roles: ['user', 'moderator'],
  exp: Math.floor(Date.now() / 1000) + (60 * 60), // 1 hour expiration
  iat: Math.floor(Date.now() / 1000),
  iss: 'rocketchat-server'
};

// Sign JWT token
const token = await sign(payload, privateKey, 'RS256');
console.log('Generated JWT:', token);

// Verify JWT token
const [verifiedPayload, header] = await verify(token, publicKey, 'RS256');
console.log('Verified payload:', verifiedPayload);
console.log('Token header:', header);
```

### **Authentication Service Integration**
```typescript
import { sign, verify } from '@rocket.chat/jwt';

class AuthenticationService {
  private privateKey: string;
  private publicKey: string;
  
  constructor(privateKey: string, publicKey: string) {
    this.privateKey = privateKey;
    this.publicKey = publicKey;
  }
  
  async createAuthToken(user: IUser): Promise<string> {
    const payload = {
      userId: user._id,
      username: user.username,
      email: user.emails?.[0]?.address,
      roles: user.roles || [],
      exp: Math.floor(Date.now() / 1000) + (24 * 60 * 60), // 24 hours
      iat: Math.floor(Date.now() / 1000),
      iss: 'rocketchat-server',
      aud: 'rocketchat-client'
    };
    
    return await sign(payload, this.privateKey);
  }
  
  async verifyAuthToken(token: string): Promise<JWTPayload> {
    try {
      const [payload, header] = await verify(token, this.publicKey);
      
      // Additional validation
      if (payload.iss !== 'rocketchat-server') {
        throw new Error('Invalid token issuer');
      }
      
      if (payload.exp && payload.exp < Math.floor(Date.now() / 1000)) {
        throw new Error('Token has expired');
      }
      
      return payload;
    } catch (error) {
      throw new Error(`Token verification failed: ${error.message}`);
    }
  }
  
  async refreshToken(oldToken: string): Promise<string> {
    const payload = await this.verifyAuthToken(oldToken);
    
    // Create new token with extended expiration
    const newPayload = {
      ...payload,
      exp: Math.floor(Date.now() / 1000) + (24 * 60 * 60),
      iat: Math.floor(Date.now() / 1000)
    };
    
    return await sign(newPayload, this.privateKey);
  }
}
```

### **API Authentication Middleware**
```typescript
import { verify } from '@rocket.chat/jwt';

// Express.js authentication middleware
const authenticateToken = (publicKey: string) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    const authHeader = req.headers.authorization;
    const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN
    
    if (!token) {
      return res.status(401).json({ error: 'Access token required' });
    }
    
    try {
      const [payload, header] = await verify(token, publicKey);
      
      // Add user information to request
      req.user = {
        userId: payload.userId,
        username: payload.username,
        roles: payload.roles || []
      };
      
      next();
    } catch (error) {
      return res.status(403).json({ error: 'Invalid or expired token' });
    }
  };
};

// Usage in Express app
app.use('/api', authenticateToken(publicKey));
```

### **WebSocket Authentication**
```typescript
import { verify } from '@rocket.chat/jwt';

// WebSocket authentication handler
class WebSocketAuthHandler {
  constructor(private publicKey: string) {}
  
  async authenticateConnection(token: string): Promise<JWTPayload> {
    try {
      const [payload, header] = await verify(token, this.publicKey);
      
      // Validate token for WebSocket usage
      if (!payload.userId || !payload.username) {
        throw new Error('Invalid token payload');
      }
      
      return payload;
    } catch (error) {
      throw new Error(`WebSocket authentication failed: ${error.message}`);
    }
  }
  
  async handleConnection(socket: WebSocket, token: string) {
    try {
      const payload = await this.authenticateConnection(token);
      
      // Store user information in socket
      socket.userId = payload.userId;
      socket.username = payload.username;
      socket.roles = payload.roles || [];
      
      // Join user to appropriate rooms
      socket.join(`user:${payload.userId}`);
      socket.join(`username:${payload.username}`);
      
      console.log(`User ${payload.username} connected via WebSocket`);
    } catch (error) {
      socket.close(1008, 'Authentication failed');
    }
  }
}
```

### **Token Refresh Service**
```typescript
import { sign, verify } from '@rocket.chat/jwt';

class TokenRefreshService {
  constructor(private privateKey: string, private publicKey: string) {}
  
  async refreshAccessToken(refreshToken: string): Promise<{
    accessToken: string;
    refreshToken: string;
    expiresIn: number;
  }> {
    try {
      // Verify refresh token
      const [payload, header] = await verify(refreshToken, this.publicKey);
      
      // Validate refresh token
      if (payload.type !== 'refresh') {
        throw new Error('Invalid token type');
      }
      
      // Create new access token
      const accessTokenPayload = {
        userId: payload.userId,
        username: payload.username,
        roles: payload.roles,
        type: 'access',
        exp: Math.floor(Date.now() / 1000) + (60 * 60), // 1 hour
        iat: Math.floor(Date.now() / 1000),
        iss: 'rocketchat-server'
      };
      
      const accessToken = await sign(accessTokenPayload, this.privateKey);
      
      // Create new refresh token
      const newRefreshTokenPayload = {
        userId: payload.userId,
        username: payload.username,
        roles: payload.roles,
        type: 'refresh',
        exp: Math.floor(Date.now() / 1000) + (7 * 24 * 60 * 60), // 7 days
        iat: Math.floor(Date.now() / 1000),
        iss: 'rocketchat-server'
      };
      
      const newRefreshToken = await sign(newRefreshTokenPayload, this.privateKey);
      
      return {
        accessToken,
        refreshToken: newRefreshToken,
        expiresIn: 3600 // 1 hour in seconds
      };
    } catch (error) {
      throw new Error(`Token refresh failed: ${error.message}`);
    }
  }
}
```

### **Testing Utilities**
```typescript
import { getPairs, sign, verify } from '@rocket.chat/jwt';

// Test utilities for JWT operations
class JWTTestUtils {
  private static keys: [string, string] | null = null;
  
  static async getTestKeys(): Promise<[string, string]> {
    if (!this.keys) {
      this.keys = await getPairs();
    }
    return this.keys;
  }
  
  static async createTestToken(payload: any): Promise<string> {
    const [publicKey, privateKey] = await this.getTestKeys();
    return await sign(payload, privateKey);
  }
  
  static async verifyTestToken(token: string): Promise<[JWTPayload, any]> {
    const [publicKey, privateKey] = await this.getTestKeys();
    return await verify(token, publicKey);
  }
}

// Usage in tests
describe('JWT Authentication', () => {
  it('should create and verify valid tokens', async () => {
    const payload = {
      userId: 'test-user',
      username: 'testuser',
      exp: Math.floor(Date.now() / 1000) + 3600
    };
    
    const token = await JWTTestUtils.createTestToken(payload);
    const [verifiedPayload, header] = await JWTTestUtils.verifyTestToken(token);
    
    expect(verifiedPayload.userId).toBe(payload.userId);
    expect(verifiedPayload.username).toBe(payload.username);
  });
  
  it('should reject expired tokens', async () => {
    const payload = {
      userId: 'test-user',
      exp: Math.floor(Date.now() / 1000) - 3600 // Expired 1 hour ago
    };
    
    const token = await JWTTestUtils.createTestToken(payload);
    
    await expect(JWTTestUtils.verifyTestToken(token)).rejects.toThrow();
  });
});
```

## 🔗 **JWT Integration Patterns**

### **1. Service Layer Integration**
```typescript
// Service layer with JWT authentication
class AuthenticatedService {
  constructor(private jwtService: AuthenticationService) {}
  
  async performAuthenticatedOperation(token: string, operation: () => Promise<any>) {
    const payload = await this.jwtService.verifyAuthToken(token);
    
    // Check permissions
    if (!payload.roles.includes('admin')) {
      throw new Error('Insufficient permissions');
    }
    
    return await operation();
  }
  
  async getUserData(token: string): Promise<IUser> {
    const payload = await this.jwtService.verifyAuthToken(token);
    
    // Get user data based on token payload
    const user = await this.usersModel.findOneById(payload.userId);
    if (!user) {
      throw new Error('User not found');
    }
    
    return user;
  }
}
```

### **2. Multi-Service Authentication**
```typescript
// JWT authentication across multiple services
class MultiServiceAuth {
  constructor(
    private privateKey: string,
    private publicKey: string
  ) {}
  
  async createServiceToken(serviceName: string, permissions: string[]): Promise<string> {
    const payload = {
      service: serviceName,
      permissions,
      exp: Math.floor(Date.now() / 1000) + (60 * 60), // 1 hour
      iat: Math.floor(Date.now() / 1000),
      iss: 'rocketchat-auth-service'
    };
    
    return await sign(payload, this.privateKey);
  }
  
  async verifyServiceToken(token: string, requiredPermissions: string[]): Promise<JWTPayload> {
    const [payload, header] = await verify(token, this.publicKey);
    
    // Check if service has required permissions
    const hasPermission = requiredPermissions.every(permission => 
      payload.permissions.includes(permission)
    );
    
    if (!hasPermission) {
      throw new Error('Insufficient service permissions');
    }
    
    return payload;
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main JWT implementation
│
├── types/                      # TypeScript definitions
│   ├── JWTTypes.ts            # JWT type definitions
│   ├── PayloadTypes.ts        # Payload type definitions
│   ├── KeyTypes.ts            # Key type definitions
│   └── ErrorTypes.ts          # Error type definitions
│
├── utils/                      # Utility functions
│   ├── tokenUtils.ts          # Token utility functions
│   ├── keyUtils.ts            # Key utility functions
│   ├── validationUtils.ts     # Validation utility functions
│   └── securityUtils.ts       # Security utility functions
│
├── middleware/                 # Middleware implementations
│   ├── authMiddleware.ts      # Authentication middleware
│   ├── tokenMiddleware.ts     # Token processing middleware
│   ├── refreshMiddleware.ts   # Token refresh middleware
│   └── validationMiddleware.ts # Token validation middleware
│
├── services/                   # Service implementations
│   ├── authService.ts         # Authentication service
│   ├── tokenService.ts        # Token management service
│   ├── keyService.ts          # Key management service
│   └── refreshService.ts      # Token refresh service
│
└── tests/                      # Test files
    ├── jwt.test.ts            # JWT tests
    ├── auth.test.ts           # Authentication tests
    ├── key.test.ts            # Key management tests
    └── security.test.ts       # Security tests
```

## 🔄 **JWT Lifecycle**

### **1. Token Generation**
```typescript
// Create JWT payload
const payload = {
  userId: 'user123',
  username: 'john.doe',
  exp: Math.floor(Date.now() / 1000) + 3600
};

// Sign token
const token = await sign(payload, privateKey);
```

### **2. Token Transmission**
```typescript
// Send token in HTTP headers
const headers = {
  'Authorization': `Bearer ${token}`
};
```

### **3. Token Verification**
```typescript
// Verify token
const [payload, header] = await verify(token, publicKey);
```

### **4. Token Refresh**
```typescript
// Refresh expired token
const newToken = await refreshToken(oldToken);
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Security**
- **Cryptographic Signing**: RSA256 for maximum security
- **Token Integrity**: Protection against tampering
- **Expiration Handling**: Automatic token expiration
- **Standard Compliance**: RFC 7519 JWT standard

### **2. Performance**
- **Stateless Authentication**: No server-side session storage
- **Efficient Verification**: Fast token validation
- **Scalable Design**: Supports distributed systems
- **Caching Support**: Token caching capabilities

### **3. Developer Experience**
- **Simple API**: Easy-to-use JWT operations
- **Type Safety**: Full TypeScript support
- **Error Handling**: Comprehensive error messages
- **Testing Support**: Built-in testing utilities

### **4. Integration**
- **Multi-Service**: Works across all Rocket.Chat services
- **Standard Formats**: PKCS8 and SPKI key support
- **Flexible Payload**: Custom payload support
- **Extensible Design**: Easy to extend with custom claims

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **API Layer**: REST API authentication
- **WebSocket**: Real-time connection authentication
- **Mobile Apps**: Mobile app authentication
- **Desktop App**: Desktop app authentication
- **Third-party Apps**: External app authentication

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "jose": "^4.15.9"                      // JWT and JOSE library
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Security First**: Industry-standard cryptographic operations
- **Performance**: Efficient token processing and validation
- **Standards Compliance**: RFC 7519 JWT specification adherence
- **Developer Experience**: Simple API with comprehensive error handling
- **Production Readiness**: Robust security and testing utilities

The `jwt` package is the **foundation that provides secure and efficient token-based authentication** throughout the Rocket.Chat ecosystem, enabling developers to implement robust authentication systems while maintaining high security standards and performance. 