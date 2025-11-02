# Cron Directory Documentation

## ⏰ Scheduled Tasks & Background Jobs Overview

The `cron/` directory contains all **scheduled tasks and background jobs** that run automatically at specified intervals in Rocket.Chat. These cron jobs handle maintenance tasks, data cleanup, reporting, and automated processes.

## 📁 Cron Directory Structure

```
cron/
├── start.ts                       # 🚀 Cron job initialization
├── usageReport.ts                 # 📊 Usage statistics reporting
├── userDataDownloads.ts           # 📥 User data export cleanup
├── videoConferences.ts            # 📹 Video conference cleanup
├── federation.ts                  # 🌐 Federation data sync
├── nps.ts                         # 📋 NPS survey management
├── oembed.ts                      # 🔗 OEmbed cache cleanup
└── temporaryUploadsCleanup.ts    # 🗑️ Temporary upload cleanup
```

## 🔧 Core Cron Jobs Documentation

### **1. Cron Job Initialization** (`start.ts`)
**Role**: Initializes and starts all cron jobs
- **Functionality**: Job scheduling, interval management, error handling
- **Key Features**:
  - Job registration
  - Interval configuration
  - Error handling
  - Job monitoring

#### **Cron Initialization Implementation**
```typescript
// Cron job initialization
import { SyncedCron } from 'meteor/littledata:synced-cron';

// Initialize cron jobs
const initializeCronJobs = () => {
    // Register all cron jobs
    registerUsageReportJob();
    registerUserDataDownloadsJob();
    registerVideoConferencesJob();
    registerFederationJob();
    registerNPSJob();
    registerOEmbedJob();
    registerTemporaryUploadsCleanupJob();
    
    // Start the cron system
    SyncedCron.start();
    
    Logger.info('Cron jobs initialized and started');
};

// Register usage report job
const registerUsageReportJob = () => {
    SyncedCron.add({
        name: 'Usage Report',
        schedule: (parser) => parser.text('every 1 day'),
        job: async () => {
            try {
                await generateUsageReport();
                Logger.info('Usage report generated successfully');
            } catch (error) {
                Logger.error('Usage report generation failed:', error);
            }
        }
    });
};

// Register user data downloads cleanup job
const registerUserDataDownloadsJob = () => {
    SyncedCron.add({
        name: 'User Data Downloads Cleanup',
        schedule: (parser) => parser.text('every 6 hours'),
        job: async () => {
            try {
                await cleanupUserDataDownloads();
                Logger.info('User data downloads cleaned up successfully');
            } catch (error) {
                Logger.error('User data downloads cleanup failed:', error);
            }
        }
    });
};
```

### **2. Usage Report Job** (`usageReport.ts`)
**Role**: Generates usage statistics and reports
- **Functionality**: System usage tracking, analytics, reporting
- **Key Features**:
  - User activity tracking
  - System usage metrics
  - Report generation
  - Data aggregation

#### **Usage Report Implementation**
```typescript
// Usage report generation
const generateUsageReport = async () => {
    const report = {
        timestamp: new Date(),
        period: 'daily',
        metrics: {}
    };
    
    // User metrics
    report.metrics.users = {
        total: await Users.count(),
        active: await getActiveUsersCount(),
        new: await getNewUsersCount(),
        online: await getOnlineUsersCount()
    };
    
    // Message metrics
    report.metrics.messages = {
        total: await Messages.count(),
        today: await getTodayMessagesCount(),
        averagePerUser: await getAverageMessagesPerUser()
    };
    
    // Room metrics
    report.metrics.rooms = {
        total: await Rooms.count(),
        channels: await getChannelsCount(),
        directMessages: await getDirectMessagesCount(),
        privateGroups: await getPrivateGroupsCount()
    };
    
    // System metrics
    report.metrics.system = {
        uptime: process.uptime(),
        memoryUsage: process.memoryUsage(),
        cpuUsage: process.cpuUsage()
    };
    
    // Store report
    await UsageReports.insert(report);
    
    // Send report to external systems if configured
    if (settings.get('Usage_Report_Enabled')) {
        await sendUsageReport(report);
    }
    
    return report;
};

// Get active users count
const getActiveUsersCount = async () => {
    const thirtyDaysAgo = new Date();
    thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);
    
    return await Users.count({
        lastLogin: { $gte: thirtyDaysAgo }
    });
};

// Get today's messages count
const getTodayMessagesCount = async () => {
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    
    return await Messages.count({
        ts: { $gte: today }
    });
};
```

