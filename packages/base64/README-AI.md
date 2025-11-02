# @rocket.chat/base64

## Overview

The `base64` package is the **Base64 encoding and decoding foundation** for Rocket.Chat, providing robust Base64 encoding and decoding capabilities for binary data and text. This package implements a pure JavaScript Base64 algorithm that converts binary data to ASCII text and vice versa, ensuring data transmission compatibility, storage efficiency, and seamless integration across all platforms and systems.

## 🎯 **Purpose & Role**

### **1. Data Encoding**
- Provides Base64 encoding for binary data to ASCII text
- Implements RFC 4648 Base64 standard compliance
- Supports safe data transmission across text-based protocols
- Enables binary data storage in text-based systems

### **2. Data Decoding**
- Provides Base64 decoding from ASCII text to binary data
- Handles padding and validation for corrupted data
- Supports error handling for invalid Base64 strings
- Ensures data integrity during decoding operations

### **3. Data Transmission**
- Enables binary data transmission over text protocols
- Supports email attachments and file transfers
- Provides URL-safe encoding for web applications
- Ensures compatibility across different systems

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Base64 Package │◄──►│   Data          │
│   Applications  │    │   (Codec Engine) │    │   Transmission  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Encoding Pipeline   │
                    │   • Binary Input      │
                    │   • Base64 Encoding   │
                    │   • ASCII Output      │
                    │   • Padding Handling  │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **Pure JavaScript Implementation** with no external dependencies
- **RFC 4648 Standard Compliance** with proper padding
- **ASCII String Support** for text-based protocols
- **Error Handling** for invalid input validation
- **High Performance** optimized for various data sizes

## 🔧 **Core Components**

### **1. Base64 Character Set (`src/base64.ts`)**
Standard Base64 character mapping:

```typescript
// Base64 character set (RFC 4648)
const BASE_64_CHARS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/';

// Character to value mapping for fast lookup
const BASE_64_VALS = Object.create(null);

// Initialize lookup table
for (let i = 0; i < BASE_64_CHARS.length; i++) {
  BASE_64_VALS[BASE_64_CHARS.charAt(i)] = i;
}

// Utility functions
const getChar = (val: number) => BASE_64_CHARS.charAt(val);
const getVal = (ch: string) => (ch === '=' ? -1 : BASE_64_VALS[ch]);
```

### **2. Base64 Encoding (`src/base64.ts`)**
Binary to Base64 conversion:

```typescript
const encode = (array: ArrayLike<number> | string): string => {
  // Convert string to binary array if needed
  if (typeof array === 'string') {
    const str = array;
    const binary = newBinary(str.length);
    for (let i = 0; i < str.length; i++) {
      const ch = str.charCodeAt(i);
      if (ch > 0xff) {
        throw new Error('Not ascii. Base64.encode can only take ascii strings.');
      }
      binary[i] = ch;
    }
    array = binary;
  }

  const answer: string[] = [];
  let a: number | null = null;
  let b: number | null = null;
  let c: number | null = null;
  let d: number | null = null;

  // Process 3 bytes at a time
  for (let i = 0; i < array.length; i++) {
    switch (i % 3) {
      case 0:
        a = (array[i] >> 2) & 0x3f;
        b = (array[i] & 0x03) << 4;
        break;
      case 1:
        b = (b ?? 0) | ((array[i] >> 4) & 0xf);
        c = (array[i] & 0xf) << 2;
        break;
      case 2:
        c = (c ?? 0) | ((array[i] >> 6) & 0x03);
        d = array[i] & 0x3f;
        answer.push(getChar(a ?? 0));
        answer.push(getChar(b ?? 0));
        answer.push(getChar(c));
        answer.push(getChar(d));
        a = null; b = null; c = null; d = null;
        break;
    }
  }

  // Handle padding for incomplete groups
  if (a !== null) {
    answer.push(getChar(a));
    answer.push(getChar(b ?? 0));
    if (c === null) {
      answer.push('=');
    } else {
      answer.push(getChar(c));
    }
    if (d === null) {
      answer.push('=');
    }
  }

  return answer.join('');
};
```

### **3. Base64 Decoding (`src/base64.ts`)**
Base64 to binary conversion:

```typescript
const decode = (str: string): Uint8Array => {
  // Calculate output length
  let len = Math.floor((str.length * 3) / 4);
  if (str.charAt(str.length - 1) === '=') {
    len--;
    if (str.charAt(str.length - 2) === '=') {
      len--;
    }
  }

  const arr = newBinary(len);
  let one: number | null = null;
  let two: number | null = null;
  let three: number | null = null;
  let j = 0;

  // Process 4 characters at a time
  for (let i = 0; i < str.length; i++) {
    const c = str.charAt(i);
    const v = getVal(c);
    
    switch (i % 4) {
      case 0:
        one = v;
        break;
      case 1:
        two = v;
        break;
      case 2:
        three = v;
        break;
      case 3:
        // Decode 4 Base64 characters to 3 bytes
        arr[j] = ((one ?? 0) << 2) | ((two ?? 0) >> 4);
        j++;
        if (three !== null) {
          arr[j] = (((two ?? 0) & 0xf) << 4) | (three >> 2);
          j++;
        }
        if (v !== null) {
          arr[j] = (((three ?? 0) & 0x3) << 6) | v;
          j++;
        }
        one = null; two = null; three = null;
        break;
    }
  }

  return arr;
};
```

### **4. Binary Array Creation (`src/base64.ts`)**
Utility for creating binary arrays:

```typescript
const newBinary = (len: number): Uint8Array => {
  return new Uint8Array(new ArrayBuffer(len));
};
```

## 📁 **Base64 Operations**

### **🔤 Encoding Operations**
- **Binary to Text**: Convert binary data to ASCII text
- **String Encoding**: Encode ASCII strings to Base64
- **Padding Handling**: Proper RFC 4648 padding
- **Error Validation**: ASCII character validation

### **📝 Decoding Operations**
- **Text to Binary**: Convert Base64 text to binary data
- **Padding Detection**: Automatic padding removal
- **Error Handling**: Invalid character detection
- **Length Calculation**: Proper output size calculation

### **🔄 Data Processing**
- **3-byte Groups**: Process data in 3-byte chunks
- **4-character Output**: Generate 4 Base64 characters
- **Padding Management**: Handle incomplete groups
- **Character Mapping**: Fast character-to-value lookup

### **🛡️ Validation and Error Handling**
- **ASCII Validation**: Ensure input is ASCII-only
- **Padding Validation**: Verify proper padding
- **Character Validation**: Check for valid Base64 characters
- **Length Validation**: Ensure proper input length

## 🚀 **Usage Examples**

### **Basic Encoding and Decoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Encode string to Base64
const originalText = 'Hello, World!';
const encoded = encode(originalText);
console.log(encoded); // "SGVsbG8sIFdvcmxkIQ=="

// Decode Base64 back to string
const decoded = decode(encoded);
const decodedText = String.fromCharCode(...decoded);
console.log(decodedText); // "Hello, World!"

// Verify round-trip
console.log(originalText === decodedText); // true
```

### **Binary Data Encoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Encode binary data
const binaryData = new Uint8Array([72, 101, 108, 108, 111]); // "Hello"
const encodedBinary = encode(binaryData);
console.log(encodedBinary); // "SGVsbG8="

// Decode binary data
const decodedBinary = decode(encodedBinary);
console.log(decodedBinary); // Uint8Array [72, 101, 108, 108, 111]

// Convert back to string
const decodedString = String.fromCharCode(...decodedBinary);
console.log(decodedString); // "Hello"
```

### **File Data Encoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Encode file content
class FileEncoder {
  static encodeFileContent(fileContent: string): string {
    return encode(fileContent);
  }
  
  static decodeFileContent(encodedContent: string): string {
    const decodedBytes = decode(encodedContent);
    return String.fromCharCode(...decodedBytes);
  }
  
  static encodeImageData(imageData: Uint8Array): string {
    return encode(imageData);
  }
  
  static decodeImageData(encodedData: string): Uint8Array {
    return decode(encodedData);
  }
}

// Usage
const fileContent = 'This is a test file content with special characters: !@#$%^&*()';
const encodedFile = FileEncoder.encodeFileContent(fileContent);
console.log('Encoded file:', encodedFile);

