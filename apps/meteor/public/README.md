# Public Folder Documentation

## Overview
The `public` folder in Rocket.Chat's Meteor application contains static assets that are directly accessible to clients via HTTP requests. This folder serves as the content delivery system for fonts, images, sounds, client-side scripts, and specialized features like live chat widgets and service workers.

## Role and Purpose
- **Primary Role**: Serves static assets directly to client browsers via HTTP
- **Purpose**: Provides public access to fonts, images, sounds, widgets, and client-side functionality
- **Accessibility**: All files are publicly accessible via direct URL paths
- **Integration**: Supports various Rocket.Chat features including live chat, PWA functionality, and multimedia

## Folder Structure

```
public/
├── livechat/             # Live chat widget and embeddable chat components
├── workers/              # Service workers and web workers
├── sounds/               # Audio files for notifications and calls
├── images/               # Static images and icons
├── fonts/                # Web fonts and typography assets
├── font/                 # Additional font files
├── packages/             # Third-party package assets (emojis, etc.)
├── client/               # Client-side assets and configurations
├── public/               # Additional public assets
├── favicon.ico           # Website favicon
├── manifest.webapp       # Progressive Web App manifest
├── pdf.worker.min.js     # PDF processing worker
└── enc.js               # Encryption utilities
```

## Key Components

### 1. Live Chat System (`livechat/`)
**Purpose**: Complete live chat widget system for embedding in external websites

**Key Features**:
- **Embeddable Widget**: Self-contained chat widget for external sites
- **Real-time Communication**: WebSocket-based real-time messaging
- **Responsive Design**: Mobile and desktop optimized interface
- **Multi-language Support**: Internationalization capabilities
- **Customizable Appearance**: Themeable and brandable interface

**File Structure** (148 files, 2.1MB total):
```
livechat/
├── index.html                      # Main livechat application HTML
├── bundle.d1659.js                 # Main application bundle (11KB)
├── polyfills.14a43.js             # Browser polyfills (1.5KB)
├── rocketchat-livechat.min.js     # Standalone widget script (9.2KB)
├── [140+ chunk files]             # Code-split JavaScript modules
└── [Font files]                   # Typography assets for the widget
```

**Core Components**:

#### Main Widget Script (`rocketchat-livechat.min.js`)
**Purpose**: Standalone JavaScript library for embedding live chat on any website

**Key Capabilities**:
```javascript
// Widget initialization
window.RocketChat.livechat.initialize({
  url: 'https://your-rocket-chat-server.com',
  department: 'sales',
  theme: { color: '#04436A', position: 'right' },
  guestName: 'Visitor',
  guestEmail: 'visitor@example.com'
});

// Event handling
window.RocketChat.livechat.onChatStarted((data) => {
  console.log('Chat started:', data);
});

// Widget control
window.RocketChat.livechat.maximizeWidget();
window.RocketChat.livechat.minimizeWidget();
window.RocketChat.livechat.showWidget();
window.RocketChat.livechat.hideWidget();
```

**Available API Methods**:
- `initialize(config)` - Initialize widget with configuration
- `pageVisited(change)` - Track page visits
- `setCustomField(key, value, overwrite)` - Set custom fields
- `setTheme(theme)` - Customize widget appearance
- `setDepartment(department)` - Route to specific department
- `setGuestToken(token)` - Set guest identification token
- `setGuestName(name)` - Set visitor name
- `setGuestEmail(email)` - Set visitor email
- `setLanguage(language)` - Set widget language
- `transferChat(agent)` - Transfer chat to another agent

**Event Callbacks**:
- `onChatMaximized()` - Chat window maximized
- `onChatMinimized()` - Chat window minimized
- `onChatStarted()` - New chat session started
- `onChatEnded()` - Chat session ended
- `onAssignAgent()` - Agent assigned to chat
- `onAgentStatusChange()` - Agent status updated
- `onQueuePositionChange()` - Queue position updated

#### Live Chat Application (`index.html` + bundles)
**Purpose**: Full-featured chat application interface

