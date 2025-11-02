# Importer Module - Data Import Framework

## Overview
The `importer/` module provides a comprehensive data import framework for Rocket.Chat, enabling the migration of data from external platforms and formats into the Rocket.Chat ecosystem. This module serves as the foundation for all import operations, providing a standardized interface and workflow for importing users, channels, messages, and other data types.

## 🏗️ Architecture

### Core Components

#### 1. **Importer Base Class** (`server/classes/Importer.ts`)
The foundational class that all specific importers extend. It provides:
- **Progress tracking**: Monitors import status through defined progress steps
- **File handling**: Manages file uploads and processing
- **Data conversion**: Coordinates the conversion of imported data
- **Error handling**: Provides robust error management and recovery
- **Settings management**: Handles configuration changes during imports

```typescript
// The base Importer class provides the foundation for all import operations
export class Importer {
    protected converter: ImportDataConverter;        // Handles data conversion
    protected info: ImporterInfo;                   // Importer metadata
    protected logger: Logger;                       // Logging functionality
    public importRecord: IImport;                   // Import operation record
    public progress: ImporterProgress;              // Progress tracking
}
```

#### 2. **ImportersContainer** (`server/classes/ImportersContainer.ts`)
A registry system that manages all available importers:
- **Registration**: Allows importers to register themselves
- **Discovery**: Provides access to all registered importers
- **Visibility control**: Manages which importers are shown to users

```typescript
// Container manages all registered importers in a centralized registry
export class ImportersContainer {
    private importers: Map<ImporterInfo['key'], ImporterInfo>;  // Stores importer registry
    
    add({ key, name, importer, visible }) {                     // Registers new importer
        this.importers.set(key, { key, name, visible, importer });
    }
}
```

#### 3. **Progress Tracking System** (`lib/ImporterProgressStep.ts`)
Defines the complete lifecycle of import operations through standardized progress steps:

```typescript
// Progress steps define the complete import lifecycle
export const ProgressStep = Object.freeze({
    NEW: 'importer_new',                           // Initial state
    UPLOADING: 'importer_uploading',               // File upload in progress
    PREPARING_STARTED: 'importer_preparing_started', // Data preparation begins
    IMPORTING_STARTED: 'importer_importing_started', // Import execution begins
    DONE: 'importer_done',                         // Import completed successfully
    ERROR: 'importer_import_failed',               // Import failed
    CANCELLED: 'importer_import_cancelled'         // Import was cancelled
});
```

### Data Conversion Pipeline

#### 1. **ImportDataConverter** (`server/classes/ImportDataConverter.ts`)
Central coordinator for converting imported data into Rocket.Chat's internal format:
- **User conversion**: Transforms user data with validation and conflict resolution
- **Channel conversion**: Handles room creation and member management
- **Message conversion**: Processes messages with proper threading and metadata
- **Contact conversion**: Manages contact information for omnichannel features

#### 2. **Specialized Converters**
- **UserConverter**: Handles user data transformation and validation
- **RoomConverter**: Manages channel and direct message room creation
- **MessageConverter**: Processes message content and threading
- **ContactConverter**: Handles contact information for customer service

## 🔄 Import Workflow

### 1. **Initialization Phase**
```typescript
// Importer registration happens during startup
Importers.add({
    key: 'api',           // Unique identifier for the importer
    name: 'API',          // Display name
    visible: false,       // Whether to show in UI
    importer: Importer,   // Importer class reference
});
```

### 2. **File Upload & Processing**
```typescript
// File upload initiates the import process
async startFileUpload(fileName: string, contentType?: string): Promise<IImport> {
    await this.updateProgress(ProgressStep.UPLOADING);           // Update progress to uploading
    return this.updateRecord({ file: fileName, contentType });  // Store file information
}
```

### 3. **Data Preparation**
```typescript
// Data preparation parses and validates the imported content
async prepareUsingLocalFile(fullFilePath: string): Promise<ImporterProgress> {
    return this.updateProgress(ProgressStep.PREPARING_STARTED);  // Begin preparation phase
    // Specific importers override this method to implement their parsing logic
}
```

