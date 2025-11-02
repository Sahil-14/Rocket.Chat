# Publications Directory Documentation

## 📢 Meteor Publications Overview

The `publications/` directory contains all **Meteor publications** that provide real-time data subscriptions to clients. Publications enable reactive data flow where clients automatically receive updates when server-side data changes.

## 📁 Publications Directory Structure

```
publications/
├── index.ts                     # 🚀 Publications registration
├── messages.ts                   # 💬 Message publications
├── spotlight.ts                  # 🔍 Spotlight search publications
├── room/                        # 🏠 Room-related publications
│   ├── index.ts                 # Room publications orchestrator
│   ├── room.ts                  # Room data publications
│   ├── roomInfo.ts              # Room info publications
│   └── roomFiles.ts             # Room file publications
├── settings/                     # ⚙️ Settings publications
│   ├── index.ts                 # Settings publications orchestrator
│   ├── publicSettings.ts        # Public settings publications
│   └── privateSettings.ts       # Private settings publications
└── subscription/                 # 📋 Subscription publications
    ├── index.ts                 # Subscription publications orchestrator
    ├── subscription.ts          # User subscription publications
    └── subscriptionWithRoom.ts  # Subscription with room data
```

## 🔧 Core Publications Documentation

### **1. Message Publications** (`messages.ts`)
**Role**: Provides real-time message data to clients
- **Functionality**: Message streaming, history loading, reactive updates
- **Key Features**:
  - Real-time message delivery
  - Message history pagination
  - Thread message handling
  - Message reactions
  - File attachments

#### **Message Publication Types**
```typescript
// Core message publications
- 'room-messages': Room message stream
- 'room-messages-history': Historical messages
- 'thread-messages': Thread message stream
- 'direct-messages': Direct message stream
- 'channel-messages': Channel message stream
```

#### **Message Publication Implementation**
```typescript
// Room messages publication
Meteor.publish('room-messages', function(rid, limit = 50) {
    // Check room access
    if (!canAccessRoom(rid, this.userId)) {
        return this.ready();
    }
    
    // Publish messages
    return Messages.find(
        { rid },
        {
            limit,
            sort: { ts: -1 },
            fields: {
                _id: 1,
                rid: 1,
                ts: 1,
                u: 1,
                msg: 1,
                reactions: 1,
                attachments: 1,
                threadId: 1
            }
        }
    );
});
```

### **2. Spotlight Search Publications** (`spotlight.ts`)
**Role**: Provides search results for user and room discovery
- **Functionality**: User search, room search, global search
- **Key Features**:
  - User discovery
  - Room discovery
  - Search result pagination
  - Permission-based filtering

#### **Spotlight Search Types**
```typescript
// Spotlight search publications
- 'spotlight': General search results
- 'spotlight-users': User search results
- 'spotlight-rooms': Room search results
- 'spotlight-messages': Message search results
```

#### **Spotlight Implementation**
```typescript
// Spotlight search publication
Meteor.publish('spotlight', function(search, usernames, type, limit = 10) {
    // Validate search parameters
    if (!search || search.length < 2) {
        return this.ready();
    }
    
    // Search users
    if (type === 'users' || !type) {
        const users = Users.find(
            {
                username: { $regex: search, $options: 'i' },
                _id: { $ne: this.userId }
            },
            { limit: Math.ceil(limit / 2) }
        );
        
        this.added('spotlight-users', 'users', users.fetch());
    }
    
    // Search rooms
    if (type === 'rooms' || !type) {
        const rooms = Rooms.find(
            {
                name: { $regex: search, $options: 'i' },
                t: { $in: ['c', 'p'] }
            },
            { limit: Math.ceil(limit / 2) }
        );
        
        this.added('spotlight-rooms', 'rooms', rooms.fetch());
    }
    
    this.ready();
});
```

### **3. Room Publications** (`room/`)

#### **Room Data Publication** (`room.ts`)
**Role**: Provides room information and metadata
- **Functionality**: Room details, member lists, room settings
- **Key Features**:
  - Room information
  - Member management
  - Room settings
  - Room statistics