**Features**:
- **Rich Text Editor**: Markdown support, emoji picker, file uploads
- **Agent Interface**: Agent dashboard with multiple chat management
- **Customer Interface**: User-friendly chat interface
- **File Sharing**: Image, document, and media sharing
- **Chat History**: Persistent conversation history
- **Offline Forms**: Contact forms when agents unavailable

**Bundle Architecture**:
```
Main Bundle (bundle.d1659.js) - Core application logic
├── Polyfills Bundle - Browser compatibility
├── Chunk 934 (13KB) - Main UI components
├── Chunk 8267 (439KB) - React and dependencies
├── Chunk 8830 (13KB) - Chat functionality
├── Chunk 7575 (6.4KB) - Real-time communication
└── [130+ other chunks] - Feature-specific modules
```

**Usage Examples**:

##### Basic Widget Embedding
```html
<!-- Include the widget script -->
<script src="https://your-server.com/livechat/rocketchat-livechat.min.js"></script>

<script>
// Initialize the widget
window.RocketChat.livechat.initialize({
  url: 'https://your-rocket-chat-server.com',
  department: 'support',
  theme: {
    color: '#04436A',
    position: 'right'
  }
});

// Set visitor information
window.RocketChat.livechat.setGuestName('John Doe');
window.RocketChat.livechat.setGuestEmail('john@example.com');

// Handle events
window.RocketChat.livechat.onChatStarted((data) => {
  console.log('Chat started with agent:', data.agent);
  // Send to analytics
  gtag('event', 'chat_started', {
    agent_id: data.agent.id,
    department: data.department
  });
});
</script>
```

##### Advanced Widget Configuration
```javascript
// Custom theme and behavior
window.RocketChat.livechat.initialize({
  url: 'https://chat.company.com',
  department: 'technical-support',
  businessUnit: 'enterprise',
  theme: {
    color: '#2F343D',
    fontColor: '#FFFFFF',
    position: 'left',
    background: '#1F2329'
  },
  guestMetadata: {
    company: 'Acme Corp',
    subscription: 'enterprise',
    source: 'website'
  },
  hiddenSystemMessages: ['uj', 'ul', 'livechat-close']
});

// Dynamic department routing
const routeToTechnical = () => {
  window.RocketChat.livechat.setDepartment('technical-support');
  window.RocketChat.livechat.maximizeWidget();
};

// Custom field tracking
window.RocketChat.livechat.setCustomField('page_url', window.location.href);
window.RocketChat.livechat.setCustomField('user_type', 'premium');
```

### 2. Service Workers (`workers/`)
**Purpose**: Provides Progressive Web App functionality and background processing

**Key Features**:
- **Offline Functionality**: Cache management for offline access
- **Background Sync**: Data synchronization when connectivity returns
- **Audio Processing**: MP3 encoding for voice messages
- **Performance Optimization**: Asset caching and optimization

#### Main Service Worker (`workers/index.js`)
**Purpose**: Meteor-specific service worker for caching and offline functionality

**Key Capabilities**:
- **Smart Caching**: Intelligent caching strategy for different resource types
- **Cache Versioning**: Version-based cache management with automatic cleanup
- **Offline Fallback**: Graceful degradation when offline
- **Asset Optimization**: Hash-based asset versioning and caching

**Caching Strategy**:
```javascript
// Cache hierarchy and strategy
HTML Files → Always fetch first, cache as fallback
CSS/JS with hash → Cache indefinitely, version-based updates
Images/Static Assets → Cache first, fallback to network
API Requests → Network first, cache for offline access
WebSocket/SockJS → No caching, error handling for offline
```

**Implementation Details**:
```javascript
// Service worker registration
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/workers/index.js')
    .then(registration => {
      console.log('SW registered:', registration);
    })
    .catch(error => {
      console.log('SW registration failed:', error);
    });
}

// Cache management
const CACHE_VERSION = 'MSW V0.3';
const CACHE_STRATEGY = {
  html: 'network-first',
  assets: 'cache-first',
  api: 'network-first',
  static: 'cache-first'
};
```

