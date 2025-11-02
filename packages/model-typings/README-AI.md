# @rocket.chat/model-typings

## Overview

The `model-typings` package is the **database model interface foundation** for Rocket.Chat, providing comprehensive TypeScript interfaces for all database models, collection operations, and data access patterns. This package defines the contract between the data layer and business logic, ensuring type safety across all database operations while maintaining consistency with MongoDB patterns and Rocket.Chat's data architecture.

## 🎯 **Purpose & Role**

### **1. Database Model Contracts**
- Provides TypeScript interfaces for all database models and collections
- Ensures type safety for database operations and queries
- Maintains consistency between data layer and business logic
- Enables compile-time validation of database operations

### **2. MongoDB Integration**
- Defines interfaces compatible with MongoDB driver operations
- Provides type-safe query builders and aggregation pipelines
- Ensures proper typing for MongoDB-specific operations
- Supports MongoDB change streams and real-time updates

### **3. Data Access Patterns**
- Defines standard patterns for CRUD operations
- Provides interfaces for complex queries and aggregations
- Ensures consistent data access across all models
- Supports pagination, filtering, and sorting operations

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Business      │◄──►│   Model Typings  │◄──►│   Database      │
│   Logic         │    │   (Contracts)    │    │   (MongoDB)     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Model Interfaces    │
                    │   • CRUD Operations   │
                    │   • Query Patterns    │
                    │   • Aggregation       │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **50+ Model Interfaces** covering all database collections
- **MongoDB Compatible** with full driver support
- **Type-safe Operations** for all database patterns
- **Real-time Support** for change streams and updates
- **Comprehensive Coverage** of all Rocket.Chat entities

## 🔧 **Core Components**

### **1. Base Model Interface (`src/models/IBaseModel.ts`)**
Foundation interface for all database models:

```typescript
interface IBaseModel<T> {
  // Core CRUD operations
  findOneById(id: string): Promise<T | null>;
  findOne(query: Filter<T>): Promise<T | null>;
  find(query: Filter<T>): FindCursor<T>;
  insertOne(data: InsertionModel<T>): Promise<InsertOneResult<T>>;
  updateOne(query: Filter<T>, update: UpdateFilter<T>): Promise<UpdateResult>;
  deleteOne(query: Filter<T>): Promise<DeleteResult>;
  
  // Advanced operations
  findPaginated(query: Filter<T>, options?: FindOptions<T>): Promise<PaginatedResult<T>>;
  aggregate(pipeline: Document[]): AggregationCursor<T>;
  watch(callback: (change: ChangeStreamDocument<T>) => void): ChangeStream<T>;
  
  // Utility operations
  countDocuments(query: Filter<T>): Promise<number>;
  distinct(field: string, query?: Filter<T>): Promise<any[]>;
  createIndexes(): Promise<void>;
}
```

### **2. User Model Interface (`src/models/IUsersModel.ts`)**
Complete user management interface:

```typescript
interface IUsersModel extends IBaseModel<IUser> {
  // User-specific operations
  findOneByUsername(username: string): Promise<IUser | null>;
  findOneByEmail(email: string): Promise<IUser | null>;
  findActiveUsers(): Promise<IUser[]>;
  findUsersInRole(roleId: string): Promise<IUser[]>;
  
  // User status operations
  updateUserStatus(userId: string, status: UserStatus): Promise<void>;
  updateUserPresence(userId: string, presence: UserPresence): Promise<void>;
  
  // User authentication
  findOneByLoginToken(token: string): Promise<IUser | null>;
  updateLoginTokens(userId: string, tokens: string[]): Promise<void>;
  
  // User roles and permissions
  addUserToRole(userId: string, roleId: string): Promise<void>;
  removeUserFromRole(userId: string, roleId: string): Promise<void>;
  
  // Livechat operations
  findLivechatAgents(): Promise<IUser[]>;
  findAvailableAgents(departmentId?: string): Promise<IUser[]>;
  updateLivechatStatus(userId: string, status: LivechatAgentStatus): Promise<void>;
}
```