### **3. User Data Downloads Cleanup** (`userDataDownloads.ts`)
**Role**: Cleans up expired user data download requests
- **Functionality**: GDPR compliance, data cleanup, export management
- **Key Features**:
  - Export cleanup
  - GDPR compliance
  - Data retention
  - Privacy management

#### **User Data Downloads Cleanup Implementation**
```typescript
// User data downloads cleanup
const cleanupUserDataDownloads = async () => {
    const retentionDays = settings.get('UserData_RetentionDays') || 7;
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - retentionDays);
    
    // Find expired downloads
    const expiredDownloads = await UserDataDownloads.find({
        createdAt: { $lt: cutoffDate },
        status: { $in: ['completed', 'failed'] }
    }).fetch();
    
    // Clean up expired downloads
    for (const download of expiredDownloads) {
        try {
            // Remove download file
            if (download.fileId) {
                await removeDownloadFile(download.fileId);
            }
            
            // Remove download record
            await UserDataDownloads.remove(download._id);
            
            Logger.info('User data download cleaned up', {
                downloadId: download._id,
                userId: download.userId
            });
        } catch (error) {
            Logger.error('Failed to cleanup user data download', {
                downloadId: download._id,
                error
            });
        }
    }
    
    Logger.info('User data downloads cleanup completed', {
        cleanedCount: expiredDownloads.length
    });
};

// Remove download file
const removeDownloadFile = async (fileId: string) => {
    const file = await Uploads.findOne(fileId);
    if (!file) return;
    
    // Remove from storage
    const store = getStorageProvider(file.storage.type);
    await store.delete(fileId);
    
    // Remove from database
    await Uploads.remove(fileId);
};
```

### **4. Video Conference Cleanup** (`videoConferences.ts`)
**Role**: Cleans up expired video conference data
- **Functionality**: Conference cleanup, resource management
- **Key Features**:
  - Conference cleanup
  - Resource management
  - Data retention
  - Performance optimization

#### **Video Conference Cleanup Implementation**
```typescript
// Video conference cleanup
const cleanupVideoConferences = async () => {
    const retentionHours = settings.get('VideoConference_RetentionHours') || 24;
    const cutoffDate = new Date();
    cutoffDate.setHours(cutoffDate.getHours() - retentionHours);
    
    // Find expired conferences
    const expiredConferences = await VideoConferences.find({
        createdAt: { $lt: cutoffDate },
        status: { $in: ['ended', 'failed'] }
    }).fetch();
    
    // Clean up expired conferences
    for (const conference of expiredConferences) {
        try {
            // Clean up conference resources
            await cleanupConferenceResources(conference);
            
            // Remove conference record
            await VideoConferences.remove(conference._id);
            
            Logger.info('Video conference cleaned up', {
                conferenceId: conference._id,
                roomId: conference.rid
            });
        } catch (error) {
            Logger.error('Failed to cleanup video conference', {
                conferenceId: conference._id,
                error
            });
        }
    }
    
    Logger.info('Video conferences cleanup completed', {
        cleanedCount: expiredConferences.length
    });
};

// Clean up conference resources
const cleanupConferenceResources = async (conference: any) => {
    // Clean up provider-specific resources
    switch (conference.provider) {
        case 'jitsi':
            await cleanupJitsiConference(conference);
            break;
        case 'bigbluebutton':
            await cleanupBigBlueButtonConference(conference);
            break;
        case 'webrtc':
            await cleanupWebRTCConference(conference);
            break;
    }
};
```

