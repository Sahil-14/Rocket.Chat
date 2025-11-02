# @rocket.chat/gazzodown

## Overview

The `gazzodown` package is the **markdown rendering components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for rendering markdown content with advanced features. This package implements a sophisticated markdown rendering system with full TypeScript support, offering everything from basic text formatting to complex mathematical expressions while maintaining consistency with Rocket.Chat's design system and content rendering patterns.

## 🎯 **Purpose & Role**

### **1. Markdown Rendering Foundation**
- Provides specialized React components for markdown content rendering
- Implements consistent markdown parsing and rendering patterns
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of content-rich interfaces

### **2. Content Enhancement**
- Delivers intuitive and accessible markdown rendering
- Implements syntax highlighting for code blocks
- Provides mathematical expression rendering with KaTeX
- Ensures consistent content presentation across all interfaces

### **3. Markdown Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive markdown parsing and rendering system
- Accessibility compliance with ARIA standards
- Performance optimization for content rendering

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Gazzodown      │◄──►│   Markdown      │
│   Content       │    │   (Components)   │    │   Processing    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Markdown Library    │
                   │   • Text Rendering    │
                   │   • Code Highlighting │
                   │   • Math Expressions  │
                   │   • Link Processing   │
                   │   • Image Handling    │
                   │   • Sanitization      │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **10+ Markdown Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Syntax Highlighting** with highlight.js integration
- **Mathematical Expressions** with KaTeX rendering
- **Content Sanitization** with DOMPurify

## 🔧 **Core Components**

### **1. Markdown Renderer**
Main markdown rendering component:

```typescript
import { MarkdownRenderer } from './components/MarkdownRenderer';
import type { MarkdownRendererProps } from './types';

export const MarkdownRenderer = ({ 
  content, 
  options = {},
  ...props 
}: MarkdownRendererProps) => {
  const {
    enableMath = true,
    enableCodeHighlighting = true,
    enableSanitization = true,
    customComponents = {},
    ...renderOptions
  } = options;

  const parsedContent = useMemo(() => {
    return parseMarkdown(content, renderOptions);
  }, [content, renderOptions]);

  const sanitizedContent = useMemo(() => {
    if (!enableSanitization) return parsedContent;
    return sanitizeContent(parsedContent);
  }, [parsedContent, enableSanitization]);

  return (
    <MarkdownContainer {...props}>
      {renderMarkdownNodes(sanitizedContent, {
        enableMath,
        enableCodeHighlighting,
        customComponents,
      })}
    </MarkdownContainer>
  );
};
```

### **2. Code Block Renderer**
Syntax highlighting for code blocks:

```typescript
import { CodeBlock } from './components/CodeBlock';
import { highlight } from 'highlight.js';

export const CodeBlock = ({ 
  language, 
  code, 
  showLineNumbers = false,
  ...props 
}: CodeBlockProps) => {
  const highlightedCode = useMemo(() => {
    if (!language) return code;
    try {
      return highlight(code, { language }).value;
    } catch (error) {
      console.warn(`Failed to highlight ${language} code:`, error);
      return code;
    }
  }, [code, language]);

  return (
    <CodeBlockContainer {...props}>
      {showLineNumbers && (
        <LineNumbers code={code} />
      )}
      <CodeContent
        dangerouslySetInnerHTML={{ __html: highlightedCode }}
        language={language}
      />
    </CodeBlockContainer>
  );
};
```

### **3. Math Expression Renderer**
Mathematical expression rendering with KaTeX:

```typescript
import { MathRenderer } from './components/MathRenderer';
import katex from 'katex';

export const MathRenderer = ({ 
  expression, 
  displayMode = false,
  ...props 
}: MathRendererProps) => {
  const renderedMath = useMemo(() => {
    try {
      return katex.renderToString(expression, {
        displayMode,
        throwOnError: false,
        errorColor: '#cc0000',
      });
    } catch (error) {
      console.warn('Failed to render math expression:', error);
      return expression;
    }
  }, [expression, displayMode]);

  return (
    <MathContainer displayMode={displayMode} {...props}>
      <span
        dangerouslySetInnerHTML={{ __html: renderedMath }}
        className={displayMode ? 'math-display' : 'math-inline'}
      />
    </MathContainer>
  );
};
```

