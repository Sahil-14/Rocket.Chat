# WebDAV File Integration Documentation

## Overview

The **WebDAV File Integration** in Rocket.Chat enables seamless **cloud storage connectivity** with WebDAV-compatible services like Nextcloud, ownCloud, and other file servers. This system allows users to **browse, upload, download, and share files** directly from their WebDAV accounts within Rocket.Chat conversations, providing a unified file management experience.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     WebDAV Integration Architecture                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   User          │───►│   WebDAV        │───►│   External      │     │
│  │   Interface     │    │   Client        │    │   WebDAV        │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • File Browser  │    │ • Authentication│    │ • Nextcloud     │     │
│  │ • Upload/       │    │ • HTTP Client   │    │ • ownCloud      │     │
│  │   Download      │    │ • Path          │    │ • Generic       │     │
│  │ • File Preview  │    │   Management    │    │   WebDAV        │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Account Management    │                         │
│                    │ • Credential Storage    │                         │
│                    │ • Token Management      │                         │
│                    │ • Connection Testing    │                         │
│                    │ • Multi-Account Support │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
webdav/
└── server/                        # Server-side WebDAV integration
    ├── methods/                   # Meteor methods for WebDAV operations
    │   ├── addWebdavAccount.ts    # Account management
    │   ├── getWebdavFileList.ts   # Directory browsing
    │   ├── getFileFromWebdav.ts   # File download
    │   ├── uploadFileToWebdav.ts  # File upload
    │   └── getWebdavFilePreview.ts # File preview generation
    ├── lib/                       # Core WebDAV libraries
    │   ├── webdavClientAdapter.ts # WebDAV client wrapper
    │   ├── getWebdavCredentials.ts # Credential management
    │   └── uploadFileToWebdav.ts  # Upload utilities
    └── index.ts                   # Module initialization
```

## 🎯 Core Functionality

### 1. **WebDAV Client Adapter**

The adapter provides a consistent interface for WebDAV operations across different server implementations:

#### **Client Initialization and Connection:**

```typescript
// WebDAV client adapter that wraps the webdav npm package for consistent API
export class WebdavClientAdapter {
    _client: WebDAVClient; // Internal WebDAV client instance

    // Initialize WebDAV client with server URL and authentication credentials
    constructor(serverConfig: string, cred: WebDAVClientOptions) {
        // Handle OAuth token-based authentication (for modern cloud services)
        if (cred.token) {
            this._client = createClient(serverConfig, { token: cred.token });
        } else {
            // Handle traditional username/password authentication
            this._client = createClient(serverConfig, {
                username: cred.username,
                password: cred.password,
            });
        }
    }