**Features**:
- **Automatic Updates**: Detects new versions and updates cache
- **Selective Caching**: Different strategies for different content types
- **Offline Detection**: Handles offline scenarios gracefully
- **Performance**: Improves load times through intelligent caching

#### MP3 Encoder Worker (`workers/mp3-encoder/`)
**Purpose**: Client-side audio encoding for voice messages and audio processing

**Key Features**:
- **Real-time Encoding**: Convert audio recordings to MP3 format
- **Background Processing**: Non-blocking audio processing in web worker
- **Quality Control**: Configurable bitrate and quality settings
- **Browser Compatibility**: Cross-browser audio encoding support

**File Structure**:
```
mp3-encoder/
├── index.js        # Main MP3 encoder (365KB, 9,542 lines)
└── index.js.map    # Source map for debugging (442KB)
```

**Usage Example**:
```javascript
// Initialize MP3 encoder worker
const mp3Worker = new Worker('/workers/mp3-encoder/index.js');

// Configure encoding settings
const encodeAudio = (audioBuffer, options = {}) => {
  const config = {
    bitRate: options.bitRate || 128,
    sampleRate: options.sampleRate || 44100,
    channels: options.channels || 2
  };
  
  mp3Worker.postMessage({
    command: 'encode',
    buffer: audioBuffer,
    config: config
  });
};

// Handle encoded results
mp3Worker.onmessage = (event) => {
  const { command, data } = event.data;
  
  if (command === 'encoded') {
    // data contains the MP3 blob
    uploadAudioMessage(data);
  }
};

// Voice message recording flow
navigator.mediaDevices.getUserMedia({ audio: true })
  .then(stream => {
    const recorder = new MediaRecorder(stream);
    const chunks = [];
    
    recorder.ondataavailable = (event) => {
      chunks.push(event.data);
    };
    
    recorder.onstop = () => {
      const audioBlob = new Blob(chunks, { type: 'audio/wav' });
      // Convert to ArrayBuffer and encode
      audioBlob.arrayBuffer().then(buffer => {
        encodeAudio(buffer, { bitRate: 64 }); // Lower quality for chat
      });
    };
    
    // Start recording
    recorder.start();
  });
```

### 3. Audio System (`sounds/`)
**Purpose**: Notification sounds and audio feedback for user interactions

**Key Features**:
- **Notification Sounds**: Audio alerts for messages and events
- **VoIP Audio**: Call-related audio files (ringtones, dial tones)
- **Custom Sounds**: Configurable notification sounds
- **Accessibility**: Audio feedback for visually impaired users

**Audio Library** (13 files, 889KB total):
```
sounds/
├── beep.mp3                 # Short notification beep (6.2KB)
├── chime.mp3               # Gentle notification chime (5.1KB)
├── ding.mp3                # Message notification (24KB)
├── door.mp3                # Join/leave sound (29KB)
├── droplet.mp3             # Subtle notification (5.9KB)
├── highbell.mp3            # Alert sound (64KB)
├── chelle.mp3              # Custom notification (33KB)
├── seasons.mp3             # Seasonal notification (17KB)
├── telephone.mp3           # Phone ring (82KB)
├── ringtone.mp3            # Default ringtone (165KB)
├── dialtone.mp3            # Dial tone (345KB)
├── call-ended.mp3          # Call termination (29KB)
└── outbound-call-ringing.mp3 # Outbound call audio (96KB)
```

**Usage Categories**:
- **Message Notifications**: `ding.mp3`, `chime.mp3`, `droplet.mp3`
- **VoIP/Calls**: `ringtone.mp3`, `telephone.mp3`, `dialtone.mp3`, `call-ended.mp3`
- **User Actions**: `door.mp3` (join/leave), `beep.mp3` (interactions)
- **Alerts**: `highbell.mp3` (important notifications)

