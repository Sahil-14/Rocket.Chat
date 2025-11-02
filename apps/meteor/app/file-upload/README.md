# File Upload Module Documentation

## Overview
The **File Upload** module provides a comprehensive file upload system for Rocket.Chat, handling images, documents, videos, audio files, and other media types. This module includes upload validation, processing, storage management across multiple backends (GridFS, S3, Google Cloud, WebDAV), thumbnail generation, and secure file serving with access controls.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Upload System (`/lib/`)**
- **`FileUpload.ts`** - Main file upload class and orchestration (819 lines)
- **`requests.ts`** - HTTP request handling for file downloads
- **`ranges.ts`** - HTTP range request support for streaming
- **`streamToBuffer.ts`** - Stream utility functions

#### **Upload Methods (`/methods/`)**
- **`sendFileMessage.ts`** - Process uploaded files into chat messages (242 lines)
- **`getS3FileUrl.ts`** - Generate secure S3 file URLs

#### **Storage Backend Configuration (`/config/`)**
- **`GridFS.ts`** - MongoDB GridFS storage configuration (210 lines)
- **`AmazonS3.ts`** - Amazon S3 cloud storage configuration (113 lines)
- **`GoogleStorage.ts`** - Google Cloud Storage configuration (95 lines)
- **`FileSystem.ts`** - Local filesystem storage configuration (144 lines)
- **`Webdav.ts`** - WebDAV storage configuration (75 lines)
- **`_configUploadStorage.ts`** - Storage backend selection logic

### **Upload File System (`/ufs/`)**
- **`AmazonS3/`** - S3 UFS implementation
- **`GoogleStorage/`** - Google Cloud UFS implementation  
- **`Webdav/`** - WebDAV UFS implementation

### **Shared Libraries (`/lib/`)**
- **`FileUploadBase.ts`** - Base configuration and temp directory setup

---

## 🚀 **Core Upload Functionality**

### **1. File Upload Validation System**

#### **Comprehensive Validation Pipeline**
```typescript
async validateFileUpload(file: IUpload, content?: Buffer): Promise<boolean> {
    // Room access validation
    if (!Match.test(file.rid, String)) {
        return false;
    }
    
    // User and room verification
    const user = (file.userId && (await Users.findOne(file.userId))) || undefined;
    const room = await Rooms.findOneById(file.rid);
    
    if (!room || (user?.type !== 'app' && !(await canAccessRoomAsync(room, user, file)))) {
        return false;
    }
    
    // Feature toggles validation
    const fileUploadAllowed = settings.get('FileUpload_Enabled');
    const directMessageAllowed = settings.get('FileUpload_Enabled_Direct');
    
    if (!fileUploadAllowed) {
        throw new Meteor.Error('error-file-upload-disabled', 'File upload is disabled');
    }
    
    if (!directMessageAllowed && room.t === 'd') {
        throw new Meteor.Error('error-direct-message-file-upload-not-allowed', 
            'File upload not allowed in direct messages');
    }
    
    // File size validation
    if (maxFileSize > -1 && (file.size || 0) > maxFileSize) {
        throw new Meteor.Error('error-file-too-large', 
            `File exceeds allowed size of ${filesize(maxFileSize)}`);
    }
    
    // E2E encryption validation
    if (!settings.get('E2E_Enable_Encrypt_Files') && isE2EEUpload(file)) {
        throw new Meteor.Error('error-invalid-file-type', 'Encrypted files not allowed');
    }
    
    // Content type validation
    if (!fileUploadIsValidContentType(file.type, file.name)) {
        throw new Meteor.Error('error-invalid-file-type', 'Invalid file type');
    }
    
    return true;
}
```

#### **Security and Content Validation**
```typescript
// File type restriction system
const SECURITY_VALIDATIONS = {
    // Dangerous file types blocked by default
    blockedExtensions: ['.exe', '.bat', '.cmd', '.com', '.scr', '.vbs'],
    
    // MIME type validation
    validateMimeType: (file: IUpload) => {
        const allowedTypes = settings.get('FileUpload_MediaTypeWhiteList');
        return allowedTypes ? allowedTypes.includes(file.type) : true;
    },
    
    // File size limits per type
    sizeLimits: {
        images: settings.get('FileUpload_MaxFileSize_Image'),
        videos: settings.get('FileUpload_MaxFileSize_Video'),
        audio: settings.get('FileUpload_MaxFileSize_Audio'),
        documents: settings.get('FileUpload_MaxFileSize_Document')
    }
};
```

