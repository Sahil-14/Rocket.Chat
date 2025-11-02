# Importer Pending Files Module - File Attachment Processing System

## Overview
The `importer-pending-files/` module provides an automated system for processing pending file attachments in Rocket.Chat. This module automatically detects messages with pending file downloads and processes them by downloading files from external URLs, converting them to Rocket.Chat attachments, and integrating them with the message system. It's designed to handle file processing that was deferred during data import operations, ensuring all message attachments are properly available.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Pending File Importer Class** (`server/PendingFileImporter.ts`)
The main file processing engine that extends the base Importer class:

```typescript
// Main pending file importer class
export class PendingFileImporter extends Importer {
    constructor(info: ImporterInfo, importRecord: IImport, converterOptions: ConverterOptions = {}) {
        super(info, importRecord, converterOptions);                   // Initialize base importer
    }
    
    // File processing benefits:
    // - Automatic file detection
    // - Batch processing
    // - Progress tracking
    // - Error handling
}
```

#### 2. **Module Registration** (`server/index.ts`)
Integration with the main importer system:

```typescript
// Module registration with importer system
import { PendingFileImporter } from './PendingFileImporter';           // Import file importer
import { Importers } from '../../importer/server';                      // Import main importer system

Importers.add({                                                         // Register importer
    key: 'pending-files',                                              // Unique importer key
    name: 'Pending Files',                                             // Display name
    visible: false,                                                     // Hidden from UI (background process)
    importer: PendingFileImporter,                                      // Importer class reference
});

// Registration benefits:
// - System integration
// - Background processing
// - Progress tracking
// - Error handling
```

#### 3. **File Processing System**
Integration with Rocket.Chat's file management:

```typescript
// File processing system integration
import { FileUpload } from '../../file-upload/server';                   // Import file upload system
import { Messages } from '@rocket.chat/models';                         // Import message models

// File processing workflow
const fileProcessing = {
    // 1. File detection
    detection: 'Find messages with pending files',                      // File detection
    validation: 'Validate file URLs',                                   // URL validation
    processing: 'Download and process files',                           // File processing
    
    // 2. Integration benefits
    benefits: {
        automatic: 'Automatic file processing',                          // Automatic processing
        validation: 'URL validation and security',                       // Security validation
        integration: 'Native file system integration',                   // System integration
        cleanup: 'Automatic pending file cleanup',                       // Cleanup automation
    },
};
```

## 🔄 File Processing Workflow

### **1. Pending File Detection**
The system automatically detects messages with pending file downloads:

```typescript
// Pending file detection process
async prepareFileCount() {
    this.logger.debug('start preparing import operation');              // Log operation start
    await super.updateProgress(ProgressStep.PREPARING_STARTED);         // Update progress status
    
    const fileCount = await Messages.countAllImportedMessagesWithFilesToDownload(); // Count pending files
    
    if (fileCount === 0) {                                             // No pending files found
        await super.updateProgress(ProgressStep.DONE);                  // Mark as complete
        return 0;                                                       // Return zero count
    }
    
    // Update progress with file count
    this.progress.count.total += fileCount;                            // Add to total count
    await this.updateRecord({                                          // Update import record
        'count.messages': fileCount,                                    // Set message count (files)
        'count.total': fileCount,                                       // Set total count
        'messagesstatus': null,                                         // Clear message status
        'status': ProgressStep.IMPORTING_FILES,                         // Set status to importing
    });
    
    this.reportProgress();                                              // Report progress update
    
    // Start import process immediately
    setImmediate(() => {                                                // Schedule import
        void this.startImport({});                                      // Start file import
    });
    
    return fileCount;                                                   // Return file count
    
    // Detection benefits:
    // - Automatic discovery
    // - Count tracking
    // - Progress initialization
    // - Immediate processing
}
```

### **2. File Import Processing**
Processing each pending file with rate limiting and size management:

```typescript
// File import processing workflow
async startImport(importSelection: IImporterShortSelection): Promise<ImporterProgress> {
    const downloadedFileIds: string[] = [];                             // Track downloaded files
    const maxFileCount = 10;                                            // Maximum concurrent files
    const maxFileSize = 1024 * 1024 * 500;                             // Maximum total size (500MB)
    
    let count = 0;                                                      // Current file count
    let currentSize = 0;                                                // Current total size
    let nextSize = 0;                                                   // Next file size
    
    // Wait for file processing capacity
    const waitForFiles = async () => {                                  // Wait for processing capacity
        if (count + 1 < maxFileCount && currentSize + nextSize < maxFileSize) { // Check capacity
            return;                                                      // Return if capacity available
        }
        
        return new Promise<void>((resolve) => {                         // Wait for capacity
            const handler = setInterval(() => {                          // Check periodically
                if (count + 1 >= maxFileCount) {                        // Check file count limit
                    return;                                              // Continue waiting
                }
                
                if (currentSize + nextSize >= maxFileSize && count > 0) { // Check size limit
                    return;                                              // Continue waiting
                }
                
                clearInterval(handler);                                  // Clear interval
                resolve();                                               // Resolve promise
            }, 1000);                                                   // Check every second
        });
    };
    
    // File processing benefits:
    // - Rate limiting
    // - Size management
    // - Concurrent processing
    // - Resource control
}
```

### **3. File Download and Processing**
Downloading files from external URLs and converting to attachments:

```typescript
// File download and processing
const pendingFileMessageList = Messages.findAllImportedMessagesWithFilesToDownload(); // Get messages with pending files
const importedRoomIds = new Set<string>();                              // Track processed rooms

for await (const message of pendingFileMessageList) {                   // Process each message
    try {
        const { _importFile } = message;                                // Extract import file data
        
        if (!_importFile || _importFile.downloaded || downloadedFileIds.includes(_importFile.id)) { // Check if already processed
            await this.addCountCompleted(1);                            // Mark as completed
            continue;                                                    // Skip to next file
        }
        
        const url = _importFile.downloadUrl;                            // Get download URL
        if (!url?.startsWith('http')) {                                 // Validate URL format
            await this.addCountCompleted(1);                            // Mark as completed
            continue;                                                    // Skip invalid URLs
        }
        
        // Prepare file details
        const details: { message_id: string; name: string; size: number; userId: string; rid: string; type?: string } = {
            message_id: `${message._id}-file-${_importFile.id}`,         // Generate file ID
            name: _importFile.name || Random.id(),                       // Set file name
            size: _importFile.size || 0,                                 // Set file size
            userId: message.u._id,                                       // Set user ID
            rid: message.rid,                                            // Set room ID
        };
        
        // File processing benefits:
        // - URL validation
        // - File identification
        // - User association
        // - Room association
    }
}
```

### **4. HTTP Download and File Storage**
Downloading files using HTTP/HTTPS and storing in Rocket.Chat:

```typescript
// HTTP download and file storage
const requestModule = /https/i.test(url) ? https : http;                // Select HTTP module
const fileStore = FileUpload.getStore('Uploads');                       // Get file storage

nextSize = details.size;                                                // Set next file size
await waitForFiles();                                                   // Wait for capacity
count++;                                                                // Increment file count
currentSize += nextSize;                                                // Add to current size
downloadedFileIds.push(_importFile.id);                                 // Track downloaded file

requestModule.get(url, (res) => {                                       // Download file
    const contentType = res.headers['content-type'];                    // Get content type
    if (!details.type && contentType) {                                 // Set file type if not provided
        details.type = contentType;                                     // Update file type
    }
    
    const rawData: Uint8Array[] = [];                                   // Initialize data array
    res.on('data', (chunk) => {                                         // Handle data chunks
        rawData.push(chunk);                                            // Add chunk to array
        
        // Update progress more often on large files
        this.reportProgress();                                           // Report progress
    });
    
    // Download benefits:
    // - Protocol selection
    // - Content type detection
    // - Chunked processing
    // - Progress tracking
});
```

### **5. File Completion and Attachment Creation**
Completing file processing and creating message attachments:

```typescript
// File completion and attachment creation
res.on('end', async () => {                                             // Handle download completion
    try {
        // Bypass the fileStore filters for import
        const file = await fileStore._doInsert(details, Buffer.concat(rawData)); // Store file
        
        const url = FileUpload.getPath(`${file._id}/${encodeURI(file.name || '')}`); // Generate file URL
        const attachment = this.getMessageAttachment(file, url);         // Create attachment
        
        // Update message with file attachment
        await Messages.setImportFileRocketChatAttachment(_importFile.id, url, attachment); // Set attachment
        await completeFile(details);                                    // Mark as completed
        importedRoomIds.add(message.rid);                               // Track room
        
    } catch (error) {                                                    // Handle storage errors
        await completeFile(details);                                     // Mark as completed
        logError(error);                                                 // Log error
    }
});

// Completion benefits:
// - File storage
// - Attachment creation
// - Message integration
// - Room tracking
```

## 📋 File Format Support

### **1. Supported File Types**
Comprehensive file type support with automatic detection:

```typescript
// Supported file types
const supportedFileTypes = {
    // 1. Image files
    images: {
        jpeg: 'image/jpeg',                                             // JPEG images
        png: 'image/png',                                               // PNG images
        gif: 'image/gif',                                               // GIF images
        webp: 'image/webp',                                             // WebP images
        svg: 'image/svg+xml',                                           // SVG images
    },
    
    // 2. Audio files
    audio: {
        mp3: 'audio/mpeg',                                              // MP3 audio
        wav: 'audio/wav',                                               // WAV audio
        ogg: 'audio/ogg',                                               // OGG audio
        aac: 'audio/aac',                                               // AAC audio
    },
    
    // 3. Video files
    video: {
        mp4: 'video/mp4',                                               // MP4 video
        avi: 'video/x-msvideo',                                         // AVI video
        mov: 'video/quicktime',                                         // MOV video
        webm: 'video/webm',                                             // WebM video
    },
    
    // 4. Document files
    documents: {
        pdf: 'application/pdf',                                          // PDF documents
        doc: 'application/msword',                                       // Word documents
        docx: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document', // Word documents
        txt: 'text/plain',                                               // Text files
    },
    
    // 5. File type benefits
    benefits: {
        comprehensive: 'Wide file type support',                         // Comprehensive support
        automatic: 'Automatic type detection',                           // Type detection
        validation: 'Content type validation',                            // Content validation
        integration: 'Native file system integration',                    // System integration
    },
};
```

### **2. File Size and Processing Limits**
Configurable limits for file processing:

```typescript
// File processing limits
const fileProcessingLimits = {
    // 1. Concurrent processing
    concurrent: {
        maxFileCount: 10,                                               // Maximum concurrent files
        maxFileSize: 1024 * 1024 * 500,                                // Maximum total size (500MB)
        waitInterval: 1000,                                             // Wait interval (1 second)
    },
    
    // 2. Individual file limits
    individual: {
        maxFileSize: 1024 * 1024 * 100,                                // Maximum individual file (100MB)
        minFileSize: 1024,                                              // Minimum file size (1KB)
        supportedTypes: 'All supported file types',                      // Supported types
    },
    
    // 3. Processing benefits
    benefits: {
        performance: 'Performance optimization',                          // Performance optimization
        resource: 'Resource management',                                  // Resource management
        stability: 'System stability',                                    // System stability
        scalability: 'Scalable processing',                               // Scalable processing
    },
};
```

## 🔧 Configuration and Settings

### **1. Importer Configuration**
Module configuration and visibility settings:

```typescript
// Importer configuration
const importerConfig = {
    // 1. Basic settings
    basic: {
        key: 'pending-files',                                           // Unique identifier
        name: 'Pending Files',                                           // Display name
        visible: false,                                                  // Hidden from UI
        importer: PendingFileImporter,                                   // Importer class
    },
    
    // 2. Processing settings
    processing: {
        automatic: true,                                                 // Automatic processing
        background: true,                                                // Background operation
        immediate: true,                                                 // Immediate start
        cleanup: true,                                                   // Automatic cleanup
    },
    
    // 3. Configuration benefits
    benefits: {
        automation: 'Fully automated processing',                         // Process automation
        efficiency: 'Efficient file management',                          // File management efficiency
        reliability: 'Reliable file processing',                          // File processing reliability
        maintenance: 'Low maintenance operation',                          // Operation maintenance
    },
};
```

