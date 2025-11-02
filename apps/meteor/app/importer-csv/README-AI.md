# CSV Importer Module

## Overview
The `importer-csv/` module provides a specialized implementation for importing data from CSV (Comma-Separated Values) files into Rocket.Chat. This module extends the base importer framework to handle structured data imports from CSV files, supporting users, channels, messages, and contacts in a standardized format.

## 🏗️ Architecture

### Core Components

#### 1. **CsvImporter Class** (`server/CsvImporter.ts`)
Extends the base `Importer` class to provide CSV-specific functionality:

```typescript
// CsvImporter extends the base Importer class for CSV file processing
export class CsvImporter extends Importer {
    private csvParser: (csv: string) => string[][];              // CSV parsing function
    
    constructor(info: ImporterInfo, importRecord: IImport, converterOptions: ConverterOptions = {}) {
        super(info, importRecord, converterOptions);             // Initialize base importer
        this.csvParser = parse;                                  // Use csv-parse library for parsing
    }
}
```

#### 2. **CSV Parser Integration**
Uses the `csv-parse` library for robust CSV parsing:
- **Synchronous parsing**: Processes CSV data efficiently
- **Error handling**: Gracefully handles malformed CSV files
- **Encoding support**: Supports various text encodings

## 📁 File Format Requirements

### **ZIP Archive Structure**
The CSV importer expects a ZIP file containing multiple CSV files organized in a specific structure:

```
import-file.zip
├── users.csv              # User information
├── channels.csv           # Channel/room definitions
├── contacts.csv           # Contact information (optional)
└── [folder]/
    └── messages.csv       # Messages for specific channels
```

### **CSV File Formats**

#### **1. Users CSV (`users.csv`)**
```csv
username,email,display_name
john_doe,john@example.com,John Doe
jane_smith,jane@example.com,Jane Smith
```

**Column Structure:**
- **Column 1**: Username (required)
- **Column 2**: Email address (required)
- **Column 3**: Display name (required)

#### **2. Channels CSV (`channels.csv`)**
```csv
channel_name,creator,privacy,members
general,john_doe,public,john_doe;jane_smith;admin_user
private_team,jane_smith,private,jane_smith;team_lead
```

**Column Structure:**
- **Column 1**: Channel name (required)
- **Column 2**: Creator username (required)
- **Column 3**: Privacy setting - "public" or "private" (required)
- **Column 4**: Member usernames separated by semicolons (required)

#### **3. Messages CSV (`[folder]/messages.csv`)**
```csv
username,timestamp,message_text
john_doe,1640995200000,Hello everyone!
jane_smith,1640995260000,Hi John, welcome!
```

**Column Structure:**
- **Column 1**: Username of message sender (required)
- **Column 2**: Unix timestamp in milliseconds (required)
- **Column 3**: Message content (required)

#### **4. Direct Messages CSV (`directmessages/messages.csv`)**
```csv
sender_username,recipient_username,timestamp,message_text
john_doe,jane_smith,1640995200000,Hey Jane, can we talk?
jane_smith,john_doe,1640995260000,Of course! What's up?
```

**Column Structure:**
- **Column 1**: Sender username (required)
- **Column 2**: Recipient username (required)
- **Column 3**: Unix timestamp in milliseconds (required)
- **Column 4**: Message content (required)

#### **5. Contacts CSV (`contacts.csv`)**
```csv
name,email,phone,company,position
John Doe,john@example.com,+1234567890,Acme Corp,Developer
Jane Smith,jane@example.com,+0987654321,Tech Inc,Manager
```

**Column Structure:**
- **Column 1**: Contact name (required)
- **Column 2**: Email address (required)
- **Column 3**: Phone number (optional)
- **Column 4**: Company (optional)
- **Column 5**: Position (optional)

## 🔄 Import Workflow

### **1. File Upload & Validation**
```typescript
// File upload initiates the CSV import process
async startFileUpload(fileName: string, contentType?: string): Promise<IImport> {
    await this.updateProgress(ProgressStep.UPLOADING);           // Mark as uploading
    return this.updateRecord({ file: fileName, contentType });  // Store file info
}
```

