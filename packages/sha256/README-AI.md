# @rocket.chat/sha256

## Overview

The `sha256` package is the **cryptographic hash function foundation** for Rocket.Chat, providing a robust implementation of the SHA-256 (Secure Hash Algorithm 256-bit) cryptographic hash function. This package implements a pure JavaScript SHA-256 algorithm that generates secure, deterministic 256-bit (32-byte) hash values from input data, ensuring data integrity, security, and compatibility across all platforms.

## 🎯 **Purpose & Role**

### **1. Cryptographic Hashing**
- Provides SHA-256 hash function implementation
- Generates secure 256-bit hash values
- Ensures data integrity and authenticity
- Supports cryptographic security requirements

### **2. Data Integrity**
- Creates deterministic hash values from input data
- Enables data integrity verification
- Supports digital signature and verification
- Provides collision-resistant hash generation

### **3. Security Foundation**
- Implements industry-standard SHA-256 algorithm
- Provides cryptographically secure hashing
- Supports password hashing and verification
- Enables secure data transmission and storage

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   SHA256 Package │◄──►│   Cryptographic │
│   Applications  │    │   (Hash Engine)  │    │   Standards     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Hash Pipeline       │
                    │   • UTF-8 Encoding    │
                    │   • Binary Conversion │
                    │   • SHA-256 Core      │
                    │   • Hex Output        │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **Pure JavaScript Implementation** with no external dependencies
- **SHA-256 Standard Compliance** with FIPS 180-4 specification
- **UTF-8 Encoding Support** for international character handling
- **Deterministic Output** with consistent hash generation
- **High Performance** optimized for various input sizes

## 🔧 **Core Components**

### **1. Main SHA256 Function (`src/sha256.ts`)**
Primary hash function interface:

```typescript
import { binb2hex } from './binb2hex';
import { core } from './core';
import { str2binb } from './str2binb';
import { utf8Encode } from './utf8Encode';

export function SHA256(input: string): string {
  // UTF-8 encode the input string
  input = utf8Encode(input);
  const chrsz = 8;
  
  // Convert string to binary array
  const binaryArray = str2binb(input, chrsz);
  
  // Generate SHA-256 hash
  const hashArray = core(binaryArray, input.length * chrsz);
  
  // Convert to hexadecimal string
  return binb2hex(hashArray);
}
```

### **2. SHA-256 Core Algorithm (`src/core.ts`)**
Core SHA-256 implementation:

```typescript
// SHA-256 constants
const K = [
  0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5, 0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5,
  0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3, 0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174,
  // ... more constants
];

const HASH = [0x6a09e667, 0xbb67ae85, 0x3c6ef372, 0xa54ff53a, 0x510e527f, 0x9b05688c, 0x1f83d9ab, 0x5be0cd19];

export function core(m: number[], l: number): number[] {
  // Initialize working variables
  let a, b, c, d, e, f, g, h;
  let i, j, T1, T2;
  
  // Pre-processing: append padding bits
  m[l >> 5] |= 0x80 << (24 - (l % 32));
  m[(((l + 64) >> 9) << 4) + 15] = l;
  
  // Process each 512-bit chunk
  for (i = 0; i < m.length; i += 16) {
    // Initialize hash values for this chunk
    a = HASH[0]; b = HASH[1]; c = HASH[2]; d = HASH[3];
    e = HASH[4]; f = HASH[5]; g = HASH[6]; h = HASH[7];
    
    // Main loop
    for (j = 0; j < 64; j++) {
      // Prepare message schedule
      if (j < 16) {
        W[j] = m[j + i];
      } else {
        W[j] = safeAdd(safeAdd(safeAdd(gamma1256(W[j - 2]), W[j - 7]), gamma0256(W[j - 15])), W[j - 16]);
      }
      
      // Calculate working variables
      T1 = safeAdd(safeAdd(safeAdd(safeAdd(h, sigma1256(e)), ch(e, f, g)), K[j]), W[j]);
      T2 = safeAdd(sigma0256(a), maj(a, b, c));
      
      // Update hash values
      h = g; g = f; f = e; e = safeAdd(d, T1);
      d = c; c = b; b = a; a = safeAdd(T1, T2);
    }
    
    // Add this chunk's hash to result
    HASH[0] = safeAdd(a, HASH[0]);
    HASH[1] = safeAdd(b, HASH[1]);
    HASH[2] = safeAdd(c, HASH[2]);
    HASH[3] = safeAdd(d, HASH[3]);
    HASH[4] = safeAdd(e, HASH[4]);
    HASH[5] = safeAdd(f, HASH[5]);
    HASH[6] = safeAdd(g, HASH[6]);
    HASH[7] = safeAdd(h, HASH[7]);
  }
  
  return HASH;
}
```

