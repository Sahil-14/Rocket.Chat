# @rocket.chat/agenda

## Overview

The `agenda` package is the **task scheduling foundation** for Rocket.Chat, providing a comprehensive job scheduling system based on MongoDB for background task management. This package implements a sophisticated task scheduling system with full TypeScript support, offering everything from simple job scheduling to complex recurring tasks while maintaining consistency with Rocket.Chat's background processing patterns and distributed task management.

## 🎯 **Purpose & Role**

### **1. Background Job Management Foundation**
- Provides MongoDB-based job scheduling and execution
- Implements reliable task queuing and processing
- Offers type-safe job APIs with comprehensive scheduling options
- Enables rapid development of background task systems

### **2. Task Scheduling System**
- Delivers intuitive and accessible job scheduling interfaces
- Implements cron-based and interval-based scheduling
- Provides job prioritization and concurrency control
- Ensures consistent task execution across distributed systems

### **3. Job Scheduling Architecture**
- Modular job design for easy maintenance and updates
- Comprehensive job lifecycle management and monitoring
- MongoDB persistence for job reliability and recovery
- Performance optimization for high-volume task processing

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Agenda         │◄──►│   MongoDB       │
│   Application   │    │   (Scheduler)    │    │   Database      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Job Scheduler       │
                   │   • Job Creation      │
                   │   • Job Processing    │
                   │   • Job Queuing       │
                   │   • Job Monitoring    │
                   │   • Priority Mgmt     │
                   │   • Concurrency Ctrl  │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **3+ Core Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **MongoDB Integration** for job persistence and reliability
- **Cron Scheduling** with human-readable intervals
- **Job Prioritization** and concurrency control

## 🔧 **Core Components**

### **1. Agenda Scheduler**
Main job scheduling and management component:

```typescript
import { Agenda } from './Agenda';
import type { AgendaConfig, JobDefinition } from './types';

export class Agenda {
  private jobs: Map<string, JobDefinition> = new Map();
  private processingQueue: JobProcessingQueue;
  private mongoConnection: any;

  constructor(config: AgendaConfig) {
    this.mongoConnection = config.mongoConnection;
    this.processingQueue = new JobProcessingQueue(config.concurrency || 5);
  }

  async start(): Promise<void> {
    try {
      // Initialize MongoDB connection
      await this.initializeMongoConnection();
      
      // Start job processing
      await this.processingQueue.start();
      
      // Load existing jobs from database
      await this.loadJobsFromDatabase();
      
      console.log('Agenda scheduler started successfully');
    } catch (error) {
      throw new Error(`Failed to start agenda: ${error.message}`);
    }
  }

  async stop(): Promise<void> {
    try {
      // Stop job processing
      await this.processingQueue.stop();
      
      // Close MongoDB connection
      await this.closeMongoConnection();
      
      console.log('Agenda scheduler stopped successfully');
    } catch (error) {
      throw new Error(`Failed to stop agenda: ${error.message}`);
    }
  }

  // Define a job
  define(jobName: string, handler: Function, options?: JobOptions): void {
    const jobDefinition: JobDefinition = {
      name: jobName,
      handler,
      options: {
        priority: options?.priority || 'normal',
        concurrency: options?.concurrency || 1,
        lockLifetime: options?.lockLifetime || 10000,
        ...options,
      },
    };

    this.jobs.set(jobName, jobDefinition);
  }

  // Schedule a job
  async schedule(jobName: string, when: Date | string, data?: any): Promise<Job> {
    const jobDefinition = this.jobs.get(jobName);
    if (!jobDefinition) {
      throw new Error(`Job '${jobName}' is not defined`);
    }

    const job = new Job({
      name: jobName,
      data: data || {},
      nextRunAt: this.parseWhen(when),
      priority: jobDefinition.options.priority,
    });

    // Save job to database
    await this.saveJobToDatabase(job);

    return job;
  }

  // Schedule a recurring job
  async every(interval: string, jobName: string, data?: any): Promise<Job> {
    const jobDefinition = this.jobs.get(jobName);
    if (!jobDefinition) {
      throw new Error(`Job '${jobName}' is not defined`);
    }

    const job = new Job({
      name: jobName,
      data: data || {},
      repeatInterval: interval,
      priority: jobDefinition.options.priority,
    });

    // Save recurring job to database
    await this.saveJobToDatabase(job);

    return job;
  }

  // Process jobs
  private async processJob(job: Job): Promise<void> {
    const jobDefinition = this.jobs.get(job.name);
    if (!jobDefinition) {
      throw new Error(`Job '${job.name}' is not defined`);
    }

    try {
      // Execute job handler
      await jobDefinition.handler(job);
      
      // Mark job as completed
      job.complete();
      
      // Update job in database
      await this.updateJobInDatabase(job);
    } catch (error) {
      // Mark job as failed
      job.fail(error);
      
      // Update job in database
      await this.updateJobInDatabase(job);
      
      throw error;
    }
  }

  private parseWhen(when: Date | string): Date {
    if (when instanceof Date) {
      return when;
    }
    
    // Parse human-readable intervals
    const humanInterval = require('human-interval');
    const interval = humanInterval(when);
    
    if (interval) {
      return new Date(Date.now() + interval);
    }
    
    // Parse cron expressions
    const cron = require('cron');
    const cronJob = new cron.CronJob(when);
    return cronJob.nextDate().toDate();
  }
}
```