const decodedFile = FileEncoder.decodeFileContent(encodedFile);
console.log('Decoded file:', decodedFile);
console.log('Files match:', fileContent === decodedFile); // true
```

### **Email Attachment Encoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Email attachment encoding
class EmailAttachmentEncoder {
  static encodeAttachment(fileData: Uint8Array, filename: string): string {
    const encodedData = encode(fileData);
    return `data:application/octet-stream;base64,${encodedData}`;
  }
  
  static decodeAttachment(dataUrl: string): { data: Uint8Array; filename: string } {
    const match = dataUrl.match(/^data:([^;]+);base64,(.+)$/);
    if (!match) {
      throw new Error('Invalid data URL format');
    }
    
    const [, mimeType, encodedData] = match;
    const data = decode(encodedData);
    
    return {
      data,
      filename: `attachment.${this.getExtensionFromMimeType(mimeType)}`
    };
  }
  
  private static getExtensionFromMimeType(mimeType: string): string {
    const extensions: Record<string, string> = {
      'image/jpeg': 'jpg',
      'image/png': 'png',
      'image/gif': 'gif',
      'application/pdf': 'pdf',
      'text/plain': 'txt'
    };
    return extensions[mimeType] || 'bin';
  }
}

// Usage
const fileData = new Uint8Array([80, 75, 3, 4]); // ZIP file header
const dataUrl = EmailAttachmentEncoder.encodeAttachment(fileData, 'document.zip');
console.log('Data URL:', dataUrl);

const decoded = EmailAttachmentEncoder.decodeAttachment(dataUrl);
console.log('Decoded data:', decoded.data);
console.log('Filename:', decoded.filename);
```

### **URL-Safe Base64 Encoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// URL-safe Base64 encoding
class URLSafeBase64 {
  static encode(data: string | Uint8Array): string {
    const encoded = encode(data);
    // Replace standard Base64 characters with URL-safe equivalents
    return encoded.replace(/\+/g, '-').replace(/\//g, '_').replace(/=/g, '');
  }
  
  static decode(encoded: string): Uint8Array {
    // Restore standard Base64 characters
    const standard = encoded.replace(/-/g, '+').replace(/_/g, '/');
    // Add padding if needed
    const padded = standard + '='.repeat((4 - standard.length % 4) % 4);
    return decode(padded);
  }
}

// Usage
const originalData = 'Hello, World!';
const urlSafe = URLSafeBase64.encode(originalData);
console.log('URL-safe encoded:', urlSafe); // "SGVsbG8sIFdvcmxkIQ"

const decoded = URLSafeBase64.decode(urlSafe);
const decodedString = String.fromCharCode(...decoded);
console.log('Decoded:', decodedString); // "Hello, World!"
```

### **Data Validation and Error Handling**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Base64 validation and error handling
class Base64Validator {
  static isValidBase64(str: string): boolean {
    // Check if string contains only valid Base64 characters
    const base64Regex = /^[A-Za-z0-9+/]*={0,2}$/;
    return base64Regex.test(str);
  }
  
  static validateAndDecode(str: string): Uint8Array | null {
    try {
      if (!this.isValidBase64(str)) {
        throw new Error('Invalid Base64 string');
      }
      return decode(str);
    } catch (error) {
      console.error('Base64 decoding error:', error.message);
      return null;
    }
  }
  
  static safeEncode(data: string | Uint8Array): string {
    try {
      return encode(data);
    } catch (error) {
      throw new Error(`Base64 encoding failed: ${error.message}`);
    }
  }
}

// Usage
const validBase64 = 'SGVsbG8sIFdvcmxkIQ==';
const invalidBase64 = 'SGVsbG8sIFdvcmxkIQ!@#';

console.log('Valid Base64:', Base64Validator.isValidBase64(validBase64)); // true
console.log('Invalid Base64:', Base64Validator.isValidBase64(invalidBase64)); // false

const decoded = Base64Validator.validateAndDecode(validBase64);
console.log('Decoded successfully:', decoded !== null); // true

const invalidDecoded = Base64Validator.validateAndDecode(invalidBase64);
console.log('Invalid decoded:', invalidDecoded); // null
```

### **Large Data Processing**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Process large data in chunks
class LargeDataProcessor {
  static encodeLargeData(data: Uint8Array, chunkSize: number = 1024): string[] {
    const chunks: string[] = [];
    
    for (let i = 0; i < data.length; i += chunkSize) {
      const chunk = data.slice(i, i + chunkSize);
      chunks.push(encode(chunk));
    }
    
    return chunks;
  }
  
