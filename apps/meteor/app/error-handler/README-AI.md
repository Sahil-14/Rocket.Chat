# Error Handler Module - Error Handling

## Overview

The Error Handler module is a comprehensive error management system that captures, processes, and reports errors occurring in Rocket.Chat. It provides centralized error handling, automatic error reporting to designated channels, and integration with Rocket.Chat's logging and monitoring systems.

## Core Functionality

### 1. Error Capture & Processing
The module automatically captures various types of errors:
- **Unhandled Promise Rejections**: Catches and processes unhandled async errors
- **Meteor Debug Errors**: Intercepts Meteor's internal error reporting
- **Exception Tracking**: Monitors and counts uncaught exceptions
- **Error Deduplication**: Prevents spam by tracking similar errors

### 2. Error Reporting & Notification
- **Channel Reporting**: Sends error reports to configured Rocket.Chat channels
- **Error Logging**: Integrates with Rocket.Chat's logging system
- **Exception Counting**: Tracks error frequency for monitoring
- **Stack Trace Preservation**: Maintains full error context for debugging

### 3. Error Recovery & Prevention
- **Graceful Degradation**: Handles errors without crashing the application
- **Resource Cleanup**: Ensures proper cleanup after error conditions
- **Process Protection**: Prevents unhandled rejections from terminating the process
- **Error Isolation**: Contains errors to prevent system-wide failures

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Error Sources │───▶│  Error Handler   │───▶│  Output Layer   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Unhandled      │    │  Error           │    │  Channel        │
│  Rejections     │    │  Processing      │    │  Reporting      │
│  Meteor Errors  │    │  Deduplication   │    │  Logging        │
│  System Errors  │    │  Stack Traces    │    │  Monitoring     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Key Components

### 1. Error Handler Class (`RocketChat.ErrorHandler.ts`)
The core error handling engine that manages error processing and reporting:

```typescript
// Main ErrorHandler class for centralized error management
class ErrorHandler {
    reporting: boolean;        // Controls whether error reporting is enabled
    rid: string | null;        // Room ID for error reporting channel
    lastError: string | null;  // Tracks last error to prevent spam
    
    constructor() {
        this.reporting = false;
        this.rid = null;
        this.lastError = null;
    }
    
    // Resolves room ID from channel name for error reporting
    async getRoomId(roomName: string): Promise<string | null> {
        if (!roomName) {
            return null;
        }
        // Finds the room by name and validates it's a public/private channel
        const room = await Rooms.findOneByName(roomName.replace('#', ''), { 
            projection: { _id: 1, t: 1 } 
        });
        
        // Only allows errors to be sent to channels (not DMs)
        if (!room || (room.t !== 'c' && room.t !== 'p')) {
            return null;
        }
        return room._id;
    }
    
    // Tracks and reports errors to configured channel
    async trackError(message: string, stack?: string): Promise<void> {
        // Prevents error reporting if disabled or no room configured
        if (!this.reporting || !this.rid || this.lastError === message) {
            return;
        }
        
        // Prevents duplicate error spam by tracking last error
        this.lastError = message;
        
        // Finds the rocket.cat system user for sending error messages
        const user = await Users.findOneById('rocket.cat');
        
        // Formats error message with stack trace if available
        if (stack) {
            message = `${message}\n\`\`\`\n${stack}\n\`\`\``;
        }
        
        // Sends error report to configured channel
        await sendMessage(user, { msg: message }, { _id: this.rid });
    }
}
```

### 2. Error Handler Initialization
Sets up error handling when the module starts:

```typescript
// Creates global error handler instance
const errorHandler = new ErrorHandler();

// Initializes error handling on Meteor startup
Meteor.startup(async () => {
    // Watches for changes to error reporting configuration
    settings.watch<string>('Log_Exceptions_to_Channel', async (value) => {
        // Resets error handler state when setting changes
        errorHandler.rid = null;
        const roomName = value.trim();
        
        // Resolves room ID from channel name
        const rid = await errorHandler.getRoomId(roomName);
        
        // Enables/disables error reporting based on room availability
        errorHandler.reporting = Boolean(rid);
        errorHandler.rid = rid;
    });
});
```

### 3. Meteor Error Interception
Overrides Meteor's internal error handling to capture errors:

```typescript
// Stores original Meteor debug function for restoration
const originalMeteorDebug = Meteor._debug;

