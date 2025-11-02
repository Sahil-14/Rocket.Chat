# Integrations & Webhooks System Documentation

## Overview

The **Integrations & Webhooks System** in Rocket.Chat provides comprehensive **external service connectivity** through incoming and outgoing webhooks, bot integrations, and custom scripts. This system enables seamless **bi-directional communication** between Rocket.Chat and external applications, allowing for automated workflows, notifications, and custom business logic integration.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Integrations Architecture                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   External      │───►│   Webhook       │───►│   Message       │     │
│  │   Services      │    │   Processing    │    │   Processing    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • HTTP POST     │    │ • Authentication│    │ • Script Engine │     │
│  │ • JSON/Form     │    │ • Rate Limiting │    │ • Validation    │     │
│  │ • Custom        │    │ • Token         │    │ • Channel       │     │
│  │   Headers       │    │   Verification  │    │   Posting       │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Outgoing Integration  │                         │
│                    │ • Event Triggers        │                         │
│                    │ • External API Calls    │                         │
│                    │ • Response Processing   │                         │
│                    │ • Custom Scripts        │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
integrations/
├── server/                        # Server-side integration processing
│   ├── api/                       # Webhook API endpoints
│   │   └── api.ts                 # Main webhook API implementation
│   ├── lib/                       # Core integration libraries
│   │   ├── isolated-vm/           # Secure script execution engine
│   │   └── functions/             # Integration utility functions
│   ├── methods/                   # Meteor methods for integration management
│   │   ├── incoming/              # Incoming webhook methods
│   │   └── outgoing/              # Outgoing webhook methods
│   ├── logger/                    # Integration-specific logging
│   └── startup/                   # Integration system initialization
└── lib/                           # Shared integration types and utilities
```

## 🎯 Core Functionality

### 1. **Incoming Webhook Processing**

Incoming webhooks allow external services to send messages to Rocket.Chat rooms through HTTP POST requests:

#### **Webhook API Endpoint Handler:**

```typescript
// Main webhook execution function that processes incoming HTTP requests
async function executeIntegrationRest(
    this: IntegrationThis, // Context containing request, integration, and user data
): Promise<SuccessResult | FailureResult | UnavailableResult> {
    // Log incoming webhook request for debugging
    incomingLogger.debug({ 
        urlParams: this.urlParams, 
        bodyParams: this.bodyParams 
    });

    // Check if the integration is enabled before processing
    if (this.request.integration.enabled !== true) {
        return API.v1.unavailable('Service Unavailable');
    }

    // Set up default values from integration configuration
    const defaultValues = {
        channel: this.request.integration.channel,  // Default target channel
        alias: this.request.integration.alias || '', // Display name for the webhook
        avatar: this.request.integration.avatar || '', // Avatar URL for messages
        emoji: this.request.integration.emoji || '', // Emoji avatar alternative
    };

    // Initialize the script engine for custom processing
    const scriptEngine = getEngine(this.request.integration);
    let scriptResponse: Record<string, any> | undefined;

    // Check if integration has a custom script to process the webhook
    if (scriptEngine.integrationHasValidScript(this.request.integration) && this.request.body) {
        // Read the raw request body for script processing
        const buffers = [];
        const reader = this.request.body.getReader();
        
        // Stream the request body into buffers
        for (let result = await reader.read(); !result.done; result = await reader.read()) {
            buffers.push(result.value);
        }
        
        // Convert buffers to string for script processing
        const contentRaw = Buffer.concat(buffers).toString('utf8');
        
        // Reconstruct the full URL for script context
        const protocol = `${this.request.headers.get('x-forwarded-proto')}:` || 'http:';
        const url = new URL(this.request.url, `${protocol}//${this.request.headers.get('host')}`);

        // Prepare request object for script execution
        const request = {
            url: {
                hash: url.hash,
                search: url.search,
                query: this.queryParams,
                pathname: url.pathname,
                path: this.request.url,
            },
            url_raw: this.request.url,
            url_params: this.urlParams,
            content: this.bodyParams,
            content_raw: contentRaw,
            headers: Object.fromEntries(this.request.headers.entries()),
            body: this.bodyParams,
            user: {
                _id: this.user._id,
                name: this.user.name || '',
                username: this.user.username,
            },
        };

        // Execute the custom script in isolated environment
        const result = await scriptEngine.processIncomingRequest({
            integration: this.request.integration,
            request,
        });

        // Process script result
        if (!result) {
            incomingLogger.debug('Integration script returned no result');
            return API.v1.success();
        }

        scriptResponse = result;
    }

    // Determine whether to process responses separately or together
    const separateResponse = this.bodyParams?.responseMethod === 'individual';
    
    // Process the webhook message(s) through the system
    const responses = await processWebhookMessage({
        integration: this.request.integration,
        user: this.user,
        request: scriptResponse || this.bodyParams,
        defaultValues,
        separateResponse,
    });

    // Return the processing results
    if (separateResponse && responses?.length) {
        return API.v1.success({ responses });
    }

    return API.v1.success();
}
```

#### **Webhook Authentication and Security:**

```typescript
// Custom API class for webhook endpoints with security features
class WebHookAPI extends APIClass<'/hooks'> {
    // Authenticate webhook requests using integration ID and token
    async authenticatedRoute(this: IntegrationThis): Promise<IUser | null> {
        const { integrationId, token } = this.urlParams;
        
        // Look up the integration by ID and token for security
        const integration = await Integrations.findOneByIdAndToken<IIncomingIntegration>(
            integrationId, 
            decodeURIComponent(token)
        );

        if (!integration) {
            incomingLogger.info(`Invalid integration id ${integrationId} or token ${token}`);
            throw new Error('Invalid integration id or token provided.');
        }

        // Store integration in request context for later use
        this.request.integration = integration;

        // Return the user who owns this integration
        return Users.findOneById(this.request.integration.userId);
    }

