# Statistics Module - Usage Analytics

## Overview

The Statistics module is a comprehensive analytics system that collects, processes, and provides detailed usage statistics for Rocket.Chat. It tracks various metrics including user activity, room statistics, message counts, system performance, and enterprise features usage.

## Core Functionality

### 1. Data Collection
The module automatically collects statistics from multiple sources:
- **User Statistics**: Total users, active users, online/offline status, user languages
- **Room Statistics**: Channels, private groups, direct messages, livechat rooms
- **Message Statistics**: Total messages across different room types
- **System Statistics**: Server info, database metrics, integrations, apps
- **Enterprise Features**: Advanced analytics for enterprise deployments

### 2. Real-time Monitoring
- **SAU Monitor**: Tracks Server Active Users (SAU) for performance monitoring
- **Session Monitoring**: Monitors active DDP sessions and user connections
- **Performance Metrics**: Tracks system performance and resource usage

### 3. Data Export & Reporting
- **Statistics API**: Provides programmatic access to collected data
- **Usage Reports**: Generates comprehensive usage reports
- **Telemetry Events**: Sends anonymized usage data for product improvement

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Data Sources  │───▶│  Statistics Core │───▶│  Export Layer   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  User Activity  │    │   SAU Monitor    │    │   API Methods   │
│  Room Activity  │    │  Session Track   │    │  Usage Reports  │
│  System Metrics │    │ Performance Log  │    │  Telemetry      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Key Components

### 1. Statistics Core (`statistics.ts`)
The main statistics engine that aggregates data from various sources:

```typescript
// Main statistics object with comprehensive data collection
export const statistics = {
    // Collects all statistics data
    get: async (): Promise<IStats> => {
        // Gathers data from multiple sources including:
        // - User statistics (total, active, online, languages)
        // - Room statistics (channels, groups, DMs, livechat)
        // - Message statistics across all room types
        // - System information (version, database, integrations)
        // - Enterprise features usage
    },
    
    // Saves collected statistics to database
    async save(): Promise<IStats> {
        // Persists statistics for historical tracking
    }
};
```

### 2. SAU Monitor (`SAUMonitor.ts`)
Monitors Server Active Users for performance tracking:

```typescript
// SAU Monitor tracks active users and system performance
class SAUMonitorClass {
    // Starts monitoring active users and system metrics
    async start() {
        // Initializes monitoring timers and data collection
        // Tracks user sessions, room activity, and system performance
    }
    
    // Stops monitoring when disabled via settings
    stop() {
        // Cleans up monitoring timers and stops data collection
    }
}
```

### 3. Statistics Methods (`methods/getStatistics.ts`)
Provides client access to statistics data:

```typescript
// Meteor method for client-side statistics access
Meteor.methods<ServerMethods>({
    async getStatistics(refresh) {
        const uid = Meteor.userId();
        if (!uid) {
            throw new Meteor.Error('error-invalid-user', 'Invalid user');
        }
        // Returns statistics data with optional refresh parameter
        return getLastStatistics({ userId: uid, refresh });
    },
});
```

### 4. Statistics Functions
Various utility functions for specific statistics needs:

```typescript
// Updates statistics counters for real-time tracking
export const updateCounter = async (counter: string, value: number = 1) => {
    // Increments specific statistics counters
    // Used for tracking real-time events and metrics
};

// Gets the most recent statistics data
export const getLastStatistics = async (options: { userId: string; refresh?: boolean }) => {
    // Retrieves cached or fresh statistics based on refresh parameter
    // Ensures data consistency and performance
};
```

## Working Flow

### 1. Data Collection Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Startup   │───▶│  Initialize  │───▶│  Start      │
│             │    │  Monitors    │    │  Collection │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Settings   │    │  SAU Monitor │    │  Statistics │
│  Watch      │    │  Active      │    │  Gathering  │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Monitor    │    │  Track Users │    │  Save Data  │
│  Changes    │    │  & Sessions  │    │  to DB      │
└─────────────┘    └──────────────┘    └─────────────┘
```

### 2. Statistics Retrieval Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Client    │───▶│  Meteor      │───▶│  Statistics │
│   Request   │    │  Method      │    │  Function   │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Validate   │    │  Check Cache │    │  Return     │
│  User       │    │  or Refresh  │    │  Data       │
└─────────────┘    └──────────────┘    └─────────────┘
```

## Usage Examples

