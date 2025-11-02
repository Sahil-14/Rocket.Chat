# @rocket.chat/message-parser

## Overview

The `message-parser` package is the **message processing and rendering foundation** for Rocket.Chat, providing a sophisticated grammar-based parser that converts plain text messages into rich, interactive content. This package implements a comprehensive parsing system that handles markdown, mentions, emojis, links, timestamps, and custom formatting while maintaining performance and cross-platform compatibility.

## 🎯 **Purpose & Role**

### **1. Message Processing Engine**
- Converts plain text messages into structured AST (Abstract Syntax Tree)
- Handles complex markdown syntax and custom formatting
- Processes mentions, links, emojis, and timestamps
- Provides real-time message parsing and rendering

### **2. Grammar-Based Parsing**
- Implements PEG (Parsing Expression Grammar) for robust parsing
- Supports nested structures and complex syntax patterns
- Provides error recovery and graceful degradation
- Maintains parsing performance for high-volume messaging

### **3. Cross-Platform Rendering**
- Generates consistent output across all platforms
- Supports web, mobile, and desktop rendering
- Provides platform-specific optimizations
- Maintains accessibility and SEO compatibility

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Plain Text    │◄──►│   Message Parser │◄──►│   Rich Content  │
│   Input         │    │   (Grammar)      │    │   (AST)         │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Rendering Engine    │
                    │   • HTML Output       │
                    │   • React Components  │
                    │   • Mobile Views      │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **20+ Markup Types** supported (bold, italic, code, links, etc.)
- **Real-time Processing** with sub-millisecond parsing times
- **Cross-Platform Compatible** across web, mobile, and desktop
- **Accessibility Compliant** with proper semantic markup
- **SEO Optimized** with structured data output

## 🔧 **Core Components**

### **1. Grammar Parser (`src/grammar/`)**
The PEG-based parsing engine:

```typescript
// Grammar rules for different markup types
const grammar = {
  // Bold text
  bold: /^\*\*([^*]+)\*\*/,
  
  // Italic text
  italic: /^\*([^*]+)\*/,
  
  // Code blocks
  code: /^```([\s\S]*?)```/,
  
  // Inline code
  inlineCode: /^`([^`]+)`/,
  
  // Links
  link: /^\[([^\]]+)\]\(([^)]+)\)/,
  
  // Mentions
  mention: /^@([a-zA-Z0-9._-]+)/,
  
  // Emojis
  emoji: /^:([a-zA-Z0-9_+-]+):/,
  
  // Timestamps
  timestamp: /^<t:(\d+):?([tTdDfFR])?>/,
  
  // Lists
  list: /^(\s*)[*+-]\s+(.+)$/,
  
  // Quotes
  quote: /^>\s+(.+)$/
};
```

### **2. AST Generator (`src/ast/`)**
Abstract Syntax Tree generation:

```typescript
interface IASTNode {
  type: 'text' | 'bold' | 'italic' | 'code' | 'link' | 'mention' | 'emoji' | 'timestamp' | 'list' | 'quote';
  content: string;
  children?: IASTNode[];
  attributes?: Record<string, any>;
}

interface IASTDocument {
  nodes: IASTNode[];
  metadata: {
    mentions: string[];
    links: string[];
    emojis: string[];
    timestamps: Date[];
  };
}
```

### **3. Renderer Engine (`src/renderer/`)**
Multi-platform rendering system:

```typescript
interface IRenderer {
  // Render to HTML
  renderToHTML(ast: IASTDocument): string;
  
  // Render to React components
  renderToReact(ast: IASTDocument): React.ReactNode;
  
  // Render to plain text
  renderToText(ast: IASTDocument): string;
  
  // Render to mobile view
  renderToMobile(ast: IASTDocument): MobileView;
}
```

## 📁 **Supported Markup Types**

### **🎨 Text Formatting**
- **Bold**: `**text**` → **text**
- **Italic**: `*text*` → *text*
- **Strikethrough**: `~~text~~` → ~~text~~
- **Code**: `` `code` `` → `code`
- **Code Blocks**: ``` ```code``` ``` → ```code```
- **Quotes**: `> text` → > text

### **📝 Lists and Structure**
- **Unordered Lists**: `* item` or `- item` or `+ item`
- **Ordered Lists**: `1. item` or `2. item`
- **Task Lists**: `- [ ] task` or `- [x] completed`
- **Nested Lists**: Proper indentation support

### **🔗 Links and References**
- **URLs**: `https://example.com` → [https://example.com](https://example.com)
- **Markdown Links**: `[text](url)` → [text](url)
- **Email Links**: `user@example.com` → [user@example.com](mailto:user@example.com)
- **Phone Numbers**: `+1-555-1234` → [+1-555-1234](tel:+1-555-1234)