### **4. Link Renderer**
Enhanced link processing and rendering:

```typescript
import { LinkRenderer } from './components/LinkRenderer';

export const LinkRenderer = ({ 
  href, 
  text, 
  title,
  ...props 
}: LinkRendererProps) => {
  const { isExternal, isSecure } = useMemo(() => {
    const url = new URL(href);
    return {
      isExternal: url.hostname !== window.location.hostname,
      isSecure: url.protocol === 'https:',
    };
  }, [href]);

  const handleClick = (event: React.MouseEvent) => {
    if (isExternal) {
      // Handle external link with security warning
      if (!confirm('You are about to visit an external link. Continue?')) {
        event.preventDefault();
        return;
      }
    }
  };

  return (
    <Link
      href={href}
      onClick={handleClick}
      target={isExternal ? '_blank' : undefined}
      rel={isExternal ? 'noopener noreferrer' : undefined}
      title={title}
      {...props}
    >
      {text}
      {isExternal && <ExternalLinkIcon size="x12" />}
    </Link>
  );
};
```

### **5. Image Renderer**
Enhanced image rendering with error handling:

```typescript
import { ImageRenderer } from './components/ImageRenderer';

export const ImageRenderer = ({ 
  src, 
  alt, 
  title,
  lazy = true,
  ...props 
}: ImageRendererProps) => {
  const [isLoading, setIsLoading] = useState(true);
  const [hasError, setHasError] = useState(false);

  const handleLoad = () => {
    setIsLoading(false);
    setHasError(false);
  };

  const handleError = () => {
    setIsLoading(false);
    setHasError(true);
  };

  if (hasError) {
    return (
      <ImageErrorContainer {...props}>
        <ImageErrorIcon size="x24" />
        <Text>Failed to load image</Text>
      </ImageErrorContainer>
    );
  }

  return (
    <ImageContainer {...props}>
      {isLoading && <ImageSkeleton />}
      <Image
        src={src}
        alt={alt}
        title={title}
        loading={lazy ? 'lazy' : 'eager'}
        onLoad={handleLoad}
        onError={handleError}
        style={{ display: isLoading ? 'none' : 'block' }}
      />
    </ImageContainer>
  );
};
```

## 📋 **Component Categories**

### **1. Core Rendering Components**
- **MarkdownRenderer**: Main markdown rendering component
- **TextRenderer**: Basic text rendering component
- **ParagraphRenderer**: Paragraph rendering component

### **2. Code Components**
- **CodeBlock**: Syntax highlighted code blocks
- **InlineCode**: Inline code rendering
- **CodeHighlighting**: Language-specific highlighting

### **3. Math Components**
- **MathRenderer**: Mathematical expression rendering
- **InlineMath**: Inline math expressions
- **DisplayMath**: Display math expressions

### **4. Media Components**
- **ImageRenderer**: Image rendering with error handling
- **LinkRenderer**: Enhanced link processing
- **VideoRenderer**: Video content rendering

### **5. Formatting Components**
- **BoldRenderer**: Bold text rendering
- **ItalicRenderer**: Italic text rendering
- **StrikethroughRenderer**: Strikethrough text rendering
- **QuoteRenderer**: Blockquote rendering
- **ListRenderer**: List rendering component

## 💡 **Usage Examples**

### **1. Basic Markdown Rendering**
```typescript
import { MarkdownRenderer } from '@rocket.chat/gazzodown';

const BasicMarkdown = () => {
  const content = `
# Welcome to Rocket.Chat

This is **bold text** and *italic text*.

