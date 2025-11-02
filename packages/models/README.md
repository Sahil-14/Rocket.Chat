# @rocket.chat/models

## Overview

The `models` package is the **data access layer foundation** for Rocket.Chat, providing a comprehensive abstraction over MongoDB collections with type-safe operations, advanced querying capabilities, and real-time change tracking. This package implements the Repository pattern with MongoDB-specific optimizations, offering a clean API for all database operations while maintaining full TypeScript type safety.

## 🎯 **Purpose & Role**

### **1. Data Access Layer**
- Provides type-safe MongoDB operations for all Rocket.Chat entities
- Implements the Repository pattern with MongoDB-specific optimizations
- Offers advanced querying, indexing, and aggregation capabilities
- Handles database migrations, schema validation, and data integrity

### **2. Real-time Data Synchronization**
- Implements MongoDB Change Streams for real-time updates
- Provides database watchers for live data synchronization
- Supports WebSocket integration for instant client updates
- Enables reactive UI updates based on database changes

### **3. Performance Optimization**
- Implements efficient indexing strategies for all collections
- Provides query optimization and caching mechanisms
- Supports read replicas and secondary preferred reads
- Offers bulk operations and batch processing capabilities

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Service Layer │◄──►│   Models Layer   │◄──►│   MongoDB       │
│   (Core)        │    │   (Repository)   │    │   (Database)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Change Streams      │
                    │   • Real-time updates │
                    │   • Event broadcasting│
                    │   • WebSocket sync    │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **80+ Model Classes** covering all Rocket.Chat entities
- **Type-safe operations** with full TypeScript support
- **Real-time change tracking** via MongoDB Change Streams
- **Advanced querying** with aggregation pipelines
- **Performance optimized** with strategic indexing

## 🔧 **Core Components**

### **1. BaseRaw Class (`src/models/BaseRaw.ts`)**
The foundation class that all models extend:

```typescript
export abstract class BaseRaw<T, C = DefaultFields<T>> {
  protected db: Db;
  protected collection: Collection<T>;
  protected trash?: Collection<RocketChatRecordDeleted<T>>;
  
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
}
```

### **2. Model Classes (`src/models/`)**
Comprehensive model implementations for all entities:

```typescript
// Core models
UsersRaw              // User management and authentication
RoomsRaw              // Channel, group, and DM management
MessagesRaw           // Message handling and threading
SubscriptionsRaw      // User-room relationships

// Communication models
SessionsRaw           // User session management
VideoConferenceRaw    // Video calling data
VoipRoomRaw          // Voice over IP rooms

// Enterprise models
LivechatRoomsRaw      // Customer support rooms
LivechatVisitorsRaw   // External visitor management
LivechatAgentsRaw     // Support agent management
LivechatInquiryRaw    // Customer inquiries

// System models
SettingsRaw           // System configuration
StatisticsRaw         // Usage analytics
PermissionsRaw        // Access control
RolesRaw             // User roles and permissions
```

### **3. Database Watcher (`src/DatabaseWatcher.ts`)**
Real-time change tracking system:

```typescript
export class DatabaseWatcher {
  // Watch specific collections for changes
  watchCollection<T>(collection: string, callback: (change: ChangeStreamDocument<T>) => void): void;
  
  // Watch multiple collections
  watchCollections(collections: string[], callback: (change: any) => void): void;
  
  // Process change stream events
  processChange(change: ChangeStreamDocument<any>): void;
  
  // Broadcast changes to connected clients
  broadcastChange(collection: string, operation: string, document: any): void;
}
```

## 📁 **Model Categories**

### **🧑‍💼 Core Business Models**
- **Users**: User management, profiles, authentication, roles
- **Rooms**: Channel creation, management, subscriptions, permissions
- **Messages**: Message handling, threading, reactions, editing
- **Subscriptions**: User-room relationships, notifications, preferences

### **🔐 Security & Authentication**
- **Sessions**: User session management and tracking
- **Permissions**: Access control and authorization
- **Roles**: User roles and capabilities
- **OAuth**: Third-party authentication tokens

### **💬 Communication Features**
- **VideoConference**: Video calling session data
- **VoipRoom**: Voice over IP room management
- **PushToken**: Mobile and web notification tokens
- **MessageReads**: Message read receipts

