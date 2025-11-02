# ECDH (Elliptic Curve Diffie-Hellman) Module Documentation

## Overview
The **ECDH (Elliptic Curve Diffie-Hellman)** module provides cryptographic key exchange functionality for secure communication establishment. This module implements modern elliptic curve cryptography using the X25519 algorithm with Sodium-Plus library, providing the cryptographic foundation for secure messaging with performance-optimized implementations and perfect forward secrecy.

## 🏗️ **Architecture & Structure**

### **Core Components**

#### **Main Session Class (`Session.ts`)**
- **Purpose**: Primary ECDH implementation using X25519 elliptic curve
- **Size**: 70 lines of focused cryptographic operations
- **Dependencies**: `sodium-plus` library for secure cryptographic primitives

#### **Client-Side Implementation (`/client/`)**
- **`ClientSession.ts`** - Client-specific ECDH session management (27 lines)
- Browser-compatible cryptographic operations
- Integration with web-based encryption systems

---

## 🔐 **Core ECDH Implementation**

### **1. Session Class Architecture**

#### **Session Class Structure**
```typescript
export class Session {
    // Encoding configurations
    protected readonly stringFormatKey: BufferEncoding = 'base64';
    protected readonly stringFormatEncryptedData: BufferEncoding = 'base64';
    protected readonly stringFormatRawData: BufferEncoding = 'base64';
    
    // Cryptographic keys
    protected decryptKey: CryptographyKey;   // Derived shared secret for decryption
    protected encryptKey: CryptographyKey;   // Derived shared secret for encryption
    protected secretKey: X25519SecretKey;    // Private key for key exchange
    public publicKey: X25519PublicKey;       // Public key shared with peers
    
    // Sodium instance (singleton)
    private static sodium: SodiumPlus | undefined;
}
```

#### **Key Features**
- **X25519 Elliptic Curve**: Modern, high-performance elliptic curve
- **Sodium-Plus Integration**: Secure, audited cryptographic library
- **Configurable Encoding**: Flexible encoding for different use cases
- **Singleton Pattern**: Efficient sodium instance management

### **2. Cryptographic Operations**

#### **Key Exchange Process**
```typescript
// 1. Generate X25519 keypair
const keyPair = await sodium.crypto_box_keypair();
this.secretKey = keyPair.secretKey;  // Keep private
this.publicKey = keyPair.publicKey;  // Share with peer

// 2. Derive shared secret from peer's public key
const sharedSecret = await sodium.crypto_box_beforenm(
    peerPublicKey,
    this.secretKey
);

// 3. Derive encryption/decryption keys from shared secret
this.encryptKey = await sodium.crypto_kdf_derive_from_key(
    32,           // Key length
    1,            // Subkey ID for encryption
    'messaging',  // Context
    sharedSecret
);

this.decryptKey = await sodium.crypto_kdf_derive_from_key(
    32,           // Key length
    2,            // Subkey ID for decryption
    'messaging',  // Context
    sharedSecret
);
```

#### **Public Key Management**
```typescript
// Convert public key to string for transmission
get publicKeyString(): string {
    return this.publicKey.toString(this.stringFormatKey);
}

// Parse public key from string
publicKeyFromString(text: string): X25519PublicKey {
    return new X25519PublicKey(Buffer.from(text, this.stringFormatKey));
}
```

### **3. Encryption/Decryption Operations**

#### **Message Encryption**
```typescript
async encrypt(plaintext: string | Buffer): Promise<string> {
    const sodium = await this.sodium();
    
    // Generate random nonce for this message
    const nonce = await sodium.randombytes_buf(24);
    
    // Convert input to buffer if needed
    const buffer = Buffer.isBuffer(plaintext) ? plaintext : Buffer.from(plaintext);
    
    // Encrypt using secret box (authenticated encryption)
    const ciphertext = await sodium.crypto_secretbox(
        Buffer.from(buffer).toString(this.stringFormatRawData),
        nonce,
        this.encryptKey
    );
    
    // Combine nonce + ciphertext for transmission
    const combined = Buffer.concat([nonce, ciphertext]);
    
    return combined.toString(this.stringFormatEncryptedData);
}
```

