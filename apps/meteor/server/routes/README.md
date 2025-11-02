# Routes Directory Documentation

## 🌐 REST API Routes Overview

The `routes/` directory contains all **REST API endpoints** that provide HTTP-based access to Rocket.Chat functionality. These routes enable external integrations, mobile apps, and third-party services to interact with Rocket.Chat.

## 📁 Routes Directory Structure

```
routes/
├── index.ts                     # 🚀 Routes registration orchestrator
├── health.ts                    # 🏥 Health check endpoint
├── i18n.ts                      # 🌐 Internationalization routes
├── timesync.ts                  # ⏰ Time synchronization
├── userDataDownload.ts          # 📥 User data download (GDPR)
├── fileDecrypt.ts               # 🔓 File decryption endpoint
└── avatar/                      # 👤 Avatar management routes
    └── [avatar files]           # Avatar-specific endpoints
```

## 🔧 Core Routes Documentation

### **1. Health Check Route** (`health.ts`)
**Role**: Provides system health monitoring
- **Functionality**: System status, database connectivity, service health
- **Key Features**:
  - Database connectivity check
  - Service status monitoring
  - System metrics
  - Load balancer integration

#### **Health Check Implementation**
```typescript
// Health check endpoint
app.get('/health', async (req, res) => {
    try {
        // Check database connectivity
        const dbStatus = await checkDatabaseConnection();
        
        // Check service status
        const serviceStatus = await checkServiceStatus();
        
        // Check system metrics
        const systemMetrics = await getSystemMetrics();
        
        const healthStatus = {
            status: 'healthy',
            timestamp: new Date().toISOString(),
            database: dbStatus,
            services: serviceStatus,
            metrics: systemMetrics
        };
        
        res.status(200).json(healthStatus);
    } catch (error) {
        res.status(503).json({
            status: 'unhealthy',
            error: error.message,
            timestamp: new Date().toISOString()
        });
    }
});
```

### **2. Internationalization Routes** (`i18n.ts`)
**Role**: Handles language and localization
- **Functionality**: Language detection, translation loading, locale management
- **Key Features**:
  - Language detection
  - Translation loading
  - Locale switching
  - Translation caching

#### **I18n Route Implementation**
```typescript
// Language detection endpoint
app.get('/i18n/languages', async (req, res) => {
    try {
        const languages = await getAvailableLanguages();
        res.json(languages);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

// Translation loading endpoint
app.get('/i18n/:language', async (req, res) => {
    try {
        const { language } = req.params;
        const translations = await loadTranslations(language);
        res.json(translations);
    } catch (error) {
        res.status(404).json({ error: 'Language not found' });
    }
});
```

### **3. Time Synchronization Route** (`timesync.ts`)
**Role**: Provides time synchronization for clients
- **Functionality**: Server time, timezone handling, client sync
- **Key Features**:
  - Server time provision
  - Timezone information
  - Client-server time sync
  - Time drift detection

#### **Time Sync Implementation**
```typescript
// Time synchronization endpoint
app.get('/timesync', (req, res) => {
    const serverTime = Date.now();
    const timezone = settings.get('Server_Timezone') || 'UTC';
    
    res.json({
        serverTime,
        timezone,
        offset: new Date().getTimezoneOffset(),
        timestamp: new Date().toISOString()
    });
});
```

### **4. User Data Download Route** (`userDataDownload.ts`)
**Role**: Handles GDPR data export requests
- **Functionality**: User data export, privacy compliance, data formatting
- **Key Features**:
  - Complete user data export
  - GDPR compliance
  - Data formatting
  - Export scheduling