### 1. Getting System Statistics
```typescript
// Client-side call to get statistics
Meteor.call('getStatistics', false, (error, result) => {
    if (error) {
        console.error('Failed to get statistics:', error);
        return;
    }
    
    // result contains comprehensive statistics including:
    // - User counts and activity
    // - Room and message statistics
    // - System performance metrics
    // - Enterprise features usage
    console.log('Total users:', result.totalUsers);
    console.log('Active users:', result.activeUsers);
    console.log('Total messages:', result.totalMessages);
});
```

### 2. Updating Statistics Counters
```typescript
// Server-side usage for real-time tracking
import { updateCounter } from './statistics';

// Track user login
await updateCounter('totalLogins');

// Track message sent
await updateCounter('totalMessagesSent');

// Track custom event
await updateCounter('customEvent', 5);
```

### 3. Monitoring Active Users
```typescript
// The SAU Monitor automatically tracks:
// - Number of active users
// - Session duration
// - Room activity
// - System performance metrics

// Monitor can be controlled via settings:
// Troubleshoot_Disable_Sessions_Monitor: true/false
```

## Configuration

### Settings
The module respects several configuration settings:

```typescript
// Enable/disable session monitoring
Troubleshoot_Disable_Sessions_Monitor: boolean

// Organization information for statistics
Organization_Type: string
Industry: string
Size: string
Country: string
Language: string
Server_Type: string
Register_Server: boolean
```

### Database Collections
Statistics are stored in the following collections:
- `statistics`: Main statistics data with timestamps
- `sessions`: User session tracking
- `users`: User activity and status
- `rooms`: Room activity and message counts

## Performance Considerations

### 1. Caching Strategy
- Statistics are cached to avoid repeated database queries
- Refresh parameter allows bypassing cache when needed
- Historical data is stored for trend analysis

### 2. Data Collection Optimization
- Uses read-secondary database connections when available
- Batches updates to reduce database load
- Implements throttling for high-frequency events

### 3. Memory Management
- Monitors are properly cleaned up when disabled
- Statistics objects are optimized for memory usage
- Implements garbage collection awareness

## Monitoring & Debugging

### 1. Logging
The module provides comprehensive logging for debugging:
- Statistics collection progress
- Monitor start/stop events
- Error conditions and recovery

### 2. Performance Metrics
- Tracks statistics collection time
- Monitors database query performance
- Reports memory usage patterns

### 3. Error Handling
- Graceful degradation when data sources are unavailable
- Fallback mechanisms for critical statistics
- Error reporting for debugging

## Integration Points

### 1. Core Services
- Integrates with `@rocket.chat/core-services` for analytics
- Uses `@rocket.chat/core-typings` for type definitions
- Connects with `@rocket.chat/models` for data access

### 2. External Systems
- Prometheus metrics export
- Telemetry data transmission
- Usage reporting APIs

### 3. Rocket.Chat Modules
- Works with settings module for configuration
- Integrates with user management systems
- Connects with room and message systems

## Future Enhancements

### 1. Real-time Analytics
- WebSocket-based live statistics updates
- Real-time dashboard integration
- Predictive analytics capabilities

### 2. Advanced Reporting
- Custom report generation
- Scheduled report delivery
- Export to various formats (CSV, JSON, PDF)

### 3. Machine Learning Integration
- Anomaly detection in usage patterns
- Predictive maintenance alerts
- User behavior analysis

## Troubleshooting

### Common Issues

1. **Statistics Not Updating**
   - Check if SAU Monitor is enabled
   - Verify database connectivity
   - Check for errors in server logs

2. **High Memory Usage**
   - Monitor statistics collection frequency
   - Check for memory leaks in monitors
   - Verify cleanup procedures

3. **Performance Issues**
   - Review database query optimization
   - Check caching effectiveness
   - Monitor collection timing

### Debug Commands
```typescript
// Check if statistics are being collected
console.log('Statistics enabled:', !settings.get('Troubleshoot_Disable_Sessions_Monitor'));

// Verify statistics data
const stats = await statistics.get();
console.log('Current statistics:', stats);

// Check monitor status
console.log('SAU Monitor active:', SAUMonitor.isRunning());
```

## Contributing

When contributing to the statistics module:

1. **Follow TypeScript patterns** established in the codebase
2. **Add comprehensive tests** for new statistics
3. **Update type definitions** in core-typings
4. **Document new metrics** and their purposes
5. **Consider performance impact** of new data collection

## Related Documentation

- [Core Services Documentation](../../../packages/core-services/README.md)
- [Models Documentation](../../../packages/models/README.md)
- [Settings Module Documentation](../settings/README.md)
- [User Management Documentation](../user-status/README.md) 