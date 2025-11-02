# Rocket.Chat File Sharing Documentation

## 📁 File Sharing System Overview

Rocket.Chat's **file sharing system** provides secure file upload, storage, and sharing capabilities with support for multiple storage providers, progress tracking, and E2E encryption. The system handles various file types with proper validation and security measures.

## 🏗️ File Sharing Architecture

### **Core Components**
```
File Sharing System
├── Upload Process
│   ├── Client-Side Validation
│   ├── File Processing
│   ├── E2E Encryption (if enabled)
│   └── Upload Progress
├── Storage Providers
│   ├── Local File System
│   ├── Amazon S3
│   ├── MongoDB GridFS
│   ├── WebDAV
│   └── Google Cloud Storage
├── File Management
│   ├── Metadata Storage
│   ├── Access Control
│   ├── File Retrieval
│   └── Cleanup Processes
└── Security Features
    ├── File Validation
    ├── Virus Scanning
    ├── Access Permissions
    └── E2E File Encryption
```

## 🔄 Complete File Upload Flow

### **1. Client-Side Upload Process**

#### **File Selection & Validation**
```typescript
// Client-side file validation
const validateFile = (file) => {
    const errors = [];
    
    // Check file size
    const maxSize = settings.get('FileUpload_MaxFileSize') || 104857600; // 100MB
    if (file.size > maxSize) {
        errors.push('File size exceeds maximum allowed size');
    }
    
    // Check file type
    const allowedTypes = settings.get('FileUpload_MediaTypeWhiteList') || [];
    if (allowedTypes.length > 0 && !allowedTypes.includes(file.type)) {
        errors.push('File type not allowed');
    }
    
    // Check file name
    if (file.name.length > 200) {
        errors.push('File name too long');
    }
    
    // Check for malicious extensions
    const dangerousExtensions = ['.exe', '.bat', '.cmd', '.com'];
    const fileExtension = file.name.toLowerCase().substring(file.name.lastIndexOf('.'));
    if (dangerousExtensions.includes(fileExtension)) {
        errors.push('File type not allowed for security reasons');
    }
    
    if (errors.length > 0) {
        throw new Error(errors.join(', '));
    }
    
    return file;
};
```

#### **File Processing & Preparation**
```typescript
// File processing and preparation
const processFileForUpload = async (file, roomId) => {
    // 1. Validate file
    const validatedFile = validateFile(file);
    
    // 2. Generate file metadata
    const metadata = {
        name: validatedFile.name,
        size: validatedFile.size,
        type: validatedFile.type,
        lastModified: validatedFile.lastModified,
        roomId: roomId,
        uploadedBy: this.userId,
        uploadedAt: new Date()
    };
    
    // 3. Generate file ID
    const fileId = Random.id();
    
    // 4. Process file content
    let fileContent = validatedFile;
    
    // 5. E2E encryption (if enabled)
    if (settings.get('E2E_Enable')) {
        const encryptedFile = await encryptFileForE2E(validatedFile, roomId);
        fileContent = encryptedFile.content;
        metadata.encrypted = true;
        metadata.encryptionKey = encryptedFile.key;
    }
    
    // 6. Create upload request
    const uploadRequest = {
        fileId,
        metadata,
        content: fileContent,
        roomId
    };
    
    return uploadRequest;
};
```

#### **Upload Progress Tracking**
```typescript
// Upload progress tracking
const uploadFileWithProgress = async (file, roomId, onProgress) => {
    const uploadRequest = await processFileForUpload(file, roomId);
    
    // Create FormData for upload
    const formData = new FormData();
    formData.append('file', uploadRequest.content);
    formData.append('metadata', JSON.stringify(uploadRequest.metadata));
    
    // Upload with progress tracking
    const xhr = new XMLHttpRequest();
    
    xhr.upload.addEventListener('progress', (event) => {
        if (event.lengthComputable) {
            const progress = (event.loaded / event.total) * 100;
            onProgress(progress);
        }
    });
    
    xhr.addEventListener('load', () => {
        if (xhr.status === 200) {
            const response = JSON.parse(xhr.responseText);
            onProgress(100);
            return response.fileId;
        } else {
            throw new Error('Upload failed');
        }
    });
    
    xhr.open('POST', '/api/v1/rooms.upload');
    xhr.send(formData);
};
```

