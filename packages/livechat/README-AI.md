# @rocket.chat/livechat

## Overview

The `livechat` package is the **live chat functionality foundation** for Rocket.Chat, providing a comprehensive customer support widget and chat interface that can be embedded into any website. This package implements a sophisticated live chat system with full TypeScript support, offering everything from customer chat widgets to agent interfaces while maintaining consistency with Rocket.Chat's design system and real-time communication patterns.

## 🎯 **Purpose & Role**

### **1. Customer Support Foundation**
- Provides embedded live chat widget for customer support
- Implements real-time customer-agent communication
- Offers type-safe widget APIs with comprehensive configuration
- Enables rapid deployment of customer support solutions

### **2. Multi-Channel Support**
- Delivers intuitive and accessible chat interfaces
- Implements file sharing and media handling
- Provides message history and conversation management
- Ensures consistent customer experience across all touchpoints

### **3. Live Chat Architecture**
- Modular component design for easy customization
- Comprehensive widget configuration and theming
- Accessibility compliance with ARIA standards
- Performance optimization for embedded environments

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Customer      │◄──►│   Live Chat      │◄──►│   Rocket.Chat   │
│   Website       │    │   (Widget)       │    │   Server        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Live Chat Library   │
                   │   • Chat Widget       │
                   │   • Message Handling  │
                   │   • File Sharing      │
                   │   • Agent Interface   │
                   │   • Conversation Mgmt │
                   │   • Real-time Updates │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **20+ Live Chat Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Widget Embedding System** for website integration
- **Accessibility Compliance** with ARIA standards
- **Real-time Communication** with DDP client integration

## 🔧 **Core Components**

### **1. Live Chat Widget**
Main embedded chat widget component:

```typescript
import { LiveChatWidget } from './components/Widget';
import type { WidgetConfig } from './types';

export const LiveChatWidget = ({ 
  config, 
  theme = 'light',
  position = 'bottom-right',
  ...props 
}: WidgetConfig) => {
  const [isOpen, setIsOpen] = useState(false);
  const [messages, setMessages] = useState([]);
  const [agent, setAgent] = useState(null);

  const handleToggle = () => {
    setIsOpen(!isOpen);
  };

  const handleSendMessage = async (message: string) => {
    // Send message to Rocket.Chat server
    await sendMessage(message);
  };

  return (
    <WidgetContainer position={position} theme={theme} {...props}>
      <WidgetButton onClick={handleToggle} isOpen={isOpen}>
        <ChatIcon size="x24" />
      </WidgetButton>
      
      {isOpen && (
        <ChatWindow>
          <ChatHeader agent={agent} />
          <MessageList messages={messages} />
          <MessageComposer onSend={handleSendMessage} />
        </ChatWindow>
      )}
    </WidgetContainer>
  );
};
```

### **2. Message Components**
Message handling and display components:

```typescript
// Message List Component
export const MessageList = ({ messages, ...props }: MessageListProps) => {
  const messageListRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Auto-scroll to bottom on new messages
    if (messageListRef.current) {
      messageListRef.current.scrollTop = messageListRef.current.scrollHeight;
    }
  }, [messages]);

  return (
    <MessageListContainer ref={messageListRef} {...props}>
      {messages.map((message) => (
        <MessageItem key={message.id} message={message} />
      ))}
    </MessageListContainer>
  );
};

// Message Item Component
export const MessageItem = ({ message, ...props }: MessageItemProps) => {
  const { user, content, timestamp, type } = message;

  return (
    <MessageContainer type={type} {...props}>
      <MessageAvatar user={user} />
      <MessageContent>
        <MessageHeader>
          <MessageAuthor>{user.name}</MessageAuthor>
          <MessageTime>{formatTime(timestamp)}</MessageTime>
        </MessageHeader>
        <MessageText content={content} />
      </MessageContent>
    </MessageContainer>
  );
};

// Message Composer Component
export const MessageComposer = ({ onSend, ...props }: MessageComposerProps) => {
  const [message, setMessage] = useState('');
  const [isTyping, setIsTyping] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (message.trim()) {
      onSend(message);
      setMessage('');
    }
  };

  const handleTyping = (value: string) => {
    setMessage(value);
    setIsTyping(value.length > 0);
  };

  return (
    <ComposerContainer {...props}>
      <ComposerForm onSubmit={handleSubmit}>
        <ComposerInput
          value={message}
          onChange={(e) => handleTyping(e.target.value)}
          placeholder="Type your message..."
          autoComplete="off"
        />
        <ComposerButton type="submit" disabled={!message.trim()}>
          <SendIcon size="x16" />
        </ComposerButton>
      </ComposerForm>
    </ComposerContainer>
  );
};
```

