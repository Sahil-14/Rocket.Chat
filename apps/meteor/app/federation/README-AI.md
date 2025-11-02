# Matrix Federation System

## Overview
The Matrix Federation system in Rocket.Chat enables communication between different Rocket.Chat instances and other Matrix-compatible servers. It provides a decentralized communication infrastructure that allows users from different organizations to communicate seamlessly while maintaining security and privacy.

## Core Functionality

### 1. Server Federation
- **Cross-Server Communication**: Enables users from different Rocket.Chat instances to communicate
- **Matrix Protocol Support**: Implements Matrix federation protocol for interoperability
- **Hub Registration**: Centralized hub for server discovery and connection management

### 2. User Federation
- **Cross-Domain Users**: Users can communicate across different domains
- **Identity Management**: Maintains user identities across federated servers
- **Permission Handling**: Manages user permissions across federated environments

### 3. Room Federation
- **Shared Spaces**: Creates shared rooms accessible from multiple servers
- **Message Synchronization**: Real-time message delivery across federated servers
- **Access Control**: Manages room access and permissions across domains

## Architecture

### Server-Side Components

#### 1. Core Federation (`index.ts`)
Main entry point that initializes all federation components.

```typescript
// Main federation initialization - loads methods, endpoints, and startup procedures
import './methods';      // Federation DDP methods
import './endpoints';    // HTTP endpoints for federation
import './startup';      // Federation startup procedures
```

#### 2. Federation Constants (`constants.ts`)
Defines the status constants used throughout the federation system.

```typescript
// Federation status constants for server state management
export const STATUS_ENABLED = 'Enabled';                    // Federation is active
export const STATUS_REGISTERING = 'Registering with Hub...'; // Currently registering
export const STATUS_ERROR_REGISTERING = 'Could not register with Hub'; // Registration failed
export const STATUS_DISABLED = 'Disabled';                  // Federation is inactive
```

#### 3. Federation Methods (`methods/`)
Provides DDP methods for federation management and monitoring.

```typescript
// DDP methods for federation dashboard and server management
Meteor.methods<ServerMethods>({
    'federation:getServers': federationGetServers,           // Get list of federated servers
    'federation:getOverviewData': federationGetOverviewData, // Get federation statistics
});
```

### Key Functions

#### Federation Helpers (`functions/helpers.ts`)
Core utility functions for federation operations.

```typescript
// Checks if federation is currently enabled or registering
export async function isRegisteringOrEnabled(): Promise<boolean> {
    const value = await Settings.getValueById('FEDERATION_Status');
    return typeof value === 'string' && [STATUS_ENABLED, STATUS_REGISTERING].includes(value);
}

// Updates federation status and notifies clients of changes
export async function updateStatus(status: string): Promise<void> {
    await Settings.updateValueById('FEDERATION_Status', status);
}

// Enables or disables federation with client notification
export async function updateEnabled(enabled: boolean): Promise<void> {
    (await Settings.updateValueById('FEDERATION_Enabled', enabled)).modifiedCount && 
    void notifyOnSettingChangedById('FEDERATION_Enabled');
}
```

#### Room Type Validation
```typescript
// Validates room types that can participate in federation
export const checkRoomType = (room: IRoom): boolean => 
    room.t === 'p' || room.t === 'd'; // Only public rooms and DMs can federate

// Checks domain length limits for federation
export const checkRoomDomainsLength = (domains: unknown[]): boolean => 
    domains.length <= Number(process.env.FEDERATED_DOMAINS_LENGTH ?? 10);
```

#### Federation Detection
```typescript
// Detects if a room contains users from external domains
export const hasExternalDomain = ({ federation }: { federation: { origin: string; domains: string[] } }): boolean => {
    if (!federation) return false;
    return federation.domains.some((domain) => domain !== federation.origin);
};

// Identifies local users vs federated users
export const isLocalUser = ({ federation }: { federation: { origin: string } }, localDomain: string): boolean =>
    !federation || federation.origin === localDomain;
```

## Federation Workflow

### 1. Server Registration
```
Server Startup → Hub Discovery → Registration Request → Hub Validation → Status Update → Federation Active
```

### 2. User Communication
```
User Message → Local Server → Federation Check → External Server → User Validation → Message Delivery
```

### 3. Room Federation
```
Room Creation → Federation Check → External User Invitation → Cross-Server Room Setup → Message Sync
```

## Configuration Options

