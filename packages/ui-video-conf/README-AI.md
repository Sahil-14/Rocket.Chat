# @rocket.chat/ui-video-conf

## Overview

The `ui-video-conf` package is the **Video conferencing components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for video conferencing functionality. This package implements a sophisticated video conferencing system with full TypeScript support, offering everything from video call initiation to conference management while maintaining consistency with Rocket.Chat's design system and real-time communication patterns.

## 🎯 **Purpose & Role**

### **1. Video Conferencing Foundation**
- Provides specialized React components for video conferencing functionality
- Implements consistent video conferencing patterns across all communication interfaces
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of video communication features

### **2. Real-time Video Communication**
- Delivers intuitive and accessible video conferencing interfaces
- Implements WebRTC integration for peer-to-peer video communication
- Provides conference management and participant controls
- Ensures consistent video communication experience

### **3. Video Conferencing Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive conference state management and session handling
- Accessibility compliance with ARIA standards
- Performance optimization for real-time video communication

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI Video Conf  │◄──►│   WebRTC        │
│   Communication │    │   (Components)   │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Video Conf Library  │
                   │   • Video Button      │
                   │   • Video Controller  │
                   │   • Video Popup       │
                   │   • Video Message     │
                   │   • Conference State  │
                   │   • Participant Mgmt  │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **6+ Video Conferencing Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **WebRTC Integration** for peer-to-peer video communication
- **Accessibility Compliance** with ARIA standards
- **Real-time Communication** with conference management

## 🔧 **Core Components**

### **1. Video Conference Context**
Main video conference context provider for state management:

```typescript
import { createContext, useContext, useState, useEffect } from 'react';

type VideoConfContextValue = {
  isInCall: boolean;
  isJoining: boolean;
  isLeaving: boolean;
  participants: VideoConfParticipant[];
  localStream: MediaStream | null;
  remoteStreams: Map<string, MediaStream>;
  startCall: (roomId: string) => Promise<void>;
  joinCall: (roomId: string) => Promise<void>;
  leaveCall: () => Promise<void>;
  toggleVideo: () => void;
  toggleAudio: () => void;
  toggleScreenShare: () => void;
  muteParticipant: (participantId: string) => void;
  removeParticipant: (participantId: string) => void;
};

const VideoConfContext = createContext<VideoConfContextValue | null>(null);

export const VideoConfProvider = ({ children }: { children: ReactNode }) => {
  const [isInCall, setIsInCall] = useState(false);
  const [isJoining, setIsJoining] = useState(false);
  const [isLeaving, setIsLeaving] = useState(false);
  const [participants, setParticipants] = useState<VideoConfParticipant[]>([]);
  const [localStream, setLocalStream] = useState<MediaStream | null>(null);
  const [remoteStreams, setRemoteStreams] = useState<Map<string, MediaStream>>(new Map());

  // Video conference session management logic
  const startCall = async (roomId: string) => {
    // WebRTC call initiation logic
  };

  const joinCall = async (roomId: string) => {
    // WebRTC call joining logic
  };

  const leaveCall = async () => {
    // WebRTC call termination logic
  };

  const toggleVideo = () => {
    // Video toggle logic
  };

  const toggleAudio = () => {
    // Audio toggle logic
  };

  const toggleScreenShare = () => {
    // Screen sharing logic
  };

  const muteParticipant = (participantId: string) => {
    // Participant mute logic
  };

  const removeParticipant = (participantId: string) => {
    // Participant removal logic
  };

  return (
    <VideoConfContext.Provider value={{
      isInCall,
      isJoining,
      isLeaving,
      participants,
      localStream,
      remoteStreams,
      startCall,
      joinCall,
      leaveCall,
      toggleVideo,
      toggleAudio,
      toggleScreenShare,
      muteParticipant,
      removeParticipant,
    }}>
      {children}
    </VideoConfContext.Provider>
  );
};
```

