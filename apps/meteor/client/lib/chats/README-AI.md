# 💬 Rocket.Chat Chat Library Architecture

## Overview
The `lib/chats/` directory is the **brain behind Rocket.Chat's messaging functionality**. This is where all the chat logic lives - message processing, sending flows, upload handling, and chat utilities. Think of this as the "engine room" that powers all the messaging features you see in the UI.

---

## 🎯 **Core Purpose & Responsibilities**

### **Primary Functions:**
1. **Message Processing** - Handle message creation, validation, and sending
2. **File Upload Management** - Process file uploads and attachments
3. **Chat Flows** - Orchestrate complex chat interactions
4. **Message Utilities** - Helper functions for message handling
5. **Upload Handling** - File upload, progress tracking, validation
6. **Message Validation** - Check permissions, content, size limits
7. **Real-time Integration** - Connect with server-side messaging

---

## 🏗️ **Directory Structure & Architecture**

```
lib/chats/
├── flows/               # Message processing flows
│   ├── sendMessage.ts   # Main message sending flow
│   ├── editMessage.ts   # Message editing flow
│   ├── deleteMessage.ts # Message deletion flow
│   └── uploadFiles.ts   # File upload flow
├── uploads/             # File upload handling
│   ├── uploadFiles.ts   # Upload processing
│   ├── validateFile.ts  # File validation
│   └── progress.ts      # Upload progress tracking
├── utils/               # Chat utilities
│   ├── messageUtils.ts  # Message helper functions
│   ├── roomUtils.ts     # Room helper functions
│   └── validation.ts    # Input validation
└── types/               # TypeScript definitions
```

---

## 🔄 **Message Processing Architecture**

### **Message Flow Architecture:**

```mermaid
graph TD
    A[User Input] --> B[Message Validation]
    B --> C[Content Processing]
    C --> D[E2E Encryption]
    D --> E[Server Communication]
    E --> F[Real-time Broadcast]
    F --> G[UI Update]
    
    B --> H[Permission Check]
    B --> I[Content Validation]
    B --> J[Size Check]
    
    C --> K[Text Processing]
    C --> L[File Processing]
    C --> M[Mention Processing]
    
    D --> N[Encrypt Content]
    D --> O[Add Key ID]
    
    E --> P[DDP Method Call]
    E --> Q[Error Handling]
    
    F --> R[Streamer Broadcast]
    F --> S[Push Notifications]
```

### **Message Sending Flow:**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Composer as 📝 Composer
    participant Flow as 🔄 Send Flow
    participant Validation as ✅ Validation
    participant E2E as 🔐 E2E
    participant Server as 🖥️ Server
    participant Streamer as 📡 Streamer
    
    User->>Composer: Type message
    Composer->>Flow: Process message
    Flow->>Validation: Validate input
    Validation->>Validation: Check permissions
    Validation->>Validation: Validate content
    Validation-->>Flow: Validation result
    
    alt Validation Passed
        Flow->>E2E: Check encryption
        E2E->>E2E: Encrypt if enabled
        E2E-->>Flow: Processed message
        Flow->>Server: Send via DDP
        Server->>Server: Process message
        Server->>Streamer: Broadcast
        Streamer->>Streamer: Distribute to clients
        Flow-->>Composer: Success
    else Validation Failed
        Flow-->>Composer: Error message
    end
