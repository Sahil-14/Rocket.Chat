# @rocket.chat/instance-status

## Overview

The `instance-status` package is the **instance monitoring foundation** for Rocket.Chat, providing a comprehensive system for tracking and managing multiple server instances in a distributed environment. This package implements a sophisticated instance monitoring system with full TypeScript support, offering everything from instance registration to health monitoring while maintaining consistency with Rocket.Chat's distributed architecture and cluster management capabilities.

## 🎯 **Purpose & Role**

### **1. Distributed Instance Management Foundation**
- Provides MongoDB-based instance registration and tracking
- Implements instance health monitoring and heartbeat management
- Offers type-safe instance APIs with comprehensive monitoring options
- Enables rapid development of distributed instance management systems

### **2. Instance Monitoring System**
- Delivers intuitive and accessible instance monitoring interfaces
- Implements automatic instance registration and cleanup
- Provides connection tracking and health status monitoring
- Ensures consistent instance management across distributed systems

### **3. Instance Architecture**
- Modular instance monitoring design for easy maintenance
- Comprehensive instance lifecycle management and monitoring
- MongoDB persistence for instance status and reliability
- Performance optimization for high-volume instance monitoring

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Instance       │◄──►│   MongoDB       │
│   Instances     │    │   Status         │    │   Database      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Instance Library    │
                   │   • Instance Reg      │
                   │   • Health Monitoring │
                   │   • Heartbeat Mgmt    │
                   │   • Connection Track  │
                   │   • Status Persistence│
                   │   • Lifecycle Mgmt    │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **1+ Core Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **MongoDB Integration** for instance status persistence
- **Heartbeat Management** with automatic cleanup
- **Connection Tracking** with real-time updates

## 🔧 **Core Components**

### **1. Instance Status Manager**
Main instance monitoring and management component:

```typescript
import type { IInstanceStatus } from '@rocket.chat/core-typings';
import { InstanceStatus as InstanceStatusModel } from '@rocket.chat/models';
import { v4 as uuidv4 } from 'uuid';

export class InstanceStatus {
  private static ID = uuidv4();
  private static currentInstance = {
    name: '',
    extraInformation: {},
  };
  private static pingInterval: NodeJS.Timeout | null = null;

  // Get unique instance ID
  public static id(): IInstanceStatus['_id'] {
    return this.ID;
  }

  // Start instance monitoring
  public static start(): void {
    this.stop();
    this.pingInterval = setInterval(
      async () => this.ping(), 
      this.defaultPingInterval * 1000
    );
  }

  // Stop instance monitoring
  public static stop(): void {
    if (!this.pingInterval) {
      return;
    }
    clearInterval(this.pingInterval);
    this.pingInterval = null;
  }

  // Register instance with MongoDB
  public static async registerInstance(
    name: string, 
    extraInformation: Partial<IInstanceStatus['extraInformation']>
  ): Promise<unknown> {
    await this.createIndexes();

    this.currentInstance.name = name;
    this.currentInstance.extraInformation = extraInformation;

    const result = await InstanceStatusModel.upsertInstance({
      _id: this.id(),
      pid: process.pid,
      name,
      extraInformation: extraInformation as IInstanceStatus['extraInformation'],
    });

    this.start();
    process.on('exit', this.onExit);

    return result;
  }

  // Unregister instance from MongoDB
  public static async unregisterInstance(): Promise<unknown> {
    try {
      const result = await InstanceStatusModel.removeInstanceById(this.id());
      this.stop();
      process.removeListener('exit', this.onExit);
      return result;
    } catch (e) {
      return e;
    }
  }

  // Update instance connections count
  public static async updateConnections(connections: number): Promise<void> {
    await InstanceStatusModel.updateConnections(this.id(), connections);
  }

  // Send heartbeat to MongoDB
  private static async ping(): Promise<void> {
    const result = await InstanceStatusModel.setDocumentHeartbeat(this.ID);

    if (result.modifiedCount === 0) {
      await this.registerInstance(
        this.currentInstance.name, 
        this.currentInstance.extraInformation
      );
    }
  }

  // Handle process exit
  private static async onExit(): Promise<void> {
    await this.unregisterInstance();
  }

  // Create MongoDB indexes for TTL
  private static async createIndexes(): Promise<void> {
    await InstanceStatusModel.col
      .indexes()
      .catch(() => [])
      .then((result) =>
        result.some((index) => {
          if (index.key && index.key._updatedAt === 1) {
            if (index.expireAfterSeconds !== this.indexExpire && index.name) {
              InstanceStatusModel.col.dropIndex(index.name);
              return false;
            }
            return true;
          }
          return false;
        }),
      )
      .then((created) => {
        if (!created) {
          InstanceStatusModel.col.createIndex(
            { _updatedAt: 1 }, 
            { expireAfterSeconds: this.indexExpire }
          );
        }
      });
  }

  // Configuration constants
  public static readonly defaultPingInterval = parseInt(
    String(process.env.MULTIPLE_INSTANCES_PING_INTERVAL)
  ) || 10;
  
  public static readonly indexExpire = (
    parseInt(String(process.env.MULTIPLE_INSTANCES_EXPIRE)) || 
    Math.ceil((this.defaultPingInterval * 3) / 60)
  ) * 60;
}
```