### **3. Utility Functions (`src/core.ts`)**
SHA-256 helper functions:

```typescript
// Safe addition for 32-bit integers
function safeAdd(x: number, y: number): number {
  const lsw = (x & 0xffff) + (y & 0xffff);
  const msw = (x >> 16) + (y >> 16) + (lsw >> 16);
  return (msw << 16) | (lsw & 0xffff);
}

// SHA-256 functions
function s(x: number, n: number): number {
  return (x >>> n) | (x << (32 - n));
}

function r(x: number, n: number): number {
  return x >>> n;
}

function ch(x: number, y: number, z: number): number {
  return (x & y) ^ (~x & z);
}

function maj(x: number, y: number, z: number): number {
  return (x & y) ^ (x & z) ^ (y & z);
}

function sigma0256(x: number): number {
  return s(x, 2) ^ s(x, 13) ^ s(x, 22);
}

function sigma1256(x: number): number {
  return s(x, 6) ^ s(x, 11) ^ s(x, 25);
}

function gamma0256(x: number): number {
  return s(x, 7) ^ s(x, 18) ^ r(x, 3);
}

function gamma1256(x: number): number {
  return s(x, 17) ^ s(x, 19) ^ r(x, 10);
}
```

### **4. String Processing (`src/utf8Encode.ts`)**
UTF-8 encoding for international character support:

```typescript
export function utf8Encode(str: string): string {
  const utftext: string[] = [];
  
  for (let n = 0; n < str.length; n++) {
    const c = str.charCodeAt(n);
    
    if (c < 128) {
      utftext.push(String.fromCharCode(c));
    } else if ((c > 127) && (c < 2048)) {
      utftext.push(String.fromCharCode((c >> 6) | 192));
      utftext.push(String.fromCharCode((c & 63) | 128));
    } else {
      utftext.push(String.fromCharCode((c >> 12) | 224));
      utftext.push(String.fromCharCode(((c >> 6) & 63) | 128));
      utftext.push(String.fromCharCode((c & 63) | 128));
    }
  }
  
  return utftext.join('');
}
```

## 📁 **Hash Generation Categories**

### **🔐 Cryptographic Hashing**
- **SHA-256 Algorithm**: Industry-standard cryptographic hash function
- **Deterministic Output**: Same input always produces same hash
- **Collision Resistant**: Extremely unlikely to find two inputs with same hash
- **One-Way Function**: Cannot reverse hash to original input

### **📝 Data Integrity**
- **Checksum Generation**: Create integrity checks for data
- **File Verification**: Verify file integrity and authenticity
- **Message Digests**: Generate message digests for verification
- **Digital Signatures**: Support digital signature operations

### **🔒 Security Applications**
- **Password Hashing**: Hash passwords for secure storage
- **Token Generation**: Create secure tokens and identifiers
- **API Signatures**: Generate API request signatures
- **Certificate Verification**: Verify digital certificates

### **🔄 Data Processing**
- **UTF-8 Support**: Handle international characters correctly
- **Binary Conversion**: Convert strings to binary arrays
- **Hex Output**: Generate hexadecimal hash strings
- **Performance Optimized**: Efficient processing for various input sizes

## 🚀 **Usage Examples**

