# Database Directory Documentation

## 🗄️ Database Operations Overview

The `database/` directory contains **database utilities and operations** that handle MongoDB interactions, data management, and database-specific functionality in Rocket.Chat. This includes read preferences, data cleanup, and database utilities.

## 📁 Database Directory Structure

```
database/
├── readSecondaryPreferred.ts     # 📖 Read preference configuration
├── trash.ts                      # 🗑️ Data cleanup utilities
└── utils.ts                      # 🔧 Database utility functions
```

## 🔧 Core Database Components Documentation

### **1. Read Secondary Preferred** (`readSecondaryPreferred.ts`)
**Role**: Database read preference configuration
- **Functionality**: Read from secondary nodes, load balancing, performance optimization
- **Key Features**:
  - Secondary read preference
  - Load balancing
  - Performance optimization
  - Failover handling

#### **Read Secondary Preferred Implementation**
```typescript
// Read secondary preferred configuration
import { MongoInternals } from 'meteor/mongo';

const { db } = MongoInternals.defaultRemoteCollectionDriver().mongo;

// Configure read preference for secondary nodes
const configureReadSecondaryPreferred = () => {
    // Set read preference to secondary preferred
    // This allows reads from secondary nodes when available
    // Falls back to primary if secondary is unavailable
    
    const readPreference = {
        readPreference: 'secondaryPreferred',
        readPreferenceTags: [],
        maxStalenessSeconds: 90
    };
    
    // Apply to all collections
    const collections = [
        'users',
        'rooms',
        'messages',
        'subscriptions',
        'settings',
        'uploads'
    ];
    
    collections.forEach(collectionName => {
        const collection = db.collection(collectionName);
        collection.readPreference = readPreference;
    });
    
    Logger.info('Database read preference configured for secondary preferred');
};

// Initialize read preference
configureReadSecondaryPreferred();
```

### **2. Database Trash Utilities** (`trash.ts`)
**Role**: Data cleanup and trash management
- **Functionality**: Soft delete, data recovery, cleanup operations
- **Key Features**:
  - Soft delete operations
  - Data recovery
  - Cleanup scheduling
  - Trash management

#### **Trash Utilities Implementation**
```typescript
// Database trash utilities
class DatabaseTrash {
    private trashCollection = 'trash';
    
    // Move document to trash (soft delete)
    async moveToTrash(collection: string, documentId: string, reason: string = 'deleted') {
        const document = await db.collection(collection).findOne({ _id: documentId });
        
        if (!document) {
            throw new Error('Document not found');
        }
        
        // Create trash entry
        const trashEntry = {
            _id: new ObjectId(),
            originalCollection: collection,
            originalId: documentId,
            document: document,
            deletedAt: new Date(),
            deletedBy: this.userId,
            reason: reason,
            metadata: {
                type: 'soft_delete',
                recoverable: true
            }
        };
        
        // Insert into trash
        await db.collection(this.trashCollection).insertOne(trashEntry);
        
        // Remove from original collection
        await db.collection(collection).deleteOne({ _id: documentId });
        
        Logger.info('Document moved to trash', {
            collection,
            documentId,
            reason
        });
    }
    
    // Recover document from trash
    async recoverFromTrash(trashId: string) {
        const trashEntry = await db.collection(this.trashCollection).findOne({ _id: trashId });
        
        if (!trashEntry) {
            throw new Error('Trash entry not found');
        }
        
        // Restore document to original collection
        await db.collection(trashEntry.originalCollection).insertOne(trashEntry.document);
        
        // Remove from trash
        await db.collection(this.trashCollection).deleteOne({ _id: trashId });
        
        Logger.info('Document recovered from trash', {
            originalCollection: trashEntry.originalCollection,
            originalId: trashEntry.originalId
        });
    }
    
    // Permanently delete from trash
    async permanentlyDelete(trashId: string) {
        const result = await db.collection(this.trashCollection).deleteOne({ _id: trashId });
        
        if (result.deletedCount === 0) {
            throw new Error('Trash entry not found');
        }
        
        Logger.info('Document permanently deleted from trash', { trashId });
    }
    
    // Clean old trash entries
    async cleanupOldTrash(daysOld: number = 30) {
        const cutoffDate = new Date();
        cutoffDate.setDate(cutoffDate.getDate() - daysOld);
        
        const result = await db.collection(this.trashCollection).deleteMany({
            deletedAt: { $lt: cutoffDate }
        });
        
        Logger.info('Old trash entries cleaned up', {
            deletedCount: result.deletedCount,
            cutoffDate
        });
    }
}
```