#### **Message Decryption**
```typescript
async decrypt(data: string | Buffer): Promise<string> {
    const sodium = await this.sodium();
    
    // Parse combined nonce + ciphertext
    const buffer = Buffer.from(
        Buffer.isBuffer(data) ? data.toString() : data, 
        this.stringFormatEncryptedData
    );
    
    // Extract nonce (first 24 bytes) and ciphertext
    const nonce = buffer.slice(0, 24);
    const ciphertext = buffer.slice(24);
    
    // Decrypt and verify authentication
    const decrypted = await sodium.crypto_secretbox_open(
        ciphertext,
        nonce,
        this.decryptKey
    );
    
    // Convert back to string
    return Buffer.from(decrypted.toString(), this.stringFormatRawData).toString();
}
```

#### **Buffer-Level Operations**
```typescript
// Encrypt to buffer (for binary data)
async encryptToBuffer(plaintext: string | Buffer): Promise<Buffer> {
    const sodium = await this.sodium();
    const nonce = await sodium.randombytes_buf(24);
    
    const buffer = Buffer.isBuffer(plaintext) ? plaintext : Buffer.from(plaintext);
    const ciphertext = await sodium.crypto_secretbox(
        Buffer.from(buffer).toString(this.stringFormatRawData),
        nonce,
        this.encryptKey
    );
    
    return Buffer.concat([nonce, ciphertext]);
}

// Decrypt from buffer (for binary data)
async decryptToBuffer(data: string | Buffer): Promise<Buffer> {
    const sodium = await this.sodium();
    const buffer = Buffer.from(
        Buffer.isBuffer(data) ? data.toString() : data, 
        this.stringFormatEncryptedData
    );
    
    const decrypted = await sodium.crypto_secretbox_open(
        buffer.slice(24),
        buffer.slice(0, 24),
        this.decryptKey
    );
    
    return Buffer.from(decrypted.toString(), this.stringFormatRawData);
}
```

---

## 🔧 **Technical Implementation Details**

### **1. Sodium-Plus Integration**

#### **Lazy Initialization Pattern**
```typescript
// Singleton sodium instance for performance
async sodium(): Promise<SodiumPlus> {
    if (!Session.sodium) {
        // Auto-detect best available backend
        Session.sodium = await SodiumPlus.auto();
    }
    
    return Session.sodium;
}
```

#### **Cryptographic Primitives Used**
- **`crypto_box_keypair()`**: X25519 key generation
- **`crypto_box_beforenm()`**: Shared secret computation  
- **`crypto_secretbox()`**: Authenticated encryption (XSalsa20-Poly1305)
- **`crypto_secretbox_open()`**: Authenticated decryption
- **`randombytes_buf()`**: Cryptographically secure random numbers
- **`crypto_kdf_derive_from_key()`**: Key derivation function

### **2. Security Properties**

#### **X25519 Algorithm Benefits**
```javascript
const X25519_PROPERTIES = {
    // Security strength
    securityLevel: 128,        // bits of security
    publicKeySize: 32,         // bytes
    privateKeySize: 32,        // bytes
    sharedSecretSize: 32,      // bytes
    
    // Performance characteristics  
    keyGeneration: 'fast',     // ~0.1ms on modern hardware
    sharedSecretComputation: 'fast', // ~0.2ms on modern hardware
    
    // Security properties
    forwardSecrecy: true,      // New keys for each session
    quantumResistant: false,   // Vulnerable to quantum computers
    sideChannelResistant: true // Constant-time implementation
};
```

