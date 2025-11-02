# OEmbed Module - README-AI

## Overview

The **OEmbed Module** is Rocket.Chat's link preview and rich content embedding system that automatically fetches metadata from URLs and displays them as rich previews in chat messages. It supports multiple content providers including YouTube, Twitter, Vimeo, and custom OEmbed endpoints.

## Core Functionality

### **Link Preview Generation**
- **URL Detection**: Automatically identifies URLs in messages
- **Metadata Fetching**: Retrieves title, description, images, and other metadata
- **Rich Previews**: Displays content previews with thumbnails and descriptions
- **Provider Support**: Built-in support for major social media and content platforms

### **Content Processing & Caching**
- **OEmbed Protocol**: Implements OEmbed standard for content embedding
- **Metadata Extraction**: Parses HTML meta tags and Open Graph data
- **Content Caching**: Stores metadata to reduce repeated API calls
- **Encoding Detection**: Automatic character encoding detection and conversion

### **Security & Performance**
- **Host Validation**: Whitelist/blacklist system for allowed domains
- **Port Security**: Configurable safe port restrictions
- **Rate Limiting**: Prevents abuse through request throttling
- **Size Limits**: Configurable content size restrictions

## Architecture Diagram

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Message with  │───▶│  URL Detection   │───▶│  Provider Match │
│     URL         │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  OEmbed Cache    │    │  HTTP Fetch     │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  Metadata Parse  │    │  Content Clean  │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  Rich Preview   │    │  Message Update │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
```

## Key Components

### **OEmbed Providers (`server/providers.ts`)**
Manages registered OEmbed providers and their URL patterns.

```typescript
class Providers {
    private providers: OEmbedProvider[];

    constructor() {
        this.providers = []; // Initializes empty provider list
    }

    static getConsumerUrl(provider: OEmbedProvider, url: string): string | undefined {
        // Constructs OEmbed API URL with target URL as parameter
        if (!provider.endPoint) {
            return;
        }
        const urlObj = new URL(provider.endPoint);
        urlObj.searchParams.set('url', url); // Adds target URL as query parameter
        return urlObj.toString();
    }

    registerProvider(provider: OEmbedProvider): number {
        // Adds new provider to the registry - returns provider count
        return this.providers.push(provider);
    }

    getProviderForUrl(url: string): OEmbedProvider | undefined {
        // Finds matching provider based on URL patterns using regex matching
        return this.providers?.find((provider) => {
            return provider.urls?.some((re) => re.test(url)) ?? false;
        });
    }
}

// Built-in provider registrations
providers.registerProvider({
    urls: [new RegExp('https?://(twitter|x)\\.com/[^/]+/status/\\S+')],
    getHeaderOverrides: () => {
        // Custom headers for Twitter API - uses Rocket.Chat user agent
        return {
            'User-Agent': `${settings.get('API_Embed_UserAgent')} Rocket.Chat/${Info.version} Googlebot/2.1`,
        };
    },
});
```

### **OEmbed Server (`server/server.ts`)**
Core server logic for URL processing and metadata fetching.

```typescript
const getUrlContent = async (urlObj: URL, redirectCount = 5): Promise<OEmbedUrlContentResult> => {
    // Validates host and port security before fetching content
    const ignoredHosts = settings.get<string>('API_EmbedIgnoredHosts').replace(/\s/g, '').split(',') || [];
    if (urlObj.hostname && (ignoredHosts.includes(urlObj.hostname) || ipRangeCheck(urlObj.hostname, ignoredHosts))) {
        throw new Error('invalid host'); // Blocks requests to blacklisted hosts
    }

    const safePorts = settings.get<string>('API_EmbedSafePorts').replace(/\s/g, '').split(',') || [];
    // Validates port security - only allows requests to configured safe ports
    if (safePorts.length > 0 && urlObj.port && !safePorts.includes(urlObj.port)) {
        throw new Error('invalid/unsafe port');
    }

    const data = await callbacks.run('oembed:beforeGetUrlContent', { urlObj });
    const url = data.urlObj.toString();
    const sizeLimit = 250000; // 250KB content size limit for security
};