### 4. **Import Execution**
```typescript
// Import execution processes the prepared data
async startImport(importSelection: IImporterShortSelection, startedByUserId: string): Promise<ImporterProgress> {
    await this.updateProgress(ProgressStep.IMPORTING_STARTED);   // Begin import execution
    // Process users, channels, messages, and contacts in sequence
}
```

### 5. **Progress Monitoring**
```typescript
// Progress updates are broadcast to connected clients
reportProgress() {
    if (this._reportProgressHandler) {                          // Clear existing timer
        clearTimeout(this._reportProgressHandler);
    }
    this._reportProgressHandler = setTimeout(() => {            // Schedule progress update
        ImporterWebsocket.progressUpdated(this.progress);      // Broadcast to clients
    }, 1000);
}
```

## 📊 Progress States

### **Waiting States**
- `NEW`: Import created but not started
- `UPLOADING`: File upload in progress
- `DOWNLOADING_FILE`: Downloading file from external source

### **Preparation States**
- `PREPARING_STARTED`: Beginning data preparation
- `PREPARING_USERS`: Processing user data
- `PREPARING_CHANNELS`: Processing channel data
- `PREPARING_MESSAGES`: Processing message data
- `PREPARING_CONTACTS`: Processing contact data

### **Execution States**
- `IMPORTING_STARTED`: Beginning import execution
- `IMPORTING_USERS`: Creating/updating users
- `IMPORTING_CHANNELS`: Creating/updating channels
- `IMPORTING_MESSAGES`: Importing messages
- `IMPORTING_CONTACTS`: Importing contacts
- `IMPORTING_FILES`: Processing file attachments
- `FINISHING`: Finalizing import operations

### **Completion States**
- `DONE`: Import completed successfully
- `ERROR`: Import failed with error
- `CANCELLED`: Import was cancelled by user

## 🔧 Configuration & Settings

### **Import Settings Management**
The importer framework automatically manages settings during import operations:

```typescript
// Backup current settings before import
async backupSettingValues() {
    this.oldSettings = {
        allowedDomainList: await Settings.getValueById('Accounts_AllowedDomainsList'),
        allowUsernameChange: await Settings.getValueById('Accounts_AllowUsernameChange'),
        maxFileSize: await Settings.getValueById('FileUpload_MaxFileSize'),
        mediaTypeWhiteList: await Settings.getValueById('FileUpload_MediaTypeWhiteList'),
        mediaTypeBlackList: await Settings.getValueById('FileUpload_MediaTypeBlackList')
    };
}

// Restore settings after import completion
async applySettingValues(settingValues: OldSettings) {
    for (const [key, value] of Object.entries(settingValues)) {
        if (value !== undefined) {
            await Settings.updateValueById(key, value);          // Restore original values
        }
    }
}
```

## 📡 WebSocket Integration

### **Real-time Progress Updates**
The importer framework provides real-time progress updates through WebSocket connections:

```typescript
// Progress updates are broadcast to all connected clients
export class ImporterWebsocket {
    static progressUpdated(progress: ImporterProgress) {
        // Broadcast progress updates to connected clients
        // Enables real-time UI updates during import operations
    }
}
```

## 🚀 Extending the Framework

### **Creating Custom Importers**
To create a new importer, extend the base `Importer` class:

```typescript
export class CustomImporter extends Importer {
    constructor(info: ImporterInfo, importRecord: IImport, converterOptions: ConverterOptions = {}) {
        super(info, importRecord, converterOptions);            // Initialize base class
        // Add custom initialization logic
    }
    
    async prepareUsingLocalFile(fullFilePath: string): Promise<ImporterProgress> {
        // Implement custom file parsing logic
        await super.updateProgress(ProgressStep.PREPARING_STARTED);
        
        // Parse your specific file format
        // Convert data using this.converter methods
        
        return super.getProgress();
    }
}
```

### **Registration**
Register your custom importer:

```typescript
import { Importers } from '../../importer/server';

Importers.add({
    key: 'custom-format',           // Unique identifier
    name: 'Custom Format',          // Display name
    importer: CustomImporter,       // Your importer class
    visible: true                   // Show in import selection UI
});
```

## 🔍 Error Handling

### **Comprehensive Error Management**
The framework provides robust error handling:

```typescript
// Error handling during import operations
const onErrorFn = async () => {
    await this.updateProgress(ProgressStep.ERROR);              // Mark as failed
    await this.applySettingValues(this.oldSettings);           // Restore settings
    this.logger.error('Import failed, settings restored');     // Log error
};
```

### **Recovery Mechanisms**
- **Automatic rollback**: Settings are restored on failure
- **Progress preservation**: Failed imports maintain their progress state
- **Detailed logging**: Comprehensive error logging for debugging

## 📈 Performance Considerations

### **Batch Processing**
The framework processes data in batches to optimize performance:

```typescript
// Batch processing for large datasets
const afterBatchFn = async (successCount: number, errorCount: number) => {
    await this.addCountCompleted(successCount);                 // Update success count
    await this.addCountError(errorCount);                      // Update error count
    this.reportProgress();                                     // Report progress
};
```

### **Memory Management**
- **Streaming processing**: Large files are processed in chunks
- **Garbage collection**: Temporary data is cleaned up after processing
- **Resource limits**: Configurable limits prevent memory exhaustion

## 🔐 Security Features

### **Data Validation**
- **Input sanitization**: All imported data is validated and sanitized
- **Permission checks**: Import operations respect user permissions
- **File type validation**: Only allowed file types are processed

### **Audit Trail**
- **Operation logging**: All import operations are logged
- **User tracking**: Import operations are tied to specific users
- **Change history**: Settings changes during import are tracked

## 📚 Related Modules

### **Dependencies**
- **`importer-csv/`**: CSV file import implementation
- **`importer-slack/`**: Slack workspace import
- **`importer-omnichannel-contacts/`**: Contact import for customer service

### **Integration Points**
- **`models/`**: Database models for import data
- **`notifications/`**: Progress notification system
- **`api/`**: REST API endpoints for import operations

## 🎯 Use Cases

### **Platform Migration**
- **Slack to Rocket.Chat**: Import complete workspace data
- **Discord to Rocket.Chat**: Migrate servers and channels
- **Custom platforms**: Import from proprietary systems

### **Data Consolidation**
- **Multiple sources**: Combine data from various platforms
- **Historical data**: Import archived conversations
- **User migration**: Bulk user account creation

### **Backup & Recovery**
- **Data restoration**: Restore from backup files
- **Disaster recovery**: Recover from system failures
- **Testing environments**: Populate test instances

## 🔧 Troubleshooting

### **Common Issues**

#### **Import Stuck in Progress**
- Check server logs for error messages
- Verify file format compatibility
- Ensure sufficient system resources

#### **Data Import Failures**
- Validate source data format
- Check user permissions
- Review error logs for specific issues

#### **Performance Issues**
- Monitor system resources during import
- Consider breaking large imports into smaller chunks
- Verify network connectivity for remote imports

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging for import operations
this.logger.debug(`Processing entry: ${entry.entryName}`);
this.logger.debug(`Import progress: ${this.progress.step}`);
```

## 📖 API Reference

### **Core Methods**

#### **Importer Class**
- `startFileUpload(fileName, contentType)`: Initiate file upload
- `prepareUsingLocalFile(filePath)`: Prepare data from local file
- `startImport(selection, userId)`: Execute import operation
- `updateProgress(step)`: Update import progress
- `getProgress()`: Get current progress status

#### **ImportersContainer**
- `add(importerInfo)`: Register new importer
- `get(key)`: Retrieve specific importer
- `getAllVisible()`: Get all visible importers

### **Progress Tracking**
- `ProgressStep`: Enumeration of all progress states
- `ImporterProgress`: Progress tracking object
- `ImporterWebsocket`: Real-time progress updates

## 🚀 Future Enhancements

### **Planned Features**
- **Parallel processing**: Support for concurrent imports
- **Resume capability**: Ability to resume failed imports
- **Advanced validation**: Enhanced data validation rules
- **Performance metrics**: Detailed import performance analytics

### **Integration Opportunities**
- **Cloud storage**: Direct import from cloud providers
- **API integrations**: Real-time data synchronization
- **Machine learning**: Intelligent data mapping and validation

---

*This module provides the foundation for all data import operations in Rocket.Chat, enabling seamless migration from various platforms while maintaining data integrity and providing real-time progress updates.* 