# Rocket.Chat Server Documentation

## 🏗️ Server-Side Architecture Overview

The Rocket.Chat server is built on **Meteor.js** framework and follows a **modular architecture** with clear separation of concerns. The server handles real-time communication, data persistence, authentication, and business logic.

## 📁 Server Directory Structure

```
server/
├── main.ts                    # 🚀 Main entry point
├── importPackages.ts          # 📦 Module loader (80+ modules)
├── models.ts                  # 🗄️ Database model initialization
├── tracing.ts                 # 🔍 Performance monitoring
├── configuration/             # ⚙️ Server configuration
├── services/                  # 🔧 Service registration & management
├── startup/                   # 🚀 Startup procedures
├── settings/                  # ⚙️ Settings management
├── modules/                   # 📦 Core modules (streamer, notifications)
├── methods/                   # 📡 DDP methods
├── publications/              # 📢 Meteor publications
├── routes/                    # 🌐 REST API routes
├── hooks/                     # 🪝 Event hooks
├── database/                  # 🗄️ Database operations
├── cron/                      # ⏰ Scheduled tasks
├── email/                     # 📧 Email services
├── features/                  # 🎯 Feature modules
├── oauth2-server/            # 🔐 OAuth2 server
├── lib/                       # 📚 Utility libraries
├── stream/                    # 🌊 Real-time streaming
└── ufs/                       # 📁 File upload system
```

## 🚀 Server Startup Process

### **Phase 1: Import & Initialization**
```typescript
// Entry point: server/main.ts
import './tracing';           // Performance monitoring
import './models';            // Database models
import './settings';          // Settings initialization (top-level await)
```

### **Phase 2: Core Setup**
```typescript
// Parallel initialization
await Promise.all([
    configureServer(settings),    // CORS, SMTP, OAuth setup
    registerServices(),           // 30+ internal services
    startup()                    // Database migrations, cron jobs
]);
```

### **Phase 3: Feature Loading**
```typescript
// Sequential startup
await startRocketChat();         // Enterprise features
await startupApp();             // Apps Framework
await startRestAPI();           // REST API endpoints
```

### **Phase 4: Module Loading**
```typescript
// Load 80+ feature modules
import './routes';               // REST API routes
import './importPackages';       // All app modules
import './methods';              // DDP methods
import './publications';         // Meteor publications
```

## 🔧 Service Registration & Management

### **Service Architecture**
The server uses a **service-oriented architecture** with 30+ internal services:

```typescript
// Core Services
- AppsEngineService        # Apps framework
- AnalyticsService         # Analytics & metrics
- AuthorizationService     # Permission management
- BannerService           # System banners
- CalendarService         # Calendar integration
- LDAPService            # LDAP authentication
- MediaService           # Image processing
- MeteorService          # Meteor framework
- NPSService            # Net Promoter Score
- RoomService           # Room management
- SAUMonitorService     # System monitoring
- VoipAsteriskService   # VoIP integration
- OmnichannelService    # Customer service
- TeamService           # Team management
- UiKitCoreAppService   # UI components
- PushService           # Push notifications
- DeviceManagementService # Device management
- VideoConfService      # Video conferencing
- UploadService         # File uploads
- MessageService        # Message handling
- SettingsService       # Settings management
- UserService          # User management
```

### **Service Registration Pattern**
```typescript
// services/startup.ts
export const registerServices = async (): Promise<void> => {
    const { db } = MongoInternals.defaultRemoteCollectionDriver().mongo;
    
    // Register all services
    api.registerService(new AppsEngineService());
    api.registerService(new AnalyticsService());
    // ... 30+ services
    
    // Monolithic mode only services
    if (!isRunningMs()) {
        api.registerService(new Presence());
        api.registerService(new Authorization());
    }
};
```

## 📦 Module Loading System

### **ImportPackages.ts - The Module Loader**
The server loads **80+ feature modules** through `importPackages.ts`:

```typescript
// Core Features
import '../app/api/server';           # REST API
import '../app/authorization/server';  # Permissions
import '../app/authentication/server'; # Login systems
import '../app/file-upload/server';    # File handling
import '../app/e2e/server';           # Encryption
import '../app/livechat/server';      # Customer service
import '../app/voip/server';          # Voice calling
import '../app/webrtc/server';        # Video calling

// Integrations
import '../app/integrations/server';   # Webhooks & bots
import '../app/federation/server';     # Multi-server
import '../app/slackbridge/server';    # Slack integration

// Communication
import '../app/message-*/server';      # Message features
import '../app/threads/server';        # Threading
import '../app/reactions/server';      # Message reactions

// Admin & Settings
import '../app/settings/server';       # Settings management
import '../app/statistics/server';     # Analytics
import '../app/retention-policy/server'; # Data retention
```

## 🔄 Real-time Communication Flow

### **DDP (Distributed Data Protocol)**
- **Methods**: Client-server method calls
- **Publications**: Real-time data subscriptions
- **WebSocket**: Transport layer

### **Streamer System**
```typescript
// Core streamers
- 'notify-room': Room-specific events
- 'notify-user': User-specific notifications
- 'room-messages': Message updates
- 'notify-all': Global notifications
```

### **Database Change Streams**
```typescript
// MongoDB change streams trigger real-time updates
- Messages collection changes → Message notifications
- Subscriptions changes → Room updates
- Settings changes → Configuration updates
```

## 🗄️ Database Architecture

### **Core Collections**
```typescript
- Messages: Chat messages with metadata
- Rooms: Chat rooms, channels, DMs
- Users: User accounts and profiles
- Subscriptions: User-room relationships
- Settings: Application configuration
- Uploads: File metadata and storage
- Roles: Permission definitions
- Permissions: Access control
```

### **Database Operations**
- **Models**: Type-safe database operations
- **Migrations**: Schema updates and data transformations
- **Indexes**: Performance optimization
- **Change Streams**: Real-time reactivity

## 🔐 Security & Authentication

### **Authentication Systems**
- **Meteor Accounts**: Built-in authentication
- **OAuth2**: External provider integration
- **SAML**: Enterprise authentication
- **LDAP**: Directory service integration
- **Custom OAuth**: Custom provider support

### **Authorization System**
```typescript
// Permission checking
if (!(await hasPermissionAsync(userId, 'permission-name', roomId))) {
    throw new Meteor.Error('error-action-not-allowed');
}
```

## 📊 Monitoring & Performance

### **Tracing System**
```typescript
// Performance monitoring
import './tracing';  // Sets up APM and performance tracking
```

### **SAU Monitor**
- **System monitoring**: Resource usage tracking
- **Connection monitoring**: WebSocket connection management
- **Performance metrics**: Response time tracking

## 🚀 Deployment & Scaling

### **Monolithic Mode** (Default)
- Single process handles all functionality
- All services run in same process
- Suitable for small to medium deployments

### **Microservices Mode**
- Set `TRANSPORTER` environment variable
- Services run as separate processes
- Inter-service communication via message broker
- Suitable for large-scale deployments

### **Environment Variables**
```bash
# Development
yarn dev                    # Monolithic development
TRANSPORTER=nats://localhost:4222 yarn dev  # Microservices

# Production
NODE_ENV=production meteor  # Production build
```

## 🔧 Development Workflow

### **Available Scripts**
```bash
yarn dev              # Development server
yarn debug            # Debug mode
yarn test             # Run tests
yarn lint             # Code linting
yarn typecheck        # TypeScript checking
```

### **Key Development Files**
- `main.ts`: Server entry point
- `importPackages.ts`: Module loading
- `services/startup.ts`: Service registration
- `startup/`: Database and background tasks

## 📚 Related Documentation

- **[Configuration](./configuration/README.md)**: Server configuration
- **[Services](./services/README.md)**: Service architecture
- **[Modules](./modules/README.md)**: Core modules
- **[Database](./database/README.md)**: Database operations
- **[API](./routes/README.md)**: REST API documentation

## 🎯 Key Takeaways

1. **Modular Architecture**: 80+ feature modules loaded dynamically
2. **Service-Oriented**: 30+ internal services with clear responsibilities
3. **Real-time First**: Built on DDP and WebSocket for live communication
4. **Scalable Design**: Supports both monolithic and microservices modes
5. **Enterprise Ready**: Comprehensive security and monitoring features

The server architecture is designed for **scalability**, **maintainability**, and **real-time performance**, making it suitable for both small teams and large enterprise deployments. 