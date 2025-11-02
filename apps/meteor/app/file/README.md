# File Module Documentation

## Overview
The **File** module provides low-level file management and storage abstraction for Rocket.Chat, offering a unified interface for file operations across different storage backends. This module serves as the foundation layer for file storage, retrieval, and management, implementing both GridFS and filesystem-based storage with stream-based operations for optimal performance.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core File Management (`/server/`)**
- **`file.server.ts`** - Main file storage implementation (226 lines)
- **`index.ts`** - Module exports and initialization

### **Storage Implementations**
- **GridFS Storage**: MongoDB-based file storage using GridFS buckets
- **Filesystem Storage**: Local/network filesystem-based storage
- **Unified Interface**: Common interface for all storage backends

---

## 🗃️ **Core Storage Architecture**

### **1. File Storage Interface**

#### **IRocketChatFileStore Interface**
```typescript
interface IRocketChatFileStore {
    // File removal
    remove(fileId: string): Promise<void>;
    
    // Stream operations
    createWriteStream(fileName: string, contentType: string): void;
    createReadStream(fileName: string): void;
    
    // File retrieval with streaming
    getFileWithReadStream(fileName: string): Promise<{
        readStream: GridFSBucketReadStream | ReadStream;
        contentType?: string;
        length: number;
        uploadDate?: Date;
    } | undefined>;
    
    // Buffer-based file operations
    getFile(fileName: string): Promise<IFile | undefined>;
    deleteFile(fileName: string): Promise<void>;
}
```

#### **File Data Structure**
```typescript
type IFile = {
    buffer: Buffer;        // File content as buffer
    contentType?: string;  // MIME type
    length: number;        // File size in bytes
    uploadDate?: Date;     // Upload timestamp
};
```

### **2. GridFS Implementation**

#### **GridFS Storage Class**
```typescript
class GridFS implements IRocketChatFileStore {
    private name: string;                    // Bucket name
    private bucket: GridFSBucket;           // MongoDB GridFS bucket
    
    constructor({ name = 'file' } = {}) {
        this.name = name;
        this.bucket = new GridFSBucket(db, { bucketName: this.name });
    }
    
    // Find file by filename
    private async findOne(filename: string) {
        const files = await this.bucket.find({ filename }).limit(1).toArray();
        return files[0];
    }
    
    // Get file with read stream for efficient streaming
    async getFileWithReadStream(fileName: string) {
        const file = await this.findOne(fileName);
        
        if (!file) {
            return undefined;
        }
        
        const readStream = this.bucket.openDownloadStreamByName(fileName);
        
        return {
            readStream,
            contentType: file.metadata?.contentType,
            length: file.length,
            uploadDate: file.uploadDate
        };
    }
    
    // Get complete file as buffer
    async getFile(fileName: string): Promise<IFile | undefined> {
        const file = await this.findOne(fileName);
        
        if (!file) {
            return undefined;
        }
        
        return new Promise((resolve, reject) => {
            const chunks: Buffer[] = [];
            const downloadStream = this.bucket.openDownloadStreamByName(fileName);
            
            downloadStream.on('data', (chunk) => {
                chunks.push(chunk);
            });
            
            downloadStream.on('end', () => {
                resolve({
                    buffer: Buffer.concat(chunks),
                    contentType: file.metadata?.contentType,
                    length: file.length,
                    uploadDate: file.uploadDate
                });
            });
            
            downloadStream.on('error', reject);
        });
    }
    
    // Create write stream for uploading
    createWriteStream(fileName: string, contentType: string) {
        return this.bucket.openUploadStream(fileName, {
            metadata: { contentType }
        });
    }
    
    // Create read stream for downloading
    createReadStream(fileName: string) {
        return this.bucket.openDownloadStreamByName(fileName);
    }
    
    // Delete file by filename
    async deleteFile(fileName: string): Promise<void> {
        const file = await this.findOne(fileName);
        
        if (file) {
            await this.bucket.delete(file._id);
        }
    }
    
    // Remove file by ID
    async remove(fileId: string): Promise<void> {
        const objectId = new ObjectId(fileId);
        await this.bucket.delete(objectId);
    }
}
```

### **3. Filesystem Implementation**