### **3. Database Utilities** (`utils.ts`)
**Role**: General database utility functions
- **Functionality**: Database helpers, query optimization, data manipulation
- **Key Features**:
  - Query optimization
  - Data manipulation
  - Database helpers
  - Performance utilities

#### **Database Utilities Implementation**
```typescript
// Database utility functions
class DatabaseUtils {
    // Optimize database queries
    static optimizeQuery(query: any, options: QueryOptions = {}) {
        const optimizedQuery = { ...query };
        
        // Add index hints if specified
        if (options.indexHint) {
            optimizedQuery.$hint = options.indexHint;
        }
        
        // Add projection if specified
        if (options.projection) {
            optimizedQuery.projection = options.projection;
        }
        
        // Add sort if specified
        if (options.sort) {
            optimizedQuery.sort = options.sort;
        }
        
        // Add limit if specified
        if (options.limit) {
            optimizedQuery.limit = options.limit;
        }
        
        return optimizedQuery;
    }
    
    // Batch database operations
    static async batchOperation(operations: BatchOperation[]) {
        const batchSize = 1000;
        const batches = [];
        
        // Split operations into batches
        for (let i = 0; i < operations.length; i += batchSize) {
            batches.push(operations.slice(i, i + batchSize));
        }
        
        // Execute batches
        for (const batch of batches) {
            await this.executeBatch(batch);
        }
    }
    
    // Execute batch operations
    private static async executeBatch(operations: BatchOperation[]) {
        const bulkOps = operations.map(op => {
            switch (op.type) {
                case 'insert':
                    return { insertOne: { document: op.document } };
                case 'update':
                    return { updateOne: { filter: op.filter, update: op.update } };
                case 'delete':
                    return { deleteOne: { filter: op.filter } };
                default:
                    throw new Error(`Unknown operation type: ${op.type}`);
            }
        });
        
        await db.collection(operations[0].collection).bulkWrite(bulkOps);
    }
    
    // Create database indexes
    static async createIndexes(collection: string, indexes: IndexDefinition[]) {
        for (const index of indexes) {
            try {
                await db.collection(collection).createIndex(index.keys, index.options);
                Logger.info('Index created', { collection, index: index.name });
            } catch (error) {
                Logger.error('Failed to create index', { collection, index: index.name, error });
            }
        }
    }
    
    // Get database statistics
    static async getDatabaseStats() {
        const stats = await db.stats();
        
        return {
            collections: stats.collections,
            dataSize: stats.dataSize,
            storageSize: stats.storageSize,
            indexes: stats.indexes,
            indexSize: stats.indexSize,
            avgObjSize: stats.avgObjSize,
            objects: stats.objects
        };
    }
    
    // Get collection statistics
    static async getCollectionStats(collectionName: string) {
        const stats = await db.collection(collectionName).stats();
        
        return {
            count: stats.count,
            size: stats.size,
            avgObjSize: stats.avgObjSize,
            storageSize: stats.storageSize,
            indexes: stats.nindexes,
            totalIndexSize: stats.totalIndexSize
        };
    }
    
    // Optimize collection
    static async optimizeCollection(collectionName: string) {
        try {
            await db.collection(collectionName).reIndex();
            Logger.info('Collection optimized', { collection: collectionName });
        } catch (error) {
            Logger.error('Failed to optimize collection', { collection: collectionName, error });
        }
    }
    
    // Compact collection
    static async compactCollection(collectionName: string) {
        try {
            await db.collection(collectionName).compact();
            Logger.info('Collection compacted', { collection: collectionName });
        } catch (error) {
            Logger.error('Failed to compact collection', { collection: collectionName, error });
        }
    }
}
```