    // Determine if rate limiting should be applied to webhook routes
    shouldAddRateLimitToRoute(options: { rateLimiterOptions?: RateLimiterOptions | boolean }): boolean {
        const { rateLimiterOptions } = options;
        return (
            (typeof rateLimiterOptions === 'object' || rateLimiterOptions === undefined) &&
            !process.env.TEST_MODE && // Skip rate limiting in test mode
            Boolean(defaultRateLimiterOptions.numRequestsAllowed && defaultRateLimiterOptions.intervalTimeInMS)
        );
    }

    // Check if rate limiting verification is enabled
    async shouldVerifyRateLimit(): Promise<boolean> {
        return (
            settings.get('API_Enable_Rate_Limiter') === true &&
            (process.env.NODE_ENV !== 'development' || settings.get('API_Enable_Rate_Limiter_Dev') === true)
        );
    }

    // Enforce rate limiting on webhook requests to prevent abuse
    async enforceRateLimit(
        objectForRateLimitMatch: RateLimiterOptionsToCheck,
        request: Request,
        response: Response,
        userId: string,
    ): Promise<void> {
        const { method, url } = request;
        const route = url.replace(`/${this.apiPath}`, '');
        const nameRoute = this.getFullRouteName(route, method.toLowerCase());
        
        // Create rate limiter rule if it doesn't exist
        if (!this.getRateLimiter(nameRoute)) {
            this.addRateLimiterRuleForRoutes({
                routes: [route],
                rateLimiterOptions: defaultRateLimiterOptions,
                endpoints: {
                    post: 'executeIntegrationRest',
                    get: 'executeIntegrationRest',
                },
            });
        }

        // Apply rate limiting check for this specific integration and route
        const integrationForRateLimitMatch = objectForRateLimitMatch;
        integrationForRateLimitMatch.route = nameRoute;

        // Perform the actual rate limit check
        await this.enforceRateLimit(integrationForRateLimitMatch, userId);
    }
}
```

### 2. **Outgoing Integration Management**

Outgoing integrations trigger HTTP requests to external services when specific events occur in Rocket.Chat:

#### **Integration Creation System:**

```typescript
// Function to create different types of integrations based on event type
async function createIntegration(
    options: IntegrationOptions, 
    user: IUser
): Promise<IOutgoingIntegration | undefined> {
    incomingLogger.info({ msg: 'Add integration', integration: options.name });
    incomingLogger.debug({ options });

    // Handle different integration event types
    switch (options.event) {
        case 'newMessageOnChannel':
            // Set up channel-specific webhook
            if (options.data == null) {
                options.data = {};
            }
            
            // Ensure channel name starts with # for consistency
            if (options.data.channel_name != null && options.data.channel_name.indexOf('#') === -1) {
                options.data.channel_name = `#${options.data.channel_name}`;
            }
            
            // Create outgoing integration for channel messages
            return addOutgoingIntegration(user._id, {
                username: 'rocket.cat', // Default bot username
                urls: [options.target_url], // External webhook URL
                name: options.name,
                channel: options.data.channel_name,
                triggerWords: options.data.trigger_words, // Keywords that trigger the webhook
                type: 'webhook-outgoing',
                event: 'sendMessage',
                token: Random.id(24), // Generate security token
                scriptEnabled: false,
                script: '',
                enabled: true,
                _id: Random.id(),
                _updatedAt: new Date(),
            });

        case 'newMessageToUser':
            // Set up user-specific webhook for direct messages
            if (options.data?.username?.indexOf('@') === -1) {
                options.data.username = `@${options.data.username}`;
            }
            
            if (!options.data?.username) {
                throw new Error('username-required');
            }

            // Create outgoing integration for user messages
            return addOutgoingIntegration(user._id, {
                username: 'rocket.cat',
                urls: [options.target_url],
                name: options.name,
                channel: options.data.username, // Target user for direct messages
                triggerWords: options.data.trigger_words,
                _id: '',
                type: 'webhook-outgoing',
                token: '',
                scriptEnabled: false,
                script: '',
                enabled: false, // Start disabled for user messages
                _updatedAt: new Date(),
                event: 'sendMessage',
            });
    }
}
```

#### **Integration Removal:**

```typescript
// Function to safely remove an existing integration
async function removeIntegration(
    options: { target_url: string }, 
    user: IUser
): Promise<SuccessResult<void> | FailureResult<string>> {
    incomingLogger.info({ msg: 'Remove integration', target_url: options.target_url });

    try {
        // Find and remove the outgoing integration by URL and user
        const integration = await Integrations.findOneByUrl(options.target_url, user._id);
        
        if (!integration) {
            return API.v1.failure('Integration not found');
        }

        // Use the secure deletion method to remove the integration
        const result = await deleteOutgoingIntegration(integration._id, user._id);
        
        if (!result) {
            return API.v1.failure('Failed to remove integration');
        }

        incomingLogger.info({ msg: 'Integration removed successfully', id: integration._id });

    } catch (error) {
        incomingLogger.error({ msg: 'Error removing integration', error });
        return API.v1.failure('Internal server error');
    }

    return API.v1.success();
}
```

### 3. **Script Engine for Custom Processing**

The integration system includes a secure script execution environment for custom webhook processing:

#### **Isolated VM Script Engine:**

```typescript
// Secure script execution engine using isolated-vm for safety
export class IsolatedVMScriptEngine {
    private isolate: ivm.Isolate;
    private context: ivm.Context;
    private timeout: number;