### **2. Server-Side Upload Processing**

#### **File Reception & Validation**
```typescript
// Server-side file processing
const processFileUpload = async (file, metadata, roomId) => {
    // 1. Authentication check
    if (!this.userId) {
        throw new Meteor.Error('error-not-logged-in');
    }
    
    // 2. Permission validation
    if (!hasPermission(this.userId, 'upload-file', roomId)) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // 3. Server-side validation
    const validatedFile = await validateServerFile(file, metadata);
    
    // 4. Virus scanning (if enabled)
    if (settings.get('FileUpload_ProtectFiles')) {
        const scanResult = await scanFileForVirus(validatedFile);
        if (!scanResult.clean) {
            throw new Meteor.Error('file-contains-virus');
        }
    }
    
    // 5. Process file content
    const processedFile = await processFileContent(validatedFile);
    
    // 6. Store file
    const fileRecord = await storeFile(processedFile, metadata);
    
    // 7. Create message attachment
    const messageAttachment = createFileAttachment(fileRecord);
    
    return messageAttachment;
};
```

#### **File Storage & Provider Selection**
```typescript
// File storage with provider selection
const storeFile = async (file, metadata) => {
    // Determine storage provider
    const storageProvider = getStorageProvider();
    
    // Store file based on provider
    let fileUrl;
    let storageData;
    
    switch (storageProvider.type) {
        case 'local':
            fileUrl = await storeFileLocally(file, metadata);
            storageData = { type: 'local', path: fileUrl };
            break;
            
        case 's3':
            fileUrl = await storeFileInS3(file, metadata);
            storageData = { type: 's3', bucket: storageProvider.bucket, key: fileUrl };
            break;
            
        case 'gridfs':
            fileUrl = await storeFileInGridFS(file, metadata);
            storageData = { type: 'gridfs', fileId: fileUrl };
            break;
            
        case 'webdav':
            fileUrl = await storeFileInWebDAV(file, metadata);
            storageData = { type: 'webdav', url: fileUrl };
            break;
            
        default:
            throw new Error('Unsupported storage provider');
    }
    
    // Create file record
    const fileRecord = {
        _id: metadata.fileId,
        name: metadata.name,
        size: metadata.size,
        type: metadata.type,
        rid: metadata.roomId,
        userId: metadata.uploadedBy,
        uploadedAt: metadata.uploadedAt,
        url: fileUrl,
        storage: storageData,
        encrypted: metadata.encrypted || false,
        encryptionKey: metadata.encryptionKey || null
    };
    
    // Store in database
    await Uploads.insert(fileRecord);
    
    return fileRecord;
};
```

#### **Storage Provider Implementation**
```typescript
// Local file storage
const storeFileLocally = async (file, metadata) => {
    const uploadPath = settings.get('FileUpload_Storage_Type') || 'local';
    const fileName = `${metadata.fileId}_${metadata.name}`;
    const filePath = path.join(uploadPath, fileName);
    
    // Write file to disk
    await fs.writeFile(filePath, file.buffer);
    
    return `/file-upload/${fileName}`;
};

// S3 storage
const storeFileInS3 = async (file, metadata) => {
    const s3Config = {
        bucket: settings.get('FileUpload_S3_Bucket'),
        region: settings.get('FileUpload_S3_Region'),
        accessKeyId: settings.get('FileUpload_S3_AccessKeyId'),
        secretAccessKey: settings.get('FileUpload_S3_SecretAccessKey')
    };
    
    const s3 = new AWS.S3(s3Config);
    const key = `uploads/${metadata.fileId}_${metadata.name}`;
    
    await s3.upload({
        Bucket: s3Config.bucket,
        Key: key,
        Body: file.buffer,
        ContentType: metadata.type
    }).promise();
    
    return `https://${s3Config.bucket}.s3.amazonaws.com/${key}`;
};

