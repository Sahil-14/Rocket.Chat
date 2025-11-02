# Lib Directory Documentation

## 📚 Server Library Utilities Overview

The `lib/` directory contains **utility libraries and helper functions** for Rocket.Chat server operations. This provides reusable components, authentication systems, data processing utilities, and core business logic functions.

## 📁 Lib Directory Structure

```
lib/
├── 📁 auditServerEvents/          # 🔍 Audit logging and user change tracking
├── 📁 cas/                        # 🔐 CAS (Central Authentication Service)
├── 📁 dataExport/                 # 📤 Data export and download utilities
├── 📁 http/                       # 🌐 HTTP client utilities
├── 📁 ldap/                       # 🔗 LDAP integration and user management
├── 📁 logger/                     # 📝 Logging utilities
├── 📁 moderation/                 # 🛡️ Content moderation tools
├── 📁 oauth/                      # 🔑 OAuth service management
├── 📁 roles/                      # 👥 User role management
├── 📁 rooms/                      # 🏠 Room management and coordination
├── 📁 statistics/                 # 📊 Statistics and analytics
├── 📁 systemMessage/              # 💬 System message utilities
├── 🎥 videoConfProviders.ts       # Video conference provider management
├── 🎥 videoConfTypes.ts          # Video conference type definitions
├── 💬 sendDirectMessageToUsers.ts # Direct message sending utilities
├── 📧 sendMessagesToAdmins.ts    # Admin notification system
├── 📧 sendWelcomeEmail.ts        # Welcome email utilities
├── ⚙️ settingsRegenerator.ts     # Settings regeneration utilities
├── 🔄 shouldBreakInVersion.ts    # Version compatibility checks
├── 🔍 spotlight.js               # Search and spotlight functionality
├── 🚪 openRoom.ts                # Room opening utilities
├── 🔍 parseMessageSearchQuery.ts # Message search query parsing
├── 📱 pushConfig.ts              # Push notification configuration
├── 📖 readMessages.ts            # Message reading utilities
├── 🔄 refreshLoginServices.ts    # Login service refresh utilities
├── 🔒 removeOtherTokens.ts       # Token cleanup utilities
├── 🔐 resetUserE2EKey.ts        # E2E key reset utilities
├── 📊 migrations.ts              # Database migration utilities
├── 🌐 getClientAddress.ts        # Client IP address utilities
├── 🔢 getMaxLoginTokens.ts       # Login token limit utilities
├── 🌍 getMomentLocale.ts         # Locale and internationalization
├── 🔧 getNestedProp.ts           # Nested property access utilities
├── 🌐 getSubscriptionAutotranslateDefaultConfig.ts # Translation config
├── 🌐 i18n.ts                    # Internationalization utilities
├── 🎥 isRoomCompatibleWithVideoConfRinging.ts # Video conference compatibility
├── 🔄 isRunningMs.ts             # Microservices mode detection
├── 🌐 isUserIdFederated.ts       # Federation user detection
├── 🗑️ eraseRoom.ts              # Room deletion utilities
├── 📁 fileUtils.ts               # File utility functions
├── 👥 findUsersOfRoom.ts         # Room user finding utilities
├── 👥 findUsersOfRoomOrderedByRole.ts # Role-based user ordering
├── 🔐 compareUserPassword.ts     # Password comparison utilities
├── 🔐 compareUserPasswordHistory.ts # Password history validation
└── 📤 OutboundMessageProvider.ts # Outbound message handling
```

## 🔧 Core Library Components Documentation

### **1. Authentication & Authorization Libraries**

#### **OAuth Service Management** (`oauth/`)
**Role**: OAuth service registration and management
- **Key Files**:
  - `addOAuthService.ts` - OAuth service registration
  - `initCustomOAuthServices.ts` - Custom OAuth initialization
  - `updateOAuthServices.ts` - OAuth service updates
  - `removeOAuthService.ts` - OAuth service removal