## 🔄 Database Flow Patterns

### **Read Preference Pattern**
```typescript
// Read preference configuration pattern
const configureReadPreferences = () => {
    const readPreferences = {
        primary: { readPreference: 'primary' },
        secondary: { readPreference: 'secondary' },
        secondaryPreferred: { readPreference: 'secondaryPreferred' },
        nearest: { readPreference: 'nearest' }
    };
    
    // Configure based on environment
    const environment = process.env.NODE_ENV || 'development';
    const readPref = environment === 'production' ? 'secondaryPreferred' : 'primary';
    
    return readPreferences[readPref];
};
```

### **Batch Operation Pattern**
```typescript
// Batch operation pattern
const batchOperationPattern = async (operations: DatabaseOperation[]) => {
    const batchSize = 1000;
    const results = [];
    
    // Process operations in batches
    for (let i = 0; i < operations.length; i += batchSize) {
        const batch = operations.slice(i, i + batchSize);
        const batchResult = await processBatch(batch);
        results.push(batchResult);
    }
    
    return results;
};

const processBatch = async (batch: DatabaseOperation[]) => {
    const bulkOps = batch.map(op => {
        switch (op.operation) {
            case 'insert':
                return { insertOne: { document: op.document } };
            case 'update':
                return { updateOne: { filter: op.filter, update: op.update } };
            case 'delete':
                return { deleteOne: { filter: op.filter } };
        }
    });
    
    return await db.collection(batch[0].collection).bulkWrite(bulkOps);
};
```

### **Data Cleanup Pattern**
```typescript
// Data cleanup pattern
const dataCleanupPattern = async (collection: string, criteria: CleanupCriteria) => {
    const { age, status, limit } = criteria;
    
    // Find documents to cleanup
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - age);
    
    const query = {
        createdAt: { $lt: cutoffDate },
        status: status
    };
    
    // Delete documents
    const result = await db.collection(collection).deleteMany(query, { limit });
    
    Logger.info('Data cleanup completed', {
        collection,
        deletedCount: result.deletedCount,
        criteria
    });
    
    return result;
};
```

## 🏗️ Database Architecture Patterns

### **Connection Management Pattern**
```typescript
// Database connection management
class DatabaseConnectionManager {
    private connections: Map<string, any> = new Map();
    
    // Get database connection
    async getConnection(name: string = 'default') {
        if (!this.connections.has(name)) {
            const connection = await this.createConnection(name);
            this.connections.set(name, connection);
        }
        
        return this.connections.get(name);
    }
    
    // Create new connection
    private async createConnection(name: string) {
        const config = this.getConnectionConfig(name);
        return await MongoClient.connect(config.url, config.options);
    }
    
    // Close connection
    async closeConnection(name: string) {
        const connection = this.connections.get(name);
        if (connection) {
            await connection.close();
            this.connections.delete(name);
        }
    }
    
    // Close all connections
    async closeAllConnections() {
        for (const [name, connection] of this.connections) {
            await connection.close();
        }
        this.connections.clear();
    }
}
```

### **Query Optimization Pattern**
```typescript
// Query optimization pattern
class QueryOptimizer {
    // Optimize query with indexes
    static optimizeQuery(query: any, collection: string) {
        const optimizedQuery = { ...query };
        
        // Add index hints based on query
        const indexHint = this.getIndexHint(query, collection);
        if (indexHint) {
            optimizedQuery.$hint = indexHint;
        }
        
        // Add projection for efficiency
        optimizedQuery.projection = this.getProjection(query);
        
        return optimizedQuery;
    }
    
    // Get appropriate index hint
    private static getIndexHint(query: any, collection: string) {
        const indexes = this.getCollectionIndexes(collection);
        
        // Find best matching index
        for (const index of indexes) {
            if (this.indexMatchesQuery(index, query)) {
                return index.name;
            }
        }
        
        return null;
    }
    
    // Get efficient projection
    private static getProjection(query: any) {
        const projection = { _id: 1 };
        
        // Add fields that are likely needed
        if (query.rid) projection.rid = 1;
        if (query.u) projection.u = 1;
        if (query.ts) projection.ts = 1;
        
        return projection;
    }
}
```

