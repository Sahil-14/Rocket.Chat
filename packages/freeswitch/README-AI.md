# @rocket.chat/freeswitch

## Overview

The `freeswitch` package is the **telephony integration foundation** for Rocket.Chat, providing a comprehensive interface for FreeSWITCH telephony server integration. This package implements a sophisticated telephony system with full TypeScript support, offering everything from call management to event handling while maintaining consistency with Rocket.Chat's communication patterns and real-time telephony capabilities.

## 🎯 **Purpose & Role**

### **1. Telephony Integration Foundation**
- Provides FreeSWITCH ESL (Event Socket Library) client integration
- Implements real-time call management and event handling
- Offers type-safe telephony APIs with comprehensive event parsing
- Enables rapid development of VoIP and telephony features

### **2. Call Management System**
- Delivers intuitive and accessible telephony interfaces
- Implements call routing and extension management
- Provides event-driven call state management
- Ensures consistent telephony experience across all platforms

### **3. Telephony Architecture**
- Modular ESL client design for easy maintenance
- Comprehensive event parsing and command handling
- Real-time communication with FreeSWITCH server
- Performance optimization for telephony operations

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   FreeSWITCH     │◄──►│   FreeSWITCH    │
│   Application   │    │   (ESL Client)   │    │   Server        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Telephony Library   │
                   │   • ESL Client        │
                   │   • Event Parser      │
                   │   • Command Handler   │
                   │   • Call Management   │
                   │   • Extension Mgmt    │
                   │   • Real-time Events │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **5+ Telephony Commands** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **ESL Client Integration** for FreeSWITCH communication
- **Event-Driven Architecture** with real-time event parsing
- **Call Management** with extension and domain handling

## 🔧 **Core Components**

### **1. ESL Client**
Main FreeSWITCH ESL client for telephony communication:

```typescript
import { ESLClient } from './esl/client';
import type { FreeSwitchOptions } from './FreeSwitchOptions';

export class ESLClient {
  private connection: any;
  private eventHandlers: Map<string, Function[]>;

  constructor(options: FreeSwitchOptions) {
    this.connection = null;
    this.eventHandlers = new Map();
  }

  async connect(): Promise<void> {
    try {
      // Establish ESL connection to FreeSWITCH
      this.connection = await this.createConnection();
      await this.authenticate();
      await this.subscribeToEvents();
    } catch (error) {
      throw new Error(`Failed to connect to FreeSWITCH: ${error.message}`);
    }
  }

  async disconnect(): Promise<void> {
    if (this.connection) {
      await this.connection.disconnect();
      this.connection = null;
    }
  }

  async sendCommand(command: string, args?: string[]): Promise<any> {
    if (!this.connection) {
      throw new Error('Not connected to FreeSWITCH');
    }

    try {
      const response = await this.connection.api(command, args);
      return this.parseResponse(response);
    } catch (error) {
      throw new Error(`Command failed: ${error.message}`);
    }
  }

  on(event: string, handler: Function): void {
    if (!this.eventHandlers.has(event)) {
      this.eventHandlers.set(event, []);
    }
    this.eventHandlers.get(event)!.push(handler);
  }

  private async handleEvent(event: any): Promise<void> {
    const eventType = event.getHeader('Event-Name');
    const handlers = this.eventHandlers.get(eventType) || [];
    
    for (const handler of handlers) {
      try {
        await handler(event);
      } catch (error) {
        console.error(`Event handler error: ${error.message}`);
      }
    }
  }
}
```

### **2. Event Parser**
FreeSWITCH event parsing and data extraction:

```typescript
import { parseEventData } from './eventParser/parseEventData';
import { computeChannelFromEvents } from './eventParser/computeChannelFromEvents';

// Event Data Parser
export const parseEventData = (event: any): EventData => {
  const eventName = event.getHeader('Event-Name');
  const eventData: EventData = {
    name: eventName,
    timestamp: event.getHeader('Event-Date-Timestamp'),
    headers: {},
    body: event.getBody(),
  };

  // Parse all headers
  const headers = event.getHeaders();
  for (const [key, value] of Object.entries(headers)) {
    eventData.headers[key] = value;
  }

  return eventData;
};

// Channel Computation from Events
export const computeChannelFromEvents = (events: EventData[]): ChannelInfo => {
  const channelInfo: ChannelInfo = {
    uuid: '',
    direction: '',
    callerId: '',
    calleeId: '',
    state: '',
    variables: {},
  };

  for (const event of events) {
    switch (event.name) {
      case 'CHANNEL_CREATE':
        channelInfo.uuid = event.headers['Unique-ID'];
        channelInfo.direction = event.headers['Call-Direction'];
        channelInfo.callerId = event.headers['Caller-Caller-ID-Number'];
        channelInfo.calleeId = event.headers['Caller-Destination-Number'];
        break;
      
      case 'CHANNEL_STATE':
        channelInfo.state = event.headers['Channel-State'];
        break;
      
      case 'CHANNEL_VARIABLE':
        const varName = event.headers['Variable-Name'];
        const varValue = event.headers['Variable-Value'];
        if (varName && varValue) {
          channelInfo.variables[varName] = varValue;
        }
        break;
    }
  }

  return channelInfo;
};
```

### **3. Command Handlers**
FreeSWITCH command execution and management:

```typescript
// Get Domain Command
export const getDomain = async (client: ESLClient): Promise<string[]> => {
  try {
    const response = await client.sendCommand('show', ['domains']);
    return parseDomainResponse(response);
  } catch (error) {
    throw new Error(`Failed to get domains: ${error.message}`);
  }
};

// Get Extension List Command
export const getExtensionList = async (
  client: ESLClient, 
  domain: string
): Promise<ExtensionInfo[]> => {
  try {
    const response = await client.sendCommand('show', ['users', domain]);
    return parseExtensionListResponse(response);
  } catch (error) {
    throw new Error(`Failed to get extension list: ${error.message}`);
  }
};

// Get Extension Details Command
export const getExtensionDetails = async (
  client: ESLClient,
  domain: string,
  extension: string
): Promise<ExtensionDetails> => {
  try {
    const response = await client.sendCommand('user_exists', [extension, domain]);
    const exists = parseUserExistsResponse(response);
    
    if (!exists) {
      throw new Error(`Extension ${extension} does not exist in domain ${domain}`);
    }

    const userInfo = await client.sendCommand('user_data', [extension, domain]);
    return parseUserDataResponse(userInfo);
  } catch (error) {
    throw new Error(`Failed to get extension details: ${error.message}`);
  }
};

// Get User Password Command
export const getUserPassword = async (
  client: ESLClient,
  domain: string,
  user: string
): Promise<string> => {
  try {
    const response = await client.sendCommand('user_data', [user, domain]);
    const userData = parseUserDataResponse(response);
    return userData.password || '';
  } catch (error) {
    throw new Error(`Failed to get user password: ${error.message}`);
  }
};
```

### **4. API Client**
High-level API client for telephony operations:

```typescript
import { ESLClient } from './esl/client';
import { getDomain, getExtensionList, getExtensionDetails } from './commands';

export class FreeSwitchAPIClient {
  private client: ESLClient;

  constructor(options: FreeSwitchOptions) {
    this.client = new ESLClient(options);
  }

  async connect(): Promise<void> {
    await this.client.connect();
  }

  async disconnect(): Promise<void> {
    await this.client.disconnect();
  }

  // Domain Management
  async getDomains(): Promise<string[]> {
    return await getDomain(this.client);
  }

  // Extension Management
  async getExtensions(domain: string): Promise<ExtensionInfo[]> {
    return await getExtensionList(this.client, domain);
  }

  async getExtensionDetails(
    domain: string, 
    extension: string
  ): Promise<ExtensionDetails> {
    return await getExtensionDetails(this.client, domain, extension);
  }

  async getUserPassword(domain: string, user: string): Promise<string> {
    return await getUserPassword(this.client, domain, user);
  }

  // Call Management
  async originateCall(
    extension: string,
    destination: string,
    domain: string
  ): Promise<CallResult> {
    try {
      const response = await this.client.sendCommand('originate', [
        `user/${extension}@${domain}`,
        destination,
        'XML',
        'default'
      ]);
      return parseOriginateResponse(response);
    } catch (error) {
      throw new Error(`Failed to originate call: ${error.message}`);
    }
  }

  async hangupCall(callId: string): Promise<void> {
    try {
      await this.client.sendCommand('uuid_kill', [callId]);
    } catch (error) {
      throw new Error(`Failed to hangup call: ${error.message}`);
    }
  }

  // Event Handling
  onCallEvent(eventType: string, handler: Function): void {
    this.client.on(eventType, handler);
  }

  onChannelCreate(handler: (channel: ChannelInfo) => void): void {
    this.client.on('CHANNEL_CREATE', (event) => {
      const channelInfo = parseEventData(event);
      handler(channelInfo);
    });
  }

  onChannelState(handler: (state: ChannelState) => void): void {
    this.client.on('CHANNEL_STATE', (event) => {
      const stateInfo = parseEventData(event);
      handler(stateInfo);
    });
  }
}
```