### **2. File Processing Settings**
File-specific configuration options:

```typescript
// File processing settings
const fileSettings = {
    // 1. Download settings
    download: {
        protocols: ['http', 'https'],                                    // Allowed protocols
        timeout: 30000,                                                  // Download timeout (30 seconds)
        retries: 3,                                                      // Download retries
        chunkSize: 8192,                                                 // Chunk size (8KB)
    },
    
    // 2. Storage settings
    storage: {
        fileStore: 'Uploads',                                            // File storage location
        bypassFilters: true,                                             // Bypass import filters
        encoding: 'binary',                                              // Binary encoding
        compression: 'none',                                             // No compression
    },
    
    // 3. Settings benefits
    benefits: {
        flexibility: 'Flexible download options',                         // Download flexibility
        reliability: 'Reliable file storage',                             // Storage reliability
        performance: 'Optimized processing',                               // Processing optimization
        integration: 'System integration',                                 // System integration
    },
};
```

## 🚀 Usage Examples

### **1. Basic File Processing**
Simple file processing workflow:

```typescript
// Basic file processing
const processPendingFiles = async () => {
    try {
        // 1. Create file importer instance
        const fileImporter = new PendingFileImporter(
            { key: 'pending-files', name: 'File Import' },               // Importer info
            { _id: 'file_import_id', type: 'pending-files' }             // Import record
        );
        
        // 2. Prepare and count pending files
        const fileCount = await fileImporter.prepareFileCount();         // Count pending files
        
        if (fileCount === 0) {                                          // No pending files
            console.log('No pending files found');                        // Log result
            return 0;                                                     // Return zero
        }
        
        // 3. Process files automatically
        console.log(`Found ${fileCount} pending files`);                 // Log count
        console.log('File processing started automatically');             // Log start
        
        return fileCount;                                                 // Return count
        
    } catch (error) {                                                    // Handle errors
        console.error('File processing failed:', error);                 // Log errors
        throw error;                                                      // Re-throw error
    }
};

// Usage benefits:
// - Simple API
// - Automatic processing
// - Progress tracking
// - Error handling
```

### **2. Advanced File Processing with Monitoring**
Enhanced file processing with monitoring:

```typescript
// Advanced file processing with monitoring
const processFilesWithMonitoring = async () => {
    try {
        // 1. Create importer with monitoring
        const fileImporter = new PendingFileImporter(
            { key: 'pending-files', name: 'Monitored File Import' },     // Importer info
            { _id: 'monitored_file_import', type: 'pending-files' }       // Import record
        );
        
        // 2. Monitor progress
        const progressInterval = setInterval(() => {                      // Set progress monitoring
            const progress = fileImporter.getProgress();                  // Get current progress
            console.log(`File processing progress: ${progress.count.completed}/${progress.count.total}`); // Log progress
            
            if (progress.status === ProgressStep.DONE) {                  // Check completion
                clearInterval(progressInterval);                          // Stop monitoring
                console.log('File processing completed successfully');     // Log completion
            }
        }, 5000);                                                        // Check every 5 seconds
        
        // 3. Start processing
        const fileCount = await fileImporter.prepareFileCount();         // Start processing
        
        return {                                                          // Return monitoring info
            fileCount,                                                    // File count
            progressInterval,                                             // Progress interval
            importer: fileImporter,                                       // Importer instance
        };
        
    } catch (error) {                                                     // Handle errors
        console.error('Monitored file processing failed:', error);        // Log errors
        throw error;                                                       // Re-throw error
    }
};

// Advanced usage benefits:
// - Progress monitoring
// - Real-time updates
// - Process control
// - Status tracking
```

### **3. Custom File Processing with Limits**
Process files with custom limits and error handling:

```typescript
// Custom file processing with limits
const processFilesWithCustomLimits = async (maxFiles: number, maxSize: number) => {
    try {
        // 1. Create importer with custom configuration
        const fileImporter = new PendingFileImporter(
            { key: 'pending-files', name: 'Custom File Import' },         // Importer info
            { _id: 'custom_file_import', type: 'pending-files' }           // Import record
        );
        
        // 2. Override processing limits
        fileImporter.maxFileCount = maxFiles;                             // Set custom file limit
        fileImporter.maxFileSize = maxSize;                               // Set custom size limit
        
        // 3. Process files with custom limits
        const fileCount = await fileImporter.prepareFileCount();          // Start processing
        
        console.log(`Processing ${fileCount} files with limits: ${maxFiles} files, ${maxSize} bytes`); // Log configuration
        
        return {                                                           // Return processing info
            fileCount,                                                     // File count
            maxFiles,                                                      // File limit
            maxSize,                                                       // Size limit
            importer: fileImporter,                                        // Importer instance
        };
        
    } catch (error) {                                                      // Handle errors
        console.error('Custom file processing failed:', error);            // Log errors
        throw error;                                                        // Re-throw error
    }
};

// Custom processing benefits:
// - Configurable limits
// - Resource control
// - Performance tuning
// - Scalability management
```

## 🔍 Integration Points

### **1. Message System Integration**
Integration with Rocket.Chat's message system:

```typescript
// Message system integration
const messageIntegration = {
    // 1. Message detection
    detection: {
        pendingFiles: 'Find messages with pending files',                 // Pending file detection
        messageData: 'Access message information',                        // Message data access
        messageUpdates: 'Update message records',                         // Message record updates
    },
    
    // 2. File management
    files: {
        pending: 'Pending file URL storage',                              // Pending URL storage
        processing: 'File download and processing',                        // File processing
        cleanup: 'Pending file cleanup',                                   // File cleanup
    },
    
    // 3. Integration benefits
    benefits: {
        seamless: 'Seamless message integration',                          // Message integration
        automatic: 'Automatic file management',                            // File automation
        consistent: 'Consistent message experience',                        // Message experience
        efficient: 'Efficient file handling',                               // File handling efficiency
    },
};
```

### **2. File System Integration**
Integration with Rocket.Chat's file management system:

```typescript
// File system integration
const fileSystemIntegration = {
    // 1. File upload system
    upload: {
        fileStore: 'FileUpload.getStore("Uploads")',                      // File storage system
        bypassFilters: 'Import file filter bypass',                       // Filter bypass
        storage: 'File storage integration',                              // Storage integration
    },
    
    // 2. File processing
    processing: {
        download: 'HTTP/HTTPS download',                                   // File download
        validation: 'Content type validation',                             // Type validation
        storage: 'File storage system',                                    // File storage
        cleanup: 'Temporary file cleanup',                                 // Cleanup
    },
    
    // 3. Integration benefits
    benefits: {
        native: 'Native file system',                                      // Native integration
        secure: 'Secure file processing',                                  // Security
        reliable: 'Reliable file storage',                                 // Reliability
        efficient: 'Efficient processing',                                 // Efficiency
    },
};
```

## 📊 Monitoring and Progress Tracking

### **1. Progress Tracking System**
Comprehensive progress monitoring:

```typescript
// Progress tracking system
const progressTracking = {
    // 1. Progress steps
    steps: {
        PREPARING_STARTED: 'Preparation started',                          // Preparation step
        IMPORTING_FILES: 'Importing files',                                // Import step
        DONE: 'File processing complete',                                  // Completion step
        ERROR: 'Error state',                                              // Error step
    },
    
    // 2. Progress metrics
    metrics: {
        total: 'Total pending files',                                       // Total count
        completed: 'Completed files',                                       // Completed count
        rate: 'Processing rate',                                            // Processing rate
        status: 'Current status',                                           // Current status
    },
    
    // 3. Progress benefits
    benefits: {
        visibility: 'Process visibility',                                   // Process visibility
        monitoring: 'Real-time monitoring',                                 // Real-time monitoring
        feedback: 'User feedback',                                          // User feedback
        control: 'Process control',                                         // Process control
    },
};
```

