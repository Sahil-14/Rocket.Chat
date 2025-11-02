# Rocket.Chat Logging System

## Overview

The Rocket.Chat Logging System provides a comprehensive, structured logging solution for both server-side and client-side applications. It offers multiple log levels, customizable sections, and centralized log management through the LoggerManager singleton. The system is designed to provide detailed debugging information while maintaining performance and flexibility.

## Architecture

The logging system consists of two main components:

```
app/logger/
├── README.md              # Basic usage documentation
├── Logger.ts              # Core Logger class implementation
├── LoggerManager.ts       # Global logging management singleton
└── types/                 # TypeScript type definitions
    ├── LogLevel.ts        # Log level enumerations
    ├── LogSection.ts      # Section configuration types
    └── LoggerOptions.ts   # Logger configuration options
```

## Core Components

### 1. Logger Class

The main Logger class provides structured logging with customizable sections and methods.

**Code Example:**
```typescript
class Logger {
    private name: string;                    // Logger instance name
    private sections: Record<string, string>; // Custom section definitions
    private methods: Record<string, LogMethod>; // Custom method definitions
    
    constructor(name: string, options?: LoggerOptions) {
        this.name = name;
        this.sections = options?.sections || {};
        this.methods = options?.methods || {};
        
        // Initialize default logging methods
        this.initializeDefaultMethods();
        // Initialize custom sections
        this.initializeSections();
    }
    
    // Initialize default logging methods (debug, info, warn, error, etc.)
    private initializeDefaultMethods(): void {
        this.debug = this.createLogMethod('debug', 2, 'blue');
        this.info = this.createLogMethod('info', 1, 'blue');
        this.success = this.createLogMethod('success', 1, 'green');
        this.warn = this.createLogMethod('warn', 1, 'magenta');
        this.error = this.createLogMethod('error', 0, 'red');
    }
    
    // Create a logging method with specific level and color
    private createLogMethod(name: string, level: number, color: string): LogMethod {
        return (message: string, ...args: any[]) => {
            // Check if logging is enabled and level is appropriate
            if (!LoggerManager.enabled || level < LoggerManager.logLevel) {
                return;
            }
            
            // Format the log message with proper styling
            const formattedMessage = this.formatMessage(name, message, color);
            console.log(formattedMessage, ...args);
        };
    }
}
```

**Explanation:** The Logger class creates a structured logging interface with customizable sections and methods. Each method has a specific log level and color for easy identification in console output.

### 2. LoggerManager Singleton

A global singleton that controls logging behavior across the entire application.

**Code Example:**
```typescript
class LoggerManager {
    private static instance: LoggerManager;
    
    // Global logging configuration
    public enabled: boolean = false;           // Master switch for all logging
    public showPackage: boolean = false;       // Show package origin in logs
    public showFileAndLine: boolean = false;   // Show file and line numbers
    public logLevel: number = 0;               // Minimum log level to display
    
    private constructor() {
        // Private constructor for singleton pattern
    }
    
    public static getInstance(): LoggerManager {
        if (!LoggerManager.instance) {
            LoggerManager.instance = new LoggerManager();
        }
        return LoggerManager.instance;
    }
    
    // Enable logging with optional flush of queued messages
    public enable(flushQueue: boolean = false): void {
        this.enabled = true;
        
        if (flushQueue) {
            // Process any queued log messages
            this.flushQueuedMessages();
        }
    }
    
    // Disable all logging
    public disable(): void {
        this.enabled = false;
    }
    
    // Set the minimum log level (0 = error, 1 = warn/info, 2 = debug)
    public setLogLevel(level: number): void {
        this.logLevel = Math.max(0, Math.min(2, level));
    }
}
```

**Explanation:** The LoggerManager provides centralized control over all logging behavior, allowing developers to enable/disable logging globally, set log levels, and control the display of additional context information.

### 3. Log Levels and Methods

The system provides multiple log levels with different priorities and visual representations.

**Code Example:**
```typescript
// Default logging methods with their properties
const defaultMethods = {
    debug: {
        name: 'debug',
        color: 'blue',
        level: 2,                    // Highest level - most verbose
        description: 'Detailed debugging information'
    },
    log: {
        name: 'info',
        color: 'blue',
        level: 1,                    // Medium level - general information
        description: 'General information messages'
    },
    info: {
        name: 'info',
        color: 'blue',
        level: 1,                    // Same as log
        description: 'Informational messages'
    },
    success: {
        name: 'info',
        color: 'green',              // Green color for success
        level: 1,                    // Medium level
        description: 'Success messages'
    },
    warn: {
        name: 'warn',
        color: 'magenta',            // Magenta color for warnings
        level: 1,                    // Medium level
        description: 'Warning messages'
    },
    error: {
        name: 'error',
        color: 'red',                // Red color for errors
        level: 0,                    // Lowest level - highest priority
        description: 'Error messages (always shown)'
    }
};
```