// GridFS storage
const storeFileInGridFS = async (file, metadata) => {
    const bucket = new GridFSBucket(db, { bucketName: 'uploads' });
    const uploadStream = bucket.openUploadStream(metadata.name, {
        metadata: {
            roomId: metadata.roomId,
            userId: metadata.uploadedBy,
            uploadedAt: metadata.uploadedAt
        }
    });
    
    uploadStream.end(file.buffer);
    
    return uploadStream.id.toString();
};
```

### **3. File Download & Access**

#### **File Access Control**
```typescript
// File access control
const checkFileAccess = async (fileId, userId) => {
    const file = await Uploads.findOne(fileId);
    if (!file) {
        throw new Meteor.Error('file-not-found');
    }
    
    // Check if user can access the room
    if (!hasPermission(userId, 'view-room', file.rid)) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    // Check if user is room member
    const subscription = await Subscriptions.findOne({
        rid: file.rid,
        'u._id': userId
    });
    
    if (!subscription) {
        throw new Meteor.Error('error-not-allowed');
    }
    
    return file;
};
```

#### **File Download Process**
```typescript
// File download process
const downloadFile = async (fileId, userId) => {
    // 1. Check access permissions
    const file = await checkFileAccess(fileId, userId);
    
    // 2. Retrieve file content
    let fileContent;
    
    switch (file.storage.type) {
        case 'local':
            fileContent = await readLocalFile(file.storage.path);
            break;
            
        case 's3':
            fileContent = await downloadFromS3(file.storage.key);
            break;
            
        case 'gridfs':
            fileContent = await downloadFromGridFS(file.storage.fileId);
            break;
            
        default:
            throw new Error('Unsupported storage type');
    }
    
    // 3. E2E decryption (if enabled)
    if (file.encrypted) {
        fileContent = await decryptFileContent(fileContent, file.encryptionKey);
    }
    
    // 4. Return file with metadata
    return {
        content: fileContent,
        metadata: {
            name: file.name,
            size: file.size,
            type: file.type,
            uploadedAt: file.uploadedAt
        }
    };
};
```

## 🔒 Security Features

### **1. File Validation**
```typescript
// Comprehensive file validation
const validateServerFile = async (file, metadata) => {
    const errors = [];
    
    // Check file size
    const maxSize = settings.get('FileUpload_MaxFileSize') || 104857600;
    if (file.size > maxSize) {
        errors.push('File size exceeds maximum allowed size');
    }
    
    // Check file type
    const allowedTypes = settings.get('FileUpload_MediaTypeWhiteList') || [];
    if (allowedTypes.length > 0 && !allowedTypes.includes(metadata.type)) {
        errors.push('File type not allowed');
    }
    
    // Check file content
    const fileBuffer = file.buffer;
    const fileSignature = fileBuffer.slice(0, 4).toString('hex');
    
    // Validate file signature
    const validSignatures = {
        '89504e47': 'image/png',
        '47494638': 'image/gif',
        'ffd8ffe0': 'image/jpeg',
        '25504446': 'application/pdf'
    };
    
    if (validSignatures[fileSignature] && validSignatures[fileSignature] !== metadata.type) {
        errors.push('File type mismatch detected');
    }
    
    // Check for executable content
    const executableSignatures = ['4d5a9000', '7f454c46'];
    if (executableSignatures.includes(fileSignature)) {
        errors.push('Executable files not allowed');
    }
    
    if (errors.length > 0) {
        throw new Meteor.Error('file-validation-failed', errors.join(', '));
    }
    
    return file;
};
```

### **2. Virus Scanning**
```typescript
// Virus scanning integration
const scanFileForVirus = async (file) => {
    const virusScanner = settings.get('FileUpload_VirusScanner') || 'none';
    
    switch (virusScanner) {
        case 'clamav':
            return await scanWithClamAV(file);
            
        case 'custom':
            return await scanWithCustomScanner(file);
            
        default:
            return { clean: true };
    }
};