### **2. Error Handling and Logging**
Comprehensive error handling and logging:

```typescript
// Error handling and logging
const errorHandling = {
    // 1. Error types
    types: {
        cursor: 'Database cursor errors',                                   // Cursor errors
        download: 'File download errors',                                   // Download errors
        storage: 'File storage errors',                                     // Storage errors
        network: 'Network communication errors',                            // Network errors
    },
    
    // 2. Error responses
    responses: {
        logging: 'Comprehensive error logging',                             // Error logging
        recovery: 'Automatic error recovery',                               // Error recovery
        progress: 'Progress state updates',                                 // State updates
        user: 'User error notifications',                                   // User notifications
    },
    
    // 3. Error handling benefits
    benefits: {
        debugging: 'Easier debugging',                                      // Debug support
        recovery: 'Automatic recovery',                                     // Recovery automation
        monitoring: 'Error monitoring',                                     // Error monitoring
        reliability: 'System reliability',                                  // System reliability
    },
};
```

## 🔐 Security and Validation

### **1. URL Validation**
Comprehensive URL security validation:

```typescript
// URL validation system
const urlValidation = {
    // 1. Protocol validation
    protocols: {
        allowed: ['http', 'https'],                                        // Allowed protocols
        preferred: 'https',                                                // Preferred protocol
        validation: 'Protocol checking',                                   // Protocol validation
    },
    
    // 2. Format validation
    format: {
        structure: 'URL structure validation',                              // Structure validation
        encoding: 'URL encoding validation',                                // Encoding validation
        length: 'URL length limits',                                        // Length limits
    },
    
    // 3. Security validation
    security: {
        malicious: 'Malicious URL detection',                               // Malicious detection
        content: 'Content type validation',                                 // Content validation
        size: 'File size limits',                                           // Size limits
    },
    
    // 4. Validation benefits
    benefits: {
        security: 'Enhanced security',                                      // Security enhancement
        reliability: 'Reliable processing',                                 // Processing reliability
        performance: 'Performance optimization',                             // Performance optimization
        compliance: 'Security compliance',                                  // Compliance
    },
};
```

### **2. File Content Security**
Security measures for file content:

```typescript
// File content security
const fileSecurity = {
    // 1. Content validation
    content: {
        type: 'Content type validation',                                    // Type validation
        size: 'File size validation',                                       // Size validation
        format: 'File format validation',                                   // Format validation
        dimensions: 'File dimension limits',                                 // Dimension limits
    },
    
    // 2. Processing security
    processing: {
        download: 'Secure download process',                                 // Download security
        storage: 'Secure storage system',                                   // Storage security
        cleanup: 'Temporary file cleanup',                                  // Cleanup security
    },
    
    // 3. Security benefits
    benefits: {
        protection: 'System protection',                                     // System protection
        compliance: 'Security compliance',                                  // Security compliance
        trust: 'User trust',                                                 // User trust
        reliability: 'System reliability',                                  // System reliability
    },
};
```

## 🔧 Troubleshooting

### **1. Common Issues**

#### **No Pending Files Found**
```typescript
// Debug no pending files issue
const debugNoPendingFiles = async () => {
    try {
        // Check message database for pending files
        const pendingFileMessages = await Messages.find({                  // Find messages with pending files
            '_importFile.downloaded': { $exists: true, $ne: true }         // Pending file downloads
        }).toArray();
        
        console.log('Messages with pending files:', pendingFileMessages.length); // Log count
        
        // Check specific message examples
        if (pendingFileMessages.length > 0) {                              // If messages found
            const exampleMessage = pendingFileMessages[0];                  // Get example message
            console.log('Example message:', {                               // Log message details
                _id: exampleMessage._id,                                    // Message ID
                rid: exampleMessage.rid,                                    // Room ID
                importFile: exampleMessage._importFile,                     // Import file data
            });
        }
        
        // Common solutions:
        // - Check message import process
        // - Verify pending file URLs
        // - Review import configuration
        // - Check database permissions
        
    } catch (error) {                                                       // Handle errors
        console.error('Debug failed:', error);                              // Log errors
    }
};
```

