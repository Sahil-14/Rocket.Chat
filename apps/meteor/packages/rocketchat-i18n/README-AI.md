# Rocket.Chat i18n Package - Meteor Package

## Overview

The `rocketchat-i18n` package is a comprehensive internationalization (i18n) system designed for Rocket.Chat applications. It provides multi-language support, translation management, and localization capabilities across the entire application. This package enables Rocket.Chat to serve users in their preferred language, making the platform accessible to a global audience.

## What This Package Does

### Primary Purpose
- **Multi-Language Support**: Provides translations for 50+ languages and dialects
- **Translation Management**: Centralized management of all application translations
- **Dynamic Language Loading**: Loads language files based on user preferences
- **Localization Integration**: Integrates with Rocket.Chat's tap-i18n system
- **Language File Compilation**: Automatically processes and compiles translation files

### Key Features
- **Extensive Language Coverage**: Supports languages from Afrikaans to Chinese (Traditional)
- **Automatic File Processing**: Processes JSON translation files automatically
- **Package Integration**: Integrates with additional i18n packages
- **File Size Validation**: Filters out empty or invalid translation files
- **Livechat Exclusion**: Excludes livechat-specific translations from main i18n
- **Dynamic Compilation**: Compiles translations during build process

## How It Works

### Architecture Overview
```mermaid
graph TD
    A[Package Initialization] --> B[Directory Scanning]
    B --> C[File Processing]
    C --> D[Language Detection]
    D --> E[Translation Compilation]
    E --> F[Package Integration]
    F --> G[Application Usage]
    
    H[Additional Packages] --> I[Package Scanning]
    I --> J[File Copying]
    J --> K[Main i18n Directory]
    
    L[Main i18n Files] --> M[File Validation]
    M --> N[Size Checking]
    N --> O[Content Processing]
    O --> P[Final Compilation]
```

### Core Components

#### 1. Package Configuration (`package.js`)
- **Dependencies**: Uses `rocketchat:tap-i18n` for core i18n functionality
- **File System Access**: Uses Node.js `fs` module for file operations
- **Dynamic Processing**: Processes files during package initialization

#### 2. File Processing System
- **Directory Scanning**: Scans i18n directory for translation files
- **File Validation**: Validates file size and content
- **Package Integration**: Integrates additional i18n packages
- **Content Compilation**: Compiles translations for application use

## Detailed Flow

### 1. Package Initialization Flow
```mermaid
sequenceDiagram
    participant Package as i18n Package
    participant FS as File System
    participant Directory as i18n Directory
    participant Files as Translation Files
    participant Compiler as i18n Compiler
    
    Package->>FS: Initialize file system
    Package->>Directory: Scan i18n directory
    Directory->>Files: List translation files
    Files->>Package: Return file list
    Package->>Files: Process each file
    Files->>Compiler: Compile translations
    Compiler->>Package: Final i18n bundle
```

### 2. File Processing Flow
```mermaid
sequenceDiagram
    participant Scanner as File Scanner
    participant Validator as File Validator
    participant Processor as File Processor
    participant Output as Processed Files
    
    Scanner->>Validator: File list
    Validator->>Validator: Check file size
    Validator->>Validator: Validate content
    Validator->>Processor: Valid files
    Processor->>Output: Processed translations
```

### 3. Language Integration Flow
```mermaid
graph LR
    A[Language Files] --> B[File Validation]
    B --> C[Content Processing]
    C --> D[Translation Compilation]
    D --> E[Package Integration]
    E --> F[Application Usage]
```

## Core Implementation

### Package Configuration
```javascript
// Package.js configuration
Package.describe({
    name: 'rocketchat:i18n',              // Package identifier
    version: '0.0.1',                     // Package version
    summary: 'RocketChat i18n',           // Package description
    git: '',                              // Git repository (empty for internal package)
});

// Import Node.js file system module
const fs = Npm.require('fs');

Package.onUse(function (api) {
    // Get working directory (current project directory)
    const workingDir = process.env.PWD || '.';
    
    // Define i18n directory path
    const i18nDir = `${workingDir}/packages/rocketchat-i18n/i18n`;
    
    // Process additional packages if configured
    // This allows other packages to contribute translations
    Object.keys(additionalPackages).forEach(function (current) {
        // Build full path to additional package
        const fullPath = `${workingDir}/packages/${additionalPackages[current]}`;
        
        // Scan additional package directory for translation files
        fs.readdirSync(fullPath).forEach(function (filename) {
            // Check if file is JSON and has sufficient content (> 16 bytes)
            if (filename.indexOf('.json') > -1 && fs.statSync(`${fullPath}/${filename}`).size > 16) {
                // Copy file to main i18n directory with package prefix
                fs.writeFileSync(
                    `${i18nDir}/${current}.${filename}`, 
                    fs.readFileSync(`${fullPath}/${filename}`)
                );
            }
        });
    });
    
    // Process main i18n directory files
    fs.readdirSync(i18nDir).forEach(function (filename) {
        // Check if file is JSON, not livechat-specific, and has sufficient content
        if (filename.indexOf('.json') > -1 && 
            filename.indexOf('livechat.') === -1 && 
            fs.statSync(`${i18nDir}/${filename}`).size > 16) {
            
            // Add file to Meteor package
            api.addFiles(`i18n/${filename}`);
        }
    });
    
    // Use tap-i18n package for core i18n functionality
    api.use('rocketchat:tap-i18n');
});
```

