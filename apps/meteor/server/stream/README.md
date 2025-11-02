# Stream Directory Documentation

## 🌊 Stream Utilities & Output Handling Overview

The `stream/` directory contains **stream utilities and output handling** for Rocket.Chat. This provides stream processing, output management, and data flow utilities for the application.

## 📁 Stream Directory Structure

```
stream/
└── stdout.ts                       # 📤 Standard output stream utilities
```

## 🔧 Core Stream Components Documentation

### **1. Standard Output Stream Utilities** (`stdout.ts`)
**Role**: Standard output stream management
- **Functionality**: Output handling, stream processing, data flow management
- **Key Features**:
  - Standard output processing
  - Stream data handling
  - Output formatting
  - Stream monitoring

#### **Standard Output Stream Implementation**
```typescript
// Standard output stream utilities
import { Transform, Readable, Writable } from 'stream';

class StreamUtilities {
    private outputStream: Writable;
    private errorStream: Writable;
    private logStream: Writable;
    
    constructor() {
        this.initializeStreams();
    }
    
    // Initialize stream handlers
    private initializeStreams() {
        // Set up standard output stream
        this.outputStream = process.stdout;
        this.errorStream = process.stderr;
        
        // Create log stream
        this.logStream = new Writable({
            write: (chunk, encoding, callback) => {
                this.processLogOutput(chunk.toString());
                callback();
            }
        });
        
        // Pipe log stream to stdout
        this.logStream.pipe(this.outputStream);
    }
    
    // Process log output
    private processLogOutput(data: string) {
        try {
            // Parse log data
            const logEntry = this.parseLogEntry(data);
            
            // Format log entry
            const formattedLog = this.formatLogEntry(logEntry);
            
            // Write to output stream
            this.outputStream.write(formattedLog + '\n');
            
            // Store log entry if needed
            this.storeLogEntry(logEntry);
        } catch (error) {
            Logger.error('Stream processing failed:', error);
        }
    }
    
    // Parse log entry
    private parseLogEntry(data: string) {
        try {
            // Try to parse as JSON
            const parsed = JSON.parse(data);
            return {
                timestamp: new Date(),
                level: parsed.level || 'info',
                message: parsed.message || data,
                metadata: parsed.metadata || {},
                source: parsed.source || 'application'
            };
        } catch (error) {
            // Fallback to plain text
            return {
                timestamp: new Date(),
                level: 'info',
                message: data,
                metadata: {},
                source: 'application'
            };
        }
    }
    
    // Format log entry
    private formatLogEntry(logEntry: any) {
        const timestamp = logEntry.timestamp.toISOString();
        const level = logEntry.level.toUpperCase().padEnd(5);
        const source = logEntry.source.padEnd(15);
        const message = logEntry.message;
        
        return `[${timestamp}] ${level} [${source}] ${message}`;
    }
    
    // Store log entry
    private async storeLogEntry(logEntry: any) {
        try {
            // Store in database if configured
            if (settings.get('Logging_StoreInDatabase')) {
                await LogEntries.insert({
                    timestamp: logEntry.timestamp,
                    level: logEntry.level,
                    message: logEntry.message,
                    metadata: logEntry.metadata,
                    source: logEntry.source
                });
            }
        } catch (error) {
            Logger.error('Failed to store log entry:', error);
        }
    }
    
    // Create output stream
    createOutputStream(options: any = {}) {
        const transform = new Transform({
            objectMode: true,
            transform: (chunk, encoding, callback) => {
                try {
                    const processed = this.processOutputChunk(chunk, options);
                    callback(null, processed);
                } catch (error) {
                    callback(error);
                }
            }
        });
        
        return transform;
    }
    
    // Process output chunk
    private processOutputChunk(chunk: any, options: any) {
        let processed = chunk;
        
        // Apply formatting if specified
        if (options.format) {
            processed = this.formatOutput(processed, options.format);
        }
        
        // Apply filtering if specified
        if (options.filter) {
            processed = this.filterOutput(processed, options.filter);
        }
        
        // Apply transformation if specified
        if (options.transform) {
            processed = options.transform(processed);
        }
        
        return processed;
    }
    
    // Format output
    private formatOutput(data: any, format: string) {
        switch (format) {
            case 'json':
                return JSON.stringify(data, null, 2);
            case 'pretty':
                return this.prettyFormat(data);
            case 'compact':
                return this.compactFormat(data);
            default:
                return data;
        }
    }
    
    // Pretty format output
    private prettyFormat(data: any) {
        if (typeof data === 'object') {
            return JSON.stringify(data, null, 2);
        }
        return data.toString();
    }
    
    // Compact format output
    private compactFormat(data: any) {
        if (typeof data === 'object') {
            return JSON.stringify(data);
        }
        return data.toString();
    }
    
    // Filter output
    private filterOutput(data: any, filter: any) {
        if (typeof filter === 'function') {
            return filter(data);
        }
        
        if (typeof filter === 'object') {
            return this.applyObjectFilter(data, filter);
        }
        
        return data;
    }
    
    // Apply object filter
    private applyObjectFilter(data: any, filter: any) {
        if (typeof data !== 'object') {
            return data;
        }
        
        const filtered = {};
        for (const [key, value] of Object.entries(data)) {
            if (filter[key] !== false) {
                filtered[key] = value;
            }
        }
        
        return filtered;
    }
    
    // Create error stream
    createErrorStream() {
        const transform = new Transform({
            objectMode: true,
            transform: (chunk, encoding, callback) => {
                try {
                    const errorData = this.processErrorData(chunk);
                    callback(null, errorData);
                } catch (error) {
                    callback(error);
                }
            }
        });
        
        return transform;
    }
    
    // Process error data
    private processErrorData(error: any) {
        return {
            timestamp: new Date(),
            type: 'error',
            message: error.message || error.toString(),
            stack: error.stack,
            metadata: {
                name: error.name,
                code: error.code,
                ...error.metadata
            }
        };
    }
    
    // Create monitoring stream
    createMonitoringStream() {
        const transform = new Transform({
            objectMode: true,
            transform: (chunk, encoding, callback) => {
                try {
                    const metrics = this.extractMetrics(chunk);
                    callback(null, metrics);
                } catch (error) {
                    callback(error);
                }
            }
        });
        
        return transform;
    }
    
    // Extract metrics from data
    private extractMetrics(data: any) {
        const metrics = {
            timestamp: new Date(),
            type: 'metrics',
            data: {}
        };
        
        // Extract performance metrics
        if (data.performance) {
            metrics.data.performance = {
                memoryUsage: process.memoryUsage(),
                cpuUsage: process.cpuUsage(),
                uptime: process.uptime()
            };
        }
        
        // Extract application metrics
        if (data.application) {
            metrics.data.application = {
                activeConnections: data.application.activeConnections || 0,
                messageCount: data.application.messageCount || 0,
                userCount: data.application.userCount || 0
            };
        }
        
        return metrics;
    }
    
    // Write to stream
    writeToStream(stream: Writable, data: any) {
        return new Promise((resolve, reject) => {
            stream.write(data, (error) => {
                if (error) {
                    reject(error);
                } else {
                    resolve();
                }
            });
        });
    }
    
    // Pipe streams
    pipeStreams(source: Readable, destination: Writable) {
        return new Promise((resolve, reject) => {
            source.pipe(destination);
            
            source.on('end', resolve);
            source.on('error', reject);
            destination.on('error', reject);
        });
    }
    
    // Get stream statistics
    getStreamStats() {
        return {
            outputStream: {
                writable: this.outputStream.writable,
                writableLength: this.outputStream.writableLength
            },
            errorStream: {
                writable: this.errorStream.writable,
                writableLength: this.errorStream.writableLength
            },
            logStream: {
                writable: this.logStream.writable,
                writableLength: this.logStream.writableLength
            }
        };
    }
}

// Export stream utilities
export const streamUtilities = new StreamUtilities();
```

