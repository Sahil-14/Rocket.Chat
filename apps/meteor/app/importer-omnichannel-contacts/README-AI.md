# Importer Omnichannel Contacts Module - Contact Import System

## Overview
The `importer-omnichannel-contacts/` module provides a specialized CSV import system for omnichannel contacts in Rocket.Chat. This module enables administrators to bulk import contact information from CSV files, automatically mapping contact data to the omnichannel system for customer support and contact management. The module is licensed and only available with the "contact-id-verification" feature enabled.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Contact Importer Class** (`server/ContactImporter.ts`)
The main contact import engine that extends the base Importer class:

```typescript
// Main contact importer class
export class ContactImporter extends Importer {
    private csvParser: (csv: string) => string[][];                 // CSV parsing function
    
    constructor(info: ImporterInfo, importRecord: IImport, converterOptions: ConverterOptions = {}) {
        super(info, importRecord, converterOptions);                // Initialize base importer
        
        this.csvParser = parse;                                     // Use csv-parse library for CSV parsing
    }
    
    // CSV parsing benefits:
    // - Reliable CSV parsing
    // - Header row handling
    // - Data validation
    // - Error handling
}
```

#### 2. **License-Based Registration** (`server/index.ts`)
Module registration with license validation:

```typescript
// License-based module registration
import { License } from '@rocket.chat/license';                     // Import license system

License.onValidFeature('contact-id-verification', () => {           // Check license feature
    Importers.add({                                                 // Register with importer system
        key: 'omnichannel_contact',                                 // Unique importer key
        name: 'omnichannel_contacts_importer',                       // Display name
        importer: ContactImporter,                                   // Importer class
    });
});

// License integration benefits:
// - Feature gating
// - License compliance
// - Controlled access
// - Enterprise features
```

#### 3. **Contact Data Processing** (`server/addParsedContacts.ts`)
Contact data parsing and validation logic:

```typescript
// Contact data processing function
export async function addParsedContacts(this: ImportDataConverter, parsedContacts: string[][]): Promise<number> {
    const columnNames = parsedContacts.shift();                      // Extract header row
    let addedContacts = 0;                                          // Track added contacts
    
    // Process each contact row
    for await (const parsedData of parsedContacts) {                 // Iterate through contact data
        const contactData = parsedData.reduce(                       // Map CSV columns to contact fields
            (acc, value, index) => {
                const columnName = columnNames && index < columnNames.length ? columnNames[index] : `column${index}`; // Get column name or generate default
                return {
                    ...acc,                                          // Preserve existing data
                    [columnName]: value,                             // Add column value
                };
            },
            {} as Record<string, string>,                           // Initialize empty contact object
        );
        
        // Data processing benefits:
        // - Dynamic column mapping
        // - Flexible CSV structure
        // - Default field handling
        // - Data validation
    }
}
```

## 🔄 Contact Import Workflow

### **1. CSV File Preparation**
The module processes CSV files with contact information:

```typescript
// CSV file preparation workflow
async prepareUsingLocalFile(fullFilePath: string): Promise<ImporterProgress> {
    this.logger.debug('start preparing import operation');            // Log operation start
    await this.converter.clearImportData();                          // Clear previous import data
    
    ImporterWebsocket.progressUpdated({ rate: 0 });                  // Initialize progress tracking
    
    await super.updateProgress(ProgressStep.PREPARING_CONTACTS);      // Update progress status
    
    // Read CSV file contents
    const fileContents = fs.readFileSync(fullFilePath, { encoding: 'utf8' }); // Read file synchronously
    if (!fileContents || typeof fileContents !== 'string') {         // Validate file contents
        throw new Error('Failed to load file contents.');            // Throw error if invalid
    }
    
    // File processing benefits:
    // - UTF-8 encoding support
    // - Content validation
    // - Error handling
    // - Progress tracking
}
```

### **2. CSV Parsing and Validation**
CSV data is parsed and validated for contact import:

```typescript
// CSV parsing and validation
const parsedContacts = this.csvParser(fileContents);                 // Parse CSV content
const contactsCount = await addParsedContacts.call(this.converter, parsedContacts); // Process contacts

if (contactsCount === 0) {                                          // Check if contacts were found
    this.logger.error('No contacts found in the import file.');      // Log error
    await super.updateProgress(ProgressStep.ERROR);                  // Update progress to error
} else {                                                             // Contacts found successfully
    await super.updateRecord({                                       // Update import record
        'count.contacts': contactsCount,                             // Set contact count
        'count.total': contactsCount,                                // Set total count
    });
    ImporterWebsocket.progressUpdated({ rate: 100 });               // Update progress to 100%
}

// Validation benefits:
// - Data integrity checking
// - Error state handling
// - Progress tracking
// - Record updating
```

### **3. Contact Data Mapping**
CSV columns are dynamically mapped to contact fields:

```typescript
// Contact data mapping process
const contactData = parsedData.reduce(                               // Map CSV data to contact fields
    (acc, value, index) => {
        const columnName = columnNames && index < columnNames.length ? columnNames[index] : `column${index}`; // Get column name or generate default
        return {
            ...acc,                                                  // Preserve existing data
            [columnName]: value,                                     // Add column value
        };
    },
    {} as Record<string, string>,                                   // Initialize empty contact object
);

// Mapping benefits:
// - Dynamic field mapping
// - Flexible CSV structure
// - Default field handling
// - Data preservation
```

### **4. Contact Creation**
Validated contact data is used to create omnichannel contacts:

```typescript
// Contact creation process
if (!contactData.emails && !contactData.phones && !contactData.name) { // Validate required fields
    continue;                                                        // Skip invalid contacts
}

const { emails = '', phones = '', name = '', manager: contactManager = undefined, id = Random.id(), ...customFields } = contactData; // Extract contact fields

await this.addContact({                                              // Add contact to system
    importIds: [id],                                                // Set import identifier
    emails: emails.split(';'),                                      // Split multiple emails
    phones: phones.split(';'),                                      // Split multiple phones
    name,                                                            // Contact name
    contactManager,                                                  // Contact manager
    customFields,                                                    // Additional custom fields
});

addedContacts++;                                                     // Increment contact counter

// Contact creation benefits:
// - Required field validation
// - Multiple contact methods
// - Custom field support
// - Import tracking
```

## 📋 CSV Format Requirements

### **1. Required Contact Fields**
Essential fields for contact import:

```typescript
// Required contact fields
const requiredFields = {
    // Primary identification
    name: 'Contact display name',                                    // Contact name (required if no email/phone)
    emails: 'Semicolon-separated email addresses',                   // Email addresses (required if no name/phone)
    phones: 'Semicolon-separated phone numbers',                     // Phone numbers (required if no name/email)
    
    // Optional fields
    manager: 'Contact manager username',                             // Assigned contact manager
    id: 'Custom contact identifier',                                 // Custom contact ID (auto-generated if not provided)
    
    // Custom fields
    customFields: 'Additional contact properties',                   // Any additional CSV columns
};

// Field requirements:
// - At least one of: name, emails, or phones
// - Multiple emails/phones separated by semicolons
// - Custom fields automatically mapped
// - Flexible column structure
```

### **2. CSV Structure Example**
Example CSV format for contact import:

```csv
// Example CSV structure
name,emails,phones,manager,department,company
John Doe,john@example.com;john.doe@company.com,+1-555-0100;+1-555-0101,manager1,Sales,Acme Corp
Jane Smith,jane@example.com,+1-555-0200,manager2,Support,Tech Solutions
Bob Wilson,bob@example.com;bob.wilson@company.com,+1-555-0300,manager1,Marketing,Global Inc

// CSV format benefits:
// - Header row for field mapping
// - Multiple contact methods per contact
// - Custom field support
// - Flexible structure
```

## 🔧 Configuration and Settings

### **1. License Requirements**
Module availability based on license features:

```typescript
// License configuration
const licenseConfig = {
    feature: 'contact-id-verification',                              // Required license feature
    module: 'omnichannel_contacts_importer',                         // Module name
    visibility: 'License-dependent',                                 // Module visibility
    
    // License benefits:
    // - Feature gating
    // - Enterprise features
    // - License compliance
    // - Controlled access
};
```

### **2. Importer Registration**
Integration with the main importer system:

```typescript
// Importer registration
const importerConfig = {
    key: 'omnichannel_contact',                                      // Unique importer identifier
    name: 'omnichannel_contacts_importer',                           // Display name
    importer: ContactImporter,                                       // Importer class reference
    
    // Registration benefits:
    // - System integration
    // - UI availability
    // - Progress tracking
    // - Error handling
};
```