### **3. File Sharing Components**
File upload and sharing functionality:

```typescript
// File Drop Target Component
export const FilesDropTarget = ({ onFiles, ...props }: FilesDropTargetProps) => {
  const [isDragOver, setIsDragOver] = useState(false);

  const handleDragOver = (e: React.DragEvent) => {
    e.preventDefault();
    setIsDragOver(true);
  };

  const handleDragLeave = () => {
    setIsDragOver(false);
  };

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault();
    setIsDragOver(false);
    
    const files = Array.from(e.dataTransfer.files);
    onFiles(files);
  };

  return (
    <DropTargetContainer
      onDragOver={handleDragOver}
      onDragLeave={handleDragLeave}
      onDrop={handleDrop}
      isDragOver={isDragOver}
      {...props}
    >
      {isDragOver && (
        <DropOverlay>
          <UploadIcon size="x48" />
          <Text>Drop files here to upload</Text>
        </DropOverlay>
      )}
    </DropTargetContainer>
  );
};

// File Upload Component
export const FileUpload = ({ file, onProgress, onComplete, ...props }: FileUploadProps) => {
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState<'uploading' | 'complete' | 'error'>('uploading');

  const uploadFile = async () => {
    try {
      const formData = new FormData();
      formData.append('file', file);

      const response = await fetch('/api/upload', {
        method: 'POST',
        body: formData,
        onUploadProgress: (progressEvent) => {
          const progress = Math.round((progressEvent.loaded * 100) / progressEvent.total);
          setProgress(progress);
          onProgress?.(progress);
        },
      });

      if (response.ok) {
        setStatus('complete');
        onComplete?.(await response.json());
      } else {
        setStatus('error');
      }
    } catch (error) {
      setStatus('error');
    }
  };

  useEffect(() => {
    uploadFile();
  }, [file]);

  return (
    <FileUploadContainer status={status} {...props}>
      <FileIcon file={file} />
      <FileInfo>
        <FileName>{file.name}</FileName>
        <FileSize>{formatFileSize(file.size)}</FileSize>
      </FileInfo>
      {status === 'uploading' && (
        <ProgressBar progress={progress} />
      )}
      {status === 'complete' && (
        <SuccessIcon size="x16" />
      )}
      {status === 'error' && (
        <ErrorIcon size="x16" />
      )}
    </FileUploadContainer>
  );
};
```

### **4. Agent Interface Components**
Agent-side chat management components:

```typescript
// Agent Chat Interface
export const AgentChatInterface = ({ conversation, ...props }: AgentChatProps) => {
  const [agentStatus, setAgentStatus] = useState<'online' | 'away' | 'offline'>('online');
  const [quickReplies, setQuickReplies] = useState([]);

  const handleStatusChange = (status: string) => {
    setAgentStatus(status);
    updateAgentStatus(status);
  };

  const handleQuickReply = (reply: string) => {
    sendMessage(reply);
  };

  return (
    <AgentInterfaceContainer {...props}>
      <AgentHeader>
        <AgentStatus status={agentStatus} onChange={handleStatusChange} />
        <AgentInfo agent={conversation.agent} />
      </AgentHeader>
      
      <ConversationInfo>
        <CustomerInfo customer={conversation.customer} />
        <ConversationHistory conversation={conversation} />
      </ConversationInfo>
      
      <QuickReplies replies={quickReplies} onSelect={handleQuickReply} />
      <MessageComposer onSend={sendMessage} />
    </AgentInterfaceContainer>
  );
};

// Agent Status Component
export const AgentStatus = ({ status, onChange, ...props }: AgentStatusProps) => {
  return (
    <StatusContainer {...props}>
      <StatusSelect value={status} onChange={(e) => onChange(e.target.value)}>
        <option value="online">Online</option>
        <option value="away">Away</option>
        <option value="offline">Offline</option>
      </StatusSelect>
      <StatusIndicator status={status} />
    </StatusContainer>
  );
};
```