### **5. Federation Data Sync** (`federation.ts`)
**Role**: Synchronizes data with federated servers
- **Functionality**: Federation sync, data consistency, inter-server communication
- **Key Features**:
  - Federation sync
  - Data consistency
  - Inter-server communication
  - Conflict resolution

#### **Federation Sync Implementation**
```typescript
// Federation data sync
const syncFederationData = async () => {
    const federatedServers = await FederationServers.find({ active: true }).fetch();
    
    for (const server of federatedServers) {
        try {
            // Sync users
            await syncFederatedUsers(server);
            
            // Sync rooms
            await syncFederatedRooms(server);
            
            // Sync messages
            await syncFederatedMessages(server);
            
            // Update server status
            await FederationServers.update(server._id, {
                $set: {
                    lastSync: new Date(),
                    status: 'synced'
                }
            });
            
            Logger.info('Federation sync completed', {
                serverId: server._id,
                serverDomain: server.domain
            });
        } catch (error) {
            Logger.error('Federation sync failed', {
                serverId: server._id,
                serverDomain: server.domain,
                error
            });
            
            // Update server status
            await FederationServers.update(server._id, {
                $set: {
                    lastSync: new Date(),
                    status: 'failed',
                    lastError: error.message
                }
            });
        }
    }
};

// Sync federated users
const syncFederatedUsers = async (server: any) => {
    const lastSync = server.lastSync || new Date(0);
    
    // Get users updated since last sync
    const updatedUsers = await Users.find({
        federation: { $exists: true },
        updatedAt: { $gt: lastSync }
    }).fetch();
    
    // Send updates to federated server
    for (const user of updatedUsers) {
        await sendFederatedUserUpdate(server, user);
    }
};
```

### **6. NPS Survey Management** (`nps.ts`)
**Role**: Manages Net Promoter Score surveys
- **Functionality**: Survey scheduling, data collection, analytics
- **Key Features**:
  - Survey scheduling
  - Data collection
  - Analytics
  - User feedback

#### **NPS Survey Implementation**
```typescript
// NPS survey management
const manageNPSSurveys = async () => {
    // Check if NPS surveys are enabled
    if (!settings.get('NPS_Enabled')) {
        return;
    }
    
    // Check if it's time to send surveys
    const lastSurvey = await NPSSurveys.findOne({}, { sort: { createdAt: -1 } });
    const surveyInterval = settings.get('NPS_Interval') || 30; // days
    
    if (!lastSurvey || daysSince(lastSurvey.createdAt) >= surveyInterval) {
        await sendNPSSurveys();
    }
    
    // Clean up old survey responses
    await cleanupOldNPSResponses();
};

// Send NPS surveys
const sendNPSSurveys = async () => {
    // Get eligible users
    const eligibleUsers = await getEligibleNPSUsers();
    
    for (const user of eligibleUsers) {
        try {
            // Create survey
            const survey = await NPSSurveys.insert({
                userId: user._id,
                status: 'pending',
                createdAt: new Date()
            });
            
            // Send survey notification
            await sendNPSSurveyNotification(user, survey);
            
            Logger.info('NPS survey sent', {
                userId: user._id,
                surveyId: survey
            });
        } catch (error) {
            Logger.error('Failed to send NPS survey', {
                userId: user._id,
                error
            });
        }
    }
};

// Get eligible NPS users
const getEligibleNPSUsers = async () => {
    const minUsageDays = settings.get('NPS_MinUsageDays') || 7;
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - minUsageDays);
    
    return await Users.find({
        createdAt: { $lt: cutoffDate },
        'settings.preferences.NPS_survey': { $ne: false },
        lastLogin: { $gte: cutoffDate }
    }).fetch();
};
```

### **7. OEmbed Cache Cleanup** (`oembed.ts`)
**Role**: Cleans up expired OEmbed cache entries
- **Functionality**: Cache management, performance optimization
- **Key Features**:
  - Cache cleanup
  - Performance optimization
  - Memory management
  - Resource optimization