#### **Authentication and Integrity**
```javascript
// XSalsa20-Poly1305 provides:
const AUTHENTICATED_ENCRYPTION = {
    encryption: 'XSalsa20',    // Stream cipher
    authentication: 'Poly1305', // MAC algorithm
    nonceSize: 24,             // bytes (192 bits)
    tagSize: 16,               // bytes (128 bits)
    properties: [
        'confidentiality',      // Data is encrypted
        'authenticity',         // Data origin verified
        'integrity',           // Tampering detected
        'nonce_reuse_safe': false // Nonce must be unique
    ]
};
```

### **3. Encoding Strategy**

#### **Multiple Encoding Formats**
```typescript
// Different encodings for different purposes
const ENCODING_STRATEGY = {
    // Key exchange encoding (size not critical)
    stringFormatKey: 'base64',
    
    // Encrypted data encoding (optimize for size)
    stringFormatEncryptedData: 'base64',
    
    // Raw data encoding (preserve unicode)
    stringFormatRawData: 'base64'
};
```

#### **Rationale for Base64**
- **Compatibility**: Works across all transport mechanisms
- **Size Efficiency**: ~33% overhead (acceptable for key exchange)
- **Character Safety**: No special characters requiring escaping
- **Standard Support**: Built-in browser and Node.js support

---

## 🚀 **Usage Examples**

### **1. Basic Key Exchange**

#### **Peer-to-Peer Session Setup**
```typescript
// Alice creates session and shares public key
const aliceSession = new Session();
await aliceSession.generateKeys();
const alicePublicKey = aliceSession.publicKeyString;

// Bob creates session and shares public key  
const bobSession = new Session();
await bobSession.generateKeys();
const bobPublicKey = bobSession.publicKeyString;

// Both sides compute shared secret
await aliceSession.computeSharedSecret(bobSession.publicKeyFromString(bobPublicKey));
await bobSession.computeSharedSecret(aliceSession.publicKeyFromString(alicePublicKey));

// Now both can encrypt/decrypt messages
const message = "Hello, secure world!";
const encrypted = await aliceSession.encrypt(message);
const decrypted = await bobSession.decrypt(encrypted);

console.log(decrypted); // "Hello, secure world!"
```

### **2. Integration with E2E System**

#### **E2E Room Key Exchange**
```typescript
class E2EKeyExchange {
    private ecdh: Session;
    
    async initializeKeyExchange() {
        this.ecdh = new Session();
        await this.ecdh.generateKeys();
        
        // Share public key with room members
        await this.broadcastPublicKey(this.ecdh.publicKeyString);
    }
    
    async establishSharedSecret(peerPublicKey: string) {
        const peerKey = this.ecdh.publicKeyFromString(peerPublicKey);
        await this.ecdh.computeSharedSecret(peerKey);
        
        // Shared secret is now available for message encryption
        return this.ecdh.getSharedSecret();
    }
    
    async securelyExchangeRoomKey(roomKey: CryptoKey, peerId: string) {
        // Export room key for secure transmission
        const roomKeyData = await crypto.subtle.exportKey('raw', roomKey);
        
        // Encrypt room key using ECDH shared secret
        const encryptedRoomKey = await this.ecdh.encrypt(roomKeyData);
        
        // Send to peer via secure channel
        await this.sendToPeer(peerId, {
            type: 'room_key_exchange',
            encryptedKey: encryptedRoomKey
        });
    }
}
```

### **3. Client-Side Implementation**

#### **Browser-Compatible Usage**
```typescript
// ClientSession for browser environments
class ClientSession extends Session {
    // Override sodium initialization for browser
    async sodium(): Promise<SodiumPlus> {
        if (!Session.sodium) {
            // Use browser-compatible backend
            Session.sodium = await SodiumPlus.auto({
                backend: 'libsodium-wrappers'
            });
        }
        
        return Session.sodium;
    }
    
    // Additional client-specific methods
    async persistSession(): Promise<void> {
        // Store session keys in browser storage
        const sessionData = {
            publicKey: this.publicKeyString,
            encryptedPrivateKey: await this.encryptPrivateKey()
        };
        
        localStorage.setItem('ecdh_session', JSON.stringify(sessionData));
    }
    
    async restoreSession(): Promise<boolean> {
        try {
            const sessionData = JSON.parse(localStorage.getItem('ecdh_session') || '{}');
            
            if (sessionData.publicKey && sessionData.encryptedPrivateKey) {
                await this.loadFromStorage(sessionData);
                return true;
            }
        } catch (error) {
            console.error('Failed to restore ECDH session:', error);
        }
        
        return false;
    }
}
```

