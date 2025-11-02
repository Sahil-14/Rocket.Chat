# Off-the-Record (OTR) Messaging System

## Overview
The Off-the-Record (OTR) messaging system in Rocket.Chat provides end-to-end encryption for private conversations. It implements the OTR protocol to ensure message confidentiality, integrity, and forward secrecy, making it ideal for sensitive communications that require high security standards.

## Core Functionality

### 1. End-to-End Encryption
- **Message Encryption**: All OTR messages are encrypted before transmission
- **Key Exchange**: Secure key exchange using Diffie-Hellman key agreement
- **Forward Secrecy**: New keys generated for each session, preventing past message decryption

### 2. Authentication
- **User Verification**: Ensures users are communicating with intended recipients
- **Man-in-the-Middle Protection**: Prevents interception and impersonation attacks
- **Session Management**: Secure session establishment and maintenance

### 3. Message Integrity
- **Tamper Detection**: Detects any unauthorized message modifications
- **Replay Protection**: Prevents message replay attacks
- **Authenticated Encryption**: Combines encryption with integrity verification

## Architecture

### Server-Side Components

#### 1. Core OTR Methods (`methods/`)
Server-side methods for OTR message handling and acknowledgment.

```typescript
// Updates OTR message acknowledgment status and broadcasts updates to clients
async updateOTRAck({ message, ack }: { message: IOTRMessage; ack: string }): Promise<void> {
    // Validates user authentication and room access
    // Updates message acknowledgment status
    // Broadcasts acknowledgment update to all room participants
    void api.broadcast('otrAckUpdate', { roomId: message.rid, acknowledgeMessage });
}
```

#### 2. System Message Management (`sendSystemMessages.ts`)
Handles OTR-specific system messages for session management.

```typescript
// Sends system messages for OTR session events (start, end, error)
// These messages inform users about OTR session status changes
// Helps maintain transparency about encryption state
```

#### 3. Message Cleanup (`deleteOldOTRMessages.ts`)
Manages cleanup of expired OTR messages for security and performance.

```typescript
// Removes old OTR messages based on configured retention policies
// Ensures sensitive data doesn't persist indefinitely
// Maintains database performance and storage efficiency
```

### Client-Side Components

#### 1. OTR Manager (`OTR.ts`)
Main client-side OTR instance manager for handling multiple room sessions.

```typescript
// Manages OTR instances for different rooms - each room has its own OTR session
class OTR implements IOTR {
    private instancesByRoomId: { [rid: string]: OTRRoom };

    // Retrieves or creates OTR instance for specific room
    getInstanceByRoomId(uid: IUser['_id'], rid: IRoom['_id']): OTRRoom | undefined {
        if (this.instancesByRoomId[rid]) {
            return this.instancesByRoomId[rid]; // Return existing instance
        }
        
        const otrRoom = OTRRoom.create(uid, rid); // Create new instance
        if (!otrRoom) return undefined;
        
        this.instancesByRoomId[rid] = otrRoom; // Store instance
        return this.instancesByRoomId[rid];
    }

    // Safely closes all OTR instances without emitting events
    closeAllInstances(): void {
        Object.values(this.instancesByRoomId).forEach((instance) => {
            instance.softReset(); // Reset state without notifications
        });
        this.instancesByRoomId = {}; // Clear instance references
    }
}
```

#### 2. Room-Specific OTR (`OTRRoom.ts`)
Handles OTR operations for individual rooms with full encryption lifecycle.

```typescript
// Manages complete OTR session lifecycle for a specific room
// Handles key exchange, message encryption/decryption, and session state
// Provides methods for starting, maintaining, and ending OTR sessions
```

#### 3. Event Handling (`events.ts`)
Manages OTR-specific client events and notifications.

```typescript
// Handles OTR-related client events and user notifications
// Manages session state changes and encryption status updates
// Provides real-time feedback about OTR session health
```

## OTR Protocol Implementation

### 1. Key Exchange Process
```
User A → Generate DH Key Pair → Send Public Key → User B
User B → Generate DH Key Pair → Send Public Key → User A
Both → Compute Shared Secret → Derive Session Keys → OTR Session Active
```

### 2. Message Encryption Flow
```
Plain Text → Generate Nonce → Encrypt with Session Key → Add MAC → Transmit
Received → Verify MAC → Decrypt with Session Key → Plain Text → Display
```

### 3. Session Management
```
Session Start → Key Exchange → Authentication → Message Exchange → Session End
Session Renewal → New Key Generation → Continue Communication → Maintain Security
```

## Security Features

### Encryption Standards
- **AES-128**: Advanced Encryption Standard for message encryption
- **SHA-256**: Secure Hash Algorithm for integrity verification
- **Diffie-Hellman**: Key exchange protocol for secure key generation

### Authentication Mechanisms
- **Shared Secret**: Pre-shared secret for user verification
- **Fingerprint Verification**: Cryptographic fingerprints for identity confirmation
- **Session Validation**: Continuous session integrity verification