#### **Filesystem Storage Class**
```typescript
class FileSystem implements IRocketChatFileStore {
    private basePath: string;
    
    constructor(basePath: string = './uploads') {
        this.basePath = basePath;
        this.ensureDirectoryExists();
    }
    
    private ensureDirectoryExists() {
        if (!fs.existsSync(this.basePath)) {
            mkdirp.sync(this.basePath);
        }
    }
    
    private getFilePath(fileName: string): string {
        // Sanitize filename to prevent directory traversal
        const sanitized = fileName.replace(/[^a-zA-Z0-9.-]/g, '_');
        return path.join(this.basePath, sanitized);
    }
    
    async getFileWithReadStream(fileName: string) {
        const filePath = this.getFilePath(fileName);
        
        try {
            const stats = await fsp.stat(filePath);
            const readStream = fs.createReadStream(filePath);
            
            // Detect content type from file extension
            const contentType = mime.lookup(filePath) || 'application/octet-stream';
            
            return {
                readStream,
                contentType,
                length: stats.size,
                uploadDate: stats.birthtime
            };
        } catch (error) {
            if (error.code === 'ENOENT') {
                return undefined;
            }
            throw error;
        }
    }
    
    async getFile(fileName: string): Promise<IFile | undefined> {
        const filePath = this.getFilePath(fileName);
        
        try {
            const stats = await fsp.stat(filePath);
            const buffer = await fsp.readFile(filePath);
            const contentType = mime.lookup(filePath) || 'application/octet-stream';
            
            return {
                buffer,
                contentType,
                length: stats.size,
                uploadDate: stats.birthtime
            };
        } catch (error) {
            if (error.code === 'ENOENT') {
                return undefined;
            }
            throw error;
        }
    }
    
    createWriteStream(fileName: string, contentType: string) {
        const filePath = this.getFilePath(fileName);
        return fs.createWriteStream(filePath);
    }
    
    createReadStream(fileName: string) {
        const filePath = this.getFilePath(fileName);
        return fs.createReadStream(filePath);
    }
    
    async deleteFile(fileName: string): Promise<void> {
        const filePath = this.getFilePath(fileName);
        
        try {
            await fsp.unlink(filePath);
        } catch (error) {
            if (error.code !== 'ENOENT') {
                throw error;
            }
        }
    }
    
    async remove(fileId: string): Promise<void> {
        // For filesystem, fileId is typically the filename
        await this.deleteFile(fileId);
    }
}
```

---

## 🔄 **Stream-Based Operations**

### **1. Efficient File Streaming**

#### **Stream Processing Benefits**
```javascript
const STREAMING_ADVANTAGES = {
    memoryEfficiency: 'Process large files without loading into memory',
    performance: 'Start sending data before complete file is read',
    scalability: 'Handle multiple concurrent file operations',
    responsiveness: 'Better user experience for large files'
};
```

#### **Stream Pipeline Example**
```typescript
// Stream file from storage to HTTP response
const streamFileToResponse = async (fileName: string, response: ServerResponse) => {
    try {
        const fileStore = new GridFS();
        const fileInfo = await fileStore.getFileWithReadStream(fileName);
        
        if (!fileInfo) {
            response.writeHead(404);
            response.end('File not found');
            return;
        }
        
        // Set appropriate headers
        response.setHeader('Content-Type', fileInfo.contentType || 'application/octet-stream');
        response.setHeader('Content-Length', fileInfo.length);
        response.setHeader('Cache-Control', 'public, max-age=31536000');
        
        // Stream file to response
        fileInfo.readStream.pipe(response);
        
        // Handle stream errors
        fileInfo.readStream.on('error', (error) => {
            console.error('Stream error:', error);
            if (!response.headersSent) {
                response.writeHead(500);
            }
            response.end();
        });
        
    } catch (error) {
        console.error('File streaming error:', error);
        response.writeHead(500);
        response.end('Internal server error');
    }
};
```

### **2. Upload Stream Handling**

#### **Stream-Based File Upload**
```typescript
const handleFileUpload = async (
    fileName: string, 
    contentType: string, 
    uploadStream: Readable
): Promise<string> => {
    const fileStore = new GridFS();
    
    return new Promise((resolve, reject) => {
        const writeStream = fileStore.createWriteStream(fileName, contentType);
        
        // Track upload progress
        let bytesUploaded = 0;
        
        uploadStream.on('data', (chunk) => {
            bytesUploaded += chunk.length;
            // Could emit progress events here
        });
        
        uploadStream.on('error', (error) => {
            writeStream.destroy();
            reject(error);
        });
        
        writeStream.on('error', (error) => {
            reject(error);
        });
        
        writeStream.on('finish', () => {
            resolve(writeStream.id.toString());
        });
        
        // Start the upload
        uploadStream.pipe(writeStream);
    });
};
```