const getCharset = function (contentType: string, body: Buffer): string {
    // Intelligent character encoding detection with priority system
    let detectedCharset;
    let httpHeaderCharset;
    let htmlMetaCharset;

    const binary = body.toString('binary');
    const detected = jschardet.detect(binary); // Uses jschardet for encoding detection
    
    if (detected.confidence > 0.8) {
        detectedCharset = detected.encoding.toLowerCase();
    }

    // Priority: Detected == HTTP Header > Detected == HTML meta > HTTP Header > HTML meta > Detected > Default (utf-8)
    const m1 = contentType.match(/charset=([\w\-]+)/i);
    if (m1) {
        httpHeaderCharset = m1[1].toLowerCase();
    }
    
    const m2 = binary.match(/<meta\b[^>]*charset=["']?([\w\-]+)/i);
    if (m2) {
        htmlMetaCharset = m2[1].toLowerCase();
    }

    // Returns best matching charset based on confidence and priority
    if (detectedCharset === httpHeaderCharset) {
        return httpHeaderCharset;
    } else if (detectedCharset === htmlMetaCharset) {
        return htmlMetaCharset;
    }
    
    return httpHeaderCharset || htmlMetaCharset || detectedCharset || 'utf-8';
};
```

### **URL Processing (`server/server.ts`)**
Handles URL parsing and metadata extraction.

```typescript
const parseUrl = async function (url: string): Promise<{ urlPreview: MessageUrl; foundMeta: boolean }> {
    // Processes URL and extracts metadata for preview generation
    const urlPreview: MessageUrl = {
        url,
        meta: {
            pageTitle: '',
            pageDescription: '',
            pageImage: '',
            pageImageWidth: 0,
            pageImageHeight: 0,
            pageImageAlt: '',
            oembedHtml: '',
            oembedWidth: 0,
            oembedHeight: 0,
            oembedTitle: '',
            oembedDescription: '',
            oembedAuthorName: '',
            oembedAuthorUrl: '',
            oembedProviderName: '',
            oembedProviderUrl: '',
            oembedThumbnailUrl: '',
            oembedThumbnailWidth: 0,
            oembedThumbnailHeight: 0,
        },
        headers: {},
        content: {
            url: '',
            title: '',
            description: '',
            image: '',
            imageWidth: 0,
            imageHeight: 0,
            imageAlt: '',
        },
    };

    try {
        const urlMeta = await getUrlMeta(url, true); // Fetches metadata with fragment support
        if (urlMeta) {
            // Populates preview data from fetched metadata
            Object.assign(urlPreview.meta, urlMeta.meta);
            Object.assign(urlPreview.headers, urlMeta.headers);
            Object.assign(urlPreview.content, urlMeta.content);
            return { urlPreview, foundMeta: true };
        }
    } catch (error) {
        log.error('Error parsing URL:', error);
    }

    return { urlPreview, foundMeta: false };
};
```

### **Message Processing (`server/server.ts`)**
Integrates with Rocket.Chat's message system.

```typescript
const rocketUrlParser = async function (message: IMessage): Promise<IMessage> {
    // Processes messages to find and preview URLs
    if (!message.urls || message.urls.length === 0) {
        return message; // Returns early if no URLs to process
    }

    const maxPreviews = settings.get<number>('API_EmbedMaxPreviewCount') || MAX_EXTERNAL_URL_PREVIEWS;
    let previewCount = 0;

    for (const url of message.urls) {
        if (previewCount >= maxPreviews) {
            break; // Limits number of previews per message
        }

        try {
            const { urlPreview, foundMeta } = await parseUrl(url.url);
            if (foundMeta) {
                // Updates message with URL preview data
                if (!message.attachments) {
                    message.attachments = [];
                }
                
                const attachment: MessageAttachment = {
                    title: urlPreview.meta.pageTitle || urlPreview.meta.oembedTitle,
                    description: urlPreview.meta.pageDescription || urlPreview.meta.oembedDescription,
                    image_url: urlPreview.meta.pageImage || urlPreview.meta.oembedThumbnailUrl,
                    image_width: urlPreview.meta.pageImageWidth || urlPreview.meta.oembedThumbnailWidth,
                    image_height: urlPreview.meta.pageImageHeight || urlPreview.meta.oembedThumbnailHeight,
                    image_type: 'image',
                    url: url.url,
                };

                message.attachments.push(attachment);
                previewCount++;
            }
        } catch (error) {
            log.error('Error processing URL preview:', error);
        }
    }

    return message;
};
```

## Working Flow Diagrams

### **URL Preview Generation Flow**
```
1. Message with URL Detected
   ↓
2. Provider Matching - Find OEmbed provider for URL
   ↓
3. Cache Check - Look for existing metadata
   ↓
4. HTTP Fetch - Retrieve content from URL
   ↓
5. Encoding Detection - Determine character encoding
   ↓
6. Metadata Extraction - Parse HTML and OEmbed data
   ↓
7. Content Cleaning - Sanitize and format metadata
   ↓
8. Preview Generation - Create rich preview attachment
   ↓
9. Message Update - Attach preview to message
```

### **Provider Registration Flow**
```
1. Provider Definition - Define URL patterns and endpoints
   ↓
2. Provider Registration - Add to providers registry
   ↓
3. URL Matching - Test URLs against provider patterns
   ↓
4. Endpoint Construction - Build OEmbed API URLs
   ↓
5. Header Configuration - Set custom headers if needed
   ↓
6. Content Processing - Handle provider-specific responses
```

### **Security Validation Flow**
```
1. URL Input - Receive URL for processing
   ↓
2. Host Validation - Check against blacklist/whitelist
   ↓
3. Port Security - Validate port against safe ports
   ↓
4. Size Limits - Check content size restrictions
   ↓
5. Rate Limiting - Prevent abuse through throttling
   ↓
6. Content Sanitization - Clean and validate metadata
   ↓
7. Safe Preview - Generate secure preview content
```

## Usage Examples

### **Basic URL Preview**
```typescript
// URLs in messages are automatically processed
const message = {
    text: "Check out this video: https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    urls: [{ url: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" }]
};