### **3. Room Model Interface (`src/models/IRoomsModel.ts`)**
Room and channel management interface:

```typescript
interface IRoomsModel extends IBaseModel<IRoom> {
  // Room-specific operations
  findOneByName(name: string): Promise<IRoom | null>;
  findPublicRooms(): Promise<IRoom[]>;
  findPrivateGroups(): Promise<IRoom[]>;
  findDirectMessages(userId: string): Promise<IRoom[]>;
  
  // Room membership
  addUserToRoom(roomId: string, userId: string): Promise<void>;
  removeUserFromRoom(roomId: string, userId: string): Promise<void>;
  findRoomMembers(roomId: string): Promise<IUser[]>;
  
  // Room settings
  updateRoomSettings(roomId: string, settings: Partial<IRoom>): Promise<void>;
  updateRoomType(roomId: string, type: RoomType): Promise<void>;
  
  // Room statistics
  getRoomStatistics(roomId: string): Promise<RoomStatistics>;
  countRoomMembers(roomId: string): Promise<number>;
}
```

### **4. Message Model Interface (`src/models/IMessagesModel.ts`)**
Message handling and chat functionality:

```typescript
interface IMessagesModel extends IBaseModel<IMessage> {
  // Message-specific operations
  findMessagesByRoom(roomId: string, options?: FindOptions<IMessage>): Promise<IMessage[]>;
  findMessageById(messageId: string): Promise<IMessage | null>;
  findThreadMessages(threadId: string): Promise<IMessage[]>;
  
  // Message creation
  createMessage(data: MessageCreationData): Promise<IMessage>;
  createSystemMessage(roomId: string, text: string): Promise<IMessage>;
  
  // Message updates
  updateMessage(messageId: string, updates: Partial<IMessage>): Promise<void>;
  deleteMessage(messageId: string, userId: string): Promise<void>;
  
  // Message reactions
  addReaction(messageId: string, reaction: string, userId: string): Promise<void>;
  removeReaction(messageId: string, reaction: string, userId: string): Promise<void>;
  
  // Message search
  searchMessages(query: string, roomId?: string): Promise<IMessage[]>;
  findMessagesByUser(userId: string): Promise<IMessage[]>;
}
```

### **5. Livechat Model Interfaces**
Customer service and livechat functionality:

```typescript
interface ILivechatRoomsModel extends IBaseModel<ILivechatRoom> {
  // Livechat room operations
  findLivechatRooms(visitorId: string): Promise<ILivechatRoom[]>;
  findActiveLivechatRooms(): Promise<ILivechatRoom[]>;
  findLivechatRoomByVisitor(visitorId: string): Promise<ILivechatRoom | null>;
  
  // Livechat routing
  assignAgentToRoom(roomId: string, agentId: string): Promise<void>;
  transferRoom(roomId: string, departmentId: string): Promise<void>;
  
  // Livechat statistics
  getLivechatStatistics(departmentId?: string): Promise<LivechatStatistics>;
  countActiveLivechatRooms(): Promise<number>;
}

interface ILivechatVisitorsModel extends IBaseModel<ILivechatVisitor> {
  // Visitor operations
  findVisitorByToken(token: string): Promise<ILivechatVisitor | null>;
  findVisitorByEmail(email: string): Promise<ILivechatVisitor | null>;
  
  // Visitor tracking
  updateVisitorStatus(visitorId: string, status: VisitorStatus): Promise<void>;
  trackVisitorActivity(visitorId: string, activity: VisitorActivity): Promise<void>;
}
```

## 📁 **Model Categories**

### **👤 User Management Models**
- **IUsersModel**: User CRUD and authentication
- **IUsersSessionsModel**: User session management
- **IRolesModel**: User roles and permissions
- **IPermissionsModel**: Permission definitions
- **ICustomUserStatusModel**: Custom status management