### **5. Widget Configuration**
Widget configuration and theming system:

```typescript
// Widget Configuration
export const WidgetConfig = ({ 
  theme, 
  position, 
  size,
  branding,
  ...props 
}: WidgetConfigProps) => {
  const config = useMemo(() => ({
    theme: {
      primary: branding?.primaryColor || '#1d74f5',
      secondary: branding?.secondaryColor || '#f8f9fa',
      text: branding?.textColor || '#2f343d',
      background: branding?.backgroundColor || '#ffffff',
    },
    position: position || 'bottom-right',
    size: size || { width: 370, height: 600 },
    features: {
      fileUpload: true,
      emojiPicker: true,
      typingIndicator: true,
      readReceipts: true,
    },
    ...props,
  }), [theme, position, size, branding, props]);

  return (
    <ThemeProvider theme={config.theme}>
      <WidgetContainer config={config}>
        <LiveChatWidget config={config} />
      </WidgetContainer>
    </ThemeProvider>
  );
};
```

## 📋 **Component Categories**

### **1. Core Widget Components**
- **LiveChatWidget**: Main embedded chat widget
- **WidgetButton**: Chat toggle button
- **ChatWindow**: Main chat interface
- **ChatHeader**: Chat header with agent info

### **2. Message Components**
- **MessageList**: Message display container
- **MessageItem**: Individual message component
- **MessageComposer**: Message input component
- **MessageAvatar**: User avatar component

### **3. File Components**
- **FilesDropTarget**: File drag and drop area
- **FileUpload**: File upload component
- **FilePreview**: File preview component
- **FileIcon**: File type icon component

### **4. Agent Components**
- **AgentChatInterface**: Agent-side chat interface
- **AgentStatus**: Agent status management
- **QuickReplies**: Quick reply system
- **ConversationInfo**: Conversation details

### **5. UI Components**
- **Button**: Interactive button component
- **Modal**: Modal dialog component
- **Popover**: Popover component
- **Tooltip**: Tooltip component
- **Alert**: Alert notification component

## 💡 **Usage Examples**

### **1. Basic Widget Integration**
```typescript
import { LiveChatWidget } from '@rocket.chat/livechat';

const BasicWidget = () => {
  const config = {
    department: 'support',
    theme: 'light',
    position: 'bottom-right',
    branding: {
      primaryColor: '#1d74f5',
      logo: 'https://example.com/logo.png',
    },
  };

  return (
    <LiveChatWidget
      config={config}
      onMessageSent={(message) => console.log('Message sent:', message)}
      onWidgetOpened={() => console.log('Widget opened')}
    />
  );
};
```

### **2. Custom Themed Widget**
```typescript
import { WidgetConfig } from '@rocket.chat/livechat';

const CustomThemedWidget = () => {
  const customTheme = {
    primary: '#ff6b6b',
    secondary: '#4ecdc4',
    text: '#2d3436',
    background: '#ffffff',
  };

  const customConfig = {
    theme: customTheme,
    position: 'bottom-left',
    size: { width: 400, height: 500 },
    features: {
      fileUpload: true,
      emojiPicker: true,
      typingIndicator: true,
    },
  };

  return (
    <WidgetConfig config={customConfig}>
      <LiveChatWidget />
    </WidgetConfig>
  );
};
```

