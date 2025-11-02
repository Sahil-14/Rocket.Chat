# @rocket.chat/cron

## Overview

The `cron` package is the **cron job management foundation** for Rocket.Chat, providing a comprehensive scheduling system for recurring tasks and one-time jobs. This package implements a sophisticated cron job manager with full TypeScript support, offering everything from scheduled tasks to job history tracking while maintaining consistency with Rocket.Chat's background processing patterns and task management capabilities.

## 🎯 **Purpose & Role**

### **1. Scheduled Task Management Foundation**
- Provides MongoDB-based cron job scheduling and execution
- Implements job history tracking and result persistence
- Offers type-safe cron job APIs with comprehensive scheduling options
- Enables rapid development of scheduled task systems

### **2. Cron Job System**
- Delivers intuitive and accessible job scheduling interfaces
- Implements both recurring and one-time job scheduling
- Provides job result tracking and error handling
- Ensures consistent task execution across distributed systems

### **3. Job Scheduling Architecture**
- Modular cron job design for easy maintenance and updates
- Comprehensive job lifecycle management and monitoring
- MongoDB persistence for job history and reliability
- Performance optimization for high-volume task scheduling

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Cron Jobs      │◄──►│   MongoDB       │
│   Application   │    │   (Scheduler)    │    │   Database      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Cron Job Library    │
                   │   • Job Scheduling    │
                   │   • Job Execution     │
                   │   • History Tracking  │
                   │   • Result Persistence│
                   │   • Error Handling    │
                   │   • Job Management    │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **1+ Core Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **MongoDB Integration** for job history and persistence
- **Agenda Integration** for job scheduling and execution
- **Job History Tracking** with result persistence

## 🔧 **Core Components**

### **1. Agenda Cron Jobs**
Main cron job management component:

```typescript
import { Agenda } from '@rocket.chat/agenda';
import { CronHistory } from '@rocket.chat/models';
import { Random } from '@rocket.chat/random';
import type { Db } from 'mongodb';

export class AgendaCronJobs {
  private reservedJobs: ReservedJob[] = [];
  private scheduler: Agenda | undefined;

  public get started(): boolean {
    return Boolean(this.scheduler);
  }

  // Start the cron job scheduler
  public async start(mongo: Db): Promise<void> {
    this.scheduler = new Agenda({
      mongo,
      db: { collection: 'rocketchat_cron' },
      defaultConcurrency: 1,
      processEvery: '1 minute',
    });
    
    await this.scheduler.start();

    // Process reserved jobs
    for await (const job of this.reservedJobs) {
      if (job.timestamped) {
        await this.addAtTimestamp(job.name, job.when, job.callback);
      } else {
        await this.add(job.name, job.schedule, job.callback);
      }
    }

    this.reservedJobs = [];
  }

  // Add a recurring cron job
  public async add(
    name: string, 
    schedule: string, 
    callback: () => any | Promise<any>
  ): Promise<void> {
    if (!this.scheduler) {
      return this.reserve({ name, schedule, callback, timestamped: false });
    }

    await this.define(name, callback);
    await this.scheduler.every(schedule, name, {}, {});
  }

  // Add a one-time job at specific timestamp
  public async addAtTimestamp(
    name: string, 
    when: Date, 
    callback: () => any | Promise<any>
  ): Promise<void> {
    if (!this.scheduler) {
      return this.reserve({ name, when, callback, timestamped: true });
    }

    await this.define(name, callback);
    await this.scheduler.schedule(when, name, {});
  }

  // Remove a cron job
  public async remove(name: string): Promise<void> {
    if (!this.scheduler) {
      return this.unreserve(name);
    }

    await this.scheduler.cancel({ name });
  }

  // Check if a job exists
  public async has(jobName: string): Promise<boolean> {
    if (!this.scheduler) {
      return Boolean(this.reservedJobs.find(({ name }) => name === jobName));
    }

    return this.scheduler.has({ name: jobName });
  }

  // Reserve a job for later execution
  private async reserve(config: ReservedJob): Promise<void> {
    this.reservedJobs = [...this.reservedJobs, config];
  }

  // Unreserve a job
  private async unreserve(jobName: string): Promise<void> {
    this.reservedJobs = this.reservedJobs.filter(({ name }) => name !== jobName);
  }

  // Define a job with execution tracking
  private async define(
    jobName: string, 
    callback: () => any | Promise<any>
  ): Promise<void> {
    if (!this.scheduler) {
      throw new Error('Scheduler is not running.');
    }

    this.scheduler.define(jobName, async () => {
      await runCronJobFunctionAndPersistResult(async () => callback(), jobName);
    });
  }
}
```