### **🎧 Omnichannel & Customer Service**
- **LivechatRooms**: Customer support conversations
- **LivechatVisitors**: External visitor management
- **LivechatAgents**: Support agent data
- **LivechatInquiry**: Customer inquiry tracking
- **LivechatDepartment**: Department organization
- **LivechatBusinessHours**: Support hours management

### **⚙️ System & Configuration**
- **Settings**: System configuration and preferences
- **Statistics**: Usage analytics and metrics
- **Integrations**: External service connections
- **Imports**: Data migration and import tracking

### **🔧 Platform Services**
- **Apps**: Third-party app data
- **Federation**: Server federation data
- **Team**: Team structures and hierarchies
- **Uploads**: File upload management

## 🚀 **Usage Examples**

### **Basic CRUD Operations**
```typescript
import { Users, Rooms, Messages } from '@rocket.chat/models';

// Create a new user
const user = await Users.create({
  username: 'john.doe',
  email: 'john@example.com',
  name: 'John Doe',
  active: true,
  roles: ['user']
});

// Find a room by name
const room = await Rooms.findOne({ name: 'general' });

// Send a message
const message = await Messages.create({
  rid: room._id,
  msg: 'Hello world!',
  u: { _id: user._id, username: user.username, name: user.name },
  ts: new Date()
});
```

### **Advanced Querying**
```typescript
import { Users, Messages } from '@rocket.chat/models';

// Find users with pagination
const users = await Users.findPaginated(
  { active: true },
  { 
    sort: { createdAt: -1 },
    limit: 20,
    skip: 0
  }
);

// Complex aggregation query
const messageStats = await Messages.aggregate([
  { $match: { rid: roomId } },
  { $group: { 
    _id: { $dateToString: { format: "%Y-%m-%d", date: "$ts" } },
    count: { $sum: 1 }
  }},
  { $sort: { _id: 1 } }
]);
```

### **Real-time Change Tracking**
```typescript
import { DatabaseWatcher } from '@rocket.chat/models';

// Watch for user changes
const watcher = new DatabaseWatcher();
watcher.watchCollection('users', (change) => {
  if (change.operationType === 'insert') {
    console.log('New user created:', change.fullDocument);
  } else if (change.operationType === 'update') {
    console.log('User updated:', change.documentKey);
  }
});

// Watch multiple collections
watcher.watchCollections(['users', 'rooms', 'messages'], (change) => {
  // Handle changes from any watched collection
  broadcastToClients(change);
});
```

### **Bulk Operations**
```typescript
import { Users, Messages } from '@rocket.chat/models';

// Bulk insert users
const users = await Users.insertMany([
  { username: 'user1', email: 'user1@example.com' },
  { username: 'user2', email: 'user2@example.com' },
  { username: 'user3', email: 'user3@example.com' }
]);

// Bulk update messages
await Messages.updateMany(
  { rid: roomId, 'u.username': oldUsername },
  { $set: { 'u.username': newUsername } }
);
```

## 🔗 **Model Communication Patterns**

### **1. Service Integration**
```typescript
import { Users, Rooms } from '@rocket.chat/models';

// Services use models for data access
class UserService {
  async createUser(userData: IUser): Promise<IUser> {
    return await Users.create(userData);
  }
  
  async findUserById(userId: string): Promise<IUser | null> {
    return await Users.findOneById(userId);
  }
  
  async updateUserStatus(userId: string, status: UserStatus): Promise<void> {
    await Users.updateOne(
      { _id: userId },
      { $set: { status } }
    );
  }
}
```