\`\`\`javascript
console.log('Hello, World!');
\`\`\`

Visit [Rocket.Chat](https://rocket.chat) for more information.
  `;

  return (
    <MarkdownRenderer
      content={content}
      options={{
        enableMath: true,
        enableCodeHighlighting: true,
        enableSanitization: true,
      }}
    />
  );
};
```

### **2. Mathematical Expressions**
```typescript
import { MathRenderer } from '@rocket.chat/gazzodown';

const MathExample = () => {
  return (
    <div>
      <h3>Inline Math</h3>
      <MathRenderer expression="E = mc^2" displayMode={false} />
      
      <h3>Display Math</h3>
      <MathRenderer 
        expression="\\int_{-\\infty}^{\\infty} e^{-x^2} dx = \\sqrt{\\pi}" 
        displayMode={true} 
      />
    </div>
  );
};
```

### **3. Code Highlighting**
```typescript
import { CodeBlock } from '@rocket.chat/gazzodown';

const CodeExample = () => {
  const code = `
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(10));
  `;

  return (
    <CodeBlock
      language="javascript"
      code={code}
      showLineNumbers={true}
    />
  );
};
```

### **4. Custom Components**
```typescript
import { MarkdownRenderer } from '@rocket.chat/gazzodown';

const CustomMarkdown = () => {
  const customComponents = {
    // Custom heading component
    h1: ({ children, ...props }) => (
      <h1 style={{ color: 'blue' }} {...props}>
        {children}
      </h1>
    ),
    
    // Custom link component
    a: ({ href, children, ...props }) => (
      <a 
        href={href} 
        target="_blank" 
        rel="noopener noreferrer"
        {...props}
      >
        {children} 🔗
      </a>
    ),
  };

  return (
    <MarkdownRenderer
      content="# Custom styled content"
      options={{
        customComponents,
      }}
    />
  );
};
```

### **5. Sanitized Content**
```typescript
import { MarkdownRenderer } from '@rocket.chat/gazzodown';

