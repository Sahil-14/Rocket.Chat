# OAuth2 Server Directory Documentation

## 🔐 OAuth2 Server Implementation Overview

The `oauth2-server/` directory contains the **OAuth2 server implementation** for Rocket.Chat. This provides OAuth2 authentication and authorization services, including token management, client management, and OAuth2 flows.

## 📁 OAuth2 Server Directory Structure

```
oauth2-server/
├── oauth.ts                        # 🔐 OAuth2 server implementation
└── model.ts                        # 📊 OAuth2 data models
```

## 🔧 Core OAuth2 Server Components Documentation

### **1. OAuth2 Server Implementation** (`oauth.ts`)
**Role**: OAuth2 server functionality
- **Functionality**: OAuth2 flows, token management, client management
- **Key Features**:
  - Authorization code flow
  - Client credentials flow
  - Token management
  - Client registration

#### **OAuth2 Server Implementation**
```typescript
// OAuth2 server implementation
import { OAuth2Server } from 'oauth2-server';
import { OAuth2Model } from './model';

class RocketChatOAuth2Server {
    private server: OAuth2Server;
    private model: OAuth2Model;
    
    constructor() {
        this.model = new OAuth2Model();
        this.initializeServer();
    }
    
    // Initialize OAuth2 server
    private initializeServer() {
        this.server = new OAuth2Server({
            model: this.model,
            accessTokenLifetime: 3600, // 1 hour
            allowBearerTokensInQueryString: false,
            allowExtendedTokenAttributes: true,
            requireClientAuthentication: {
                authorization_code: true,
                refresh_token: true
            }
        });
    }
    
    // Handle authorization request
    async handleAuthorization(req: any, res: any) {
        try {
            const request = new this.server.Request(req);
            const response = new this.server.Response(res);
            
            // Validate the request
            const client = await this.server.validateAuthorizationRequest(request, response);
            
            // Get user from session
            const user = await this.getUserFromSession(req);
            if (!user) {
                return res.redirect('/login');
            }
            
            // Generate authorization code
            const code = await this.server.authorize(request, response, {
                user,
                client
            });
            
            // Redirect to client with authorization code
            res.redirect(response.headers.location);
        } catch (error) {
            Logger.error('OAuth2 authorization failed:', error);
            res.status(400).json({ error: error.message });
        }
    }
    
    // Handle token request
    async handleToken(req: any, res: any) {
        try {
            const request = new this.server.Request(req);
            const response = new this.server.Response(res);
            
            // Generate access token
            const token = await this.server.token(request, response);
            
            res.json({
                access_token: token.accessToken,
                token_type: 'Bearer',
                expires_in: token.accessTokenExpiresAt,
                refresh_token: token.refreshToken,
                scope: token.scope
            });
        } catch (error) {
            Logger.error('OAuth2 token generation failed:', error);
            res.status(400).json({ error: error.message });
        }
    }
    
    // Handle token validation
    async validateToken(token: string) {
        try {
            const request = new this.server.Request({
                headers: { authorization: `Bearer ${token}` }
            });
            
            const response = new this.server.Response();
            
            // Validate token
            const accessToken = await this.server.authenticate(request, response);
            
            return {
                valid: true,
                user: accessToken.user,
                client: accessToken.client,
                scope: accessToken.scope
            };
        } catch (error) {
            Logger.error('OAuth2 token validation failed:', error);
            return { valid: false, error: error.message };
        }
    }
    
    // Register OAuth2 client
    async registerClient(clientData: any) {
        try {
            const client = await this.model.saveClient({
                id: Random.id(),
                clientId: clientData.clientId,
                clientSecret: clientData.clientSecret,
                redirectUris: clientData.redirectUris,
                grants: clientData.grants || ['authorization_code', 'refresh_token'],
                scope: clientData.scope || 'read write',
                userId: clientData.userId
            });
            
            Logger.info('OAuth2 client registered', { clientId: client.clientId });
            return client;
        } catch (error) {
            Logger.error('OAuth2 client registration failed:', error);
            throw error;
        }
    }
    
    // Get user from session
    private async getUserFromSession(req: any) {
        const sessionToken = req.headers.authorization?.replace('Bearer ', '');
        if (!sessionToken) return null;
        
        // Validate session token
        const session = await this.validateSessionToken(sessionToken);
        if (!session) return null;
        
        return await Users.findOne(session.userId);
    }
    
    // Validate session token
    private async validateSessionToken(token: string) {
        // Implement session token validation
        return await Sessions.findOne({ token });
    }
    
    // Get server instance
    getServer() {
        return this.server;
    }
}

// Export OAuth2 server instance
export const oauth2Server = new RocketChatOAuth2Server();
```