```typescript
// Room publication
Meteor.publish('room', function(rid) {
    // Check room access
    if (!canAccessRoom(rid, this.userId)) {
        return this.ready();
    }
    
    // Publish room data
    return Rooms.find(
        { _id: rid },
        {
            fields: {
                _id: 1,
                name: 1,
                t: 1,
                u: 1,
                topic: 1,
                description: 1,
                lastMessage: 1,
                usersCount: 1,
                ts: 1
            }
        }
    );
});
```

#### **Room Info Publication** (`roomInfo.ts`)
**Role**: Provides detailed room information
- **Functionality**: Room metadata, settings, permissions
- **Key Features**:
  - Room metadata
  - Room settings
  - Permission information
  - Room statistics

#### **Room Files Publication** (`roomFiles.ts`)
**Role**: Provides room file attachments
- **Functionality**: File metadata, upload information
- **Key Features**:
  - File metadata
  - Upload information
  - File permissions
  - File statistics

### **4. Settings Publications** (`settings/`)

#### **Public Settings Publication** (`publicSettings.ts`)
**Role**: Provides public application settings
- **Functionality**: Client-side settings, feature flags
- **Key Features**:
  - Public settings
  - Feature flags
  - Client configuration
  - UI settings

```typescript
// Public settings publication
Meteor.publish('public-settings', function() {
    return Settings.find(
        { public: true },
        {
            fields: {
                _id: 1,
                value: 1,
                type: 1,
                group: 1
            }
        }
    );
});
```

#### **Private Settings Publication** (`privateSettings.ts`)
**Role**: Provides private settings for authenticated users
- **Functionality**: User-specific settings, admin settings
- **Key Features**:
  - User settings
  - Admin settings
  - Private configuration
  - Permission-based settings

### **5. Subscription Publications** (`subscription/`)

#### **User Subscription Publication** (`subscription.ts`)
**Role**: Provides user room subscriptions
- **Functionality**: User room memberships, subscription data
- **Key Features**:
  - Room subscriptions
  - Subscription metadata
  - Unread counts
  - Last read timestamps

```typescript
// User subscriptions publication
Meteor.publish('user-subscriptions', function() {
    return Subscriptions.find(
        { 'u._id': this.userId },
        {
            fields: {
                _id: 1,
                rid: 1,
                name: 1,
                t: 1,
                unreadCount: 1,
                ls: 1,
                alert: 1,
                f: 1,
                ts: 1
            }
        }
    );
});
```

#### **Subscription with Room Data** (`subscriptionWithRoom.ts`)
**Role**: Provides subscriptions with room information
- **Functionality**: Combined subscription and room data
- **Key Features**:
  - Subscription data
  - Room information
  - Combined queries
  - Optimized data delivery

## 🔄 Publication Flow Patterns

### **Standard Publication Pattern**
```typescript
Meteor.publish('publication-name', function(params) {
    // 1. Authentication check
    if (!this.userId) {
        return this.ready();
    }
    
    // 2. Permission validation
    if (!hasPermission(this.userId, 'permission-name')) {
        return this.ready();
    }
    
    // 3. Query construction
    const query = buildQuery(params);
    
    // 4. Field selection
    const fields = selectFields();
    
    // 5. Publish data
    return Collection.find(query, {
        fields,
        sort: { createdAt: -1 },
        limit: 50
    });
});
```

### **Reactive Publication Pattern**
```typescript
// Reactive publication with dependencies
Meteor.publish('reactive-publication', function(params) {
    // Track dependencies
    this.autorun(() => {
        const user = Users.findOne(this.userId);
        const userRoles = user?.roles || [];
        
        // Reactive query based on user roles
        const query = { roles: { $in: userRoles } };
        
        return Collection.find(query);
    });
});
```

### **Composite Publication Pattern**
```typescript
// Composite publication with multiple collections
Meteor.publish('composite-publication', function(params) {
    // Publish multiple collections
    const roomCursor = Rooms.find({ _id: params.rid });
    const messageCursor = Messages.find({ rid: params.rid });
    const userCursor = Users.find({ _id: { $in: roomUserIds } });
    
    return [roomCursor, messageCursor, userCursor];
});
```

## 🏗️ Publication Architecture Patterns