### Additional Packages Configuration
```javascript
// Configuration object for additional i18n packages
// This allows other packages to contribute translations
const additionalPackages = {
    // Example: 'package-name': 'package-directory'
    // 'rocketchat-theme': 'theme-package',
    // 'rocketchat-plugins': 'plugins-package'
};

// The system will automatically scan these packages for translation files
// and integrate them into the main i18n system
```

### File Processing Logic
```javascript
// File processing with detailed validation
fs.readdirSync(i18nDir).forEach(function (filename) {
    // Step 1: Check if file is a JSON translation file
    if (filename.indexOf('.json') > -1) {
        
        // Step 2: Exclude livechat-specific translations
        // Livechat has its own i18n system and shouldn't interfere
        if (filename.indexOf('livechat.') === -1) {
            
            // Step 3: Validate file size (minimum 16 bytes)
            // This prevents empty or corrupted files from being processed
            if (fs.statSync(`${i18nDir}/${filename}`).size > 16) {
                
                // Step 4: Add file to Meteor package
                // This makes the translation file available to the application
                api.addFiles(`i18n/${filename}`);
                
                console.log(`Added i18n file: ${filename}`);
            } else {
                console.log(`Skipped small i18n file: ${filename} (size: ${fs.statSync(`${i18nDir}/${filename}`).size} bytes)`);
            }
        } else {
            console.log(`Skipped livechat i18n file: ${filename}`);
        }
    }
});
```

### Additional Package Integration
```javascript
// Process additional packages for translation contributions
Object.keys(additionalPackages).forEach(function (current) {
    console.log(`Processing additional package: ${current}`);
    
    // Build full path to additional package
    const fullPath = `${workingDir}/packages/${additionalPackages[current]}`;
    
    // Check if package directory exists
    if (fs.existsSync(fullPath)) {
        
        // Scan package directory for translation files
        fs.readdirSync(fullPath).forEach(function (filename) {
            
            // Validate JSON files with sufficient content
            if (filename.indexOf('.json') > -1 && 
                fs.statSync(`${fullPath}/${filename}`).size > 16) {
                
                // Create target filename with package prefix
                const targetFilename = `${current}.${filename}`;
                const targetPath = `${i18nDir}/${targetFilename}`;
                
                // Copy translation file to main i18n directory
                fs.writeFileSync(targetPath, fs.readFileSync(`${fullPath}/${filename}`));
                
                console.log(`Integrated translation: ${targetFilename}`);
            }
        });
    } else {
        console.warn(`Additional package directory not found: ${fullPath}`);
    }
});
```

## Language File Structure

### Translation File Format
```json
{
  "500": "අභ්යන්තර සේවාදායකයේ දෝෂයකි",
  "#channel": "#නාලිකාව",
  "0_Errors_Only": "0 - දෝෂ පමණි",
  "12_Hour": "හෝරා 12 ඔරලෝසුව",
  "1_Errors_and_Information": "1 - දෝෂ සහ තොරතුරු",
  "24_Hour": "හෝරා 24 ඔරලෝසුව",
  "@username": "@පරිශීලකනාමය",
  "Accept": "පිළිගන්න",
  "Accounts": "ගිණුම්",
  "You_have_a_new_message": "ඔබට නව පණිවිඟයක් ඇත",
  "Your_question": "ඔබගේ ප්‍රශ්නය",
  "Your_server_link": "ඔබගේ සේවාදායක සබැඳිය"
}
```

### Supported Languages
The package supports a comprehensive range of languages:

#### Major Languages
- **English (en)**: Primary application language
- **Spanish (es)**: Spanish translations
- **French (fr)**: French translations
- **German (de)**: German translations
- **Portuguese (pt, pt-BR)**: Portuguese and Brazilian Portuguese
- **Russian (ru)**: Russian translations
- **Chinese (zh, zh-HK, zh-TW)**: Chinese, Hong Kong, and Traditional Chinese
- **Japanese (ja)**: Japanese translations
- **Korean (ko)**: Korean translations