### **2. Job Execution and History Tracking**
Job execution with result persistence:

```typescript
// Run cron job function and persist result
const runCronJobFunctionAndPersistResult = async (
  fn: () => Promise<any>, 
  jobName: string
): Promise<void> => {
  // Create job history entry
  const { insertedId } = await CronHistory.insertOne({
    _id: Random.id(),
    intendedAt: new Date(),
    name: jobName,
    startedAt: new Date(),
  });

  try {
    // Execute the job function
    const result = await fn();
    
    // Update job history with success
    await CronHistory.updateOne(
      { _id: insertedId },
      {
        $set: {
          finishedAt: new Date(),
          result,
        },
      },
    );
    
    return result;
  } catch (error: any) {
    // Update job history with error
    await CronHistory.updateOne(
      { _id: insertedId },
      {
        $set: {
          finishedAt: new Date(),
          error: error?.stack ? error.stack : error,
        },
      },
    );
    
    throw error;
  }
};
```

### **3. Reserved Job Types**
Type definitions for job management:

```typescript
type ReservedJob = {
  name: string;
  callback: () => any | Promise<any>;
} & (
  | {
      schedule: string;
      timestamped: false;
    }
  | {
      when: Date;
      timestamped: true;
    }
);
```

### **4. Global Cron Jobs Instance**
Singleton instance for application-wide access:

```typescript
export const cronJobs = new AgendaCronJobs();
```

## 📋 **Component Categories**

### **1. Core Scheduling Components**
- **AgendaCronJobs**: Main cron job scheduler and manager
- **cronJobs**: Global singleton instance

### **2. Job Management Components**
- **runCronJobFunctionAndPersistResult**: Job execution with history tracking
- **ReservedJob**: Job type definitions
- **Job History**: MongoDB-based job history tracking

### **3. Integration Components**
- **Agenda Integration**: Job scheduling and execution
- **MongoDB Integration**: Job history persistence
- **Models Integration**: Database operations

## 💡 **Usage Examples**

### **1. Basic Cron Job Setup**
```typescript
import { cronJobs } from '@rocket.chat/cron';
import { MongoClient } from 'mongodb';

const setupCronJobs = async () => {
  // Connect to MongoDB
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();
  const db = client.db('rocketchat');

  // Start the cron job scheduler
  await cronJobs.start(db);

  // Add a daily cleanup job
  await cronJobs.add('cleanup-old-files', '0 2 * * *', async () => {
    console.log('Running daily cleanup...');
    await cleanupOldFiles();
    console.log('Cleanup completed');
  });

  // Add a weekly report job
  await cronJobs.add('generate-weekly-report', '0 9 * * 1', async () => {
    console.log('Generating weekly report...');
    await generateWeeklyReport();
    console.log('Report generated');
  });
};
```

### **2. One-Time Scheduled Jobs**
```typescript
import { cronJobs } from '@rocket.chat/cron';

const scheduleOneTimeJobs = async () => {
  // Schedule a job to run in 1 hour
  const oneHourFromNow = new Date(Date.now() + 60 * 60 * 1000);
  
  await cronJobs.addAtTimestamp('send-reminder', oneHourFromNow, async () => {
    console.log('Sending reminder...');
    await sendReminderEmail();
    console.log('Reminder sent');
  });

  // Schedule a job for tomorrow at 9 AM
  const tomorrow = new Date();
  tomorrow.setDate(tomorrow.getDate() + 1);
  tomorrow.setHours(9, 0, 0, 0);
  
  await cronJobs.addAtTimestamp('daily-backup', tomorrow, async () => {
    console.log('Starting daily backup...');
    await performDailyBackup();
    console.log('Backup completed');
  });
};
```

### **3. Job Management and Monitoring**
```typescript
import { cronJobs } from '@rocket.chat/cron';

const manageCronJobs = async () => {
  // Check if a job exists
  const hasCleanupJob = await cronJobs.has('cleanup-old-files');
  console.log('Cleanup job exists:', hasCleanupJob);

  // Remove a job
  await cronJobs.remove('old-job-name');

  // Add multiple jobs
  const jobs = [
    {
      name: 'health-check',
      schedule: '*/5 * * * *', // Every 5 minutes
      callback: async () => {
        await performHealthCheck();
      },
    },
    {
      name: 'data-sync',
      schedule: '0 */2 * * *', // Every 2 hours
      callback: async () => {
        await syncDataWithExternalService();
      },
    },
  ];

  for (const job of jobs) {
    await cronJobs.add(job.name, job.schedule, job.callback);
  }
};
```