#### **User Data Download Implementation**
```typescript
// User data download endpoint
app.post('/userDataDownload', async (req, res) => {
    try {
        const { userId, format = 'json' } = req.body;
        
        // Validate user permissions
        if (!hasPermission(req.userId, 'download-user-data')) {
            return res.status(403).json({ error: 'Permission denied' });
        }
        
        // Generate data export
        const exportData = await generateUserDataExport(userId, format);
        
        // Schedule export delivery
        await scheduleDataExport(userId, exportData);
        
        res.json({
            success: true,
            message: 'Data export scheduled',
            estimatedTime: '24 hours'
        });
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

// Download generated export
app.get('/userDataDownload/:exportId', async (req, res) => {
    try {
        const { exportId } = req.params;
        
        // Validate export access
        const exportData = await validateExportAccess(exportId, req.userId);
        
        // Set response headers
        res.setHeader('Content-Type', 'application/zip');
        res.setHeader('Content-Disposition', `attachment; filename="user-data-${exportId}.zip"`);
        
        // Stream export file
        const exportStream = await getExportStream(exportId);
        exportStream.pipe(res);
    } catch (error) {
        res.status(404).json({ error: 'Export not found' });
    }
});
```

### **5. File Decryption Route** (`fileDecrypt.ts`)
**Role**: Handles E2E encrypted file decryption
- **Functionality**: File decryption, key validation, secure delivery
- **Key Features**:
  - E2E file decryption
  - Key validation
  - Secure file delivery
  - Access control

#### **File Decryption Implementation**
```typescript
// File decryption endpoint
app.get('/fileDecrypt/:fileId', async (req, res) => {
    try {
        const { fileId } = req.params;
        
        // Validate file access
        const file = await validateFileAccess(fileId, req.userId);
        
        // Check if file is encrypted
        if (!file.encrypted) {
            return res.status(400).json({ error: 'File is not encrypted' });
        }
        
        // Decrypt file
        const decryptedFile = await decryptFile(file, req.userId);
        
        // Set response headers
        res.setHeader('Content-Type', file.type);
        res.setHeader('Content-Disposition', `attachment; filename="${file.name}"`);
        
        // Send decrypted file
        res.send(decryptedFile);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});
```

### **6. Avatar Routes** (`avatar/`)
**Role**: Manages user avatar functionality
- **Functionality**: Avatar upload, retrieval, generation
- **Key Features**:
  - Avatar upload
  - Avatar retrieval
  - Avatar generation
  - Avatar caching

## 🔄 Route Flow Patterns

### **Standard Route Pattern**
```typescript
// Standard route implementation
app.method('/endpoint', async (req, res) => {
    try {
        // 1. Authentication check
        if (!req.userId) {
            return res.status(401).json({ error: 'Unauthorized' });
        }
        
        // 2. Permission validation
        if (!hasPermission(req.userId, 'permission-name')) {
            return res.status(403).json({ error: 'Forbidden' });
        }
        
        // 3. Input validation
        const validatedInput = validateInput(req.body);
        
        // 4. Business logic
        const result = await performBusinessLogic(validatedInput);
        
        // 5. Response formatting
        const response = formatResponse(result);
        
        // 6. Send response
        res.json(response);
    } catch (error) {
        // Error handling
        Logger.error('Route error:', error);
        res.status(500).json({ error: 'Internal server error' });
    }
});
```

### **Authentication Pattern**
```typescript
// Authentication middleware
const authenticateRequest = async (req, res, next) => {
    try {
        const token = req.headers.authorization?.replace('Bearer ', '');
        
        if (!token) {
            return res.status(401).json({ error: 'No token provided' });
        }
        
        // Validate token
        const user = await validateToken(token);
        if (!user) {
            return res.status(401).json({ error: 'Invalid token' });
        }
        
        req.userId = user._id;
        req.user = user;
        next();
    } catch (error) {
        res.status(401).json({ error: 'Authentication failed' });
    }
};
```

### **Rate Limiting Pattern**
```typescript
// Rate limiting middleware
const rateLimit = (windowMs = 15 * 60 * 1000, max = 100) => {
    const requests = new Map();
    
    return (req, res, next) => {
        const key = req.ip;
        const now = Date.now();
        
        if (!requests.has(key)) {
            requests.set(key, []);
        }
        
        const userRequests = requests.get(key);
        const validRequests = userRequests.filter(time => now - time < windowMs);
        
        if (validRequests.length >= max) {
            return res.status(429).json({ error: 'Too many requests' });
        }
        
        validRequests.push(now);
        requests.set(key, validRequests);
        next();
    };
};
```

## 🏗️ Route Architecture Patterns