### **👥 Mentions and References**
- **User Mentions**: `@username` → @username
- **Channel Mentions**: `#channel` → #channel
- **Role Mentions**: `@role` → @role
- **All Mentions**: `@all` → @all

### **😊 Emojis and Symbols**
- **Custom Emojis**: `:emoji_name:` → :emoji_name:
- **Unicode Emojis**: `😀 🎉 🚀` → 😀 🎉 🚀
- **Emoji Shortcodes**: `:smile:` → 😊

### **⏰ Timestamps and Dates**
- **Short Time**: `<t:1234567890:t>` → 12:00 AM
- **Long Time**: `<t:1234567890:T>` → 12:00:00 AM
- **Short Date**: `<t:1234567890:d>` → 12/31/2020
- **Long Date**: `<t:1234567890:D>` → Thursday, December 31, 2020
- **Full Date/Time**: `<t:1234567890:f>` → Thursday, December 31, 2020 12:00 AM
- **Relative Time**: `<t:1234567890:R>` → 1 year ago

### **🎨 Colors and Styling**
- **Text Colors**: `[color:red]text[/color]` → colored text
- **Background Colors**: `[bgcolor:yellow]text[/bgcolor]` → highlighted text
- **Custom Styling**: `[style:underline]text[/style]` → styled text

## 🚀 **Usage Examples**

### **Basic Message Parsing**
```typescript
import { parse } from '@rocket.chat/message-parser';

// Parse a simple message
const message = "Hello **world**! This is *italic* and `code`.";
const ast = parse(message);

// Result: AST with structured nodes
// {
//   nodes: [
//     { type: 'text', content: 'Hello ' },
//     { type: 'bold', content: 'world', children: [...] },
//     { type: 'text', content: '! This is ' },
//     { type: 'italic', content: 'italic', children: [...] },
//     { type: 'text', content: ' and ' },
//     { type: 'code', content: 'code', children: [...] },
//     { type: 'text', content: '.' }
//   ]
// }
```

### **Complex Message with Multiple Features**
```typescript
import { parse, renderToHTML } from '@rocket.chat/message-parser';

const complexMessage = `
**Important Update** 🚀

We have a new feature available! Check it out:

> This is a quote block with some important information.

**Features:**
- ✅ Feature 1
- ✅ Feature 2  
- ⏳ Feature 3 (coming soon)

**Timeline:**
- <t:1640995200:D> - Project started
- <t:1640995200:R> - Launch date

**Contact:** @admin or email us at support@example.com

\`\`\`javascript
// Code example
console.log('Hello World!');
\`\`\`
`;

const ast = parse(complexMessage);
const html = renderToHTML(ast);

// Generates rich HTML with proper formatting
```

### **Real-time Message Processing**
```typescript
import { parse, renderToReact } from '@rocket.chat/message-parser';

// React component for real-time message rendering
const MessageRenderer: React.FC<{ message: string }> = ({ message }) => {
  const ast = parse(message);
  const reactNode = renderToReact(ast);
  
  return (
    <div className="message-content">
      {reactNode}
    </div>
  );
};

// Usage in chat component
<MessageRenderer message="Hello @user! Check out **this link**: https://example.com" />
```

### **Custom Parser Configuration**
```typescript
import { createParser, ParserConfig } from '@rocket.chat/message-parser';

// Custom parser configuration
const config: ParserConfig = {
  // Enable/disable specific features
  features: {
    bold: true,
    italic: true,
    code: true,
    links: true,
    mentions: true,
    emojis: true,
    timestamps: true,
    lists: true,
    quotes: true,
    colors: false, // Disable color support
  },
  
  // Custom mention patterns
  mentionPatterns: [
    /@(\w+)/,           // @username
    /#(\w+)/,           // #channel
    /@(\w+):(\w+)/,     // @user:domain
  ],
  
  // Custom emoji mappings
  emojiMap: {
    ':smile:': '😊',
    ':rocket:': '🚀',
    ':heart:': '❤️',
  },
  
  // Timestamp formats
  timestampFormats: {
    short: 'HH:mm',
    long: 'HH:mm:ss',
    date: 'MM/DD/YYYY',
    relative: true,
  }
};

