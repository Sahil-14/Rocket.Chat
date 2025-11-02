# UFS (Upload File System) Directory Documentation

## 📁 File Upload System Overview

The `ufs/` directory contains the **Upload File System** that handles file uploads, storage, and management in Rocket.Chat. UFS provides a unified interface for file operations with support for multiple storage providers and advanced file processing.

## 📁 UFS Directory Structure

```
ufs/
├── index.ts                     # 🚀 UFS system initialization
├── ufs.ts                       # 📁 Core UFS functionality
├── ufs-config.ts                # ⚙️ UFS configuration
├── ufs-filter.ts                # 🔍 File filtering system
├── ufs-gridfs.ts                # 🗄️ GridFS storage provider
├── ufs-local.ts                 # 💾 Local file system provider
├── ufs-methods.ts               # 📡 UFS DDP methods
├── ufs-mime.ts                  # 📋 MIME type handling
├── ufs-server.ts                # 🖥️ UFS server implementation
├── ufs-store.ts                 # 🏪 Storage provider management
└── ufs-local.spec.ts            # 🧪 Local storage tests
```

## 🔧 Core UFS Components Documentation

### **1. Core UFS System** (`ufs.ts`)
**Role**: Main UFS system orchestration
- **Functionality**: File upload coordination, storage management, provider selection
- **Key Features**:
  - File upload orchestration
  - Storage provider management
  - File processing pipeline
  - Error handling and recovery

#### **UFS System Implementation**
```typescript
// UFS system initialization
class UFSSystem {
    private stores: Map<string, UFSStore> = new Map();
    private filters: UFSFilter[] = [];
    
    constructor() {
        this.initializeStores();
        this.initializeFilters();
    }
    
    // Initialize storage providers
    private initializeStores() {
        // Local file system
        this.stores.set('local', new LocalStore({
            path: settings.get('FileUpload_Storage_Path') || '/tmp/uploads'
        }));
        
        // GridFS storage
        this.stores.set('gridfs', new GridFSStore({
            collection: 'uploads'
        }));
        
        // S3 storage (if configured)
        if (settings.get('FileUpload_S3_Bucket')) {
            this.stores.set('s3', new S3Store({
                bucket: settings.get('FileUpload_S3_Bucket'),
                region: settings.get('FileUpload_S3_Region')
            }));
        }
    }
    
    // Initialize file filters
    private initializeFilters() {
        this.filters.push(new SizeFilter());
        this.filters.push(new TypeFilter());
        this.filters.push(new VirusFilter());
    }
    
    // Upload file
    async uploadFile(file: UFSFile, options: UFSOptions): Promise<UFSResult> {
        // 1. Validate file
        await this.validateFile(file);
        
        // 2. Apply filters
        await this.applyFilters(file);
        
        // 3. Process file
        const processedFile = await this.processFile(file);
        
        // 4. Store file
        const store = this.getStore(options.store || 'default');
        const result = await store.save(processedFile);
        
        // 5. Create file record
        await this.createFileRecord(result);
        
        return result;
    }
}
```

### **2. UFS Configuration** (`ufs-config.ts`)
**Role**: UFS system configuration management
- **Functionality**: Configuration loading, validation, provider setup
- **Key Features**:
  - Storage provider configuration
  - File size limits
  - Allowed file types
  - Security settings

