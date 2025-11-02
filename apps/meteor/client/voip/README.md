# VoIP Module Documentation

## Overview
The `voip` folder contains all Voice over IP (VoIP) related functionality for Rocket.Chat's client-side application. This module provides comprehensive telephony capabilities including call management, dial pad functionality, and call wrap-up features.

## Role and Purpose
- **Primary Role**: Handles all VoIP/telephony operations in the Rocket.Chat client
- **Purpose**: Provides a complete telephony solution for making and receiving calls, managing call states, and handling call-related UI components
- **Integration**: Works with the CallContext to provide real-time call state management

## Folder Structure

```
voip/
├── components/
│   └── modals/
│       └── WrapUpCallModal.tsx
├── modal/
│   └── DialPad/
│       ├── hooks/
│       │   ├── useDialPad.ts
│       │   ├── useEnterKey.tsx
│       │   └── useLongPress.tsx
│       ├── DialInput.tsx
│       ├── DialPadModal.stories.tsx
│       ├── DialPadModal.tsx
│       ├── Pad.tsx
│       └── PadButton.tsx
└── modals/
    └── [Additional modal components]
```

## Key Components

### 1. DialPad Modal (`modal/DialPad/`)
**Purpose**: Provides a telephone-style dial pad interface for making outbound calls

**Key Files**:
- `DialPadModal.tsx`: Main dial pad modal component with call button
- `DialInput.tsx`: Input field for phone number entry
- `Pad.tsx`: Dial pad grid layout with number buttons
- `PadButton.tsx`: Individual dial pad button component

**Features**:
- Numeric keypad (0-9) with special characters (*, #, +)
- Long press support for special characters
- Real-time input validation
- Call button with visual feedback
- Keyboard support (Enter key to make call)

**Hooks**:
- `useDialPad.ts`: Main logic for dial pad state management
- `useEnterKey.tsx`: Handles Enter key press for call initiation
- `useLongPress.tsx`: Manages long press gestures for special characters

### 2. Wrap-Up Call Modal (`components/modals/WrapUpCallModal.tsx`)
**Purpose**: Provides interface for agents to add notes and tags when concluding calls

**Features**:
- Text area for call notes/comments
- Tag selection interface
- Form validation
- Integration with call closing workflow

**Functionality**:
- Allows agents to document call outcomes
- Supports tagging for call categorization
- Integrates with call summary system
- Provides structured call wrap-up process

## Core Functionality

### Call Management
- **Outbound Calls**: Initiate calls through dial pad interface
- **Call State Tracking**: Monitor call status (ringing, connected, ended)
- **Audio Device Management**: Handle microphone and speaker selection
- **Call Actions**: Mute, unmute, hold, resume, end calls

### User Interface
- **Modal-based Interface**: All VoIP interactions use modal dialogs
- **Responsive Design**: Adapts to different screen sizes
- **Accessibility**: Keyboard navigation and screen reader support
- **Visual Feedback**: Clear indication of call states and actions

### Integration Points
- **CallContext**: Uses React context for state management
- **Audio APIs**: Integrates with browser WebRTC APIs
- **Form Handling**: Uses react-hook-form for input validation
- **Internationalization**: Supports multiple languages via i18n

## Technical Implementation

### State Management
- Uses React hooks for local state management
- Integrates with CallContext for global call state
- Form state managed with react-hook-form

### Event Handling
- Click events for dial pad buttons
- Long press events for special characters
- Keyboard events for accessibility
- Form submission events

### Validation
- Phone number format validation
- Required field validation
- Real-time input validation
- Error message display

## Usage Examples

### Making an Outbound Call
```typescript
// Open dial pad modal
const openDialPad = () => {
  setModal(<DialPadModal handleClose={closeModal} />);
};

// Handle call initiation
const handleCall = (phoneNumber: string) => {
  outboundClient.makeCall(phoneNumber);
};
```

### Call Wrap-Up
```typescript
// Open wrap-up modal
const openWrapUpModal = () => {
  setModal(<WrapUpCallModal closeRoom={handleCloseRoom} />);
};

// Handle call closure with notes
const handleCloseRoom = (data?: { comment?: string; tags?: string[] }) => {
  // Process call wrap-up data
};
```

## Dependencies
- `@rocket.chat/fuselage`: UI components
- `react-hook-form`: Form management
- `react-i18next`: Internationalization
- `@rocket.chat/ui-contexts`: Modal management

## Error Handling
- Network connectivity issues
- Invalid phone number formats
- Audio device access failures
- Call initiation failures

## Security Considerations
- Phone number validation and sanitization
- Secure audio stream handling
- Permission management for audio devices
- Input sanitization for user-provided data

## Performance Considerations
- Lazy loading of modal components
- Efficient state updates
- Memory management for audio streams
- Optimized re-renders

## Future Enhancements
- Video call support
- Advanced call routing
- Call recording capabilities
- Enhanced analytics and reporting 