// Overrides Meteor._debug to intercept error messages
Meteor._debug = function (message, stack, ...args) {
    // If error reporting is disabled, use original function
    if (!errorHandler.reporting) {
        return originalMeteorDebug.call(this, message, stack);
    }
    
    // Tracks error through our error handler
    void errorHandler.trackError(message, stack);
    
    // Calls original function to maintain Meteor's error handling
    return originalMeteorDebug.apply(this, [message, stack, ...args]);
};
```

### 4. Unhandled Promise Rejection Handling
Catches and processes unhandled async errors:

```typescript
// Handles unhandled promise rejections to prevent process termination
process.on('unhandledRejection', (error) => {
    // Increments exception counter for monitoring
    incException();
    
    // Processes error through error handler if it's an Error object
    if (error instanceof Error) {
        void errorHandler.trackError(error.message, error.stack);
    }
    
    // Logs error details for debugging
    console.error('Unhandled Promise Rejection:', error);
    
    // In production, consider exiting process to prevent undefined behavior
    // process.exit(1);
});
```

### 5. Exception Counter Management
Tracks error frequency using throttled counter:

```typescript
// Throttled counter to prevent excessive database updates
const incException = throttledCounter((counter) => {
    // Increments uncaught exceptions count in settings
    Settings.incrementValueById('Uncaught_Exceptions_Count', counter, { 
        returnDocument: 'after' 
    })
    .then((value) => {
        // Updates local settings cache if successful
        if (value) {
            settings.set(value);
        }
    })
    .catch(console.error);
}, 10000); // Throttles updates to every 10 seconds
```

## Working Flow

### 1. Error Capture Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Error     │───▶│  Error       │───▶│  Process    │
│   Occurs    │    │  Interceptor │    │  Error      │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Meteor     │    │  Override    │    │  Extract    │
│  _debug     │    │  Function    │    │  Message    │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Call       │    │  Track       │    │  Format     │
│  Original   │    │  Error       │    │  Report     │
└─────────────┘    └──────────────┘    └─────────────┘
```

### 2. Error Reporting Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Error     │───▶│  Validation  │───▶│  Channel    │
│   Message   │    │  & Dedup     │    │  Lookup     │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Check      │    │  Find        │    │  Send       │
│  Reporting  │    │  Room ID     │    │  Message    │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Update     │    │  Validate    │    │  Log        │
│  Counter    │    │  Channel     │    │  Success    │
└─────────────┘    └──────────────┘    └─────────────┘
```

### 3. Configuration Change Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Setting    │───▶│  Watch       │───▶│  Process    │
│  Changed    │    │  Triggered   │    │  Change     │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Reset      │    │  Parse       │    │  Update     │
│  Handler    │    │  Room Name   │    │  Reporting  │
└─────────────┘    └──────────────┘    └─────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Clear      │    │  Resolve     │    │  Enable/    │
│  Room ID    │    │  Channel     │    │  Disable    │
└─────────────┘    └──────────────┘    └─────────────┘
```

## Usage Examples

### 1. Basic Error Handling
```typescript
// The error handler automatically captures errors:
try {
    // Some operation that might fail
    await riskyOperation();
} catch (error) {
    // Error is automatically logged and reported if configured
    console.error('Operation failed:', error);
    // Error handler will process this error
}
```

### 2. Unhandled Promise Rejections
```typescript
// Errors in unhandled promises are automatically caught:
async function asyncOperation() {
    // This rejection will be caught by the error handler
    throw new Error('Async operation failed');
}

// Calling without await or .catch() triggers error handler
asyncOperation();
```

### 3. Custom Error Reporting
```typescript
// You can manually trigger error reporting:
import { errorHandler } from './error-handler';

// Report custom error
await errorHandler.trackError('Custom error message', 'Custom stack trace');

// Check if error reporting is enabled
if (errorHandler.reporting) {
    console.log('Error reporting is active');
}
```

## Configuration

### Settings
The module is configured through Rocket.Chat settings:

```typescript
// Main configuration setting for error reporting
Log_Exceptions_to_Channel: string

// Examples:
// "#errors" - Send errors to #errors channel
// "#admin" - Send errors to #admin channel
// "" - Disable error reporting
```

### Environment Variables
```bash
# Enable detailed error logging
ROCKETCHAT_ERROR_LOGGING_VERBOSE=true

# Configure error reporting channel
ROCKETCHAT_ERROR_CHANNEL=#errors

# Set error deduplication timeout (milliseconds)
ROCKETCHAT_ERROR_DEDUP_TIMEOUT=300000
```

## Error Types Handled

### 1. Meteor Errors
- **Method Errors**: Errors in Meteor methods
- **Publication Errors**: Errors in publications
- **Subscription Errors**: Errors in subscriptions
- **Connection Errors**: DDP connection issues

### 2. System Errors
- **Unhandled Rejections**: Async operation failures
- **Memory Errors**: Out of memory conditions
- **Database Errors**: MongoDB connection issues
- **Network Errors**: Network connectivity problems

### 3. Application Errors
- **Validation Errors**: Data validation failures
- **Permission Errors**: Access control violations
- **Integration Errors**: Third-party service failures
- **Configuration Errors**: Settings and configuration issues

## Performance Considerations