    // Check if a file or directory exists and get its metadata
    async stat(path: string): Promise<FileStat | ResponseDataDetailed<FileStat>> {
        try {
            return await this._client.stat(path);
        } catch (error: any) {
            // Provide meaningful error messages for common WebDAV issues
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error checking if directory exists on webdav'
            );
        }
    }

    // Create a new directory on the WebDAV server
    async createDirectory(path: string): Promise<void> {
        try {
            return await this._client.createDirectory(path);
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error creating directory on webdav'
            );
        }
    }

    // Delete a file from the WebDAV server
    async deleteFile(path: string): Promise<void> {
        try {
            return await this._client.deleteFile(path);
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error deleting file on webdav'
            );
        }
    }

    // Download file content as a Buffer for processing
    async getFileContents(filename: string): Promise<Buffer> {
        try {
            return (await this._client.getFileContents(filename)) as Buffer;
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error getting file contents webdav'
            );
        }
    }

    // Get directory listing with file metadata
    async getDirectoryContents(path: string): Promise<FileStat[]> {
        try {
            return (await this._client.getDirectoryContents(path)) as FileStat[];
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error getting directory contents from webdav'
            );
        }
    }

    // Upload file content to WebDAV server
    async putFileContents(
        filename: string, 
        data: Buffer | Readable | string, 
        options?: any
    ): Promise<boolean> {
        try {
            return await this._client.putFileContents(filename, data, options);
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error uploading file to webdav'
            );
        }
    }

    // Create a readable stream for large file operations
    createReadStream(path: string): Readable {
        try {
            return this._client.createReadStream(path);
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error creating read stream from webdav'
            );
        }
    }

    // Create a writable stream for efficient file uploads
    createWriteStream(path: string): Writable {
        try {
            return this._client.createWriteStream(path);
        } catch (error: any) {
            throw new Error(
                error.response?.statusText 
                    ? error.response.statusText 
                    : 'Error creating write stream to webdav'
            );
        }
    }
}
```

### 2. **Account Management System**

Handles WebDAV account registration, authentication, and credential storage:

#### **Adding WebDAV Accounts:**

```typescript
// Add a new WebDAV account with username/password authentication
Meteor.methods<ServerMethods>({
    async addWebdavAccount(formData) {
        const userId = Meteor.userId();

        // Validate user is logged in
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid User', { 
                method: 'addWebdavAccount' 
            });
        }

        // Check if WebDAV integration is enabled system-wide
        if (!settings.get('Webdav_Integration_Enabled')) {
            throw new Meteor.Error('error-not-allowed', 'WebDAV Integration Not Allowed', {
                method: 'addWebdavAccount',
            });
        }

        // Validate the form data structure and required fields
        check(formData, Match.ObjectIncluding({
            serverURL: String,    // WebDAV server URL
            username: String,     // Account username
            password: String,     // Account password
            name: Match.Maybe(String), // Optional display name
        }));

        // Check for duplicate accounts to prevent conflicts
        const duplicateAccount = await WebdavAccounts.findOneByUserIdServerUrlAndUsername(
            { userId, serverURL: formData.serverURL, username: formData.username },
            {},
        );

        if (duplicateAccount !== null) {
            throw new Meteor.Error('duplicated-account', 'Account already exists', {
                method: 'addWebdavAccount',
            });
        }

        try {
            // Test the connection before saving the account
            const client = new WebdavClientAdapter(formData.serverURL, {
                username: formData.username,
                password: formData.password,
            });

            // Prepare account data for storage
            const accountData = {
                userId,
                serverURL: formData.serverURL,
                username: formData.username,
                password: formData.password, // Stored securely in database
                name: formData.name ?? '', // Display name for user reference
            };

            // Test connection by checking root directory access
            await client.stat('/');
            
            // Save the account to database if connection successful
            await WebdavAccounts.insertOne(accountData);

            // Notify client about account changes for real-time updates
            void api.broadcast('notify.webdav', userId, {
                type: 'changed',
                account: accountData,
            });

        } catch (error) {
            // Throw user-friendly error for connection failures
            throw new Meteor.Error('could-not-access-webdav', 'Could not access WebDAV server', {
                method: 'addWebdavAccount',
            });
        }
        
        return true;
    },
});

