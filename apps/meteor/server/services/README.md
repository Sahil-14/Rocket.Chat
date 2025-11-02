# Services Directory Documentation

## 🔧 Service Architecture Overview

The `services/` directory contains the **service-oriented architecture** implementation for Rocket.Chat. Services are modular components that handle specific business logic and can run either in **monolithic mode** (same process) or **microservices mode** (separate processes).

## 📁 Services Directory Structure

```
services/
├── startup.ts                    # 🚀 Service registration orchestrator
├── analytics/                    # 📊 Analytics & metrics service
├── apps-engine/                  # 🔌 Apps framework service
├── authorization/                # 🔐 Permission management
├── banner/                       # 🏷️ System banner service
├── calendar/                     # 📅 Calendar integration
├── device-management/            # 📱 Device management
├── federation/                   # 🌐 Multi-server federation
├── image/                        # 🖼️ Media processing service
├── import/                       # 📥 Data import service
├── ldap/                         # 🏢 LDAP authentication
├── messages/                     # 💬 Message handling service
├── meteor/                       # ⚡ Meteor framework service
├── nps/                          # 📈 Net Promoter Score
├── omnichannel/                  # 🎧 Customer service
├── omnichannel-analytics/        # 📊 Omnichannel analytics
├── omnichannel-integrations/     # 🔗 Omnichannel integrations
├── omnichannel-voip/            # 📞 Omnichannel VoIP
├── push/                         # 📱 Push notifications
├── room/                         # 🏠 Room management
├── sauMonitor/                   # 📊 System monitoring
├── settings/                     # ⚙️ Settings management
├── team/                         # 👥 Team management
├── uikit-core-app/              # 🎨 UI component service
├── upload/                       # 📁 File upload service
├── user/                         # 👤 User management
├── video-conference/            # 📹 Video calling
└── voip-asterisk/               # 📞 Asterisk VoIP integration
```

## 🚀 Service Registration Process

### **Main Registration File: `startup.ts`**

```typescript
export const registerServices = async (): Promise<void> => {
    const { db } = MongoInternals.defaultRemoteCollectionDriver().mongo;
    
    // Register all core services
    api.registerService(new AppsEngineService());
    api.registerService(new AnalyticsService());
    api.registerService(new AuthorizationLivechat());
    // ... 30+ services
    
    // Monolithic mode only services
    if (!isRunningMs()) {
        const { Presence } = await import('@rocket.chat/presence');
        const { Authorization } = await import('./authorization/service');
        
        api.registerService(new Presence());
        api.registerService(new Authorization());
        
        // Enterprise services
        api.registerService(new QueueWorker(db, Logger));
        api.registerService(new OmnichannelTranscript(Logger, i18n));
    }
};
```

### **Service Registration Pattern**

Each service follows this pattern:
```typescript
// service-name/service.ts
export class ServiceNameService implements IService {
    constructor() {
        // Service initialization
    }
    
    async start(): Promise<void> {
        // Service startup logic
    }
    
    async stop(): Promise<void> {
        // Service cleanup
    }
}
```

## 🔧 Core Services Documentation

### **1. AppsEngineService** (`apps-engine/`)
**Role**: Manages the Apps Framework for marketplace applications
- **Functionality**: App installation, lifecycle management, API exposure
- **Key Features**: App marketplace, custom integrations, webhook handling
- **Usage**: Enables third-party app development and integration

### **2. AnalyticsService** (`analytics/`)
**Role**: Collects and processes analytics data
- **Functionality**: User behavior tracking, performance metrics, usage statistics
- **Key Features**: Dashboard analytics, custom metrics, data export
- **Usage**: Provides insights into platform usage and performance

### **3. AuthorizationService** (`authorization/`)
**Role**: Manages user permissions and access control
- **Functionality**: Permission checking, role management, access validation
- **Key Features**: Role-based access control, permission inheritance, custom permissions
- **Usage**: Secures all user actions and feature access

### **4. BannerService** (`banner/`)
**Role**: Manages system-wide banners and notifications
- **Functionality**: Banner creation, display logic, user targeting
- **Key Features**: Custom banners, scheduled displays, user-specific messages
- **Usage**: System announcements and user notifications

### **5. CalendarService** (`calendar/`)
**Role**: Handles calendar integration and scheduling
- **Functionality**: Calendar sync, event management, meeting scheduling
- **Key Features**: Google Calendar integration, meeting creation, availability checking
- **Usage**: Scheduling meetings and calendar management

### **6. DeviceManagementService** (`device-management/`)
**Role**: Manages user devices and sessions
- **Functionality**: Device tracking, session management, device policies
- **Key Features**: Multi-device support, session control, device security
- **Usage**: Manages user device access and security

### **7. FederationService** (`federation/`)
**Role**: Handles multi-server federation
- **Functionality**: Server-to-server communication, user federation, room sharing
- **Key Features**: Cross-server messaging, user discovery, federation policies
- **Usage**: Enables communication between different Rocket.Chat instances

### **8. MediaService** (`image/`)
**Role**: Processes and manages media files
- **Functionality**: Image processing, thumbnail generation, media optimization
- **Key Features**: Image resizing, format conversion, metadata handling
- **Usage**: Handles all media file operations

### **9. MessageService** (`messages/`)
**Role**: Core message handling and processing
- **Functionality**: Message creation, validation, delivery, storage
- **Key Features**: Message threading, reactions, editing, deletion
- **Usage**: Powers all chat functionality