**Explanation:** Each log level has a specific priority (0-2) and color coding. Lower numbers indicate higher priority, with error (0) always being displayed when logging is enabled.

## Usage Patterns

### 1. Basic Logger Creation

**Code Example:**
```typescript
// Create a simple logger for a module
const logger = new Logger('UserService');

// Basic logging
logger.info('User service initialized');
logger.debug('Processing user request', { userId: '123', action: 'login' });
logger.warn('User session expired', { userId: '123', lastActivity: '2024-01-01' });
logger.error('Failed to authenticate user', { userId: '123', error: 'Invalid credentials' });
```

**Explanation:** Create a logger instance with a descriptive name, then use the appropriate method for the type of information you want to log. The debug method is useful for detailed troubleshooting information.

### 2. Sectioned Logging

**Code Example:**
```typescript
// Create a logger with custom sections for better organization
const logger = new Logger('LDAP', {
    sections: {
        connection: 'Connection',     // LDAP ➔ Connection.info connecting
        bind: 'Bind',                // LDAP ➔ Bind.info authenticating
        search: 'Search',            // LDAP ➔ Search.info querying
        auth: 'Auth'                 // LDAP ➔ Auth.info validating
    }
});

// Use sections for organized logging
logger.info('LDAP service started');                    // LDAP ➔ info LDAP service started
logger.connection.info('connecting to server');         // LDAP ➔ Connection.info connecting to server
logger.bind.info('authenticating user');               // LDAP ➔ Bind.info authenticating user
logger.search.info('querying user directory');         // LDAP ➔ Search.info querying user directory
logger.auth.info('validating credentials');            // LDAP ➔ Auth.info validating credentials
```

**Explanation:** Sections provide logical grouping of log messages, making it easier to filter and understand logs related to specific functionality. Each section inherits all the standard logging methods.

### 3. Custom Method Creation

**Code Example:**
```typescript
// Create a logger with custom methods for specific use cases
const logger = new Logger('Database', {
    methods: {
        query: {
            name: 'query',
            color: 'cyan',
            level: 1,
            description: 'Database query logging'
        },
        transaction: {
            name: 'transaction',
            color: 'yellow',
            level: 1,
            description: 'Transaction logging'
        }
    }
});

// Use custom methods
logger.query('SELECT * FROM users WHERE active = true');           // Database ➔ query SELECT * FROM users WHERE active = true
logger.transaction('BEGIN transaction for user update');          // Database ➔ transaction BEGIN transaction for user update
logger.info('Database connection established');                   // Database ➔ info Database connection established
```

**Explanation:** Custom methods allow you to create specialized logging for specific operations, with custom colors and descriptions that make logs more meaningful and easier to filter.

### 4. Global Logging Control

**Code Example:**
```typescript
// Get the global logger manager instance
const loggerManager = LoggerManager.getInstance();

// Enable logging globally
loggerManager.enabled = true;

// Set log level to show only errors and warnings (level 1 and below)
loggerManager.logLevel = 1;

// Show additional context information
loggerManager.showPackage = true;        // Show package origin
loggerManager.showFileAndLine = true;    // Show file and line numbers

// Disable logging for production
loggerManager.enabled = false;

// Re-enable with queue flush
loggerManager.enable(true);
```

**Explanation:** The LoggerManager provides centralized control over all logging behavior, allowing you to adjust logging levels and visibility based on environment or debugging needs.

## Working Flows

### 1. Logger Initialization Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant LM as LoggerManager
    participant Logger as Logger Instance
    participant Console as Console Output
    
    App->>LM: getInstance()
    LM->>LM: Create singleton instance
    LM->>App: Return instance
    
    App->>Logger: new Logger(name, options)
    Logger->>Logger: Initialize default methods
    Logger->>Logger: Initialize custom sections
    Logger->>Logger: Initialize custom methods
    App->>App: Store logger instance
    
    App->>Logger: logger.info(message)
    Logger->>LM: Check if enabled
    LM->>Logger: Return enabled status
    Logger->>Logger: Check log level
    Logger->>Console: Output formatted message
```

### 2. Sectioned Logging Flow

```mermaid
sequenceDiagram
    participant Logger as Logger
    participant Section as Section Method
    participant Method as Log Method
    participant Console as Console Output
    
    Logger->>Section: logger.section.method(message)
    Section->>Section: Validate section exists
    Section->>Method: Call log method
    Method->>Method: Check LoggerManager settings
    Method->>Method: Format message with section
    Method->>Console: Output sectioned message