    constructor(enableLogging: boolean = false) {
        // Create isolated V8 instance with memory and CPU limits
        this.isolate = new ivm.Isolate({ 
            memoryLimit: 64, // 64MB memory limit
            onCatastrophicError: (err) => {
                console.error('Script engine catastrophic error:', err);
            }
        });
        
        // Create execution context within the isolate
        this.context = this.isolate.createContextSync();
        this.timeout = 5000; // 5 second execution timeout

        // Set up basic global objects and functions
        this.setupGlobalContext(enableLogging);
    }

    // Set up the script execution environment with safe global objects
    private setupGlobalContext(enableLogging: boolean): void {
        const global = this.context.global;
        
        // Provide safe console logging if enabled
        if (enableLogging) {
            global.setSync('console', {
                log: (...args: any[]) => console.log('[Script]', ...args),
                error: (...args: any[]) => console.error('[Script]', ...args),
                warn: (...args: any[]) => console.warn('[Script]', ...args),
            });
        }

        // Provide basic utilities safely
        global.setSync('JSON', {
            parse: (str: string) => JSON.parse(str),
            stringify: (obj: any) => JSON.stringify(obj),
        });

        // Provide safe date functionality
        global.setSync('Date', {
            now: () => Date.now(),
            parse: (str: string) => Date.parse(str),
        });
    }