// Message is automatically processed to include rich preview
const processedMessage = await rocketUrlParser(message);
// processedMessage now contains attachments with video preview
```

### **Custom Provider Registration**
```typescript
// Register custom OEmbed provider
providers.registerProvider({
    urls: [new RegExp('https?://example\\.com/\\S+')],
    endPoint: 'https://example.com/api/oembed',
    getHeaderOverrides: () => ({
        'Authorization': 'Bearer your-api-key',
        'User-Agent': 'Rocket.Chat/1.0'
    })
});
```

### **Manual URL Processing**
```typescript
// Process URL manually for custom use cases
const urlMeta = await getUrlMeta('https://example.com', true);
if (urlMeta) {
    console.log('Title:', urlMeta.meta.pageTitle);
    console.log('Description:', urlMeta.meta.pageDescription);
    console.log('Image:', urlMeta.meta.pageImage);
}
```

## Configuration

### **Settings**
- **`API_EmbedMaxPreviewCount`**: Maximum number of URL previews per message (default: 5)
- **`API_EmbedIgnoredHosts`**: Comma-separated list of blocked hostnames
- **`API_EmbedSafePorts`**: Comma-separated list of allowed ports
- **`API_Embed_UserAgent`**: Custom user agent for HTTP requests

### **Environment Variables**
- **`OEMBED_TIMEOUT`**: HTTP request timeout in milliseconds
- **`OEMBED_MAX_SIZE`**: Maximum content size in bytes
- **`OEMBED_CACHE_TTL`**: Cache time-to-live in seconds

## Performance Considerations

### **Caching Strategy**
- **Metadata Caching**: Stores fetched metadata to reduce API calls
- **TTL Management**: Configurable cache expiration times
- **Memory Optimization**: Efficient storage of preview data

### **Request Optimization**
- **Parallel Processing**: Processes multiple URLs concurrently
- **Size Limits**: Configurable content size restrictions
- **Timeout Handling**: Prevents hanging requests

## Security Features

### **Input Validation**
- **URL Sanitization**: Validates and sanitizes input URLs
- **Host Whitelisting**: Configurable allowed/blocked domains
- **Port Restrictions**: Limits requests to safe ports only

### **Content Security**
- **Size Limits**: Prevents large content attacks
- **Encoding Validation**: Ensures safe character encoding
- **HTML Sanitization**: Cleans potentially malicious HTML

## Integration Points

### **Core Rocket.Chat**
- **Message System**: Integrates with message processing pipeline
- **Settings Module**: Uses for configuration management
- **Callback System**: Extensible through OEmbed callbacks

### **External Services**
- **OEmbed Providers**: YouTube, Twitter, Vimeo, etc.
- **HTTP Clients**: Uses server-fetch for HTTP requests
- **Encoding Libraries**: jschardet for character detection

## Monitoring & Debugging

### **Logging**
```typescript
const log = new Logger('OEmbed');