### **2. Multi-Backend Storage Architecture**

#### **Storage Backend Abstraction**
```typescript
// Default storage configurations for different file types
const defaults: Record<string, () => Partial<StoreOptions>> = {
    // User uploaded files
    Uploads() {
        return {
            collection: Uploads,
            filter: new UploadFS.Filter({
                onCheck: FileUpload.validateFileUpload,
            }),
            getPath(file: IUpload) {
                return `${settings.get('uniqueID')}/uploads/${file.rid}/${file.userId}/${file._id}`;
            },
            onValidate: FileUpload.uploadsOnValidate,
            async onRead(fileId, file, req, res) {
                if (!(await FileUpload.requestCanAccessFiles(req, file))) {
                    res.writeHead(403);
                    return false;
                }
                res.setHeader('content-disposition', `attachment; filename="${encodeURIComponent(file.name || '')}"`);
                return true;
            }
        };
    },
    
    // User avatar files
    Avatars() {
        return {
            collection: Avatars,
            filter: new UploadFS.Filter({
                onCheck: FileUpload.validateAvatarUpload,
            }),
            getPath(file: IUpload) {
                const avatarFile = file.rid ? `room-${file.rid}` : file.userId;
                return `${settings.get('uniqueID')}/avatars/${avatarFile}`;
            },
            onValidate: FileUpload.avatarsOnValidate,
            onFinishUpload: FileUpload.avatarsOnFinishUpload,
        };
    },
    
    // User data export files
    UserDataFiles() {
        return {
            collection: UserDataFiles,
            getPath(file: IUpload) {
                return `${settings.get('uniqueID')}/uploads/userData/${file.userId}`;
            },
            onValidate: FileUpload.uploadsOnValidate,
            async onRead(fileId, file, req, res) {
                if (!(await FileUpload.requestCanAccessFiles(req))) {
                    res.writeHead(403);
                    return false;
                }
                res.setHeader('content-disposition', `attachment; filename="${encodeURIComponent(file.name || '')}"`);
                return true;
            }
        };
    }
};
```

### **3. Storage Backend Implementations**

#### **GridFS (MongoDB) Storage**
```typescript
// GridFS configuration for MongoDB storage
const GridFSUploads = new FileUploadClass({
    name: 'GridFS:Uploads',
    
    async get(file, req, res) {
        const range = getFileRange(req, file);
        
        if (range) {
            // Handle range requests for streaming
            res.writeHead(206, {
                'Content-Range': `bytes ${range.start}-${range.end}/${file.size}`,
                'Accept-Ranges': 'bytes',
                'Content-Length': range.end - range.start + 1,
                'Content-Type': file.type || 'application/octet-stream'
            });
            
            return readFromGridFS(file, range.start, range.end);
        } else {
            // Full file download
            res.writeHead(200, {
                'Content-Length': file.size,
                'Content-Type': file.type || 'application/octet-stream'
            });
            
            return readFromGridFS(file);
        }
    }
});
```

#### **Amazon S3 Storage**
```typescript
// S3 configuration with proxy support
const AmazonS3Uploads = new FileUploadClass({
    name: 'AmazonS3:Uploads',
    
    async get(file, req, res) {
        const forcedDownload = forceDownload(req);
        const fileUrl = await this.store.getRedirectURL(file, forcedDownload);
        
        if (!fileUrl || !file.store) {
            res.end();
            return;
        }
        
        const storeType = file.store.split(':').pop();
        
        // Proxy through Rocket.Chat server if configured
        if (settings.get(`FileUpload_S3_Proxy_${storeType}`)) {
            const request = /^https:/.test(fileUrl) ? https : http;
            FileUpload.proxyFile(file.name || '', fileUrl, forcedDownload, request, req, res);
            return;
        }
        
        // Direct redirect to S3 URL
        FileUpload.redirectToFile(fileUrl, req, res);
    },
    
    async copy(file, out) {
        const fileUrl = await this.store.getRedirectURL(file);
        if (!fileUrl) {
            out.end();
            return;
        }
        
        const request = /^https:/.test(fileUrl) ? https : http;
        return new Promise((resolve) => {
            request.get(fileUrl, (fileRes) => fileRes.pipe(out).on('finish', () => resolve()));
        });
    }
});
```

