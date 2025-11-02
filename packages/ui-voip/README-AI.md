# @rocket.chat/ui-voip

## Overview

The `ui-voip` package is the **Voice over IP components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for VoIP (Voice over Internet Protocol) functionality. This package implements a sophisticated VoIP system with full TypeScript support, offering everything from call dialing to call management while maintaining consistency with Rocket.Chat's design system and real-time communication patterns.

## 🎯 **Purpose & Role**

### **1. VoIP Communication Foundation**
- Provides specialized React components for VoIP functionality
- Implements consistent VoIP patterns across all communication interfaces
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of voice communication features

### **2. Real-time Voice Communication**
- Delivers intuitive and accessible VoIP interfaces
- Implements SIP.js integration for WebRTC communication
- Provides call management and transfer capabilities
- Ensures consistent voice communication experience

### **3. VoIP Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive call state management and session handling
- Accessibility compliance with ARIA standards
- Performance optimization for real-time voice communication

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI VoIP        │◄──►│   SIP/WebRTC    │
│   Communication │    │   (Components)   │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   VoIP Library        │
                   │   • Dial Pad          │
                   │   • Call Timer        │
                   │   • Call Status       │
                   │   • Contact ID        │
                   │   • Action Buttons    │
                   │   • Popup Interface   │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **8+ VoIP Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **SIP.js Integration** for WebRTC communication
- **Accessibility Compliance** with ARIA standards
- **Real-time Communication** with call management

## 🔧 **Core Components**

### **1. VoIP Provider**
Main VoIP context provider for state management:

```typescript
import { createContext, useContext, useState, useEffect } from 'react';
import type { VoipSession } from './definitions/VoipSession';

type VoipContextValue = {
  session: VoipSession | null;
  isConnected: boolean;
  isIncoming: boolean;
  isOutgoing: boolean;
  isOnHold: boolean;
  isMuted: boolean;
  startCall: (number: string) => Promise<void>;
  endCall: () => Promise<void>;
  answerCall: () => Promise<void>;
  rejectCall: () => Promise<void>;
  holdCall: () => Promise<void>;
  muteCall: () => Promise<void>;
  transferCall: (number: string) => Promise<void>;
};

const VoipContext = createContext<VoipContextValue | null>(null);

export const VoipProvider = ({ children }: { children: ReactNode }) => {
  const [session, setSession] = useState<VoipSession | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const [isIncoming, setIsIncoming] = useState(false);
  const [isOutgoing, setIsOutgoing] = useState(false);
  const [isOnHold, setIsOnHold] = useState(false);
  const [isMuted, setIsMuted] = useState(false);

  // VoIP session management logic
  const startCall = async (number: string) => {
    // SIP call initiation logic
  };

  const endCall = async () => {
    // SIP call termination logic
  };

  const answerCall = async () => {
    // SIP call answer logic
  };

  const rejectCall = async () => {
    // SIP call rejection logic
  };

  const holdCall = async () => {
    // SIP call hold logic
  };

  const muteCall = async () => {
    // SIP call mute logic
  };

  const transferCall = async (number: string) => {
    // SIP call transfer logic
  };

  return (
    <VoipContext.Provider value={{
      session,
      isConnected,
      isIncoming,
      isOutgoing,
      isOnHold,
      isMuted,
      startCall,
      endCall,
      answerCall,
      rejectCall,
      holdCall,
      muteCall,
      transferCall,
    }}>
      {children}
    </VoipContext.Provider>
  );
};
```

### **2. VoIP Dial Pad**
Dial pad component for number input:

```typescript
import { Box, Button, Text } from '@rocket.chat/fuselage';
import { useState } from 'react';

type VoipDialPadProps = {
  onNumberChange: (number: string) => void;
  onCall: (number: string) => void;
  disabled?: boolean;
};

const VoipDialPad = ({ onNumberChange, onCall, disabled = false }: VoipDialPadProps) => {
  const [number, setNumber] = useState('');

  const handleNumberClick = (digit: string) => {
    const newNumber = number + digit;
    setNumber(newNumber);
    onNumberChange(newNumber);
  };

  const handleCall = () => {
    if (number.trim()) {
      onCall(number);
    }
  };

  const dialPadButtons = [
    ['1', '2', '3'],
    ['4', '5', '6'],
    ['7', '8', '9'],
    ['*', '0', '#']
  ];

  return (
    <Box display='flex' flexDirection='column' gap='x4'>
      <Box display='flex' justifyContent='center' alignItems='center' p='x8'>
        <Text fontScale='h1'>{number || 'Enter number'}</Text>
      </Box>
      
      <Box display='flex' flexDirection='column' gap='x2'>
        {dialPadButtons.map((row, rowIndex) => (
          <Box key={rowIndex} display='flex' gap='x2'>
            {row.map((digit) => (
              <Button
                key={digit}
                onClick={() => handleNumberClick(digit)}
                disabled={disabled}
                size='x48'
                square
              >
                {digit}
              </Button>
            ))}
          </Box>
        ))}
      </Box>
      
      <Button
        onClick={handleCall}
        disabled={disabled || !number.trim()}
        primary
        size='x48'
      >
        Call
      </Button>
    </Box>
  );
};
```

### **3. VoIP Timer**
Call duration timer component:

```typescript
import { Text } from '@rocket.chat/fuselage';
import { useState, useEffect } from 'react';

type VoipTimerProps = {
  isActive: boolean;
  startTime?: Date;
};

const VoipTimer = ({ isActive, startTime }: VoipTimerProps) => {
  const [duration, setDuration] = useState(0);

  useEffect(() => {
    let interval: NodeJS.Timeout;
    
    if (isActive && startTime) {
      interval = setInterval(() => {
        const now = new Date();
        const diff = Math.floor((now.getTime() - startTime.getTime()) / 1000);
        setDuration(diff);
      }, 1000);
    }

    return () => {
      if (interval) {
        clearInterval(interval);
      }
    };
  }, [isActive, startTime]);

  const formatTime = (seconds: number) => {
    const hours = Math.floor(seconds / 3600);
    const minutes = Math.floor((seconds % 3600) / 60);
    const secs = seconds % 60;
    
    if (hours > 0) {
      return `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
    }
    return `${minutes.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
  };

  return (
    <Text fontScale='p2' color='neutral-600'>
      {formatTime(duration)}
    </Text>
  );
};
```

### **4. VoIP Status**
Call status indicator component:

```typescript
import { Box, Text, Icon } from '@rocket.chat/fuselage';
import { useVoip } from '../hooks/useVoip';

type VoipStatusProps = {
  showDetails?: boolean;
};

const VoipStatus = ({ showDetails = false }: VoipStatusProps) => {
  const { isConnected, isIncoming, isOutgoing, isOnHold, session } = useVoip();

  const getStatusInfo = () => {
    if (isOnHold) {
      return { icon: 'pause', text: 'On Hold', color: 'warning' };
    }
    if (isIncoming) {
      return { icon: 'phone-in', text: 'Incoming Call', color: 'success' };
    }
    if (isOutgoing) {
      return { icon: 'phone-out', text: 'Outgoing Call', color: 'info' };
    }
    if (isConnected) {
      return { icon: 'phone', text: 'Connected', color: 'success' };
    }
    return { icon: 'phone-off', text: 'Disconnected', color: 'neutral' };
  };

  const statusInfo = getStatusInfo();

  return (
    <Box display='flex' alignItems='center' gap='x4'>
      <Icon name={statusInfo.icon} color={statusInfo.color} size='x20' />
      <Text fontScale='p2' color={statusInfo.color}>
        {statusInfo.text}
      </Text>
      {showDetails && session && (
        <Text fontScale='p1' color='neutral-600'>
          {session.remoteNumber}
        </Text>
      )}
    </Box>
  );
};
```

### **5. VoIP Contact ID**
Contact identification component:

```typescript
import { Box, Text, Avatar } from '@rocket.chat/fuselage';
import { useVoip } from '../hooks/useVoip';

type VoipContactIdProps = {
  showAvatar?: boolean;
  showName?: boolean;
  showNumber?: boolean;
};

const VoipContactId = ({ 
  showAvatar = true, 
  showName = true, 
  showNumber = true 
}: VoipContactIdProps) => {
  const { session } = useVoip();

  if (!session) {
    return null;
  }

  return (
    <Box display='flex' alignItems='center' gap='x4'>
      {showAvatar && (
        <Avatar
          size='x32'
          src={session.contactAvatar}
          title={session.contactName || session.remoteNumber}
        />
      )}
      
      <Box display='flex' flexDirection='column'>
        {showName && session.contactName && (
          <Text fontScale='p2' fontWeight='bold'>
            {session.contactName}
          </Text>
        )}
        {showNumber && (
          <Text fontScale='p1' color='neutral-600'>
            {session.remoteNumber}
          </Text>
        )}
      </Box>
    </Box>
  );
};
```

### **6. VoIP Action Button**
Individual action button component:

```typescript
import { Button, Icon } from '@rocket.chat/fuselage';
import type { ComponentProps } from 'react';

type VoipActionButtonProps = ComponentProps<typeof Button> & {
  icon: string;
  action: 'answer' | 'reject' | 'end' | 'hold' | 'mute' | 'transfer';
  onClick: () => void;
  disabled?: boolean;
  variant?: 'success' | 'danger' | 'warning' | 'neutral';
};

const VoipActionButton = ({ 
  icon, 
  action, 
  onClick, 
  disabled = false,
  variant = 'neutral',
  ...props 
}: VoipActionButtonProps) => {
  return (
    <Button
      onClick={onClick}
      disabled={disabled}
      variant={variant}
      size='x48'
      square
      {...props}
    >
      <Icon name={icon} size='x20' />
    </Button>
  );
};
```

### **7. VoIP Actions**
Action button container component:

```typescript
import { Box } from '@rocket.chat/fuselage';
import { useVoip } from '../hooks/useVoip';
import VoipActionButton from './VoipActionButton';

const VoipActions = () => {
  const { 
    isConnected, 
    isIncoming, 
    isOutgoing, 
    isOnHold, 
    isMuted,
    answerCall,
    rejectCall,
    endCall,
    holdCall,
    muteCall
  } = useVoip();

  return (
    <Box display='flex' gap='x4' justifyContent='center'>
      {isIncoming && (
        <>
          <VoipActionButton
            icon='phone'
            action='answer'
            onClick={answerCall}
            variant='success'
          />
          <VoipActionButton
            icon='phone-off'
            action='reject'
            onClick={rejectCall}
            variant='danger'
          />
        </>
      )}
      
      {isConnected && (
        <>
          <VoipActionButton
            icon='phone-off'
            action='end'
            onClick={endCall}
            variant='danger'
          />
          <VoipActionButton
            icon={isOnHold ? 'play' : 'pause'}
            action='hold'
            onClick={holdCall}
            variant='warning'
          />
          <VoipActionButton
            icon={isMuted ? 'mic' : 'mic-off'}
            action='mute'
            onClick={muteCall}
            variant='neutral'
          />
        </>
      )}
    </Box>
  );
};
```

### **8. VoIP Popup**
Floating call interface component:

```typescript
import { Box, Button, Icon } from '@rocket.chat/fuselage';
import { useVoip } from '../hooks/useVoip';
import VoipContactId from './VoipContactId';
import VoipTimer from './VoipTimer';
import VoipActions from './VoipActions';

const VoipPopup = () => {
  const { isConnected, isIncoming, isOutgoing, session } = useVoip();

  if (!isConnected && !isIncoming && !isOutgoing) {
    return null;
  }

  return (
    <Box
      position='fixed'
      bottom='x16'
      right='x16'
      backgroundColor='surface'
      borderWidth='default'
      borderColor='neutral-300'
      borderRadius='x4'
      p='x8'
      minWidth='x200'
      boxShadow='elevation-2'
    >
      <Box display='flex' flexDirection='column' gap='x4'>
        <VoipContactId showAvatar showName showNumber />
        
        {(isConnected || isOutgoing) && session && (
          <VoipTimer isActive={isConnected} startTime={session.startTime} />
        )}
        
        <VoipActions />
      </Box>
    </Box>
  );
};
```

