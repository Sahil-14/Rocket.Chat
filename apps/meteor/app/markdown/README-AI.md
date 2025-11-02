# Markdown Module - README-AI

## Overview

The **Markdown Module** is Rocket.Chat's core text processing and rendering system that converts markdown syntax into rich HTML content. It provides comprehensive markdown parsing capabilities for messages, notifications, and other text content throughout the application.

## Core Functionality

### **Text Processing & Rendering**
- **Markdown Parsing**: Converts markdown syntax to HTML with custom extensions
- **Message Rendering**: Processes chat messages with markdown formatting
- **Notification Filtering**: Strips markdown for clean notification text
- **Code Highlighting**: Syntax highlighting for code blocks using highlight.js
- **Custom Parsers**: Multiple parser implementations for different use cases

### **Integration & Callbacks**
- **Message Renderer**: Integrates with Rocket.Chat's message rendering system
- **Notification Renderer**: Filters markdown from notification content
- **Callback System**: Uses Rocket.Chat's callback system for extensibility
- **Priority Management**: High-priority rendering for consistent formatting

## Architecture Diagram

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client Input  │───▶│  Markdown Class  │───▶│  Parser Engine  │
│  (Markdown)     │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  Callback System │    │  Token Parser   │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  HTML Output    │    │  Highlight.js   │
                       │  (Rendered)     │    │  (Code Blocks)  │
                       └──────────────────┘    └─────────────────┘
```

## Key Components

### **Markdown Core (`lib/markdown.js`)**
The main markdown processing class that handles text parsing and token management.

```javascript
class MarkdownClass {
    parse(text) {
        // Escapes HTML and processes markdown - converts plain text to HTML with markdown formatting
        const message = {
            html: escapeHTML(text),
        };
        return this.mountTokensBack(this.parseMessageNotEscaped(message)).html;
    }

    parseNotEscaped(text) {
        // Processes text without HTML escaping - useful for pre-formatted content
        const message = {
            html: text,
        };
        return this.mountTokensBack(this.parseMessageNotEscaped(message)).html;
    }

    mountTokensBack(message, useHtml = true) {
        // Replaces tokens with actual HTML content - handles nested token replacement
        if (message.tokens) {
            this.mountTokensBackRecursively(message, message.tokens, useHtml);
        }
        return message;
    }
}
```

### **Server Integration (`server/index.ts`)**
Initializes markdown rendering and integrates with Rocket.Chat's callback system.

```typescript
Meteor.startup(() => {
    Tracker.autorun(() => {
        const options = {
            rootUrl: Meteor.absoluteUrl(), // Provides base URL for relative links
        };

        // Creates message renderer with current configuration
        const renderMessage = createMarkdownMessageRenderer(options);
        callbacks.add('renderMessage', renderMessage, callbacks.priority.HIGH, 'markdown');

        // Creates notification renderer for clean text
        const renderNotification = createMarkdownNotificationRenderer();
        callbacks.add('renderNotification', renderNotification, callbacks.priority.HIGH, 'filter-markdown');
    });
});
```

### **Parser System (`lib/parser/`)**
Multiple parser implementations for different rendering scenarios.

```javascript
const parsers = {
    original,    // Full markdown parsing with all features
    filtered,    // Strips markdown for notifications
};

// Creates message renderer with configurable options
export const createMarkdownMessageRenderer = ({ ...options }) => {
    return (message, useMarkedParser = false) => {
        if (!message?.html?.trim()) {
            return message; // Returns early if no content to process
        }
        // Chooses parser based on configuration - original for full features, marked for compatibility
        return useMarkedParser ? markedParser(message, options) : parsers.original(message, options);
    };
};
```

### **Code Highlighting (`lib/hljs.js`)**
Integrates highlight.js for syntax highlighting in code blocks.

```javascript
// Provides syntax highlighting for code blocks in markdown
// Supports multiple programming languages with automatic language detection
// Integrates with the markdown parser to enhance code block rendering
```

## Working Flow Diagrams

### **Message Rendering Flow**
```
1. User Input (Markdown)
   ↓
2. Markdown.parse() - Escapes HTML and creates message object
   ↓
3. parseMessageNotEscaped() - Processes markdown syntax
   ↓
4. Parser Engine - Applies markdown rules and creates tokens
   ↓
5. mountTokensBack() - Replaces tokens with HTML content
   ↓
6. HTML Output - Rendered message with formatting
```

### **Notification Filtering Flow**
```
1. Message with Markdown
   ↓
2. createMarkdownNotificationRenderer()
   ↓
3. parsers.filtered() - Strips markdown syntax
   ↓
4. Clean Text Output - Plain text for notifications
```

### **Callback Integration Flow**
```
1. Meteor.startup()
   ↓
2. Tracker.autorun() - Watches for configuration changes
   ↓
3. createMarkdownMessageRenderer() - Creates renderer with options
   ↓
4. callbacks.add() - Registers with high priority
   ↓
5. Message Rendering - Automatically processes all messages
```

## Usage Examples

### **Basic Markdown Parsing**
```javascript
import { Markdown } from './markdown';

// Parse markdown text to HTML
const html = Markdown.parse('**Bold text** and *italic text*');
// Output: <strong>Bold text</strong> and <em>italic text</em>