---

## 📄 **File Processing and Message Integration**

### **1. File-to-Message Conversion**

#### **Parse Files into Message Attachments**
```typescript
export const parseFileIntoMessageAttachments = async (
    file: Partial<IUpload>,
    roomId: string,
    user: IUser,
): Promise<FilesAndAttachments> => {
    validateFileRequiredFields(file);
    
    // Update file as complete
    await Uploads.updateFileComplete(file._id, user._id, omit(file, '_id'));
    
    const fileUrl = FileUpload.getPath(`${file._id}/${encodeURI(file.name || '')}`);
    const attachments: MessageAttachment[] = [];
    
    const files = [{
        _id: file._id,
        name: file.name || '',
        type: file.type || 'file',
        size: file.size || 0,
        format: file.identify?.format || '',
    }];
    
    // Image-specific processing
    if (/^image\/.+/.test(file.type as string)) {
        const attachment: FileAttachmentProps = {
            title: file.name,
            type: 'file',
            description: file?.description,
            title_link: fileUrl,
            title_link_download: true,
            image_url: fileUrl,
            image_type: file.type as string,
            image_size: file.size,
        };
        
        // Add image dimensions if available
        if (file.identify?.size) {
            attachment.image_dimensions = file.identify.size;
        }
        
        try {
            // Generate image preview
            attachment.image_preview = await FileUpload.resizeImagePreview(file);
            
            // Create thumbnail
            const thumbResult = await FileUpload.createImageThumbnail(file);
            if (thumbResult) {
                const { data: thumbBuffer, width, height, thumbFileType, thumbFileName, originalFileId } = thumbResult;
                
                const thumbnail = await FileUpload.uploadImageThumbnail({
                    thumbFileName,
                    thumbFileType,
                    originalFileId,
                }, thumbBuffer, roomId, user._id);
                
                const thumbUrl = FileUpload.getPath(`${thumbnail._id}/${encodeURI(file.name || '')}`);
                attachment.image_url = thumbUrl;
                attachment.image_type = thumbnail.type;
                attachment.image_dimensions = { width, height };
                
                files.push({
                    _id: thumbnail._id,
                    name: thumbnail.name || '',
                    type: thumbnail.type || 'file',
                    size: thumbnail.size || 0,
                    format: thumbnail.identify?.format || '',
                });
            }
        } catch (e) {
            SystemLogger.error('Image processing failed:', e);
        }
        
        attachments.push(attachment);
    }
    
    // Audio file processing
    else if (/^audio\/.+/.test(file.type as string)) {
        const attachment: FileAttachmentProps = {
            title: file.name,
            type: 'file',
            description: file?.description,
            title_link: fileUrl,
            title_link_download: true,
            audio_url: fileUrl,
            audio_type: file.type as string,
            audio_size: file.size,
        };
        
        attachments.push(attachment);
    }
    
    // Video file processing
    else if (/^video\/.+/.test(file.type as string)) {
        const attachment: FileAttachmentProps = {
            title: file.name,
            type: 'file',
            description: file?.description,
            title_link: fileUrl,
            title_link_download: true,
            video_url: fileUrl,
            video_type: file.type as string,
            video_size: file.size,
        };
        
        attachments.push(attachment);
    }
    
    // Generic file attachment
    else {
        const attachment: FileAttachmentProps = {
            title: file.name,
            type: 'file',
            description: file?.description,
            title_link: fileUrl,
            title_link_download: true,
        };
        
        attachments.push(attachment);
    }
    
    return { files, attachments };
};
```

### **2. Image Processing and Thumbnails**