### **2. OAuth2 Data Models** (`model.ts`)
**Role**: OAuth2 data models and database operations
- **Functionality**: Client management, token storage, user management
- **Key Features**:
  - Client storage
  - Token management
  - User association
  - Scope management

#### **OAuth2 Data Models Implementation**
```typescript
// OAuth2 data models
class OAuth2Model {
    // Save OAuth2 client
    async saveClient(client: any) {
        const clientData = {
            _id: client.id,
            clientId: client.clientId,
            clientSecret: client.clientSecret,
            redirectUris: client.redirectUris,
            grants: client.grants,
            scope: client.scope,
            userId: client.userId,
            createdAt: new Date()
        };
        
        await OAuth2Clients.insert(clientData);
        return clientData;
    }
    
    // Get OAuth2 client
    async getClient(clientId: string, clientSecret?: string) {
        const query: any = { clientId };
        if (clientSecret) {
            query.clientSecret = clientSecret;
        }
        
        return await OAuth2Clients.findOne(query);
    }
    
    // Save access token
    async saveToken(token: any, client: any, user: any) {
        const tokenData = {
            _id: Random.id(),
            accessToken: token.accessToken,
            accessTokenExpiresAt: token.accessTokenExpiresAt,
            refreshToken: token.refreshToken,
            refreshTokenExpiresAt: token.refreshTokenExpiresAt,
            scope: token.scope,
            clientId: client.clientId,
            userId: user._id,
            createdAt: new Date()
        };
        
        await OAuth2Tokens.insert(tokenData);
        return tokenData;
    }
    
    // Get access token
    async getAccessToken(accessToken: string) {
        const token = await OAuth2Tokens.findOne({ accessToken });
        if (!token) return null;
        
        // Check if token is expired
        if (token.accessTokenExpiresAt < new Date()) {
            await this.revokeToken(accessToken);
            return null;
        }
        
        // Get associated client and user
        const client = await this.getClient(token.clientId);
        const user = await Users.findOne(token.userId);
        
        return {
            accessToken: token.accessToken,
            accessTokenExpiresAt: token.accessTokenExpiresAt,
            scope: token.scope,
            client,
            user
        };
    }
    
    // Get refresh token
    async getRefreshToken(refreshToken: string) {
        const token = await OAuth2Tokens.findOne({ refreshToken });
        if (!token) return null;
        
        // Check if token is expired
        if (token.refreshTokenExpiresAt < new Date()) {
            await this.revokeRefreshToken(refreshToken);
            return null;
        }
        
        // Get associated client and user
        const client = await this.getClient(token.clientId);
        const user = await Users.findOne(token.userId);
        
        return {
            refreshToken: token.refreshToken,
            refreshTokenExpiresAt: token.refreshTokenExpiresAt,
            scope: token.scope,
            client,
            user
        };
    }
    
    // Revoke access token
    async revokeToken(accessToken: string) {
        await OAuth2Tokens.remove({ accessToken });
    }
    
    // Revoke refresh token
    async revokeRefreshToken(refreshToken: string) {
        await OAuth2Tokens.remove({ refreshToken });
    }
    
    // Save authorization code
    async saveAuthorizationCode(code: any, client: any, user: any) {
        const codeData = {
            _id: Random.id(),
            authorizationCode: code.authorizationCode,
            expiresAt: code.expiresAt,
            redirectUri: code.redirectUri,
            scope: code.scope,
            clientId: client.clientId,
            userId: user._id,
            createdAt: new Date()
        };
        
        await OAuth2AuthorizationCodes.insert(codeData);
        return codeData;
    }
    
    // Get authorization code
    async getAuthorizationCode(authorizationCode: string) {
        const code = await OAuth2AuthorizationCodes.findOne({ authorizationCode });
        if (!code) return null;
        
        // Check if code is expired
        if (code.expiresAt < new Date()) {
            await this.revokeAuthorizationCode(authorizationCode);
            return null;
        }
        
        // Get associated client and user
        const client = await this.getClient(code.clientId);
        const user = await Users.findOne(code.userId);
        
        return {
            authorizationCode: code.authorizationCode,
            expiresAt: code.expiresAt,
            redirectUri: code.redirectUri,
            scope: code.scope,
            client,
            user
        };
    }
    
    // Revoke authorization code
    async revokeAuthorizationCode(authorizationCode: string) {
        await OAuth2AuthorizationCodes.remove({ authorizationCode });
    }
    
    // Validate scope
    async validateScope(user: any, client: any, scope: string) {
        // Check if user has required permissions
        const userPermissions = await this.getUserPermissions(user._id);
        const requiredPermissions = scope.split(' ');
        
        for (const permission of requiredPermissions) {
            if (!userPermissions.includes(permission)) {
                return false;
            }
        }
        
        return true;
    }
    
    // Get user permissions
    private async getUserPermissions(userId: string) {
        const user = await Users.findOne(userId);
        if (!user) return [];
        
        // Get user roles
        const roles = user.roles || [];
        const permissions = [];
        
        // Add role-based permissions
        for (const role of roles) {
            const rolePermissions = await this.getRolePermissions(role);
            permissions.push(...rolePermissions);
        }
        
        return [...new Set(permissions)]; // Remove duplicates
    }
    
    // Get role permissions
    private async getRolePermissions(role: string) {
        const rolePermissions = {
            admin: ['read', 'write', 'delete', 'manage'],
            moderator: ['read', 'write', 'moderate'],
            user: ['read', 'write'],
            guest: ['read']
        };
        
        return rolePermissions[role] || [];
    }
    
    // Generate client credentials
    generateClientCredentials() {
        return {
            clientId: Random.id(),
            clientSecret: Random.secret()
        };
    }
    
    // Validate redirect URI
    validateRedirectUri(clientId: string, redirectUri: string) {
        const client = await this.getClient(clientId);
        if (!client) return false;
        
        return client.redirectUris.includes(redirectUri);
    }
}

// Export OAuth2 model
export { OAuth2Model };
```