### **2. Real-time Updates**
```typescript
import { DatabaseWatcher } from '@rocket.chat/models';

// Real-time data synchronization
class RealTimeService {
  private watcher: DatabaseWatcher;
  
  constructor() {
    this.watcher = new DatabaseWatcher();
    this.setupWatchers();
  }
  
  private setupWatchers(): void {
    // Watch for message changes
    this.watcher.watchCollection('messages', (change) => {
      if (change.operationType === 'insert') {
        this.broadcastMessage(change.fullDocument);
      }
    });
    
    // Watch for user status changes
    this.watcher.watchCollection('users', (change) => {
      if (change.operationType === 'update' && change.updateDescription?.updatedFields?.status) {
        this.broadcastUserStatus(change.documentKey._id, change.updateDescription.updatedFields.status);
      }
    });
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports and model registration
├── DatabaseWatcher.ts          # Real-time change tracking
├── modelClasses.ts             # Model class definitions
├── proxify.ts                  # Service proxy utilities
├── updater.ts                  # Update operation utilities
├── readSecondaryPreferred.ts   # Read replica utilities
├── watchCollections.ts         # Collection watching utilities
├── convertChangeStreamPayload.ts # Change stream processing
├── convertOplogPayload.ts     # Oplog processing utilities
│
├── models/                     # Individual model implementations
│   ├── BaseRaw.ts             # Base model class
│   ├── Users.ts               # User management (3,427 lines)
│   ├── Rooms.ts               # Room management (2,218 lines)
│   ├── Messages.ts            # Message handling (1,831 lines)
│   ├── Subscriptions.ts       # User-room relationships (2,056 lines)
│   ├── Sessions.ts            # Session management (1,630 lines)
│   ├── Settings.ts            # System configuration (255 lines)
│   ├── Permissions.ts         # Access control (68 lines)
│   ├── Roles.ts               # User roles (276 lines)
│   ├── LivechatRooms.ts       # Customer support (2,812 lines)
│   ├── LivechatVisitors.ts    # Visitor management
│   ├── LivechatAgents.ts      # Agent management
│   ├── VideoConference.ts     # Video calling (306 lines)
│   ├── VoipRoom.ts            # Voice over IP (184 lines)
│   ├── Statistics.ts          # Analytics (91 lines)
│   ├── Team.ts                # Team structures (223 lines)
│   ├── TeamMember.ts          # Team members (201 lines)
│   ├── Apps.ts                # App management
│   ├── FederationEvents.ts    # Federation (4.6KB)
│   ├── FederationKeys.ts      # Federation keys (1.8KB)
│   ├── FederationServers.ts   # Federation servers
│   ├── FederationRoomEvents.ts # Federation rooms (4.0KB)
│   ├── MatrixBridgedRoom.ts   # Matrix integration (46 lines)
│   ├── MatrixBridgedUser.ts   # Matrix users (61 lines)
│   ├── OAuthApps.ts           # OAuth applications (55 lines)
│   ├── OAuthAccessTokens.ts   # OAuth tokens (35 lines)
│   ├── OAuthAuthCodes.ts      # OAuth codes (20 lines)
│   ├── OAuthRefreshTokens.ts  # OAuth refresh (20 lines)
│   ├── PushToken.ts           # Push notifications (33 lines)
│   ├── MessageReads.ts        # Read receipts (63 lines)
│   ├── NotificationQueue.ts   # Notification queue (103 lines)
│   ├── Nps.ts                 # Net Promoter Score (99 lines)
│   ├── NpsVote.ts             # NPS votes (114 lines)
│   ├── Reports.ts             # System reports (22 lines)
│   ├── ServerEvents.ts        # Server events (113 lines)
│   ├── LoginServiceConfiguration.ts # Auth config (58 lines)
│   ├── SmarshHistory.ts       # Compliance (12 lines)
│   ├── Trash.ts               # Soft deletes (23 lines)
│   ├── Uploads.ts             # File uploads (84 lines)
│   ├── UserDataFiles.ts       # User files (35 lines)
│   ├── UsersSessions.ts       # User sessions (132 lines)
│   ├── WebdavAccounts.ts      # WebDAV integration (44 lines)
│   ├── WorkspaceCredentials.ts # Workspace auth (48 lines)
│   ├── Banners.ts             # System banners (2.4KB)
│   ├── BannersDismiss.ts      # Banner dismissals (1.4KB)
│   ├── CalendarEvent.ts       # Calendar integration (5.7KB)
│   ├── CredentialTokens.ts    # Credential management (1.1KB)
│   ├── CronHistoryModel.ts    # Scheduled tasks (492B)
│   ├── CustomSounds.ts        # Custom sounds (1.3KB)
│   ├── CustomUserStatus.ts    # Custom statuses (1.8KB)
│   ├── EmailInbox.ts          # Email integration (1.5KB)
│   ├── EmailMessageHistory.ts # Email history (869B)
│   ├── EmojiCustom.ts         # Custom emojis (2.2KB)
│   ├── ExportOperations.ts    # Data exports (2.1KB)
│   ├── FreeSwitchChannel.ts   # FreeSWITCH integration (2.9KB)
│   ├── FreeSwitchChannelEvent.ts # FreeSWITCH events (1.4KB)
│   ├── FreeSwitchChannelEventDelta.ts # FreeSWITCH deltas (1.0KB)
│   ├── ImportData.ts          # Data imports (2.6KB)
│   ├── Imports.ts             # Import tracking (1.8KB)
│   ├── InstanceStatus.ts      # Instance monitoring (1.5KB)
│   ├── IntegrationHistory.ts  # Integration logs (1.5KB)
│   ├── Integrations.ts        # External integrations (1.9KB)
│   ├── AppsTokens.ts          # App authentication (861B)
│   ├── Avatars.ts             # Avatar management (729B)
│   ├── Analytics.ts           # Analytics data (7.7KB)
│   ├── AppLogsModel.ts        # App logging (1.6KB)
│   ├── AppsPersistence.ts     # App data persistence (594B)
│   └── [...many more specialized models]
│
└── dummy/                     # Mock data and testing utilities
    └── [...test utilities]
```