#### Regional Variants
- **German Variants**: de-AT (Austria), de-IN (India)
- **Portuguese Variants**: pt (Portugal), pt-BR (Brazil)
- **Chinese Variants**: zh (Simplified), zh-HK (Hong Kong), zh-TW (Traditional)
- **Spanish Variants**: es (Spain), es-419 (Latin America)

#### Other Languages
- **Arabic (ar)**: Arabic translations
- **Hindi (hi, hi-IN)**: Hindi and Indian Hindi
- **Thai (th-TH)**: Thai translations
- **Vietnamese (vi-VN)**: Vietnamese translations
- **Turkish (tr)**: Turkish translations
- **Polish (pl)**: Polish translations
- **Dutch (nl)**: Dutch translations
- **Italian (it)**: Italian translations
- **Swedish (sv)**: Swedish translations
- **Norwegian (nb, nn)**: Norwegian Bokmål and Nynorsk
- **Danish (da)**: Danish translations
- **Finnish (fi)**: Finnish translations
- **Greek (el)**: Greek translations
- **Hebrew (he)**: Hebrew translations
- **Persian (fa)**: Persian/Farsi translations

## Usage Examples

### 1. Basic Package Integration
```javascript
// The package automatically initializes when included
// No additional setup required for basic functionality

// Translations are automatically loaded based on user preferences
// Users can select their preferred language in the application settings
```

### 2. Language Selection
```javascript
// Example of how users can select their language
// This is typically handled by the Rocket.Chat UI

const languageOptions = [
    { code: 'en', name: 'English' },
    { code: 'es', name: 'Español' },
    { code: 'fr', name: 'Français' },
    { code: 'de', name: 'Deutsch' },
    { code: 'zh', name: '中文' },
    { code: 'ja', name: '日本語' },
    { code: 'ko', name: '한국어' },
    { code: 'ru', name: 'Русский' }
];

// User selects language
function selectLanguage(languageCode) {
    // Update user preferences
    Meteor.call('updateUserLanguage', languageCode);
    
    // Reload application with new language
    location.reload();
}
```

### 3. Translation Usage in Components
```javascript
// Example of using translations in React components
import React from 'react';
import { TAPi18n } from 'meteor/tap:i18n';

function WelcomeMessage() {
    // Get current language
    const language = TAPi18n.getLanguage();
    
    // Get translated text
    const welcomeText = TAPi18n.__('Welcome_message');
    const languageName = TAPi18n.__('Language_name');
    
    return (
        <div className="welcome-message">
            <h1>{welcomeText}</h1>
            <p>Current language: {languageName}</p>
            <p>Language code: {language}</p>
        </div>
    );
}
```

### 4. Dynamic Translation Loading
```javascript
// Example of dynamic translation loading
function loadLanguageTranslations(languageCode) {
    // Check if language is supported
    const supportedLanguages = [
        'en', 'es', 'fr', 'de', 'zh', 'ja', 'ko', 'ru',
        'pt', 'pt-BR', 'ar', 'hi', 'th-TH', 'vi-VN', 'tr'
    ];
    
    if (supportedLanguages.includes(languageCode)) {
        // Load language-specific translations
        TAPi18n.setLanguage(languageCode);
        
        // Update application language
        document.documentElement.lang = languageCode;
        
        console.log(`Language changed to: ${languageCode}`);
    } else {
        console.warn(`Unsupported language: ${languageCode}`);
        // Fallback to English
        TAPi18n.setLanguage('en');
    }
}
```

### 5. Custom Translation Integration
```javascript
// Example of integrating custom translations
// This would be done in the additionalPackages configuration

const customTranslations = {
    'custom-theme': 'packages/custom-theme',
    'enterprise-features': 'packages/enterprise-features'
};

// The package will automatically scan these directories
// and integrate their translation files
```

## Configuration Options

### Package Dependencies
```javascript
// Required dependencies
api.use('rocketchat:tap-i18n');

// tap-i18n provides the core i18n functionality
// including language switching, translation lookup, and formatting
```

### File System Configuration
```javascript
// Working directory configuration
const workingDir = process.env.PWD || '.';

// i18n directory path
const i18nDir = `${workingDir}/packages/rocketchat-i18n/i18n`;

// Additional packages configuration
const additionalPackages = {
    // Configure additional packages here
};
```