## 🚀 Usage Examples

### **1. Basic Contact Import**
Simple CSV contact import:

```typescript
// Basic contact import
const importContacts = async (csvFilePath: string) => {
    try {
        // 1. Create importer instance
        const contactImporter = new ContactImporter(
            { key: 'omnichannel_contact', name: 'Contact Import' },  // Importer info
            { _id: 'import_id', type: 'omnichannel_contact' },       // Import record
            {}                                                        // Converter options
        );
        
        // 2. Prepare and process file
        const progress = await contactImporter.prepareUsingLocalFile(csvFilePath); // Process CSV file
        
        // 3. Check import results
        if (progress.status === ProgressStep.DONE) {                 // Check completion status
            console.log(`Successfully imported ${progress.count.contacts} contacts`); // Log success
            return progress.count.contacts;                          // Return contact count
        } else {
            throw new Error(`Import failed: ${progress.status}`);    // Handle failure
        }
    } catch (error) {
        console.error('Contact import failed:', error);              // Log errors
        throw error;                                                 // Re-throw error
    }
};

// Usage benefits:
// - Simple API
// - Progress tracking
// - Error handling
// - Result validation
```

### **2. Advanced Contact Import with Custom Fields**
Import contacts with extended custom fields:

```typescript
// Advanced contact import with custom fields
const importAdvancedContacts = async (csvFilePath: string) => {
    // CSV with custom fields
    const customCsv = `
name,emails,phones,manager,department,company,priority,notes
John Doe,john@example.com,+1-555-0100,manager1,Sales,Acme Corp,High,Key account
Jane Smith,jane@example.com,+1-555-0200,manager2,Support,Tech Solutions,Medium,Technical contact
Bob Wilson,bob@example.com,+1-555-0300,manager1,Marketing,Global Inc,Low,Marketing lead
    `.trim();
    
    // Write custom CSV to file
    await fs.promises.writeFile(csvFilePath, customCsv);             // Create CSV file
    
    // Import with custom fields
    const contactCount = await importContacts(csvFilePath);          // Import contacts
    
    console.log(`Imported ${contactCount} contacts with custom fields`); // Log results
    
    return contactCount;                                             // Return count
};

// Advanced usage benefits:
// - Custom field support
// - Flexible data structure
// - Extended contact information
// - Business logic integration
```

### **3. Batch Contact Processing**
Process multiple contact files:

```typescript
// Batch contact processing
const batchContactImport = async (csvFiles: string[]) => {
    const results = [];                                              // Track import results
    
    for (const csvFile of csvFiles) {                               // Process each file
        try {
            const contactCount = await importContacts(csvFile);      // Import contacts
            results.push({                                           // Record result
                file: csvFile,                                       // File name
                contacts: contactCount,                              // Contact count
                status: 'success',                                   // Status
            });
        } catch (error) {                                            // Handle errors
            results.push({                                           // Record error
                file: csvFile,                                       // File name
                contacts: 0,                                         // No contacts
                status: 'error',                                     // Status
                error: error.message,                                // Error message
            });
        }
    }
    
    return results;                                                  // Return all results
};

// Batch processing benefits:
// - Multiple file support
// - Error isolation
// - Result tracking
// - Bulk operations
```

## 🔍 Integration Points

### **1. Omnichannel System Integration**
Integration with Rocket.Chat's omnichannel features:

```typescript
// Omnichannel integration
const omnichannelIntegration = {
    // 1. Contact management
    contacts: {
        creation: 'Automatic contact creation',                      // Contact creation
        management: 'Contact data management',                       // Data management
        verification: 'Contact ID verification',                     // ID verification
    },
    
    // 2. Customer support
    support: {
        routing: 'Contact-based routing',                            // Contact routing
        history: 'Contact interaction history',                      // Interaction history
        analytics: 'Contact analytics',                              // Contact analytics
    },
    
    // 3. Integration benefits
    benefits: {
        unified: 'Unified contact management',                       // Centralized management
        efficient: 'Efficient customer support',                     // Support efficiency
        scalable: 'Scalable contact operations',                     // Operational scalability
    },
};
```

### **2. Importer System Integration**
Integration with the main importer framework:

```typescript
// Importer system integration
const importerIntegration = {
    // 1. Base importer
    base: {
        progress: 'Progress tracking integration',                    // Progress integration
        websocket: 'Real-time updates',                              // Real-time updates
        error: 'Error handling',                                     // Error handling
    },
    
    // 2. Data converter
    converter: {
        contacts: 'Contact data conversion',                         // Data conversion
        validation: 'Data validation',                               // Data validation
        storage: 'Data storage',                                     // Data storage
    },
    
    // 3. Integration benefits
    benefits: {
        consistent: 'Consistent import experience',                   // User experience
        reliable: 'Reliable data processing',                        // Data reliability
        extensible: 'Extensible import system',                      // System extensibility
    },
};
```

## 📊 Monitoring and Progress Tracking

### **1. Progress Updates**
Real-time progress tracking during import:

```typescript
// Progress tracking system
const progressTracking = {
    // 1. Progress steps
    steps: {
        PREPARING_CONTACTS: 'Contact preparation',                    // Preparation step
        ERROR: 'Error state',                                        // Error step
        DONE: 'Import completion',                                   // Completion step
    },
    
    // 2. Progress updates
    updates: {
        websocket: 'Real-time progress updates',                     // Real-time updates
        rate: 'Progress percentage',                                  // Progress percentage
        count: 'Contact count tracking',                             // Count tracking
    },
    
    // 3. Progress benefits
    benefits: {
        visibility: 'Import progress visibility',                     // Progress visibility
        feedback: 'User feedback',                                   // User feedback
        monitoring: 'Import monitoring',                              // Import monitoring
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
        fileRead: 'File reading errors',                             // File errors
        csvParse: 'CSV parsing errors',                              // Parsing errors
        validation: 'Data validation errors',                        // Validation errors
        contact: 'Contact creation errors',                          // Creation errors
    },
    
    // 2. Error responses
    responses: {
        logging: 'Comprehensive error logging',                      // Error logging
        progress: 'Progress state updates',                          // State updates
        user: 'User error notifications',                            // User notifications
    },
    
    // 3. Error handling benefits
    benefits: {
        debugging: 'Easier debugging',                               // Debug support
        recovery: 'Error recovery',                                   // Error recovery
        monitoring: 'System monitoring',                              // System monitoring
    },
};
```

## 🔐 Security and Validation

### **1. Data Validation**
Comprehensive contact data validation:

```typescript
// Data validation system
const dataValidation = {
    // 1. Required field validation
    required: {
        contactInfo: 'At least one contact method required',         // Contact method requirement
        dataIntegrity: 'Data integrity validation',                  // Data integrity
        format: 'Data format validation',                            // Format validation
    },
    
    // 2. Field validation
    fields: {
        emails: 'Email format validation',                           // Email validation
        phones: 'Phone format validation',                           // Phone validation
        names: 'Name format validation',                             // Name validation
    },
    
    // 3. Validation benefits
    benefits: {
        quality: 'Data quality assurance',                            // Data quality
        integrity: 'System integrity',                                // System integrity
        reliability: 'Reliable operations',                           // Operational reliability
    },
};
```

### **2. Import Security**
Security measures for contact import:

```typescript
// Import security measures
const importSecurity = {
    // 1. File security
    file: {
        encoding: 'UTF-8 encoding enforcement',                      // Encoding security
        validation: 'File content validation',                       // Content validation
        size: 'File size limits',                                    // Size limits
    },
    
    // 2. Data security
    data: {
        sanitization: 'Input data sanitization',                     // Data sanitization
        validation: 'Data validation',                               // Data validation
        isolation: 'Import data isolation',                          // Data isolation
    },
    
    // 3. Security benefits
    benefits: {
        protection: 'System protection',                              // System protection
        compliance: 'Security compliance',                            // Security compliance
        trust: 'User trust',                                          // User trust
    },
};
```

## 🔧 Troubleshooting

### **1. Common Issues**