## 🗑️ **Trash System (Soft Deletion)**

Rocket.Chat implements a sophisticated **soft deletion** system that allows records to be "deleted" without permanently removing them from the database. This provides data recovery capabilities, audit trails, and compliance with data retention requirements.

### **What is Soft Delete?**

Instead of permanently removing records, the trash system:
- **Moves** deleted records to a special `rocketchat__trash` collection
- **Preserves** all original data with additional metadata
- **Enables** recovery of accidentally deleted records
- **Maintains** audit trails for compliance

### **Trash Record Structure**
```typescript
interface RocketChatRecordDeleted<T> {
    _id: string;                    // Original document ID
    _updatedAt: Date;               // When it was last updated
    _deletedAt: Date;               // When it was deleted
    __collection__: string;         // Original collection name
    // ... all original document fields preserved
}
```

### **Trash Collection Setup**
```typescript
// TrashRaw class manages the trash collection
export class TrashRaw extends BaseRaw<RocketChatRecordDeleted<any>> {
    constructor(db: Db) {
        super(db, 'rocketchat__trash', undefined, {
            collectionNameResolver(name) {
                return name;
            },
        });
    }
    
    // Optimized indexes for trash operations
    protected modelIndexes(): IndexDescription[] {
        return [
            { key: { __collection__: 1 } },                    // Find by collection
            { key: { _deletedAt: 1 }, expireAfterSeconds: 60 * 60 * 24 * 30 }, // Auto-delete after 30 days
            { key: { rid: 1, __collection__: 1, _deletedAt: 1 } }, // Room-specific queries
        ];
    }
}
```

### **Soft Delete Process**
```typescript
// When deleteOne is called on a model with trash support
async deleteOne(filter: Filter<T>, options?: DeleteOptions): Promise<DeleteResult> {
    if (!this.trash) {
        // No trash collection - perform hard delete
        return this.col.deleteOne(filter, options);
    }

    // Find the document to be deleted
    const doc = await this.findOne(filter);
    
    if (doc) {
        const { _id, ...record } = doc;
        
        // Create trash record with metadata
        const trash: TDeleted = {
            ...record,                    // All original fields
            _deletedAt: new Date(),       // Deletion timestamp
            __collection__: this.name,    // Original collection name
        } as unknown as TDeleted;
        
        // Insert into trash collection (upsert to handle duplicates)
        await this.trash?.updateOne(
            { _id } as Filter<TDeleted>, 
            { $set: trash } as UpdateFilter<TDeleted>, 
            { upsert: true }
        );
    }
    
    // Remove from original collection
    return this.col.deleteOne(filter, options);
}
```

### **Trash Operations**