### File Processing Options
```javascript
// File validation criteria
const fileValidation = {
    minSize: 16,                    // Minimum file size in bytes
    requiredExtension: '.json',     // Required file extension
    excludePatterns: ['livechat.'], // Patterns to exclude
    includePatterns: ['.i18n.json'] // Patterns to include
};
```

## Error Handling and Debugging

### Common Issues
1. **Missing Translation Files**: Check if language files exist
2. **File Size Issues**: Verify translation files have sufficient content
3. **Package Integration**: Check additional package configuration
4. **Language Loading**: Verify language codes are supported

### Debug Information
```javascript
// Enhanced debugging version
Package.onUse(function (api) {
    const workingDir = process.env.PWD || '.';
    const i18nDir = `${workingDir}/packages/rocketchat-i18n/i18n`;
    
    console.log('i18n Package Initialization');
    console.log('Working directory:', workingDir);
    console.log('i18n directory:', i18nDir);
    
    // Check if i18n directory exists
    if (fs.existsSync(i18nDir)) {
        console.log('i18n directory found');
        
        // List all files in directory
        const files = fs.readdirSync(i18nDir);
        console.log('Files in i18n directory:', files);
        
        // Process files with detailed logging
        files.forEach(function (filename) {
            if (filename.indexOf('.json') > -1) {
                const filePath = `${i18nDir}/${filename}`;
                const stats = fs.statSync(filePath);
                
                console.log(`Processing file: ${filename}`);
                console.log(`  Size: ${stats.size} bytes`);
                console.log(`  Path: ${filePath}`);
                
                if (filename.indexOf('livechat.') === -1 && stats.size > 16) {
                    api.addFiles(`i18n/${filename}`);
                    console.log(`  ✓ Added to package`);
                } else {
                    console.log(`  ✗ Skipped (livechat or too small)`);
                }
            }
        });
    } else {
        console.error('i18n directory not found:', i18nDir);
    }
    
    // Process additional packages
    console.log('Processing additional packages:', Object.keys(additionalPackages));
    
    Object.keys(additionalPackages).forEach(function (current) {
        const fullPath = `${workingDir}/packages/${additionalPackages[current]}`;
        
        if (fs.existsSync(fullPath)) {
            console.log(`Additional package found: ${current}`);
            
            const packageFiles = fs.readdirSync(fullPath);
            console.log(`  Files in package:`, packageFiles);
            
            packageFiles.forEach(function (filename) {
                if (filename.indexOf('.json') > -1) {
                    const filePath = `${fullPath}/${filename}`;
                    const stats = fs.statSync(filePath);
                    
                    if (stats.size > 16) {
                        const targetFilename = `${current}.${filename}`;
                        const targetPath = `${i18nDir}/${targetFilename}`;
                        
                        fs.writeFileSync(targetPath, fs.readFileSync(filePath));
                        console.log(`  ✓ Integrated: ${targetFilename}`);
                    } else {
                        console.log(`  ✗ Skipped: ${filename} (too small)`);
                    }
                }
            });
        } else {
            console.warn(`Additional package not found: ${fullPath}`);
        }
    });
    
    // Use tap-i18n
    api.use('rocketchat:tap-i18n');
    console.log('✓ tap-i18n package added');
});
```

## Performance Considerations

### File Loading Optimization
```javascript
// Optimize file processing for large translation sets
const optimizeFileProcessing = () => {
    // Process files in batches to avoid memory issues
    const batchSize = 100;
    const files = fs.readdirSync(i18nDir);
    
    for (let i = 0; i < files.length; i += batchSize) {
        const batch = files.slice(i, i + batchSize);
        
        batch.forEach(filename => {
            if (isValidTranslationFile(filename)) {
                processTranslationFile(filename);
            }
        });
        
        // Small delay between batches
        if (i + batchSize < files.length) {
            setTimeout(() => {}, 10);
        }
    }
};

// Validate translation file
const isValidTranslationFile = (filename) => {
    return filename.indexOf('.json') > -1 &&
           filename.indexOf('livechat.') === -1 &&
           fs.statSync(`${i18nDir}/${filename}`).size > 16;
};
```

### Memory Management
```javascript
// Clean up file handles and memory
const cleanupFileHandles = () => {
    // Close any open file handles
    // Clear file caches if necessary
    
    console.log('File handles cleaned up');
};

// Call cleanup when package is done
Package.onUse(function (api) {
    // ... package logic ...
    
    // Cleanup after processing
    cleanupFileHandles();
});
```

## Testing and Quality Assurance

### Testing Scenarios
1. **File Processing**: Test translation file loading
2. **Language Support**: Test different language files
3. **Package Integration**: Test additional package integration
4. **Error Handling**: Test invalid file scenarios
5. **Performance**: Test with large translation sets