---

## 🔧 **Storage Backend Selection**

### **1. Dynamic Backend Configuration**

#### **Storage Factory Pattern**
```typescript
class StorageFactory {
    static createStorage(type: string, options: any): IRocketChatFileStore {
        switch (type.toLowerCase()) {
            case 'gridfs':
                return new GridFS({
                    name: options.bucketName || 'files'
                });
                
            case 'filesystem':
                return new FileSystem(
                    options.basePath || process.env.FILE_STORAGE_PATH || './uploads'
                );
                
            case 's3':
                // Would integrate with S3-compatible storage
                return new S3Storage(options);
                
            case 'gcs':
                // Would integrate with Google Cloud Storage
                return new GoogleCloudStorage(options);
                
            default:
                throw new Error(`Unsupported storage type: ${type}`);
        }
    }
}
```

#### **Configuration-Based Storage Selection**
```typescript
// Storage configuration from settings
const getStorageBackend = (): IRocketChatFileStore => {
    const storageType = settings.get('File_Storage_Type') || 'GridFS';
    
    const storageConfig = {
        GridFS: {
            bucketName: settings.get('File_GridFS_BucketName') || 'files'
        },
        FileSystem: {
            basePath: settings.get('File_FileSystem_Path') || './files'
        },
        S3: {
            bucket: settings.get('File_S3_Bucket'),
            region: settings.get('File_S3_Region'),
            accessKeyId: settings.get('File_S3_AccessKey'),
            secretAccessKey: settings.get('File_S3_SecretKey')
        }
    };
    
    return StorageFactory.createStorage(storageType, storageConfig[storageType]);
};
```

### **2. Multi-Backend Support**

#### **Storage Router for Different File Types**
```typescript
class StorageRouter {
    private backends: Map<string, IRocketChatFileStore> = new Map();
    
    constructor() {
        // Configure different backends for different purposes
        this.backends.set('uploads', new GridFS({ name: 'uploads' }));
        this.backends.set('avatars', new FileSystem('./avatars'));
        this.backends.set('exports', new S3Storage({ bucket: 'exports' }));
    }
    
    getBackend(fileType: string): IRocketChatFileStore {
        return this.backends.get(fileType) || this.backends.get('uploads')!;
    }
    
    async storeFile(fileType: string, fileName: string, content: Buffer): Promise<string> {
        const backend = this.getBackend(fileType);
        
        return new Promise((resolve, reject) => {
            const stream = new Readable();
            stream.push(content);
            stream.push(null);
            
            const writeStream = backend.createWriteStream(fileName, 'application/octet-stream');
            
            writeStream.on('finish', () => {
                resolve(fileName);
            });
            
            writeStream.on('error', reject);
            
            stream.pipe(writeStream);
        });
    }
}
```

---

## ⚡ **Performance Optimizations**

### **1. Connection Pooling and Caching**

#### **MongoDB Connection Management**
```typescript
class OptimizedGridFS extends GridFS {
    private static connectionPool: Map<string, GridFSBucket> = new Map();
    
    constructor({ name = 'file' } = {}) {
        super({ name });
        
        // Use connection pooling for better performance
        if (!OptimizedGridFS.connectionPool.has(name)) {
            OptimizedGridFS.connectionPool.set(name, this.bucket);
        } else {
            this.bucket = OptimizedGridFS.connectionPool.get(name)!;
        }
    }
    
    // Add metadata caching for frequently accessed files
    private fileMetadataCache: Map<string, any> = new Map();
    private readonly CACHE_TTL = 5 * 60 * 1000; // 5 minutes
    
    async findOne(filename: string) {
        const cacheKey = `metadata:${filename}`;
        const cached = this.fileMetadataCache.get(cacheKey);
        
        if (cached && (Date.now() - cached.timestamp) < this.CACHE_TTL) {
            return cached.data;
        }
        
        const file = await super.findOne(filename);
        
        if (file) {
            this.fileMetadataCache.set(cacheKey, {
                data: file,
                timestamp: Date.now()
            });
        }
        
        return file;
    }
}
```

### **2. Streaming Optimizations**