## 🔄 OAuth2 Flow Patterns

### **Authorization Code Flow Pattern**
```typescript
// Authorization code flow pattern
const authorizationCodeFlow = async (req: any, res: any) => {
    try {
        // 1. Validate client
        const client = await validateClient(req.query.client_id);
        if (!client) {
            return res.status(400).json({ error: 'Invalid client' });
        }
        
        // 2. Validate redirect URI
        if (!validateRedirectUri(client.clientId, req.query.redirect_uri)) {
            return res.status(400).json({ error: 'Invalid redirect URI' });
        }
        
        // 3. Get user from session
        const user = await getUserFromSession(req);
        if (!user) {
            return res.redirect('/login');
        }
        
        // 4. Validate scope
        const scope = req.query.scope || 'read write';
        if (!await validateScope(user, client, scope)) {
            return res.status(403).json({ error: 'Insufficient scope' });
        }
        
        // 5. Generate authorization code
        const code = await generateAuthorizationCode(user, client, scope);
        
        // 6. Redirect with authorization code
        const redirectUri = new URL(req.query.redirect_uri);
        redirectUri.searchParams.set('code', code);
        redirectUri.searchParams.set('state', req.query.state);
        
        res.redirect(redirectUri.toString());
    } catch (error) {
        Logger.error('Authorization code flow failed:', error);
        res.status(500).json({ error: 'Internal server error' });
    }
};
```