### **5. Event Client**
Specialized event handling client:

```typescript
import { ESLClient } from './esl/client';

export class FreeSwitchEventClient {
  private client: ESLClient;
  private eventQueue: EventData[] = [];

  constructor(options: FreeSwitchOptions) {
    this.client = new ESLClient(options);
  }

  async connect(): Promise<void> {
    await this.client.connect();
    this.setupEventHandlers();
  }

  private setupEventHandlers(): void {
    // Handle all FreeSWITCH events
    this.client.on('*', (event) => {
      const eventData = parseEventData(event);
      this.eventQueue.push(eventData);
      this.processEvent(eventData);
    });
  }

  private processEvent(event: EventData): void {
    switch (event.name) {
      case 'CHANNEL_CREATE':
        this.handleChannelCreate(event);
        break;
      case 'CHANNEL_STATE':
        this.handleChannelState(event);
        break;
      case 'CHANNEL_DESTROY':
        this.handleChannelDestroy(event);
        break;
      case 'DTMF':
        this.handleDTMF(event);
        break;
      default:
        this.handleGenericEvent(event);
    }
  }

  private handleChannelCreate(event: EventData): void {
    const channelInfo = {
      uuid: event.headers['Unique-ID'],
      direction: event.headers['Call-Direction'],
      callerId: event.headers['Caller-Caller-ID-Number'],
      calleeId: event.headers['Caller-Destination-Number'],
      timestamp: event.timestamp,
    };

    console.log('Channel created:', channelInfo);
    // Emit channel create event
    this.emit('channel:create', channelInfo);
  }

  private handleChannelState(event: EventData): void {
    const stateInfo = {
      uuid: event.headers['Unique-ID'],
      state: event.headers['Channel-State'],
      timestamp: event.timestamp,
    };

    console.log('Channel state changed:', stateInfo);
    // Emit channel state event
    this.emit('channel:state', stateInfo);
  }

  private handleChannelDestroy(event: EventData): void {
    const destroyInfo = {
      uuid: event.headers['Unique-ID'],
      cause: event.headers['Hangup-Cause'],
      timestamp: event.timestamp,
    };

    console.log('Channel destroyed:', destroyInfo);
    // Emit channel destroy event
    this.emit('channel:destroy', destroyInfo);
  }

  private handleDTMF(event: EventData): void {
    const dtmfInfo = {
      uuid: event.headers['Unique-ID'],
      digit: event.headers['DTMF-Digit'],
      duration: event.headers['DTMF-Duration'],
      timestamp: event.timestamp,
    };

    console.log('DTMF received:', dtmfInfo);
    // Emit DTMF event
    this.emit('dtmf', dtmfInfo);
  }

  private handleGenericEvent(event: EventData): void {
    console.log('Generic event:', event.name, event.headers);
    // Emit generic event
    this.emit('event', event);
  }

  // Event emission methods
  private emit(event: string, data: any): void {
    // Implementation for event emission
  }
}
```

## 📋 **Component Categories**

### **1. Core ESL Components**
- **ESLClient**: Main FreeSWITCH ESL client
- **EventClient**: Specialized event handling client
- **APIClient**: High-level API client

### **2. Command Components**
- **getDomain**: Domain retrieval command
- **getExtensionList**: Extension list command
- **getExtensionDetails**: Extension details command
- **getUserPassword**: User password command

### **3. Event Components**
- **parseEventData**: Event data parser
- **computeChannelFromEvents**: Channel computation
- **EventParser**: Event parsing utilities

### **4. Utility Components**
- **FreeSwitchOptions**: Configuration options
- **Logger**: Telephony logging utilities
- **Utils**: General utility functions

## 💡 **Usage Examples**