### Federation Settings
- **FEDERATION_Enabled**: Master switch for federation functionality
- **FEDERATION_Status**: Current federation status (Enabled, Registering, Error, Disabled)
- **FEDERATED_DOMAINS_LENGTH**: Maximum number of domains per room

### Hub Configuration
- **Hub URL**: Central federation hub address
- **Registration Timeout**: Time limit for hub registration
- **Retry Intervals**: Automatic retry configuration for failed registrations

## Security Features

### Authentication
- **Token-based Auth**: Secure authentication between federated servers
- **Domain Validation**: Ensures only authorized domains can federate
- **Permission Checks**: Validates user permissions across federated environments

### Data Protection
- **Message Encryption**: End-to-end encryption for federated communications
- **Access Control**: Room-level access control across federated servers
- **Audit Logging**: Comprehensive logging of federation activities

## Integration Points

### 1. Matrix Protocol
- **Protocol Implementation**: Full Matrix federation protocol support
- **Interoperability**: Communication with other Matrix-compatible servers
- **Standards Compliance**: Adherence to Matrix specification

### 2. Rocket.Chat Core
- **User System**: Integrates with Rocket.Chat user management
- **Room System**: Works with existing room infrastructure
- **Message System**: Integrates with message delivery system

### 3. External Services
- **Hub Services**: Centralized federation management
- **DNS Resolution**: Domain discovery and validation
- **Certificate Management**: SSL/TLS certificate handling

## Monitoring and Management

### Dashboard Methods
```typescript
// Retrieves list of federated servers for monitoring
'federation:getServers': () => { data: IFederationServer[] }

// Gets federation overview statistics
'federation:getOverviewData': () => { data: { title: string; value: number }[] }
```

### Federation Status
- **Real-time Monitoring**: Live status updates of federation health
- **Error Reporting**: Detailed error information for troubleshooting
- **Performance Metrics**: Federation performance and usage statistics

## Error Handling

### Common Issues
1. **Hub Connection Failures**: Network or configuration issues
2. **Registration Timeouts**: Hub response delays
3. **Domain Validation Errors**: Invalid or unauthorized domains
4. **Authentication Failures**: Token or certificate issues

### Recovery Mechanisms
- **Automatic Retries**: Configurable retry intervals for failed operations
- **Fallback Modes**: Graceful degradation when federation is unavailable
- **Error Logging**: Comprehensive error tracking for debugging

## Performance Considerations

### Optimization Strategies
- **Connection Pooling**: Efficient management of federation connections
- **Message Batching**: Batch processing of federated messages
- **Caching**: Intelligent caching of federation metadata

### Scalability
- **Horizontal Scaling**: Federation scales with server deployment
- **Load Balancing**: Distribution of federation load across instances
- **Resource Management**: Efficient resource utilization for federation

## Federation Types

### 1. Server-to-Server
- **Direct Federation**: Direct communication between Rocket.Chat instances
- **Hub Federation**: Communication through centralized federation hub
- **Hybrid Federation**: Combination of direct and hub-based federation

### 2. User Federation
- **Cross-Domain Users**: Users communicating across different domains
- **Guest Access**: Limited access for external users
- **Permission Mapping**: Cross-server permission management

### 3. Room Federation
- **Shared Rooms**: Rooms accessible from multiple servers
- **Private Federation**: Limited room sharing with specific servers
- **Public Federation**: Open room sharing across all federated servers

## Future Enhancements

### Planned Features
- **Advanced Federation**: Enhanced federation protocols and features
- **Federation Analytics**: Detailed federation usage analytics
- **Automated Management**: Self-healing federation infrastructure
- **Enhanced Security**: Advanced security features for federation

### Technical Improvements
- **Protocol Updates**: Latest Matrix protocol support
- **Performance Optimization**: Enhanced federation performance
- **Mobile Support**: Better mobile federation experience
- **API Enhancements**: Extended federation APIs

## Best Practices

### Federation Setup
1. **Proper Configuration**: Ensure all federation settings are correctly configured
2. **Security Review**: Review and validate federation security settings
3. **Monitoring Setup**: Implement comprehensive federation monitoring
4. **Testing**: Test federation functionality before production deployment

### Maintenance
1. **Regular Updates**: Keep federation components updated
2. **Health Checks**: Regular federation health monitoring
3. **Backup Procedures**: Backup federation configuration and data
4. **Documentation**: Maintain current federation documentation 