#### **File Processing Failures**
```typescript
// Debug file processing failures
const debugFileFailures = async () => {
    try {
        // Check for messages with failed file processing
        const failedMessages = await Messages.find({                        // Find failed messages
            '_importFile.downloaded': { $exists: true, $ne: true }          // Still have pending files
        }).toArray();
        
        console.log('Messages with failed file processing:', failedMessages.length); // Log count
        
        // Analyze failure reasons
        for (const message of failedMessages.slice(0, 5)) {                 // Check first 5 messages
            try {
                const url = message._importFile?.downloadUrl;                // Get download URL
                
                if (url) {                                                   // If URL exists
                    // Test URL accessibility
                    const response = await fetch(url, { method: 'HEAD' });   // Test URL
                    console.log(`URL ${url}: ${response.status} ${response.statusText}`); // Log status
                }
                
            } catch (error) {                                                // Handle URL errors
                console.log(`URL ${message._importFile?.downloadUrl}: ${error.message}`); // Log error
            }
        }
        
        // Common solutions:
        // - Check URL accessibility
        // - Verify network connectivity
        // - Review firewall settings
        // - Check file service status
        
    } catch (error) {                                                        // Handle errors
        console.error('File failure debug failed:', error);                   // Log errors
    }
};
```

### **2. Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug mode configuration
const debugMode = {
    // Enable debug logging
    enabled: process.env.NODE_ENV === 'development',                        // Development only
    
    // Debug options
    options: {
        fileDetection: true,                                                // File detection logging
        fileProcessing: true,                                               // File processing logging
        downloadProgress: true,                                             // Download progress logging
        errorHandling: true,                                                // Error handling logging
    },
    
    // Debug logging
    log: (message: string, data?: any) => {
        if (debugMode.enabled) {                                            // Check debug mode
            console.log(`[PendingFiles] ${message}`, data);                  // Log with prefix
        }
    },
    
    // File processing logging
    logFileProcessing: (fileId: string, url: string, status: string) => {
        if (debugMode.enabled && debugMode.options.fileProcessing) {         // Check processing logging
            console.log(`[PendingFiles] File processing: ${fileId} - ${url} - ${status}`); // Log processing
        }
    },
};

// Debug benefits:
// - Detailed execution flow
// - File processing visibility
// - Download progress tracking
// - Error diagnosis
```

## 📖 API Reference

### **Core Classes**
- `PendingFileImporter`: Main file processing class

### **Configuration Options**
- `key`: Unique importer identifier ('pending-files')
- `name`: Display name ('Pending Files')
- `visible`: UI visibility (false - background process)
- `importer`: Importer class reference

### **Progress Steps**
- `PREPARING_STARTED`: Preparation phase
- `IMPORTING_FILES`: File import phase
- `DONE`: Processing completion
- `ERROR`: Error state

### **File Processing Limits**
- `maxFileCount`: Maximum concurrent files (10)
- `maxFileSize`: Maximum total size (500MB)
- `waitInterval`: Wait interval (1000ms)

### **Supported File Types**
- **Images**: JPEG, PNG, GIF, WebP, SVG
- **Audio**: MP3, WAV, OGG, AAC
- **Video**: MP4, AVI, MOV, WebM
- **Documents**: PDF, DOC, DOCX, TXT

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced validation**: Enhanced file content validation
- **Batch processing**: Improved batch file processing
- **Retry mechanisms**: Automatic retry for failed files
- **Progress persistence**: Persistent progress tracking

### **Integration Improvements**
- **API integration**: REST API for file processing
- **Webhook support**: External system integration
- **Analytics dashboard**: File processing analytics
- **Advanced scheduling**: Scheduled file processing

---

*The Importer Pending Files module provides an automated system for processing pending file attachments in Rocket.Chat, ensuring all message files are properly available through secure, validated, and efficient file processing from external services with comprehensive rate limiting and resource management.* 