## 🔄 Stream Flow Patterns

### **Stream Processing Pattern**
```typescript
// Stream processing pattern
const streamProcessingPattern = async (inputStream: Readable, options: any = {}) => {
    try {
        // Create output stream
        const outputStream = streamUtilities.createOutputStream(options);
        
        // Create error stream
        const errorStream = streamUtilities.createErrorStream();
        
        // Create monitoring stream
        const monitoringStream = streamUtilities.createMonitoringStream();
        
        // Set up stream pipeline
        inputStream
            .pipe(outputStream)
            .pipe(monitoringStream)
            .on('error', (error) => {
                errorStream.write(error);
            });
        
        // Wait for completion
        await new Promise((resolve, reject) => {
            inputStream.on('end', resolve);
            inputStream.on('error', reject);
        });
        
        Logger.info('Stream processing completed');
    } catch (error) {
        Logger.error('Stream processing failed:', error);
        throw error;
    }
};
```

### **Data Flow Pattern**
```typescript
// Data flow pattern
const dataFlowPattern = async (data: any, processors: any[]) => {
    try {
        let processedData = data;
        
        // Apply processors in sequence
        for (const processor of processors) {
            processedData = await processor(processedData);
        }
        
        // Write to output stream
        await streamUtilities.writeToStream(process.stdout, processedData);
        
        return processedData;
    } catch (error) {
        Logger.error('Data flow processing failed:', error);
        throw error;
    }
};
```

## 🏗️ Stream Architecture Patterns