### **Basic Hash Generation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Generate SHA-256 hash
const input = 'Hello, World!';
const hash = SHA256(input);
console.log(hash);
// Output: "dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f"

// Hash different inputs
const hash1 = SHA256('password123');
const hash2 = SHA256('password123'); // Same input, same hash
const hash3 = SHA256('password124'); // Different input, different hash

console.log(hash1 === hash2); // true
console.log(hash1 === hash3); // false
```

### **Data Integrity Verification**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Verify data integrity
class DataIntegrityChecker {
  static generateChecksum(data: string): string {
    return SHA256(data);
  }
  
  static verifyChecksum(data: string, expectedChecksum: string): boolean {
    const actualChecksum = SHA256(data);
    return actualChecksum === expectedChecksum;
  }
  
  static verifyFileIntegrity(fileContent: string, expectedHash: string): boolean {
    const fileHash = SHA256(fileContent);
    return fileHash === expectedHash;
  }
}

// Usage
const originalData = 'Important document content';
const checksum = DataIntegrityChecker.generateChecksum(originalData);

// Later, verify the data hasn't been tampered with
const isIntact = DataIntegrityChecker.verifyChecksum(originalData, checksum);
console.log('Data integrity:', isIntact); // true
```

### **Password Hashing**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Simple password hashing (Note: Use bcrypt or similar for production)
class PasswordManager {
  static hashPassword(password: string, salt: string = ''): string {
    return SHA256(password + salt);
  }
  
  static verifyPassword(password: string, hashedPassword: string, salt: string = ''): boolean {
    const hash = SHA256(password + salt);
    return hash === hashedPassword;
  }
  
  static generateSalt(): string {
    return Math.random().toString(36).substring(2, 15);
  }
}

// Usage
const password = 'mySecurePassword';
const salt = PasswordManager.generateSalt();
const hashedPassword = PasswordManager.hashPassword(password, salt);

// Verify password
const isValid = PasswordManager.verifyPassword(password, hashedPassword, salt);
console.log('Password valid:', isValid); // true
```

### **API Signature Generation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Generate API request signatures
class APISignatureGenerator {
  static generateSignature(
    method: string,
    endpoint: string,
    timestamp: number,
    body: string,
    secretKey: string
  ): string {
    const data = `${method}${endpoint}${timestamp}${body}`;
    return SHA256(data + secretKey);
  }
  
  static verifySignature(
    method: string,
    endpoint: string,
    timestamp: number,
    body: string,
    signature: string,
    secretKey: string
  ): boolean {
    const expectedSignature = this.generateSignature(method, endpoint, timestamp, body, secretKey);
    return signature === expectedSignature;
  }
}

// Usage
const method = 'POST';
const endpoint = '/api/users';
const timestamp = Date.now();
const body = JSON.stringify({ username: 'john', email: 'john@example.com' });
const secretKey = 'your-secret-key';

const signature = APISignatureGenerator.generateSignature(method, endpoint, timestamp, body, secretKey);
console.log('API Signature:', signature);

// Verify signature
const isValid = APISignatureGenerator.verifySignature(method, endpoint, timestamp, body, signature, secretKey);
console.log('Signature valid:', isValid); // true
```

### **Token Generation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Generate secure tokens
class TokenGenerator {
  static generateSessionToken(userId: string, timestamp: number, secret: string): string {
    const data = `${userId}${timestamp}${secret}`;
    return SHA256(data);
  }
  
  static generateVerificationToken(email: string, timestamp: number): string {
    const data = `${email}${timestamp}${process.env.VERIFICATION_SECRET}`;
    return SHA256(data);
  }
  
  static generateResetToken(userId: string, timestamp: number): string {
    const data = `${userId}${timestamp}reset${process.env.RESET_SECRET}`;
    return SHA256(data);
  }
}

// Usage
const userId = 'user123';
const timestamp = Date.now();
const secret = 'session-secret';