#### **Chunked Stream Processing**
```typescript
class OptimizedFileStream {
    private readonly CHUNK_SIZE = 64 * 1024; // 64KB chunks
    
    async streamWithBackpressure(
        source: Readable, 
        destination: Writable
    ): Promise<void> {
        return new Promise((resolve, reject) => {
            const processChunk = () => {
                let chunk;
                while (null !== (chunk = source.read(this.CHUNK_SIZE))) {
                    const canContinue = destination.write(chunk);
                    
                    if (!canContinue) {
                        // Wait for drain event to continue
                        destination.once('drain', processChunk);
                        return;
                    }
                }
                
                // No more data to read
                if (source.readableEnded) {
                    destination.end();
                    resolve();
                }
            };
            
            source.on('readable', processChunk);
            source.on('error', reject);
            destination.on('error', reject);
            destination.on('finish', resolve);
            
            processChunk(); // Start processing
        });
    }
}
```

---

## 🛡️ **Security and Reliability**

### **1. File Access Security**

#### **Secure Filename Handling**
```typescript
class SecureFileHandler {
    private sanitizeFileName(fileName: string): string {
        // Remove path traversal attempts
        let sanitized = fileName.replace(/[\/\\]/g, '');
        
        // Remove null bytes and control characters
        sanitized = sanitized.replace(/[\x00-\x1f\x7f-\x9f]/g, '');
        
        // Limit filename length
        const MAX_FILENAME_LENGTH = 255;
        if (sanitized.length > MAX_FILENAME_LENGTH) {
            const ext = path.extname(sanitized);
            const base = path.basename(sanitized, ext);
            sanitized = base.substring(0, MAX_FILENAME_LENGTH - ext.length) + ext;
        }
        
        // Prevent empty filenames
        if (!sanitized || sanitized === '.') {
            sanitized = 'file';
        }
        
        return sanitized;
    }
    
    private validateFileAccess(fileName: string, userId: string): boolean {
        // Implement access control logic
        // Check if user has permission to access this file
        
        const allowedPatterns = [
            `/uploads/${userId}/.*`,  // User's own uploads
            `/avatars/.*`,            // Public avatars
            `/public/.*`              // Public files
        ];
        
        return allowedPatterns.some(pattern => 
            new RegExp(pattern).test(fileName)
        );
    }
}
```

### **2. Error Handling and Recovery**

#### **Robust Error Management**
```typescript
class ResilientFileStorage implements IRocketChatFileStore {
    private primaryStorage: IRocketChatFileStore;
    private fallbackStorage?: IRocketChatFileStore;
    
    constructor(primary: IRocketChatFileStore, fallback?: IRocketChatFileStore) {
        this.primaryStorage = primary;
        this.fallbackStorage = fallback;
    }
    
    async getFile(fileName: string): Promise<IFile | undefined> {
        try {
            return await this.primaryStorage.getFile(fileName);
        } catch (error) {
            console.error('Primary storage failed, trying fallback:', error);
            
            if (this.fallbackStorage) {
                try {
                    return await this.fallbackStorage.getFile(fileName);
                } catch (fallbackError) {
                    console.error('Fallback storage also failed:', fallbackError);
                }
            }
            
            throw error;
        }
    }
    
    async getFileWithReadStream(fileName: string) {
        try {
            return await this.primaryStorage.getFileWithReadStream(fileName);
        } catch (error) {
            console.error('Primary storage stream failed:', error);
            
            if (this.fallbackStorage) {
                console.log('Attempting fallback storage for stream');
                return await this.fallbackStorage.getFileWithReadStream(fileName);
            }
            
            throw error;
        }
    }
    
    // Implement other methods with similar fallback logic
    async deleteFile(fileName: string): Promise<void> {
        const errors: Error[] = [];
        
        try {
            await this.primaryStorage.deleteFile(fileName);
        } catch (error) {
            errors.push(error);
        }
        
        if (this.fallbackStorage) {
            try {
                await this.fallbackStorage.deleteFile(fileName);
            } catch (error) {
                errors.push(error);
            }
        }
        
        if (errors.length > 0 && errors.length === (this.fallbackStorage ? 2 : 1)) {
            throw new Error(`All storage backends failed: ${errors.map(e => e.message).join(', ')}`);
        }
    }
}
```

---

## 🔍 **Monitoring and Debugging**

### **1. Storage Metrics**

