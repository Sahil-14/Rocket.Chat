# Metrics Module - Performance Metrics

## Overview

The Metrics module is a comprehensive performance monitoring system that collects, aggregates, and exports detailed performance metrics for Rocket.Chat. It provides real-time insights into system performance, user activity, and application health through Prometheus-compatible metrics and custom tracking.

## Core Functionality

### 1. Performance Monitoring
The module tracks various performance indicators:
- **Method Performance**: Meteor methods execution time and frequency
- **API Performance**: REST API response times and throughput
- **Database Performance**: MongoDB query performance and oplog status
- **System Performance**: Memory usage, garbage collection, and resource utilization

### 2. User Activity Tracking
- **Session Metrics**: Active DDP sessions, authenticated users, connection counts
- **Message Metrics**: Message throughput, roundtrip times, notification delivery
- **Subscription Metrics**: Meteor subscription performance and usage patterns

### 3. Prometheus Integration
- **Metrics Export**: Exposes `/metrics` endpoint for Prometheus scraping
- **Standard Metrics**: Follows Prometheus naming conventions and best practices
- **Custom Metrics**: Rocket.Chat-specific performance indicators

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Data Sources  │───▶│  Metrics Core    │───▶│  Export Layer   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Meteor Methods │    │  Prometheus      │    │  /metrics       │
│  REST APIs      │    │  Metrics         │    │  Endpoint      │
│  System Events  │    │  Collection      │    │  Prometheus    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Key Components

### 1. Metrics Definition (`metrics.ts`)
Defines all Prometheus metrics with proper labeling and documentation:

```typescript
// Core metrics object containing all Prometheus metrics
export const metrics = {
    // Tracks deprecation warnings with detailed context
    deprecations: new client.Counter({
        name: 'rocketchat_deprecations',
        labelNames: ['type', 'kind', 'name', 'params'],
        help: 'cumulated number of deprecations being used',
    }),
    
    // Monitors metrics endpoint usage
    metricsRequests: new client.Counter({
        name: 'rocketchat_metrics_requests',
        labelNames: ['notification_type'],
        help: 'cumulated number of calls to the metrics endpoint',
    }),
    
    // Tracks Meteor method performance with percentiles
    meteorMethods: new client.Summary({
        name: 'rocketchat_meteor_methods',
        help: 'summary of meteor methods count and time',
        labelNames: ['method', 'has_connection', 'has_user'],
        percentiles: [0.01, 0.1, 0.5, 0.9, 0.95, 0.99, 1],
    }),
    
    // Monitors REST API performance
    rocketchatRestApi: new client.Summary({
        name: 'rocketchat_rest_api',
        help: 'summary of rocketchat rest api count and time',
        labelNames: ['method', 'entrypoint', 'user_agent', 'status', 'version'],
        percentiles: [0.01, 0.1, 0.5, 0.9, 0.95, 0.99, 1],
    }),
    
    // Tracks message throughput
    messagesSent: new client.Counter({
        name: 'rocketchat_message_sent',
        help: 'cumulated number of messages sent',
    }),
    
    // Monitors DDP session counts
    ddpSessions: new client.Gauge({
        name: 'rocketchat_ddp_sessions_count',
        help: 'number of open ddp sessions',
    }),
    
    // Tracks user statistics
    totalUsers: new client.Gauge({
        name: 'rocketchat_total_users',
        help: 'total number of users',
    }),
    
    // Monitors room statistics
    totalRooms: new client.Gauge({
        name: 'rocketchat_total_rooms',
        help: 'total number of rooms',
    }),
    
    // Tracks system version information
    version: new client.Gauge({
        name: 'rocketchat_version',
        labelNames: ['version'],
        help: 'Rocket.Chat version',
    }),
};
```

### 2. Metrics Collection (`collectMetrics.ts`)
Automatically collects and updates metrics from various sources:

```typescript
// Main metrics collection function
const setPrometheusData = async (): Promise<void> => {
    // Sets basic system information
    metrics.info.set(
        {
            version: Info.version,
            unique_id: settings.get<string>('uniqueID'),
            site_url: settings.get<string>('Site_Url'),
        },
        1,
    );
    
    // Collects DDP session metrics
    const sessions = Array.from<{ userId: string }>(Meteor.server.sessions.values());
    const authenticatedSessions = sessions.filter((s) => s.userId);
    
    // Updates session-related metrics
    metrics.ddpSessions.set(Meteor.server.sessions.size);
    metrics.ddpAuthenticatedSessions.set(authenticatedSessions.length);
    metrics.ddpConnectedUsers.set(_.unique(authenticatedSessions.map((s) => s.userId)).length);
    
    // Collects app statistics
    const { totalInstalled, totalActive, totalFailed } = await getAppsStatistics();
    metrics.totalAppsInstalled.set(totalInstalled || 0);
    metrics.totalAppsEnabled.set(totalActive || 0);
    metrics.totalAppsFailed.set(totalFailed || 0);
    
    // Monitors oplog queue status
    const oplogQueue = (mongo as any)._oplogHandle?._entryQueue?.length || 0;
    metrics.oplogQueue.set(oplogQueue);
    
    // Updates user and room statistics from database
    const statistics = await Statistics.findLast();
    if (statistics) {
        metrics.totalUsers.set(statistics.totalUsers);
        metrics.activeUsers.set(statistics.activeUsers);
        metrics.totalRooms.set(statistics.totalRooms);
        metrics.totalMessages.set(statistics.totalMessages);
    }
};
```