### **1. Basic ESL Client Usage**
```typescript
import { ESLClient } from '@rocket.chat/freeswitch';

const client = new ESLClient({
  host: 'localhost',
  port: 8021,
  password: 'ClueCon',
});

await client.connect();

// Send a command
const response = await client.sendCommand('show', ['domains']);
console.log('Domains:', response);

// Listen for events
client.on('CHANNEL_CREATE', (event) => {
  console.log('New channel created:', event);
});

await client.disconnect();
```

### **2. API Client Usage**
```typescript
import { FreeSwitchAPIClient } from '@rocket.chat/freeswitch';

const apiClient = new FreeSwitchAPIClient({
  host: 'localhost',
  port: 8021,
  password: 'ClueCon',
});

await apiClient.connect();

// Get domains
const domains = await apiClient.getDomains();
console.log('Available domains:', domains);

// Get extensions for a domain
const extensions = await apiClient.getExtensions('example.com');
console.log('Extensions:', extensions);

// Get extension details
const details = await apiClient.getExtensionDetails('example.com', '1000');
console.log('Extension details:', details);

// Originate a call
const callResult = await apiClient.originateCall('1000', '2000', 'example.com');
console.log('Call result:', callResult);

await apiClient.disconnect();
```

### **3. Event Client Usage**
```typescript
import { FreeSwitchEventClient } from '@rocket.chat/freeswitch';

const eventClient = new FreeSwitchEventClient({
  host: 'localhost',
  port: 8021,
  password: 'ClueCon',
});

await eventClient.connect();

// Listen for specific events
eventClient.on('channel:create', (channel) => {
  console.log('Channel created:', channel);
});

eventClient.on('channel:state', (state) => {
  console.log('Channel state changed:', state);
});

eventClient.on('dtmf', (dtmf) => {
  console.log('DTMF received:', dtmf);
});

// Keep connection alive
setInterval(() => {
  // Heartbeat to keep connection alive
}, 30000);
```

### **4. Command Usage**
```typescript
import { 
  getDomain, 
  getExtensionList, 
  getExtensionDetails 
} from '@rocket.chat/freeswitch';

const client = new ESLClient({
  host: 'localhost',
  port: 8021,
  password: 'ClueCon',
});

await client.connect();

// Get all domains
const domains = await getDomain(client);
console.log('Domains:', domains);

// Get extensions for a domain
const extensions = await getExtensionList(client, 'example.com');
console.log('Extensions:', extensions);

// Get specific extension details
const details = await getExtensionDetails(client, 'example.com', '1000');
console.log('Extension details:', details);

await client.disconnect();
```

### **5. Event Parsing Usage**
```typescript
import { 
  parseEventData, 
  computeChannelFromEvents 
} from '@rocket.chat/freeswitch';

const client = new ESLClient({
  host: 'localhost',
  port: 8021,
  password: 'ClueCon',
});

await client.connect();

// Listen and parse events
client.on('*', (event) => {
  const parsedEvent = parseEventData(event);
  console.log('Parsed event:', parsedEvent);
});

// Compute channel from multiple events
const events = [
  // Channel create event
  // Channel state event
  // Channel variable event
];

const channelInfo = computeChannelFromEvents(events);
console.log('Channel info:', channelInfo);

await client.disconnect();
```

## 🔗 **Telephony Integration Patterns**

### **1. ESL Connection Management**
```typescript
// Managing ESL connections with error handling
const useESLConnection = () => {
  const [client, setClient] = useState(null);
  const [isConnected, setIsConnected] = useState(false);
  
  const connect = useCallback(async (options) => {
    try {
      const newClient = new ESLClient(options);
      await newClient.connect();
      setClient(newClient);
      setIsConnected(true);
    } catch (error) {
      console.error('ESL connection failed:', error);
      throw error;
    }
  }, []);
  
  const disconnect = useCallback(async () => {
    if (client) {
      await client.disconnect();
      setClient(null);
      setIsConnected(false);
    }
  }, [client]);
  
  return { client, isConnected, connect, disconnect };
};
```

### **2. Event-Driven Architecture**
```typescript
// Event-driven telephony system
const useTelephonyEvents = (client) => {
  const [events, setEvents] = useState([]);
  
  const subscribeToEvents = useCallback(() => {
    if (!client) return;
    
    // Subscribe to all relevant events
    const eventTypes = [
      'CHANNEL_CREATE',
      'CHANNEL_STATE', 
      'CHANNEL_DESTROY',
      'DTMF',
      'CUSTOM'
    ];
    
    eventTypes.forEach(eventType => {
      client.on(eventType, (event) => {
        const parsedEvent = parseEventData(event);
        setEvents(prev => [...prev, parsedEvent]);
      });
    });
  }, [client]);
  
  return { events, subscribeToEvents };
};
```