**Usage Example**:
```typescript
// Add OAuth service
await addOAuthService('google', {
    clientId: 'your-client-id',
    clientSecret: 'your-client-secret',
    serverURL: 'https://accounts.google.com'
});
```

#### **CAS Authentication** (`cas/`)
**Role**: Central Authentication Service integration
- **Key Files**:
  - `loginHandler.ts` - CAS login processing
  - `middleware.ts` - CAS authentication middleware
  - `createNewUser.ts` - CAS user creation
  - `findExistingCASUser.ts` - CAS user lookup

**Usage Example**:
```typescript
// CAS login handler
const casUser = await handleCASLogin(ticket, service);
const user = await findOrCreateCASUser(casUser);
```

#### **LDAP Integration** (`ldap/`)
**Role**: LDAP directory service integration
- **Key Files**:
  - `Connection.ts` - LDAP connection management
  - `Manager.ts` - LDAP operations manager
  - `UserConverter.ts` - LDAP user conversion
  - `operations/` - LDAP operation utilities

**Usage Example**:
```typescript
// LDAP user sync
const ldapManager = new LDAPManager();
await ldapManager.syncUsers();
```

### **2. User & Role Management Libraries**

#### **Role Management** (`roles/`)
**Role**: User role assignment and management
- **Key Files**:
  - `addUserRoles.ts` - Role assignment
  - `removeUserFromRoles.ts` - Role removal
  - `getRoomRoles.ts` - Room role retrieval
  - `syncRoomRolePriority.ts` - Role priority synchronization

**Usage Example**:
```typescript
// Add user roles
await addUserRoles(userId, ['admin', 'moderator'], roomId);
```

#### **User Utilities**
**Role**: User-related utility functions
- **Key Files**:
  - `findUsersOfRoom.ts` - Room user discovery
  - `findUsersOfRoomOrderedByRole.ts` - Role-based user ordering
  - `compareUserPassword.ts` - Password validation
  - `compareUserPasswordHistory.ts` - Password history checking

**Usage Example**:
```typescript
// Find room users by role
const users = await findUsersOfRoomOrderedByRole(roomId);
```

### **3. Room Management Libraries**

#### **Room Coordination** (`rooms/`)
**Role**: Room management and coordination
- **Key Files**:
  - `roomCoordinator.ts` - Room coordination system
  - `buildNotificationDetails.ts` - Notification building
  - `roomTypes/` - Room type implementations

**Usage Example**:
```typescript
// Room coordination
const roomCoordinator = new RoomCoordinator();
await roomCoordinator.createRoom(roomData);
```

### **4. Data Processing Libraries**

#### **Data Export** (`dataExport/`)
**Role**: Data export and download utilities
- **Key Files**:
  - `processDataDownloads.ts` - Download processing
  - `exportRoomMessagesToFile.ts` - Message export
  - `makeZipFile.ts` - ZIP file creation
  - `sendViaEmail.ts` - Email-based export

**Usage Example**:
```typescript
// Export room messages
await exportRoomMessagesToFile(roomId, format, dateRange);
```

#### **Message Search** (`spotlight.js`)
**Role**: Advanced message search functionality
- **Key Features**:
  - Full-text search
  - Query parsing
  - Result ranking
  - Search optimization

**Usage Example**:
```typescript
// Message search
const results = await spotlight.search(query, options);
```

#### **Message Query Parsing** (`parseMessageSearchQuery.ts`)
**Role**: Message search query parsing and processing
- **Key Features**:
  - Query tokenization
  - Filter parsing
  - Date range processing
  - User filtering

**Usage Example**:
```typescript
// Parse search query
const parsedQuery = parseMessageSearchQuery(searchQuery);
```

### **5. Communication Libraries**

#### **Message Sending** 
**Role**: Message delivery utilities
- **Key Files**:
  - `sendDirectMessageToUsers.ts` - Direct message sending
  - `sendMessagesToAdmins.ts` - Admin notifications
  - `OutboundMessageProvider.ts` - Outbound message handling

**Usage Example**:
```typescript
// Send direct message
await sendDirectMessageToUsers(userIds, message);
```