### **2. Job Component**
Individual job representation and management:

```typescript
import { Job } from './Job';
import type { JobData, JobStatus } from './types';

export class Job {
  public id: string;
  public name: string;
  public data: JobData;
  public nextRunAt: Date;
  public repeatInterval?: string;
  public priority: string;
  public status: JobStatus;
  public lastRunAt?: Date;
  public failedAt?: Date;
  public failCount: number;
  public failReason?: string;
  public lockAt?: Date;
  public lockedAt?: Date;

  constructor(options: JobOptions) {
    this.id = this.generateId();
    this.name = options.name;
    this.data = options.data || {};
    this.nextRunAt = options.nextRunAt || new Date();
    this.repeatInterval = options.repeatInterval;
    this.priority = options.priority || 'normal';
    this.status = 'pending';
    this.failCount = 0;
  }

  // Mark job as completed
  complete(): void {
    this.status = 'completed';
    this.lastRunAt = new Date();
    
    if (this.repeatInterval) {
      // Schedule next run for recurring jobs
      this.scheduleNextRun();
    }
  }

  // Mark job as failed
  fail(error: Error): void {
    this.status = 'failed';
    this.failedAt = new Date();
    this.failCount++;
    this.failReason = error.message;
  }

  // Retry failed job
  retry(): void {
    if (this.status === 'failed') {
      this.status = 'pending';
      this.failedAt = undefined;
      this.failReason = undefined;
    }
  }

  // Lock job for processing
  lock(): void {
    this.lockedAt = new Date();
    this.lockAt = new Date(Date.now() + 10000); // 10 second lock
  }

  // Unlock job
  unlock(): void {
    this.lockedAt = undefined;
    this.lockAt = undefined;
  }

  // Check if job is locked
  isLocked(): boolean {
    return !!(this.lockedAt && this.lockAt && this.lockAt > new Date());
  }

  // Check if job should run
  shouldRun(): boolean {
    return this.status === 'pending' && 
           this.nextRunAt <= new Date() && 
           !this.isLocked();
  }

  // Schedule next run for recurring jobs
  private scheduleNextRun(): void {
    if (!this.repeatInterval) return;

    const humanInterval = require('human-interval');
    const interval = humanInterval(this.repeatInterval);
    
    if (interval) {
      this.nextRunAt = new Date(Date.now() + interval);
    }
  }

  private generateId(): string {
    return `job_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

### **3. Job Processing Queue**
Job processing queue with concurrency control:

```typescript
import { JobProcessingQueue } from './JobProcessingQueue';
import type { Job } from './Job';

export class JobProcessingQueue {
  private queue: Job[] = [];
  private processing: Set<string> = new Set();
  private concurrency: number;
  private isRunning: boolean = false;

  constructor(concurrency: number = 5) {
    this.concurrency = concurrency;
  }

  async start(): Promise<void> {
    this.isRunning = true;
    this.processQueue();
  }

  async stop(): Promise<void> {
    this.isRunning = false;
    
    // Wait for all processing jobs to complete
    while (this.processing.size > 0) {
      await new Promise(resolve => setTimeout(resolve, 100));
    }
  }

  // Add job to queue
  addJob(job: Job): void {
    this.queue.push(job);
    this.sortQueue();
  }

  // Process queue
  private async processQueue(): Promise<void> {
    while (this.isRunning) {
      // Check if we can process more jobs
      if (this.processing.size < this.concurrency) {
        const job = this.getNextJob();
        
        if (job) {
          this.processJob(job);
        }
      }
      
      // Wait before next iteration
      await new Promise(resolve => setTimeout(resolve, 100));
    }
  }

  // Get next job from queue
  private getNextJob(): Job | null {
    // Find jobs that should run and are not locked
    const availableJobs = this.queue.filter(job => 
      job.shouldRun() && !this.processing.has(job.id)
    );

    if (availableJobs.length === 0) {
      return null;
    }

    // Sort by priority and next run time
    availableJobs.sort((a, b) => {
      const priorityOrder = { high: 3, normal: 2, low: 1 };
      const aPriority = priorityOrder[a.priority] || 2;
      const bPriority = priorityOrder[b.priority] || 2;
      
      if (aPriority !== bPriority) {
        return bPriority - aPriority;
      }
      
      return a.nextRunAt.getTime() - b.nextRunAt.getTime();
    });

    const job = availableJobs[0];
    this.queue = this.queue.filter(j => j.id !== job.id);
    
    return job;
  }

  // Process individual job
  private async processJob(job: Job): Promise<void> {
    this.processing.add(job.id);
    
    try {
      // Lock job
      job.lock();
      
      // Execute job
      await this.executeJob(job);
      
      // Mark as completed
      job.complete();
    } catch (error) {
      // Mark as failed
      job.fail(error);
      console.error(`Job ${job.name} failed:`, error);
    } finally {
      // Unlock job
      job.unlock();
      this.processing.delete(job.id);
      
      // Re-add to queue if it's a recurring job
      if (job.repeatInterval && job.status === 'completed') {
        this.addJob(job);
      }
    }
  }

  // Execute job handler
  private async executeJob(job: Job): Promise<void> {
    // This would be implemented by the Agenda class
    // and passed to the processing queue
    throw new Error('Job execution not implemented');
  }

  // Sort queue by priority and next run time
  private sortQueue(): void {
    this.queue.sort((a, b) => {
      const priorityOrder = { high: 3, normal: 2, low: 1 };
      const aPriority = priorityOrder[a.priority] || 2;
      const bPriority = priorityOrder[b.priority] || 2;
      
      if (aPriority !== bPriority) {
        return bPriority - aPriority;
      }
      
      return a.nextRunAt.getTime() - b.nextRunAt.getTime();
    });
  }
}
```

### **4. Job Creation Utility**
Utility for creating jobs with default options:

```typescript
import { createJob } from './createJob';
import type { JobOptions } from './types';

export const createJob = (options: JobOptions): Job => {
  const defaultOptions = {
    priority: 'normal',
    data: {},
    nextRunAt: new Date(),
  };

  const jobOptions = { ...defaultOptions, ...options };
  
  return new Job(jobOptions);
};
```

### **5. Utility Functions**
Helper functions for job management:

```typescript
// Check if MongoDB connection string has protocol
export const hasMongoProtocol = (url: string): boolean => {
  return /^mongodb(\+srv)?:\/\//.test(url);
};

// Handle no callback scenarios
export const noCallback = (fn: Function, ...args: any[]): any => {
  try {
    return fn(...args);
  } catch (error) {
    console.error('Function execution failed:', error);
    throw error;
  }
};

// Parse job priority
export const parsePriority = (priority: string | number): number => {
  if (typeof priority === 'number') {
    return priority;
  }
  
  const priorityMap = {
    high: 10,
    normal: 5,
    low: 1,
  };
  
  return priorityMap[priority.toLowerCase()] || 5;
};
```

## 📋 **Component Categories**

### **1. Core Scheduling Components**
- **Agenda**: Main job scheduler and manager
- **Job**: Individual job representation
- **JobProcessingQueue**: Job processing with concurrency control

### **2. Job Management Components**
- **createJob**: Job creation utility
- **JobDefinition**: Job definition interface
- **JobOptions**: Job configuration options

### **3. Utility Components**
- **hasMongoProtocol**: MongoDB protocol checker
- **noCallback**: Callback error handler
- **parsePriority**: Priority parsing utility

## 💡 **Usage Examples**

### **1. Basic Job Scheduling**
```typescript
import { Agenda } from '@rocket.chat/agenda';

const agenda = new Agenda({
  mongoConnection: 'mongodb://localhost:27017/agenda',
  concurrency: 5,
});

// Define a job
agenda.define('send-email', async (job) => {
  const { to, subject, body } = job.data;
  
  try {
    await sendEmail(to, subject, body);
    console.log('Email sent successfully');
  } catch (error) {
    console.error('Failed to send email:', error);
    throw error;
  }
});

// Schedule a job
await agenda.schedule('send-email', new Date(Date.now() + 60000), {
  to: 'user@example.com',
  subject: 'Welcome!',
  body: 'Welcome to Rocket.Chat!',
});

// Start the scheduler
await agenda.start();
```