    // Check if an integration has a valid script to execute
    integrationHasValidScript(integration: IIntegration): boolean {
        return !!(
            integration.scriptEnabled && 
            integration.script && 
            integration.script.trim().length > 0
        );
    }

    // Process incoming webhook request through custom script
    async processIncomingRequest(params: {
        integration: IIntegration;
        request: any;
    }): Promise<any> {
        const { integration, request } = params;

        if (!this.integrationHasValidScript(integration)) {
            return null;
        }

        try {
            // Compile the script in the isolated environment
            const script = this.isolate.compileScriptSync(integration.script!);
            
            // Set the request object in the script context
            this.context.global.setSync('request', new ivm.ExternalCopy(request).copyInto());
            
            // Execute the script with timeout protection
            const result = await script.run(this.context, { timeout: this.timeout });
            
            // Return the processed result
            return result?.copy ? result.copy() : result;

        } catch (error) {
            // Log script execution errors safely
            incomingLogger.error({
                msg: 'Script execution failed',
                integrationId: integration._id,
                error: error.message,
            });
            
            // Return null to indicate script failure
            return null;
        }
    }

    // Clean up resources when done
    dispose(): void {
        this.context.release();
        this.isolate.dispose();
    }
}
```

### 4. **Webhook Message Processing**

The core message processing system that handles webhook payloads:

#### **Message Processing Pipeline:**

```typescript
// Process webhook messages and post them to channels
export async function processWebhookMessage(options: {
    integration: IIncomingIntegration;
    user: IUser;
    request: any;
    defaultValues: {
        channel: string;
        alias: string;
        avatar: string;
        emoji: string;
    };
    separateResponse: boolean;
}): Promise<WebhookResponseItem[] | void> {
    const { integration, user, request, defaultValues, separateResponse } = options;
    
    // Handle single message or array of messages
    const messages = Array.isArray(request) ? request : [request];
    const responses: WebhookResponseItem[] = [];

    for (const messageData of messages) {
        try {
            // Merge message data with default values
            const processedMessage = {
                ...defaultValues,
                ...messageData,
                // Ensure required fields are present
                text: messageData.text || messageData.message || '',
                channel: messageData.channel || defaultValues.channel,
            };

            // Validate message has required content
            if (!processedMessage.text.trim()) {
                incomingLogger.warn('Webhook message has no text content, skipping');
                continue;
            }

            // Resolve channel name to room ID
            const roomId = await resolveChannelName(processedMessage.channel);
            if (!roomId) {
                responses.push({
                    success: false,
                    error: 'Channel not found: ' + processedMessage.channel,
                });
                continue;
            }

            // Check if user has permission to post in the target room
            const canPost = await canAccessRoom(roomId, user._id);
            if (!canPost) {
                responses.push({
                    success: false,
                    error: 'User does not have permission to post in channel',
                });
                continue;
            }

            // Create and send the message
            const messageResult = await sendMessage({
                roomId,
                text: processedMessage.text,
                alias: processedMessage.alias,
                avatar: processedMessage.avatar,
                emoji: processedMessage.emoji,
                attachments: processedMessage.attachments,
                userId: user._id,
                integration: integration._id,
            });

            // Track successful message posting
            responses.push({
                success: true,
                messageId: messageResult._id,
                channel: processedMessage.channel,
            });

        } catch (error) {
            // Handle individual message processing errors
            incomingLogger.error({
                msg: 'Failed to process webhook message',
                error: error.message,
                messageData,
            });

            responses.push({
                success: false,
                error: error.message,
            });
        }
    }

    // Return responses if separate processing is requested
    return separateResponse ? responses : undefined;
}

