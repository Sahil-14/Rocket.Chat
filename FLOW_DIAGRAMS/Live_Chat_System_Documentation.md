# Live Chat System Documentation

## Overview

Rocket.Chat's Live Chat system provides a comprehensive customer support solution that transforms any website into a powerful customer service platform. The system consists of two main components:

1. **`livechat/`** - Core live chat functionality and embeddable widget
2. **`livechat-enterprise/`** - Advanced enterprise features for large-scale operations

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Live Chat Ecosystem                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐ │
│  │   Customer      │◄──►│   Live Chat      │◄──►│   Rocket.Chat   │ │
│  │   Website       │    │     Widget       │    │     Server      │ │
│  │   (Embeds)      │    │   (Interface)    │    │   (Backend)     │ │
│  └─────────────────┘    └──────────────────┘    └─────────────────┘ │
│           │                       │                       │         │
│           ▼                       ▼                       ▼         │
│  ┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐ │
│  │ • Page Tracking │    │ • Chat Interface │    │ • Agent Dashboard│ │
│  │ • Visitor Info  │    │ • Message System │    │ • Queue Manager │ │
│  │ • Custom Fields │    │ • File Sharing   │    │ • Routing Engine│ │
│  │ • Event Hooks   │    │ • Offline Forms  │    │ • Analytics     │ │
│  └─────────────────┘    └──────────────────┘    └─────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 📁 Core Components

### 1. **livechat/** - Core Live Chat System

The foundation of customer support functionality, providing everything needed for basic to advanced chat operations.

#### **Key Features & Capabilities:**

**📞 Real-Time Communication**
- WebSocket-based instant messaging between customers and agents
- Message delivery confirmation and read receipts
- Typing indicators and presence status
- Auto-reconnection handling for network interruptions

**🎯 Intelligent Routing & Queue Management**
- Smart agent assignment based on availability and workload
- Department-based routing for specialized support
- Overflow handling when all agents are busy
- Priority-based queue management

**📱 Universal Widget System**
- Lightweight, embeddable JavaScript widget (9.2KB minified)
- Responsive design that works on desktop and mobile
- Customizable themes, colors, and positioning
- Cross-browser compatibility with graceful fallbacks

**📊 Visitor Tracking & Analytics**
- Automatic page visit tracking and user journey mapping
- Custom field capture for lead generation
- Conversion tracking and analytics integration
- Real-time visitor monitoring

#### **Core File Structure:**
```
livechat/
├── server/                    # Backend logic and APIs
│   ├── api/                  # REST API endpoints
│   ├── lib/                  # Core libraries and utilities
│   ├── methods/              # Meteor methods for real-time operations
│   └── hooks/                # Event hooks and callbacks
├── client/                   # Frontend components and logic
├── lib/                      # Shared utilities and types
└── imports/                  # Modular imports and dependencies
```

#### **Widget Implementation & Usage**

The live chat widget is designed for maximum simplicity while providing powerful functionality:

**Basic Implementation:**
```html
<!-- Include the widget script -->
<script src="https://your-server.com/livechat/rocketchat-livechat.min.js"></script>

<script>
// Initialize with minimal configuration
window.RocketChat.livechat.initialize({
  url: 'https://your-rocket-chat-server.com',
  department: 'support'  // Optional: route to specific department
});
</script>
```

**Advanced Configuration:**
```javascript
window.RocketChat.livechat.initialize({
  url: 'https://your-server.com',
  department: 'sales',
  theme: {
    color: '#04436A',           // Primary color
    position: 'right',          // Widget position
    background: '#ffffff'       // Background color
  },
  guestName: 'Valued Customer',
  guestEmail: 'customer@example.com',
  customFields: [
    { key: 'productInterest', value: 'Enterprise Plan' },
    { key: 'source', value: 'pricing-page' }
  ]
});
```

#### **Real-Time Event System**

The widget provides comprehensive event hooks for integration with analytics, CRM systems, and custom workflows:

```javascript
// Chat lifecycle events
window.RocketChat.livechat.onChatStarted((data) => {
  // Track chat initiation
  analytics.track('chat_started', {
    agent_id: data.agent.id,
    department: data.department,
    timestamp: new Date()
  });
});

window.RocketChat.livechat.onChatEnded((data) => {
  // Track chat completion and satisfaction
  analytics.track('chat_ended', {
    duration: data.duration,
    satisfaction: data.satisfaction,
    resolved: data.resolved
  });
});

// Agent interaction events
window.RocketChat.livechat.onAssignAgent((agent) => {
  // Display agent information to customer
  console.log(`Connected to ${agent.name} from ${agent.department}`);
});

window.RocketChat.livechat.onAgentStatusChange((status) => {
  // Handle agent availability changes
  if (status === 'away') {
    console.log('Your agent will respond shortly');
  }
});
```

