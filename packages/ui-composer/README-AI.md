# @rocket.chat/ui-composer

## Overview

The `ui-composer` package is the **message composition components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for message creation, editing, and interaction. This package implements a sophisticated composer architecture with full TypeScript support, offering everything from basic text input to complex message composition features while maintaining consistency with Rocket.Chat's messaging system and user experience patterns.

## 🎯 **Purpose & Role**

### **1. Message Composition Foundation**
- Provides specialized React components for message creation and editing
- Implements consistent composition patterns across all messaging interfaces
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of message composition features

### **2. User Experience Enhancement**
- Delivers intuitive and accessible message composition interfaces
- Implements responsive design patterns for various input methods
- Provides interactive components with proper event handling
- Ensures consistent messaging experience across all applications

### **3. Composer Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive testing with Storybook integration
- Accessibility compliance with ARIA standards
- Performance optimization for real-time message composition

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI Composer    │◄──►│   Message       │
│   Messaging     │    │   (Components)   │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Composer Library    │
                   │   • Message Input     │
                   │   • Toolbar Actions   │
                   │   • Footer Callouts   │
                   │   • Composition Hints │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **10+ Composer Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Storybook Integration** for component documentation and testing
- **Accessibility Compliance** with ARIA standards
- **Responsive Design** for all input methods

## 🔧 **Core Components**

### **1. Message Composer Container**
Main composer wrapper component:

```typescript
import { Box } from '@rocket.chat/fuselage';
import type { ElementType, HTMLAttributes, ReactElement, ReactNode } from 'react';
import { forwardRef } from 'react';

type MessageComposerProps = Omit<HTMLAttributes<HTMLElement>, 'is'> & {
  children: ReactNode;
  is?: ElementType<any>;
  variant?: 'default' | 'error' | 'editing';
};

const MessageComposer = forwardRef<HTMLElement, MessageComposerProps>(
  function MessageComposer({ variant, ...props }, ref): ReactElement {
    return (
      <Box
        rcx-input-box__wrapper
        mbs={2}
        bg={variant === 'editing' ? 'status-background-warning-2' : undefined}
        ref={ref}
        role='group'
        display='flex'
        flexDirection='column'
        overflow='hidden'
        p={0}
        {...props}
      />
    );
  }
);
```

### **2. Message Composer Input**
Text input component for message composition:

```typescript
import { css } from '@rocket.chat/css-in-js';
import { Box, Palette } from '@rocket.chat/fuselage';
import type { ComponentProps } from 'react';
import { forwardRef } from 'react';

const messageComposerInputStyle = css`
  resize: none;

  &::placeholder {
    color: ${Palette.text['font-annotation']};
  }
`;

type MessageComposerInputProps = ComponentProps<typeof Box>;

const MessageComposerInput = forwardRef<HTMLTextAreaElement, MessageComposerInputProps>(
  function MessageComposerInput(props, ref) {
    return (
      <Box
        className={[messageComposerInputStyle, 'rc-message-box__textarea js-input-message']}
        color='default'
        width='full'
        minHeight={52}
        maxHeight={155}
        rows={1}
        fontScale='p2'
        ref={ref}
        pi={12}
        pb={16}
        borderWidth={0}
        is='textarea'
        {...props}
      />
    );
  }
);
```

### **3. Message Composer Toolbar**
Action toolbar for composer features:

```typescript
import { Box } from '@rocket.chat/fuselage';
import type { ComponentProps } from 'react';

type MessageComposerToolbarProps = ComponentProps<typeof Box>;

const MessageComposerToolbar = ({ children, ...props }: MessageComposerToolbarProps) => {
  return (
    <Box
      display='flex'
      alignItems='center'
      justifyContent='space-between'
      pi={12}
      pb={8}
      borderBlockStartWidth='default'
      borderColor='neutral-200'
      {...props}
    >
      {children}
    </Box>
  );
};

// Toolbar Actions Component
const MessageComposerToolbarActions = ({ children, ...props }: ComponentProps<typeof Box>) => {
  return (
    <Box display='flex' alignItems='center' gap='x4' {...props}>
      {children}
    </Box>
  );
};

// Toolbar Submit Component
const MessageComposerToolbarSubmit = ({ children, ...props }: ComponentProps<typeof Box>) => {
  return (
    <Box display='flex' alignItems='center' {...props}>
      {children}
    </Box>
  );
};
```

### **4. Message Composer Actions**
Individual action components:

```typescript
// Composer Action Component
const MessageComposerAction = ({ 
  icon, 
  onClick, 
  title, 
  disabled = false,
  ...props 
}: MessageComposerActionProps) => {
  return (
    <Button
      icon={icon}
      onClick={onClick}
      title={title}
      disabled={disabled}
      size='x24'
      {...props}
    />
  );
};

// Composer Button Component
const MessageComposerButton = ({ 
  children, 
  onClick, 
  disabled = false,
  ...props 
}: MessageComposerButtonProps) => {
  return (
    <Button
      onClick={onClick}
      disabled={disabled}
      size='x24'
      {...props}
    >
      {children}
    </Button>
  );
};

// Actions Divider Component
const MessageComposerActionsDivider = ({ ...props }: ComponentProps<typeof Box>) => {
  return (
    <Box
      width='x1'
      height='x16'
      backgroundColor='neutral-300'
      marginInline='x4'
      {...props}
    />
  );
};
```

### **5. Message Composer Hints**
Composition hints and suggestions:

```typescript
import { Box, Text } from '@rocket.chat/fuselage';
import type { ComponentProps } from 'react';

type MessageComposerHintProps = ComponentProps<typeof Box> & {
  hint: string;
  variant?: 'info' | 'warning' | 'error';
};

const MessageComposerHint = ({ 
  hint, 
  variant = 'info',
  ...props 
}: MessageComposerHintProps) => {
  const colors = {
    info: 'info',
    warning: 'warning',
    error: 'danger'
  };

  return (
    <Box
      display='flex'
      alignItems='center'
      gap='x4'
      pi={12}
      pb={8}
      {...props}
    >
      <Icon name='info' size='x16' color={colors[variant]} />
      <Text size='sm' color={colors[variant]}>
        {hint}
      </Text>
    </Box>
  );
};
```

### **6. Message Footer Callout**
Footer callout components for additional features:

```typescript
import { Box, Text } from '@rocket.chat/fuselage';
import type { ComponentProps } from 'react';

type MessageFooterCalloutProps = ComponentProps<typeof Box> & {
  title: string;
  description?: string;
  action?: ReactNode;
};

const MessageFooterCallout = ({ 
  title, 
  description, 
  action,
  ...props 
}: MessageFooterCalloutProps) => {
  return (
    <Box
      display='flex'
      alignItems='center'
      justifyContent='space-between'
      pi={12}
      pb={8}
      backgroundColor='neutral-100'
      borderBlockStartWidth='default'
      borderColor='neutral-200'
      {...props}
    >
      <Box>
        <Text size='sm' fontWeight='bold'>
          {title}
        </Text>
        {description && (
          <Text size='sm' color='neutral-600'>
            {description}
          </Text>
        )}
      </Box>
      {action && (
        <Box>
          {action}
        </Box>
      )}
    </Box>
  );
};
```

## 📋 **Component Categories**

### **1. Core Composer Components**
- **MessageComposer**: Main composer container wrapper
- **MessageComposerInput**: Text input for message composition
- **MessageComposerSkeleton**: Loading skeleton for composer

### **2. Toolbar Components**
- **MessageComposerToolbar**: Main toolbar container
- **MessageComposerToolbarActions**: Action buttons container
- **MessageComposerToolbarSubmit**: Submit button container

### **3. Action Components**
- **MessageComposerAction**: Individual action buttons
- **MessageComposerButton**: Custom action buttons
- **MessageComposerActionsDivider**: Visual separators

### **4. Helper Components**
- **MessageComposerHint**: Composition hints and suggestions
- **MessageComposerIcon**: Icon components for actions
- **MessageFooterCallout**: Footer callout components

## 💡 **Usage Examples**

### **1. Basic Message Composer**
```typescript
import { 
  MessageComposer, 
  MessageComposerInput, 
  MessageComposerToolbar,
  MessageComposerToolbarActions,
  MessageComposerToolbarSubmit 
} from '@rocket.chat/ui-composer';

const BasicComposer = () => {
  const [message, setMessage] = useState('');
  
  const handleSubmit = () => {
    // Handle message submission
    console.log('Message:', message);
  };
  
  return (
    <MessageComposer>
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type your message..."
      />
      <MessageComposerToolbar>
        <MessageComposerToolbarActions>
          <MessageComposerAction
            icon="emoji"
            title="Add emoji"
            onClick={() => console.log('Emoji picker')}
          />
          <MessageComposerAction
            icon="attachment"
            title="Attach file"
            onClick={() => console.log('File picker')}
          />
        </MessageComposerToolbarActions>
        <MessageComposerToolbarSubmit>
          <MessageComposerButton
            onClick={handleSubmit}
            disabled={!message.trim()}
          >
            Send
          </MessageComposerButton>
        </MessageComposerToolbarSubmit>
      </MessageComposerToolbar>
    </MessageComposer>
  );
};
```