#### **1. Finding Deleted Records**
```typescript
// Find all deleted records
trashFind<P extends TDeleted>(
    query: Filter<TDeleted>,
    options?: FindOptions<P extends TDeleted ? TDeleted : P>,
): FindCursor<WithId<TDeleted>> | undefined;

// Find specific deleted record by ID
trashFindOneById(_id: TDeleted['_id']): Promise<TDeleted | null>;

// Find records deleted after a specific date
trashFindDeletedAfter(deletedAt: Date): FindCursor<WithId<TDeleted>>;

// Find paginated deleted records
trashFindPaginatedDeletedAfter<P extends Document = TDeleted>(
    deletedAt: Date,
    query?: Filter<TDeleted>,
    options?: FindOptions<P extends TDeleted ? TDeleted : P>,
): FindPaginated<FindCursor<WithId<TDeleted>>>;
```

#### **2. Real-World Examples**
```typescript
// Delete a user (moves to trash)
await userModel.deleteOne({ _id: "user123" });

// Original user record is removed from 'users' collection
// But a copy is saved in 'rocketchat__trash' collection:
{
    _id: "user123",
    name: "John Doe",
    email: "john@example.com",
    _deletedAt: new Date("2024-01-15T10:30:00Z"),
    __collection__: "users"
}

// Find all deleted users
const deletedUsers = await userModel.trashFind({ __collection__: "users" });

// Find users deleted after a specific date
const recentDeletions = await userModel.trashFindDeletedAfter(
    new Date("2024-01-01")
);

// Find specific deleted user
const deletedUser = await userModel.trashFindOneById("user123");
```

#### **3. Data Recovery**
```typescript
// Accidentally deleted a user? Recover it!
const deletedUser = await userModel.trashFindOneById("user123");
if (deletedUser) {
    // Remove trash metadata
    const { _deletedAt, __collection__, ...userData } = deletedUser;
    
    // Restore to original collection
    await userModel.insertOne(userData);
    
    // Remove from trash
    await trashModel.deleteOne({ _id: "user123" });
}
```

#### **4. Audit Trail**
```typescript
// Track when records were deleted
const auditLog = await userModel.trashFind({
    __collection__: "users",
    _deletedAt: { $gte: new Date("2024-01-01") }
});

console.log(`Deleted ${auditLog.length} users in January 2024`);

// Get deletion statistics
const deletionStats = await userModel.trashFind({
    __collection__: "users"
}).toArray();

const statsByMonth = deletionStats.reduce((acc, record) => {
    const month = record._deletedAt.toISOString().substring(0, 7);
    acc[month] = (acc[month] || 0) + 1;
    return acc;
}, {});
```

### **Model Configuration with Trash**

#### **Models with Trash Support**
```typescript
// Models that support soft deletion
export class AvatarsRaw extends BaseUploadModelRaw implements IAvatarsModel {
    constructor(db: Db, trash?: Collection<RocketChatRecordDeleted<IAvatar>>) {
        super(db, 'avatars', trash);  // Pass trash collection
    }
}

export class UsersRaw extends BaseRaw<IUser> implements IUsersModel {
    constructor(db: Db, trash?: Collection<RocketChatRecordDeleted<IUser>>) {
        super(db, 'users', trash);    // Pass trash collection
    }
}
```

#### **Models without Trash (Hard Delete Only)**
```typescript
// Models that only support hard deletion
export class SomeModel extends BaseRaw<ISomeModel> {
    constructor(db: Db) {
        super(db, 'some_collection'); // No trash parameter
    }
}
```

### **Trash Collection Benefits**

#### **1. Data Safety**
- **Recovery**: Accidentally deleted records can be restored
- **Backup**: Trash acts as a temporary backup system
- **Rollback**: Changes can be reverted if needed

#### **2. Compliance & Legal**
- **Audit Trail**: Track when and what was deleted
- **Data Retention**: Meet legal requirements for data retention
- **Forensics**: Investigate data changes and deletions

#### **3. Performance**
- **Auto-cleanup**: Trash records expire after 30 days
- **Indexed Queries**: Optimized indexes for trash operations
- **Efficient Storage**: Only stores necessary metadata

#### **4. User Experience**
- **Undo Operations**: Users can recover deleted content
- **Data Recovery**: Admins can restore accidentally deleted data
- **Peace of Mind**: Data is never truly lost