### **🏠 Room Management Models**
- **IRoomsModel**: Room and channel operations
- **ISubscriptionsModel**: User-room relationships
- **ITeamModel**: Team structures
- **ITeamMemberModel**: Team membership
- **IMessageReadsModel**: Message read receipts

### **💬 Messaging Models**
- **IMessagesModel**: Message handling and storage
- **IReadReceiptsModel**: Message read tracking
- **INotificationQueueModel**: Notification management
- **IPushTokenModel**: Push notification tokens

### **🎧 Livechat Models**
- **ILivechatRoomsModel**: Livechat room management
- **ILivechatVisitorsModel**: Visitor tracking
- **ILivechatDepartmentModel**: Department management
- **ILivechatAgentActivityModel**: Agent activity tracking
- **ILivechatInquiryModel**: Customer inquiries
- **ILivechatCustomFieldModel**: Custom field management

### **⚙️ System Models**
- **ISettingsModel**: System configuration
- **IStatisticsModel**: Usage analytics
- **ISessionsModel**: Session management
- **IMigrationsModel**: Database migrations
- **IInstanceStatusModel**: Instance monitoring

### **🔐 Security Models**
- **IOAuthAppsModel**: OAuth application management
- **IOAuthAccessTokensModel**: OAuth token storage
- **IOAuthAuthCodesModel**: OAuth authorization codes
- **IOAuthRefreshTokensModel**: OAuth refresh tokens
- **IAuditLogModel**: Security audit logs

### **📊 Analytics Models**
- **IAnalyticsModel**: Analytics data storage
- **IReportsModel**: Report generation
- **IStatisticsModel**: Statistical data
- **ICronHistoryModel**: Scheduled task history

## 🚀 **Usage Examples**

### **Basic Model Operations**
```typescript
import type { 
  IUsersModel, 
  IRoomsModel, 
  IMessagesModel 
} from '@rocket.chat/model-typings';

// Type-safe model operations
class UserService {
  constructor(private usersModel: IUsersModel) {}
  
  async createUser(userData: InsertionModel<IUser>): Promise<IUser> {
    const result = await this.usersModel.insertOne(userData);
    return result.insertedId;
  }
  
  async findUserByUsername(username: string): Promise<IUser | null> {
    return await this.usersModel.findOneByUsername(username);
  }
  
  async updateUserStatus(userId: string, status: UserStatus): Promise<void> {
    await this.usersModel.updateUserStatus(userId, status);
  }
  
  async findActiveUsers(): Promise<IUser[]> {
    return await this.usersModel.findActiveUsers();
  }
}
```

### **Complex Query Operations**
```typescript
import type { IRoomsModel, IMessagesModel } from '@rocket.chat/model-typings';

// Complex query patterns
class RoomService {
  constructor(
    private roomsModel: IRoomsModel,
    private messagesModel: IMessagesModel
  ) {}
  
  async getRoomWithMessages(roomId: string): Promise<{
    room: IRoom;
    messages: IMessage[];
    memberCount: number;
  }> {
    // Get room information
    const room = await this.roomsModel.findOneById(roomId);
    if (!room) throw new Error('Room not found');
    
    // Get recent messages
    const messages = await this.messagesModel.findMessagesByRoom(roomId, {
      sort: { ts: -1 },
      limit: 50
    });
    
    // Get member count
    const memberCount = await this.roomsModel.countRoomMembers(roomId);
    
    return { room, messages, memberCount };
  }
  
  async searchRooms(query: string, userId: string): Promise<IRoom[]> {
    return await this.roomsModel.find({
      $or: [
        { name: { $regex: query, $options: 'i' } },
        { fname: { $regex: query, $options: 'i' } }
      ],
      $or: [
        { t: 'c' }, // Public channels
        { t: 'p', 'u._id': userId } // Private groups user is member of
      ]
    }).toArray();
  }
}
```