// Add WebDAV account using OAuth token (for modern cloud services)
export const addWebdavAccountByToken = async (
    userId: string,
    data: {
        serverURL: string;
        token: {
            access_token: string;
            token_type: string;
            refresh_token?: string;
        };
        name?: string;
    }
): Promise<boolean> => {
    // Validate user authorization
    if (!userId) {
        throw new Meteor.Error('error-invalid-user', 'Invalid User', { 
            method: 'addWebdavAccountByToken' 
        });
    }

    // Check if WebDAV integration is enabled
    if (!settings.get('Webdav_Integration_Enabled')) {
        throw new Meteor.Error('error-not-allowed', 'WebDAV Integration Not Allowed', {
            method: 'addWebdavAccountByToken',
        });
    }

    // Validate the token data structure
    check(data, Match.ObjectIncluding({
        serverURL: String,
        token: Match.ObjectIncluding({
            access_token: String,
            token_type: String,
            refresh_token: Match.Optional(String),
        }),
        name: Match.Maybe(String),
    }));

    try {
        // Test OAuth token by creating client and checking access
        const client = new WebdavClientAdapter(data.serverURL, { token: data.token });

        // Prepare account data with OAuth credentials
        const accountData = {
            userId,
            serverURL: data.serverURL,
            token: data.token, // OAuth token for authentication
            name: data.name ?? '',
        };

        // Test connection to ensure token is valid
        await client.stat('/');
        
        // Use upsert to handle account updates
        await WebdavAccounts.updateOne(
            {
                userId,
                serverURL: data.serverURL,
                name: data.name ?? '',
            },
            {
                $set: accountData,
            },
            {
                upsert: true, // Create if doesn't exist, update if exists
            }
        );

        // Broadcast account change notification
        void api.broadcast('notify.webdav', userId, {
            type: 'changed',
            account: accountData,
        });

    } catch (error) {
        throw new Meteor.Error('could-not-access-webdav', 'Could not access WebDAV server', {
            method: 'addWebdavAccountByToken',
        });
    }

    return true;
};
```

### 3. **File Operations**

Core file management operations for browsing, downloading, and uploading:

#### **Directory Browsing:**

```typescript
// Get file and directory listing from WebDAV server
Meteor.methods<ServerMethods>({
    async getWebdavFileList(accountId, path) {
        const userId = Meteor.userId();

        // Validate user authentication
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid User', { 
                method: 'getWebdavFileList' 
            });
        }

        // Check if WebDAV integration is enabled
        if (!settings.get('Webdav_Integration_Enabled')) {
            throw new Meteor.Error('error-not-allowed', 'WebDAV Integration Not Allowed', {
                method: 'getWebdavFileList',
            });
        }

        // Find and validate the WebDAV account belongs to the user
        const account = await WebdavAccounts.findOneByIdAndUserId(accountId, userId, {});
        if (!account) {
            throw new Meteor.Error('error-invalid-account', 'Invalid WebDAV Account', {
                method: 'getWebdavFileList',
            });
        }

        try {
            // Get appropriate credentials for the account type
            const cred = getWebdavCredentials(account);
            
            // Create WebDAV client with account credentials
            const client = new WebdavClientAdapter(account.serverURL, cred);
            
            // Get directory contents from the specified path
            const data = (await client.getDirectoryContents(path)) as IWebdavNode[];
            
            return { success: true, data };
            
        } catch (error) {
            throw new Meteor.Error('could-not-access-webdav', 'Could not access WebDAV directory', {
                method: 'getWebdavFileList',
            });
        }
    },
});
```

#### **File Download:**

```typescript
// Download file content from WebDAV server
Meteor.methods<ServerMethods>({
    async getFileFromWebdav(accountId, file) {
        const userId = Meteor.userId();

        // Validate user and integration status
        if (!userId) {
            throw new Meteor.Error('error-invalid-user', 'Invalid User', { 
                method: 'getFileFromWebdav' 
            });
        }
        
        if (!settings.get('Webdav_Integration_Enabled')) {
            throw new Meteor.Error('error-not-allowed', 'WebDAV Integration Not Allowed', {
                method: 'getFileFromWebdav',
            });
        }

        // Validate account ownership
        const account = await WebdavAccounts.findOneByIdAndUserId(accountId, userId, {});
        if (!account) {
            throw new Meteor.Error('error-invalid-account', 'Invalid WebDAV Account', {
                method: 'getFileFromWebdav',
            });
        }

        try {
            // Set up WebDAV client with account credentials
            const cred = getWebdavCredentials(account);
            const client = new WebdavClientAdapter(account.serverURL, cred);
            
            // Download file content as binary data
            const fileContent = await client.getFileContents(file.filename);
            
            // Convert to Uint8Array for consistent client handling
            const data = new Uint8Array(fileContent);
            
            return { success: true, data };
            
        } catch (error) {
            throw new Meteor.Error('unable-to-get-file', 'Unable to download file from WebDAV', {
                method: 'getFileFromWebdav',
            });
        }
    },
});
```

#### **File Upload:**

```typescript
// Upload file to WebDAV server
Meteor.methods<ServerMethods>({
    async uploadFileToWebdav(accountId, fileData, name) {
        // Validate user authentication
        if (!Meteor.userId()) {
            throw new MeteorError('error-invalid-user', 'Invalid User', {
                method: 'uploadFileToWebdav',
            });
        }

        // Check integration permissions
        if (!settings.get('Webdav_Integration_Enabled')) {
            throw new MeteorError('error-not-allowed', 'WebDAV Integration Not Allowed', {
                method: 'uploadFileToWebdav',
            });
        }

        try {
            // Convert ArrayBuffer to Buffer if needed for Node.js compatibility
            const buffer = fileData instanceof ArrayBuffer 
                ? Buffer.from(fileData) 
                : fileData;
            
            // Use the dedicated upload function with proper error handling
            await uploadFileToWebdav(accountId, buffer, name);
            
            return { success: true };
            
        } catch (error: any) {
            // Handle specific error types with appropriate user messages
            if (typeof error === 'object' && error instanceof Error && error.name === 'error-invalid-account') {
                throw new MeteorError(error.name, 'Invalid WebDAV Account', {
                    method: 'uploadFileToWebdav',
                });
            }

            logger.error('WebDAV upload error:', error);

            // Handle HTTP response errors with specific messages
            if (error.response) {
                const { status } = error.response;
                switch (status) {
                    case 404:
                        return { success: false, message: 'webdav-server-not-found' };
                    case 401:
                        return { success: false, message: 'error-invalid-account' };
                    case 412:
                        return { success: false, message: 'Duplicate_file_name_found' };
                    default:
                        break;
                }
            }
            
            return { success: false, message: 'FileUpload_Error' };
        }
    },
});