// ClamAV integration
const scanWithClamAV = async (file) => {
    const { exec } = require('child_process');
    const tempFile = `/tmp/${Random.id()}`;
    
    try {
        await fs.writeFile(tempFile, file.buffer);
        
        return new Promise((resolve, reject) => {
            exec(`clamscan ${tempFile}`, (error, stdout, stderr) => {
                fs.unlink(tempFile, () => {});
                
                if (error) {
                    resolve({ clean: false, reason: 'Virus detected' });
                } else {
                    resolve({ clean: true });
                }
            });
        });
    } catch (error) {
        return { clean: false, reason: 'Scan failed' };
    }
};
```

### **3. E2E File Encryption**
```typescript
// E2E file encryption
const encryptFileForE2E = async (file, roomId) => {
    // Generate unique file key
    const fileKey = crypto.randomBytes(32);
    
    // Get room encryption key
    const roomKey = await getRoomKeys(roomId, this.userId);
    
    // Encrypt file content
    const encryptedContent = await encryptWithAES(file.buffer, fileKey);
    
    // Encrypt file key with room key
    const encryptedFileKey = await encryptWithAES(fileKey, roomKey);
    
    return {
        content: encryptedContent,
        key: encryptedFileKey
    };
};

// E2E file decryption
const decryptFileContent = async (encryptedContent, encryptedKey) => {
    // Get user's private key
    const privateKey = await getUserPrivateKey(this.userId);
    
    // Decrypt file key
    const fileKey = await decryptWithRSA(encryptedKey, privateKey);
    
    // Decrypt file content
    const decryptedContent = await decryptWithAES(encryptedContent, fileKey);
    
    return decryptedContent;
};
```

## 📊 File Management Features

### **1. File Metadata Management**
```typescript
// File metadata operations
const fileMetadata = {
    // Get file info
    getFileInfo: async (fileId) => {
        const file = await Uploads.findOne(fileId);
        if (!file) return null;
        
        return {
            id: file._id,
            name: file.name,
            size: file.size,
            type: file.type,
            uploadedBy: file.userId,
            uploadedAt: file.uploadedAt,
            roomId: file.rid,
            url: file.url
        };
    },
    
    // Update file metadata
    updateFileMetadata: async (fileId, updates) => {
        const allowedUpdates = ['name'];
        const filteredUpdates = Object.keys(updates)
            .filter(key => allowedUpdates.includes(key))
            .reduce((obj, key) => {
                obj[key] = updates[key];
                return obj;
            }, {});
        
        await Uploads.update(fileId, { $set: filteredUpdates });
    },
    
    // Delete file
    deleteFile: async (fileId, userId) => {
        const file = await checkFileAccess(fileId, userId);
        
        // Check delete permission
        if (!hasPermission(userId, 'delete-file', file.rid)) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // Remove from storage
        await removeFileFromStorage(file);
        
        // Remove from database
        await Uploads.remove(fileId);
        
        // Remove from messages
        await Messages.update(
            { 'attachments.id': fileId },
            { $pull: { attachments: { id: fileId } } }
        );
    }
};
```

### **2. File Cleanup Processes**
```typescript
// File cleanup and maintenance
const fileCleanup = {
    // Clean orphaned files
    cleanOrphanedFiles: async () => {
        const orphanedFiles = await Uploads.find({
            createdAt: { $lt: new Date(Date.now() - 24 * 60 * 60 * 1000) } // 24 hours old
        }).fetch();
        
        for (const file of orphanedFiles) {
            // Check if file is referenced in messages
            const messageCount = await Messages.find({
                'attachments.id': file._id
            }).count();
            
            if (messageCount === 0) {
                await removeFileFromStorage(file);
                await Uploads.remove(file._id);
            }
        }
    },
    
    // Clean expired files
    cleanExpiredFiles: async () => {
        const retentionDays = settings.get('FileUpload_RetentionDays') || 30;
        const cutoffDate = new Date(Date.now() - retentionDays * 24 * 60 * 60 * 1000);
        
        const expiredFiles = await Uploads.find({
            uploadedAt: { $lt: cutoffDate }
        }).fetch();
        
        for (const file of expiredFiles) {
            await removeFileFromStorage(file);
            await Uploads.remove(file._id);
        }
    }
};
```

## 🔧 File Sharing Implementation Patterns

### **1. Storage Provider Pattern**
```typescript
// Storage provider interface
interface StorageProvider {
    store(file: Buffer, metadata: FileMetadata): Promise<string>;
    retrieve(fileId: string): Promise<Buffer>;
    delete(fileId: string): Promise<void>;
}