#### **UFS Configuration Implementation**
```typescript
// UFS configuration management
class UFSConfig {
    private config: UFSConfiguration;
    
    constructor() {
        this.loadConfiguration();
    }
    
    // Load configuration from settings
    private loadConfiguration() {
        this.config = {
            maxFileSize: settings.get('FileUpload_MaxFileSize') || 104857600,
            allowedTypes: settings.get('FileUpload_MediaTypeWhiteList') || '*/*',
            storageType: settings.get('FileUpload_Storage_Type') || 'GridFS',
            enableVirusScan: settings.get('FileUpload_ProtectFiles') || false,
            enableImageResize: settings.get('FileUpload_ResizeImages') || false,
            imageMaxSize: settings.get('FileUpload_ImageMaxSize') || 1024,
            imageQuality: settings.get('FileUpload_ImageQuality') || 80
        };
    }
    
    // Get configuration
    getConfig(): UFSConfiguration {
        return this.config;
    }
    
    // Validate configuration
    validateConfig(): ValidationResult {
        const errors = [];
        
        if (this.config.maxFileSize <= 0) {
            errors.push('Max file size must be positive');
        }
        
        if (this.config.imageMaxSize <= 0) {
            errors.push('Image max size must be positive');
        }
        
        if (this.config.imageQuality < 1 || this.config.imageQuality > 100) {
            errors.push('Image quality must be between 1 and 100');
        }
        
        return {
            valid: errors.length === 0,
            errors
        };
    }
}
```

### **3. File Filtering System** (`ufs-filter.ts`)
**Role**: File validation and filtering
- **Functionality**: File validation, security checks, content filtering
- **Key Features**:
  - File size validation
  - File type validation
  - Virus scanning
  - Content filtering
  - Security checks

#### **File Filter Implementation**
```typescript
// Base file filter
abstract class UFSFilter {
    abstract filter(file: UFSFile): Promise<FilterResult>;
}

// Size filter
class SizeFilter extends UFSFilter {
    async filter(file: UFSFile): Promise<FilterResult> {
        const maxSize = settings.get('FileUpload_MaxFileSize') || 104857600;
        
        if (file.size > maxSize) {
            return {
                allowed: false,
                reason: `File size exceeds maximum allowed size of ${maxSize} bytes`
            };
        }
        
        return { allowed: true };
    }
}

// Type filter
class TypeFilter extends UFSFilter {
    async filter(file: UFSFile): Promise<FilterResult> {
        const allowedTypes = settings.get('FileUpload_MediaTypeWhiteList') || '*/*';
        
        if (allowedTypes !== '*/*') {
            const allowedMimeTypes = allowedTypes.split(',').map(t => t.trim());
            const fileMimeType = file.type;
            
            const isAllowed = allowedMimeTypes.some(allowedType => {
                if (allowedType.endsWith('/*')) {
                    const baseType = allowedType.replace('/*', '');
                    return fileMimeType.startsWith(baseType);
                }
                return fileMimeType === allowedType;
            });
            
            if (!isAllowed) {
                return {
                    allowed: false,
                    reason: `File type ${fileMimeType} is not allowed`
                };
            }
        }
        
        return { allowed: true };
    }
}

// Virus filter
class VirusFilter extends UFSFilter {
    async filter(file: UFSFile): Promise<FilterResult> {
        if (!settings.get('FileUpload_ProtectFiles')) {
            return { allowed: true };
        }
        
        try {
            const scanResult = await this.scanFile(file);
            return {
                allowed: scanResult.clean,
                reason: scanResult.clean ? null : 'File contains virus'
            };
        } catch (error) {
            Logger.error('Virus scan failed:', error);
            return { allowed: false, reason: 'Virus scan failed' };
        }
    }
    
    private async scanFile(file: UFSFile): Promise<ScanResult> {
        // Implement virus scanning logic
        return { clean: true };
    }
}
```

### **4. Storage Providers**

#### **Local Storage Provider** (`ufs-local.ts`)
**Role**: Local file system storage
- **Functionality**: File storage on local disk, directory management
- **Key Features**:
  - Local file storage
  - Directory organization
  - File cleanup
  - Access control