#### **Performance Monitoring**
```typescript
class StorageMetrics {
    private metrics = {
        reads: { count: 0, totalTime: 0, errors: 0 },
        writes: { count: 0, totalTime: 0, errors: 0 },
        deletes: { count: 0, totalTime: 0, errors: 0 }
    };
    
    private measureOperation<T>(
        operation: string, 
        fn: () => Promise<T>
    ): Promise<T> {
        const startTime = Date.now();
        
        return fn()
            .then(result => {
                const duration = Date.now() - startTime;
                this.metrics[operation].count++;
                this.metrics[operation].totalTime += duration;
                return result;
            })
            .catch(error => {
                this.metrics[operation].errors++;
                throw error;
            });
    }
    
    getAverageLatency(operation: string): number {
        const metric = this.metrics[operation];
        return metric.count > 0 ? metric.totalTime / metric.count : 0;
    }
    
    getErrorRate(operation: string): number {
        const metric = this.metrics[operation];
        const total = metric.count + metric.errors;
        return total > 0 ? metric.errors / total : 0;
    }
}
```

### **2. Health Checks**

#### **Storage Health Monitoring**
```typescript
class StorageHealthCheck {
    async checkGridFSHealth(): Promise<{ healthy: boolean; details: any }> {
        try {
            const gridfs = new GridFS();
            const testFileName = `health-check-${Date.now()}`;
            const testContent = Buffer.from('health check');
            
            // Test write
            const writeStream = gridfs.createWriteStream(testFileName, 'text/plain');
            writeStream.write(testContent);
            writeStream.end();
            
            await new Promise((resolve, reject) => {
                writeStream.on('finish', resolve);
                writeStream.on('error', reject);
            });
            
            // Test read
            const file = await gridfs.getFile(testFileName);
            
            // Cleanup
            await gridfs.deleteFile(testFileName);
            
            return {
                healthy: true,
                details: {
                    writeSuccess: true,
                    readSuccess: !!file,
                    contentMatch: file?.buffer.equals(testContent)
                }
            };
        } catch (error) {
            return {
                healthy: false,
                details: { error: error.message }
            };
        }
    }
}
```

---

## 🚀 **Usage Examples**

### **1. Basic File Operations**

#### **Store and Retrieve File**
```typescript
const fileManager = new GridFS();

// Store a file
const storeFile = async (fileName: string, content: Buffer) => {
    return new Promise((resolve, reject) => {
        const stream = new Readable();
        stream.push(content);
        stream.push(null);
        
        const writeStream = fileManager.createWriteStream(fileName, 'application/octet-stream');
        
        writeStream.on('finish', () => resolve(writeStream.id));
        writeStream.on('error', reject);
        
        stream.pipe(writeStream);
    });
};

// Retrieve a file
const retrieveFile = async (fileName: string): Promise<Buffer | null> => {
    const file = await fileManager.getFile(fileName);
    return file ? file.buffer : null;
};
```

### **2. Stream-Based Processing**

#### **Process Large Files with Streams**
```typescript
const processLargeFile = async (fileName: string, processor: Transform) => {
    const fileManager = new GridFS();
    
    const fileInfo = await fileManager.getFileWithReadStream(fileName);
    if (!fileInfo) {
        throw new Error('File not found');
    }
    
    const outputFileName = `processed_${fileName}`;
    const writeStream = fileManager.createWriteStream(outputFileName, fileInfo.contentType);
    
    return new Promise((resolve, reject) => {
        fileInfo.readStream
            .pipe(processor)
            .pipe(writeStream)
            .on('finish', () => resolve(outputFileName))
            .on('error', reject);
    });
};
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Distributed Storage**: Multi-node file distribution
- **Compression**: Automatic file compression for storage efficiency
- **Deduplication**: Eliminate duplicate file storage
- **Versioning**: File version management and history

### **2. Performance Improvements**
- **Read Replicas**: Multiple read-only storage nodes
- **Caching Layer**: In-memory file caching for hot files
- **Async Processing**: Background file operations
- **Load Balancing**: Distribute storage load across backends

### **3. Enterprise Features**
- **Encryption at Rest**: Transparent file encryption
- **Access Control**: Fine-grained file permissions
- **Audit Trail**: Complete file access logging
- **Backup Integration**: Automated backup and recovery

---

*The File module provides the foundational storage layer for Rocket.Chat, enabling efficient and secure file operations across multiple storage backends with stream-based processing for optimal performance and scalability.*