#### **OEmbed Cache Cleanup Implementation**
```typescript
// OEmbed cache cleanup
const cleanupOEmbedCache = async () => {
    const cacheRetentionHours = settings.get('OEmbed_CacheRetentionHours') || 24;
    const cutoffDate = new Date();
    cutoffDate.setHours(cutoffDate.getHours() - cacheRetentionHours);
    
    // Remove expired cache entries
    const result = await OEmbedCache.remove({
        createdAt: { $lt: cutoffDate }
    });
    
    Logger.info('OEmbed cache cleanup completed', {
        removedCount: result
    });
};
```

### **8. Temporary Uploads Cleanup** (`temporaryUploadsCleanup.ts`)
**Role**: Cleans up temporary file uploads
- **Functionality**: File cleanup, storage management
- **Key Features**:
  - Temporary file cleanup
  - Storage management
  - Resource optimization
  - Performance maintenance

#### **Temporary Uploads Cleanup Implementation**
```typescript
// Temporary uploads cleanup
const cleanupTemporaryUploads = async () => {
    const retentionHours = settings.get('TemporaryUploads_RetentionHours') || 1;
    const cutoffDate = new Date();
    cutoffDate.setHours(cutoffDate.getHours() - retentionHours);
    
    // Find temporary uploads
    const temporaryUploads = await Uploads.find({
        temp: true,
        createdAt: { $lt: cutoffDate }
    }).fetch();
    
    // Clean up temporary uploads
    for (const upload of temporaryUploads) {
        try {
            // Remove from storage
            const store = getStorageProvider(upload.storage.type);
            await store.delete(upload._id);
            
            // Remove from database
            await Uploads.remove(upload._id);
            
            Logger.info('Temporary upload cleaned up', {
                uploadId: upload._id,
                fileName: upload.name
            });
        } catch (error) {
            Logger.error('Failed to cleanup temporary upload', {
                uploadId: upload._id,
                error
            });
        }
    }
    
    Logger.info('Temporary uploads cleanup completed', {
        cleanedCount: temporaryUploads.length
    });
};
```

## 🔄 Cron Job Flow Patterns

### **Job Registration Pattern**
```typescript
// Job registration pattern
const registerCronJob = (name: string, schedule: string, job: Function) => {
    SyncedCron.add({
        name,
        schedule: (parser) => parser.text(schedule),
        job: async () => {
            const startTime = Date.now();
            
            try {
                Logger.info(`Starting cron job: ${name}`);
                await job();
                Logger.info(`Cron job completed: ${name}`, {
                    duration: Date.now() - startTime
                });
            } catch (error) {
                Logger.error(`Cron job failed: ${name}`, {
                    error: error.message,
                    duration: Date.now() - startTime
                });
            }
        }
    });
};
```

### **Error Handling Pattern**
```typescript
// Error handling pattern
const executeCronJobWithRetry = async (job: Function, maxRetries: number = 3) => {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
        try {
            await job();
            return;
        } catch (error) {
            Logger.error(`Cron job attempt ${attempt} failed`, { error });
            
            if (attempt === maxRetries) {
                throw error;
            }
            
            // Wait before retry
            await new Promise(resolve => setTimeout(resolve, 1000 * attempt));
        }
    }
};
```

## 🏗️ Cron Architecture Patterns

### **Job Scheduling Pattern**
```typescript
// Job scheduling pattern
class CronJobScheduler {
    private jobs: Map<string, CronJob> = new Map();
    
    // Register a new job
    registerJob(name: string, schedule: string, job: Function, options: JobOptions = {}) {
        const cronJob = {
            name,
            schedule,
            job,
            options,
            lastRun: null,
            nextRun: null,
            status: 'idle'
        };
        
        this.jobs.set(name, cronJob);
        
        // Register with SyncedCron
        SyncedCron.add({
            name,
            schedule: (parser) => parser.text(schedule),
            job: async () => {
                await this.executeJob(cronJob);
            }
        });
    }
    
    // Execute a job
    private async executeJob(cronJob: CronJob) {
        const startTime = Date.now();
        cronJob.status = 'running';
        cronJob.lastRun = new Date();
        
        try {
            await cronJob.job();
            cronJob.status = 'completed';
            
            Logger.info('Cron job completed', {
                name: cronJob.name,
                duration: Date.now() - startTime
            });
        } catch (error) {
            cronJob.status = 'failed';
            
            Logger.error('Cron job failed', {
                name: cronJob.name,
                error: error.message,
                duration: Date.now() - startTime
            });
            
            throw error;
        }
    }
}
```