## 📋 **Component Categories**

### **1. Core VoIP Components**
- **VoipProvider**: Main VoIP context provider
- **VoipDialPad**: Number input and dialing interface
- **VoipTimer**: Call duration timer
- **VoipStatus**: Call status indicators

### **2. Contact Components**
- **VoipContactId**: Contact identification and display
- **VoipActions**: Action button container
- **VoipActionButton**: Individual action buttons

### **3. Interface Components**
- **VoipPopup**: Floating call interface
- **VoipPopupDraggable**: Draggable popup interface
- **VoipPopupPortal**: Portal-based popup rendering
- **VoipSettingsButton**: Settings access button
- **VoipTransferModal**: Call transfer modal

## 💡 **Usage Examples**

### **1. Basic VoIP Integration**
```typescript
import { VoipProvider, VoipDialPad, VoipPopup } from '@rocket.chat/ui-voip';

const VoipApp = () => {
  return (
    <VoipProvider>
      <div>
        <h1>VoIP Interface</h1>
        <VoipDialPad 
          onNumberChange={(number) => console.log('Number:', number)}
          onCall={(number) => console.log('Calling:', number)}
        />
        <VoipPopup />
      </div>
    </VoipProvider>
  );
};
```

### **2. Custom VoIP Interface**
```typescript
import { useVoip, VoipContactId, VoipTimer, VoipActions } from '@rocket.chat/ui-voip';

const CustomVoipInterface = () => {
  const { isConnected, session } = useVoip();

  if (!isConnected || !session) {
    return null;
  }

  return (
    <div className="custom-voip-interface">
      <VoipContactId showAvatar showName showNumber />
      <VoipTimer isActive={isConnected} startTime={session.startTime} />
      <VoipActions />
    </div>
  );
};
```

### **3. VoIP with Custom Actions**
```typescript
import { VoipActionButton, useVoip } from '@rocket.chat/ui-voip';

const CustomVoipActions = () => {
  const { transferCall } = useVoip();

  const handleTransfer = () => {
    const transferNumber = prompt('Enter transfer number:');
    if (transferNumber) {
      transferCall(transferNumber);
    }
  };

  return (
    <div>
      <VoipActionButton
        icon='transfer'
        action='transfer'
        onClick={handleTransfer}
        variant='neutral'
      />
    </div>
  );
};
```

### **4. VoIP Status Monitoring**
```typescript
import { VoipStatus, useVoip } from '@rocket.chat/ui-voip';

const VoipStatusMonitor = () => {
  const { isConnected, isIncoming, isOutgoing } = useVoip();

  return (
    <div>
      <h3>Call Status</h3>
      <VoipStatus showDetails />
      
      {isConnected && <p>Call is active</p>}
      {isIncoming && <p>Incoming call</p>}
      {isOutgoing && <p>Outgoing call</p>}
    </div>
  );
};
```

### **5. VoIP with Dial Pad**
```typescript
import { VoipDialPad, useVoip } from '@rocket.chat/ui-voip';

const VoipDialPadInterface = () => {
  const { startCall } = useVoip();
  const [currentNumber, setCurrentNumber] = useState('');

  const handleNumberChange = (number: string) => {
    setCurrentNumber(number);
  };

  const handleCall = (number: string) => {
    startCall(number);
  };

  return (
    <div>
      <h3>Dial Pad</h3>
      <p>Current number: {currentNumber}</p>
      <VoipDialPad 
        onNumberChange={handleNumberChange}
        onCall={handleCall}
      />
    </div>
  );
};
```

## 🔗 **VoIP Integration Patterns**