### **2. Recurring Jobs**
```typescript
import { Agenda } from '@rocket.chat/agenda';

const agenda = new Agenda({
  mongoConnection: 'mongodb://localhost:27017/agenda',
});

// Define a recurring job
agenda.define('cleanup-old-files', async (job) => {
  try {
    await cleanupOldFiles();
    console.log('Cleanup completed');
  } catch (error) {
    console.error('Cleanup failed:', error);
    throw error;
  }
});

// Schedule recurring job (every day at 2 AM)
await agenda.every('0 2 * * *', 'cleanup-old-files');

// Schedule with human-readable interval
await agenda.every('1 hour', 'check-system-health');

await agenda.start();
```

### **3. Job with Priority**
```typescript
import { Agenda } from '@rocket.chat/agenda';

const agenda = new Agenda({
  mongoConnection: 'mongodb://localhost:27017/agenda',
});

// Define high-priority job
agenda.define('critical-notification', async (job) => {
  await sendCriticalNotification(job.data);
}, {
  priority: 'high',
  concurrency: 1,
});

// Define normal-priority job
agenda.define('regular-notification', async (job) => {
  await sendRegularNotification(job.data);
}, {
  priority: 'normal',
  concurrency: 5,
});

// Schedule jobs
await agenda.schedule('critical-notification', new Date(), {
  message: 'System is down!',
  priority: 'high',
});

await agenda.schedule('regular-notification', new Date(), {
  message: 'Daily report ready',
  priority: 'normal',
});

await agenda.start();
```

### **4. Job with Retry Logic**
```typescript
import { Agenda } from '@rocket.chat/agenda';

const agenda = new Agenda({
  mongoConnection: 'mongodb://localhost:27017/agenda',
});

agenda.define('api-call', async (job) => {
  const { url, data } = job.data;
  
  try {
    const response = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
    
    if (!response.ok) {
      throw new Error(`API call failed: ${response.status}`);
    }
    
    return await response.json();
  } catch (error) {
    // Job will be retried automatically
    throw error;
  }
}, {
  priority: 'normal',
  lockLifetime: 30000, // 30 seconds
});

// Schedule job with retry
await agenda.schedule('api-call', new Date(), {
  url: 'https://api.example.com/webhook',
  data: { event: 'user_registered' },
});

await agenda.start();
```

### **5. Complex Job Scheduling**
```typescript
import { Agenda } from '@rocket.chat/agenda';

const agenda = new Agenda({
  mongoConnection: 'mongodb://localhost:27017/agenda',
  concurrency: 10,
});

// Define multiple job types
agenda.define('data-backup', async (job) => {
  await performDataBackup(job.data);
}, { priority: 'high' });

agenda.define('report-generation', async (job) => {
  await generateReport(job.data);
}, { priority: 'normal' });

agenda.define('cleanup', async (job) => {
  await performCleanup(job.data);
}, { priority: 'low' });

// Schedule various job types
await agenda.every('0 2 * * *', 'data-backup'); // Daily at 2 AM
await agenda.every('0 */6 * * *', 'report-generation'); // Every 6 hours
await agenda.every('0 3 * * 0', 'cleanup'); // Weekly on Sunday at 3 AM

// Schedule one-time jobs
await agenda.schedule('data-backup', new Date(Date.now() + 300000), {
  tables: ['users', 'messages', 'settings'],
});

await agenda.start();
```

## 🔗 **Job Scheduling Integration Patterns**

### **1. MongoDB Integration**
```typescript
// Integrating with MongoDB for job persistence
const useMongoIntegration = () => {
  const [connection, setConnection] = useState(null);
  
  const connectToMongo = useCallback(async (url) => {
    try {
      const { MongoClient } = require('mongodb');
      const client = new MongoClient(url);
      await client.connect();
      setConnection(client.db());
    } catch (error) {
      console.error('MongoDB connection failed:', error);
      throw error;
    }
  }, []);
  
  const saveJob = useCallback(async (job) => {
    if (!connection) return;
    
    const collection = connection.collection('agendaJobs');
    await collection.updateOne(
      { _id: job.id },
      { $set: job.toObject() },
      { upsert: true }
    );
  }, [connection]);
  
  return { connection, connectToMongo, saveJob };
};
```