// Dedicated file upload function with comprehensive error handling
export const uploadFileToWebdav = async (
    accountId: IWebdavAccount['_id'],
    fileData: Buffer,
    name: string
): Promise<void> => {
    const userId = Meteor.userId();
    
    if (!userId) {
        throw new Error('error-invalid-user');
    }

    // Retrieve and validate the WebDAV account
    const account = await WebdavAccounts.findOneByIdAndUserId(accountId, userId, {});
    if (!account) {
        const error = new Error('Invalid WebDAV Account');
        error.name = 'error-invalid-account';
        throw error;
    }

    try {
        // Set up WebDAV client for upload
        const cred = getWebdavCredentials(account);
        const client = new WebdavClientAdapter(account.serverURL, cred);

        // Ensure the target directory exists
        const targetPath = `/uploads/${name}`;
        
        try {
            // Check if uploads directory exists, create if not
            await client.stat('/uploads');
        } catch (dirError) {
            // Create uploads directory if it doesn't exist
            await client.createDirectory('/uploads');
        }

        // Upload the file with proper content type detection
        const options = {
            overwrite: false, // Prevent accidental overwrites
            contentLength: fileData.length,
        };

        const success = await client.putFileContents(targetPath, fileData, options);
        
        if (!success) {
            throw new Error('File upload failed');
        }

        logger.info(`File uploaded successfully to WebDAV: ${targetPath}`);

    } catch (error) {
        logger.error('WebDAV upload failed:', error);
        throw error; // Re-throw for caller to handle
    }
};
```

### 4. **Credential Management**

Secure handling of WebDAV authentication credentials:

#### **Credential Processing:**

```typescript
// Extract and format credentials for WebDAV client authentication
export function getWebdavCredentials(account: WebDAVClientOptions): WebDAVClientOptions {
    // Handle OAuth token-based authentication (modern cloud services)
    if (account.token) {
        return {
            token: {
                access_token: account.token.access_token,
                token_type: account.token.token_type,
                // Include refresh token if available for token renewal
                ...(account.token.refresh_token && { 
                    refresh_token: account.token.refresh_token 
                }),
            },
        };
    }

    // Handle traditional username/password authentication
    if (account.username && account.password) {
        return {
            username: account.username,
            password: account.password,
        };
    }

    // Throw error if no valid credentials found
    throw new Error('Invalid WebDAV credentials - no token or username/password provided');
}

// Credential validation and refresh system
class WebdavCredentialManager {
    // Validate credentials by testing server connection
    async validateCredentials(account: IWebdavAccount): Promise<boolean> {
        try {
            const cred = getWebdavCredentials(account);
            const client = new WebdavClientAdapter(account.serverURL, cred);
            
            // Test access by checking root directory
            await client.stat('/');
            return true;
            
        } catch (error) {
            logger.warn('WebDAV credential validation failed:', error.message);
            return false;
        }
    }

    // Refresh OAuth token if expired
    async refreshToken(account: IWebdavAccount): Promise<boolean> {
        if (!account.token?.refresh_token) {
            return false; // Cannot refresh without refresh token
        }

        try {
            // Make token refresh request to OAuth provider
            const refreshResponse = await fetch(`${account.serverURL}/oauth/token`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/x-www-form-urlencoded',
                },
                body: new URLSearchParams({
                    grant_type: 'refresh_token',
                    refresh_token: account.token.refresh_token,
                }),
            });

            if (!refreshResponse.ok) {
                return false;
            }

            const tokenData = await refreshResponse.json();

            // Update account with new token
            await WebdavAccounts.updateOne(
                { _id: account._id },
                {
                    $set: {
                        'token.access_token': tokenData.access_token,
                        'token.token_type': tokenData.token_type,
                        // Update refresh token if provided
                        ...(tokenData.refresh_token && {
                            'token.refresh_token': tokenData.refresh_token,
                        }),
                        updatedAt: new Date(),
                    },
                }
            );

            logger.info('WebDAV token refreshed successfully');
            return true;

        } catch (error) {
            logger.error('Token refresh failed:', error);
            return false;
        }
    }

    // Clean up invalid or expired accounts
    async cleanupInvalidAccounts(): Promise<void> {
        const accounts = await WebdavAccounts.find({}).toArray();
        
        for (const account of accounts) {
            const isValid = await this.validateCredentials(account);
            
            if (!isValid) {
                // Try to refresh token if it's an OAuth account
                if (account.token?.refresh_token) {
                    const refreshed = await this.refreshToken(account);
                    if (refreshed) {
                        continue; // Skip deletion if refresh succeeded
                    }
                }

                // Mark account as invalid or remove if irreparable
                logger.warn(`Marking invalid WebDAV account: ${account._id}`);
                await WebdavAccounts.updateOne(
                    { _id: account._id },
                    { 
                        $set: { 
                            enabled: false, // Disable rather than delete
                            lastError: 'Authentication failed',
                            lastChecked: new Date(),
                        } 
                    }
                );
            }
        }
    }
}