### **Aggregation Pipeline Operations**
```typescript
import type { IMessagesModel, IUsersModel } from '@rocket.chat/model-typings';

// Advanced aggregation operations
class AnalyticsService {
  constructor(
    private messagesModel: IMessagesModel,
    private usersModel: IUsersModel
  ) {}
  
  async getMessageStatistics(roomId: string, startDate: Date, endDate: Date) {
    const pipeline = [
      { $match: { rid: roomId, ts: { $gte: startDate, $lte: endDate } } },
      { $group: {
        _id: { $dateToString: { format: "%Y-%m-%d", date: "$ts" } },
        messageCount: { $sum: 1 },
        uniqueUsers: { $addToSet: "$u._id" }
      }},
      { $project: {
        date: "$_id",
        messageCount: 1,
        uniqueUsers: { $size: "$uniqueUsers" }
      }},
      { $sort: { date: 1 } }
    ];
    
    return await this.messagesModel.aggregate(pipeline).toArray();
  }
  
  async getUserActivityStats(userId: string, days: number = 30) {
    const startDate = new Date();
    startDate.setDate(startDate.getDate() - days);
    
    const pipeline = [
      { $match: { 'u._id': userId, ts: { $gte: startDate } } },
      { $group: {
        _id: { $dateToString: { format: "%Y-%m-%d", date: "$ts" } },
        messageCount: { $sum: 1 },
        rooms: { $addToSet: "$rid" }
      }},
      { $project: {
        date: "$_id",
        messageCount: 1,
        uniqueRooms: { $size: "$rooms" }
      }},
      { $sort: { date: 1 } }
    ];
    
    return await this.messagesModel.aggregate(pipeline).toArray();
  }
}
```

### **Real-time Change Streams**
```typescript
import type { IUsersModel, IRoomsModel } from '@rocket.chat/model-typings';

// Real-time data synchronization
class RealTimeService {
  constructor(
    private usersModel: IUsersModel,
    private roomsModel: IRoomsModel
  ) {}
  
  setupUserPresenceWatcher(callback: (user: IUser) => void) {
    const changeStream = this.usersModel.watch([
      {
        $match: {
          'updateDescription.updatedFields.status': { $exists: true }
        }
      }
    ]);
    
    changeStream.on('change', (change) => {
      if (change.operationType === 'update') {
        callback(change.fullDocument);
      }
    });
    
    return changeStream;
  }
  
  setupRoomActivityWatcher(roomId: string, callback: (message: IMessage) => void) {
    const changeStream = this.roomsModel.watch([
      {
        $match: {
          'fullDocument.rid': roomId,
          operationType: 'insert'
        }
      }
    ]);
    
    changeStream.on('change', (change) => {
      callback(change.fullDocument);
    });
    
    return changeStream;
  }
}
```

### **Pagination and Filtering**
```typescript
import type { IUsersModel, IRoomsModel } from '@rocket.chat/model-typings';

// Pagination and filtering patterns
class DataService {
  constructor(
    private usersModel: IUsersModel,
    private roomsModel: IRoomsModel
  ) {}
  
  async getPaginatedUsers(
    page: number = 1,
    limit: number = 20,
    filters: Filter<IUser> = {}
  ): Promise<PaginatedResult<IUser>> {
    const skip = (page - 1) * limit;
    
    return await this.usersModel.findPaginated(filters, {
      sort: { createdAt: -1 },
      skip,
      limit
    });
  }
  
  async searchRoomsWithPagination(
    query: string,
    page: number = 1,
    limit: number = 20
  ): Promise<PaginatedResult<IRoom>> {
    const skip = (page - 1) * limit;
    
    const searchFilter: Filter<IRoom> = {
      $or: [
        { name: { $regex: query, $options: 'i' } },
        { fname: { $regex: query, $options: 'i' } }
      ]
    };
    
    return await this.roomsModel.findPaginated(searchFilter, {
      sort: { name: 1 },
      skip,
      limit
    });
  }
}
```

## 🔗 **Model Integration Patterns**