```

---

## 🎯 **Key Components & Their Roles**

### **1. Message Flows (`flows/`)**
**Purpose:** Orchestrate complex message processing operations.

#### **Send Message Flow (`flows/sendMessage.ts`)**
**How it Works:**
1. **Input Validation** - Check message format, permissions, size
2. **Content Processing** - Handle text, files, mentions, emojis
3. **E2E Encryption** - Encrypt message if enabled
4. **Server Communication** - Send via DDP method
5. **Error Handling** - Handle failures gracefully
6. **Success Feedback** - Update UI with results

**Key Features:**
- **Permission Validation** - Check if user can send messages
- **Content Sanitization** - Clean and validate message content
- **File Integration** - Handle file attachments
- **E2E Support** - Encrypt messages when enabled
- **Error Recovery** - Retry failed sends

**File References:**
- `flows/sendMessage.ts` - Main sending flow
- `flows/editMessage.ts` - Message editing
- `flows/deleteMessage.ts` - Message deletion
- `flows/reactToMessage.ts` - Message reactions

#### **Edit Message Flow (`flows/editMessage.ts`)**
**How it Works:**
1. **Permission Check** - Verify user can edit this message
2. **Content Validation** - Validate new message content
3. **History Tracking** - Store edit history
4. **Server Update** - Send edit to server
5. **UI Update** - Update message display

**Key Features:**
- **Edit Permissions** - Check time limits and permissions
- **History Preservation** - Keep edit history
- **Real-time Update** - Update for all users
- **Conflict Resolution** - Handle simultaneous edits

#### **Delete Message Flow (`flows/deleteMessage.ts`)**
**How it Works:**
1. **Permission Check** - Verify user can delete message
2. **Confirmation** - Get user confirmation
3. **Server Request** - Send delete to server
4. **UI Update** - Remove from display
5. **Notification** - Notify other users

**Key Features:**
- **Delete Permissions** - Check user permissions
- **Soft Delete** - Mark as deleted rather than remove
- **Real-time Update** - Update for all users
- **Audit Trail** - Track deletion history

### **2. File Upload Handling (`uploads/`)**
**Purpose:** Manage file uploads, validation, and processing.

#### **Upload Flow (`uploads/uploadFiles.ts`)**
**How it Works:**
1. **File Selection** - Handle file picker or drag & drop
2. **Validation** - Check file type, size, permissions
3. **Progress Tracking** - Show upload progress
4. **Server Upload** - Upload to server/storage
5. **Message Creation** - Create message with file attachment
6. **UI Update** - Show file in message

**Key Features:**
- **Multiple File Support** - Handle multiple files at once
- **Progress Tracking** - Real-time upload progress
- **File Validation** - Type, size, security checks
- **Storage Integration** - Support multiple storage providers
- **Error Handling** - Handle upload failures

**File References:**
- `uploads/uploadFiles.ts` - Main upload processing
- `uploads/validateFile.ts` - File validation
- `uploads/progress.ts` - Progress tracking
- `uploads/preview.ts` - File preview generation

#### **File Validation (`uploads/validateFile.ts`)**
**How it Works:**
1. **Type Check** - Verify allowed file types
2. **Size Check** - Validate file size limits
3. **Security Scan** - Check for malicious content
4. **Permission Check** - Verify upload permissions
5. **Format Validation** - Ensure proper file format

**Key Features:**
- **Type Restrictions** - Allow only specific file types
- **Size Limits** - Enforce maximum file sizes
- **Security Checks** - Scan for malware/viruses
- **Format Validation** - Ensure proper file structure

### **3. Chat Utilities (`utils/`)**
**Purpose:** Provide helper functions for chat operations.

#### **Message Utilities (`utils/messageUtils.ts`)**
**Key Functions:**
- **Message Formatting** - Format messages for display
- **Mention Processing** - Handle user mentions
- **Emoji Processing** - Convert emoji codes
- **Link Detection** - Auto-detect and format links
- **Content Parsing** - Parse markdown and formatting

**How it Works:**
1. **Content Analysis** - Parse message content
2. **Format Application** - Apply formatting rules
3. **Link Processing** - Detect and format URLs
4. **Mention Handling** - Process user mentions
5. **Emoji Conversion** - Convert emoji codes to icons

**File References:**
- `utils/messageUtils.ts` - Message processing utilities
- `utils/roomUtils.ts` - Room helper functions
- `utils/validation.ts` - Input validation
- `utils/formatting.ts` - Text formatting

#### **Room Utilities (`utils/roomUtils.ts`)**
**Key Functions:**
- **Room Information** - Get room details and metadata
- **Member Management** - Handle room member operations
- **Permission Checks** - Verify room permissions
- **Room Actions** - Join, leave, create rooms

**How it Works:**
1. **Room Data Access** - Get room information
2. **Member Operations** - Handle member management
3. **Permission Validation** - Check user permissions
4. **Action Execution** - Perform room actions

---

## 🔄 **Real-time Integration**

### **Message Broadcasting:**

```mermaid
sequenceDiagram
    participant Chat as 💬 Chat Library
    participant Server as 🖥️ Server
    participant Streamer as 📡 Streamer
    participant Clients as 👥 Connected Clients
    
    Chat->>Server: Send message via DDP
    Server->>Server: Process and store message
    Server->>Streamer: Broadcast message
    Streamer->>Streamer: Process for all subscribers
    Streamer->>Clients: Send real-time update
    Clients->>Clients: Update message list
    Clients->>Clients: Show notification
    Clients->>Clients: Play sound if enabled
