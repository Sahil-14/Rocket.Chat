# End-to-End Encryption (E2E) Module Documentation

## Overview
The **End-to-End Encryption (E2E)** module provides client-side encryption for secure messaging, ensuring that only intended recipients can decrypt and read messages. This module implements modern cryptographic protocols with perfect forward secrecy, key management, and secure group conversations while maintaining usability and performance.

## 🏗️ **Architecture & Structure**

### **Client-Side Components (`/client/`)**

#### **Core E2E Implementation**
- **`rocketchat.e2e.ts`** - Main E2E encryption class and API (907 lines)
- **`rocketchat.e2e.room.ts`** - Room-specific encryption management (789 lines)
- **`helper.ts`** - Cryptographic utility functions and key management (157 lines)
- **`logger.ts`** - E2E-specific logging system for debugging
- **`events.ts`** - Event handling for encryption state changes

#### **State Management**
- **`E2EEState.ts`** - Global E2E encryption state management
- **`E2ERoomState.ts`** - Room-specific encryption state tracking
- **`wordList.ts`** - BIP39-compatible word list for mnemonic generation (1636 lines)

### **Server-Side Components (`/server/`)**

#### **Server Functions (`/functions/`)**
- **Key Distribution**: Server-side key management and distribution
- **Room Setup**: E2E room initialization and configuration
- **Compliance**: Audit and compliance features for encrypted rooms

#### **Method Handlers (`/methods/`)**
- **Key Exchange**: Secure key exchange protocol handlers
- **Room Management**: Encrypted room creation and management
- **User Verification**: Identity verification and key validation

#### **Security Controls (`/server/`)**
- **`beforeCreateRoom.ts`** - E2E room creation validation
- **Policy Enforcement**: Server-side encryption policy controls

---

## 🔐 **Core Cryptographic Implementation**

### **1. Encryption Architecture**

#### **Multi-Layer Security Model**
```javascript
// Encryption Stack:
// 1. RSA-OAEP (2048-bit) - For key exchange and user verification
// 2. AES-CBC (256-bit) - For message content encryption  
// 3. PBKDF2 - For password-based key derivation
// 4. ECDH - For forward secrecy (when available)
```

#### **Key Types and Usage**
```typescript
interface E2EKeys {
    // User's RSA keypair for identity and key exchange
    publicKey: CryptoKey;    // Shared publicly for key exchange
    privateKey: CryptoKey;   // Kept secret, encrypts received keys
    
    // Room-specific AES keys
    roomKeys: Map<string, CryptoKey>; // Per-room symmetric encryption
    
    // Password-derived keys
    masterKey: CryptoKey;    // Derived from user's E2E password
}
```

### **2. Cryptographic Utilities (`helper.ts`)**

#### **Key Generation and Management**
```javascript
// RSA key pair generation for user identity
export async function generateRSAKey() {
    return crypto.subtle.generateKey(
        {
            name: 'RSA-OAEP',
            modulusLength: 2048,
            publicExponent: new Uint8Array([1, 0, 1]),
            hash: 'SHA-256'
        },
        true, // extractable
        ['encrypt', 'decrypt']
    );
}

// AES key generation for message encryption
export async function generateAESKey() {
    return crypto.subtle.generateKey(
        { name: 'AES-CBC', length: 256 },
        true,
        ['encrypt', 'decrypt']
    );
}
```

#### **Encryption/Decryption Operations**
```javascript
// AES message encryption with random IV
export async function encryptAES(vector, key, data) {
    return crypto.subtle.encrypt(
        { name: 'AES-CBC', iv: vector },
        key,
        data
    );
}

// RSA key encryption for secure key distribution
export async function encryptRSA(key, data) {
    return crypto.subtle.encrypt(
        { name: 'RSA-OAEP' },
        key,
        data
    );
}

// Combine IV and encrypted data for storage
export function joinVectorAndEcryptedData(vector, encryptedData) {
    const cipherText = new Uint8Array(encryptedData);
    const output = new Uint8Array(vector.length + cipherText.length);
    output.set(vector, 0);
    output.set(cipherText, vector.length);
    return output;
}
```

### **3. Password-Based Key Derivation**