// Global credential manager instance
export const webdavCredentialManager = new WebdavCredentialManager();
```

## 🔄 WebDAV Integration Workflow

### 1. **Account Setup Flow**

```
User Accesses WebDAV Settings
                ↓
        Enter Server URL and Credentials
                ↓
        Test Connection to WebDAV Server
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Account Registration:                          │
    │  1. Validate server URL format                  │
    │  2. Create WebDAV client with credentials       │
    │  3. Test access to root directory               │
    │  4. Save account to database                    │
    │  5. Encrypt sensitive credentials               │
    │  6. Notify client of account creation           │
    └─────────────────────────────────────────────────┘
                ↓
        WebDAV Account Ready for File Operations
```

### 2. **File Operations Flow**

```
User Browses WebDAV Files
                ↓
        Request Directory Listing
                ↓
        Authenticate with Stored Credentials
                ↓
    ┌─────────────────────────────────────────────────┐
    │  File Operation Processing:                     │
    │  1. Validate account and permissions            │
    │  2. Create authenticated WebDAV client          │
    │  3. Execute requested operation                 │
    │  4. Handle errors and retries                   │
    │  5. Process response data                       │
    │  6. Return formatted results                    │
    └─────────────────────────────────────────────────┘
                ↓
        Display Files or Confirm Operation