const SanitizedContent = () => {
  const potentiallyUnsafeContent = `
# User Content

<script>alert('XSS')</script>

<img src="x" onerror="alert('XSS')" />

[Click me](javascript:alert('XSS'))
  `;

  return (
    <MarkdownRenderer
      content={potentiallyUnsafeContent}
      options={{
        enableSanitization: true,
        sanitizeOptions: {
          allowedTags: ['p', 'h1', 'h2', 'h3', 'strong', 'em', 'a'],
          allowedAttributes: {
            a: ['href', 'title'],
          },
        },
      }}
    />
  );
};
```

## 🔗 **Markdown Integration Patterns**

### **1. Content Processing Integration**
```typescript
// Integrating with content processing pipeline
const useContentProcessing = () => {
  const [processedContent, setProcessedContent] = useState('');
  const [isProcessing, setIsProcessing] = useState(false);
  
  const processContent = useCallback(async (rawContent) => {
    setIsProcessing(true);
    try {
      // Parse markdown
      const parsed = await parseMarkdown(rawContent);
      
      // Sanitize content
      const sanitized = await sanitizeContent(parsed);
      
      // Apply custom transformations
      const transformed = await applyTransformations(sanitized);
      
      setProcessedContent(transformed);
    } catch (error) {
      console.error('Content processing failed:', error);
    } finally {
      setIsProcessing(false);
    }
  }, []);
  
  return { processedContent, isProcessing, processContent };
};
```

### **2. Syntax Highlighting Integration**
```typescript
// Integrating syntax highlighting with custom themes
const useSyntaxHighlighting = (language) => {
  const [highlightedCode, setHighlightedCode] = useState('');
  
  const highlightCode = useCallback(async (code, lang) => {
    try {
      const result = await highlight(code, { 
        language: lang || 'plaintext',
        theme: 'github-dark'
      });
      setHighlightedCode(result.value);
    } catch (error) {
      console.warn('Syntax highlighting failed:', error);
      setHighlightedCode(code);
    }
  }, []);
  
  return { highlightedCode, highlightCode };
};
```

### **3. Math Rendering Integration**
```typescript
// Integrating mathematical expression rendering
const useMathRendering = () => {
  const [renderedMath, setRenderedMath] = useState(new Map());
  
  const renderMath = useCallback(async (expression, displayMode = false) => {
    const key = `${expression}-${displayMode}`;
    
    if (renderedMath.has(key)) {
      return renderedMath.get(key);
    }
    
    try {
      const result = await katex.renderToString(expression, {
        displayMode,
        throwOnError: false,
        errorColor: '#cc0000',
        macros: {
          '\\RR': '\\mathbb{R}',
          '\\NN': '\\mathbb{N}',
        },
      });
      
      setRenderedMath(prev => new Map(prev).set(key, result));
      return result;
    } catch (error) {
      console.warn('Math rendering failed:', error);
      return expression;
    }
  }, [renderedMath]);
  
  return { renderMath };
};
```

## 📁 **File Structure**

```
src/
├── components/            # Markdown components
│   ├── MarkdownRenderer.tsx # Main renderer component
│   ├── CodeBlock.tsx     # Code block component
│   ├── MathRenderer.tsx  # Math expression component
│   ├── LinkRenderer.tsx  # Link processing component
│   ├── ImageRenderer.tsx # Image rendering component
│   ├── TextRenderer.tsx  # Text rendering component
│   ├── ParagraphRenderer.tsx # Paragraph component
│   ├── BoldRenderer.tsx  # Bold text component
│   ├── ItalicRenderer.tsx # Italic text component
│   ├── StrikethroughRenderer.tsx # Strikethrough component
│   ├── QuoteRenderer.tsx # Blockquote component
│   └── ListRenderer.tsx  # List rendering component
├── utils/                 # Utility functions
│   ├── markdownParser.ts # Markdown parsing utilities
│   ├── sanitizer.ts      # Content sanitization
│   ├── highlighter.ts    # Syntax highlighting
│   └── mathRenderer.ts   # Math rendering utilities
├── types/                 # TypeScript type definitions
├── hooks/                 # Custom hooks
├── constants/             # Constants and configurations
└── index.ts              # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Content Initialization**
- Markdown parsing and AST generation
- Content sanitization and validation
- Component tree construction

### **2. Rendering Process**
- Node traversal and component rendering
- Syntax highlighting and math rendering
- Link processing and image loading

### **3. Content Updates**
- Incremental content updates
- Component re-rendering optimization
- State synchronization

### **4. Cleanup and Disposal**
- Memory cleanup and resource disposal
- Event listener cleanup
- Component unmounting

## 🎯 **Benefits for Rocket.Chat**

### **1. Rich Content Rendering**
- Comprehensive markdown support across all interfaces
- Consistent content presentation and formatting
- Advanced features like math expressions and syntax highlighting

### **2. Development Efficiency**
- Reusable markdown components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive content processing pipeline

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized content rendering with caching
- Efficient syntax highlighting and math rendering
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Message Parser Integration**
- Integration with @rocket.chat/message-parser for content processing
- Consistent parsing and rendering patterns
- Real-time content updates

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

### **4. Performance Integration**
- Efficient content rendering
- Caching and optimization strategies
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking
- **dompurify**: Content sanitization
- **highlight.js**: Syntax highlighting
- **katex**: Mathematical expression rendering

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/message-parser**: Message parsing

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

### **3. Content Security**
- Comprehensive content sanitization
- XSS prevention and security measures
- Safe link processing and validation

### **4. Performance Optimization**
- Efficient content rendering and caching
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

The `gazzodown` package serves as the foundation for all markdown content rendering in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and secure markdown components that enable rapid development of rich content interfaces with advanced features like syntax highlighting and mathematical expressions. 