#### **Thumbnail Generation with Sharp**
```typescript
async createImageThumbnail(file: IUpload): Promise<{
    data: Buffer;
    width: number;
    height: number;
    thumbFileType: string;
    thumbFileName: string;
    originalFileId: string;
} | null> {
    if (!settings.get('FileUpload_Enable_Image_Thumbnails')) {
        return null;
    }
    
    try {
        const fileBuffer = await this.getFileBuffer(file);
        const maxDimension = settings.get('FileUpload_Thumbnail_MaxSize') || 150;
        
        const image = sharp(fileBuffer);
        const metadata = await image.metadata();
        
        // Calculate thumbnail dimensions maintaining aspect ratio
        let { width = 0, height = 0 } = metadata;
        
        if (width > maxDimension || height > maxDimension) {
            if (width > height) {
                height = Math.round((height * maxDimension) / width);
                width = maxDimension;
            } else {
                width = Math.round((width * maxDimension) / height);
                height = maxDimension;
            }
        }
        
        // Generate thumbnail
        const thumbBuffer = await image
            .resize(width, height, {
                fit: 'inside',
                withoutEnlargement: true
            })
            .jpeg({ quality: 80 })
            .toBuffer();
        
        return {
            data: thumbBuffer,
            width,
            height,
            thumbFileType: 'image/jpeg',
            thumbFileName: `thumb_${file.name}`,
            originalFileId: file._id
        };
    } catch (error) {
        SystemLogger.error('Thumbnail generation failed:', error);
        return null;
    }
}
```

---

## 🔒 **Security and Access Control**

### **1. File Access Validation**

#### **Request Authorization**
```typescript
async requestCanAccessFiles(req: http.IncomingMessage, file?: IUpload): Promise<boolean> {
    // Extract user from request
    let user = null;
    
    // Try JWT token first
    const token = req.headers['x-auth-token'] || req.headers.authorization?.replace('Bearer ', '');
    if (token && isValidJWT(token)) {
        const decodedToken = decodeJWT(token);
        user = await Users.findOneById(decodedToken.userId);
    }
    
    // Try cookie authentication
    if (!user) {
        const cookies = cookie.parse(req.headers.cookie || '');
        const loginToken = cookies['meteor_login_token'];
        
        if (loginToken) {
            const hashedToken = hashLoginToken(loginToken);
            user = await Users.findOneByLoginToken(hashedToken);
        }
    }
    
    // Check if file access is allowed
    if (file) {
        // File-specific access control
        const room = await Rooms.findOneById(file.rid);
        if (!room) {
            return false;
        }
        
        // Check room access permissions
        return canAccessRoomAsync(room, user, file);
    }
    
    // General file access (for user data files, etc.)
    return !!user;
}
```

### **2. Secure File Serving**

#### **HTTP Request Handler with Security Headers**
```typescript
WebApp.connectHandlers.use(FileUpload.getPath(), async (req, res, next) => {
    const match = /^\/([^\/]+)\/(.*)/.exec(req.url || '');
    
    if (match?.[1]) {
        const file = await Uploads.findOneById(match[1]);
        
        if (file) {
            // Validate access permissions
            if (!(await FileUpload.requestCanAccessFiles(req, file))) {
                res.writeHead(403);
                res.end();
                return;
            }
            
            // Set security headers
            res.setHeader('Content-Security-Policy', "default-src 'none'");
            res.setHeader('Cache-Control', 'max-age=31536000');
            res.setHeader('X-Content-Type-Options', 'nosniff');
            
            // Serve file through appropriate handler
            await FileUpload.get(file, req, res, next);
            return;
        }
    }
    
    // File not found
    res.writeHead(404);
    res.end();
});
```

---

## ⚡ **Performance Features**

### **1. HTTP Range Request Support**

#### **Streaming Large Files**
```typescript
export const getFileRange = (req: http.IncomingMessage, file: IUpload) => {
    const range = req.headers.range;
    
    if (!range) {
        return null;
    }
    
    const parts = range.replace(/bytes=/, '').split('-');
    const start = parseInt(parts[0], 10);
    const end = parts[1] ? parseInt(parts[1], 10) : file.size - 1;
    
    if (start >= file.size || end >= file.size) {
        return null;
    }
    
    return { start, end };
};

export const setRangeHeaders = (res: http.ServerResponse, range: {start: number, end: number}, fileSize: number) => {
    res.setHeader('Content-Range', `bytes ${range.start}-${range.end}/${fileSize}`);
    res.setHeader('Accept-Ranges', 'bytes');
    res.setHeader('Content-Length', range.end - range.start + 1);
    res.statusCode = 206; // Partial Content
};
```