#### **Email Utilities**
**Role**: Email sending and management
- **Key Files**:
  - `sendWelcomeEmail.ts` - Welcome email sending
  - `i18n.ts` - Internationalization for emails

**Usage Example**:
```typescript
// Send welcome email
await sendWelcomeEmail(user, language);
```

### **6. Video Conference Libraries**

#### **Video Conference Management**
**Role**: Video conference provider management
- **Key Files**:
  - `videoConfProviders.ts` - Provider management
  - `videoConfTypes.ts` - Type definitions
  - `isRoomCompatibleWithVideoConfRinging.ts` - Compatibility checks

**Usage Example**:
```typescript
// Check video conference compatibility
const isCompatible = isRoomCompatibleWithVideoConfRinging(room);
```

### **7. System Utilities**

#### **Settings Management** (`settingsRegenerator.ts`)
**Role**: Settings regeneration and management
- **Key Features**:
  - Settings validation
  - Default value generation
  - Configuration updates

**Usage Example**:
```typescript
// Regenerate settings
await regenerateSettings();
```

#### **Database Migrations** (`migrations.ts`)
**Role**: Database migration utilities
- **Key Features**:
  - Migration execution
  - Version tracking
  - Rollback support

**Usage Example**:
```typescript
// Run migrations
await runMigrations();
```

#### **Push Notifications** (`pushConfig.ts`)
**Role**: Push notification configuration
- **Key Features**:
  - Push service setup
  - Notification formatting
  - Delivery tracking

**Usage Example**:
```typescript
// Configure push notifications
await configurePushNotifications(config);
```

### **8. Security & Moderation Libraries**

#### **Content Moderation** (`moderation/`)
**Role**: Content moderation and reporting
- **Key Files**:
  - `reportMessage.ts` - Message reporting
  - `deleteReportedMessages.ts` - Reported message deletion

**Usage Example**:
```typescript
// Report message
await reportMessage(messageId, reporterId, reason);
```

#### **Audit Logging** (`auditServerEvents/`)
**Role**: Server event auditing and logging
- **Key Files**:
  - `userChanged.ts` - User change tracking
  - `userChanged.spec.ts` - User change tests

**Usage Example**:
```typescript
// Track user changes
await trackUserChange(userId, changes);
```

### **9. HTTP & Network Libraries**

#### **HTTP Client** (`http/`)
**Role**: HTTP request utilities
- **Key Files**:
  - `call.ts` - HTTP call utilities

**Usage Example**:
```typescript
// Make HTTP call
const response = await httpCall(url, options);
```

### **10. Logging & Monitoring Libraries**

#### **Logger Utilities** (`logger/`)
**Role**: Logging and monitoring utilities
- **Key Files**:
  - `logPayloads.ts` - Payload logging
  - `showBox.ts` - Console box display
  - `system.ts` - System logging

**Usage Example**:
```typescript
// Log payload
logPayloads(data, 'operation');
```

#### **Statistics** (`statistics/`)
**Role**: Statistics and analytics
- **Key Files**:
  - `getSettingsStatistics.ts` - Settings statistics

**Usage Example**:
```typescript
// Get settings statistics
const stats = await getSettingsStatistics();
```

### **11. System Message Libraries**

#### **System Messages** (`systemMessage/`)
**Role**: System message management
- **Key Files**:
  - `hideSystemMessage.ts` - System message hiding

**Usage Example**:
```typescript
// Hide system message
await hideSystemMessage(messageId);
```

## 🔄 Library Flow Patterns

### **Authentication Flow Pattern**
```typescript
// Authentication flow
const authFlow = async (credentials) => {
    // 1. Validate credentials
    const isValid = await compareUserPassword(credentials);
    
    // 2. Check password history
    const historyValid = await compareUserPasswordHistory(credentials);
    
    // 3. Generate tokens
    const tokens = await generateLoginTokens();
    
    // 4. Track user changes
    await trackUserChange(userId, { login: true });
    
    return { user, tokens };
};
```