### Privacy Protection
- **Forward Secrecy**: Past messages cannot be decrypted if keys are compromised
- **Perfect Forward Secrecy**: New keys generated for each session
- **Anonymous Communication**: No persistent identifiers in encrypted messages

## Usage Examples

### Starting an OTR Session
```typescript
// Get OTR instance for specific room
const otrInstance = OTR.getInstanceByRoomId(userId, roomId);

// Start OTR session with room participant
if (otrInstance) {
    await otrInstance.startSession(targetUserId);
    // Session establishment begins with key exchange
}
```

### Sending Encrypted Messages
```typescript
// Send message through OTR session
const encryptedMessage = await otrInstance.encryptMessage(plainTextMessage);
await sendMessage(userId, { msg: encryptedMessage, t: 'otr' }, room);

// Message is automatically encrypted before transmission
// Recipient decrypts using shared session keys
```

### Managing Session State
```typescript
// Check current OTR session status
const sessionStatus = otrInstance.getSessionStatus();
if (sessionStatus === 'active') {
    // Session is active and secure
    console.log('OTR session is active');
} else if (sessionStatus === 'pending') {
    // Key exchange in progress
    console.log('Establishing OTR session...');
}
```

## Configuration Options

### OTR Settings
- **OTR_Enabled**: Master switch for OTR functionality
- **OTR_Require_Encryption**: Force OTR for all private messages
- **OTR_Message_Retention**: How long to keep OTR messages

### Security Parameters
- **Key Exchange Timeout**: Maximum time for key exchange
- **Session Renewal**: Automatic session key renewal intervals
- **Authentication Methods**: Available user verification methods

## Integration Points

### 1. Message System
- **Message Types**: OTR messages have special `t: 'otr'` type
- **Encryption Hooks**: Integrates with message encryption pipeline
- **Delivery System**: Works with existing message delivery infrastructure

### 2. User Management
- **Authentication**: Integrates with Rocket.Chat user authentication
- **Permissions**: Respects user permissions and room access controls
- **Profile Integration**: Links OTR sessions to user profiles

### 3. Room System
- **Direct Messages**: OTR primarily used in direct message rooms
- **Room Types**: Supports private and direct message room types
- **Access Control**: Maintains room access restrictions

## Error Handling

### Common OTR Issues
1. **Key Exchange Failures**: Network issues during key establishment
2. **Session Timeouts**: Expired sessions requiring re-establishment
3. **Authentication Failures**: Failed user verification attempts
4. **Encryption Errors**: Message encryption/decryption failures

### Recovery Mechanisms
- **Automatic Retry**: Automatic retry for failed key exchanges
- **Session Recovery**: Graceful session restoration after failures
- **Fallback Modes**: Non-encrypted fallback when OTR fails
- **User Notification**: Clear error messages for troubleshooting

## Performance Considerations

### Optimization Strategies
- **Session Caching**: Efficient OTR session management
- **Key Pre-computation**: Pre-computed keys for faster encryption
- **Batch Processing**: Batch encryption for multiple messages

### Resource Management
- **Memory Usage**: Efficient memory usage for OTR sessions
- **CPU Optimization**: Optimized encryption/decryption operations
- **Network Efficiency**: Minimal overhead for OTR operations

## Monitoring and Debugging

### OTR Status Monitoring
- **Session Health**: Real-time monitoring of OTR session status
- **Encryption Metrics**: Encryption/decryption performance metrics
- **Error Tracking**: Comprehensive error logging and reporting

### Debug Tools
- **Session Logs**: Detailed logs for OTR session operations
- **Key Exchange Debug**: Step-by-step key exchange debugging
- **Performance Profiling**: OTR performance analysis tools

## Best Practices

### Security Guidelines
1. **Regular Key Renewal**: Periodically renew OTR session keys
2. **User Verification**: Always verify user identities before OTR sessions
3. **Session Management**: Properly close OTR sessions when done
4. **Error Handling**: Handle OTR errors gracefully without compromising security

### Performance Optimization
1. **Session Reuse**: Reuse OTR sessions when possible
2. **Key Caching**: Cache frequently used encryption keys
3. **Batch Operations**: Batch OTR operations for better performance
4. **Resource Cleanup**: Properly clean up OTR resources

## Future Enhancements

### Planned Features
- **Advanced Encryption**: Support for additional encryption algorithms
- **Group OTR**: Multi-party OTR sessions for group conversations
- **OTR Analytics**: Detailed OTR usage and security analytics
- **Enhanced Authentication**: Additional authentication methods

### Technical Improvements
- **Performance Optimization**: Enhanced OTR performance and efficiency
- **Mobile Support**: Better mobile OTR experience
- **API Enhancements**: Extended OTR APIs for developers
- **Integration Tools**: Better integration with external security tools 