// Helper function to resolve channel names to room IDs
async function resolveChannelName(channelName: string): Promise<string | null> {
    if (!channelName) return null;

    // Handle different channel name formats
    let cleanChannelName = channelName;
    if (channelName.startsWith('#')) {
        cleanChannelName = channelName.substring(1);
    } else if (channelName.startsWith('@')) {
        // Handle direct message channels
        cleanChannelName = channelName.substring(1);
        const user = await Users.findOneByUsername(cleanChannelName);
        return user?._id || null;
    }

    // Look up room by name
    const room = await Rooms.findOneByName(cleanChannelName);
    return room?._id || null;
}
```

## 🔄 Integration Workflow

### 1. **Incoming Webhook Flow**

```
External Service sends HTTP POST
                ↓
        Webhook API Receives Request
                ↓
        Authentication & Rate Limiting
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Processing Steps:                              │
    │  1. Validate integration token                  │
    │  2. Parse request body                          │
    │  3. Execute custom script (if present)          │
    │  4. Process message content                     │
    │  5. Resolve target channel                      │
    │  6. Check posting permissions                   │
    │  7. Post message to channel                     │
    │  8. Return success/error response               │
    └─────────────────────────────────────────────────┘
                ↓
        Message appears in Rocket.Chat channel
```

### 2. **Outgoing Webhook Flow**

```
Message Event Occurs in Rocket.Chat
                ↓
        Check for Matching Integrations
                ↓
        Filter by Trigger Words/Channel
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Outgoing Processing:                           │
    │  1. Prepare message payload                     │
    │  2. Add authentication headers                  │
    │  3. Execute custom script (if present)          │
    │  4. Send HTTP POST to external URL              │
    │  5. Handle response/errors                      │
    │  6. Log results                                 │
    └─────────────────────────────────────────────────┘
                ↓
        External Service receives notification