#### **Advanced Widget Control**

The widget API provides programmatic control for dynamic user experiences:

```javascript
// Dynamic widget behavior
if (user.isPremiumCustomer) {
  window.RocketChat.livechat.setDepartment('premium-support');
  window.RocketChat.livechat.setGuestName(user.name);
  window.RocketChat.livechat.setCustomField('tier', 'premium', true);
}

// Conditional widget display
if (currentPage === '/pricing' && !user.hasStartedTrial) {
  window.RocketChat.livechat.showWidget();
  window.RocketChat.livechat.maximizeWidget(); // Auto-open for high-intent pages
}

// Integration with help systems
if (helpArticleViewed && !problemResolved) {
  setTimeout(() => {
    window.RocketChat.livechat.showWidget();
    // Pre-populate with context
    window.RocketChat.livechat.setCustomField('helpArticle', articleId);
  }, 30000); // Show after 30 seconds if still on page
}
```

### 2. **Agent Dashboard & Management**

The agent-facing interface provides comprehensive tools for managing customer conversations:

**🎛️ Agent Interface Features:**
- Multi-conversation management with tabbed interface
- Canned responses for common questions
- File and media sharing capabilities
- Chat transfer and escalation tools
- Real-time customer information and history

**📈 Performance Monitoring:**
- Response time tracking
- Customer satisfaction scores
- Chat resolution rates
- Agent workload distribution

**🔧 Configuration Options:**
- Business hours and availability settings
- Automatic message responses
- Offline form collection
- Custom field definitions

## 🏢 Enterprise Features (`livechat-enterprise/`)

### Advanced Routing & Queue Management

**🎯 Intelligent Load Balancing:**
- **Load Balancing:** Distributes chats evenly across available agents
- **Load Rotation:** Round-robin assignment for fair workload distribution
- **Skill-Based Routing:** Route chats based on agent expertise and certifications

**⚡ Priority-Based Queuing:**
- Customer tier-based prioritization (VIP, Premium, Standard)
- SLA-driven queue management
- Escalation rules for high-priority customers
- Queue position indicators for customers

### Service Level Agreements (SLA)

**📋 SLA Management:**
```javascript
// Enterprise SLA configuration
{
  name: "Premium Support SLA",
  description: "24/7 support with 5-minute response time",
  dueTimeInMinutes: 5,
  escalationRules: [
    { threshold: 3, action: "notify_supervisor" },
    { threshold: 8, action: "escalate_to_manager" }
  ]
}
```

**⏱️ Time Tracking & Compliance:**
- First response time measurement
- Resolution time tracking
- SLA breach notifications and escalations
- Automated reporting for compliance

### Business Units & Organizational Structure

**🏗️ Hierarchical Management:**
- **Units:** Organize agents by teams, departments, or locations
- **Monitors:** Supervisory roles with oversight capabilities
- **Multi-brand Support:** Separate chat experiences for different brands

**🔐 Advanced Permissions:**
```javascript
// Enterprise permission structure
const enterprisePermissions = {
  'manage-livechat-units': ['admin', 'livechat-manager'],
  'manage-livechat-monitors': ['admin', 'livechat-manager'],
  'manage-livechat-sla': ['admin', 'livechat-manager'],
  'view-livechat-reports': ['admin', 'livechat-manager', 'livechat-monitor'],
  'spy-voip-calls': ['admin', 'livechat-manager', 'livechat-monitor']
};
```

### Advanced Analytics & Reporting

**📊 Enterprise Reporting:**
- Real-time dashboard with KPI monitoring
- Historical trend analysis and forecasting
- Agent performance metrics and scorecards
- Customer satisfaction tracking and surveys

**📈 Business Intelligence:**
- Chat volume patterns and peak time analysis
- Conversion rate tracking from chat to sale
- Customer journey mapping across touchpoints
- ROI analysis for customer service operations

## 🔌 Integration Capabilities

### CRM Integration