### **1. SIP Integration**
```typescript
// Integrating with SIP.js for WebRTC communication
const useSipIntegration = () => {
  const [sipSession, setSipSession] = useState(null);
  
  const initializeSip = useCallback((config) => {
    // SIP.js initialization
    const session = new SIP.Session(config);
    setSipSession(session);
  }, []);
  
  const makeCall = useCallback((number) => {
    if (sipSession) {
      sipSession.call(number);
    }
  }, [sipSession]);
  
  return { sipSession, initializeSip, makeCall };
};
```

### **2. Call State Management**
```typescript
// Comprehensive call state management
const useCallState = () => {
  const [callState, setCallState] = useState('idle');
  const [callDuration, setCallDuration] = useState(0);
  const [remoteNumber, setRemoteNumber] = useState('');
  
  const updateCallState = useCallback((newState) => {
    setCallState(newState);
  }, []);
  
  const startCallTimer = useCallback(() => {
    // Timer logic for call duration
  }, []);
  
  return { 
    callState, 
    callDuration, 
    remoteNumber, 
    updateCallState, 
    startCallTimer 
  };
};
```

### **3. Accessibility Integration**
```typescript
// Accessibility-focused VoIP usage
const AccessibleVoipInterface = () => {
  const { isConnected, session } = useVoip();
  
  return (
    <div role="application" aria-label="Voice over IP interface">
      {isConnected && session && (
        <div>
          <div aria-live="polite">
            Call with {session.contactName || session.remoteNumber}
          </div>
          <VoipActions />
        </div>
      )}
    </div>
  );
};
```

## 📁 **File Structure**

```
src/
├── components/           # VoIP UI components
│   ├── VoipDialPad/     # Dial pad component
│   ├── VoipTimer/       # Call timer component
│   ├── VoipStatus/      # Status indicators
│   ├── VoipContactId/   # Contact identification
│   ├── VoipActionButton/ # Action buttons
│   ├── VoipActions/     # Action containers
│   ├── VoipSettingsButton/ # Settings button
│   ├── VoipPopupDraggable/ # Draggable popup
│   ├── VoipPopupPortal/ # Portal popup
│   ├── VoipPopup/       # Floating interface
│   ├── VoipTransferModal/ # Transfer modal
│   └── index.ts         # Component exports
├── contexts/            # VoIP contexts
├── hooks/               # Custom hooks
├── providers/           # Context providers
├── definitions/         # Type definitions
├── lib/                 # Utility libraries
├── utils/               # Helper functions
└── index.ts            # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. VoIP Initialization**
- SIP session setup and configuration
- WebRTC media stream initialization
- Call state management setup

### **2. Call Management**
- Incoming call detection and handling
- Outgoing call initiation and progress
- Call state transitions and updates

### **3. Media Handling**
- Audio stream management
- Mute/unmute functionality
- Hold/resume capabilities

### **4. Call Termination**
- Call cleanup and resource management
- Session termination and cleanup
- State reset and cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Integrated Voice Communication**
- Seamless voice communication within the platform
- Consistent VoIP interface across all applications
- Real-time call management and monitoring

### **2. Development Efficiency**
- Reusable VoIP components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive call state management

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized WebRTC communication
- Efficient call state management
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Context Integration**
- Integration with @rocket.chat/ui-contexts for state management
- Real-time call updates and synchronization
- User and contact context integration

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Voice command integration

### **4. Performance Integration**
- Efficient WebRTC communication
- Call state optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking
- **sip.js**: SIP protocol implementation
- **@tanstack/react-query**: Data fetching and caching

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/ui-avatar**: Avatar components

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/icons**: Icon library
- **@rocket.chat/emitter**: Event emission system

## 🚀 **Development Philosophy**

### **1. Component-First Architecture**
- Modular component design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive prop interfaces and validation

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Real-time Communication**
- Efficient WebRTC integration with SIP.js
- Real-time call state management
- Optimized media stream handling

### **4. Performance Optimization**
- Efficient VoIP communication
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Voice command integration

The `ui-voip` package serves as the foundation for all VoIP features in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible VoIP components that enable rapid development of consistent and high-quality voice communication interfaces. 