### **2. Instance Registration**
Instance registration with automatic cleanup:

```typescript
// Register a new instance
const registerInstance = async (
  name: string, 
  extraInformation: Partial<IInstanceStatus['extraInformation']>
): Promise<unknown> => {
  // Create MongoDB indexes for TTL
  await createIndexes();

  // Store current instance information
  currentInstance.name = name;
  currentInstance.extraInformation = extraInformation;

  // Register instance in MongoDB
  const result = await InstanceStatusModel.upsertInstance({
    _id: id(),
    pid: process.pid,
    name,
    extraInformation: extraInformation as IInstanceStatus['extraInformation'],
  });

  // Start heartbeat monitoring
  start();
  process.on('exit', onExit);

  return result;
};

// Unregister instance on shutdown
const unregisterInstance = async (): Promise<unknown> => {
  try {
    const result = await InstanceStatusModel.removeInstanceById(id());
    stop();
    process.removeListener('exit', onExit);
    return result;
  } catch (e) {
    return e;
  }
};
```

### **3. Heartbeat Management**
Automatic heartbeat system with TTL:

```typescript
// Send heartbeat to MongoDB
const ping = async (): Promise<void> => {
  const result = await InstanceStatusModel.setDocumentHeartbeat(ID);

  // If heartbeat failed, re-register instance
  if (result.modifiedCount === 0) {
    await registerInstance(currentInstance.name, currentInstance.extraInformation);
  }
};

// Start heartbeat interval
const start = (): void => {
  stop();
  pingInterval = setInterval(async () => ping(), defaultPingInterval * 1000);
};

// Stop heartbeat interval
const stop = (): void => {
  if (!pingInterval) {
    return;
  }
  clearInterval(pingInterval);
  pingInterval = null;
};
```

### **4. Connection Tracking**
Real-time connection count updates:

```typescript
// Update instance connections count
const updateConnections = async (connections: number): Promise<void> => {
  await InstanceStatusModel.updateConnections(id(), connections);
};
```

### **5. MongoDB Index Management**
TTL index creation for automatic cleanup:

```typescript
// Create MongoDB indexes for TTL
let createIndexes = async (): Promise<void> => {
  await InstanceStatusModel.col
    .indexes()
    .catch(() => [])
    .then((result) =>
      result.some((index) => {
        if (index.key && index.key._updatedAt === 1) {
          if (index.expireAfterSeconds !== indexExpire && index.name) {
            InstanceStatusModel.col.dropIndex(index.name);
            return false;
          }
          return true;
        }
        return false;
      }),
    )
    .then((created) => {
      if (!created) {
        InstanceStatusModel.col.createIndex(
          { _updatedAt: 1 }, 
          { expireAfterSeconds: indexExpire }
        );
      }
    });

  // Prevent multiple index creation
  createIndexes = async () => {
    // noop
  };
};
```

## 📋 **Component Categories**

### **1. Core Monitoring Components**
- **InstanceStatus**: Main instance monitoring and manager
- **Instance Registration**: Instance registration and cleanup
- **Heartbeat Management**: Automatic heartbeat system

### **2. Instance Management Components**
- **Connection Tracking**: Real-time connection count updates
- **Index Management**: MongoDB TTL index creation
- **Process Lifecycle**: Automatic cleanup on exit

### **3. Integration Components**
- **MongoDB Integration**: Instance status persistence
- **Models Integration**: Database operations
- **Tracing Integration**: Distributed tracing support

## 💡 **Usage Examples**

### **1. Basic Instance Registration**
```typescript
import { InstanceStatus } from '@rocket.chat/instance-status';

const initializeInstance = async () => {
  try {
    // Register instance with name and extra information
    await InstanceStatus.registerInstance('web-server-1', {
      version: '1.0.0',
      environment: 'production',
      region: 'us-east-1',
      capabilities: ['web', 'api', 'websocket'],
    });

    console.log('Instance registered successfully');
    console.log('Instance ID:', InstanceStatus.id());
  } catch (error) {
    console.error('Failed to register instance:', error);
    throw error;
  }
};
```