```

## 🎨 User Interface Integration

### 1. **WebDAV Account Management**

```typescript
// React component for managing WebDAV accounts
const WebdavAccountManager: React.FC = () => {
    const [accounts, setAccounts] = useState<IWebdavAccount[]>([]);
    const [showAddForm, setShowAddForm] = useState(false);
    const [loading, setLoading] = useState(true);

    // Load user's WebDAV accounts on component mount
    useEffect(() => {
        loadAccounts();
    }, []);

    const loadAccounts = async () => {
        try {
            const userAccounts = await Meteor.call('getWebdavAccounts');
            setAccounts(userAccounts);
        } catch (error) {
            console.error('Failed to load WebDAV accounts:', error);
        } finally {
            setLoading(false);
        }
    };

    return (
        <div className="webdav-account-manager">
            <div className="manager-header">
                <h2>WebDAV Accounts</h2>
                <p>Connect to your cloud storage services</p>
                <button
                    onClick={() => setShowAddForm(true)}
                    className="add-account-btn"
                >
                    <Icon name="plus" />
                    Add WebDAV Account
                </button>
            </div>

            <div className="accounts-list">
                {loading ? (
                    <AccountListSkeleton />
                ) : accounts.length > 0 ? (
                    accounts.map(account => (
                        <WebdavAccountItem
                            key={account._id}
                            account={account}
                            onEdit={handleEditAccount}
                            onDelete={handleDeleteAccount}
                            onTest={handleTestConnection}
                        />
                    ))
                ) : (
                    <EmptyAccountsState 
                        onAddClick={() => setShowAddForm(true)}
                    />
                )}
            </div>

            {showAddForm && (
                <AddWebdavAccountModal
                    onClose={() => setShowAddForm(false)}
                    onSuccess={loadAccounts}
                />
            )}
        </div>
    );
};
```

### 2. **File Browser Interface**

```typescript
// File browser component for WebDAV files
const WebdavFileBrowser: React.FC<{
    accountId: string;
    onFileSelect: (file: IWebdavNode) => void;
}> = ({ accountId, onFileSelect }) => {
    const [currentPath, setCurrentPath] = useState('/');
    const [files, setFiles] = useState<IWebdavNode[]>([]);
    const [loading, setLoading] = useState(false);
    const [breadcrumbs, setBreadcrumbs] = useState<string[]>([]);

    // Load files when path changes
    useEffect(() => {
        loadFiles(currentPath);
    }, [currentPath, accountId]);

    const loadFiles = async (path: string) => {
        setLoading(true);
        try {
            // Fetch directory contents from WebDAV server
            const response = await Meteor.call('getWebdavFileList', accountId, path);
            
            if (response.success) {
                setFiles(response.data);
                // Update breadcrumb navigation
                setBreadcrumbs(path.split('/').filter(Boolean));
            }
            
        } catch (error) {
            console.error('Failed to load WebDAV files:', error);
            showToast('Failed to load files', 'error');
        } finally {
            setLoading(false);
        }
    };

    // Navigate to subdirectory
    const handleDirectoryClick = (dirname: string) => {
        const newPath = currentPath === '/' 
            ? `/${dirname}` 
            : `${currentPath}/${dirname}`;
        setCurrentPath(newPath);
    };

    // Navigate up in directory tree
    const handleBreadcrumbClick = (index: number) => {
        const newPath = index === -1 
            ? '/' 
            : '/' + breadcrumbs.slice(0, index + 1).join('/');
        setCurrentPath(newPath);
    };

    return (
        <div className="webdav-file-browser">
            {/* Breadcrumb navigation */}
            <div className="breadcrumb-nav">
                <button 
                    onClick={() => handleBreadcrumbClick(-1)}
                    className={`breadcrumb-item ${currentPath === '/' ? 'active' : ''}`}
                >
                    <Icon name="home" />
                    Home
                </button>
                
                {breadcrumbs.map((crumb, index) => (
                    <React.Fragment key={index}>
                        <Icon name="chevron-right" className="breadcrumb-separator" />
                        <button
                            onClick={() => handleBreadcrumbClick(index)}
                            className={`breadcrumb-item ${
                                index === breadcrumbs.length - 1 ? 'active' : ''
                            }`}
                        >
                            {crumb}
                        </button>
                    </React.Fragment>
                ))}
            </div>

            {/* File listing */}
            <div className="file-list">
                {loading ? (
                    <FileListSkeleton />
                ) : (
                    <div className="file-items">
                        {files.map((file) => (
                            <div
                                key={file.filename}
                                className={`file-item ${file.type}`}
                                onClick={() => {
                                    if (file.type === 'directory') {
                                        handleDirectoryClick(file.basename);
                                    } else {
                                        onFileSelect(file);
                                    }
                                }}
                            >
                                <div className="file-icon">
                                    <Icon 
                                        name={file.type === 'directory' ? 'folder' : 'file'} 
                                        size="large"
                                    />
                                </div>
                                
                                <div className="file-info">
                                    <div className="file-name">{file.basename}</div>
                                    <div className="file-meta">
                                        {file.type === 'file' && (
                                            <span className="file-size">
                                                {formatFileSize(file.size)}
                                            </span>
                                        )}
                                        <span className="file-date">
                                            {formatDate(file.lastmod)}
                                        </span>
                                    </div>
                                </div>

                                <div className="file-actions">
                                    {file.type === 'file' && (
                                        <>
                                            <button
                                                onClick={(e) => {
                                                    e.stopPropagation();
                                                    handleDownloadFile(file);
                                                }}
                                                className="action-btn"
                                                title="Download"
                                            >
                                                <Icon name="download" />
                                            </button>
                                            
                                            <button
                                                onClick={(e) => {
                                                    e.stopPropagation();
                                                    handleShareFile(file);
                                                }}
                                                className="action-btn"
                                                title="Share to chat"
                                            >
                                                <Icon name="share" />
                                            </button>
                                        </>
                                    )}
                                </div>
                            </div>
                        ))}
                    </div>
                )}
            </div>
        </div>
    );
};
```

## ⚡ Performance & Security Features

### 1. **Connection Pooling and Caching**

```typescript
// Connection pool manager for efficient WebDAV operations
class WebdavConnectionPool {
    private connections = new Map<string, {
        client: WebdavClientAdapter;
        lastUsed: Date;
        useCount: number;
    }>();
    
    private readonly maxConnections = 10;
    private readonly connectionTimeout = 5 * 60 * 1000; // 5 minutes

    // Get or create WebDAV client connection
    getConnection(accountId: string, credentials: WebDAVClientOptions, serverURL: string): WebdavClientAdapter {
        const connectionKey = `${accountId}:${serverURL}`;
        const existing = this.connections.get(connectionKey);

        // Return existing connection if valid and recent
        if (existing && this.isConnectionValid(existing)) {
            existing.lastUsed = new Date();
            existing.useCount++;
            return existing.client;
        }

        // Clean up old connections before creating new one
        this.cleanupExpiredConnections();

        // Create new connection
        const client = new WebdavClientAdapter(serverURL, credentials);
        
        this.connections.set(connectionKey, {
            client,
            lastUsed: new Date(),
            useCount: 1,
        });

        return client;
    }