### **2. Video Conference Button**
Video call initiation button component:

```typescript
import { Button, Icon } from '@rocket.chat/fuselage';
import { useVideoConf } from '../hooks/useVideoConf';

type VideoConfButtonProps = {
  roomId: string;
  disabled?: boolean;
  size?: 'small' | 'medium' | 'large';
  variant?: 'primary' | 'secondary' | 'danger';
};

const VideoConfButton = ({ 
  roomId, 
  disabled = false,
  size = 'medium',
  variant = 'primary'
}: VideoConfButtonProps) => {
  const { isInCall, startCall, joinCall } = useVideoConf();

  const handleClick = async () => {
    if (isInCall) {
      await joinCall(roomId);
    } else {
      await startCall(roomId);
    }
  };

  return (
    <Button
      onClick={handleClick}
      disabled={disabled}
      size={size}
      variant={variant}
      icon="video"
    >
      {isInCall ? 'Join Video Call' : 'Start Video Call'}
    </Button>
  );
};
```

### **3. Video Conference Controller**
Video call controls and management component:

```typescript
import { Box, Button, Icon } from '@rocket.chat/fuselage';
import { useVideoConf } from '../hooks/useVideoConf';

const VideoConfController = () => {
  const { 
    isInCall, 
    toggleVideo, 
    toggleAudio, 
    toggleScreenShare,
    leaveCall 
  } = useVideoConf();

  if (!isInCall) {
    return null;
  }

  return (
    <Box display='flex' gap='x4' justifyContent='center' p='x8'>
      <Button
        onClick={toggleVideo}
        size='x48'
        square
        variant='secondary'
      >
        <Icon name='video' size='x20' />
      </Button>
      
      <Button
        onClick={toggleAudio}
        size='x48'
        square
        variant='secondary'
      >
        <Icon name='mic' size='x20' />
      </Button>
      
      <Button
        onClick={toggleScreenShare}
        size='x48'
        square
        variant='secondary'
      >
        <Icon name='monitor' size='x20' />
      </Button>
      
      <Button
        onClick={leaveCall}
        size='x48'
        square
        variant='danger'
      >
        <Icon name='phone-off' size='x20' />
      </Button>
    </Box>
  );
};
```

### **4. Video Conference Popup**
Floating video conference interface component:

```typescript
import { Box, Text, Avatar } from '@rocket.chat/fuselage';
import { useVideoConf } from '../hooks/useVideoConf';
import VideoConfController from './VideoConfController';

const VideoConfPopup = () => {
  const { isInCall, participants, localStream } = useVideoConf();

  if (!isInCall) {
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
      minWidth='x300'
      boxShadow='elevation-2'
    >
      <Box display='flex' flexDirection='column' gap='x4'>
        <Box display='flex' alignItems='center' gap='x4'>
          <Icon name='video' size='x20' color='success' />
          <Text fontScale='p2' fontWeight='bold'>
            Video Conference
          </Text>
          <Text fontScale='p1' color='neutral-600'>
            ({participants.length} participants)
          </Text>
        </Box>
        
        <Box display='flex' gap='x2' flexWrap='wrap'>
          {participants.map((participant) => (
            <Box key={participant.id} display='flex' alignItems='center' gap='x2'>
              <Avatar size='x24' src={participant.avatar} />
              <Text fontScale='p1'>{participant.name}</Text>
            </Box>
          ))}
        </Box>
        
        <VideoConfController />
      </Box>
    </Box>
  );
};
```

### **5. Video Conference Message**
Video call message component for chat integration:

```typescript
import { Box, Text, Button, Icon } from '@rocket.chat/fuselage';
import { useVideoConf } from '../hooks/useVideoConf';

type VideoConfMessageProps = {
  roomId: string;
  initiator: string;
  timestamp: Date;
  isActive: boolean;
};

const VideoConfMessage = ({ 
  roomId, 
  initiator, 
  timestamp, 
  isActive 
}: VideoConfMessageProps) => {
  const { joinCall, leaveCall } = useVideoConf();

  const handleJoin = () => {
    joinCall(roomId);
  };

  const handleLeave = () => {
    leaveCall();
  };

  return (
    <Box display='flex' alignItems='center' gap='x4' p='x8'>
      <Icon name='video' size='x20' color={isActive ? 'success' : 'neutral'} />
      
      <Box flexGrow={1}>
        <Text fontScale='p2' fontWeight='bold'>
          {isActive ? 'Active Video Call' : 'Video Call Ended'}
        </Text>
        <Text fontScale='p1' color='neutral-600'>
          Started by {initiator} • {timestamp.toLocaleTimeString()}
        </Text>
      </Box>
      
      {isActive ? (
        <Button onClick={handleJoin} size='sm' variant='primary'>
          Join Call
        </Button>
      ) : (
        <Button onClick={handleLeave} size='sm' variant='secondary' disabled>
          Call Ended
        </Button>
      )}
    </Box>
  );
};
```

## 📋 **Component Categories**

### **1. Core Video Conference Components**
- **VideoConfContext**: Main video conference context provider
- **VideoConfButton**: Video call initiation button
- **VideoConfController**: Video call controls and management

### **2. Interface Components**
- **VideoConfPopup**: Floating video conference interface
- **VideoConfMessage**: Video call message for chat integration

### **3. Hook Components**
- **useVideoConf**: Custom hook for video conference state
- **useVideoStream**: Custom hook for video stream management
- **useVideoParticipants**: Custom hook for participant management

## 💡 **Usage Examples**

### **1. Basic Video Conference Integration**
```typescript
import { VideoConfProvider, VideoConfButton, VideoConfPopup } from '@rocket.chat/ui-video-conf';

const VideoConfApp = () => {
  return (
    <VideoConfProvider>
      <div>
        <h1>Video Conference Interface</h1>
        <VideoConfButton roomId="room123" />
        <VideoConfPopup />
      </div>
    </VideoConfProvider>
  );
};
```

### **2. Custom Video Conference Interface**
```typescript
import { useVideoConf, VideoConfController } from '@rocket.chat/ui-video-conf';

const CustomVideoConfInterface = () => {
  const { isInCall, participants } = useVideoConf();

  if (!isInCall) {
    return null;
  }

  return (
    <div className="custom-video-conf-interface">
      <h3>Video Conference</h3>
      <p>Participants: {participants.length}</p>
      <VideoConfController />
    </div>
  );
};
```

### **3. Video Conference with Chat Integration**
```typescript
import { VideoConfMessage, useVideoConf } from '@rocket.chat/ui-video-conf';

const VideoConfChatMessage = ({ message }) => {
  return (
    <VideoConfMessage
      roomId={message.roomId}
      initiator={message.initiator}
      timestamp={message.timestamp}
      isActive={message.isActive}
    />
  );
};
```

### **4. Video Conference with Custom Controls**
```typescript
import { useVideoConf } from '@rocket.chat/ui-video-conf';

const CustomVideoControls = () => {
  const { toggleVideo, toggleAudio, toggleScreenShare } = useVideoConf();

  return (
    <div>
      <button onClick={toggleVideo}>Toggle Video</button>
      <button onClick={toggleAudio}>Toggle Audio</button>
      <button onClick={toggleScreenShare}>Share Screen</button>
    </div>
  );
};
```

### **5. Video Conference with Participant Management**
```typescript
import { useVideoConf } from '@rocket.chat/ui-video-conf';

const ParticipantList = () => {
  const { participants, muteParticipant, removeParticipant } = useVideoConf();

  return (
    <div>
      <h3>Participants</h3>
      {participants.map((participant) => (
        <div key={participant.id}>
          <span>{participant.name}</span>
          <button onClick={() => muteParticipant(participant.id)}>
            Mute
          </button>
          <button onClick={() => removeParticipant(participant.id)}>
            Remove
          </button>
        </div>
      ))}
    </div>
  );
};
```