// Parse without HTML escaping
const htmlUnescaped = Markdown.parseNotEscaped('<div>**Bold**</div>');
// Output: <div><strong>Bold</strong></div>
```

### **Message Rendering Integration**
```javascript
// The module automatically integrates with Rocket.Chat's message system
// Messages are processed through the callback system when rendered
// No manual intervention required for standard message rendering
```

### **Custom Parser Usage**
```javascript
// Use different parsers for different scenarios
const messageRenderer = createMarkdownMessageRenderer({ rootUrl: 'https://example.com' });
const notificationRenderer = createMarkdownNotificationRenderer();

// Process message with full markdown
const renderedMessage = messageRenderer(message, false);

// Process notification without markdown
const cleanNotification = notificationRenderer(message);
```

## Configuration

### **Settings**
- **Root URL**: Automatically configured from `Meteor.absoluteUrl()`
- **Parser Selection**: Configurable between original and marked parsers
- **Callback Priority**: High priority for consistent rendering

### **Environment Variables**
- **METEOR_ABSOLUTE_URL**: Base URL for relative link resolution
- **NODE_ENV**: Affects error handling and debugging

## Performance Considerations

### **Token Management**
- **Efficient Replacement**: Uses token-based system for fast HTML generation
- **Recursive Processing**: Handles nested tokens efficiently
- **Memory Optimization**: Minimal object creation during parsing

### **Caching**
- **Parser Instances**: Reuses parser instances for better performance
- **Callback Registration**: Single registration per startup
- **Configuration Watching**: Efficient Tracker-based configuration updates

## Integration Points

### **Core Rocket.Chat**
- **Callbacks System**: Integrates with message and notification rendering
- **Settings Module**: Uses for configuration management
- **Meteor Framework**: Leverages Meteor.startup and Tracker

### **External Dependencies**
- **highlight.js**: Code syntax highlighting
- **escapeHTML**: HTML escaping utilities
- **change-case**: Text transformation utilities

## Monitoring & Debugging

### **Error Handling**
- **Graceful Degradation**: Falls back to plain text on parsing errors
- **HTML Validation**: Ensures safe HTML output
- **Token Recovery**: Handles missing or malformed tokens

### **Debugging Tools**
- **Parser Selection**: Can switch between parsers for debugging
- **Token Inspection**: Access to intermediate token representation
- **Callback Priority**: Configurable rendering order

## Troubleshooting

### **Common Issues**

#### **Markdown Not Rendering**
```javascript
// Check if callback is properly registered
console.log(callbacks.get('renderMessage'));

// Verify parser configuration
const renderer = createMarkdownMessageRenderer({ rootUrl: Meteor.absoluteUrl() });
```

#### **HTML Escaping Issues**
```javascript
// Use parseNotEscaped for pre-formatted content
const html = Markdown.parseNotEscaped('<pre>**code**</pre>');
```

#### **Performance Problems**
```javascript
// Monitor token count in messages
console.log(message.tokens?.length || 0);

// Check parser performance
const start = Date.now();
Markdown.parse(text);
console.log(`Parsing took: ${Date.now() - start}ms`);
```

### **Debug Mode**
```javascript
// Enable detailed logging for debugging
if (process.env.NODE_ENV === 'development') {
    console.log('Markdown parsing:', { input: text, tokens: message.tokens });
}
```

## Best Practices

### **Content Processing**
- **Input Validation**: Always validate markdown input before processing
- **HTML Safety**: Use appropriate escaping for user-generated content
- **Performance**: Process markdown in batches for large content

### **Integration**
- **Callback Priority**: Use appropriate priority levels for renderers
- **Configuration**: Watch for configuration changes in Tracker.autorun
- **Error Handling**: Implement graceful fallbacks for parsing failures

## Future Enhancements

### **Planned Features**
- **Custom Markdown Extensions**: Plugin system for custom syntax
- **Performance Optimization**: Async parsing for large content
- **Enhanced Code Highlighting**: Language-specific themes and options

### **Architecture Improvements**
- **Parser Plugins**: Modular parser system for extensibility
- **Caching Layer**: Intelligent caching for frequently used patterns
- **Streaming Support**: Real-time markdown processing

## Contributing

### **Development Setup**
```bash
# Navigate to the markdown module
cd apps/meteor/app/markdown

# Install dependencies
npm install

# Run tests
npm test
```

### **Adding New Parsers**
```javascript
// Create new parser in lib/parser/
export const customParser = (message, options) => {
    // Custom parsing logic
    return processedMessage;
};

// Register in parsers object
const parsers = {
    original,
    filtered,
    custom: customParser,
};
```

### **Testing**
```javascript
// Test markdown parsing
describe('Markdown Parser', () => {
    it('should parse basic markdown', () => {
        const result = Markdown.parse('**bold**');
        expect(result).toContain('<strong>bold</strong>');
    });
});
```

## Related Documentation

- [Rocket.Chat Callbacks System](../../../lib/callbacks/README.md)
- [Message Rendering Architecture](../../../client/views/room/MessageList/README.md)
- [Settings Module](../../settings/README.md)
- [Highlight.js Documentation](https://highlightjs.org/)
- [Markdown Specification](https://spec.commonmark.org/)

---

*This module is essential for Rocket.Chat's text processing capabilities, providing rich markdown rendering for messages and notifications while maintaining performance and extensibility.* 