### **Permission-Based Filtering**
```typescript
// Permission-based data filtering
const filterByPermissions = (userId, query) => {
    const user = Users.findOne(userId);
    const userRoles = user?.roles || [];
    
    // Add permission-based filters
    if (!hasPermission(userId, 'view-all-rooms')) {
        query.rid = { $in: getUserRoomIds(userId) };
    }
    
    return query;
};
```

### **Field Selection Optimization**
```typescript
// Optimized field selection
const selectOptimizedFields = (publicationType) => {
    const baseFields = { _id: 1 };
    
    switch (publicationType) {
        case 'messages':
            return {
                ...baseFields,
                rid: 1,
                ts: 1,
                u: 1,
                msg: 1,
                reactions: 1
            };
        case 'rooms':
            return {
                ...baseFields,
                name: 1,
                t: 1,
                u: 1,
                topic: 1,
                lastMessage: 1
            };
        default:
            return baseFields;
    }
};
```

### **Cursor Observation Pattern**
```typescript
// Cursor observation for reactive updates
const observeCursor = (cursor, publication) => {
    const handle = cursor.observeChanges({
        added: (id, fields) => {
            publication.added('collection-name', id, fields);
        },
        changed: (id, fields) => {
            publication.changed('collection-name', id, fields);
        },
        removed: (id) => {
            publication.removed('collection-name', id);
        }
    });
    
    publication.ready();
    publication.onStop(() => handle.stop());
};
```

## 🔧 Development Guidelines

### **Creating New Publications**
1. **Publication Structure**:
   ```typescript
   Meteor.publish('new-publication', function(params) {
       // Authentication check
       if (!this.userId) {
           return this.ready();
       }
       
       // Permission validation
       if (!hasPermission(this.userId, 'permission-name')) {
           return this.ready();
       }
       
       // Query construction
       const query = buildQuery(params);
       
       // Publish data
       return Collection.find(query, {
           fields: selectFields(),
           sort: { createdAt: -1 },
           limit: 50
       });
   });
   ```

2. **Publication Registration**:
   - Add to `publications/index.ts`
   - Import in main server file
   - Add to client-side subscriptions

### **Publication Best Practices**
- **Authentication**: Always check user authentication
- **Permission Validation**: Validate user permissions
- **Field Selection**: Only publish necessary fields
- **Performance**: Optimize queries and limit results
- **Security**: Filter data based on user permissions
- **Reactivity**: Use reactive queries when needed

## 📊 Publication Performance & Monitoring

### **Publication Performance Tracking**
```typescript
// Publication performance monitoring
const publicationMetrics = {
    subscriptionCount: this._sessionHandle?.subscriptions?.size || 0,
    dataSize: dataSize,
    queryTime: queryExecutionTime
};

// Log publication metrics
Logger.info('Publication active', {
    publication: 'publication-name',
    metrics: publicationMetrics
});
```

### **Publication Error Handling**
```typescript
// Publication error handling
Meteor.publish('publication-name', function(params) {
    try {
        // Publication logic
        return cursor;
    } catch (error) {
        Logger.error('Publication error', {
            publication: 'publication-name',
            error: error.message,
            userId: this.userId
        });
        
        return this.ready();
    }
});
```

## 🔍 Debugging & Troubleshooting

### **Publication Debugging**
```typescript
// Enable publication debugging
Logger.debug('Publication started', {
    publication: 'publication-name',
    userId: this.userId,
    params: params
});
```

### **Common Publication Issues**
1. **Permission Errors**: Check user permissions and room access
2. **Performance Issues**: Optimize queries and limit data
3. **Memory Leaks**: Properly handle cursor observation
4. **Reactivity Issues**: Check reactive dependencies
5. **Data Filtering**: Verify permission-based filtering

## 🎯 Key Takeaways

1. **Reactive Data**: Publications provide real-time reactive data
2. **Permission-Based**: All publications check user permissions
3. **Performance Optimized**: Field selection and query optimization
4. **Security**: Data filtering based on user access
5. **Scalable**: Efficient data delivery to multiple clients

The publications system provides **reactive**, **secure**, and **performant** real-time data delivery in Rocket.Chat. 