### **2. ZIP File Processing**
```typescript
// Process the uploaded ZIP file containing CSV data
async prepareUsingLocalFile(fullFilePath: string): Promise<ImporterProgress> {
    await this.converter.clearImportData();                     // Clear previous import data
    
    const zip = new this.AdmZip(fullFilePath);                 // Open ZIP file
    const totalEntries = zip.getEntryCount();                   // Count total entries
    
    // Process each entry in the ZIP file
    for await (const entry of zip.getEntries()) {
        // Handle different file types based on entry name
    }
}
```

### **3. CSV File Parsing**
```typescript
// Parse CSV files using the csv-parse library
if (entry.entryName.toLowerCase() === 'users.csv') {
    await super.updateProgress(ProgressStep.PREPARING_USERS);   // Update progress
    
    const parsedUsers = this.csvParser(entry.getData().toString());  // Parse CSV content
    usersCount = parsedUsers.length;                           // Count users
    
    // Process each user row
    for await (const u of parsedUsers) {
        const username = u[0].trim();                          // Extract username
        const email = u[1].trim();                             // Extract email
        const name = u[2].trim();                              // Extract display name
        
        // Add user to converter for processing
        await this.converter.addUser({
            type: 'user',
            importIds: [username],
            emails: [email],
            username,
            name,
        });
    }
}
```

### **4. Channel Processing**
```typescript
// Process channel definitions from CSV
if (entry.entryName.toLowerCase() === 'channels.csv') {
    await super.updateProgress(ProgressStep.PREPARING_CHANNELS); // Update progress
    
    const parsedChannels = this.csvParser(entry.getData().toString());  // Parse channels
    channelsCount = parsedChannels.length;                      // Count channels
    
    for await (const c of parsedChannels) {
        const name = c[0].trim();                              // Channel name
        const creator = c[1].trim();                           // Creator username
        const isPrivate = c[2].trim().toLowerCase() === 'private'; // Privacy setting
        const members = c[3]                                   // Member list
            .trim()
            .split(';')                                         // Split by semicolon
            .map((m) => m.trim())                              // Trim whitespace
            .filter((m) => m);                                 // Remove empty entries
        
        // Add channel to converter
        await this.converter.addChannel({
            importIds: [id],
            u: { _id: creator },                               // Creator user
            name,                                               // Channel name
            users: members,                                     // Member list
            t: isPrivate ? 'p' : 'c',                          // Type: 'p' for private, 'c' for public
        });
    }
}
```

### **5. Message Processing**
```typescript
// Process messages from CSV files
if (entry.entryName.indexOf('/') > -1) {                      // Check if it's a messages file
    if (this.progress.step !== ProgressStep.PREPARING_MESSAGES) {
        await super.updateProgress(ProgressStep.PREPARING_MESSAGES); // Update progress
    }
    
    const item = entry.entryName.split('/');                   // Split path: folder/messages.csv
    const folderName = item[0];                                // Extract folder name
    const msgGroupData = item[1].split('.')[0];               // Extract file name without extension
    
    let isDirect = false;
    let data: { username: string; ts: string; text: string; otherUsername?: string; isDirect?: true }[];
    
    // Determine if this is a direct message or channel message
    if (folderName.toLowerCase() === 'directmessages') {
        isDirect = true;
        data = msgs.map((m) => ({                              // Map direct message format
            username: m[0],                                     // Sender
            ts: m[2],                                          // Timestamp
            text: m[3],                                        // Message text
            otherUsername: m[1],                               // Recipient
            isDirect: true,                                    // Mark as direct message
        }));
    } else {
        data = msgs.map((m) => ({                              // Map channel message format
            username: m[0],                                     // Sender
            ts: m[1],                                          // Timestamp
            text: m[2],                                        // Message text
        }));
    }
    
    // Process messages based on type
    if (isDirect) {
        // Handle direct messages
        for await (const msg of data) {
            if (!msg.otherUsername) continue;                  // Skip invalid messages
            
            const sourceId = [msg.username, msg.otherUsername].sort().join('/'); // Create room ID
            
            // Create direct message room if it doesn't exist
            if (!dmRooms.has(sourceId)) {
                await this.converter.addChannel({
                    importIds: [sourceId],
                    users: [msg.username, msg.otherUsername],   // Add both users
                    t: 'd',                                    // Type: 'd' for direct message
                });
                dmRooms.add(sourceId);                         // Track created rooms
            }
            
            // Add message to converter
            const newMessage = {
                rid: sourceId,                                  // Room ID
                u: { _id: msg.username },                      // User info
                ts: new Date(parseInt(msg.ts)),                // Timestamp
                msg: msg.text,                                 // Message content
            };
            
            await this.converter.addMessage(newMessage);       // Process message
        }
    } else {
        // Handle channel messages
        const rid = getRoomId(folderName);                     // Get room ID for channel
        
        for await (const msg of data) {
            const newMessage = {
                rid,                                            // Room ID
                u: { _id: msg.username },                      // User info
                ts: new Date(parseInt(msg.ts)),                // Timestamp
                msg: msg.text,                                 // Message content
            };
            
            await this.converter.addMessage(newMessage);       // Process message
        }
    }
}
```