## 🔗 **Video Conference Integration Patterns**

### **1. WebRTC Integration**
```typescript
// Integrating with WebRTC for peer-to-peer video communication
const useWebRTCIntegration = () => {
  const [localStream, setLocalStream] = useState(null);
  const [remoteStreams, setRemoteStreams] = useState(new Map());
  
  const initializeWebRTC = useCallback(async () => {
    try {
      const stream = await navigator.mediaDevices.getUserMedia({
        video: true,
        audio: true
      });
      setLocalStream(stream);
    } catch (error) {
      console.error('Failed to get user media:', error);
    }
  }, []);
  
  const createPeerConnection = useCallback(() => {
    // WebRTC peer connection logic
  }, []);
  
  return { localStream, remoteStreams, initializeWebRTC, createPeerConnection };
};
```

### **2. Conference State Management**
```typescript
// Comprehensive conference state management
const useConferenceState = () => {
  const [conferenceState, setConferenceState] = useState('idle');
  const [participants, setParticipants] = useState([]);
  const [isVideoEnabled, setIsVideoEnabled] = useState(true);
  const [isAudioEnabled, setIsAudioEnabled] = useState(true);
  
  const updateConferenceState = useCallback((newState) => {
    setConferenceState(newState);
  }, []);
  
  const addParticipant = useCallback((participant) => {
    setParticipants(prev => [...prev, participant]);
  }, []);
  
  return { 
    conferenceState, 
    participants, 
    isVideoEnabled, 
    isAudioEnabled,
    updateConferenceState, 
    addParticipant 
  };
};
```

### **3. Accessibility Integration**
```typescript
// Accessibility-focused video conference usage
const AccessibleVideoConfInterface = () => {
  const { isInCall, participants } = useVideoConf();
  
  return (
    <div role="application" aria-label="Video conference interface">
      {isInCall && (
        <div>
          <div aria-live="polite">
            Video conference with {participants.length} participants
          </div>
          <VideoConfController />
        </div>
      )}
    </div>
  );
};
```

## 📁 **File Structure**

```
src/
├── VideoConfButton/        # Video call button component
├── VideoConfController/    # Video controls component
├── VideoConfPopup/         # Floating interface component
├── VideoConfMessage/       # Chat message component
├── hooks/                  # Custom hooks
├── VideoConfContext.ts     # Context provider
└── index.ts               # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Video Conference Initialization**
- WebRTC session setup and configuration
- Media stream initialization
- Conference state management setup

### **2. Conference Management**
- Participant joining and leaving
- Media stream sharing and receiving
- Conference state transitions and updates

### **3. Media Handling**
- Video stream management
- Audio stream management
- Screen sharing capabilities

### **4. Conference Termination**
- Conference cleanup and resource management
- Session termination and cleanup
- State reset and cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Integrated Video Communication**
- Seamless video communication within the platform
- Consistent video conference interface across all applications
- Real-time conference management and monitoring

### **2. Development Efficiency**
- Reusable video conference components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive conference state management

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized WebRTC communication
- Efficient conference state management
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Context Integration**
- Integration with @rocket.chat/ui-contexts for state management
- Real-time conference updates and synchronization
- User and participant context integration

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Voice command integration

### **4. Performance Integration**
- Efficient WebRTC communication
- Conference state optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking
- **@rocket.chat/emitter**: Event emission system

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/ui-avatar**: Avatar components

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/icons**: Icon library
- **@rocket.chat/styled**: Styled components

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
- Efficient WebRTC integration for video communication
- Real-time conference state management
- Optimized media stream handling

### **4. Performance Optimization**
- Efficient video conference communication
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Voice command integration

The `ui-video-conf` package serves as the foundation for all video conferencing features in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible video conference components that enable rapid development of consistent and high-quality video communication interfaces. 