const customParser = createParser(config);
const ast = customParser.parse("Hello @user! :smile:");
```

### **Mobile-Optimized Rendering**
```typescript
import { parse, renderToMobile } from '@rocket.chat/message-parser';

// Mobile-specific rendering
const renderMobileMessage = (message: string) => {
  const ast = parse(message);
  const mobileView = renderToMobile(ast, {
    // Mobile-specific options
    fontSize: 16,
    lineHeight: 1.4,
    maxWidth: 300,
    touchTargets: true,
    accessibility: true,
  });
  
  return mobileView;
};

// Usage in mobile app
const mobileMessage = renderMobileMessage("**Bold text** and *italic* with @mentions");
```

## 🔗 **Parser Communication Patterns**

### **1. AST Processing Pipeline**
```typescript
// Complete parsing pipeline
const processMessage = (rawMessage: string) => {
  // 1. Pre-processing (cleanup, normalization)
  const cleanedMessage = preprocess(rawMessage);
  
  // 2. Parse to AST
  const ast = parse(cleanedMessage);
  
  // 3. Post-processing (validation, optimization)
  const processedAst = postprocess(ast);
  
  // 4. Extract metadata
  const metadata = extractMetadata(processedAst);
  
  return {
    ast: processedAst,
    metadata,
    original: rawMessage
  };
};
```

### **2. Real-time Parsing**
```typescript
// Real-time message parsing for live chat
class LiveMessageParser {
  private parser: Parser;
  private renderer: Renderer;
  
  constructor() {
    this.parser = createParser();
    this.renderer = createRenderer();
  }
  
  // Parse message as user types
  parseIncremental(text: string): IASTDocument {
    return this.parser.parse(text);
  }
  
  // Render parsed message
  render(ast: IASTDocument): string {
    return this.renderer.render(ast);
  }
  
  // Handle real-time updates
  handleMessageUpdate(oldText: string, newText: string) {
    const oldAst = this.parseIncremental(oldText);
    const newAst = this.parseIncremental(newText);
    
    // Calculate differences for efficient updates
    const diff = this.calculateDiff(oldAst, newAst);
    
    return this.renderDiff(diff);
  }
}
```

### **3. Cross-Platform Rendering**
```typescript
// Platform-specific rendering
class CrossPlatformRenderer {
  // Web rendering
  renderForWeb(ast: IASTDocument): string {
    return renderToHTML(ast, {
      sanitize: true,
      xss: true,
      accessibility: true
    });
  }
  
  // Mobile rendering
  renderForMobile(ast: IASTDocument): MobileView {
    return renderToMobile(ast, {
      touchFriendly: true,
      performance: true,
      accessibility: true
    });
  }
  