### **2. Advanced Composer with Hints**
```typescript
import { 
  MessageComposer, 
  MessageComposerInput, 
  MessageComposerHint,
  MessageFooterCallout 
} from '@rocket.chat/ui-composer';

const AdvancedComposer = () => {
  const [message, setMessage] = useState('');
  const [showHint, setShowHint] = useState(false);
  
  useEffect(() => {
    setShowHint(message.length > 0 && message.length < 10);
  }, [message]);
  
  return (
    <MessageComposer>
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type your message..."
      />
      {showHint && (
        <MessageComposerHint hint="Keep typing to compose your message" />
      )}
      <MessageFooterCallout
        title="Message Preview"
        description="Your message will be sent to the current channel"
      >
        <Button size='sm'>Preview</Button>
      </MessageFooterCallout>
    </MessageComposer>
  );
};
```

### **3. Composer with Custom Actions**
```typescript
import { 
  MessageComposer, 
  MessageComposerInput, 
  MessageComposerToolbar,
  MessageComposerActionsDivider 
} from '@rocket.chat/ui-composer';

const CustomComposer = () => {
  const [message, setMessage] = useState('');
  
  return (
    <MessageComposer>
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type your message..."
      />
      <MessageComposerToolbar>
        <MessageComposerToolbarActions>
          <MessageComposerAction
            icon="emoji"
            title="Add emoji"
            onClick={() => console.log('Emoji picker')}
          />
          <MessageComposerAction
            icon="attachment"
            title="Attach file"
            onClick={() => console.log('File picker')}
          />
          <MessageComposerActionsDivider />
          <MessageComposerAction
            icon="code"
            title="Add code block"
            onClick={() => console.log('Code block')}
          />
          <MessageComposerAction
            icon="quote"
            title="Add quote"
            onClick={() => console.log('Quote')}
          />
        </MessageComposerToolbarActions>
      </MessageComposerToolbar>
    </MessageComposer>
  );
};
```

### **4. Composer with Error State**
```typescript
import { 
  MessageComposer, 
  MessageComposerInput, 
  MessageComposerHint 
} from '@rocket.chat/ui-composer';

const ErrorComposer = () => {
  const [message, setMessage] = useState('');
  const [hasError, setHasError] = useState(false);
  
  return (
    <MessageComposer variant={hasError ? 'error' : 'default'}>
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type your message..."
      />
      {hasError && (
        <MessageComposerHint 
          hint="Message cannot be empty" 
          variant="error" 
        />
      )}
    </MessageComposer>
  );
};
```

### **5. Composer with Editing State**
```typescript
import { 
  MessageComposer, 
  MessageComposerInput, 
  MessageComposerToolbar 
} from '@rocket.chat/ui-composer';

const EditingComposer = () => {
  const [message, setMessage] = useState('Original message');
  const [isEditing, setIsEditing] = useState(true);
  
  return (
    <MessageComposer variant={isEditing ? 'editing' : 'default'}>
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Edit your message..."
      />
      <MessageComposerToolbar>
        <MessageComposerToolbarActions>
          <MessageComposerButton
            onClick={() => setIsEditing(false)}
          >
            Cancel
          </MessageComposerButton>
        </MessageComposerToolbarActions>
        <MessageComposerToolbarSubmit>
          <MessageComposerButton
            onClick={() => console.log('Save edited message')}
          >
            Save
          </MessageComposerButton>
        </MessageComposerToolbarSubmit>
      </MessageComposerToolbar>
    </MessageComposer>
  );
};
```

## 🔗 **Composer Integration Patterns**