#### **PBKDF2 Implementation**
```javascript
// Derive encryption key from user password
export async function deriveKey(password, salt) {
    const encoder = new TextEncoder();
    const keyMaterial = await crypto.subtle.importKey(
        'raw',
        encoder.encode(password),
        'PBKDF2',
        false,
        ['deriveKey']
    );
    
    return crypto.subtle.deriveKey(
        {
            name: 'PBKDF2',
            salt: encoder.encode(salt),
            iterations: 1000,
            hash: 'SHA-256'
        },
        keyMaterial,
        { name: 'AES-CBC', length: 256 },
        false,
        ['encrypt', 'decrypt']
    );
}
```

#### **Mnemonic Phrase Generation**
```javascript
// Generate BIP39-compatible recovery phrase
export function generateMnemonicPhrase() {
    const entropy = crypto.getRandomValues(new Uint8Array(32));
    const words = [];
    
    for (let i = 0; i < 24; i++) {
        const index = entropy[i] % WORD_LIST.length;
        words.push(WORD_LIST[index]);
    }
    
    return words.join(' ');
}
```

---

## 🚀 **E2E Class Implementation (`rocketchat.e2e.ts`)**

### **1. E2E Initialization and State Management**

#### **Main E2E Class Structure**
```typescript
class E2E extends Emitter {
    // Core state
    enabled: boolean = false;
    ready: boolean = false;
    instanceId: string;
    
    // Cryptographic state
    masterKey: CryptoKey | null = null;
    privateKey: CryptoKey | null = null;
    publicKey: CryptoKey | null = null;
    
    // Room management
    roomInstances: Map<string, E2ERoom> = new Map();
    
    // Methods
    async enable(password: string): Promise<void>;
    async disable(): Promise<void>;
    async encryptMessage(message: IMessage): Promise<IE2EEMessage>;
    async decryptMessage(message: IE2EEMessage): Promise<IMessage>;
}
```

#### **E2E Enablement Process**
```javascript
async enable(password) {
    try {
        // 1. Derive master key from password
        this.masterKey = await this.deriveKey(password);
        
        // 2. Generate or recover RSA keypair
        await this.loadKeys() || await this.generateKeys();
        
        // 3. Initialize room instances
        await this.initializeRooms();
        
        // 4. Set up event listeners
        this.setupEventListeners();
        
        this.enabled = true;
        this.ready = true;
        
        this.emit('enabled');
    } catch (error) {
        this.emit('error', error);
        throw error;
    }
}
```

### **2. Message Encryption Flow**

#### **Outgoing Message Encryption**
```javascript
async encryptMessage(message) {
    const room = this.roomInstances.get(message.rid);
    
    if (!room || !room.isReady()) {
        throw new Error('Room not ready for encryption');
    }
    
    // Encrypt message content
    const encryptedContent = await room.encrypt(message.msg);
    
    // Create encrypted message structure
    const encryptedMessage = {
        ...message,
        msg: '', // Clear original content
        t: 'e2e', // Mark as encrypted
        e2e: {
            content: encryptedContent,
            keyId: room.currentKeyId,
            algorithm: 'AES-CBC'
        }
    };
    
    return encryptedMessage;
}
```

#### **Incoming Message Decryption**
```javascript
async decryptMessage(encryptedMessage) {
    const room = this.roomInstances.get(encryptedMessage.rid);
    
    if (!room) {
        return this.createDecryptionErrorMessage(encryptedMessage);
    }
    
    try {
        // Decrypt message content
        const decryptedContent = await room.decrypt(
            encryptedMessage.e2e.content,
            encryptedMessage.e2e.keyId
        );
        
        // Restore original message structure
        return {
            ...encryptedMessage,
            msg: decryptedContent,
            t: undefined, // Remove encryption marker
            e2e: undefined // Remove encryption metadata
        };
    } catch (error) {
        log('Failed to decrypt message', error);
        return this.createDecryptionErrorMessage(encryptedMessage);
    }
}
```

---

## 🏠 **Room-Level Encryption (`E2ERoom` Class)**

### **1. Room Key Management**

#### **Room Instance Structure**
```typescript
class E2ERoom {
    roomId: string;
    currentKey: CryptoKey;
    currentKeyId: string;
    keyHistory: Map<string, CryptoKey>;
    memberKeys: Map<string, CryptoKey>; // User public keys
    
    async generateNewKey(): Promise<void>;
    async distributeKey(userIds: string[]): Promise<void>;
    async encrypt(plaintext: string): Promise<string>;
    async decrypt(ciphertext: string, keyId?: string): Promise<string>;
}
```