### 3. Stats Tracker (`statsTracker.js`)
Provides utility functions for tracking custom metrics:

```javascript
// StatsTracker class for custom metric tracking
class StatsTracker {
    constructor() {
        // Initializes tracking for various metrics
        this.trackers = new Map();
    }
    
    // Tracks method execution time
    trackMethod(name, startTime) {
        const duration = Date.now() - startTime;
        // Records method performance metrics
        // Updates Prometheus metrics with timing data
    }
    
    // Tracks API call performance
    trackAPI(method, endpoint, duration, status) {
        // Records REST API performance metrics
        // Updates response time histograms
    }
}
```

### 4. HTTP Server Integration
Exposes metrics endpoint for external monitoring systems:

```typescript
// Creates HTTP server for metrics endpoint
const app = connect();

// Serves metrics at /metrics endpoint
app.use('/metrics', (_req, res) => {
    res.setHeader('Content-Type', 'text/plain');
    
    // Exports all Prometheus metrics
    client.register
        .metrics()
        .then((data) => {
            // Sends metrics data to client
            // Updates metrics size gauge
            metrics.metricsSize.set(data.length);
            res.end(data);
        })
        .catch((error) => {
            // Handles export errors gracefully
            res.statusCode = 500;
            res.end(error.message);
        });
});

// Starts metrics collection and server
const updatePrometheusConfig = async (): Promise<void> => {
    // Configures metrics collection intervals
    // Sets up automatic data updates
    // Manages server lifecycle
};
```

## Working Flow

### 1. Metrics Collection Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Startup   │───▶│  Initialize  │───▶│  Start      │
│             │    │  Metrics     │    │  Collection │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Prometheus │    │  Collect     │    │  Update     │
│  Client     │    │  System Data │    │  Metrics    │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  HTTP       │    │  Serve       │    │  Export     │
│  Server     │    │  /metrics    │    │  Data       │
└─────────────┘    └──────────────┘    └─────────────┘
```

### 2. Real-time Metrics Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Event     │───▶│  Stats       │───▶│  Prometheus │
│  Occurs     │    │  Tracker     │    │  Metrics    │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Method     │    │  Record      │    │  Update     │
│  Call       │    │  Timing      │    │  Histogram  │
└─────────────┘    └──────────────┘    └─────────────┘
```

## Usage Examples

### 1. Accessing Metrics Endpoint
```bash
# Get all metrics in Prometheus format
curl http://localhost:3000/metrics

# Example response:
# # HELP rocketchat_total_users total number of users
# # TYPE rocketchat_total_users gauge
# rocketchat_total_users 1250
# 
# # HELP rocketchat_ddp_sessions_count number of open ddp sessions
# # TYPE rocketchat_ddp_sessions_count gauge
# rocketchat_ddp_sessions_count 45
```

### 2. Custom Metrics Tracking
```typescript
// Server-side usage for custom metrics
import { metrics } from './metrics';

// Track custom event
metrics.customEvent.inc();

// Track timing for custom operation
const startTime = Date.now();
try {
    // Perform operation
    await performCustomOperation();
} finally {
    const duration = Date.now() - startTime;
    // Record custom timing metric
    metrics.customOperationDuration.observe(duration);
}
```

### 3. Monitoring Method Performance
```typescript
// The module automatically tracks Meteor method performance:
// - Execution time percentiles (P50, P90, P95, P99)
// - Method call frequency
// - User authentication status
// - Connection state

// Metrics are available at:
// rocketchat_meteor_methods_count
// rocketchat_meteor_methods_sum
```

## Configuration

### Prometheus Configuration
The module automatically configures Prometheus metrics:

```typescript
// Metrics are collected with configurable intervals
// Default collection frequency: Every 30 seconds
// Metrics retention: Configurable via Prometheus client settings
// Histogram buckets: Optimized for typical response times
```

### Environment Variables
```bash
# Enable detailed metrics collection
ROCKETCHAT_METRICS_DETAILED=true

# Configure metrics endpoint port
ROCKETCHAT_METRICS_PORT=3000

# Set metrics collection interval (milliseconds)
ROCKETCHAT_METRICS_INTERVAL=30000
```