---

## 🛡️ **Security Considerations**

### **1. Perfect Forward Secrecy**

#### **Ephemeral Key Strategy**
```typescript
class EphemeralECDH {
    private sessions: Map<string, Session> = new Map();
    
    async createEphemeralSession(sessionId: string): Promise<Session> {
        // Create new session with fresh keys
        const session = new Session();
        await session.generateKeys();
        
        // Store temporarily
        this.sessions.set(sessionId, session);
        
        // Auto-cleanup after use
        setTimeout(() => {
            this.destroySession(sessionId);
        }, 5 * 60 * 1000); // 5 minutes
        
        return session;
    }
    
    destroySession(sessionId: string): void {
        const session = this.sessions.get(sessionId);
        
        if (session) {
            // Securely overwrite key material
            session.secureWipe();
            this.sessions.delete(sessionId);
        }
    }
}
```

### **2. Nonce Management**

#### **Nonce Uniqueness Guarantee**
```typescript
class NonceManager {
    private usedNonces: Set<string> = new Set();
    private readonly maxNonces = 10000; // Prevent memory growth
    
    async generateUniqueNonce(): Promise<Buffer> {
        let nonce: Buffer;
        let nonceString: string;
        
        do {
            const sodium = await SodiumPlus.auto();
            nonce = await sodium.randombytes_buf(24);
            nonceString = nonce.toString('base64');
        } while (this.usedNonces.has(nonceString));
        
        // Track usage
        this.usedNonces.add(nonceString);
        
        // Prevent memory growth
        if (this.usedNonces.size > this.maxNonces) {
            this.usedNonces.clear();
        }
        
        return nonce;
    }
}
```

### **3. Key Validation**

#### **Public Key Verification**
```typescript
async validatePublicKey(publicKeyString: string): Promise<boolean> {
    try {
        // Parse public key
        const publicKey = this.publicKeyFromString(publicKeyString);
        
        // Verify key format and size
        if (publicKey.length !== 32) {
            return false;
        }
        
        // Check for weak keys (all zeros, all ones, etc.)
        const keyBytes = new Uint8Array(publicKey);
        
        const isAllZeros = keyBytes.every(byte => byte === 0);
        const isAllOnes = keyBytes.every(byte => byte === 255);
        
        if (isAllZeros || isAllOnes) {
            return false;
        }
        
        return true;
    } catch (error) {
        return false;
    }
}
```

---

## ⚡ **Performance Optimization**

### **1. Precomputed Shared Secrets**

#### **Batch Key Exchange**
```typescript
class BatchECDH {
    private precomputedSecrets: Map<string, CryptographyKey> = new Map();
    
    async precomputeSharedSecrets(peerPublicKeys: string[]): Promise<void> {
        const sodium = await this.sodium();
        
        // Batch process multiple key exchanges
        const computations = peerPublicKeys.map(async (peerKeyString) => {
            try {
                const peerKey = this.publicKeyFromString(peerKeyString);
                const sharedSecret = await sodium.crypto_box_beforenm(
                    peerKey,
                    this.secretKey
                );
                
                this.precomputedSecrets.set(peerKeyString, sharedSecret);
            } catch (error) {
                console.error('Failed to precompute shared secret:', error);
            }
        });
        
        await Promise.all(computations);
    }
    
    async fastEncrypt(message: string, peerPublicKey: string): Promise<string> {
        // Use precomputed shared secret if available
        const sharedSecret = this.precomputedSecrets.get(peerPublicKey);
        
        if (sharedSecret) {
            return this.encryptWithSharedSecret(message, sharedSecret);
        }
        
        // Fallback to standard encryption
        return this.encrypt(message);
    }
}
```