### **Data Export Flow Pattern**
```typescript
// Data export flow
const exportFlow = async (request) => {
    // 1. Process export request
    const exportData = await processDataDownloads(request);
    
    // 2. Create ZIP file
    const zipFile = await makeZipFile(exportData);
    
    // 3. Send via email
    await sendViaEmail(zipFile, user.email);
    
    return { status: 'completed' };
};
```

### **Message Search Flow Pattern**
```typescript
// Message search flow
const searchFlow = async (query) => {
    // 1. Parse search query
    const parsedQuery = parseMessageSearchQuery(query);
    
    // 2. Execute spotlight search
    const results = await spotlight.search(parsedQuery);
    
    // 3. Format results
    const formattedResults = formatSearchResults(results);
    
    return formattedResults;
};
```

## 🏗️ Library Architecture Patterns

### **Utility Function Pattern**
```typescript
// Utility function pattern
export const utilityFunction = async (params) => {
    try {
        // Validate parameters
        validateParams(params);
        
        // Process data
        const result = await processData(params);
        
        // Log operation
        Logger.info('Utility function completed', { params, result });
        
        return result;
    } catch (error) {
        Logger.error('Utility function failed', { params, error });
        throw error;
    }
};
```

### **Service Integration Pattern**
```typescript
// Service integration pattern
class ServiceIntegration {
    async integrate(serviceType, config) {
        // Initialize service
        const service = await this.initializeService(serviceType, config);
        
        // Validate configuration
        await this.validateConfig(service, config);
        
        // Register service
        await this.registerService(service);
        
        return service;
    }
}
```

## 🔧 Development Guidelines

### **Creating Library Functions**
1. **Function Structure**:
   ```typescript
   // Library function template
   export const libraryFunction = async (params) => {
       // Input validation
       // Core logic
       // Error handling
       // Return result
   };
   ```

2. **Error Handling**:
   ```typescript
   // Error handling pattern
   try {
       const result = await processOperation();
       return result;
   } catch (error) {
       Logger.error('Operation failed', { error });
       throw new Meteor.Error('operation-failed');
   }
   ```

### **Library Best Practices**
- **Modularity**: Keep functions focused and single-purpose
- **Error Handling**: Comprehensive error handling and logging
- **Performance**: Optimize for common use cases
- **Testing**: Include unit tests for critical functions
- **Documentation**: Clear function documentation

## 📊 Library Performance & Monitoring

### **Performance Tracking**
```typescript
// Performance monitoring
const performanceMetrics = {
    functionCallCount: 0,
    averageExecutionTime: 0,
    errorRate: 0
};

// Track function performance
const trackPerformance = (functionName, executionTime) => {
    performanceMetrics.functionCallCount++;
    // Update metrics
};
```

### **Library Health Monitoring**
```typescript
// Library health check
const libraryHealth = {
    activeFunctions: 0,
    errorCount: 0,
    performanceScore: 0
};
```

## 🔍 Debugging & Troubleshooting

### **Library Debugging**
```typescript
// Enable library debugging
Logger.debug('Library function', {
    functionName,
    parameters,
    executionTime,
    result
});
```

### **Common Library Issues**
1. **Authentication Failures**: Check OAuth/LDAP configuration
2. **Export Failures**: Verify file permissions and storage
3. **Search Issues**: Check query parsing and indexing
4. **Role Assignment**: Verify user permissions and role hierarchy
5. **Email Delivery**: Check SMTP configuration and templates

## 🎯 Key Takeaways

1. **Comprehensive Utilities**: Complete set of utility functions for all server operations
2. **Authentication Systems**: Multiple authentication providers (OAuth, CAS, LDAP)
3. **Data Processing**: Export, search, and migration utilities
4. **Communication**: Message sending and email utilities
5. **Security**: Moderation and audit logging systems
6. **Video Integration**: Video conference provider management
7. **System Management**: Settings, migrations, and monitoring utilities

The lib directory provides **comprehensive**, **reusable**, and **well-organized** utility functions for all Rocket.Chat server operations. 