  // Desktop rendering
  renderForDesktop(ast: IASTDocument): DesktopView {
    return renderToDesktop(ast, {
      richFeatures: true,
      keyboardNavigation: true,
      accessibility: true
    });
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main exports
├── parser.ts                   # Main parser implementation
├── grammar.ts                  # Grammar definitions
├── ast.ts                      # AST type definitions
├── renderer.ts                 # Renderer implementations
│
├── grammar/                    # Grammar rules
│   ├── rules.ts               # Core grammar rules
│   ├── patterns.ts            # Regex patterns
│   ├── tokens.ts              # Token definitions
│   └── validation.ts          # Grammar validation
│
├── ast/                       # AST processing
│   ├── builder.ts             # AST node builder
│   ├── traverser.ts           # AST traversal utilities
│   ├── validator.ts           # AST validation
│   └── optimizer.ts           # AST optimization
│
├── renderer/                   # Rendering engines
│   ├── html.ts                # HTML renderer
│   ├── react.ts               # React renderer
│   ├── mobile.ts              # Mobile renderer
│   ├── text.ts                # Plain text renderer
│   └── common.ts              # Common rendering utilities
│
├── processors/                 # Message processors
│   ├── mentions.ts            # Mention processing
│   ├── links.ts               # Link processing
│   ├── emojis.ts              # Emoji processing
│   ├── timestamps.ts          # Timestamp processing
│   ├── lists.ts               # List processing
│   └── quotes.ts              # Quote processing
│
├── utils/                      # Utility functions
│   ├── sanitizer.ts           # Input sanitization
│   ├── normalizer.ts          # Text normalization
│   ├── validator.ts           # Input validation
│   └── formatter.ts           # Output formatting
│
├── types/                      # TypeScript definitions
│   ├── ast.ts                 # AST type definitions
│   ├── grammar.ts             # Grammar type definitions
│   ├── renderer.ts            # Renderer type definitions
│   └── common.ts              # Common type definitions
│
└── tests/                      # Test files
    ├── grammar.test.ts         # Grammar tests
    ├── parser.test.ts          # Parser tests
    ├── renderer.test.ts        # Renderer tests
    └── integration.test.ts     # Integration tests
```

## 🔄 **Parser Lifecycle**

### **1. Input Preprocessing**
```typescript
// Clean and normalize input
const preprocess = (input: string): string => {
  return input
    .trim()
    .normalize('NFC')
    .replace(/\r\n/g, '\n')
    .replace(/\r/g, '\n');
};
```

### **2. Grammar Parsing**
```typescript
// Parse input using grammar rules
const parse = (input: string): IASTDocument => {
  const tokens = tokenize(input);
  const ast = buildAST(tokens);
  return validateAST(ast);
};
```

### **3. AST Processing**
```typescript
// Process and optimize AST
const processAST = (ast: IASTDocument): IASTDocument => {
  const processed = optimizeAST(ast);
  const validated = validateAST(processed);
  return extractMetadata(validated);
};
```

### **4. Rendering**
```typescript
// Render AST to target format
const render = (ast: IASTDocument, target: 'html' | 'react' | 'mobile' | 'text'): any => {
  switch (target) {
    case 'html':
      return renderToHTML(ast);
    case 'react':
      return renderToReact(ast);
    case 'mobile':
      return renderToMobile(ast);
    case 'text':
      return renderToText(ast);
    default:
      throw new Error(`Unsupported render target: ${target}`);
  }
};
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Rich Message Support**
- **Comprehensive Markup**: Support for all common markdown features
- **Custom Extensions**: Rocket.Chat-specific features like mentions and timestamps
- **Cross-Platform**: Consistent rendering across all platforms
- **Performance**: Fast parsing for high-volume messaging

### **2. Developer Experience**
- **Type Safety**: Full TypeScript support throughout
- **Extensible**: Easy to add new markup types
- **Testable**: Comprehensive test coverage
- **Documented**: Clear API documentation and examples

### **3. User Experience**
- **Rich Content**: Messages with formatting, links, and media
- **Accessibility**: Proper semantic markup for screen readers
- **Mobile Friendly**: Touch-optimized rendering
- **SEO Compatible**: Structured data for search engines

### **4. Performance**
- **Fast Parsing**: Optimized grammar for sub-millisecond parsing
- **Memory Efficient**: Minimal memory footprint
- **Caching**: AST caching for repeated content
- **Lazy Loading**: On-demand feature loading

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Web Client**: Message rendering in the browser
- **Mobile Apps**: Message display on mobile devices
- **Desktop App**: Message rendering in Electron
- **API Responses**: Structured message data
- **Search Engine**: Indexed message content

### **🔌 Package Dependencies**
```json
{
  "dependencies": {
    "tldts": "~6.1.86"         // URL parsing and validation
  },
  "devDependencies": {
    "peggy": "4.1.1",          // PEG parser generator
    "webpack": "~5.99.9",      // Bundle generation
    "typescript": "~5.8.3"     // TypeScript support
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Grammar-First Design**: Robust parsing based on formal grammar
- **Performance Optimization**: Fast parsing for real-time messaging
- **Cross-Platform Compatibility**: Consistent rendering everywhere
- **Accessibility**: Inclusive design for all users
- **Extensibility**: Easy to add new markup types and features

The `message-parser` package is the **foundation that transforms plain text into rich, interactive content** throughout the Rocket.Chat ecosystem, enabling users to express themselves with rich formatting while maintaining performance and accessibility across all platforms. 