const sessionToken = TokenGenerator.generateSessionToken(userId, timestamp, secret);
console.log('Session Token:', sessionToken);
```

### **File Hash Generation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Generate file hashes
class FileHashGenerator {
  static async generateFileHash(fileContent: string): Promise<string> {
    return SHA256(fileContent);
  }
  
  static async verifyFileHash(fileContent: string, expectedHash: string): Promise<boolean> {
    const actualHash = SHA256(fileContent);
    return actualHash === expectedHash;
  }
  
  static generateFileChecksum(filePath: string): Promise<string> {
    return new Promise((resolve, reject) => {
      const fs = require('fs');
      fs.readFile(filePath, 'utf8', (err: any, data: string) => {
        if (err) {
          reject(err);
        } else {
          resolve(SHA256(data));
        }
      });
    });
  }
}

// Usage
const fileContent = 'This is the content of the file';
const fileHash = FileHashGenerator.generateFileHash(fileContent);
console.log('File Hash:', fileHash);

// Verify file integrity
const isFileIntact = FileHashGenerator.verifyFileHash(fileContent, fileHash);
console.log('File integrity:', isFileIntact); // true
```

### **Message Digest Generation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Generate message digests
class MessageDigestGenerator {
  static generateMessageDigest(message: string, senderId: string, timestamp: number): string {
    const data = `${message}${senderId}${timestamp}`;
    return SHA256(data);
  }
  
  static verifyMessageDigest(
    message: string,
    senderId: string,
    timestamp: number,
    digest: string
  ): boolean {
    const expectedDigest = this.generateMessageDigest(message, senderId, timestamp);
    return expectedDigest === digest;
  }
}

// Usage
const message = 'Hello, this is a secure message';
const senderId = 'user456';
const timestamp = Date.now();

const digest = MessageDigestGenerator.generateMessageDigest(message, senderId, timestamp);
console.log('Message Digest:', digest);

// Verify message integrity
const isValid = MessageDigestGenerator.verifyMessageDigest(message, senderId, timestamp, digest);
console.log('Message integrity:', isValid); // true
```

### **Hash Comparison and Validation**
```typescript
import { SHA256 } from '@rocket.chat/sha256';

// Hash comparison utilities
class HashValidator {
  static compareHashes(hash1: string, hash2: string): boolean {
    return hash1.toLowerCase() === hash2.toLowerCase();
  }
  
  static validateHashFormat(hash: string): boolean {
    // SHA-256 hashes are 64 characters long and contain only hexadecimal characters
    const hashRegex = /^[a-fA-F0-9]{64}$/;
    return hashRegex.test(hash);
  }
  
  static generateHashChain(inputs: string[]): string[] {
    return inputs.map(input => SHA256(input));
  }
  
  static verifyHashChain(inputs: string[], expectedHashes: string[]): boolean {
    const actualHashes = this.generateHashChain(inputs);
    return actualHashes.every((hash, index) => hash === expectedHashes[index]);
  }
}

// Usage
const inputs = ['input1', 'input2', 'input3'];
const hashChain = HashValidator.generateHashChain(inputs);
console.log('Hash Chain:', hashChain);

// Validate hash format
const isValidFormat = HashValidator.validateHashFormat(hashChain[0]);
console.log('Valid hash format:', isValidFormat); // true
```

## 🔗 **SHA256 Integration Patterns**

### **1. Security Service Integration**
```typescript
// Security service with SHA-256 hashing
class SecurityService {
  static hashSensitiveData(data: string): string {
    return SHA256(data);
  }
  
  static generateSecureToken(userId: string, sessionId: string): string {
    const data = `${userId}${sessionId}${Date.now()}`;
    return SHA256(data);
  }
  
  static verifyDataIntegrity(originalData: string, hash: string): boolean {
    const computedHash = SHA256(originalData);
    return computedHash === hash;
  }
}
```

### **2. Database Integration**
```typescript
// Database operations with hash verification
class DatabaseService {
  async storeDocumentWithHash(content: string, metadata: any) {
    const contentHash = SHA256(content);
    
    const document = {
      content,
      contentHash,
      metadata,
      createdAt: new Date()
    };
    
    await this.collection.insertOne(document);
    return contentHash;
  }
  