```

### 3. Log Level Filtering Flow

```mermaid
flowchart TD
    A[Log Method Called] --> B{Logger Enabled?}
    B -->|No| C[Return Early]
    B -->|Yes| D{Log Level >= Min Level?}
    D -->|No| C
    D -->|Yes| E[Format Message]
    E --> F[Add Context Info]
    F --> G[Output to Console]
    G --> H[End]
```

## Best Practices

### 1. Logger Naming

**Code Example:**
```typescript
// Good: Descriptive, hierarchical names
const logger = new Logger('UserService.Authentication');
const logger = new Logger('Database.MongoDB.Connection');
const logger = new Logger('API.REST.Endpoints');

// Avoid: Generic or unclear names
const logger = new Logger('Logger');           // Too generic
const logger = new Logger('Stuff');            // Unclear purpose
const logger = new Logger('123');              // Non-descriptive
```

**Explanation:** Use descriptive, hierarchical names that clearly indicate the module or component the logger represents. This makes it easier to filter and understand logs.

### 2. Log Level Usage

**Code Example:**
```typescript
// Error: Critical issues that need immediate attention
logger.error('Database connection failed', { 
    error: err.message, 
    retryCount: 3 
});

// Warn: Issues that don't break functionality but need attention
logger.warn('High memory usage detected', { 
    memoryUsage: process.memoryUsage().heapUsed,
    threshold: 1000000000 
});

// Info: General operational information
logger.info('User authenticated successfully', { 
    userId: '123', 
    method: 'password' 
});

// Debug: Detailed information for troubleshooting
logger.debug('Processing user request', { 
    userId: '123', 
    requestId: 'req-456', 
    timestamp: new Date().toISOString() 
});
```

**Explanation:** Use appropriate log levels based on the importance and detail of the information. Error for critical issues, warn for concerning situations, info for general operations, and debug for detailed troubleshooting.

### 3. Structured Logging

**Code Example:**
```typescript
// Good: Structured data with context
logger.info('User action performed', {
    userId: '123',
    action: 'message_sent',
    roomId: 'room-456',
    timestamp: new Date().toISOString(),
    metadata: {
        messageLength: message.length,
        hasAttachments: Boolean(attachments)
    }
});

// Avoid: Unstructured or unclear messages
logger.info('User did something');                    // Too vague
logger.info('User 123 sent message in room 456');    // Hard to parse
```

**Explanation:** Use structured logging with consistent data formats that include relevant context. This makes logs easier to parse, filter, and analyze.

### 4. Performance Considerations

**Code Example:**
```typescript
// Good: Conditional logging to avoid expensive operations
if (logger.isDebugEnabled()) {
    logger.debug('Expensive operation result', {
        result: await expensiveCalculation(),
        duration: Date.now() - startTime
    });
}

// Good: Lazy evaluation of log parameters
logger.debug('User data', {
    userId: '123',
    // Only compute expensive data if debug is enabled
    expensiveData: () => computeExpensiveData()
});

// Avoid: Always computing expensive data
logger.debug('User data', {
    userId: '123',
    expensiveData: await expensiveCalculation()  // Always computed
});
```

**Explanation:** Use conditional logging and lazy evaluation to avoid performance impact when logging is disabled or at lower levels.

## Integration Points

### 1. Meteor Integration

The logging system integrates seamlessly with Meteor's development and production environments.

### 2. Console Output

All logs are directed to the console with proper formatting and color coding.

### 3. Error Tracking

Error logs automatically include stack traces and file/line information when available.

### 4. Performance Monitoring

The system can be extended to integrate with performance monitoring and alerting systems.

## Troubleshooting

### Common Issues

1. **Logs Not Appearing**
   - Check if `LoggerManager.enabled` is true
   - Verify log level is appropriate
   - Ensure logger instance is properly created

2. **Performance Issues**
   - Use conditional logging for expensive operations
   - Avoid logging in tight loops
   - Consider log level filtering

3. **Unreadable Output**
   - Check color support in your terminal
   - Verify log formatting options
   - Use structured logging for complex data

## Future Enhancements

- **Log Persistence**: File-based logging for production environments
- **Remote Logging**: Integration with external logging services
- **Log Analytics**: Built-in log analysis and reporting tools
- **Performance Metrics**: Automatic performance impact monitoring
- **Custom Formatters**: User-defined log message formats
- **Log Rotation**: Automatic log file management
- **Search and Filtering**: Advanced log search capabilities 