### **2. Connection Tracking**
```typescript
import { InstanceStatus } from '@rocket.chat/instance-status';

const trackConnections = async () => {
  // Update connection count periodically
  setInterval(async () => {
    const activeConnections = await getActiveConnections();
    
    try {
      await InstanceStatus.updateConnections(activeConnections);
      console.log(`Updated connections: ${activeConnections}`);
    } catch (error) {
      console.error('Failed to update connections:', error);
    }
  }, 5000); // Update every 5 seconds
};

const getActiveConnections = async (): Promise<number> => {
  // Implementation to get current active connections
  return Math.floor(Math.random() * 1000);
};
```

### **3. Instance Health Monitoring**
```typescript
import { InstanceStatus } from '@rocket.chat/instance-status';
import { InstanceStatus as InstanceStatusModel } from '@rocket.chat/models';

const monitorInstanceHealth = async () => {
  try {
    // Get all active instances
    const instances = await InstanceStatusModel.findActiveInstances();
    
    console.log('Active instances:', instances.length);
    
    // Check instance health
    for (const instance of instances) {
      const lastHeartbeat = instance._updatedAt;
      const timeSinceHeartbeat = Date.now() - lastHeartbeat.getTime();
      
      if (timeSinceHeartbeat > InstanceStatus.indexExpire * 1000) {
        console.warn(`Instance ${instance.name} may be unhealthy`);
      } else {
        console.log(`Instance ${instance.name} is healthy`);
      }
    }
  } catch (error) {
    console.error('Failed to monitor instance health:', error);
  }
};
```

### **4. Graceful Shutdown**
```typescript
import { InstanceStatus } from '@rocket.chat/instance-status';

const setupGracefulShutdown = () => {
  // Handle graceful shutdown
  const gracefulShutdown = async (signal: string) => {
    console.log(`Received ${signal}, shutting down gracefully...`);
    
    try {
      // Unregister instance
      await InstanceStatus.unregisterInstance();
      console.log('Instance unregistered successfully');
      
      // Close database connections
      await closeDatabaseConnections();
      
      // Exit process
      process.exit(0);
    } catch (error) {
      console.error('Error during shutdown:', error);
      process.exit(1);
    }
  };

  // Listen for shutdown signals
  process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
  process.on('SIGINT', () => gracefulShutdown('SIGINT'));
};
```

### **5. Multi-Instance Management**
```typescript
import { InstanceStatus } from '@rocket.chat/instance-status';
import { InstanceStatus as InstanceStatusModel } from '@rocket.chat/models';

const manageMultipleInstances = async () => {
  // Register different types of instances
  const instances = [
    {
      name: 'web-server-1',
      extraInformation: {
        type: 'web',
        port: 3000,
        environment: 'production',
      },
    },
    {
      name: 'api-server-1',
      extraInformation: {
        type: 'api',
        port: 3001,
        environment: 'production',
      },
    },
    {
      name: 'websocket-server-1',
      extraInformation: {
        type: 'websocket',
        port: 3002,
        environment: 'production',
      },
    },
  ];

  for (const instance of instances) {
    await InstanceStatus.registerInstance(
      instance.name, 
      instance.extraInformation
    );
  }
};

// Get instance statistics
const getInstanceStatistics = async () => {
  const stats = await InstanceStatusModel.aggregate([
    {
      $group: {
        _id: '$extraInformation.type',
        count: { $sum: 1 },
        totalConnections: { $sum: '$connections' },
        averageConnections: { $avg: '$connections' },
      },
    },
  ]).toArray();

  console.log('Instance statistics:', stats);
};
```

## 🔗 **Instance Status Integration Patterns**

### **1. Application Startup Integration**
```typescript
// Integrating instance status with application startup
const initializeInstanceStatus = async () => {
  try {
    // Register instance with application information
    await InstanceStatus.registerInstance('rocket-chat-server', {
      version: process.env.ROCKET_CHAT_VERSION || 'unknown',
      environment: process.env.NODE_ENV || 'development',
      region: process.env.REGION || 'unknown',
      capabilities: ['web', 'api', 'websocket', 'mobile'],
      features: ['livechat', 'voip', 'video-conference'],
    });
    
    console.log('Instance status initialized successfully');
  } catch (error) {
    console.error('Failed to initialize instance status:', error);
    throw error;
  }
};
```