### Test Implementation
```javascript
// Example test for i18n package
Tinytest.add('Rocket.Chat i18n - File Processing', function (test) {
    // Test file validation
    const isValidFile = (filename, size) => {
        return filename.indexOf('.json') > -1 &&
               filename.indexOf('livechat.') === -1 &&
               size > 16;
    };
    
    // Test valid file
    test.isTrue(isValidFile('en.i18n.json', 1000));
    
    // Test invalid file (livechat)
    test.isFalse(isValidFile('livechat.en.i18n.json', 1000));
    
    // Test invalid file (too small)
    test.isFalse(isValidFile('en.i18n.json', 10));
    
    // Test invalid file (wrong extension)
    test.isFalse(isValidFile('en.txt', 1000));
});
```

## Best Practices

### Development
1. **File Naming**: Use consistent naming conventions
2. **File Size**: Keep translation files reasonably sized
3. **Content Validation**: Validate translation content
4. **Package Integration**: Properly configure additional packages

### Production
1. **Performance Monitoring**: Monitor file loading performance
2. **Memory Usage**: Monitor memory usage during compilation
3. **Error Logging**: Implement comprehensive error logging
4. **File Validation**: Validate all translation files

### Translation Management
1. **Consistency**: Maintain consistent translation keys
2. **Quality**: Ensure translation quality and accuracy
3. **Updates**: Regular updates for new features
4. **Localization**: Consider cultural and regional differences

## Troubleshooting

### Common Issues

#### 1. Translation Files Not Loading
```javascript
// Check file existence and permissions
const checkTranslationFiles = () => {
    const workingDir = process.env.PWD || '.';
    const i18nDir = `${workingDir}/packages/rocketchat-i18n/i18n`;
    
    if (fs.existsSync(i18nDir)) {
        const files = fs.readdirSync(i18nDir);
        console.log('Available translation files:', files);
        
        files.forEach(filename => {
            if (filename.indexOf('.json') > -1) {
                const filePath = `${i18nDir}/${filename}`;
                const stats = fs.statSync(filePath);
                console.log(`${filename}: ${stats.size} bytes`);
            }
        });
    } else {
        console.error('i18n directory not found');
    }
};
```

#### 2. Additional Packages Not Integrating
```javascript
// Verify additional package configuration
const verifyAdditionalPackages = () => {
    Object.keys(additionalPackages).forEach(packageName => {
        const packagePath = `packages/${additionalPackages[packageName]}`;
        
        if (fs.existsSync(packagePath)) {
            console.log(`Package found: ${packageName}`);
            
            const files = fs.readdirSync(packagePath);
            const translationFiles = files.filter(f => f.indexOf('.json') > -1);
            console.log(`  Translation files:`, translationFiles);
        } else {
            console.warn(`Package not found: ${packagePath}`);
        }
    });
};
```

#### 3. Language Not Switching
```javascript
// Check language configuration
const checkLanguageConfig = () => {
    // Verify tap-i18n is working
    if (typeof TAPi18n !== 'undefined') {
        console.log('Current language:', TAPi18n.getLanguage());
        console.log('Available languages:', TAPi18n.getLanguages());
    } else {
        console.error('TAPi18n not available');
    }
};
```

### Debug Commands
```bash
# Check package installation
meteor list | grep rocketchat:i18n

# View package versions
meteor show rocketchat:i18n

# Check i18n directory
ls -la packages/rocketchat-i18n/i18n/

# Check file sizes
find packages/rocketchat-i18n/i18n/ -name "*.json" -exec ls -lh {} \;
```

## Future Enhancements

### Planned Features
- **Dynamic Language Loading**: Load languages on-demand
- **Translation Caching**: Implement translation caching
- **Quality Metrics**: Translation quality assessment
- **Auto-Translation**: AI-powered translation suggestions

### Integration Improvements
- **Modern i18n Standards**: Support for newer i18n formats
- **React Integration**: Better React component integration
- **Performance Optimization**: Enhanced performance features
- **Mobile Support**: Mobile-specific i18n optimizations

## Conclusion

The `rocketchat-i18n` package provides essential internationalization functionality for Rocket.Chat applications. Its comprehensive language support, automatic file processing, and integration capabilities make it a crucial component for global applications.

Understanding the package's architecture, file processing mechanisms, and configuration options is essential for developers working with Rocket.Chat's multi-language features. The package's ability to handle diverse language requirements and integrate with additional packages makes it a powerful tool for internationalization.

The package demonstrates a sophisticated approach to translation management, balancing functionality, performance, and maintainability while providing comprehensive language support for Rocket.Chat's global user base. 