### **1. Service Layer Integration**
```typescript
// Service layer using model interfaces
class UserManagementService {
  constructor(
    private usersModel: IUsersModel,
    private rolesModel: IRolesModel,
    private permissionsModel: IPermissionsModel
  ) {}
  
  async createUserWithRole(userData: InsertionModel<IUser>, roleId: string): Promise<IUser> {
    // Create user
    const user = await this.usersModel.insertOne(userData);
    
    // Assign role
    await this.usersModel.addUserToRole(user.insertedId, roleId);
    
    // Get role permissions
    const role = await this.rolesModel.findOneById(roleId);
    if (role) {
      // Apply role permissions
      await this.applyRolePermissions(user.insertedId, role.permissions);
    }
    
    return user;
  }
  
  async deactivateUser(userId: string): Promise<void> {
    // Update user status
    await this.usersModel.updateOne(
      { _id: userId },
      { $set: { active: false, deactivatedAt: new Date() } }
    );
    
    // Remove from all roles
    const user = await this.usersModel.findOneById(userId);
    if (user && user.roles) {
      for (const roleId of user.roles) {
        await this.usersModel.removeUserFromRole(userId, roleId);
      }
    }
  }
}
```

### **2. Transaction Support**
```typescript
// Transaction patterns with model interfaces
class TransactionService {
  constructor(
    private usersModel: IUsersModel,
    private roomsModel: IRoomsModel,
    private messagesModel: IMessagesModel
  ) {}
  
  async transferRoomOwnership(
    roomId: string,
    newOwnerId: string,
    oldOwnerId: string
  ): Promise<void> {
    const session = this.usersModel.startSession();
    
    try {
      await session.withTransaction(async () => {
        // Update room ownership
        await this.roomsModel.updateOne(
          { _id: roomId },
          { $set: { u: { _id: newOwnerId } } },
          { session }
        );
        
        // Remove old owner permissions
        await this.roomsModel.updateOne(
          { _id: roomId },
          { $pull: { 'u._id': oldOwnerId } },
          { session }
        );
        
        // Add new owner permissions
        await this.roomsModel.updateOne(
          { _id: roomId },
          { $push: { 'u._id': newOwnerId } },
          { session }
        );
        
        // Log the transfer
        await this.messagesModel.insertOne({
          rid: roomId,
          msg: `Room ownership transferred from ${oldOwnerId} to ${newOwnerId}`,
          ts: new Date(),
          u: { _id: 'system' }
        }, { session });
      });
    } finally {
      await session.endSession();
    }
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports
├── updater.ts                  # Update operation utilities
├── models/                     # Model interface definitions
│   ├── IBaseModel.ts          # Base model interface
│   ├── IUsersModel.ts         # User management (448 lines)
│   ├── IRoomsModel.ts         # Room management (319 lines)
│   ├── IMessagesModel.ts      # Message handling (299 lines)
│   ├── ISubscriptionsModel.ts # User-room relationships (331 lines)
│   ├── ISessionsModel.ts      # Session management (159 lines)
│   ├── ISettingsModel.ts      # System configuration (69 lines)
│   ├── IRolesModel.ts         # Role management (66 lines)
│   ├── IPermissionsModel.ts   # Permission management (14 lines)
│   ├── ITeamModel.ts          # Team management (109 lines)
│   ├── ITeamMemberModel.ts    # Team membership (90 lines)
│   ├── ILivechatRoomsModel.ts # Livechat rooms (298 lines)
│   ├── ILivechatVisitorsModel.ts # Livechat visitors (79 lines)
│   ├── ILivechatDepartmentModel.ts # Livechat departments (72 lines)
│   ├── ILivechatInquiryModel.ts # Livechat inquiries (53 lines)
│   ├── ILivechatAgentActivityModel.ts # Agent activity (lines)
│   ├── ILivechatBusinessHoursModel.ts # Business hours (lines)
│   ├── ILivechatContactsModel.ts # Livechat contacts (lines)
│   ├── ILivechatCustomFieldModel.ts # Custom fields (43 lines)
│   ├── ILivechatDepartmentAgentsModel.ts # Department agents (81 lines)
│   ├── ILivechatPriorityModel.ts # Livechat priorities (14 lines)
│   ├── ILivechatTagModel.ts   # Livechat tags (15 lines)
│   ├── ILivechatTriggerModel.ts # Livechat triggers (10 lines)
│   ├── ILivechatUnitModel.ts  # Livechat units (41 lines)
│   ├── ILivechatUnitMonitorsModel.ts # Unit monitors (14 lines)
│   ├── ILivechatServiceLevelAgreementsModel.ts # SLAs (17 lines)
│   ├── IVideoConferenceModel.ts # Video conferencing (74 lines)
│   ├── IVoipRoomModel.ts      # Voice over IP (47 lines)
│   ├── IMessageReadsModel.ts  # Message read receipts (13 lines)
│   ├── IReadReceiptsModel.ts  # Read receipts (25 lines)
│   ├── INotificationQueueModel.ts # Notification queue (13 lines)
│   ├── IPushTokenModel.ts     # Push notifications (11 lines)
│   ├── IUsersSessionsModel.ts # User sessions (19 lines)
│   ├── IUserDataFilesModel.ts # User files (10 lines)
│   ├── IUploadsModel.ts       # File uploads (18 lines)
│   ├── IWebdavAccountsModel.ts # WebDAV integration (25 lines)
│   ├── IWorkspaceCredentialsModel.ts # Workspace auth (11 lines)
│   ├── IOAuthAppsModel.ts     # OAuth applications (25 lines)
│   ├── IOAuthAccessTokensModel.ts # OAuth tokens (10 lines)
│   ├── IOAuthAuthCodesModel.ts # OAuth codes (9 lines)
│   ├── IOAuthRefreshTokensModel.ts # OAuth refresh (9 lines)
│   ├── ILoginServiceConfigurationModel.ts # Auth config (17 lines)
│   ├── IMatrixBridgeRoomModel.ts # Matrix integration (12 lines)
│   ├── IMatrixBridgeUserModel.ts # Matrix users (13 lines)
│   ├── IFreeSwitchChannelModel.ts # FreeSWITCH (lines)
│   ├── IFreeSwitchChannelEventModel.ts # FreeSWITCH events (lines)
│   ├── IFreeSwitchChannelEventDeltaModel.ts # FreeSWITCH deltas (lines)
│   ├── IPbxEventsModel.ts     # PBX events (11 lines)
│   ├── IStatisticsModel.ts    # Analytics (11 lines)
│   ├── IReportsModel.ts       # Reports (12 lines)
│   ├── IServerEventsModel.ts  # Server events (20 lines)
│   ├── IInstanceStatusModel.ts # Instance monitoring (lines)
│   ├── IIntegrationsModel.ts  # External integrations (lines)
│   ├── IIntegrationHistoryModel.ts # Integration logs (lines)
│   ├── IInvitesModel.ts       # Invitations (lines)
│   ├── IImportsModel.ts       # Data imports (lines)
│   ├── IImportDataModel.ts    # Import data (lines)
│   ├── IMigrationsModel.ts    # Database migrations (6 lines)
│   ├── IModerationReportsModel.ts # Content moderation (76 lines)
│   ├── INpsModel.ts           # Net Promoter Score (20 lines)
│   ├── INpsVoteModel.ts       # NPS votes (16 lines)
│   ├── IAnalyticsModel.ts     # Analytics data (lines)
│   ├── IAppLogsModel.ts       # App logging (lines)
│   ├── IAppsModel.ts          # App management (lines)
│   ├── IAppsPersistenceModel.ts # App data persistence (lines)
│   ├── IAppsTokensModel.ts    # App authentication (lines)
│   ├── IAuditLogModel.ts      # Security audit logs (lines)
│   ├── IAvatarsModel.ts       # Avatar management (lines)
│   ├── IBannersModel.ts       # System banners (lines)
│   ├── IBannersDismissModel.ts # Banner dismissals (lines)
│   ├── ICalendarEventModel.ts # Calendar integration (lines)
│   ├── ICannedResponseModel.ts # Canned responses (lines)
│   ├── ICredentialTokensModel.ts # Credential management (lines)
│   ├── ICronHistoryModel.ts   # Scheduled tasks (lines)
│   ├── ICustomSoundsModel.ts  # Custom sounds (lines)
│   ├── ICustomUserStatusModel.ts # Custom statuses (lines)
│   ├── IEmailInboxModel.ts    # Email integration (lines)
│   ├── IEmailMessageHistoryModel.ts # Email history (lines)
│   ├── IEmojiCustomModel.ts   # Custom emojis (lines)
│   ├── IExportOperationsModel.ts # Data exports (lines)
│   ├── IFederationKeysModel.ts # Federation keys (lines)
│   ├── IFederationRoomEventsModel.ts # Federation events (lines)
│   ├── IFederationServersModel.ts # Federation servers (lines)
│   └── [...many more specialized models]
```