### **2. Memory Management**

#### **Secure Memory Cleanup**
```typescript
class SecureSession extends Session {
    async secureWipe(): Promise<void> {
        // Overwrite sensitive key material
        if (this.secretKey) {
            await this.overwriteKey(this.secretKey);
        }
        
        if (this.encryptKey) {
            await this.overwriteKey(this.encryptKey);
        }
        
        if (this.decryptKey) {
            await this.overwriteKey(this.decryptKey);
        }
    }
    
    private async overwriteKey(key: CryptographyKey): Promise<void> {
        try {
            // Multiple overwrites for security
            for (let i = 0; i < 3; i++) {
                const randomData = await this.sodium().randombytes_buf(key.length);
                // Overwrite key memory (platform-dependent)
                await this.overwriteMemory(key, randomData);
            }
        } catch (error) {
            console.error('Failed to securely wipe key:', error);
        }
    }
}
```

---

## 🔍 **Integration Patterns**

### **1. With WebRTC**

#### **Secure WebRTC Signaling**
```typescript
class SecureWebRTCSignaling {
    private ecdh: Session;
    
    async initializeSecureSignaling(): Promise<void> {
        this.ecdh = new Session();
        await this.ecdh.generateKeys();
        
        // Exchange public keys via signaling server
        await this.exchangePublicKeys();
    }
    
    async sendSecureOffer(offer: RTCSessionDescriptionInit): Promise<void> {
        const encryptedOffer = await this.ecdh.encrypt(JSON.stringify(offer));
        
        await this.signaling.send({
            type: 'secure_offer',
            data: encryptedOffer
        });
    }
    
    async handleSecureAnswer(encryptedAnswer: string): Promise<RTCSessionDescriptionInit> {
        const answerJson = await this.ecdh.decrypt(encryptedAnswer);
        return JSON.parse(answerJson);
    }
}
```

### **2. With File Encryption**

#### **Secure File Key Exchange**
```typescript
class SecureFileSharing {
    async shareEncryptedFile(file: File, recipientPublicKey: string): Promise<{
        encryptedFile: ArrayBuffer;
        encryptedKey: string;
    }> {
        // Generate random file encryption key
        const fileKey = await crypto.subtle.generateKey(
            { name: 'AES-GCM', length: 256 },
            true,
            ['encrypt', 'decrypt']
        );
        
        // Encrypt file with AES
        const encryptedFile = await this.encryptFile(file, fileKey);
        
        // Encrypt file key with ECDH
        const ecdh = new Session();
        await ecdh.computeSharedSecret(ecdh.publicKeyFromString(recipientPublicKey));
        
        const fileKeyData = await crypto.subtle.exportKey('raw', fileKey);
        const encryptedKey = await ecdh.encrypt(fileKeyData);
        
        return { encryptedFile, encryptedKey };
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Post-Quantum Cryptography**
- **Kyber Integration**: Quantum-resistant key exchange
- **Hybrid Mode**: Classical + post-quantum for transition period
- **Algorithm Agility**: Support multiple algorithms simultaneously

### **2. Hardware Security Module (HSM) Support**
- **Hardware Key Storage**: Secure key generation and storage
- **TPM Integration**: Trusted Platform Module support
- **Smart Card Support**: Hardware token integration

### **3. Advanced Features**
- **Multi-Party Key Exchange**: Secure group key agreement
- **Key Ratcheting**: Automatic key rotation for forward secrecy
- **Identity Binding**: Link keys to verified identities

---

*The ECDH module provides the cryptographic foundation for secure communication establishment, enabling perfect forward secrecy and authenticated encryption for all sensitive data exchanges within Rocket.Chat.*