### **3. Agent Interface**
```typescript
import { AgentChatInterface } from '@rocket.chat/livechat';

const AgentInterface = () => {
  const conversation = {
    id: 'conv123',
    customer: {
      id: 'cust123',
      name: 'John Doe',
      email: 'john@example.com',
    },
    agent: {
      id: 'agent123',
      name: 'Support Agent',
      status: 'online',
    },
    messages: [
      // Message history
    ],
  };

  return (
    <AgentChatInterface
      conversation={conversation}
      onStatusChange={(status) => console.log('Status changed:', status)}
      onMessageSent={(message) => console.log('Agent message:', message)}
    />
  );
};
```

### **4. File Upload Integration**
```typescript
import { FilesDropTarget, FileUpload } from '@rocket.chat/livechat';

const FileUploadExample = () => {
  const handleFiles = (files: File[]) => {
    files.forEach(file => {
      console.log('Uploading file:', file.name);
    });
  };

  return (
    <FilesDropTarget onFiles={handleFiles}>
      <FileUpload
        file={new File([''], 'example.txt')}
        onProgress={(progress) => console.log('Upload progress:', progress)}
        onComplete={(result) => console.log('Upload complete:', result)}
      />
    </FilesDropTarget>
  );
};
```

### **5. Widget with Custom Components**
```typescript
import { LiveChatWidget, MessageComposer } from '@rocket.chat/livechat';

const CustomWidget = () => {
  const CustomMessageComposer = (props) => (
    <MessageComposer
      {...props}
      placeholder="Type your message here..."
      maxLength={1000}
      showCharacterCount={true}
    />
  );

  return (
    <LiveChatWidget
      config={{
        customComponents: {
          MessageComposer: CustomMessageComposer,
        },
      }}
    />
  );
};
```

## 🔗 **Live Chat Integration Patterns**

### **1. Widget Embedding Integration**
```typescript
// Integrating widget with website
const useWidgetEmbedding = () => {
  const [widgetConfig, setWidgetConfig] = useState({});
  const [isLoaded, setIsLoaded] = useState(false);
  
  const initializeWidget = useCallback(async (config) => {
    try {
      // Load widget configuration
      const response = await fetch('/api/livechat/config');
      const serverConfig = await response.json();
      
      // Merge with client config
      const mergedConfig = { ...serverConfig, ...config };
      setWidgetConfig(mergedConfig);
      setIsLoaded(true);
    } catch (error) {
      console.error('Failed to initialize widget:', error);
    }
  }, []);
  
  return { widgetConfig, isLoaded, initializeWidget };
};
```

### **2. Real-time Communication Integration**
```typescript
// Integrating with DDP client for real-time updates
const useLiveChatCommunication = () => {
  const [messages, setMessages] = useState([]);
  const [isConnected, setIsConnected] = useState(false);
  
  const sendMessage = useCallback(async (message) => {
    try {
      const response = await ddpClient.call('sendLiveChatMessage', [message]);
      return response;
    } catch (error) {
      console.error('Failed to send message:', error);
    }
  }, [ddpClient]);
  
  const subscribeToMessages = useCallback(() => {
    ddpClient.subscribe('livechat-messages', [], (data) => {
      setMessages(prev => [...prev, data]);
    });
  }, [ddpClient]);
  
  return { messages, isConnected, sendMessage, subscribeToMessages };
};
```

### **3. File Upload Integration**
```typescript
// Integrating file upload with server
const useFileUpload = () => {
  const [uploadProgress, setUploadProgress] = useState({});
  
  const uploadFile = useCallback(async (file) => {
    const formData = new FormData();
    formData.append('file', file);
    
    try {
      const response = await fetch('/api/livechat/upload', {
        method: 'POST',
        body: formData,
        onUploadProgress: (progressEvent) => {
          const progress = Math.round((progressEvent.loaded * 100) / progressEvent.total);
          setUploadProgress(prev => ({ ...prev, [file.name]: progress }));
        },
      });
      
      return await response.json();
    } catch (error) {
      console.error('File upload failed:', error);
    }
  }, []);
  
  return { uploadFile, uploadProgress };
};
```