### **10. MeteorService** (`meteor/`)
**Role**: Meteor.js framework integration
- **Functionality**: Meteor method handling, publication management, framework utilities
- **Key Features**: DDP protocol, reactive data, Meteor integration
- **Usage**: Core framework functionality

### **11. OmnichannelService** (`omnichannel/`)
**Role**: Customer service and live chat management
- **Functionality**: Live chat routing, agent management, visitor handling
- **Key Features**: Queue management, agent assignment, visitor tracking
- **Usage**: Powers customer service functionality

### **12. PushService** (`push/`)
**Role**: Handles push notifications
- **Functionality**: Notification delivery, device registration, notification management
- **Key Features**: Multi-platform support, notification scheduling, delivery tracking
- **Usage**: Sends push notifications to mobile and web clients

### **13. RoomService** (`room/`)
**Role**: Manages chat rooms and channels
- **Functionality**: Room creation, management, user subscriptions
- **Key Features**: Room types (public, private, direct), room settings, member management
- **Usage**: Handles all room-related operations

### **14. SAUMonitorService** (`sauMonitor/`)
**Role**: System monitoring and performance tracking
- **Functionality**: Resource monitoring, connection tracking, performance metrics
- **Key Features**: Real-time monitoring, alerting, performance analysis
- **Usage**: Monitors system health and performance

### **15. SettingsService** (`settings/`)
**Role**: Manages application settings and configuration
- **Functionality**: Settings storage, validation, real-time updates
- **Key Features**: Dynamic configuration, setting inheritance, admin interface
- **Usage**: Powers the admin settings system

### **16. TeamService** (`team/`)
**Role**: Manages team functionality
- **Functionality**: Team creation, member management, team settings
- **Key Features**: Team channels, member roles, team permissions
- **Usage**: Handles team-based collaboration features

### **17. UiKitCoreAppService** (`uikit-core-app/`)
**Role**: UI component and interaction management
- **Functionality**: UI component rendering, interaction handling, UI state management
- **Key Features**: Dynamic UI components, interaction patterns, UI customization
- **Usage**: Powers the UI framework and component system

### **18. UploadService** (`upload/`)
**Role**: Handles file uploads and storage
- **Functionality**: File processing, storage management, upload validation
- **Key Features**: Multi-provider storage, progress tracking, file security
- **Usage**: Manages all file upload operations

### **19. UserService** (`user/`)
**Role**: Manages user accounts and profiles
- **Functionality**: User creation, profile management, account settings
- **Key Features**: User search, profile customization, account security
- **Usage**: Handles all user-related operations

### **20. VideoConfService** (`video-conference/`)
**Role**: Manages video conferencing
- **Functionality**: Video call management, provider integration, call state
- **Key Features**: Multi-provider support, call recording, participant management
- **Usage**: Powers video calling functionality

### **21. VoipAsteriskService** (`voip-asterisk/`)
**Role**: Asterisk VoIP integration
- **Functionality**: VoIP call handling, Asterisk integration, call routing
- **Key Features**: Call management, routing rules, VoIP configuration
- **Usage**: Integrates with Asterisk PBX systems

## 🔄 Service Lifecycle

### **Service Startup Sequence**
1. **Registration**: Services are registered with the API
2. **Initialization**: Services initialize their dependencies
3. **Start**: Services start their main functionality
4. **Runtime**: Services handle requests and events
5. **Shutdown**: Services clean up resources

### **Service Communication**
```typescript
// Service-to-service communication
const userService = api.getService('user');
const roomService = api.getService('room');

// Cross-service operations
await userService.createUser(userData);
await roomService.addUserToRoom(userId, roomId);
```

## 🏗️ Architecture Patterns

### **Dependency Injection**
Services can depend on other services:
```typescript
export class MessageService {
    constructor(
        private userService: UserService,
        private roomService: RoomService
    ) {}
}
```

### **Event-Driven Architecture**
Services communicate via events:
```typescript
// Publish events
api.broadcast('user.created', { userId, userData });

// Subscribe to events
api.on('user.created', async (data) => {
    // Handle user creation
});
```

### **Service Isolation**
Each service is isolated and can run independently:
- **Monolithic**: All services in same process
- **Microservices**: Services in separate processes

## 🔧 Development Guidelines

### **Creating New Services**
1. Create service directory: `services/new-service/`
2. Implement service class: `service.ts`
3. Add to registration: `startup.ts`
4. Add tests: `__tests__/`
5. Add documentation: `README.md`

### **Service Best Practices**
- **Single Responsibility**: Each service has one clear purpose
- **Interface Implementation**: Implement required service interfaces
- **Error Handling**: Proper error handling and logging
- **Testing**: Comprehensive unit and integration tests
- **Documentation**: Clear API documentation

## 📊 Monitoring & Debugging

### **Service Health Checks**
```typescript
// Check service status
const serviceStatus = await api.getServiceStatus('service-name');

// Monitor service performance
const metrics = await api.getServiceMetrics('service-name');
```

### **Service Logging**
```typescript
// Service-specific logging
Logger.info('Service operation completed', { service: 'ServiceName' });
Logger.error('Service error occurred', { error, context });
```

## 🎯 Key Takeaways

1. **Modular Design**: Each service handles specific functionality
2. **Scalable Architecture**: Supports both monolithic and microservices
3. **Clear Interfaces**: Well-defined service contracts
4. **Event-Driven**: Services communicate via events
5. **Testable**: Each service can be tested independently

The services architecture provides a **scalable**, **maintainable**, and **testable** foundation for Rocket.Chat's functionality. 