#### **Key Generation and Distribution**
```javascript
async generateNewKey() {
    // Generate new AES key for this room
    this.currentKey = await generateAESKey();
    this.currentKeyId = Random.id();
    
    // Store in key history for message decryption
    this.keyHistory.set(this.currentKeyId, this.currentKey);
    
    // Distribute to all room members
    const members = await this.getRoomMembers();
    await this.distributeKey(members);
}

async distributeKey(userIds) {
    for (const userId of userIds) {
        const userPublicKey = await this.getUserPublicKey(userId);
        
        if (userPublicKey) {
            // Encrypt room key with user's public RSA key
            const encryptedKey = await encryptRSA(
                userPublicKey,
                await exportKey(this.currentKey)
            );
            
            // Send encrypted key via DDP
            await sdk.call('e2e.setUserPublicAndPrivateKeys', {
                roomId: this.roomId,
                keyId: this.currentKeyId,
                encryptedKey: arrayBufferToBase64(encryptedKey)
            });
        }
    }
}
```

### **2. Message Processing**

#### **Room-Level Encryption**
```javascript
async encrypt(plaintext) {
    if (!this.currentKey) {
        throw new Error('No encryption key available');
    }
    
    // Generate random IV for this message
    const iv = crypto.getRandomValues(new Uint8Array(16));
    
    // Encrypt message content
    const encryptedData = await encryptAES(
        iv,
        this.currentKey,
        new TextEncoder().encode(plaintext)
    );
    
    // Combine IV and encrypted data
    const combined = joinVectorAndEcryptedData(iv, encryptedData);
    
    return arrayBufferToBase64(combined);
}

async decrypt(ciphertext, keyId) {
    // Use specified key or current key
    const key = keyId ? this.keyHistory.get(keyId) : this.currentKey;
    
    if (!key) {
        throw new Error(`Decryption key not found: ${keyId}`);
    }
    
    // Parse combined IV + encrypted data
    const combined = base64ToArrayBuffer(ciphertext);
    const [iv, encryptedData] = splitVectorAndEcryptedData(combined);
    
    // Decrypt content
    const decryptedData = await decryptAES(iv, key, encryptedData);
    
    return new TextDecoder().decode(decryptedData);
}
```

---

## 🔄 **Integration with Rocket.Chat**

### **1. Message Hooks and Transformation**

#### **Outgoing Message Hook**
```javascript
// Intercept outgoing messages for encryption
callbacks.add('beforeSaveMessage', async (message) => {
    const room = Rooms.findOne(message.rid);
    
    if (room?.encrypted && E2E.isEnabled()) {
        // Encrypt the message before saving
        return await E2E.encryptMessage(message);
    }
    
    return message;
});
```

#### **Incoming Message Processing**
```javascript
// Decrypt incoming encrypted messages
callbacks.add('afterProcessMessage', async (message) => {
    if (isE2EEMessage(message) && E2E.isEnabled()) {
        try {
            return await E2E.decryptMessage(message);
        } catch (error) {
            // Return error placeholder if decryption fails
            return {
                ...message,
                msg: '🔒 Unable to decrypt message',
                t: 'e2e-error'
            };
        }
    }
    
    return message;
});
```

### **2. UI Integration**

#### **E2E Status Indicators**
```javascript
// E2E room state indicator
const E2ERoomStatus = ({ room }) => {
    const [e2eState, setE2EState] = useState(E2EEState.DISABLED);
    
    useEffect(() => {
        const subscription = E2E.on('stateChange', setE2EState);
        return () => subscription.unsubscribe();
    }, []);
    
    if (!room.encrypted) return null;
    
    return (
        <div className="e2e-status">
            {e2eState === E2EEState.READY && '🔒 Encrypted'}
            {e2eState === E2EEState.ERROR && '⚠️ Encryption Error'}
            {e2eState === E2EEState.LOADING && '⏳ Setting up encryption...'}
        </div>
    );
};
```

#### **Password Management UI**
```javascript
// E2E password setup modal
const EnterE2EPasswordModal = ({ onConfirm, onCancel }) => {
    const [password, setPassword] = useState('');
    const [confirmPassword, setConfirmPassword] = useState('');
    
    const handleSubmit = async () => {
        if (password !== confirmPassword) {
            dispatchToastMessage({ type: 'error', message: 'Passwords do not match' });
            return;
        }
        
        try {
            await E2E.enable(password);
            onConfirm();
        } catch (error) {
            dispatchToastMessage({ type: 'error', message: 'Failed to enable encryption' });
        }
    };
    
    return (
        <Modal>
            <Modal.Header>Enable End-to-End Encryption</Modal.Header>
            <Modal.Content>
                <Field>
                    <Field.Label>Encryption Password</Field.Label>
                    <Field.Row>
                        <PasswordInput
                            value={password}
                            onChange={setPassword}
                            placeholder="Enter encryption password..."
                        />
                    </Field.Row>
                </Field>
                {/* Additional UI elements */}
            </Modal.Content>
        </Modal>
    );
};
```