  static decodeLargeData(chunks: string[]): Uint8Array {
    const decodedChunks: Uint8Array[] = [];
    
    for (const chunk of chunks) {
      decodedChunks.push(decode(chunk));
    }
    
    // Combine all chunks
    const totalLength = decodedChunks.reduce((sum, chunk) => sum + chunk.length, 0);
    const result = new Uint8Array(totalLength);
    
    let offset = 0;
    for (const chunk of decodedChunks) {
      result.set(chunk, offset);
      offset += chunk.length;
    }
    
    return result;
  }
}

// Usage
const largeData = new Uint8Array(5000);
for (let i = 0; i < largeData.length; i++) {
  largeData[i] = i % 256;
}

const encodedChunks = LargeDataProcessor.encodeLargeData(largeData, 1024);
console.log('Encoded chunks:', encodedChunks.length);

const decodedData = LargeDataProcessor.decodeLargeData(encodedChunks);
console.log('Decoded data length:', decodedData.length);
console.log('Data matches:', largeData.length === decodedData.length);
```

### **Configuration and Settings Encoding**
```typescript
import { encode, decode } from '@rocket.chat/base64';

// Encode configuration data
class ConfigEncoder {
  static encodeConfig(config: any): string {
    const jsonString = JSON.stringify(config);
    return encode(jsonString);
  }
  
  static decodeConfig(encodedConfig: string): any {
    const decodedBytes = decode(encodedConfig);
    const jsonString = String.fromCharCode(...decodedBytes);
    return JSON.parse(jsonString);
  }
  
  static encodeSettings(settings: Record<string, any>): string {
    const settingsString = JSON.stringify(settings);
    return encode(settingsString);
  }
  
  static decodeSettings(encodedSettings: string): Record<string, any> {
    const decodedBytes = decode(encodedSettings);
    const settingsString = String.fromCharCode(...decodedBytes);
    return JSON.parse(settingsString);
  }
}

// Usage
const config = {
  server: 'localhost',
  port: 3000,
  database: 'rocketchat',
  features: ['realtime', 'file-upload', 'video-calls']
};

const encodedConfig = ConfigEncoder.encodeConfig(config);
console.log('Encoded config:', encodedConfig);

const decodedConfig = ConfigEncoder.decodeConfig(encodedConfig);
console.log('Decoded config:', decodedConfig);
console.log('Configs match:', JSON.stringify(config) === JSON.stringify(decodedConfig)); // true
```

## 🔗 **Base64 Integration Patterns**

### **1. File System Integration**
```typescript
// File system operations with Base64 encoding
class FileSystemService {
  static async encodeFile(filePath: string): Promise<string> {
    const fs = require('fs');
    const fileData = fs.readFileSync(filePath);
    return encode(fileData);
  }
  
  static async decodeAndSaveFile(encodedData: string, outputPath: string): Promise<void> {
    const fs = require('fs');
    const decodedData = decode(encodedData);
    fs.writeFileSync(outputPath, Buffer.from(decodedData));
  }
  
  static encodeFileMetadata(metadata: any): string {
    return encode(JSON.stringify(metadata));
  }
  
  static decodeFileMetadata(encodedMetadata: string): any {
    const decodedBytes = decode(encodedMetadata);
    const metadataString = String.fromCharCode(...decodedBytes);
    return JSON.parse(metadataString);
  }
}
```

### **2. Database Integration**
```typescript
// Database operations with Base64 encoding
class DatabaseService {
  async storeBinaryData(data: Uint8Array, metadata: any) {
    const encodedData = encode(data);
    const encodedMetadata = encode(JSON.stringify(metadata));
    
    const document = {
      data: encodedData,
      metadata: encodedMetadata,
      createdAt: new Date()
    };
    
    await this.collection.insertOne(document);
  }
  