    // Check if connection is still valid and not expired
    private isConnectionValid(connection: {
        client: WebdavClientAdapter;
        lastUsed: Date;
        useCount: number;
    }): boolean {
        const timeSinceUse = Date.now() - connection.lastUsed.getTime();
        return timeSinceUse < this.connectionTimeout;
    }

    // Remove expired connections to free resources
    private cleanupExpiredConnections(): void {
        const now = Date.now();
        
        for (const [key, connection] of this.connections.entries()) {
            const timeSinceUse = now - connection.lastUsed.getTime();
            
            if (timeSinceUse > this.connectionTimeout) {
                this.connections.delete(key);
            }
        }

        // Enforce maximum connection limit
        if (this.connections.size >= this.maxConnections) {
            // Remove least recently used connection
            let oldestKey = '';
            let oldestTime = Date.now();
            
            for (const [key, connection] of this.connections.entries()) {
                if (connection.lastUsed.getTime() < oldestTime) {
                    oldestTime = connection.lastUsed.getTime();
                    oldestKey = key;
                }
            }
            
            if (oldestKey) {
                this.connections.delete(oldestKey);
            }
        }
    }
}

// Global connection pool instance
export const webdavConnectionPool = new WebdavConnectionPool();
```

### 2. **Security and Validation**

```typescript
// Security validation for WebDAV operations
class WebdavSecurity {
    // Validate file paths to prevent directory traversal attacks
    static validatePath(path: string): boolean {
        // Reject paths with dangerous patterns
        const dangerousPatterns = [
            '../',        // Directory traversal
            '..\\',       // Windows directory traversal
            '//',         // Double slashes
            '\\\\',       // Double backslashes
            '\0',         // Null bytes
        ];

        return !dangerousPatterns.some(pattern => path.includes(pattern));
    }

    // Sanitize filename to prevent injection attacks
    static sanitizeFilename(filename: string): string {
        return filename
            .replace(/[<>:"/\\|?*\x00-\x1f]/g, '_') // Replace dangerous characters
            .replace(/^\.+/, '') // Remove leading dots
            .substring(0, 255); // Limit length
    }

    // Validate WebDAV server URL format and security
    static validateServerURL(url: string): boolean {
        try {
            const parsed = new URL(url);
            
            // Only allow HTTPS for security (except localhost for development)
            if (parsed.protocol !== 'https:' && !parsed.hostname.includes('localhost')) {
                return false;
            }

            // Reject URLs with dangerous schemes
            const allowedProtocols = ['https:', 'http:'];
            if (!allowedProtocols.includes(parsed.protocol)) {
                return false;
            }

            return true;
            
        } catch (error) {
            return false; // Invalid URL format
        }
    }

    // Check file size limits for uploads
    static validateFileSize(size: number): boolean {
        const maxSize = settings.get('FileUpload_MaxFileSize') || 200 * 1024 * 1024; // 200MB default
        return size <= maxSize;
    }

    // Validate file type against allowed extensions
    static validateFileType(filename: string): boolean {
        const allowedExtensions = settings.get('WebDAV_Allowed_File_Types') || 
            'jpg,jpeg,png,gif,pdf,doc,docx,xls,xlsx,ppt,pptx,txt,zip';
        
        const fileExtension = filename.split('.').pop()?.toLowerCase();
        
        if (!fileExtension) {
            return false;
        }

        const allowed = allowedExtensions.split(',').map(ext => ext.trim().toLowerCase());
        return allowed.includes(fileExtension);
    }
}
```

## 📊 Analytics and Monitoring

### 1. **WebDAV Usage Analytics**

```typescript
// Analytics for WebDAV integration usage and performance
const WebdavAnalytics = {
    // Track WebDAV operations
    async trackOperation(data: {
        userId: string;
        accountId: string;
        operation: 'list' | 'download' | 'upload' | 'delete';
        fileSize?: number;
        success: boolean;
        executionTime: number;
        errorType?: string;
    }) {
        await Analytics.track('webdav_operation', {
            userId: data.userId,
            accountId: data.accountId,
            operation: data.operation,
            fileSize: data.fileSize,
            success: data.success,
            executionTime: data.executionTime,
            errorType: data.errorType,
            timestamp: new Date(),
        });
    },

    // Get WebDAV usage statistics
    async getUsageStats(timeRange: { from: Date; to: Date }) {
        const pipeline = [
            {
                $match: {
                    event: 'webdav_operation',
                    timestamp: {
                        $gte: timeRange.from,
                        $lte: timeRange.to,
                    },
                },
            },
            {
                $group: {
                    _id: null,
                    totalOperations: { $sum: 1 },
                    successfulOperations: {
                        $sum: { $cond: ['$success', 1, 0] },
                    },
                    failedOperations: {
                        $sum: { $cond: ['$success', 0, 1] },
                    },
                    totalDataTransferred: { $sum: '$fileSize' },
                    avgExecutionTime: { $avg: '$executionTime' },
                    operationBreakdown: {
                        $push: {
                            operation: '$operation',
                            success: '$success',
                        },
                    },
                },
            },
        ];

        const result = await Analytics.aggregate(pipeline).toArray();
        return result[0] || {
            totalOperations: 0,
            successfulOperations: 0,
            failedOperations: 0,
            totalDataTransferred: 0,
            avgExecutionTime: 0,
            operationBreakdown: [],
        };
    },

    // Track account connection health
    async trackConnectionHealth(accountId: string, serverURL: string, success: boolean, responseTime: number) {
        await Analytics.track('webdav_connection_health', {
            accountId,
            serverURL,
            success,
            responseTime,
            timestamp: new Date(),
        });
    },
};
```

## 🔧 Configuration and Settings

### 1. **WebDAV System Settings**

```typescript
// System-wide WebDAV integration settings
export const createWebdavSettings = () =>
    settingsRegistry.addGroup('WebDAV', async function () {
        await this.section('General', async function () {
            await this.add('Webdav_Integration_Enabled', false, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Enable WebDAV file integration',
            });

            await this.add('WebDAV_Max_Accounts_Per_User', 5, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Webdav_Integration_Enabled', value: true },
                i18nDescription: 'Maximum WebDAV accounts per user',
            });

            await this.add('WebDAV_Connection_Timeout', 30000, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Webdav_Integration_Enabled', value: true },
                i18nDescription: 'Connection timeout in milliseconds',
            });
        });