```typescript
// Local storage provider
class LocalStore implements UFSStore {
    private uploadPath: string;
    
    constructor(config: LocalStoreConfig) {
        this.uploadPath = config.path;
        this.ensureDirectory();
    }
    
    // Save file to local storage
    async save(file: UFSFile): Promise<UFSResult> {
        const fileName = this.generateFileName(file);
        const filePath = path.join(this.uploadPath, fileName);
        
        // Write file to disk
        await fs.writeFile(filePath, file.buffer);
        
        return {
            id: fileName,
            name: file.name,
            size: file.size,
            type: file.type,
            path: filePath,
            url: `/file-upload/${fileName}`,
            uploadedAt: new Date()
        };
    }
    
    // Get file from local storage
    async get(fileId: string): Promise<Buffer> {
        const filePath = path.join(this.uploadPath, fileId);
        return await fs.readFile(filePath);
    }
    
    // Delete file from local storage
    async delete(fileId: string): Promise<void> {
        const filePath = path.join(this.uploadPath, fileId);
        await fs.unlink(filePath);
    }
}
```

#### **GridFS Storage Provider** (`ufs-gridfs.ts`)
**Role**: MongoDB GridFS storage
- **Functionality**: File storage in MongoDB, metadata management
- **Key Features**:
  - GridFS storage
  - Metadata storage
  - File streaming
  - Database integration

```typescript
// GridFS storage provider
class GridFSStore implements UFSStore {
    private bucket: GridFSBucket;
    
    constructor(config: GridFSStoreConfig) {
        this.bucket = new GridFSBucket(db, {
            bucketName: config.collection || 'uploads'
        });
    }
    
    // Save file to GridFS
    async save(file: UFSFile): Promise<UFSResult> {
        const uploadStream = this.bucket.openUploadStream(file.name, {
            metadata: {
                originalName: file.name,
                size: file.size,
                type: file.type,
                uploadedAt: new Date()
            }
        });
        
        uploadStream.end(file.buffer);
        
        return new Promise((resolve, reject) => {
            uploadStream.on('finish', () => {
                resolve({
                    id: uploadStream.id.toString(),
                    name: file.name,
                    size: file.size,
                    type: file.type,
                    path: null,
                    url: `/file-upload/${uploadStream.id}`,
                    uploadedAt: new Date()
                });
            });
            
            uploadStream.on('error', reject);
        });
    }
    
    // Get file from GridFS
    async get(fileId: string): Promise<Buffer> {
        const downloadStream = this.bucket.openDownloadStream(new ObjectId(fileId));
        const chunks: Buffer[] = [];
        
        return new Promise((resolve, reject) => {
            downloadStream.on('data', (chunk) => {
                chunks.push(chunk);
            });
            
            downloadStream.on('end', () => {
                resolve(Buffer.concat(chunks));
            });
            
            downloadStream.on('error', reject);
        });
    }
    
    // Delete file from GridFS
    async delete(fileId: string): Promise<void> {
        await this.bucket.delete(new ObjectId(fileId));
    }
}
```

### **5. UFS Methods** (`ufs-methods.ts`)
**Role**: DDP methods for file operations
- **Functionality**: File upload, download, deletion via DDP
- **Key Features**:
  - File upload methods
  - File download methods
  - File deletion methods
  - File metadata methods

#### **UFS Methods Implementation**
```typescript
// UFS DDP methods
Meteor.methods({
    // Upload file
    'ufs:upload': function(fileData, options = {}) {
        // Validate user permissions
        if (!this.userId) {
            throw new Meteor.Error('error-not-logged-in');
        }
        
        if (!hasPermission(this.userId, 'upload-file')) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Create UFS file object
        const file = new UFSFile({
            name: fileData.name,
            size: fileData.size,
            type: fileData.type,
            buffer: fileData.buffer
        });
        
        // Upload file
        return ufsSystem.uploadFile(file, options);
    },
    
    // Delete file
    'ufs:delete': function(fileId) {
        // Validate user permissions
        if (!this.userId) {
            throw new Meteor.Error('error-not-logged-in');
        }
        
        const file = Uploads.findOne(fileId);
        if (!file) {
            throw new Meteor.Error('file-not-found');
        }
        
        if (!hasPermission(this.userId, 'delete-file', file.rid)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Delete file
        return ufsSystem.deleteFile(fileId);
    },
    
    // Get file info
    'ufs:getInfo': function(fileId) {
        const file = Uploads.findOne(fileId);
        if (!file) {
            throw new Meteor.Error('file-not-found');
        }
        
        return {
            id: file._id,
            name: file.name,
            size: file.size,
            type: file.type,
            uploadedAt: file.uploadedAt,
            uploadedBy: file.userId
        };
    }
});
```