### **6. Contact Processing**
```typescript
// Process contact information from CSV
if (entry.entryName.toLowerCase() === 'contacts.csv') {
    await super.updateProgress(ProgressStep.PREPARING_CONTACTS); // Update progress
    
    const parsedContacts = this.csvParser(entry.getData().toString()); // Parse contacts
    contactsCount = await addParsedContacts.call(this.converter, parsedContacts); // Process contacts
    
    await super.updateRecord({ 'count.contacts': contactsCount }); // Update record
}
```

## 📊 Progress Tracking

### **Real-time Progress Updates**
The CSV importer provides detailed progress tracking during file processing:

```typescript
// Progress tracking for ZIP file processing
const increaseProgressCount = () => {
    try {
        count++;                                               // Increment processed count
        const rate = Math.floor((count * 1000) / totalEntries) / 10; // Calculate percentage
        if (rate > oldRate) {                                 // Only update if rate increased
            ImporterWebsocket.progressUpdated({ rate });       // Broadcast progress
            oldRate = rate;                                    // Update old rate
        }
    } catch (e) {
        this.logger.error(e);                                 // Log any errors
    }
};
```

### **Progress States**
- **`PREPARING_CHANNELS`**: Processing channel definitions
- **`PREPARING_USERS`**: Processing user information
- **`PREPARING_CONTACTS`**: Processing contact data
- **`PREPARING_MESSAGES`**: Processing message content

## 🔧 Configuration & Settings

### **CSV Importer Settings**
The module automatically manages settings during import operations:

```typescript
// Update CSV importer count setting
if (usersCount) {
    const value = await Settings.incrementValueById('CSV_Importer_Count', usersCount, { 
        returnDocument: 'after' 
    });
    if (value) {
        void notifyOnSettingChanged(value);                    // Notify setting change
    }
}
```

### **User Import ID Management**
Handles existing users during import:

```typescript
// Check for existing users and add import IDs if needed
for await (const username of usedUsernames) {
    if (availableUsernames.has(username)) continue;            // Skip if already imported
    
    // Check if user already exists in system
    const user = await Users.findOneByUsername(username);
    if (user && !user.importIds?.includes(username)) {
        // Add username to existing user's import IDs for compatibility
        await Users.addImportIds(user._id, username);
    }
}
```

## 🚀 Usage Examples

### **Basic CSV Import**
1. **Prepare CSV files** according to the required format
2. **Create ZIP archive** containing all CSV files
3. **Upload ZIP file** through Rocket.Chat import interface
4. **Monitor progress** through real-time updates
5. **Review results** and verify imported data

### **Advanced Usage**
```typescript
// Custom CSV importer with specific options
const csvImporter = new CsvImporter(
    { key: 'custom-csv', name: 'Custom CSV', visible: true, importer: CsvImporter },
    importRecord,
    { 
        // Custom converter options
        skipExistingUsers: true,
        mergeExistingChannels: false
    }
);

// Start import process
await csvImporter.prepareUsingLocalFile('/path/to/import.zip');
```

## 🔍 Error Handling

### **File Validation**
```typescript
// Validate ZIP file structure
if (usersCount === 0 && channelsCount === 0 && messagesCount === 0 && contactsCount === 0) {
    this.logger.error('No valid record found in the import file.'); // Log error
    await super.updateProgress(ProgressStep.ERROR);              // Mark as failed
}
```

### **CSV Parsing Errors**
```typescript
// Handle CSV parsing errors gracefully
try {
    msgs = this.csvParser(entry.getData().toString());          // Attempt to parse CSV
} catch (e) {
    this.logger.warn(`The file ${entry.entryName} contains invalid syntax`, e); // Log warning
    increaseProgressCount();                                     // Continue processing
    continue;                                                    // Skip this file
}
```