// Local storage provider
class LocalStorageProvider implements StorageProvider {
    async store(file: Buffer, metadata: FileMetadata): Promise<string> {
        const fileName = `${metadata.fileId}_${metadata.name}`;
        const filePath = path.join(this.uploadPath, fileName);
        
        await fs.writeFile(filePath, file);
        return `/file-upload/${fileName}`;
    }
    
    async retrieve(fileId: string): Promise<Buffer> {
        const file = await Uploads.findOne(fileId);
        const filePath = path.join(this.uploadPath, file.name);
        
        return await fs.readFile(filePath);
    }
    
    async delete(fileId: string): Promise<void> {
        const file = await Uploads.findOne(fileId);
        const filePath = path.join(this.uploadPath, file.name);
        
        await fs.unlink(filePath);
    }
}
```

### **2. File Validation Pattern**
```typescript
// File validation chain
class FileValidator {
    private validators: FileValidatorInterface[] = [];
    
    addValidator(validator: FileValidatorInterface) {
        this.validators.push(validator);
    }
    
    async validate(file: File, metadata: FileMetadata): Promise<ValidationResult> {
        for (const validator of this.validators) {
            const result = await validator.validate(file, metadata);
            if (!result.valid) {
                return result;
            }
        }
        
        return { valid: true };
    }
}

// Size validator
class SizeValidator implements FileValidatorInterface {
    async validate(file: File, metadata: FileMetadata): Promise<ValidationResult> {
        const maxSize = settings.get('FileUpload_MaxFileSize') || 104857600;
        
        if (file.size > maxSize) {
            return {
                valid: false,
                error: 'File size exceeds maximum allowed size'
            };
        }
        
        return { valid: true };
    }
}
```

## 📊 File Sharing Performance & Monitoring

### **1. Upload Performance Metrics**
```typescript
// File upload performance tracking
const uploadMetrics = {
    uploadTime: Date.now() - startTime,
    fileSize: file.size,
    processingTime: processingDuration,
    storageTime: storageDuration,
    totalTime: totalDuration
};

// Log upload metrics
Logger.info('File upload completed', {
    fileId,
    roomId,
    userId,
    metrics: uploadMetrics
});
```

### **2. Storage Provider Monitoring**
```typescript
// Storage provider monitoring
const storageMetrics = {
    local: {
        usedSpace: await getLocalStorageUsage(),
        fileCount: await getLocalFileCount()
    },
    s3: {
        bucketSize: await getS3BucketSize(),
        objectCount: await getS3ObjectCount()
    },
    gridfs: {
        collectionSize: await getGridFSCollectionSize(),
        fileCount: await getGridFSFileCount()
    }
};
```

## 🔍 Debugging & Troubleshooting

### **1. File Upload Debugging**
```typescript
// Enable file upload debugging
Logger.debug('File upload process', {
    fileId,
    fileName,
    fileSize,
    roomId,
    userId,
    storageProvider,
    processingStep
});
```

### **2. Common File Sharing Issues**
1. **Upload Failures**: Check file size limits and storage permissions
2. **Download Errors**: Verify file access permissions and storage availability
3. **E2E Issues**: Check encryption key availability and file encryption
4. **Storage Issues**: Monitor storage provider connectivity and capacity
5. **Performance Issues**: Optimize file processing and storage operations

## 🎯 Key Takeaways

1. **Multi-Provider Support**: Flexible storage provider system
2. **Security First**: Comprehensive validation and virus scanning
3. **E2E Integration**: Encrypted file sharing with metadata protection
4. **Performance Optimized**: Efficient upload/download with progress tracking
5. **Scalable Design**: Support for various storage backends

The file sharing system provides **secure**, **flexible**, and **performant** file management in Rocket.Chat. 