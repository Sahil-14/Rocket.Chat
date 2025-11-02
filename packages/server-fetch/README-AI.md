# @rocket.chat/server-fetch

## Overview

The `server-fetch` package is the **server-side fetch utilities foundation** for Rocket.Chat, providing a comprehensive HTTP client for server-side API communication with enhanced features. This package implements a sophisticated fetch wrapper with full TypeScript support, offering everything from proxy support to timeout handling while maintaining consistency with Rocket.Chat's server-side communication patterns and API integration capabilities.

## 🎯 **Purpose & Role**

### **1. Server-Side HTTP Foundation**
- Provides enhanced fetch functionality for server-side API calls
- Implements proxy support and SSL certificate handling
- Offers type-safe HTTP client APIs with comprehensive options
- Enables rapid development of server-side API integrations

### **2. API Communication System**
- Delivers intuitive and accessible HTTP client interfaces
- Implements timeout handling and request cancellation
- Provides automatic content-type parsing and body serialization
- Ensures consistent API communication across all server components

### **3. HTTP Client Architecture**
- Modular fetch wrapper design for easy maintenance
- Comprehensive request/response handling and error management
- Proxy and SSL certificate support for enterprise environments
- Performance optimization for high-volume API communication

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Server Fetch   │◄──►│   External APIs │
│   Server        │    │   (HTTP Client)  │    │   & Services    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   HTTP Client Library │
                   │   • Request Handling  │
                   │   • Response Parsing  │
                   │   • Proxy Support     │
                   │   • SSL Management    │
                   │   • Timeout Control   │
                   │   • Content Parsing  │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **3+ Core Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Proxy Integration** for enterprise environments
- **SSL Certificate Handling** with self-signed support
- **Timeout Management** with request cancellation

## 🔧 **Core Components**

### **1. Server Fetch Function**
Main HTTP client function with enhanced features:

```typescript
import { serverFetch } from './index';
import type { ExtendedFetchOptions } from './types';

export function serverFetch(
  input: string, 
  options?: ExtendedFetchOptions, 
  allowSelfSignedCerts?: boolean
): Promise<Response> {
  // Get appropriate agent for the request
  const agent = getFetchAgent(input, allowSelfSignedCerts);
  
  // Setup timeout handling
  const { controller, timeoutId } = getTimeout(options?.timeout);
  
  // Parse URL parameters
  const params = new URLSearchParams(options?.params);
  const url = new URL(input);
  
  if (params.toString()) {
    params.forEach((value, key) => {
      if (value) {
        url.searchParams.append(key, value);
      }
    });
  }
  
  // Execute fetch with enhanced options
  return fetch(url.toString(), {
    signal: controller.signal,
    ...parseRequestOptions(options),
    ...(agent ? { agent } : {}),
  }).finally(() => {
    if (timeoutId) {
      clearTimeout(timeoutId);
    }
  });
}
```

### **2. Agent Management**
HTTP agent selection and configuration:

```typescript
import { HttpProxyAgent } from 'http-proxy-agent';
import { HttpsProxyAgent } from 'https-proxy-agent';
import { getProxyForUrl } from 'proxy-from-env';

function getFetchAgent<U extends string>(
  url: U,
  allowSelfSignedCerts?: boolean,
): http.Agent | https.Agent | null | HttpsProxyAgent<U> | HttpProxyAgent<U> {
  const isHttps = /^https/.test(url);
  
  // Check for proxy configuration
  const proxy = getProxyForUrl(url);
  if (proxy) {
    const AgentFn = isHttps ? HttpsProxyAgent : HttpProxyAgent;
    return new AgentFn(proxy);
  }
  
  // Handle self-signed certificates
  if (!allowSelfSignedCerts) {
    return null;
  }
  
  if (!isHttps) {
    return new http.Agent();
  }
  
  if (isHttps) {
    return new https.Agent({
      rejectUnauthorized: false,
    });
  }
  
  return null;
}
```

### **3. Timeout Management**
Request timeout handling with cancellation:

```typescript
import { AbortController } from 'abort-controller';

function getTimeout(timeout?: number) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout ?? 20000);
  
  return { controller, timeoutId };
}
```

### **4. Request Options Parser**
Enhanced request options parsing and serialization:

```typescript
import { parseRequestOptions } from './parsers';
import type { ExtendedFetchOptions, FetchOptions } from './types';

export function parseRequestOptions(options?: ExtendedFetchOptions): OriginalFetchOptions {
  if (!options) {
    return {};
  }
  
  const headers = (options.headers as { [k: string]: string }) ?? {};
  const contentTypeHeader = headers['Content-Type'] || headers['content-type'];
  
  return getParser(contentTypeHeader?.toLowerCase())(options);
}

// JSON Parser
const jsonParser = (options: ExtendedFetchOptions) => {
  if (!options) {
    return {};
  }
  
  try {
    if (typeof options.body === 'object' && !Buffer.isBuffer(options.body)) {
      options.body = JSON.stringify(options.body);
      options.headers = {
        ...options.headers,
        'Content-Type': 'application/json',
      };
    }
  } catch (e) {
    // Body is not JSON, do nothing
  }
  
  return options as FetchOptions;
};

// URL Encoded Parser
const urlencodedParser = (options: ExtendedFetchOptions) => {
  return options as FetchOptions;
};

// Parser Selection
const getParser = (contentTypeHeader?: string): ((options: ExtendedFetchOptions) => FetchOptions) => {
  switch (contentTypeHeader) {
    case 'application/json':
      return jsonParser;
    case 'application/x-www-form-urlencoded':
      return urlencodedParser;
    default:
      return jsonParser;
  }
};
```