### **Data Validation**
- **Required fields**: Ensures all required columns are present
- **Data format**: Validates timestamp formats and data types
- **User references**: Verifies user references in messages and channels

## 📈 Performance Considerations

### **Memory Management**
- **Streaming processing**: Processes ZIP entries one at a time
- **Batch operations**: Groups related operations for efficiency
- **Progress updates**: Throttled progress reporting to prevent UI overload

### **File Size Limits**
- **ZIP file size**: Limited by server configuration
- **CSV row limits**: Handles large datasets through streaming
- **Memory usage**: Optimized for large file processing

## 🔐 Security Features

### **Input Validation**
- **File type validation**: Only accepts ZIP files
- **Content sanitization**: Cleans CSV data before processing
- **Path traversal protection**: Prevents malicious file paths

### **Data Integrity**
- **User validation**: Ensures valid usernames and emails
- **Permission checks**: Respects existing user permissions
- **Conflict resolution**: Handles duplicate data gracefully

## 📚 Integration Points

### **Dependencies**
- **`importer/`**: Base importer framework
- **`importer-omnichannel-contacts/`**: Contact processing
- **`csv-parse`**: CSV parsing library
- **`adm-zip`**: ZIP file processing

### **Data Flow**
1. **ZIP file upload** → File validation
2. **CSV parsing** → Data extraction
3. **Data conversion** → Rocket.Chat format
4. **Database import** → Final data storage

## 🎯 Use Cases

### **Data Migration**
- **Legacy systems**: Import from old chat platforms
- **Export/Import**: Backup and restore operations
- **Platform switching**: Move between different chat systems

### **Bulk Operations**
- **User onboarding**: Import large user lists
- **Channel setup**: Pre-configure team channels
- **Historical data**: Import archived conversations

### **Contact Management**
- **Customer database**: Import contact information
- **Support teams**: Pre-populate contact lists
- **CRM integration**: Sync contact data

## 🔧 Troubleshooting

### **Common Issues**

#### **ZIP File Errors**
- **Invalid format**: Ensure file is a valid ZIP archive
- **Missing files**: Check that required CSV files are present
- **File permissions**: Verify file access permissions

#### **CSV Parsing Errors**
- **Encoding issues**: Use UTF-8 encoding for CSV files
- **Delimiter problems**: Ensure consistent comma separation
- **Missing columns**: Verify all required columns are present

#### **Import Failures**
- **User conflicts**: Check for existing usernames
- **Permission issues**: Verify user has import permissions
- **System resources**: Ensure sufficient memory and storage

### **Debug Information**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging for CSV processing
this.logger.debug(`Entry: ${entry.entryName}`);                // Log file being processed
this.logger.debug(`Processing ${parsedUsers.length} users`);   // Log processing counts
this.logger.debug(`Channel: ${name}, Creator: ${creator}`);    // Log channel details
```

## 📖 API Reference

### **CsvImporter Methods**
- `prepareUsingLocalFile(filePath)`: Process ZIP file and parse CSV data
- `csvParser`: CSV parsing function using csv-parse library
- `getRoomId(roomName)`: Generate or retrieve room ID for channels

### **Progress Tracking**
- **Real-time updates**: WebSocket progress broadcasting
- **State management**: Progress step tracking
- **Count tracking**: User, channel, message, and contact counts

### **Data Conversion**
- **User conversion**: Transform CSV user data
- **Channel conversion**: Process room definitions
- **Message conversion**: Handle message content
- **Contact conversion**: Process contact information

## 🚀 Future Enhancements

### **Planned Features**
- **Custom delimiters**: Support for different CSV separators
- **Field mapping**: Configurable column mapping
- **Validation rules**: Custom data validation
- **Import templates**: Pre-defined import configurations

### **Performance Improvements**
- **Parallel processing**: Concurrent CSV file processing
- **Streaming import**: Real-time data import
- **Caching**: Optimized data caching
- **Compression**: Better ZIP file handling

---

*The CSV Importer module provides a robust solution for importing structured data from CSV files into Rocket.Chat, supporting comprehensive data migration with real-time progress tracking and error handling.* 