### **Data Migration Pattern**
```typescript
// Data migration pattern
class DataMigration {
    // Migrate data with versioning
    static async migrateData(collection: string, migration: Migration) {
        const { version, up, down } = migration;
        
        // Check if migration already applied
        const applied = await this.isMigrationApplied(collection, version);
        if (applied) {
            Logger.info('Migration already applied', { collection, version });
            return;
        }
        
        try {
            // Apply migration
            await up();
            
            // Mark migration as applied
            await this.markMigrationApplied(collection, version);
            
            Logger.info('Migration applied successfully', { collection, version });
        } catch (error) {
            Logger.error('Migration failed', { collection, version, error });
            throw error;
        }
    }
    
    // Rollback migration
    static async rollbackMigration(collection: string, version: string) {
        const migration = await this.getMigration(collection, version);
        
        if (!migration) {
            throw new Error('Migration not found');
        }
        
        try {
            // Apply rollback
            await migration.down();
            
            // Mark migration as rolled back
            await this.markMigrationRolledBack(collection, version);
            
            Logger.info('Migration rolled back successfully', { collection, version });
        } catch (error) {
            Logger.error('Migration rollback failed', { collection, version, error });
            throw error;
        }
    }
}
```

## 🔧 Development Guidelines

### **Creating Database Operations**
1. **Operation Structure**:
   ```typescript
   // Database operation
   const databaseOperation = {
       collection: 'messages',
       operation: 'update',
       filter: { _id: messageId },
       update: { $set: { edited: true } },
       options: { upsert: false }
   };
   ```

2. **Batch Operations**:
   ```typescript
   // Batch operations
   const batchOperations = [
       { collection: 'users', operation: 'update', filter: { status: 'inactive' }, update: { $set: { lastSeen: new Date() } } },
       { collection: 'rooms', operation: 'update', filter: { t: 'c' }, update: { $inc: { usersCount: 1 } } }
   ];
   
   await DatabaseUtils.batchOperation(batchOperations);
   ```

### **Database Best Practices**
- **Index Optimization**: Create appropriate indexes for queries
- **Batch Operations**: Use batch operations for bulk data changes
- **Connection Management**: Properly manage database connections
- **Error Handling**: Comprehensive error handling for database operations
- **Performance Monitoring**: Monitor query performance and optimize

## 📊 Database Performance & Monitoring

### **Database Performance Tracking**
```typescript
// Database performance monitoring
const databaseMetrics = {
    queryCount: queryCount,
    averageQueryTime: averageQueryTime,
    slowQueries: slowQueriesCount,
    connectionCount: connectionCount,
    indexUsage: indexUsageStats
};

// Log database metrics
Logger.info('Database metrics', {
    metrics: databaseMetrics
});
```

### **Query Performance Monitoring**
```typescript
// Query performance monitoring
const queryMetrics = {
    totalQueries: totalQueries,
    slowQueries: slowQueries,
    averageResponseTime: averageResponseTime,
    indexHitRate: indexHitRate,
    cacheHitRate: cacheHitRate
};
```

## 🔍 Debugging & Troubleshooting

### **Database Debugging**
```typescript
// Enable database debugging
Logger.debug('Database operation', {
    operation: 'query',
    collection,
    query,
    executionTime,
    resultCount
});
```

### **Common Database Issues**
1. **Connection Issues**: Check database connectivity and connection limits
2. **Performance Issues**: Monitor query performance and optimize indexes
3. **Data Consistency**: Verify data integrity and consistency
4. **Memory Issues**: Monitor database memory usage and optimize
5. **Index Issues**: Check index usage and create missing indexes

## 🎯 Key Takeaways

1. **Read Preferences**: Optimize read performance with secondary nodes
2. **Batch Operations**: Efficient bulk data operations
3. **Data Management**: Proper data cleanup and trash management
4. **Performance Optimization**: Query optimization and index management
5. **Monitoring**: Comprehensive database monitoring and metrics

The database utilities provide **efficient**, **optimized**, and **reliable** database operations for Rocket.Chat. 