```

### **File Upload Integration:**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Upload as 📁 Upload Handler
    participant Storage as 💾 Storage
    participant Server as 🖥️ Server
    participant Message as 💬 Message System
    
    User->>Upload: Select file
    Upload->>Upload: Validate file
    Upload->>Storage: Upload file
    Storage->>Storage: Store file
    Storage-->>Upload: File URL
    Upload->>Server: Create file record
    Server->>Server: Store file metadata
    Upload->>Message: Create message with file
    Message->>Message: Send file message
```

---

## 🔧 **Performance Optimizations**

### **1. Message Processing**
- **Batch Processing** - Group multiple operations
- **Lazy Loading** - Load content on demand
- **Caching** - Cache frequently accessed data
- **Debouncing** - Limit rapid operations

### **2. File Upload**
- **Chunked Uploads** - Split large files
- **Progress Tracking** - Real-time progress updates
- **Parallel Uploads** - Upload multiple files simultaneously
- **Resume Support** - Resume failed uploads

### **3. Memory Management**
- **Message Cleanup** - Remove old messages from memory
- **File Cleanup** - Clean up temporary files
- **Cache Management** - Manage cache size
- **Garbage Collection** - Clean up unused resources

---

## 🚀 **Integration Points**

### **1. With Room Views**
- **Message Display** - Provide processed messages to UI
- **Real-time Updates** - Update UI with new messages
- **User Interactions** - Handle user actions from UI
- **State Management** - Manage chat state

### **2. With Authentication**
- **Permission Checks** - Verify user permissions
- **User Context** - Get current user information
- **Role-based Features** - Enable/disable based on roles

### **3. With Settings**
- **Feature Toggles** - Enable/disable chat features
- **Upload Limits** - Apply file size limits
- **Message Limits** - Apply message length limits
- **Security Settings** - Apply security restrictions

### **4. With E2E Encryption**
- **Message Encryption** - Encrypt message content
- **File Encryption** - Encrypt file attachments
- **Key Management** - Handle encryption keys
- **Decryption** - Decrypt received messages

---

## 🎯 **Key Design Principles**

### **1. Separation of Concerns**
- **Business Logic** - Keep logic separate from UI
- **Data Processing** - Handle data transformation
- **Error Handling** - Centralized error management
- **Validation** - Consistent validation rules

### **2. Real-time First**
- **Instant Feedback** - Immediate user feedback
- **Live Updates** - Real-time message updates
- **Connection Management** - Handle connection issues
- **Offline Support** - Queue messages when offline

### **3. Performance Focused**
- **Efficient Processing** - Optimize message handling
- **Memory Management** - Minimize memory usage
- **Caching Strategy** - Cache frequently used data
- **Lazy Loading** - Load content on demand

### **4. Extensible Architecture**
- **Plugin Support** - Easy to extend functionality
- **Custom Flows** - Support custom message flows
- **Hook System** - Allow custom processing
- **API Integration** - Clean integration points

---

## 🔧 **Implementation Guidelines**

### **1. Flow Development**
- **Single Responsibility** - Each flow has one clear purpose
- **Error Handling** - Comprehensive error management
- **Validation** - Input validation at each step
- **Logging** - Detailed logging for debugging

### **2. File Upload**
- **Security First** - Validate all file inputs
- **Progress Tracking** - Real-time progress updates
- **Error Recovery** - Handle upload failures
- **Storage Integration** - Support multiple providers

### **3. Message Processing**
- **Content Validation** - Validate message content
- **Permission Checks** - Verify user permissions
- **Real-time Updates** - Update UI immediately
- **Conflict Resolution** - Handle simultaneous actions

### **4. Testing Strategy**
- **Unit Tests** - Test individual functions
- **Integration Tests** - Test flow interactions
- **Real-time Tests** - Test live message updates
- **Performance Tests** - Test with large message volumes

---

## 📊 **Error Handling & Recovery**

### **1. Message Sending Errors**
- **Network Failures** - Retry with exponential backoff
- **Permission Errors** - Show appropriate error messages
- **Validation Errors** - Highlight invalid content
- **Server Errors** - Queue for retry

### **2. File Upload Errors**
- **File Too Large** - Show size limit message
- **Invalid Type** - Show allowed types
- **Upload Failed** - Retry with progress
- **Storage Full** - Show storage error

### **3. Real-time Errors**
- **Connection Lost** - Show offline indicator
- **Message Failed** - Mark as failed, allow retry
- **Sync Errors** - Resync with server
- **Permission Changes** - Update UI accordingly

This chat library architecture ensures reliable, performant, and user-friendly messaging functionality while maintaining clean code organization and excellent error handling. 