```

## 🎨 User Interface Integration

### 1. **Integration Management Panel**

```typescript
// React component for managing webhook integrations
const IntegrationPanel: React.FC = () => {
    const [integrations, setIntegrations] = useState<IIntegration[]>([]);
    const [loading, setLoading] = useState(true);

    // Load user's integrations on component mount
    useEffect(() => {
        loadIntegrations();
    }, []);

    const loadIntegrations = async () => {
        try {
            // Fetch both incoming and outgoing integrations
            const [incoming, outgoing] = await Promise.all([
                Meteor.call('getIncomingIntegrations'),
                Meteor.call('getOutgoingIntegrations'),
            ]);
            
            setIntegrations([...incoming, ...outgoing]);
        } catch (error) {
            console.error('Failed to load integrations:', error);
        } finally {
            setLoading(false);
        }
    };

    return (
        <div className="integration-panel">
            <div className="panel-header">
                <h2>Integrations & Webhooks</h2>
                <p>Connect Rocket.Chat with external services</p>
            </div>

            <div className="integration-types">
                <IntegrationTypeCard
                    type="incoming"
                    title="Incoming Webhooks"
                    description="Receive messages from external services"
                    icon="webhook-incoming"
                />
                
                <IntegrationTypeCard
                    type="outgoing"
                    title="Outgoing Webhooks"
                    description="Send notifications to external services"
                    icon="webhook-outgoing"
                />
            </div>

            <div className="integration-list">
                <h3>Your Integrations</h3>
                {loading ? (
                    <IntegrationListSkeleton />
                ) : integrations.length > 0 ? (
                    integrations.map(integration => (
                        <IntegrationItem
                            key={integration._id}
                            integration={integration}
                            onEdit={handleEditIntegration}
                            onDelete={handleDeleteIntegration}
                            onToggle={handleToggleIntegration}
                        />
                    ))
                ) : (
                    <EmptyIntegrationsState />
                )}
            </div>
        </div>
    );
};
```

### 2. **Webhook URL Generator**

```typescript
// Component for generating and displaying webhook URLs
const WebhookURLGenerator: React.FC<{
    integration: IIncomingIntegration;
}> = ({ integration }) => {
    const [copied, setCopied] = useState(false);

    // Generate the complete webhook URL with token
    const webhookUrl = useMemo(() => {
        const baseUrl = Meteor.absoluteUrl();
        return `${baseUrl}hooks/${integration._id}/${integration.token}`;
    }, [integration._id, integration.token]);

    // Copy webhook URL to clipboard
    const handleCopyUrl = async () => {
        try {
            await navigator.clipboard.writeText(webhookUrl);
            setCopied(true);
            
            // Reset copied state after 2 seconds
            setTimeout(() => setCopied(false), 2000);
        } catch (error) {
            console.error('Failed to copy URL:', error);
        }
    };

    return (
        <div className="webhook-url-generator">
            <div className="url-field">
                <label htmlFor="webhook-url">Webhook URL:</label>
                <div className="url-input-group">
                    <input
                        id="webhook-url"
                        type="text"
                        value={webhookUrl}
                        readOnly
                        className="webhook-url-input"
                    />
                    <button
                        onClick={handleCopyUrl}
                        className={`copy-button ${copied ? 'copied' : ''}`}
                        title="Copy to clipboard"
                    >
                        <Icon name={copied ? 'check' : 'copy'} />
                        {copied ? 'Copied!' : 'Copy'}
                    </button>
                </div>
            </div>

            <div className="usage-example">
                <h4>Usage Example:</h4>
                <CodeBlock language="bash">
                    {`curl -X POST ${webhookUrl} \\
  -H "Content-Type: application/json" \\
  -d '{
    "text": "Hello from external service!",
    "channel": "#general",
    "username": "WebhookBot",
    "icon_emoji": ":robot_face:"
  }'`}
                </CodeBlock>
            </div>
        </div>
    );
};
```

## ⚡ Performance & Security Features

### 1. **Rate Limiting Implementation**

```typescript
// Rate limiting system to prevent webhook abuse
class WebhookRateLimiter {
    private limiters = new Map<string, RateLimiter>();

    // Create rate limiter for specific integration
    createLimiter(integrationId: string, options: {
        requestsPerMinute: number;
        requestsPerHour: number;
    }): void {
        // Create minute-based rate limiter
        const minuteLimiter = new RateLimiter({
            keyGenerator: (req) => `${integrationId}:${req.ip}`,
            max: options.requestsPerMinute,
            windowMs: 60 * 1000, // 1 minute window
        });

        // Create hour-based rate limiter  
        const hourLimiter = new RateLimiter({
            keyGenerator: (req) => `${integrationId}:${req.ip}`,
            max: options.requestsPerHour,
            windowMs: 60 * 60 * 1000, // 1 hour window
        });

        this.limiters.set(`${integrationId}:minute`, minuteLimiter);
        this.limiters.set(`${integrationId}:hour`, hourLimiter);
    }