### **4. Error Handling and Job History**
```typescript
import { cronJobs } from '@rocket.chat/cron';
import { CronHistory } from '@rocket.chat/models';

const setupJobsWithErrorHandling = async () => {
  await cronJobs.add('risky-operation', '0 3 * * *', async () => {
    try {
      console.log('Starting risky operation...');
      await performRiskyOperation();
      console.log('Risky operation completed successfully');
    } catch (error) {
      console.error('Risky operation failed:', error);
      
      // Send alert for failed jobs
      await sendAlert({
        type: 'cron_job_failed',
        job: 'risky-operation',
        error: error.message,
      });
      
      throw error; // Re-throw to update job history
    }
  });
};

// Query job history
const getJobHistory = async () => {
  const history = await CronHistory.find(
    { name: 'risky-operation' },
    { sort: { startedAt: -1 }, limit: 10 }
  ).toArray();
  
  console.log('Recent job history:', history);
  
  // Get failed jobs
  const failedJobs = await CronHistory.find(
    { error: { $exists: true } },
    { sort: { startedAt: -1 } }
  ).toArray();
  
  console.log('Failed jobs:', failedJobs);
};
```

### **5. Complex Job Scheduling**
```typescript
import { cronJobs } from '@rocket.chat/cron';

const setupComplexCronJobs = async () => {
  // Database maintenance jobs
  await cronJobs.add('db-optimization', '0 1 * * 0', async () => {
    await optimizeDatabase();
  });

  await cronJobs.add('db-backup', '0 2 * * 0', async () => {
    await backupDatabase();
  });

  // User management jobs
  await cronJobs.add('cleanup-inactive-users', '0 4 * * 1', async () => {
    await cleanupInactiveUsers();
  });

  await cronJobs.add('send-welcome-emails', '0 9 * * *', async () => {
    await sendWelcomeEmailsToNewUsers();
  });

  // System monitoring jobs
  await cronJobs.add('system-health-check', '*/15 * * * *', async () => {
    await checkSystemHealth();
  });

  await cronJobs.add('log-rotation', '0 0 * * *', async () => {
    await rotateLogFiles();
  });

  // Data synchronization jobs
  await cronJobs.add('sync-external-data', '0 */6 * * *', async () => {
    await syncExternalData();
  });

  await cronJobs.add('generate-analytics', '0 5 * * *', async () => {
    await generateAnalyticsReport();
  });
};
```

## 🔗 **Cron Job Integration Patterns**

### **1. Application Startup Integration**
```typescript
// Integrating cron jobs with application startup
const initializeCronJobs = async (mongoDb: Db) => {
  try {
    // Start the cron job scheduler
    await cronJobs.start(mongoDb);
    
    // Register application-specific jobs
    await registerApplicationJobs();
    
    console.log('Cron jobs initialized successfully');
  } catch (error) {
    console.error('Failed to initialize cron jobs:', error);
    throw error;
  }
};

const registerApplicationJobs = async () => {
  // Register cleanup jobs
  await cronJobs.add('cleanup-temp-files', '0 3 * * *', cleanupTempFiles);
  await cronJobs.add('cleanup-old-sessions', '0 4 * * *', cleanupOldSessions);
  
  // Register maintenance jobs
  await cronJobs.add('database-maintenance', '0 2 * * 0', performDatabaseMaintenance);
  await cronJobs.add('log-cleanup', '0 1 * * *', cleanupOldLogs);
  
  // Register monitoring jobs
  await cronJobs.add('health-check', '*/5 * * * *', performHealthCheck);
  await cronJobs.add('metrics-collection', '*/10 * * * *', collectMetrics);
};
```