### **Token Exchange Flow Pattern**
```typescript
// Token exchange flow pattern
const tokenExchangeFlow = async (req: any, res: any) => {
    try {
        // 1. Validate grant type
        const grantType = req.body.grant_type;
        if (!['authorization_code', 'refresh_token', 'client_credentials'].includes(grantType)) {
            return res.status(400).json({ error: 'Unsupported grant type' });
        }
        
        // 2. Handle different grant types
        let token;
        switch (grantType) {
            case 'authorization_code':
                token = await handleAuthorizationCodeGrant(req);
                break;
            case 'refresh_token':
                token = await handleRefreshTokenGrant(req);
                break;
            case 'client_credentials':
                token = await handleClientCredentialsGrant(req);
                break;
        }
        
        // 3. Return token response
        res.json({
            access_token: token.accessToken,
            token_type: 'Bearer',
            expires_in: token.expiresIn,
            refresh_token: token.refreshToken,
            scope: token.scope
        });
    } catch (error) {
        Logger.error('Token exchange flow failed:', error);
        res.status(400).json({ error: error.message });
    }
};
```

## 🏗️ OAuth2 Architecture Patterns

### **OAuth2 Client Manager Pattern**
```typescript
// OAuth2 client manager pattern
class OAuth2ClientManager {
    // Register new client
    async registerClient(clientData: any) {
        // Validate client data
        const validation = this.validateClientData(clientData);
        if (!validation.valid) {
            throw new Error(validation.errors.join(', '));
        }
        
        // Generate client credentials
        const credentials = this.generateClientCredentials();
        
        // Create client
        const client = await this.createClient({
            ...clientData,
            ...credentials
        });
        
        return client;
    }
    
    // Validate client data
    private validateClientData(clientData: any) {
        const errors = [];
        
        if (!clientData.name) {
            errors.push('Client name is required');
        }
        
        if (!clientData.redirectUris || clientData.redirectUris.length === 0) {
            errors.push('At least one redirect URI is required');
        }
        
        if (!clientData.grants || clientData.grants.length === 0) {
            errors.push('At least one grant type is required');
        }
        
        return {
            valid: errors.length === 0,
            errors
        };
    }
    
    // Generate client credentials
    private generateClientCredentials() {
        return {
            clientId: Random.id(),
            clientSecret: Random.secret()
        };
    }
    
    // Create client
    private async createClient(clientData: any) {
        const client = {
            _id: Random.id(),
            name: clientData.name,
            clientId: clientData.clientId,
            clientSecret: clientData.clientSecret,
            redirectUris: clientData.redirectUris,
            grants: clientData.grants,
            scope: clientData.scope || 'read write',
            userId: clientData.userId,
            createdAt: new Date()
        };
        
        await OAuth2Clients.insert(client);
        return client;
    }
}
```