## 📁 **File Structure**

```
src/
├── components/            # Live chat components
│   ├── App/              # Main app component
│   ├── Widget/           # Widget components
│   ├── Messages/         # Message components
│   ├── Composer/         # Message composer
│   ├── Header/           # Chat header
│   ├── Footer/           # Chat footer
│   ├── Avatar/           # Avatar components
│   ├── Button/           # Button components
│   ├── Modal/            # Modal components
│   ├── Popover/          # Popover components
│   ├── Tooltip/          # Tooltip components
│   ├── Alert/            # Alert components
│   ├── Form/             # Form components
│   ├── Menu/             # Menu components
│   ├── Screen/           # Screen components
│   ├── Sound/            # Sound components
│   ├── Calls/            # Call components
│   ├── FilesDropTarget/  # File upload components
│   ├── MarkdownBlock/    # Markdown rendering
│   └── uiKit/            # UI Kit components
├── routes/               # Routing configuration
├── store/                # State management
├── providers/            # Context providers
├── hooks/                # Custom hooks
├── lib/                  # Utility libraries
├── helpers/              # Helper functions
├── definitions/          # Type definitions
├── i18n/                 # Internationalization
├── styles/               # Styling files
├── assets/               # Static assets
├── icons/                # Icon components
├── api.ts                # API utilities
├── history.ts            # History management
├── i18next.ts            # i18n configuration
├── polyfills.ts          # Browser polyfills
├── Theme.ts              # Theme configuration
├── supportedLocales.ts   # Supported locales
├── entry.ts              # Application entry point
├── widget.ts             # Widget initialization
├── manifest.json         # App manifest
└── index.ejs             # HTML template
```

## 🔄 **Component Lifecycle**

### **1. Widget Initialization**
- Configuration loading and validation
- Theme setup and customization
- Real-time connection establishment
- Component tree construction

### **2. Chat Session Management**
- Customer-agent pairing
- Message history loading
- File upload handling
- Session persistence

### **3. Real-time Communication**
- Message sending and receiving
- Typing indicators
- Read receipts
- Status updates

### **4. Widget Cleanup**
- Connection cleanup and disposal
- Event listener cleanup
- Memory management
- Session termination

## 🎯 **Benefits for Rocket.Chat**

### **1. Customer Support Excellence**
- Seamless customer support integration
- Consistent chat experience across all websites
- Real-time customer-agent communication
- Comprehensive file sharing capabilities

### **2. Development Efficiency**
- Reusable live chat components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive widget configuration system

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized widget loading and rendering
- Efficient real-time communication
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Communication Integration**
- Integration with @rocket.chat/ddp-client for real-time updates
- Message parsing with @rocket.chat/message-parser
- File handling and media processing

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

### **4. Performance Integration**
- Efficient widget loading
- Real-time communication optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **preact**: Lightweight React alternative for widget
- **preact-router**: Client-side routing
- **react-hook-form**: Form handling
- **i18next**: Internationalization
- **date-fns**: Date utilities
- **dompurify**: Content sanitization

### **UI Framework Dependencies**
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/ui-kit**: UI Kit components
- **@rocket.chat/gazzodown**: Markdown rendering

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/ddp-client**: Real-time communication
- **@rocket.chat/message-parser**: Message parsing
- **@rocket.chat/random**: Random utilities

## 🚀 **Development Philosophy**

### **1. Widget-First Architecture**
- Modular widget design for easy embedding
- Clear separation of concerns and responsibilities
- Comprehensive configuration interfaces

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Real-time Communication**
- Efficient DDP client integration
- Real-time message handling
- Optimized connection management

### **4. Performance Optimization**
- Efficient widget loading and rendering
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

The `livechat` package serves as the foundation for all customer support functionality in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible live chat components that enable rapid deployment of customer support solutions with real-time communication capabilities. 