### **Trash Collection Structure**
```
rocketchat__trash collection:
├── _id: "user123"                    // Original document ID
├── name: "John Doe"                  // Original fields preserved
├── email: "john@example.com"
├── _deletedAt: Date                  // When deleted
├── __collection__: "users"           // Original collection
└── ... (all other original fields)
```

### **Best Practices**

#### **1. Regular Cleanup**
```typescript
// Clean up old trash records (handled automatically by TTL index)
// Records older than 30 days are automatically removed
{ key: { _deletedAt: 1 }, expireAfterSeconds: 60 * 60 * 24 * 30 }
```

#### **2. Monitoring Trash Size**
```typescript
// Monitor trash collection size
const trashStats = await trashCollection.aggregate([
    { $group: { 
        _id: "$__collection__", 
        count: { $sum: 1 },
        totalSize: { $sum: { $bsonSize: "$$ROOT" } }
    }}
]);
```

#### **3. Selective Recovery**
```typescript
// Implement recovery policies
const canRecover = (deletedRecord: RocketChatRecordDeleted<any>) => {
    const daysSinceDeletion = (Date.now() - deletedRecord._deletedAt.getTime()) / (1000 * 60 * 60 * 24);
    return daysSinceDeletion <= 7; // Only allow recovery within 7 days
};
```

## 🔄 **Model Lifecycle**

### **1. Model Registration**
```typescript
// Models are registered with the database
export function registerServiceModels(db: Db, trash?: Collection<RocketChatRecordDeleted<any>>): void {
  // Register all model instances
  Users = new UsersRaw(db, trash);
  Rooms = new RoomsRaw(db, trash);
  Messages = new MessagesRaw(db, trash);
  // ... register all models
}
```

### **2. Database Connection**
```typescript
// Models connect to MongoDB
const db = await MongoClient.connect(mongoUrl);
registerServiceModels(db, trashCollection);
```

### **3. Index Creation**
```typescript
// Models create their indexes
await Users.createIndexes();
await Rooms.createIndexes();
await Messages.createIndexes();
```

### **4. Change Stream Setup**
```typescript
// Real-time change tracking
const watcher = new DatabaseWatcher();
watcher.watchCollections(['users', 'rooms', 'messages']);
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Type Safety**
- **Compile-time validation** of all database operations
- **IntelliSense support** with full auto-completion
- **Refactoring safety** when changing data structures
- **Error prevention** through type checking

### **2. Performance**
- **Strategic indexing** for optimal query performance
- **Read replica support** for load distribution
- **Bulk operations** for efficient data processing
- **Change streams** for real-time updates

### **3. Maintainability**
- **Repository pattern** for clean separation of concerns
- **Consistent API** across all model operations
- **Easy testing** with mock data support
- **Clear documentation** through TypeScript types

### **4. Scalability**
- **Horizontal scaling** through read replicas
- **Efficient queries** with proper indexing
- **Bulk operations** for large datasets
- **Change streams** for real-time synchronization

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Backend Services**: All services use models for data access
- **API Layer**: REST APIs consume model operations
- **Real-time Communication**: WebSocket events use model changes
- **Mobile Apps**: Mobile APIs use the same model layer
- **Desktop App**: Electron app shares the same models

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "@rocket.chat/model-typings": "workspace:~",    // Model type definitions
    "@rocket.chat/random": "workspace:^",          // ID generation
    "@rocket.chat/rest-typings": "workspace:^",    // API types
    "@rocket.chat/sha256": "workspace:^",          // Cryptographic utilities
    "@rocket.chat/string-helpers": "^0.31.25",    // String utilities
    "@rocket.chat/tracing": "workspace:^",         // Distributed tracing
    "date-fns": "~4.1.0",                         // Date utilities
    "node-rsa": "^1.1.1"                          // RSA encryption
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Type Safety First**: All database operations are fully typed
- **Performance Optimization**: Strategic indexing and query optimization
- **Real-time Capabilities**: Change streams for live updates
- **Scalability**: Support for read replicas and horizontal scaling
- **Developer Experience**: Clean API with full IntelliSense support

The `models` package is the **foundation that provides reliable, performant, and type-safe data access** for the entire Rocket.Chat platform, ensuring that all parts of the system can efficiently interact with the database while maintaining data integrity and consistency. 