### **RESTful Design Pattern**
```typescript
// RESTful route structure
const restfulRoutes = {
    // GET /resource - List resources
    'GET /users': async (req, res) => {
        const users = await getUsers(req.query);
        res.json(users);
    },
    
    // GET /resource/:id - Get specific resource
    'GET /users/:id': async (req, res) => {
        const user = await getUser(req.params.id);
        if (!user) return res.status(404).json({ error: 'User not found' });
        res.json(user);
    },
    
    // POST /resource - Create resource
    'POST /users': async (req, res) => {
        const user = await createUser(req.body);
        res.status(201).json(user);
    },
    
    // PUT /resource/:id - Update resource
    'PUT /users/:id': async (req, res) => {
        const user = await updateUser(req.params.id, req.body);
        res.json(user);
    },
    
    // DELETE /resource/:id - Delete resource
    'DELETE /users/:id': async (req, res) => {
        await deleteUser(req.params.id);
        res.status(204).send();
    }
};
```

### **Error Handling Pattern**
```typescript
// Comprehensive error handling
const handleRouteError = (error, req, res) => {
    Logger.error('Route error:', {
        error: error.message,
        stack: error.stack,
        url: req.url,
        method: req.method,
        userId: req.userId
    });
    
    // Determine error type
    if (error.name === 'ValidationError') {
        return res.status(400).json({
            error: 'Validation failed',
            details: error.details
        });
    }
    
    if (error.name === 'NotFoundError') {
        return res.status(404).json({
            error: 'Resource not found'
        });
    }
    
    if (error.name === 'PermissionError') {
        return res.status(403).json({
            error: 'Permission denied'
        });
    }
    
    // Default error
    return res.status(500).json({
        error: 'Internal server error'
    });
};
```

## 🔧 Development Guidelines

### **Creating New Routes**
1. **Route Structure**:
   ```typescript
   // New route implementation
   app.method('/new-endpoint', authenticateRequest, rateLimit(), async (req, res) => {
       try {
           // Route logic
           const result = await performAction(req.body);
           res.json(result);
       } catch (error) {
           handleRouteError(error, req, res);
       }
   });
   ```

2. **Route Registration**:
   - Add to `routes/index.ts`
   - Import in main server file
   - Add to API documentation

### **Route Best Practices**
- **Authentication**: Always authenticate requests
- **Permission Validation**: Check user permissions
- **Input Validation**: Validate all input parameters
- **Error Handling**: Comprehensive error handling
- **Rate Limiting**: Implement rate limiting for public endpoints
- **Documentation**: Document all endpoints

## 📊 Route Performance & Monitoring

### **Route Performance Tracking**
```typescript
// Route performance monitoring
const routeMetrics = {
    responseTime: Date.now() - startTime,
    requestSize: req.headers['content-length'] || 0,
    responseSize: res.get('content-length') || 0,
    statusCode: res.statusCode
};

// Log route metrics
Logger.info('Route executed', {
    route: req.url,
    method: req.method,
    userId: req.userId,
    metrics: routeMetrics
});
```

### **Route Health Monitoring**
```typescript
// Route health monitoring
const routeHealth = {
    totalRequests: requestCount,
    errorRate: errorCount / totalRequests,
    averageResponseTime: averageResponseTime,
    activeConnections: activeConnections
};
```

## 🔍 Debugging & Troubleshooting

### **Route Debugging**
```typescript
// Enable route debugging
Logger.debug('Route request', {
    url: req.url,
    method: req.method,
    headers: req.headers,
    body: req.body,
    userId: req.userId
});
```

### **Common Route Issues**
1. **Authentication Errors**: Check token validity and user permissions
2. **Validation Errors**: Verify input parameters and data format
3. **Performance Issues**: Monitor response times and resource usage
4. **Rate Limiting**: Check rate limit configuration and client behavior
5. **CORS Issues**: Verify CORS configuration for cross-origin requests

## 🎯 Key Takeaways

1. **RESTful Design**: Follow REST principles for API design
2. **Security First**: Comprehensive authentication and authorization
3. **Error Handling**: Proper error handling and logging
4. **Performance**: Monitor and optimize route performance
5. **Documentation**: Clear API documentation for external consumers

The routes system provides **secure**, **performant**, and **well-documented** REST API access to Rocket.Chat functionality. 