**📞 Popular CRM Connectors:**
- Salesforce integration with lead creation
- HubSpot contact synchronization
- Zendesk ticket creation from chats
- Custom webhook integrations

```javascript
// CRM integration example
window.RocketChat.livechat.onChatStarted((data) => {
  // Create lead in CRM
  fetch('/api/crm/create-lead', {
    method: 'POST',
    body: JSON.stringify({
      email: data.visitor.email,
      name: data.visitor.name,
      source: 'livechat',
      conversation_id: data.room._id
    })
  });
});
```

### E-commerce Integration

**🛒 Shopping Cart Integration:**
- Product recommendation engine
- Abandoned cart recovery chats
- Order status inquiries
- Return and refund support

### Analytics & Marketing Tools

**📊 Third-Party Analytics:**
- Google Analytics event tracking
- Facebook Pixel integration
- Custom analytics platform connections
- Marketing automation triggers

## 🚀 Implementation Best Practices

### Performance Optimization

**⚡ Loading Strategy:**
- Lazy-load widget for non-critical pages
- Implement service worker for offline functionality
- Use CDN for widget script delivery
- Optimize for Core Web Vitals compliance

### User Experience Guidelines

**🎨 Design Principles:**
- Match widget styling to your brand
- Position widget for maximum visibility without obstruction
- Implement progressive disclosure of contact options
- Provide clear expectations for response times

### Security & Privacy

**🔒 Data Protection:**
- GDPR compliance with data processing consent
- Secure message transmission with encryption
- Customer data retention policies
- Privacy-first visitor tracking

## 📚 Common Use Cases & Examples

### E-commerce Support
```javascript
// Product-specific support routing
if (window.location.pathname.includes('/products/enterprise')) {
  window.RocketChat.livechat.setDepartment('enterprise-sales');
  window.RocketChat.livechat.setCustomField('product', 'enterprise');
}
```

### Lead Generation
```javascript
// High-intent page targeting
const highIntentPages = ['/pricing', '/demo', '/contact'];
if (highIntentPages.some(page => window.location.pathname.includes(page))) {
  window.RocketChat.livechat.initialize({
    url: 'https://chat.company.com',
    department: 'sales',
    theme: { color: '#FF6B35' }, // Sales team color
    guestName: getVisitorName(),
    customFields: [
      { key: 'intent', value: 'high' },
      { key: 'page', value: window.location.pathname }
    ]
  });
}
```

### Multi-language Support
```javascript
// Dynamic language detection
const userLanguage = navigator.language || 'en';
window.RocketChat.livechat.setLanguage(userLanguage);
window.RocketChat.livechat.setDepartment(`support-${userLanguage}`);
```

## 🔧 Configuration & Customization

### Theme Customization
```javascript
const customTheme = {
  color: '#2F74D0',              // Primary brand color
  fontColor: '#FFFFFF',          // Text color
  iconColor: '#FFFFFF',          // Icon color
  position: 'right',             // left or right
  background: '#2F74D0',         // Widget background
  hideWatermark: true,           // Remove Rocket.Chat branding (Enterprise)
  title: 'Chat with us!'         // Widget title
};
```

### Business Hours Configuration
```javascript
// Automatic business hours handling
const businessHours = {
  enabled: true,
  timezone: 'America/New_York',
  workdays: ['monday', 'tuesday', 'wednesday', 'thursday', 'friday'],
  workHours: { start: '09:00', end: '17:00' },
  offlineMessage: 'We\'re currently offline. Leave a message and we\'ll get back to you!'
};
```

## 📋 File References

**Core Implementation Files:**
- **Widget Core:** `packages/livechat/src/widget.ts` - Main widget functionality
- **Server API:** `apps/meteor/app/livechat/server/api/` - REST endpoints and configuration
- **Queue Manager:** `apps/meteor/app/livechat/server/lib/QueueManager.ts` - Chat routing logic
- **Enterprise Features:** `apps/meteor/ee/app/livechat-enterprise/server/` - Advanced functionality

**Configuration Files:**
- **Settings:** `apps/meteor/app/livechat/server/lib/settings.ts` - Core settings management
- **Permissions:** `apps/meteor/ee/app/livechat-enterprise/server/permissions.ts` - Enterprise permissions
- **Widget Demo:** `packages/livechat/widget-demo.html` - Implementation example

This comprehensive documentation covers the essential aspects of Rocket.Chat's Live Chat system, providing both technical implementation details and business context for effective deployment and customization.