**Implementation Example**:
```javascript
// Audio notification system
class AudioNotifications {
  constructor() {
    this.sounds = new Map();
    this.enabled = true;
    this.volume = 0.5;
    
    // Preload notification sounds
    this.loadSound('message', '/sounds/ding.mp3');
    this.loadSound('mention', '/sounds/highbell.mp3');
    this.loadSound('call', '/sounds/ringtone.mp3');
    this.loadSound('join', '/sounds/door.mp3');
  }
  
  loadSound(name, url) {
    const audio = new Audio(url);
    audio.volume = this.volume;
    audio.preload = 'auto';
    this.sounds.set(name, audio);
  }
  
  play(soundName) {
    if (!this.enabled) return;
    
    const sound = this.sounds.get(soundName);
    if (sound) {
      sound.currentTime = 0; // Reset to beginning
      sound.play().catch(error => {
        console.warn('Could not play sound:', error);
      });
    }
  }
  
  setVolume(volume) {
    this.volume = Math.max(0, Math.min(1, volume));
    this.sounds.forEach(sound => {
      sound.volume = this.volume;
    });
  }
}

// Usage in chat application
const notifications = new AudioNotifications();

// Play notification based on message type
const handleNewMessage = (message) => {
  if (message.mentions.includes(currentUserId)) {
    notifications.play('mention'); // High priority sound
  } else {
    notifications.play('message'); // Regular notification
  }
};

// VoIP integration
const handleIncomingCall = () => {
  notifications.play('call');
};
```

### 4. Additional Components

#### Progressive Web App Assets
- **Manifest File** (`manifest.webapp`): PWA configuration for mobile installation
- **Favicon** (`favicon.ico`): Browser tab icon and bookmarks
- **Service Worker**: Offline functionality and caching

#### Font System (`fonts/` & `font/`)
**Purpose**: Web fonts for consistent typography across the application

**Features**:
- **Icon Fonts**: Vector icons for UI elements
- **Text Fonts**: Typography for different languages and scripts
- **Font Loading**: Optimized font loading strategies
- **Fallback Fonts**: System font fallbacks for performance

#### Package Assets (`packages/`)
**Purpose**: Third-party package assets (emojis, plugins)

**Contents**:
- **Emoji Sprites**: EmojiOne sprite sheets for different categories
- **Plugin Assets**: Static assets from installed packages
- **Theme Assets**: Theming and styling resources

#### Encryption Utilities (`enc.js`)
**Purpose**: Client-side encryption utilities and helpers

**Features** (3.2KB, 132 lines):
- **Cryptographic Functions**: Client-side crypto operations
- **Security Utilities**: Helper functions for secure operations
- **Key Management**: Client-side key handling utilities

## Technical Implementation

### Asset Serving Strategy
```javascript
// Static asset serving in Meteor
WebApp.connectHandlers.use('/sounds', (req, res, next) => {
  // Serve audio files with appropriate headers
  res.setHeader('Content-Type', 'audio/mpeg');
  res.setHeader('Cache-Control', 'public, max-age=31536000'); // 1 year
  next();
});

WebApp.connectHandlers.use('/livechat', (req, res, next) => {
  // Serve livechat assets with CORS headers
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Cache-Control', 'public, max-age=86400'); // 1 day
  next();
});
```

### Live Chat Integration
```javascript
// Server-side livechat configuration
const livechatConfig = {
  enabled: true,
  guestUsers: true,
  departments: ['sales', 'support', 'technical'],
  theme: {
    color: '#04436A',
    position: 'right'
  },
  triggers: {
    timeOnPage: 30000, // 30 seconds
    pageViews: 3
  }
};

// Generate widget embed code
const generateEmbedCode = (siteUrl, config) => {
  return `
    <script>
      (function(w, d, s, u) {
        w.RocketChat = function(c) { w.RocketChat._.push(c) }; w.RocketChat._ = []; w.RocketChat.url = u;
        var h = d.getElementsByTagName(s)[0], j = d.createElement(s);
        j.async = true; j.src = '${siteUrl}/livechat/rocketchat-livechat.min.js';
        h.parentNode.insertBefore(j, h);
      })(window, document, 'script', '${siteUrl}');
      
      RocketChat(function() {
        this.initialize(${JSON.stringify(config)});
      });
    </script>
  `;
};
```