### **2. Caching and Optimization**

#### **Browser Caching Strategy**
```typescript
const CACHE_SETTINGS = {
    // Long-term caching for immutable files
    immutableFiles: {
        'Cache-Control': 'public, max-age=31536000, immutable',
        'Expires': new Date(Date.now() + 31536000000).toUTCString()
    },
    
    // Short-term caching for user content
    userContent: {
        'Cache-Control': 'private, max-age=3600',
        'Expires': new Date(Date.now() + 3600000).toUTCString()
    },
    
    // No caching for sensitive files
    sensitive: {
        'Cache-Control': 'no-cache, no-store, must-revalidate',
        'Pragma': 'no-cache',
        'Expires': '0'
    }
};
```

---

## 🔧 **Configuration and Settings**

### **1. Upload Settings**

#### **Core Configuration Options**
```javascript
const UPLOAD_SETTINGS = {
    // General file upload settings
    'FileUpload_Enabled': true,
    'FileUpload_Enabled_Direct': true,
    'FileUpload_MaxFileSize': 104857600, // 100MB
    
    // Media type restrictions
    'FileUpload_MediaTypeWhiteList': 'image/*,audio/*,video/*,application/pdf',
    'FileUpload_MediaTypeBlackList': 'application/x-executable',
    
    // Image processing
    'FileUpload_Enable_Image_Thumbnails': true,
    'FileUpload_Thumbnail_MaxSize': 150,
    'FileUpload_Resize_Images': true,
    'FileUpload_Image_MaxWidth': 1920,
    'FileUpload_Image_MaxHeight': 1080,
    
    // Storage backend selection
    'FileUpload_Storage_Type': 'GridFS', // GridFS, AmazonS3, GoogleStorage, FileSystem, Webdav
    
    // S3 configuration
    'FileUpload_S3_Bucket': 'rocket-chat-files',
    'FileUpload_S3_AWSAccessKeyId': '',
    'FileUpload_S3_AWSSecretAccessKey': '',
    'FileUpload_S3_Region': 'us-east-1',
    'FileUpload_S3_Proxy_Uploads': false,
    
    // Google Cloud Storage configuration
    'FileUpload_GoogleStorage_Bucket': '',
    'FileUpload_GoogleStorage_Project': '',
    'FileUpload_GoogleStorage_ServiceAccount': '',
    
    // WebDAV configuration
    'FileUpload_Webdav_Server_URL': '',
    'FileUpload_Webdav_Username': '',
    'FileUpload_Webdav_Password': '',
    
    // File system configuration
    'FileUpload_FileSystemPath': './uploads',
    
    // Security settings
    'FileUpload_ProtectFiles': true,
    'FileUpload_Enable_SVG': false,
};
```

### **2. Dynamic Storage Configuration**

#### **Storage Backend Selection Logic**
```typescript
// Configure storage based on settings
const configureUploadsStore = (store: string, name: string, options: any) => {
    const type = name.split(':').pop();
    
    // Apply size restrictions based on file type
    const sizeRestrictions = {
        'Uploads': {
            maxSize: settings.get('FileUpload_MaxFileSize'),
            imageMaxSize: settings.get('FileUpload_MaxFileSize_Image'),
            videoMaxSize: settings.get('FileUpload_MaxFileSize_Video'),
            audioMaxSize: settings.get('FileUpload_MaxFileSize_Audio')
        },
        'Avatars': {
            maxSize: settings.get('FileUpload_Avatar_MaxFileSize')
        },
        'UserDataFiles': {
            maxSize: settings.get('FileUpload_UserData_MaxFileSize')
        }
    };
    
    const restrictions = sizeRestrictions[type] || sizeRestrictions['Uploads'];
    
    // Apply content type restrictions
    if (settings.get('FileUpload_ProtectFiles')) {
        options.filter = new UploadFS.Filter({
            onCheck: (file: IUpload) => {
                // File type validation
                if (type === 'Avatars') {
                    return FileUpload.validateAvatarUpload(file);
                } else {
                    return FileUpload.validateFileUpload(file);
                }
            },
            maxSize: restrictions.maxSize
        });
    }
    
    return new FileUploadClass(options);
};
```