// Log URL processing events
log.info('Processing URL:', url);
log.error('Error fetching URL:', error);
log.debug('Metadata extracted:', metadata);
```

### **Error Handling**
- **Graceful Degradation**: Continues processing on individual URL failures
- **Timeout Handling**: Prevents hanging requests
- **Fallback Content**: Provides basic preview on metadata failure

## Troubleshooting

### **Common Issues**

#### **URLs Not Generating Previews**
```typescript
// Check if provider is registered
const provider = providers.getProviderForUrl('https://example.com');
console.log('Provider found:', provider);

// Verify settings
console.log('Max previews:', settings.get('API_EmbedMaxPreviewCount'));
console.log('Ignored hosts:', settings.get('API_EmbedIgnoredHosts'));
```

#### **Preview Generation Failing**
```typescript
// Check URL content fetching
try {
    const content = await getUrlContent(new URL('https://example.com'));
    console.log('Content fetched:', content);
} catch (error) {
    console.error('Fetch error:', error);
}
```

#### **Performance Issues**
```typescript
// Monitor preview generation time
const start = Date.now();
const processedMessage = await rocketUrlParser(message);
console.log(`Processing took: ${Date.now() - start}ms`);
```

### **Debug Mode**
```typescript
// Enable detailed logging
if (process.env.NODE_ENV === 'development') {
    log.setLevel('debug');
    console.log('OEmbed providers:', providers.getProviders());
}
```

## Best Practices

### **Provider Management**
- **URL Patterns**: Use specific regex patterns for accurate matching
- **Error Handling**: Implement fallbacks for provider failures
- **Rate Limiting**: Respect provider API rate limits

### **Content Processing**
- **Size Validation**: Always check content size before processing
- **Encoding Detection**: Use multiple methods for reliable encoding
- **Sanitization**: Clean and validate all extracted metadata

## Future Enhancements

### **Planned Features**
- **Advanced Caching**: Redis-based distributed caching
- **Provider Plugins**: Dynamic provider registration system
- **Rich Media Support**: Enhanced video and audio previews

### **Architecture Improvements**
- **Async Processing**: Non-blocking URL processing
- **Provider Health**: Monitoring and failover for providers
- **Content Optimization**: Intelligent preview generation

## Contributing

### **Development Setup**
```bash
# Navigate to the OEmbed module
cd apps/meteor/app/oembed

# Install dependencies
npm install

# Run tests
npm test
```

### **Adding New Providers**
```typescript
// Create provider configuration
const newProvider: OEmbedProvider = {
    urls: [new RegExp('https?://newsite\\.com/\\S+')],
    endPoint: 'https://newsite.com/api/oembed',
    getHeaderOverrides: () => ({ 'Custom-Header': 'value' })
};

// Register provider
providers.registerProvider(newProvider);
```

### **Testing**
```typescript
// Test provider matching
describe('OEmbed Provider', () => {
    it('should match URL pattern', () => {
        const provider = providers.getProviderForUrl('https://newsite.com/article');
        expect(provider).toBeDefined();
    });
});
```

## Related Documentation

- [Rocket.Chat Message System](../../../client/views/room/MessageList/README.md)
- [Settings Module](../../settings/README.md)
- [Callback System](../../../lib/callbacks/README.md)
- [OEmbed Specification](https://oembed.com/)
- [HTTP Fetch Module](../../../../packages/server-fetch/README.md)

---

*This module enhances Rocket.Chat's user experience by automatically generating rich previews for shared links, making conversations more engaging and informative.* 