### **1. State Management Integration**
```typescript
// Integrating with React state management
const useComposerState = () => {
  const [message, setMessage] = useState('');
  const [attachments, setAttachments] = useState([]);
  const [isTyping, setIsTyping] = useState(false);
  
  const handleMessageChange = useCallback((value) => {
    setMessage(value);
    setIsTyping(true);
    
    // Debounce typing indicator
    setTimeout(() => setIsTyping(false), 1000);
  }, []);
  
  const handleSubmit = useCallback(() => {
    if (message.trim()) {
      // Submit message logic
      setMessage('');
      setAttachments([]);
    }
  }, [message]);
  
  return { 
    message, 
    attachments, 
    isTyping, 
    handleMessageChange, 
    handleSubmit 
  };
};
```

### **2. Event Handling Integration**
```typescript
// Comprehensive event handling
const useComposerEvents = () => {
  const handleKeyPress = useCallback((e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSubmit();
    }
  }, [handleSubmit]);
  
  const handlePaste = useCallback((e) => {
    const items = e.clipboardData.items;
    // Handle file paste logic
  }, []);
  
  const handleDrop = useCallback((e) => {
    e.preventDefault();
    const files = e.dataTransfer.files;
    // Handle file drop logic
  }, []);
  
  return { handleKeyPress, handlePaste, handleDrop };
};
```

### **3. Accessibility Integration**
```typescript
// Accessibility-focused composer
const AccessibleComposer = () => {
  const [message, setMessage] = useState('');
  
  return (
    <MessageComposer role="group" aria-label="Message composer">
      <MessageComposerInput
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type your message..."
        aria-label="Message text input"
        aria-describedby="message-hint"
      />
      <MessageComposerHint 
        id="message-hint"
        hint="Press Enter to send, Shift+Enter for new line" 
      />
    </MessageComposer>
  );
};
```

## 📁 **File Structure**

```
src/
├── MessageComposer/           # Main composer components
│   ├── MessageComposer.tsx   # Main composer container
│   ├── MessageComposerInput.tsx # Text input component
│   ├── MessageComposerToolbar.tsx # Toolbar container
│   ├── MessageComposerToolbarActions.tsx # Actions container
│   ├── MessageComposerToolbarSubmit.tsx # Submit container
│   ├── MessageComposerAction.tsx # Individual actions
│   ├── MessageComposerButton.tsx # Custom buttons
│   ├── MessageComposerActionsDivider.tsx # Visual separators
│   ├── MessageComposerHint.tsx # Hints and suggestions
│   ├── MessageComposerIcon.tsx # Icon components
│   ├── MessageComposerSkeleton.tsx # Loading skeleton
│   └── index.ts              # Component exports
├── MessageFooterCallout/      # Footer callout components
└── index.ts                  # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Component Initialization**
- Component mounting with proper TypeScript types
- Props validation and default value assignment
- Context integration and state initialization

### **2. User Interaction**
- Event handling with proper TypeScript event types
- State updates and re-rendering optimization
- Accessibility compliance and keyboard navigation

### **3. Message Composition**
- Text input handling and validation
- File attachment processing
- Real-time typing indicators

### **4. Component Cleanup**
- Event listener cleanup and memory management
- State cleanup and form reset
- File upload cancellation

## 🎯 **Benefits for Rocket.Chat**

### **1. Consistent Messaging Experience**
- Unified composer interface across all messaging features
- Consistent interaction patterns and visual feedback
- Accessibility compliance for all users

### **2. Development Efficiency**
- Reusable composer components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive testing with Storybook integration

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized rendering with React best practices
- Efficient state management and updates
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Messaging System Integration**
- Integration with message parsing and rendering
- Real-time typing indicators and status updates
- File upload and attachment handling

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

### **4. Testing Integration**
- Storybook integration for component documentation
- Comprehensive unit testing with Jest
- Integration testing with React Testing Library

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/icons**: Icon library
- **@react-aria/toolbar**: Accessibility toolbar support

### **Development Dependencies**
- **@rocket.chat/storybook-config**: Storybook configuration
- **@rocket.chat/jest-presets**: Testing configuration
- **@rocket.chat/tsconfig**: TypeScript configuration

## 🚀 **Development Philosophy**

### **1. Component-First Architecture**
- Modular component design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive prop interfaces and validation

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Accessibility First**
- ARIA compliance for all interactive components
- Keyboard navigation support
- Screen reader compatibility

### **4. Performance Optimization**
- Efficient rendering with React best practices
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Testing Excellence**
- Comprehensive unit testing for all components
- Storybook integration for visual testing
- Integration testing for component interactions

The `ui-composer` package serves as the foundation for all message composition features in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible components that enable rapid development of consistent and high-quality messaging interfaces. 