### **2. Job History Monitoring**
```typescript
// Integrating job history with monitoring
const useJobHistoryMonitoring = () => {
  const getJobStatistics = useCallback(async () => {
    const stats = await CronHistory.aggregate([
      {
        $group: {
          _id: '$name',
          totalRuns: { $sum: 1 },
          successfulRuns: {
            $sum: { $cond: [{ $eq: ['$error', null] }, 1, 0] }
          },
          failedRuns: {
            $sum: { $cond: [{ $ne: ['$error', null] }, 1, 0] }
          },
          averageDuration: {
            $avg: {
              $subtract: ['$finishedAt', '$startedAt']
            }
          },
          lastRun: { $max: '$startedAt' },
        },
      },
    ]).toArray();
    
    return stats;
  }, []);
  
  const getFailedJobs = useCallback(async () => {
    return await CronHistory.find(
      { error: { $exists: true } },
      { sort: { startedAt: -1 }, limit: 50 }
    ).toArray();
  }, []);
  
  return { getJobStatistics, getFailedJobs };
};
```

### **3. Dynamic Job Management**
```typescript
// Integrating dynamic job management
const useDynamicJobManagement = () => {
  const addJobDynamically = useCallback(async (
    name: string,
    schedule: string,
    callback: () => Promise<any>
  ) => {
    try {
      await cronJobs.add(name, schedule, callback);
      console.log(`Job '${name}' added successfully`);
    } catch (error) {
      console.error(`Failed to add job '${name}':`, error);
      throw error;
    }
  }, []);
  
  const removeJobDynamically = useCallback(async (name: string) => {
    try {
      await cronJobs.remove(name);
      console.log(`Job '${name}' removed successfully`);
    } catch (error) {
      console.error(`Failed to remove job '${name}':`, error);
      throw error;
    }
  }, []);
  
  const scheduleOneTimeJob = useCallback(async (
    name: string,
    when: Date,
    callback: () => Promise<any>
  ) => {
    try {
      await cronJobs.addAtTimestamp(name, when, callback);
      console.log(`One-time job '${name}' scheduled for ${when}`);
    } catch (error) {
      console.error(`Failed to schedule one-time job '${name}':`, error);
      throw error;
    }
  }, []);
  
  return { addJobDynamically, removeJobDynamically, scheduleOneTimeJob };
};
```

## 📁 **File Structure**

```
src/
├── index.ts              # Main cron job management
└── types/                # Type definitions
```

## 🔄 **Component Lifecycle**

### **1. Cron Job Initialization**
- MongoDB connection establishment
- Agenda scheduler setup
- Reserved job processing
- Job definition registration

### **2. Job Execution**
- Job scheduling and queuing
- Job execution with history tracking
- Result persistence and error handling
- Job cleanup and maintenance

### **3. Job Monitoring**
- Job history tracking and metrics
- Failed job analysis and reporting
- Performance monitoring and optimization
- Job lifecycle management

### **4. Shutdown and Cleanup**
- Job scheduler shutdown
- MongoDB connection cleanup
- Resource disposal and cleanup
- Memory management

## 🎯 **Benefits for Rocket.Chat**

### **1. Scheduled Task Excellence**
- Reliable cron job execution and management
- Comprehensive job history tracking
- Robust error handling and recovery
- Distributed task scheduling support

### **2. Development Efficiency**
- Reusable cron job components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive job management system

### **3. Maintainability**
- Modular cron job architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized job scheduling and execution
- Efficient MongoDB integration
- Minimal memory footprint with proper cleanup

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Database Integration**
- Integration with MongoDB for job persistence
- Consistent data access patterns
- Transaction support and reliability

### **2. Agenda Integration**
- Integration with @rocket.chat/agenda for job scheduling
- Consistent job execution patterns
- Error handling and retry logic

### **3. Models Integration**
- Integration with @rocket.chat/models for database operations
- Consistent data access patterns
- Type-safe database operations

### **4. Performance Integration**
- Efficient job scheduling and execution
- Job history optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **@rocket.chat/agenda**: Job scheduling and execution
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/models**: Database operations
- **@rocket.chat/random**: Random ID generation
- **mongodb**: MongoDB driver for persistence

### **Development Dependencies**
- **typescript**: TypeScript support
- **eslint**: Code linting

## 🚀 **Development Philosophy**

### **1. Job-First Architecture**
- Modular cron job design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive job lifecycle management

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Reliability**
- MongoDB persistence for job reliability
- Comprehensive error handling and history tracking
- Distributed job processing support

### **4. Performance Optimization**
- Efficient job scheduling and execution
- Minimal memory usage with proper cleanup
- Optimized database operations

### **5. Monitoring Excellence**
- Comprehensive job history tracking
- Performance monitoring and metrics
- Error analysis and reporting

The `cron` package serves as the foundation for all scheduled task management in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and reliable cron job components that enable rapid development of scheduled task systems with MongoDB persistence and comprehensive job history tracking. 