### **6. MIME Type Handling** (`ufs-mime.ts`)
**Role**: MIME type detection and validation
- **Functionality**: File type detection, MIME validation, extension mapping
- **Key Features**:
  - MIME type detection
  - File extension mapping
  - Type validation
  - Security checks

#### **MIME Type Implementation**
```typescript
// MIME type handling
class MimeTypeHandler {
    private mimeTypes: Map<string, string> = new Map();
    
    constructor() {
        this.initializeMimeTypes();
    }
    
    // Initialize MIME type mappings
    private initializeMimeTypes() {
        this.mimeTypes.set('png', 'image/png');
        this.mimeTypes.set('jpg', 'image/jpeg');
        this.mimeTypes.set('jpeg', 'image/jpeg');
        this.mimeTypes.set('gif', 'image/gif');
        this.mimeTypes.set('pdf', 'application/pdf');
        this.mimeTypes.set('doc', 'application/msword');
        this.mimeTypes.set('docx', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document');
        // ... more mappings
    }
    
    // Get MIME type from file extension
    getMimeTypeFromExtension(extension: string): string {
        return this.mimeTypes.get(extension.toLowerCase()) || 'application/octet-stream';
    }
    
    // Get MIME type from file buffer
    getMimeTypeFromBuffer(buffer: Buffer): string {
        const signature = buffer.slice(0, 4).toString('hex');
        
        const signatures = {
            '89504e47': 'image/png',
            '47494638': 'image/gif',
            'ffd8ffe0': 'image/jpeg',
            '25504446': 'application/pdf'
        };
        
        return signatures[signature] || 'application/octet-stream';
    }
    
    // Validate MIME type
    validateMimeType(mimeType: string, allowedTypes: string[]): boolean {
        if (allowedTypes.includes('*/*')) {
            return true;
        }
        
        return allowedTypes.some(allowedType => {
            if (allowedType.endsWith('/*')) {
                const baseType = allowedType.replace('/*', '');
                return mimeType.startsWith(baseType);
            }
            return mimeType === allowedType;
        });
    }
}
```

## 🔄 UFS Flow Patterns

### **File Upload Flow**
```typescript
// Complete file upload flow
const uploadFileFlow = async (fileData, options) => {
    // 1. Create UFS file object
    const file = new UFSFile(fileData);
    
    // 2. Validate file
    const validationResult = await ufsSystem.validateFile(file);
    if (!validationResult.valid) {
        throw new Error(validationResult.reason);
    }
    
    // 3. Apply filters
    const filterResult = await ufsSystem.applyFilters(file);
    if (!filterResult.allowed) {
        throw new Error(filterResult.reason);
    }
    
    // 4. Process file (resize images, etc.)
    const processedFile = await ufsSystem.processFile(file);
    
    // 5. Store file
    const store = ufsSystem.getStore(options.store || 'default');
    const result = await store.save(processedFile);
    
    // 6. Create database record
    await ufsSystem.createFileRecord(result);
    
    return result;
};
```

### **File Processing Pattern**
```typescript
// File processing pipeline
const processFile = async (file: UFSFile): Promise<UFSFile> => {
    let processedFile = file;
    
    // Image processing
    if (file.type.startsWith('image/')) {
        processedFile = await processImage(file);
    }
    
    // Video processing
    if (file.type.startsWith('video/')) {
        processedFile = await processVideo(file);
    }
    
    // Document processing
    if (file.type.startsWith('application/')) {
        processedFile = await processDocument(file);
    }
    
    return processedFile;
};
```

## 🏗️ UFS Architecture Patterns