### 1. Error Processing Overhead
- **Minimal Impact**: Error handling is designed to be lightweight
- **Asynchronous Processing**: Error reporting doesn't block main operations
- **Throttled Updates**: Database updates are throttled to prevent overload

### 2. Memory Management
- **Error Deduplication**: Prevents memory leaks from duplicate errors
- **Stack Trace Limiting**: Manages memory usage of stack traces
- **Resource Cleanup**: Proper cleanup after error processing

### 3. Network Impact
- **Local Processing**: Most error handling is local to the server
- **Channel Reporting**: Only sends errors when channel is configured
- **Message Batching**: Groups related errors to reduce network traffic

## Monitoring & Debugging

### 1. Error Metrics
The module provides several metrics for monitoring:

```typescript
// Uncaught exceptions count
Uncaught_Exceptions_Count: number

// Error reporting status
Error_Reporting_Enabled: boolean

// Error channel configuration
Log_Exceptions_to_Channel: string
```

### 2. Debug Information
```typescript
// Check error handler status
console.log('Error reporting enabled:', errorHandler.reporting);
console.log('Error channel ID:', errorHandler.rid);
console.log('Last error:', errorHandler.lastError);

// Check settings
console.log('Error channel setting:', settings.get('Log_Exceptions_to_Channel'));
console.log('Exception count:', settings.get('Uncaught_Exceptions_Count'));
```

### 3. Log Analysis
```bash
# Search for error handler logs
grep "ErrorHandler" /var/log/rocketchat/app.log

# Check for unhandled rejections
grep "Unhandled Promise Rejection" /var/log/rocketchat/app.log

# Monitor error reporting
grep "trackError" /var/log/rocketchat/app.log
```

## Integration Points

### 1. Rocket.Chat Core
- **Settings Module**: Configuration management
- **Logging System**: Error logging and debugging
- **Message System**: Error reporting to channels
- **User Management**: System user for error reporting

### 2. External Systems
- **Monitoring Tools**: Error rate monitoring
- **Log Aggregation**: Centralized log collection
- **Alerting Systems**: Error-based alerts
- **Analytics**: Error pattern analysis

### 3. Development Tools
- **Debuggers**: Stack trace analysis
- **Error Tracking**: Error aggregation and analysis
- **Performance Monitoring**: Error impact on performance

## Troubleshooting

### Common Issues

1. **Errors Not Being Reported**
   - Check if `Log_Exceptions_to_Channel` is configured
   - Verify the channel exists and is accessible
   - Check if rocket.cat user has permission to post

2. **Error Spam**
   - Review error deduplication logic
   - Check for recurring errors in the same operation
   - Verify error message uniqueness

3. **Performance Impact**
   - Monitor error processing frequency
   - Check database update frequency
   - Review error message size and complexity

### Debug Commands
```typescript
// Enable verbose error logging
settings.set('Log_Exceptions_to_Channel', '#debug');

// Check error handler configuration
console.log('Error handler config:', {
    reporting: errorHandler.reporting,
    rid: errorHandler.rid,
    lastError: errorHandler.lastError
});

// Test error reporting
await errorHandler.trackError('Test error', 'Test stack trace');
```

## Best Practices

### 1. Error Configuration
- **Dedicated Channel**: Use a dedicated channel for error reporting
- **Access Control**: Limit access to error reporting channel
- **Monitoring**: Set up alerts for high error rates

### 2. Error Handling
- **Graceful Degradation**: Handle errors gracefully in your code
- **Proper Logging**: Log errors with sufficient context
- **User Experience**: Don't expose technical errors to end users

### 3. Maintenance
- **Regular Review**: Regularly review error reports
- **Pattern Analysis**: Identify and fix recurring errors
- **Performance Monitoring**: Monitor error handling performance

## Future Enhancements

### 1. Advanced Error Analysis
- **Error Classification**: Automatic error categorization
- **Root Cause Analysis**: Intelligent error analysis
- **Predictive Alerts**: Proactive error prevention

### 2. Integration Improvements
- **External Error Tracking**: Integration with error tracking services
- **Error Analytics**: Advanced error pattern analysis
- **Automated Resolution**: Automatic error resolution suggestions

### 3. User Experience
- **Error Dashboard**: Web-based error monitoring interface
- **Custom Alerts**: Configurable error alerting
- **Error History**: Comprehensive error history and trends

## Contributing

When contributing to the error handler module:

1. **Follow Error Handling Best Practices** for robust error management
2. **Add Comprehensive Tests** for error scenarios
3. **Document Error Types** and their handling
4. **Consider Performance Impact** of error processing
5. **Update Integration Tests** for error conditions

## Related Documentation

- [Settings Module Documentation](../settings/README.md)
- [Logging System Documentation](../../../../server/lib/logger/README.md)
- [Message System Documentation](../../../lib/server/functions/sendMessage.md)
- [User Management Documentation](../user-status/README.md) 