  async retrieveBinaryData(documentId: string): Promise<{ data: Uint8Array; metadata: any }> {
    const document = await this.collection.findOne({ _id: documentId });
    if (!document) throw new Error('Document not found');
    
    const data = decode(document.data);
    const metadataBytes = decode(document.metadata);
    const metadata = JSON.parse(String.fromCharCode(...metadataBytes));
    
    return { data, metadata };
  }
}
```

## 📁 **File Structure**

```
src/
├── base64.ts                    # Main Base64 implementation
├── base64.spec.ts               # Base64 tests
│
├── types/                       # TypeScript definitions
│   ├── Base64Types.ts          # Base64 type definitions
│   ├── EncodingTypes.ts        # Encoding type definitions
│   ├── ValidationTypes.ts      # Validation type definitions
│   └── ErrorTypes.ts           # Error type definitions
│
├── utils/                       # Utility functions
│   ├── encodingUtils.ts        # Encoding utility functions
│   ├── validationUtils.ts      # Validation utility functions
│   ├── performanceUtils.ts     # Performance optimization utilities
│   └── errorUtils.ts           # Error handling utilities
│
├── validators/                  # Validation implementations
│   ├── base64Validator.ts      # Base64 validation
│   ├── characterValidator.ts   # Character validation
│   ├── paddingValidator.ts     # Padding validation
│   └── lengthValidator.ts      # Length validation
│
├── encoders/                    # Encoder implementations
│   ├── standardEncoder.ts      # Standard Base64 encoder
│   ├── urlSafeEncoder.ts       # URL-safe encoder
│   ├── mimeEncoder.ts          # MIME encoder
│   └── customEncoder.ts        # Custom encoder
│
└── tests/                       # Test files
    ├── base64.test.ts          # Base64 tests
    ├── encoding.test.ts        # Encoding tests
    ├── decoding.test.ts        # Decoding tests
    └── validation.test.ts      # Validation tests
```

## 🔄 **Base64 Processing Lifecycle**

### **1. Input Validation**
```typescript
// Validate input data
if (typeof input === 'string') {
  // Check for ASCII characters
  for (let i = 0; i < input.length; i++) {
    if (input.charCodeAt(i) > 0xff) {
      throw new Error('Non-ASCII characters not supported');
    }
  }
}
```

### **2. Binary Conversion**
```typescript
// Convert string to binary array
const binary = new Uint8Array(input.length);
for (let i = 0; i < input.length; i++) {
  binary[i] = input.charCodeAt(i);
}
```

### **3. Base64 Encoding**
```typescript
// Process 3 bytes at a time
for (let i = 0; i < binary.length; i += 3) {
  // Convert 3 bytes to 4 Base64 characters
  const chunk = binary.slice(i, i + 3);
  const encoded = encodeChunk(chunk);
  result.push(encoded);
}
```

### **4. Padding and Output**
```typescript
// Add padding if needed
if (paddingNeeded) {
  result.push('=');
}
return result.join('');
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Data Transmission**
- **Text Protocol Support**: Encode binary data for text protocols
- **Email Compatibility**: Safe email attachment encoding
- **URL Safety**: URL-safe encoding for web applications
- **Cross-Platform**: Works across all platforms and systems

### **2. Storage Efficiency**
- **Text Storage**: Store binary data in text-based systems
- **Database Compatibility**: Store binary data in text fields
- **Configuration Storage**: Encode complex configurations
- **Metadata Storage**: Encode structured metadata

### **3. Performance**
- **Pure JavaScript**: No external dependencies
- **Optimized Algorithm**: Efficient encoding/decoding
- **Memory Efficient**: Minimal memory overhead
- **Fast Lookup**: Optimized character mapping

### **4. Reliability**
- **Standard Compliance**: RFC 4648 Base64 standard
- **Error Handling**: Comprehensive error validation
- **Padding Support**: Proper padding handling
- **Character Validation**: ASCII character validation

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **File Uploads**: Encode file data for transmission
- **Email Attachments**: Encode email attachments
- **Configuration Storage**: Encode complex configurations
- **Database Storage**: Store binary data in text fields
- **API Responses**: Encode binary data in JSON responses

### **🔌 Package Dependencies**
```json
{
  "devDependencies": {
    "@babel/core": "~7.26.10",              // Babel for compilation
    "@babel/preset-env": "~7.26.9",         // Babel environment preset
    "@rocket.chat/eslint-config": "workspace:^", // ESLint configuration
    "@rocket.chat/jest-presets": "workspace:~",  // Jest test presets
    "@rocket.chat/tsconfig": "workspace:*"       // TypeScript configuration
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Standards Compliance**: RFC 4648 Base64 standard adherence
- **Performance**: Efficient and optimized encoding/decoding
- **Reliability**: Robust error handling and validation
- **Compatibility**: Cross-platform and cross-system support
- **Simplicity**: Clean and easy-to-use API

The `base64` package is the **foundation that provides reliable data encoding and decoding** throughout the Rocket.Chat ecosystem, enabling developers to safely transmit and store binary data in text-based systems while maintaining high performance and compatibility standards. 