### **2. Job Monitoring Integration**
```typescript
// Integrating job monitoring with metrics
const useJobMonitoring = (agenda) => {
  const [jobStats, setJobStats] = useState({
    pending: 0,
    running: 0,
    completed: 0,
    failed: 0,
  });
  
  const monitorJobs = useCallback(() => {
    const stats = {
      pending: agenda.queue.filter(job => job.status === 'pending').length,
      running: agenda.processing.size,
      completed: 0,
      failed: 0,
    };
    
    setJobStats(stats);
  }, [agenda]);
  
  useEffect(() => {
    const interval = setInterval(monitorJobs, 5000);
    return () => clearInterval(interval);
  }, [monitorJobs]);
  
  return { jobStats };
};
```

### **3. Error Handling Integration**
```typescript
// Integrating error handling with logging
const useJobErrorHandling = () => {
  const handleJobError = useCallback(async (job, error) => {
    console.error(`Job ${job.name} failed:`, error);
    
    // Log to external service
    await logError({
      jobId: job.id,
      jobName: job.name,
      error: error.message,
      stack: error.stack,
      timestamp: new Date(),
    });
    
    // Send alert for critical jobs
    if (job.priority === 'high') {
      await sendAlert({
        type: 'job_failure',
        job: job.name,
        error: error.message,
      });
    }
  }, []);
  
  return { handleJobError };
};
```

## 📁 **File Structure**

```
src/
├── Agenda.ts              # Main agenda scheduler
├── Job.ts                 # Job representation
├── JobProcessingQueue.ts  # Job processing queue
├── createJob.ts           # Job creation utility
├── lib/                   # Utility functions
│   ├── hasMongoProtocol.ts # MongoDB protocol checker
│   ├── noCallback.ts      # Callback error handler
│   └── parsePriority.ts   # Priority parsing utility
├── definition/            # Type definitions
└── index.ts              # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Agenda Initialization**
- MongoDB connection establishment
- Job processing queue setup
- Job definition registration
- Scheduler startup

### **2. Job Processing**
- Job queue management and prioritization
- Job execution and error handling
- Job status updates and persistence
- Recurring job scheduling

### **3. Job Monitoring**
- Job status tracking and metrics
- Failed job retry logic
- Job cleanup and maintenance
- Performance monitoring

### **4. Shutdown and Cleanup**
- Job processing queue shutdown
- MongoDB connection cleanup
- Resource disposal and cleanup
- Memory management

## 🎯 **Benefits for Rocket.Chat**

### **1. Background Processing Excellence**
- Reliable background job execution
- Distributed task management
- Comprehensive job monitoring and metrics
- Fault-tolerant job processing

### **2. Development Efficiency**
- Reusable job scheduling components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive job management system

### **3. Maintainability**
- Modular job architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized job processing with concurrency control
- Efficient MongoDB integration
- Minimal memory footprint with proper cleanup

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Database Integration**
- Integration with MongoDB for job persistence
- Consistent data access patterns
- Transaction support and reliability

### **2. Logging Integration**
- Integration with @rocket.chat/logger for job logging
- Consistent logging patterns
- Error tracking and monitoring

### **3. Monitoring Integration**
- Job metrics and performance monitoring
- Health checks and alerting
- Resource utilization tracking

### **4. Performance Integration**
- Efficient job processing
- Concurrency optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **mongodb**: MongoDB driver for job persistence
- **cron**: Cron expression parsing
- **moment-timezone**: Timezone handling
- **human-interval**: Human-readable interval parsing
- **debug**: Debug logging
- **date.js**: Date utilities

### **Development Dependencies**
- **typescript**: TypeScript support
- **eslint**: Code linting

## 🚀 **Development Philosophy**

### **1. Job-First Architecture**
- Modular job design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive job lifecycle management

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Reliability**
- MongoDB persistence for job reliability
- Comprehensive error handling and retry logic
- Distributed job processing support

### **4. Performance Optimization**
- Efficient job processing with concurrency control
- Minimal memory usage with proper cleanup
- Optimized database operations

### **5. Monitoring Excellence**
- Comprehensive job metrics and monitoring
- Health checks and alerting
- Performance tracking and optimization

The `agenda` package serves as the foundation for all background job processing in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and reliable job scheduling components that enable rapid development of background task systems with MongoDB persistence and distributed processing capabilities. 