---

## 🚀 **Integration Examples**

### **1. Upload a File via API**

#### **Client-Side File Upload**
```javascript
// Upload file from client
const uploadFile = async (file, roomId) => {
    const formData = new FormData();
    formData.append('file', file);
    formData.append('roomId', roomId);
    
    const response = await fetch('/file-upload', {
        method: 'POST',
        headers: {
            'X-Auth-Token': Meteor._localStorage.getItem('Meteor.loginToken'),
            'X-User-Id': Meteor.userId()
        },
        body: formData
    });
    
    if (response.ok) {
        const result = await response.json();
        
        // Send file as message
        await Meteor.call('sendFileMessage', {
            file: result.file,
            roomId: roomId
        });
    }
};
```

### **2. Custom Storage Backend**

#### **Implement Custom Storage Provider**
```typescript
class CustomStorageUploads extends FileUploadClass {
    constructor() {
        super({
            name: 'CustomStorage:Uploads',
            get: async (file, req, res) => {
                // Custom file retrieval logic
                const fileStream = await this.getFileStream(file);
                fileStream.pipe(res);
            },
            copy: async (file, out) => {
                // Custom file copy logic
                const fileStream = await this.getFileStream(file);
                fileStream.pipe(out);
            }
        });
    }
    
    private async getFileStream(file: IUpload) {
        // Implement custom storage retrieval
        return fs.createReadStream(`/custom/storage/${file._id}`);
    }
}
```

---

## 🔍 **Troubleshooting**

### **1. Common Upload Issues**

#### **File Size Limit Errors**
```bash
# Check current file size limits
meteor mongo
db.settings.findOne({_id: 'FileUpload_MaxFileSize'});

# Update file size limit (in bytes)
db.settings.update(
    {_id: 'FileUpload_MaxFileSize'}, 
    {$set: {value: 209715200}} // 200MB
);
```

#### **Storage Backend Issues**
```bash
# Check storage configuration
db.settings.find({_id: /FileUpload_.*Storage/});

# Test S3 connectivity
meteor shell
> const AWS = require('aws-sdk');
> const s3 = new AWS.S3({region: 'us-east-1'});
> s3.listBuckets().promise();
```

### **2. Performance Debugging**

#### **Monitor Upload Performance**
```javascript
// Upload timing monitoring
const uploadMetrics = {
    totalUploads: 0,
    totalSize: 0,
    averageTime: 0,
    
    track(size, duration) {
        this.totalUploads++;
        this.totalSize += size;
        this.averageTime = (this.averageTime + duration) / 2;
    }
};

// Log slow uploads
const SLOW_UPLOAD_THRESHOLD = 5000; // 5 seconds
if (uploadDuration > SLOW_UPLOAD_THRESHOLD) {
    SystemLogger.warn('Slow upload detected', {
        fileId: file._id,
        size: file.size,
        duration: uploadDuration,
        storageType: file.store
    });
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Progressive Upload**: Chunked upload for large files
- **Virus Scanning**: Integrated malware detection
- **Content Analysis**: AI-powered content classification
- **CDN Integration**: Global content distribution

### **2. Performance Improvements**
- **Upload Acceleration**: Multi-part concurrent uploads
- **Smart Compression**: Automatic file optimization
- **Edge Caching**: Geographic file distribution
- **Background Processing**: Async thumbnail generation

### **3. Enterprise Features**
- **Data Loss Prevention**: Content inspection and blocking
- **Compliance**: GDPR, HIPAA file handling
- **Audit Trail**: Comprehensive file access logging
- **Retention Policies**: Automatic file lifecycle management

---

*The File Upload module provides enterprise-grade file handling capabilities with robust security, multiple storage backends, and comprehensive processing features to support all file sharing needs within Rocket.Chat.*