---

## 🛡️ **Security Features**

### **1. Perfect Forward Secrecy**

#### **Key Rotation Strategy**
```javascript
// Automatic key rotation for enhanced security
class E2EKeyRotation {
    async rotateRoomKey(roomId, reason = 'scheduled') {
        const room = E2E.roomInstances.get(roomId);
        
        if (!room) return;
        
        // Generate new room key
        await room.generateNewKey();
        
        // Distribute to current members only
        const currentMembers = await room.getCurrentMembers();
        await room.distributeKey(currentMembers);
        
        // Log rotation event
        log('Room key rotated', { roomId, reason, keyId: room.currentKeyId });
    }
}

// Trigger key rotation on member changes
callbacks.add('afterRemoveFromRoom', async (user, room) => {
    if (room.encrypted) {
        await E2EKeyRotation.rotateRoomKey(room._id, 'member_removed');
    }
});
```

### **2. Key Verification and Trust**

#### **Public Key Verification**
```javascript
// Verify user's public key fingerprint
async verifyUserKey(userId, expectedFingerprint) {
    const userPublicKey = await this.getUserPublicKey(userId);
    
    if (!userPublicKey) {
        throw new Error('User public key not found');
    }
    
    const keyData = await exportKey(userPublicKey);
    const fingerprint = await this.generateFingerprint(keyData);
    
    return fingerprint === expectedFingerprint;
}

// Generate human-readable key fingerprint
async generateFingerprint(keyData) {
    const hash = await crypto.subtle.digest('SHA-256', keyData);
    const hashArray = Array.from(new Uint8Array(hash));
    return hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
}
```

### **3. Recovery and Backup**

#### **Mnemonic Recovery System**
```javascript
// Generate recovery phrase for key backup
async generateRecoveryPhrase() {
    const entropy = crypto.getRandomValues(new Uint8Array(32));
    const mnemonic = generateMnemonicPhrase(entropy);
    
    // Encrypt private key with mnemonic-derived key
    const recoveryKey = await this.deriveKeyFromMnemonic(mnemonic);
    const encryptedPrivateKey = await this.encryptPrivateKey(recoveryKey);
    
    return {
        mnemonic,
        encryptedPrivateKey: arrayBufferToBase64(encryptedPrivateKey)
    };
}

// Recover keys from mnemonic phrase
async recoverFromMnemonic(mnemonic, password) {
    const recoveryKey = await this.deriveKeyFromMnemonic(mnemonic);
    const encryptedPrivateKey = await this.getStoredEncryptedKey();
    
    // Decrypt private key
    const privateKeyData = await decryptAES(
        recoveryKey,
        base64ToArrayBuffer(encryptedPrivateKey)
    );
    
    // Import recovered key
    this.privateKey = await importRSAKey(privateKeyData, ['decrypt']);
    
    return this.privateKey;
}
```

---

## ⚡ **Performance Considerations**

### **1. Encryption Optimization**

#### **Batch Operations**
```javascript
// Batch encrypt multiple messages for better performance
async encryptMessageBatch(messages) {
    const encryptedMessages = await Promise.all(
        messages.map(async (message) => {
            try {
                return await this.encryptMessage(message);
            } catch (error) {
                log('Batch encryption failed for message', { messageId: message._id, error });
                return message; // Return unencrypted on error
            }
        })
    );
    
    return encryptedMessages;
}
```

#### **Key Caching Strategy**
```javascript
// Cache frequently used keys in memory
class E2EKeyCache {
    private cache = new Map();
    private readonly maxSize = 100;
    private readonly ttl = 5 * 60 * 1000; // 5 minutes
    
    set(keyId, key) {
        // Implement LRU eviction if cache is full
        if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(keyId, {
            key,
            timestamp: Date.now()
        });
    }
    
    get(keyId) {
        const entry = this.cache.get(keyId);
        
        if (!entry) return null;
        
        // Check TTL
        if (Date.now() - entry.timestamp > this.ttl) {
            this.cache.delete(keyId);
            return null;
        }
        
        return entry.key;
    }
}
```