    // Check if request should be rate limited
    async checkLimit(integrationId: string, request: Request): Promise<boolean> {
        const minuteLimiter = this.limiters.get(`${integrationId}:minute`);
        const hourLimiter = this.limiters.get(`${integrationId}:hour`);

        if (!minuteLimiter || !hourLimiter) {
            return true; // Allow if no limiter configured
        }

        // Check both minute and hour limits
        const [minuteCheck, hourCheck] = await Promise.all([
            minuteLimiter.check(request),
            hourLimiter.check(request),
        ]);

        return minuteCheck.allowed && hourCheck.allowed;
    }
}
```

### 2. **Security Validation**

```typescript
// Comprehensive security validation for webhook requests
class WebhookSecurity {
    // Validate webhook payload structure and content
    static validatePayload(payload: any): ValidationResult {
        const errors: string[] = [];

        // Check for required fields
        if (!payload.text && !payload.message) {
            errors.push('Message text is required');
        }

        // Validate text length to prevent abuse
        const text = payload.text || payload.message || '';
        if (text.length > 10000) {
            errors.push('Message text too long (max 10,000 characters)');
        }

        // Validate channel format
        if (payload.channel && !this.isValidChannelName(payload.channel)) {
            errors.push('Invalid channel name format');
        }

        // Check for suspicious content
        if (this.containsSuspiciousContent(text)) {
            errors.push('Message contains suspicious content');
        }

        return {
            valid: errors.length === 0,
            errors,
        };
    }

    // Check if channel name follows valid format
    private static isValidChannelName(channel: string): boolean {
        // Allow #channel, @user, or plain names
        return /^[#@]?[a-zA-Z0-9._-]+$/.test(channel);
    }

    // Detect potentially suspicious content
    private static containsSuspiciousContent(text: string): boolean {
        const suspiciousPatterns = [
            /<script[^>]*>.*?<\/script>/gi, // Script tags
            /javascript:/gi,                 // JavaScript URLs
            /data:text\/html/gi,            // Data URLs
            /vbscript:/gi,                  // VBScript URLs
        ];

        return suspiciousPatterns.some(pattern => pattern.test(text));
    }

    // Sanitize message content for safe display
    static sanitizeContent(content: string): string {
        // Remove potentially dangerous HTML tags and attributes
        return content
            .replace(/<script[^>]*>.*?<\/script>/gi, '')
            .replace(/<iframe[^>]*>.*?<\/iframe>/gi, '')
            .replace(/javascript:/gi, 'blocked:')
            .replace(/vbscript:/gi, 'blocked:')
            .replace(/on\w+\s*=/gi, 'blocked=');
    }
}

interface ValidationResult {
    valid: boolean;
    errors: string[];
}
```

## 📊 Analytics and Monitoring

### 1. **Integration Usage Analytics**

```typescript
// Analytics system for tracking integration usage and performance
const IntegrationAnalytics = {
    // Track webhook request processing
    async trackWebhookRequest(data: {
        integrationId: string;
        type: 'incoming' | 'outgoing';
        success: boolean;
        processingTime: number;
        errorType?: string;
    }) {
        await Analytics.track('webhook_request', {
            integrationId: data.integrationId,
            type: data.type,
            success: data.success,
            processingTime: data.processingTime,
            errorType: data.errorType,
            timestamp: new Date(),
        });
    },

    // Get integration performance statistics
    async getIntegrationStats(integrationId: string, timeRange: {
        from: Date;
        to: Date;
    }) {
        const pipeline = [
            {
                $match: {
                    event: 'webhook_request',
                    integrationId: integrationId,
                    timestamp: {
                        $gte: timeRange.from,
                        $lte: timeRange.to,
                    },
                },
            },
            {
                $group: {
                    _id: null,
                    totalRequests: { $sum: 1 },
                    successfulRequests: {
                        $sum: { $cond: ['$success', 1, 0] },
                    },
                    failedRequests: {
                        $sum: { $cond: ['$success', 0, 1] },
                    },
                    avgProcessingTime: { $avg: '$processingTime' },
                    maxProcessingTime: { $max: '$processingTime' },
                    minProcessingTime: { $min: '$processingTime' },
                },
            },
        ];

        const result = await Analytics.aggregate(pipeline).toArray();
        return result[0] || {
            totalRequests: 0,
            successfulRequests: 0,
            failedRequests: 0,
            avgProcessingTime: 0,
            maxProcessingTime: 0,
            minProcessingTime: 0,
        };
    },
};
```

## 🔧 Configuration and Settings

### 1. **Integration System Settings**

```typescript
// System-wide integration settings configuration
export const createIntegrationSettings = () =>
    settingsRegistry.addGroup('Integrations', async function () {
        await this.section('General', async function () {
            await this.add('Integrations_Enabled', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Enable webhook integrations system',
            });

            await this.add('Integrations_Max_Per_User', 10, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Integrations_Enabled', value: true },
                i18nDescription: 'Maximum integrations per user',
            });

            await this.add('Integrations_Request_Timeout', 30000, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Integrations_Enabled', value: true },
                i18nDescription: 'Request timeout in milliseconds',
            });
        });

        await this.section('Security', async function () {
            await this.add('Integrations_Rate_Limit_Enabled', true, {
                type: 'boolean',
                public: false,
                i18nDescription: 'Enable rate limiting for webhook requests',
            });

            await this.add('Integrations_Rate_Limit_Requests_Per_Minute', 60, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Integrations_Rate_Limit_Enabled', value: true },
                i18nDescription: 'Maximum requests per minute per integration',
            });

            await this.add('Integrations_Script_Enabled', true, {
                type: 'boolean',
                public: false,
                i18nDescription: 'Allow custom scripts in integrations',
            });
        });
    });