### **OAuth2 Token Manager Pattern**
```typescript
// OAuth2 token manager pattern
class OAuth2TokenManager {
    // Generate access token
    async generateAccessToken(client: any, user: any, scope: string) {
        const token = {
            accessToken: Random.id(),
            accessTokenExpiresAt: new Date(Date.now() + 3600 * 1000), // 1 hour
            refreshToken: Random.id(),
            refreshTokenExpiresAt: new Date(Date.now() + 30 * 24 * 3600 * 1000), // 30 days
            scope
        };
        
        await this.saveToken(token, client, user);
        return token;
    }
    
    // Validate access token
    async validateAccessToken(token: string) {
        const tokenData = await OAuth2Tokens.findOne({ accessToken: token });
        if (!tokenData) return null;
        
        // Check expiration
        if (tokenData.accessTokenExpiresAt < new Date()) {
            await this.revokeToken(token);
            return null;
        }
        
        return tokenData;
    }
    
    // Revoke token
    async revokeToken(accessToken: string) {
        await OAuth2Tokens.remove({ accessToken });
    }
    
    // Save token
    private async saveToken(token: any, client: any, user: any) {
        const tokenData = {
            _id: Random.id(),
            accessToken: token.accessToken,
            accessTokenExpiresAt: token.accessTokenExpiresAt,
            refreshToken: token.refreshToken,
            refreshTokenExpiresAt: token.refreshTokenExpiresAt,
            scope: token.scope,
            clientId: client.clientId,
            userId: user._id,
            createdAt: new Date()
        };
        
        await OAuth2Tokens.insert(tokenData);
    }
}
```

## 🔧 Development Guidelines

### **Creating OAuth2 Applications**
1. **Client Registration**:
   ```typescript
   // Register OAuth2 client
   const clientData = {
       name: 'My Application',
       redirectUris: ['https://myapp.com/callback'],
       grants: ['authorization_code', 'refresh_token'],
       scope: 'read write'
   };
   
   const client = await oauth2ClientManager.registerClient(clientData);
   ```

2. **Authorization Flow**:
   ```typescript
   // Handle authorization request
   app.get('/oauth/authorize', async (req, res) => {
       await oauth2Server.handleAuthorization(req, res);
   });
   
   // Handle token request
   app.post('/oauth/token', async (req, res) => {
       await oauth2Server.handleToken(req, res);
   });
   ```

### **OAuth2 Best Practices**
- **Security**: Always validate tokens and scopes
- **Token Expiration**: Set appropriate token expiration times
- **Scope Validation**: Validate user permissions for requested scopes
- **Error Handling**: Proper error handling for OAuth2 flows
- **Logging**: Log OAuth2 operations for security monitoring

## 📊 OAuth2 Performance & Monitoring

### **OAuth2 Performance Tracking**
```typescript
// OAuth2 performance monitoring
const oauth2Metrics = {
    totalClients: totalClients,
    activeTokens: activeTokens,
    authorizationRequests: authorizationRequests,
    tokenRequests: tokenRequests,
    errorRate: errorRate
};

// Log OAuth2 metrics
Logger.info('OAuth2 metrics', {
    metrics: oauth2Metrics
});
```

### **OAuth2 Security Monitoring**
```typescript
// OAuth2 security monitoring
const oauth2Security = {
    invalidTokens: invalidTokens,
    expiredTokens: expiredTokens,
    unauthorizedAccess: unauthorizedAccess,
    suspiciousActivity: suspiciousActivity
};
```

## 🔍 Debugging & Troubleshooting

### **OAuth2 Debugging**
```typescript
// Enable OAuth2 debugging
Logger.debug('OAuth2 operation', {
    operation,
    clientId,
    userId,
    scope,
    success
});
```

### **Common OAuth2 Issues**
1. **Invalid Client**: Check client registration and credentials
2. **Token Expiration**: Monitor token expiration and renewal
3. **Scope Issues**: Verify user permissions for requested scopes
4. **Redirect URI**: Validate redirect URI configuration
5. **Security Issues**: Monitor for unauthorized access attempts

## 🎯 Key Takeaways

1. **Secure Authentication**: Robust OAuth2 authentication system
2. **Token Management**: Comprehensive token lifecycle management
3. **Scope Control**: Fine-grained permission control
4. **Client Management**: Secure client registration and management
5. **Security Monitoring**: Comprehensive security monitoring and logging

The OAuth2 server provides **secure**, **scalable**, and **standards-compliant** authentication and authorization for Rocket.Chat. 