### **2. Health Monitoring Integration**
```typescript
// Integrating instance status with health monitoring
const useInstanceHealthMonitoring = () => {
  const getInstanceHealth = useCallback(async () => {
    const instances = await InstanceStatusModel.findActiveInstances();
    
    const health = {
      totalInstances: instances.length,
      healthyInstances: 0,
      unhealthyInstances: 0,
      totalConnections: 0,
      instanceTypes: {},
    };
    
    for (const instance of instances) {
      const timeSinceHeartbeat = Date.now() - instance._updatedAt.getTime();
      const isHealthy = timeSinceHeartbeat < InstanceStatus.indexExpire * 1000;
      
      if (isHealthy) {
        health.healthyInstances++;
      } else {
        health.unhealthyInstances++;
      }
      
      health.totalConnections += instance.connections || 0;
      
      const type = instance.extraInformation?.type || 'unknown';
      health.instanceTypes[type] = (health.instanceTypes[type] || 0) + 1;
    }
    
    return health;
  }, []);
  
  return { getInstanceHealth };
};
```

### **3. Load Balancing Integration**
```typescript
// Integrating instance status with load balancing
const useLoadBalancing = () => {
  const getAvailableInstances = useCallback(async (type: string) => {
    const instances = await InstanceStatusModel.findActiveInstances();
    
    return instances.filter(instance => {
      const isHealthy = Date.now() - instance._updatedAt.getTime() < 
                       InstanceStatus.indexExpire * 1000;
      const matchesType = instance.extraInformation?.type === type;
      
      return isHealthy && matchesType;
    });
  }, []);
  
  const selectOptimalInstance = useCallback(async (type: string) => {
    const instances = await getAvailableInstances(type);
    
    if (instances.length === 0) {
      throw new Error(`No available ${type} instances`);
    }
    
    // Select instance with least connections
    return instances.reduce((optimal, current) => {
      const optimalConnections = optimal.connections || 0;
      const currentConnections = current.connections || 0;
      
      return currentConnections < optimalConnections ? current : optimal;
    });
  }, [getAvailableInstances]);
  
  return { getAvailableInstances, selectOptimalInstance };
};
```

## 📁 **File Structure**

```
src/
├── index.ts              # Main instance status management
└── types/                # Type definitions
```

## 🔄 **Component Lifecycle**

### **1. Instance Registration**
- MongoDB connection establishment
- Instance registration with metadata
- Heartbeat system initialization
- Process exit handler setup

### **2. Instance Monitoring**
- Periodic heartbeat updates
- Connection count tracking
- Health status monitoring
- Automatic cleanup management

### **3. Instance Cleanup**
- Graceful shutdown handling
- Instance unregistration
- Resource cleanup and disposal
- Process exit management

### **4. Shutdown and Cleanup**
- Instance unregistration
- Heartbeat system shutdown
- MongoDB connection cleanup
- Memory management

## 🎯 **Benefits for Rocket.Chat**

### **1. Distributed Instance Excellence**
- Reliable instance registration and monitoring
- Comprehensive health tracking and management
- Robust heartbeat and cleanup mechanisms
- Distributed instance management support

### **2. Development Efficiency**
- Reusable instance monitoring components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive instance management system

### **3. Maintainability**
- Modular instance monitoring architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized instance monitoring and heartbeat system
- Efficient MongoDB integration
- Minimal memory footprint with proper cleanup

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Database Integration**
- Integration with MongoDB for instance persistence
- Consistent data access patterns
- TTL support for automatic cleanup

### **2. Models Integration**
- Integration with @rocket.chat/models for database operations
- Consistent data access patterns
- Type-safe database operations

### **3. Tracing Integration**
- Integration with @rocket.chat/tracing for distributed tracing
- Consistent monitoring patterns
- Performance tracking and optimization

### **4. Performance Integration**
- Efficient instance monitoring
- Heartbeat optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **@rocket.chat/models**: Database operations
- **@rocket.chat/tracing**: Distributed tracing support
- **uuid**: Unique ID generation

### **Development Dependencies**
- **typescript**: TypeScript support
- **eslint**: Code linting
- **mongodb**: MongoDB driver for development

## 🚀 **Development Philosophy**

### **1. Instance-First Architecture**
- Modular instance monitoring design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive instance lifecycle management

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Reliability**
- MongoDB persistence for instance reliability
- Comprehensive heartbeat and cleanup mechanisms
- Distributed instance management support

### **4. Performance Optimization**
- Efficient instance monitoring and heartbeat system
- Minimal memory usage with proper cleanup
- Optimized database operations

### **5. Monitoring Excellence**
- Comprehensive instance health tracking
- Performance monitoring and metrics
- Automatic cleanup and recovery

The `instance-status` package serves as the foundation for all distributed instance management in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and reliable instance monitoring components that enable rapid development of distributed systems with MongoDB persistence and comprehensive health tracking. 