```

## 📚 API Reference

### **Server Methods**

```typescript
// Integration management Meteor methods
interface IntegrationMethods {
    // Create new incoming webhook
    addIncomingIntegration(integration: {
        name: string;
        channel: string;
        username?: string;
        scriptEnabled?: boolean;
        script?: string;
    }): Promise<string>;

    // Create new outgoing webhook
    addOutgoingIntegration(integration: {
        name: string;
        event: string;
        urls: string[];
        channel?: string;
        triggerWords?: string[];
        scriptEnabled?: boolean;
        script?: string;
    }): Promise<string>;

    // Update existing integration
    updateIntegration(id: string, updates: Partial<IIntegration>): Promise<boolean>;

    // Delete integration
    deleteIntegration(id: string): Promise<boolean>;

    // Get user's integrations
    getIntegrations(): Promise<IIntegration[]>;
}
```

### **Webhook Payload Format**

```typescript
// Standard webhook payload structure
interface WebhookPayload {
    // Required fields
    text: string;                    // Message content
    
    // Optional targeting
    channel?: string;                // Target channel (#general, @user)
    
    // Optional formatting
    username?: string;               // Display name for message
    icon_emoji?: string;             // Emoji icon (:robot_face:)
    icon_url?: string;              // Avatar URL
    
    // Optional rich content
    attachments?: MessageAttachment[]; // Rich message attachments
    
    // Optional metadata
    parse?: 'full' | 'none';        // Text parsing mode
    link_names?: boolean;            // Convert @mentions to links
}
```

## 🔗 Integration Points

### **With Apps Framework**
- Integration creation and management through Apps
- Custom webhook processing via App scripts
- Event hooks for integration lifecycle

### **With Permission System**
- Role-based integration management
- Channel posting permissions for webhooks
- User access control for integration features

### **With Message System**
- Integration with message rendering pipeline
- Support for rich message formatting and attachments
- Message threading and reaction support

### **With Notification System**
- Integration event notifications
- Error alerting for failed webhooks
- Usage monitoring and reporting

This comprehensive integrations system provides powerful connectivity options for external services while maintaining security, performance, and ease of use for administrators and developers.