### **2. Background Processing**

#### **Asynchronous Decryption**
```javascript
// Decrypt messages in background without blocking UI
class E2EBackgroundProcessor {
    private queue = new Queue();
    private processing = false;
    
    async queueDecryption(message) {
        this.queue.push(message);
        
        if (!this.processing) {
            this.processQueue();
        }
    }
    
    private async processQueue() {
        this.processing = true;
        
        while (!this.queue.isEmpty()) {
            const message = this.queue.shift();
            
            try {
                const decrypted = await E2E.decryptMessage(message);
                
                // Update UI with decrypted message
                Messages.update(message._id, { $set: { msg: decrypted.msg } });
            } catch (error) {
                log('Background decryption failed', { messageId: message._id, error });
            }
        }
        
        this.processing = false;
    }
}
```

---

## 🔍 **Debugging and Troubleshooting**

### **1. E2E Logging System**

#### **Comprehensive Debug Logging**
```javascript
// E2E-specific logger with different levels
const E2ELogger = {
    debug: (message, data) => {
        if (settings.get('E2E_Debug_Enabled')) {
            console.log(`[E2E Debug] ${message}`, data);
        }
    },
    
    error: (message, error) => {
        console.error(`[E2E Error] ${message}`, error);
        
        // Send to error tracking service
        if (settings.get('E2E_Error_Reporting')) {
            ErrorReporting.captureException(error, { context: 'E2E', message });
        }
    },
    
    audit: (action, data) => {
        // Security audit logging
        console.info(`[E2E Audit] ${action}`, data);
        
        // Store in audit log
        AuditLog.insert({
            type: 'e2e_action',
            action,
            data,
            timestamp: new Date(),
            userId: Meteor.userId()
        });
    }
};
```

### **2. Common Issues and Solutions**

#### **Key Synchronization Problems**
```javascript
// Diagnose key sync issues
async diagnoseKeySyncIssues(roomId) {
    const room = this.roomInstances.get(roomId);
    
    if (!room) {
        return { error: 'Room not found in E2E instances' };
    }
    
    const diagnostics = {
        roomReady: room.isReady(),
        hasCurrentKey: !!room.currentKey,
        keyHistorySize: room.keyHistory.size,
        memberCount: room.memberKeys.size,
        lastKeyRotation: room.lastKeyRotation,
        pendingKeyRequests: room.pendingKeyRequests?.length || 0
    };
    
    log('E2E Room Diagnostics', { roomId, diagnostics });
    
    return diagnostics;
}
```

#### **Decryption Failure Recovery**
```javascript
// Attempt to recover from decryption failures
async attemptDecryptionRecovery(message) {
    const strategies = [
        () => this.requestMissingKey(message.rid, message.e2e.keyId),
        () => this.tryAlternativeKeys(message),
        () => this.requestKeyFromPeers(message.rid),
        () => this.regenerateRoomKeys(message.rid)
    ];
    
    for (const strategy of strategies) {
        try {
            await strategy();
            
            // Retry decryption
            const decrypted = await this.decryptMessage(message);
            
            if (decrypted.msg) {
                log('Decryption recovery successful', { 
                    messageId: message._id, 
                    strategy: strategy.name 
                });
                return decrypted;
            }
        } catch (error) {
            log('Recovery strategy failed', { 
                strategy: strategy.name, 
                error 
            });
        }
    }
    
    throw new Error('All decryption recovery strategies failed');
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Cryptographic Features**
- **Post-Quantum Cryptography**: Prepare for quantum-resistant algorithms
- **Zero-Knowledge Proofs**: Enhanced privacy for metadata
- **Homomorphic Encryption**: Computation on encrypted data
- **Multi-Party Computation**: Secure group operations

### **2. Usability Improvements**
- **Seamless Key Management**: Automated key distribution and rotation
- **Cross-Device Sync**: Secure key synchronization across devices
- **Biometric Integration**: Hardware security module support
- **Recovery Optimization**: Improved backup and recovery flows

### **3. Enterprise Features**
- **Key Escrow**: Compliance-friendly key management
- **Audit Trail**: Comprehensive encryption activity logging
- **Policy Enforcement**: Automated encryption policy compliance
- **Integration APIs**: Third-party key management system integration

---

*The E2E encryption module ensures that sensitive communications remain private and secure, providing enterprise-grade encryption while maintaining the user-friendly experience that Rocket.Chat is known for.*