## 🔄 **Model Lifecycle**

### **1. Model Definition**
```typescript
// Define model interface
interface IUsersModel extends IBaseModel<IUser> {
  findOneByUsername(username: string): Promise<IUser | null>;
  updateUserStatus(userId: string, status: UserStatus): Promise<void>;
}
```

### **2. Model Implementation**
```typescript
// Implement model interface
class UsersModel implements IUsersModel {
  constructor(private collection: Collection<IUser>) {}
  
  async findOneByUsername(username: string): Promise<IUser | null> {
    return await this.collection.findOne({ username });
  }
  
  async updateUserStatus(userId: string, status: UserStatus): Promise<void> {
    await this.collection.updateOne(
      { _id: userId },
      { $set: { status } }
    );
  }
}
```

### **3. Model Registration**
```typescript
// Register model with dependency injection
const usersModel = new UsersModel(db.collection('users'));
const roomsModel = new RoomsModel(db.collection('rooms'));
const messagesModel = new MessagesModel(db.collection('messages'));
```

### **4. Model Usage**
```typescript
// Use model in services
class UserService {
  constructor(private usersModel: IUsersModel) {}
  
  async createUser(userData: InsertionModel<IUser>): Promise<IUser> {
    return await this.usersModel.insertOne(userData);
  }
}
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Type Safety**
- **Compile-time Validation**: Catch database errors during development
- **IntelliSense Support**: Full auto-completion for database operations
- **Refactoring Safety**: Safe refactoring of database operations
- **Error Prevention**: Prevent runtime database errors

### **2. Developer Experience**
- **Clear Contracts**: Self-documenting database interfaces
- **IDE Support**: Rich IntelliSense and error detection
- **Consistent Patterns**: Unified database access patterns
- **Easy Testing**: Type-safe database testing and mocking

### **3. Database Quality**
- **MongoDB Integration**: Native MongoDB driver support
- **Performance**: Optimized query patterns and indexing
- **Scalability**: Support for sharding and replication
- **Real-time**: Change streams for live updates

### **4. Maintainability**
- **Separation of Concerns**: Clear separation between data and business logic
- **Testability**: Easy to mock and test database operations
- **Documentation**: Self-documenting database contracts
- **Evolution**: Safe database schema evolution

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Models Package**: Concrete implementations of these interfaces
- **Core Services**: Business logic using these model contracts
- **API Layer**: REST APIs consuming these model operations
- **Real-time**: Change streams for live data synchronization
- **Testing**: Mock implementations for testing

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@rocket.chat/core-typings": "workspace:^"    // Core type definitions
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Type Safety First**: All database operations are fully typed
- **MongoDB Integration**: Native support for MongoDB patterns
- **Performance Optimization**: Efficient query patterns and indexing
- **Developer Experience**: Clear contracts and rich IDE support
- **Real-time Capabilities**: Change streams for live updates

The `model-typings` package is the **foundation that ensures type safety and consistency** across all database operations in the Rocket.Chat ecosystem, providing developers with confidence in their data access patterns while maintaining high performance and reliability. 