### **5. Enhanced Fetch Options**
Extended fetch options with additional features:

```typescript
import type { BodyInit } from 'node-fetch';

export type OriginalFetchOptions = Parameters<typeof fetch>[1];
export type FetchOptions = NonNullable<Parameters<typeof fetch>[1]>;
export type FetchOptionsWithoutBody = Omit<FetchOptions, 'body'>;

export type ExtendedFetchOptions = FetchOptionsWithoutBody & {
  compress?: boolean;
  follow?: number;
  size?: number;
  timeout?: number;
  params?: Record<string, any>;
  body?: BodyInit | Record<string, any>;
};
```

## 📋 **Component Categories**

### **1. Core HTTP Components**
- **serverFetch**: Main HTTP client function
- **getFetchAgent**: Agent selection and configuration
- **getTimeout**: Timeout management with cancellation

### **2. Request Processing Components**
- **parseRequestOptions**: Request options parsing
- **jsonParser**: JSON body serialization
- **urlencodedParser**: URL encoded body handling

### **3. Type Components**
- **ExtendedFetchOptions**: Enhanced fetch options
- **OriginalFetchOptions**: Standard fetch options
- **FetchOptions**: Non-nullable fetch options

## 💡 **Usage Examples**

### **1. Basic API Call**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';

const fetchUserData = async (userId: string) => {
  try {
    const response = await serverFetch(`https://api.example.com/users/${userId}`, {
      method: 'GET',
      headers: {
        'Authorization': 'Bearer token123',
        'Content-Type': 'application/json',
      },
      timeout: 5000,
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Failed to fetch user data:', error);
    throw error;
  }
};
```

### **2. POST Request with JSON Body**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';

const createUser = async (userData: any) => {
  try {
    const response = await serverFetch('https://api.example.com/users', {
      method: 'POST',
      headers: {
        'Authorization': 'Bearer token123',
      },
      body: {
        name: userData.name,
        email: userData.email,
        role: userData.role,
      },
      timeout: 10000,
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Failed to create user:', error);
    throw error;
  }
};
```

### **3. Request with URL Parameters**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';

const searchUsers = async (query: string, page: number = 1) => {
  try {
    const response = await serverFetch('https://api.example.com/users/search', {
      method: 'GET',
      headers: {
        'Authorization': 'Bearer token123',
      },
      params: {
        q: query,
        page: page.toString(),
        limit: '20',
      },
      timeout: 5000,
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Failed to search users:', error);
    throw error;
  }
};
```

### **4. Request with Proxy Support**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';

const fetchWithProxy = async (url: string) => {
  try {
    // Proxy will be automatically detected from environment variables
    // HTTP_PROXY, HTTPS_PROXY, NO_PROXY
    const response = await serverFetch(url, {
      method: 'GET',
      headers: {
        'User-Agent': 'Rocket.Chat-Server/1.0',
      },
      timeout: 10000,
    });
    
    return await response.json();
  } catch (error) {
    console.error('Failed to fetch with proxy:', error);
    throw error;
  }
};
```

### **5. Request with Self-Signed Certificates**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';

const fetchFromInternalAPI = async (url: string) => {
  try {
    // Allow self-signed certificates for internal APIs
    const response = await serverFetch(url, {
      method: 'GET',
      headers: {
        'Authorization': 'Bearer internal-token',
      },
      timeout: 5000,
    }, true); // allowSelfSignedCerts = true
    
    return await response.json();
  } catch (error) {
    console.error('Failed to fetch from internal API:', error);
    throw error;
  }
};
```

### **6. File Upload**
```typescript
import { serverFetch } from '@rocket.chat/server-fetch';
import { readFileSync } from 'fs';

const uploadFile = async (filePath: string, fileName: string) => {
  try {
    const fileBuffer = readFileSync(filePath);
    
    const response = await serverFetch('https://api.example.com/upload', {
      method: 'POST',
      headers: {
        'Authorization': 'Bearer token123',
        'Content-Type': 'application/octet-stream',
      },
      body: fileBuffer,
      timeout: 30000,
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Failed to upload file:', error);
    throw error;
  }
};
```

## 🔗 **Server Fetch Integration Patterns**

### **1. API Client Integration**
```typescript
// Integrating server fetch with API client
class APIClient {
  private baseURL: string;
  private token: string;
  
  constructor(baseURL: string, token: string) {
    this.baseURL = baseURL;
    this.token = token;
  }
  
  private async request(endpoint: string, options: ExtendedFetchOptions = {}) {
    const url = `${this.baseURL}${endpoint}`;
    
    const response = await serverFetch(url, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
        ...options.headers,
      },
      timeout: 10000,
      ...options,
    });
    
    if (!response.ok) {
      throw new Error(`API request failed: ${response.status} ${response.statusText}`);
    }
    
    return response;
  }
  
  async get(endpoint: string) {
    const response = await this.request(endpoint, { method: 'GET' });
    return response.json();
  }
  
  async post(endpoint: string, data: any) {
    const response = await this.request(endpoint, {
      method: 'POST',
      body: data,
    });
    return response.json();
  }
}
```

### **2. Error Handling Integration**
```typescript
// Integrating error handling with server fetch
const useServerFetchWithRetry = () => {
  const fetchWithRetry = useCallback(async (
    url: string, 
    options: ExtendedFetchOptions = {}, 
    maxRetries = 3
  ) => {
    let lastError: Error;
    
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        const response = await serverFetch(url, options);
        
        if (!response.ok) {
          throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        return response;
      } catch (error) {
        lastError = error as Error;
        
        if (attempt === maxRetries) {
          throw lastError;
        }
        
        // Exponential backoff
        await new Promise(resolve => setTimeout(resolve, Math.pow(2, attempt) * 1000));
      }
    }
  }, []);
  
  return { fetchWithRetry };
};
```

### **3. Monitoring Integration**
```typescript
// Integrating server fetch with monitoring
const useServerFetchWithMonitoring = () => {
  const fetchWithMonitoring = useCallback(async (
    url: string, 
    options: ExtendedFetchOptions = {}
  ) => {
    const startTime = Date.now();
    
    try {
      const response = await serverFetch(url, options);
      
      // Log successful request
      console.log(`Request to ${url} completed in ${Date.now() - startTime}ms`);
      
      return response;
    } catch (error) {
      // Log failed request
      console.error(`Request to ${url} failed after ${Date.now() - startTime}ms:`, error);
      throw error;
    }
  }, []);
  
  return { fetchWithMonitoring };
};
```

## 📁 **File Structure**

```
src/
├── index.ts              # Main server fetch function
├── parsers.ts            # Request options parsing
├── types.ts              # Type definitions
└── utils/                # Utility functions
```

## 🔄 **Component Lifecycle**

### **1. Request Initialization**
- URL parsing and parameter handling
- Agent selection and configuration
- Timeout setup and cancellation
- Request options parsing

### **2. Request Execution**
- HTTP request execution with fetch
- Proxy handling and SSL management
- Response processing and error handling
- Timeout management and cleanup

### **3. Response Processing**
- Response status validation
- Content-type parsing and body handling
- Error propagation and cleanup
- Resource disposal

### **4. Cleanup and Disposal**
- Timeout cleanup and cancellation
- Agent cleanup and resource disposal
- Memory management and cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Server-Side HTTP Excellence**
- Reliable HTTP client for server-side API calls
- Comprehensive proxy and SSL support
- Robust timeout and error handling
- Enterprise-ready HTTP communication

### **2. Development Efficiency**
- Reusable HTTP client components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive request/response handling

### **3. Maintainability**
- Modular HTTP client architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized HTTP communication
- Efficient timeout and cancellation handling
- Minimal memory footprint with proper cleanup

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. API Integration**
- Integration with external APIs and services
- Consistent HTTP communication patterns
- Error handling and retry logic

### **2. Proxy Integration**
- Enterprise proxy support
- SSL certificate handling
- Environment-based configuration

### **3. Monitoring Integration**
- Request/response monitoring
- Performance tracking and metrics
- Error logging and alerting

### **4. Performance Integration**
- Efficient HTTP communication
- Timeout optimization
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **node-fetch**: HTTP client for Node.js
- **http-proxy-agent**: HTTP proxy support
- **https-proxy-agent**: HTTPS proxy support
- **proxy-from-env**: Environment-based proxy detection
- **abort-controller**: Request cancellation support

### **Development Dependencies**
- **typescript**: TypeScript support
- **eslint**: Code linting

## 🚀 **Development Philosophy**

### **1. HTTP-First Architecture**
- Modular HTTP client design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive request/response handling

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Reliability**
- Robust error handling and retry logic
- Comprehensive timeout and cancellation support
- Enterprise proxy and SSL support

### **4. Performance Optimization**
- Efficient HTTP communication
- Minimal memory usage with proper cleanup
- Optimized timeout and cancellation handling

### **5. Enterprise Excellence**
- Comprehensive proxy support
- SSL certificate handling
- Environment-based configuration
- Security-focused design

The `server-fetch` package serves as the foundation for all server-side HTTP communication in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and reliable HTTP client components that enable rapid development of server-side API integrations with enterprise-grade features like proxy support and SSL certificate handling. 