### **Data Cleanup Pattern**
```typescript
// Data cleanup pattern
class DataCleanupJob {
    // Clean up old data
    static async cleanupOldData(collection: string, criteria: CleanupCriteria) {
        const { age, status, limit } = criteria;
        
        // Calculate cutoff date
        const cutoffDate = new Date();
        cutoffDate.setDate(cutoffDate.getDate() - age);
        
        // Build query
        const query = {
            createdAt: { $lt: cutoffDate }
        };
        
        if (status) {
            query.status = status;
        }
        
        // Delete old data
        const result = await db.collection(collection).deleteMany(query, { limit });
        
        Logger.info('Data cleanup completed', {
            collection,
            deletedCount: result.deletedCount,
            criteria
        });
        
        return result;
    }
}
```

## 🔧 Development Guidelines

### **Creating New Cron Jobs**
1. **Job Structure**:
   ```typescript
   // New cron job
   const newCronJob = () => {
       SyncedCron.add({
           name: 'New Job',
           schedule: (parser) => parser.text('every 1 hour'),
           job: async () => {
               try {
                   // Job logic
                   await performJobTask();
                   Logger.info('New job completed successfully');
               } catch (error) {
                   Logger.error('New job failed:', error);
               }
           }
       });
   };
   ```

2. **Job Registration**:
   ```typescript
   // Register new job
   registerCronJob('New Job', 'every 1 hour', async () => {
       await performJobTask();
   });
   ```

### **Cron Job Best Practices**
- **Error Handling**: Always handle errors gracefully
- **Logging**: Log job start, completion, and failures
- **Performance**: Monitor job performance and optimize
- **Retry Logic**: Implement retry logic for failed jobs
- **Monitoring**: Monitor job execution and health

## 📊 Cron Performance & Monitoring

### **Cron Performance Tracking**
```typescript
// Cron performance monitoring
const cronMetrics = {
    totalJobs: totalJobs,
    runningJobs: runningJobs,
    failedJobs: failedJobs,
    averageExecutionTime: averageExecutionTime,
    lastRunTimes: lastRunTimes
};

// Log cron metrics
Logger.info('Cron metrics', {
    metrics: cronMetrics
});
```

### **Job Health Monitoring**
```typescript
// Job health monitoring
const jobHealth = {
    activeJobs: activeJobs,
    failedJobs: failedJobs,
    averageDuration: averageDuration,
    successRate: successRate
};
```

## 🔍 Debugging & Troubleshooting

### **Cron Debugging**
```typescript
// Enable cron debugging
Logger.debug('Cron job execution', {
    jobName,
    startTime,
    endTime,
    duration,
    status
});
```

### **Common Cron Issues**
1. **Job Failures**: Check job logic and error handling
2. **Performance Issues**: Monitor job execution time and optimize
3. **Scheduling Issues**: Verify cron schedule syntax
4. **Resource Issues**: Monitor memory and CPU usage
5. **Database Issues**: Check database connectivity and queries

## 🎯 Key Takeaways

1. **Automated Maintenance**: Cron jobs handle automated maintenance tasks
2. **Data Cleanup**: Regular cleanup of old data and temporary files
3. **Performance Optimization**: Background optimization and monitoring
4. **Error Handling**: Comprehensive error handling and retry logic
5. **Monitoring**: Job execution monitoring and health tracking

The cron system provides **automated**, **reliable**, and **efficient** background task management for Rocket.Chat. 