### **3. Call Management Integration**
```typescript
// Integrating call management with Rocket.Chat
const useCallManagement = (apiClient) => {
  const [activeCalls, setActiveCalls] = useState(new Map());
  
  const originateCall = useCallback(async (extension, destination, domain) => {
    try {
      const result = await apiClient.originateCall(extension, destination, domain);
      setActiveCalls(prev => new Map(prev).set(result.callId, result));
      return result;
    } catch (error) {
      console.error('Call origination failed:', error);
      throw error;
    }
  }, [apiClient]);
  
  const hangupCall = useCallback(async (callId) => {
    try {
      await apiClient.hangupCall(callId);
      setActiveCalls(prev => {
        const newMap = new Map(prev);
        newMap.delete(callId);
        return newMap;
      });
    } catch (error) {
      console.error('Call hangup failed:', error);
      throw error;
    }
  }, [apiClient]);
  
  return { activeCalls, originateCall, hangupCall };
};
```

## 📁 **File Structure**

```
src/
├── esl/                   # ESL client components
│   ├── client.ts          # Main ESL client
│   ├── apiClient.ts       # API client
│   ├── eventClient.ts     # Event client
│   └── index.ts           # ESL exports
├── commands/              # FreeSWITCH commands
│   ├── getDomain.ts       # Domain retrieval
│   ├── getExtensionList.ts # Extension list
│   ├── getExtensionDetails.ts # Extension details
│   ├── getUserPassword.ts # User password
│   └── index.ts           # Command exports
├── eventParser/           # Event parsing
│   ├── parseEventData.ts  # Event data parser
│   └── computeChannelFromEvents.ts # Channel computation
├── utils/                 # Utility functions
├── logger.ts              # Logging utilities
├── FreeSwitchOptions.ts   # Configuration options
└── index.ts              # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. ESL Connection Initialization**
- Connection establishment to FreeSWITCH
- Authentication and event subscription
- Command interface setup
- Event handler registration

### **2. Event Processing**
- Real-time event reception
- Event parsing and data extraction
- Event routing and handling
- Channel state computation

### **3. Command Execution**
- Command validation and formatting
- ESL command transmission
- Response parsing and validation
- Error handling and recovery

### **4. Connection Cleanup**
- Event handler cleanup
- Connection termination
- Resource disposal
- Memory cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Telephony Integration**
- Seamless FreeSWITCH integration
- Real-time call management
- Comprehensive event handling
- VoIP functionality support

### **2. Development Efficiency**
- Reusable telephony components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive ESL client implementation

### **3. Maintainability**
- Modular ESL client architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized ESL communication
- Efficient event processing
- Minimal memory footprint

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Communication Integration**
- Integration with @rocket.chat/ddp-client for real-time updates
- Message handling with @rocket.chat/message-parser
- Logging with @rocket.chat/logger

### **2. Type System Integration**
- Integration with @rocket.chat/core-typings for type definitions
- Consistent type safety across telephony operations
- Comprehensive interface definitions

### **3. Tooling Integration**
- Integration with @rocket.chat/tools for development utilities
- Consistent development workflow
- Testing and debugging support

### **4. Performance Integration**
- Efficient ESL communication
- Event processing optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **esl**: FreeSWITCH ESL library
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/logger**: Logging utilities
- **@rocket.chat/tools**: Development tools

### **Development Dependencies**
- **typescript**: TypeScript support
- **jest**: Testing framework
- **eslint**: Code linting

## 🚀 **Development Philosophy**

### **1. ESL-First Architecture**
- Native FreeSWITCH ESL integration
- Clear separation of concerns and responsibilities
- Comprehensive command and event interfaces

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Event-Driven Design**
- Efficient event processing and handling
- Real-time telephony state management
- Optimized event routing and dispatching

### **4. Performance Optimization**
- Efficient ESL communication
- Minimal memory usage with proper cleanup
- Optimized event processing pipeline

### **5. Reliability Excellence**
- Comprehensive error handling
- Connection recovery mechanisms
- Robust event processing

The `freeswitch` package serves as the foundation for all telephony functionality in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and reliable FreeSWITCH ESL components that enable rapid development of VoIP and telephony features with real-time communication capabilities. 