## Performance Considerations

### 1. Metrics Collection Overhead
- **Minimal Impact**: Metrics collection is designed to have minimal performance impact
- **Asynchronous Updates**: Most metrics are updated asynchronously
- **Efficient Storage**: Uses Prometheus client's efficient metric storage

### 2. Memory Usage
- **Bounded Memory**: Histograms and summaries use bounded memory
- **Garbage Collection**: Implements GC-aware metrics collection
- **Resource Cleanup**: Proper cleanup of expired metrics

### 3. Network Overhead
- **Compressed Export**: Metrics endpoint supports compression
- **Efficient Format**: Prometheus format is optimized for scraping
- **Rate Limiting**: Built-in protection against excessive requests

## Monitoring & Alerting

### 1. Key Metrics to Monitor
```yaml
# High-level system health
- rocketchat_total_users: Total user count
- rocketchat_ddp_sessions_count: Active sessions
- rocketchat_total_rooms: Total room count

# Performance indicators
- rocketchat_meteor_methods: Method response times
- rocketchat_rest_api: API response times
- rocketchat_message_roundtrip_time: Message delivery performance

# Error rates
- rocketchat_deprecations: Deprecation warnings
- rocketchat_ddp_rate_limit_exceeded: Rate limiting events
```

### 2. Alerting Rules
```yaml
# High error rate alert
- alert: HighErrorRate
  expr: rate(rocketchat_deprecations[5m]) > 0.1
  for: 2m
  labels:
    severity: warning
  annotations:
    summary: High error rate detected

# Performance degradation alert
- alert: SlowMethodResponse
  expr: histogram_quantile(0.95, rocketchat_meteor_methods) > 5000
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: Method response time degraded
```

## Integration Points

### 1. Prometheus Ecosystem
- **Prometheus Server**: Primary metrics collection
- **Grafana**: Metrics visualization and dashboards
- **AlertManager**: Alert routing and notification

### 2. Rocket.Chat Modules
- **Statistics Module**: Provides data for metrics
- **Settings Module**: Configuration management
- **Logger Module**: Error tracking and debugging

### 3. External Monitoring
- **Kubernetes**: Container orchestration metrics
- **Docker**: Container resource usage
- **System Monitoring**: OS-level metrics integration

## Troubleshooting

### Common Issues

1. **Metrics Not Updating**
   - Check if metrics collection is enabled
   - Verify Prometheus client configuration
   - Check for errors in server logs

2. **High Memory Usage**
   - Review histogram bucket configuration
   - Check for metric cardinality issues
   - Verify cleanup procedures

3. **Performance Impact**
   - Monitor metrics collection timing
   - Check for excessive metric updates
   - Review Prometheus client settings

### Debug Commands
```typescript
// Check if metrics are being collected
console.log('Metrics enabled:', !!metrics);

// Verify Prometheus client status
console.log('Client status:', client.register.getMetricsAsString());

// Check specific metric values
console.log('Total users:', metrics.totalUsers.get());
console.log('DDP sessions:', metrics.ddpSessions.get());
```

## Best Practices

### 1. Metric Naming
- **Consistent Prefix**: Use `rocketchat_` prefix for all metrics
- **Descriptive Names**: Choose clear, descriptive metric names
- **Label Consistency**: Use consistent label names across related metrics

### 2. Performance Optimization
- **Efficient Updates**: Update metrics efficiently without blocking
- **Batch Operations**: Batch related metric updates when possible
- **Memory Management**: Monitor memory usage of histograms and summaries

### 3. Monitoring Strategy
- **Key Metrics**: Focus on business-critical metrics first
- **Alerting**: Set up meaningful alerting rules
- **Documentation**: Document all custom metrics and their purposes

## Future Enhancements

### 1. Advanced Metrics
- **Business Metrics**: User engagement, feature usage
- **Predictive Analytics**: Performance trend analysis
- **Custom Dashboards**: Built-in metrics visualization

### 2. Integration Improvements
- **OpenTelemetry**: Standard observability protocol support
- **Distributed Tracing**: Request tracing across services
- **APM Integration**: Application Performance Monitoring tools

### 3. Automation
- **Auto-scaling**: Metrics-based auto-scaling decisions
- **Self-healing**: Automatic issue detection and resolution
- **Capacity Planning**: Predictive capacity requirements

## Contributing

When contributing to the metrics module:

1. **Follow Prometheus Best Practices** for metric design
2. **Add Comprehensive Tests** for new metrics
3. **Document Metric Purpose** and expected values
4. **Consider Performance Impact** of new metric collection
5. **Update Integration Tests** for monitoring systems

## Related Documentation

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Statistics Module Documentation](../statistics/README-AI.md)
- [Settings Module Documentation](../settings/README.md)
- [Logger Module Documentation](../logger/README.md) 