### **Storage Provider Pattern**
```typescript
// Storage provider interface
interface UFSStore {
    save(file: UFSFile): Promise<UFSResult>;
    get(fileId: string): Promise<Buffer>;
    delete(fileId: string): Promise<void>;
    exists(fileId: string): Promise<boolean>;
}

// Storage provider factory
class StorageProviderFactory {
    static createProvider(type: string, config: any): UFSStore {
        switch (type) {
            case 'local':
                return new LocalStore(config);
            case 'gridfs':
                return new GridFSStore(config);
            case 's3':
                return new S3Store(config);
            case 'webdav':
                return new WebDAVStore(config);
            default:
                throw new Error(`Unknown storage provider: ${type}`);
        }
    }
}
```

### **File Filter Chain Pattern**
```typescript
// File filter chain
class FilterChain {
    private filters: UFSFilter[] = [];
    
    addFilter(filter: UFSFilter) {
        this.filters.push(filter);
    }
    
    async applyFilters(file: UFSFile): Promise<FilterResult> {
        for (const filter of this.filters) {
            const result = await filter.filter(file);
            if (!result.allowed) {
                return result;
            }
        }
        
        return { allowed: true };
    }
}
```

## 🔧 Development Guidelines

### **Creating New Storage Providers**
1. **Provider Structure**:
   ```typescript
   // New storage provider
   class CustomStore implements UFSStore {
       constructor(config: CustomStoreConfig) {
           // Initialize provider
       }
       
       async save(file: UFSFile): Promise<UFSResult> {
           // Save file logic
       }
       
       async get(fileId: string): Promise<Buffer> {
           // Get file logic
       }
       
       async delete(fileId: string): Promise<void> {
           // Delete file logic
       }
       
       async exists(fileId: string): Promise<boolean> {
           // Check existence logic
       }
   }
   ```

2. **Provider Registration**:
   ```typescript
   // Register new provider
   ufsSystem.registerStore('custom', new CustomStore(config));
   ```

### **UFS Best Practices**
- **File Validation**: Always validate files before processing
- **Security**: Implement proper security checks
- **Error Handling**: Comprehensive error handling and recovery
- **Performance**: Optimize file processing and storage
- **Monitoring**: Monitor file operations and storage usage

## 📊 UFS Performance & Monitoring

### **UFS Performance Tracking**
```typescript
// UFS performance monitoring
const ufsMetrics = {
    uploadCount: uploadCount,
    uploadSize: totalUploadSize,
    averageUploadTime: averageUploadTime,
    storageUsage: storageUsage,
    errorRate: errorRate
};

// Log UFS metrics
Logger.info('UFS metrics', {
    metrics: ufsMetrics
});
```

### **Storage Provider Monitoring**
```typescript
// Storage provider monitoring
const storageMetrics = {
    local: {
        usedSpace: await getLocalStorageUsage(),
        fileCount: await getLocalFileCount()
    },
    gridfs: {
        collectionSize: await getGridFSCollectionSize(),
        fileCount: await getGridFSFileCount()
    },
    s3: {
        bucketSize: await getS3BucketSize(),
        objectCount: await getS3ObjectCount()
    }
};
```

## 🔍 Debugging & Troubleshooting

### **UFS Debugging**
```typescript
// Enable UFS debugging
Logger.debug('UFS operation', {
    operation: 'upload',
    fileName,
    fileSize,
    fileType,
    storageProvider,
    processingStep
});
```

### **Common UFS Issues**
1. **Upload Failures**: Check file size limits and storage permissions
2. **Storage Issues**: Monitor storage provider connectivity and capacity
3. **Filter Errors**: Verify file validation and security checks
4. **Performance Issues**: Optimize file processing and storage operations
5. **Permission Issues**: Check file access permissions and user rights

## 🎯 Key Takeaways

1. **Unified Interface**: UFS provides a unified interface for file operations
2. **Multi-Provider Support**: Support for various storage providers
3. **Security First**: Comprehensive file validation and security checks
4. **Performance Optimized**: Efficient file processing and storage
5. **Extensible Design**: Easy to add new storage providers and filters

The UFS system provides **secure**, **flexible**, and **performant** file management in Rocket.Chat. 