### Performance Optimizations

#### Asset Compression and Caching
```javascript
// Webpack configuration for livechat bundles
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
        common: {
          name: 'common',
          minChunks: 2,
          chunks: 'all',
        }
      }
    },
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          compress: {
            drop_console: true,
            drop_debugger: true
          }
        }
      })
    ]
  }
};
```

#### Service Worker Caching Strategy
```javascript
// Advanced caching configuration
const CACHE_STRATEGIES = {
  'livechat/': {
    strategy: 'stale-while-revalidate',
    maxAge: 24 * 60 * 60, // 1 day
    maxEntries: 50
  },
  'sounds/': {
    strategy: 'cache-first',
    maxAge: 30 * 24 * 60 * 60, // 30 days
    maxEntries: 20
  },
  'fonts/': {
    strategy: 'cache-first',
    maxAge: 365 * 24 * 60 * 60, // 1 year
    maxEntries: 30
  }
};
```

## Security Considerations

### CORS and Access Control
```javascript
// Livechat widget CORS configuration
const livechatCORS = {
  origin: '*', // Allow embedding on any domain
  methods: ['GET', 'POST'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: false // No credentials in public widget
};

// Content Security Policy for livechat
const livechatCSP = {
  'default-src': "'self'",
  'script-src': "'self' 'unsafe-inline'",
  'style-src': "'self' 'unsafe-inline'",
  'font-src': "'self' data:",
  'img-src': "'self' data: blob:",
  'connect-src': "'self' wss: ws:",
  'media-src': "'self' blob:"
};
```

### Data Protection
- **No Sensitive Data**: Public folder contains no sensitive information
- **Sanitization**: All user-generated content is sanitized
- **Access Logging**: Monitor access to public assets
- **Rate Limiting**: Prevent abuse of public endpoints

## Performance Considerations

### Asset Optimization
- **File Compression**: Gzip/Brotli compression for text assets
- **Image Optimization**: Optimized images with appropriate formats
- **Font Loading**: Optimized font loading with font-display: swap
- **Bundle Splitting**: Code splitting for livechat application

### Caching Strategy
- **Long-term Caching**: Static assets cached for 1 year
- **Version Hashing**: Hash-based versioning for cache busting
- **CDN Integration**: Assets served from CDN for global distribution
- **Preloading**: Critical assets preloaded for faster rendering

### Mobile Optimization
- **Responsive Design**: Mobile-optimized livechat widget
- **Touch Support**: Touch-friendly interface elements
- **Performance**: Optimized for mobile networks
- **Progressive Enhancement**: Works without JavaScript

## Best Practices

### Asset Management
- **Consistent Naming**: Use consistent file naming conventions
- **Organization**: Logical folder structure for different asset types
- **Versioning**: Proper versioning for asset updates
- **Documentation**: Document asset purposes and usage

### Performance
- **Lazy Loading**: Load assets only when needed
- **Compression**: Compress all assets appropriately
- **Caching**: Implement appropriate caching strategies
- **Monitoring**: Monitor asset performance and usage

### Security
- **Content Validation**: Validate all public content
- **Access Control**: Proper access control for sensitive assets
- **HTTPS**: Serve all assets over HTTPS
- **Regular Audits**: Regular security audits of public assets

## Future Enhancements

### Advanced Features
- **WebRTC Integration**: Direct browser-to-browser communication
- **Advanced Audio**: Higher quality audio encoding and processing
- **Real-time Collaboration**: Collaborative features in livechat
- **AI Integration**: AI-powered chat assistance

### Performance Improvements
- **HTTP/3 Support**: Next-generation HTTP protocol support
- **Edge Computing**: Edge-based asset delivery
- **Advanced Caching**: More sophisticated caching strategies
- **Progressive Loading**: Progressive asset loading strategies

### Developer Experience
- **Better Tooling**: Enhanced development tools
- **Hot Reloading**: Hot reloading for development
- **Asset Pipeline**: Advanced asset processing pipeline
- **Documentation**: Interactive documentation for public APIs