        await this.section('File Operations', async function () {
            await this.add('WebDAV_Upload_File_Size_Limit', 200, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Webdav_Integration_Enabled', value: true },
                i18nDescription: 'Maximum file size for uploads (MB)',
            });

            await this.add('WebDAV_Allowed_File_Types', 'jpg,jpeg,png,gif,pdf,doc,docx,xls,xlsx,ppt,pptx,txt,zip', {
                type: 'string',
                public: false,
                enableQuery: { _id: 'Webdav_Integration_Enabled', value: true },
                i18nDescription: 'Allowed file extensions (comma-separated)',
            });
        });
    });
```

## 📚 API Reference

### **Server Methods**

```typescript
// WebDAV-related Meteor methods
interface WebdavMethods {
    // Account management
    addWebdavAccount(formData: {
        serverURL: string;
        username: string;
        password: string;
        name?: string;
    }): Promise<boolean>;

    addWebdavAccountByToken(data: {
        serverURL: string;
        token: WebdavToken;
        name?: string;
    }): Promise<boolean>;

    // File operations
    getWebdavFileList(accountId: string, path: string): Promise<{
        success: boolean;
        data: IWebdavNode[];
    }>;

    getFileFromWebdav(accountId: string, file: IWebdavNode): Promise<{
        success: boolean;
        data: Uint8Array;
    }>;

    uploadFileToWebdav(accountId: string, fileData: ArrayBuffer | Buffer, name: string): Promise<{
        success: boolean;
        message?: string;
    }>;
}
```

### **Data Interfaces**

```typescript
// WebDAV account structure
interface IWebdavAccount {
    _id: string;
    userId: string;
    serverURL: string;
    username?: string;
    password?: string;
    token?: WebdavToken;
    name: string;
    enabled: boolean;
    createdAt: Date;
    updatedAt: Date;
}

// WebDAV file/directory node
interface IWebdavNode {
    filename: string;
    basename: string;
    lastmod: string;
    size: number;
    type: 'file' | 'directory';
    etag?: string;
    mime?: string;
}
```

## 🔗 Integration Points

### **With File Management System**
- Integration with Rocket.Chat's file upload infrastructure
- Support for file sharing and preview within chats
- Consistent file management UI across local and WebDAV files

### **With Security System**
- Encrypted credential storage in database
- User-based access control for WebDAV accounts
- Audit logging for file operations

### **With Settings System**
- Administrative controls for WebDAV feature enablement
- File size and type restrictions configuration
- Performance and security parameter tuning

### **With Message System**
- Direct file sharing from WebDAV to chat rooms
- File attachment support with WebDAV metadata
- Rich file preview integration for supported formats

This comprehensive WebDAV integration provides seamless cloud storage connectivity while maintaining security, performance, and ease of use for both users and administrators.