### **Stream Pipeline Pattern**
```typescript
// Stream pipeline pattern
class StreamPipeline {
    private processors: any[] = [];
    
    // Add processor to pipeline
    addProcessor(processor: any) {
        this.processors.push(processor);
    }
    
    // Process data through pipeline
    async process(data: any) {
        let processedData = data;
        
        for (const processor of this.processors) {
            try {
                processedData = await processor(processedData);
            } catch (error) {
                Logger.error('Pipeline processor failed:', error);
                throw error;
            }
        }
        
        return processedData;
    }
    
    // Create pipeline stream
    createPipelineStream() {
        const transform = new Transform({
            objectMode: true,
            transform: async (chunk, encoding, callback) => {
                try {
                    const processed = await this.process(chunk);
                    callback(null, processed);
                } catch (error) {
                    callback(error);
                }
            }
        });
        
        return transform;
    }
}
```

### **Stream Buffer Pattern**
```typescript
// Stream buffer pattern
class StreamBuffer {
    private buffer: any[] = [];
    private maxSize: number;
    private flushInterval: number;
    private flushTimer: NodeJS.Timeout | null = null;
    
    constructor(maxSize: number = 1000, flushInterval: number = 5000) {
        this.maxSize = maxSize;
        this.flushInterval = flushInterval;
        this.startFlushTimer();
    }
    
    // Add data to buffer
    add(data: any) {
        this.buffer.push(data);
        
        // Flush if buffer is full
        if (this.buffer.length >= this.maxSize) {
            this.flush();
        }
    }
    
    // Flush buffer
    async flush() {
        if (this.buffer.length === 0) return;
        
        const dataToFlush = [...this.buffer];
        this.buffer = [];
        
        try {
            // Process flushed data
            await this.processFlushedData(dataToFlush);
        } catch (error) {
            Logger.error('Buffer flush failed:', error);
        }
    }
    
    // Process flushed data
    private async processFlushedData(data: any[]) {
        // Write to output stream
        for (const item of data) {
            await streamUtilities.writeToStream(process.stdout, item);
        }
    }
    
    // Start flush timer
    private startFlushTimer() {
        this.flushTimer = setInterval(() => {
            this.flush();
        }, this.flushInterval);
    }
    
    // Stop flush timer
    stopFlushTimer() {
        if (this.flushTimer) {
            clearInterval(this.flushTimer);
            this.flushTimer = null;
        }
    }
}
```

## 🔧 Development Guidelines

### **Creating Stream Processors**
1. **Processor Structure**:
   ```typescript
   // Custom stream processor
   class CustomStreamProcessor {
       async process(data: any) {
           // Process data
           const processed = await this.transformData(data);
           
           // Apply custom logic
           const result = await this.applyCustomLogic(processed);
           
           return result;
       }
       
       private async transformData(data: any) {
           // Transform data
           return data;
       }
       
       private async applyCustomLogic(data: any) {
           // Apply custom logic
           return data;
       }
   }
   ```

2. **Stream Usage**:
   ```typescript
   // Use stream utilities
   const outputStream = streamUtilities.createOutputStream({
       format: 'json',
       filter: { sensitive: false }
   });
   
   // Write data
   await streamUtilities.writeToStream(outputStream, data);
   ```

### **Stream Best Practices**
- **Error Handling**: Always handle stream errors
- **Memory Management**: Monitor stream memory usage
- **Performance**: Optimize stream processing
- **Backpressure**: Handle stream backpressure
- **Monitoring**: Monitor stream performance

## 📊 Stream Performance & Monitoring

### **Stream Performance Tracking**
```typescript
// Stream performance monitoring
const streamMetrics = {
    totalProcessed: totalProcessed,
    averageProcessingTime: averageProcessingTime,
    bufferSize: bufferSize,
    errorRate: errorRate
};

// Log stream metrics
Logger.info('Stream metrics', {
    metrics: streamMetrics
});
```

### **Stream Health Monitoring**
```typescript
// Stream health monitoring
const streamHealth = {
    activeStreams: activeStreams,
    bufferUsage: bufferUsage,
    errorCount: errorCount,
    throughput: throughput
};
```

## 🔍 Debugging & Troubleshooting

### **Stream Debugging**
```typescript
// Enable stream debugging
Logger.debug('Stream operation', {
    operation,
    dataSize,
    processingTime,
    success
});
```

### **Common Stream Issues**
1. **Memory Leaks**: Monitor stream memory usage
2. **Backpressure**: Handle stream backpressure
3. **Performance Issues**: Optimize stream processing
4. **Error Propagation**: Handle stream errors properly
5. **Buffer Overflow**: Monitor buffer sizes

## 🎯 Key Takeaways

1. **Output Management**: Comprehensive output stream management
2. **Data Processing**: Efficient stream data processing
3. **Error Handling**: Robust error handling for streams
4. **Performance**: Optimized stream performance
5. **Monitoring**: Comprehensive stream monitoring

The stream utilities provide **efficient**, **reliable**, and **monitored** stream processing for Rocket.Chat. 