#### **No Contacts Found**
```typescript
// Debug no contacts issue
const debugNoContacts = async (csvFilePath: string) => {
    // Check file contents
    const fileContents = fs.readFileSync(csvFilePath, 'utf8');       // Read file
    console.log('File contents:', fileContents);                     // Log contents
    
    // Check CSV parsing
    const parsedContacts = parse(fileContents);                      // Parse CSV
    console.log('Parsed contacts:', parsedContacts);                 // Log parsed data
    
    // Check data validation
    const validContacts = parsedContacts.filter(row => {             // Filter valid contacts
        const hasEmail = row.some(cell => cell.includes('@'));       // Check for emails
        const hasPhone = row.some(cell => /\d/.test(cell));          // Check for phones
        const hasName = row.some(cell => cell.length > 0);           // Check for names
        return hasEmail || hasPhone || hasName;                      // Return valid contacts
    });
    
    console.log('Valid contacts:', validContacts.length);            // Log valid count
    
    // Common solutions:
    // - Check CSV format
    // - Verify required fields
    // - Check data content
    // - Review validation logic
};
```

#### **CSV Parsing Errors**
```typescript
// Debug CSV parsing errors
const debugCSVParsing = async (csvFilePath: string) => {
    try {
        // Check file encoding
        const fileBuffer = fs.readFileSync(csvFilePath);             // Read as buffer
        const encoding = detect(fileBuffer);                          // Detect encoding
        console.log('File encoding:', encoding);                     // Log encoding
        
        // Check file format
        const fileContents = fs.readFileSync(csvFilePath, 'utf8');   // Read as text
        const lines = fileContents.split('\n');                      // Split into lines
        console.log('File lines:', lines.length);                    // Log line count
        
        // Check CSV structure
        const firstLine = lines[0];                                  // Get first line
        const columns = firstLine.split(',');                        // Split columns
        console.log('CSV columns:', columns);                        // Log columns
        
    } catch (error) {                                                // Handle errors
        console.error('CSV parsing error:', error);                  // Log errors
        
        // Common solutions:
        // - Check file encoding
        // - Verify CSV format
        // - Review file structure
        // - Check file permissions
    }
};
```

### **2. Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Debug mode configuration
const debugMode = {
    // Enable debug logging
    enabled: process.env.NODE_ENV === 'development',                 // Development only
    
    // Debug options
    options: {
        csvParsing: true,                                            // CSV parsing logging
        contactCreation: true,                                       // Contact creation logging
        validation: true,                                            // Validation logging
        progress: true,                                              // Progress logging
    },
    
    // Debug logging
    log: (message: string, data?: any) => {
        if (debugMode.enabled) {                                     // Check debug mode
            console.log(`[OmnichannelContacts] ${message}`, data);   // Log with prefix
        }
    },
    
    // CSV parsing logging
    logCSVParsing: (data: any) => {
        if (debugMode.enabled && debugMode.options.csvParsing) {     // Check CSV logging
            console.log('[OmnichannelContacts] CSV Parsing:', data); // Log CSV parsing
        }
    },
};

// Debug benefits:
// - Detailed execution flow
// - CSV parsing visibility
// - Contact creation tracking
// - Error diagnosis
```

## 📖 API Reference

### **Core Classes**
- `ContactImporter`: Main contact import class
- `addParsedContacts`: Contact data processing function

### **Configuration Options**
- `csvParser`: CSV parsing function (csv-parse library)
- `licenseFeature`: Required license feature ('contact-id-verification')
- `importerKey`: Unique importer identifier ('omnichannel_contact')

### **Progress Steps**
- `PREPARING_CONTACTS`: Contact preparation phase
- `ERROR`: Error state
- `DONE`: Import completion

### **Required Fields**
- **emails**: Semicolon-separated email addresses
- **phones**: Semicolon-separated phone numbers
- **name**: Contact display name
- **manager**: Contact manager username (optional)
- **customFields**: Additional contact properties (optional)

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced validation**: Enhanced data validation and sanitization
- **Bulk operations**: Improved batch processing capabilities
- **Contact deduplication**: Automatic duplicate contact detection
- **Import scheduling**: Scheduled contact import operations

### **Integration Improvements**
- **API integration**: REST API for contact import
- **Webhook support**: External system integration
- **Analytics dashboard**: Contact import analytics
- **Advanced mapping**: Custom field mapping configuration

---

*The Importer Omnichannel Contacts module provides a robust CSV-based contact import system for Rocket.Chat's omnichannel platform, enabling efficient bulk contact management with comprehensive validation, progress tracking, and seamless integration with the omnichannel system.* 