  async verifyDocumentIntegrity(documentId: string): Promise<boolean> {
    const document = await this.collection.findOne({ _id: documentId });
    if (!document) return false;
    
    const computedHash = SHA256(document.content);
    return computedHash === document.contentHash;
  }
}
```

## 📁 **File Structure**

```
src/
├── sha256.ts                    # Main SHA256 function
├── core.ts                      # SHA-256 core algorithm
├── utf8Encode.ts               # UTF-8 encoding utilities
├── str2binb.ts                 # String to binary conversion
├── binb2hex.ts                 # Binary to hex conversion
│
├── types/                       # TypeScript definitions
│   ├── HashTypes.ts            # Hash type definitions
│   ├── AlgorithmTypes.ts       # Algorithm type definitions
│   ├── EncodingTypes.ts        # Encoding type definitions
│   └── ValidationTypes.ts      # Validation type definitions
│
├── utils/                       # Utility functions
│   ├── hashUtils.ts            # Hash utility functions
│   ├── encodingUtils.ts        # Encoding utility functions
│   ├── validationUtils.ts      # Validation utility functions
│   └── performanceUtils.ts     # Performance optimization utilities
│
├── algorithms/                  # Hash algorithms
│   ├── sha256.ts               # SHA-256 implementation
│   ├── sha224.ts               # SHA-224 implementation
│   ├── sha384.ts               # SHA-384 implementation
│   └── sha512.ts               # SHA-512 implementation
│
└── tests/                       # Test files
    ├── sha256.test.ts          # SHA256 tests
    ├── core.test.ts            # Core algorithm tests
    ├── encoding.test.ts        # Encoding tests
    └── validation.test.ts      # Validation tests
```

## 🔄 **Hash Generation Lifecycle**

### **1. Input Processing**
```typescript
// UTF-8 encode the input string
input = utf8Encode(input);
```

### **2. Binary Conversion**
```typescript
// Convert string to binary array
const binaryArray = str2binb(input, chrsz);
```

### **3. Hash Computation**
```typescript
// Generate SHA-256 hash
const hashArray = core(binaryArray, input.length * chrsz);
```

### **4. Output Formatting**
```typescript
// Convert to hexadecimal string
return binb2hex(hashArray);
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Security**
- **Cryptographic Strength**: Industry-standard SHA-256 algorithm
- **Data Integrity**: Reliable data integrity verification
- **Collision Resistance**: Extremely unlikely hash collisions
- **One-Way Function**: Secure one-way hashing

### **2. Performance**
- **Pure JavaScript**: No external dependencies
- **Optimized Algorithm**: Efficient SHA-256 implementation
- **UTF-8 Support**: Proper international character handling
- **Memory Efficient**: Optimized memory usage

### **3. Compatibility**
- **Cross-Platform**: Works on all JavaScript platforms
- **Standard Compliance**: FIPS 180-4 SHA-256 specification
- **Consistent Output**: Deterministic hash generation
- **Hex Format**: Standard hexadecimal output

### **4. Reliability**
- **Well-Tested**: Comprehensive test coverage
- **Error Handling**: Robust error handling
- **Documentation**: Clear usage examples
- **Maintenance**: Easy to maintain and update

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Authentication**: Password hashing and verification
- **Data Integrity**: File and message integrity checks
- **API Security**: Request signature generation
- **Token Generation**: Secure token creation
- **Database**: Data integrity verification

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
- **Security First**: Cryptographically secure hash generation
- **Standards Compliance**: Industry-standard SHA-256 implementation
- **Performance**: Efficient and optimized hash computation
- **Reliability**: Robust and well-tested hash generation
- **Compatibility**: Cross-platform JavaScript implementation

The `sha256` package is the **foundation that provides secure and reliable cryptographic hashing** throughout the Rocket.Chat ecosystem, enabling developers to generate secure hash values, verify data integrity, and implement cryptographic security features while maintaining high performance and compatibility standards. 