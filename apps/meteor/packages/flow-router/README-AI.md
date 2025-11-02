# Flow Router Package - Rocket.Chat Meteor Package

## Overview

The `flow-router` package is a sophisticated client-side routing solution designed specifically for Meteor applications. It provides a robust, reactive routing system that enables single-page application (SPA) navigation with advanced features like route groups, triggers, and subscription management.

## What This Package Does

### Primary Purpose
- **Client-Side Routing**: Handles navigation within single-page applications
- **Route Management**: Defines, organizes, and manages application routes
- **Subscription Control**: Manages data subscriptions for each route
- **Reactive Navigation**: Provides reactive route parameters and query strings
- **Trigger System**: Implements middleware-like functionality for routes

### Key Features
- **Nested Routes**: Support for hierarchical route structures
- **Route Groups**: Logical organization of related routes
- **Triggers**: Pre and post-route execution hooks
- **Subscription Management**: Automatic subscription handling per route
- **Reactive Parameters**: Real-time updates when route parameters change
- **Query String Support**: Full query parameter handling and parsing
- **Fast Render Integration**: Server-side rendering support

## How It Works

### Architecture Overview
```mermaid
graph TD
    A[Browser Navigation] --> B[Flow Router]
    B --> C[Route Matching]
    C --> D[Trigger Execution]
    D --> E[Subscription Management]
    E --> F[Action Execution]
    F --> G[UI Update]
    
    H[Route Definition] --> I[Router Registration]
    I --> J[Route Table]
    J --> C
    
    K[URL Change] --> L[History API]
    L --> B
    
    M[Route Groups] --> N[Logical Organization]
    N --> O[Shared Triggers]
    O --> P[Common Subscriptions]
```

### Core Components

#### 1. Router (`client/router.js`)
- **Route Management**: Handles route registration and matching
- **Navigation Control**: Manages browser history and URL changes
- **State Management**: Tracks current route and navigation state

#### 2. Route (`client/route.js`)
- **Route Definition**: Individual route configuration and behavior
- **Parameter Handling**: Manages route parameters and query strings
- **Lifecycle Management**: Handles route activation and deactivation

#### 3. Group (`client/group.js`)
- **Route Organization**: Groups related routes together
- **Shared Configuration**: Common settings for multiple routes
- **Hierarchical Structure**: Supports nested route groups

#### 4. Triggers (`client/triggers.js`)
- **Middleware System**: Pre and post-route execution hooks
- **Filtering**: Route-specific trigger application
- **Execution Control**: Manages trigger execution order

## Detailed Flow

### 1. Route Registration Flow
```mermaid
sequenceDiagram
    participant App as Application
    participant Router as Flow Router
    participant Route as Route Object
    participant Group as Route Group
    
    App->>Router: Define route
    Router->>Group: Check group membership
    Group->>Router: Return group config
    Router->>Route: Create route instance
    Route->>Router: Register with router
    Router->>Router: Add to route table
```

### 2. Navigation Flow
```mermaid
sequenceDiagram
    participant User as User Action
    participant Router as Flow Router
    participant Triggers as Route Triggers
    participant Subs as Subscriptions
    participant Action as Route Action
    participant UI as User Interface
    
    User->>Router: Navigate to route
    Router->>Triggers: Execute enter triggers
    Triggers->>Router: Trigger complete
    Router->>Subs: Start subscriptions
    Subs->>Router: Subscriptions ready
    Router->>Action: Execute route action
    Action->>UI: Update interface
    Router->>Triggers: Execute exit triggers
```

### 3. Route Lifecycle
```mermaid
graph LR
    A[Route Request] --> B[URL Parsing]
    B --> C[Route Matching]
    C --> D[Trigger Execution]
    D --> E[Subscription Start]
    E --> F[Action Execution]
    F --> G[Route Active]
    G --> H[Route Change]
    H --> I[Cleanup]
    I --> J[New Route]
```

## Core Implementation

### Router Initialization
```javascript
// Main router constructor
Router = function () {
    var self = this;
    
    // Initialize core properties
    this.globals = [];                    // Global route settings
    this.subscriptions = Function.prototype; // Default subscription handler
    
    // Build reactive tracker for route changes
    this._tracker = this._buildTracker();
    this._current = {};                   // Current route information
    
    // Track path changes for reactivity
    this._onEveryPath = new Tracker.Dependency();
    
    // Global route instance for fallback handling
    this._globalRoute = new Route(this);
    
    // Route execution callbacks
    this._onRouteCallbacks = [];
    
    // Control initialization timing
    this._askedToWait = false;            // Manual initialization control
    this._initialized = false;            // Initialization status
    
    // Trigger management
    this._triggersEnter = [];             // Enter triggers
    this._triggersExit = [];              // Exit triggers
    
    // Route storage and mapping
    this._routes = [];                    // Array of all routes
    this._routesMap = {};                 // Route lookup map
    
    // Update callback system
    this._updateCallbacks();
    
    // 404 handling
    this.notFound = this.notfound = null;
    
    // Safety mechanism for subscription reruns
    this.safeToRun = 0;
    
    // Base path from ROOT_URL environment variable
    this._basePath = __meteor_runtime_config__.ROOT_URL_PATH_PREFIX || '';
    
    // Route chain for redirect handling
    this._oldRouteChain = [];
    
    // Environment variables for route behavior
    this.env = {
        replaceState: new Meteor.EnvironmentVariable(),
        reload: new Meteor.EnvironmentVariable(),
        trailingSlash: new Meteor.EnvironmentVariable(),
    };
    
    // Initialize trigger API
    this._initTriggersAPI();
};
```

### Route Definition and Registration
```javascript
// Route registration method
Router.prototype.route = function (pathDef, options, group) {
    // Validate path starts with forward slash
    if (!/^\/.*/.test(pathDef)) {
        var message = "route's path must start with '/'";
        throw new Error(message);
    }
    
    options = options || {};
    var self = this;
    
    // Create new route instance
    var route = new Route(this, pathDef, options, group);
    
    // Define action handler for route activation
    route._actionHandle = function (context, next) {
        var oldRoute = self._current.route;
        
        // Track route history for redirect handling
        self._oldRouteChain.push(oldRoute);
        
        // Parse query parameters from URL
        var queryParams = self._qs.parse(context.querystring);
        
        // Fix prototype issues with query params
        // Meteor's check doesn't work with Object.create(null)
        queryParams = JSON.parse(JSON.stringify(queryParams));
        
        // Update current route state
        self._current = {
            path: context.path,           // Current URL path
            context: context,             // Full context object
            params: context.params,       // Route parameters
            queryParams: queryParams,     // Query string parameters
            route: route,                 // Current route object
            oldRoute: oldRoute,           // Previous route
        };
        
        // Execute route action with current context
        route.callAction(self._current);
    };
    
    // Register route with router
    this._routes.push(route);
    this._routesMap[route.name] = route;
    
    return route;
};
```

### Route Object Implementation
```javascript
// Route constructor
Route = function (router, pathDef, options, group) {
    options = options || {};
    
    // Store route configuration
    this.options = options;
    this.pathDef = pathDef;
    this.path = pathDef;  // Legacy support
    
    // Set route name if provided
    if (options.name) {
        this.name = options.name;
    }
    
    // Store route handlers
    this._action = options.action || Function.prototype;           // Main route action
    this._subscriptions = options.subscriptions || Function.prototype; // Data subscriptions
    this._triggersEnter = options.triggersEnter || [];             // Enter triggers
    this._triggersExit = options.triggersExit || [];               // Exit triggers
    
    // Subscription management
    this._subsMap = {};                   // Named subscriptions
    this._router = router;                // Reference to parent router
    
    // Reactive data sources
    this._params = new ReactiveDict();    // Route parameters
    this._queryParams = new ReactiveDict(); // Query parameters
    this._routeCloseDep = new Tracker.Dependency(); // Route lifecycle dependency
    
    // Path change tracking
    this._pathChangeDep = new Tracker.Dependency();
    
    // Group association
    this.group = group;
};

// Route action execution
Route.prototype.callAction = function (current) {
    var self = this;
    
    // Execute the route action with current context
    self._action(current.params, current.queryParams);
};

// Subscription management
Route.prototype.callSubscriptions = function (current) {
    // Clear previous subscriptions
    this.clearSubscriptions();
    
    // Call group subscriptions if applicable
    if (this.group) {
        this.group.callSubscriptions(current);
    }
    
    // Execute route-specific subscriptions
    this._subscriptions(current.params, current.queryParams);
};
```

### Trigger System Implementation
```javascript
// Trigger utility functions
Triggers = {};

// Apply filters to triggers
Triggers.applyFilters = function (triggers, filter) {
    // Ensure triggers is an array
    if (!(triggers instanceof Array)) {
        triggers = [triggers];
    }
    
    if (!filter) {
        return triggers;
    }
    
    // Validate filter configuration
    if (filter.only && filter.except) {
        throw new Error("Triggers don't support only and except filters at once");
    }
    
    if (filter.only && !(filter.only instanceof Array)) {
        throw new Error('only filters needs to be an array');
    }
    
    if (filter.except && !(filter.except instanceof Array)) {
        throw new Error('except filters needs to be an array');
    }
    
    // Apply appropriate filter
    if (filter.only) {
        return Triggers.createRouteBoundTriggers(triggers, filter.only);
    }
    
    if (filter.except) {
        return Triggers.createRouteBoundTriggers(triggers, filter.except, true);
    }
    
    throw new Error('Provided a filter but not supported');
};

// Create route-bound triggers
Triggers.createRouteBoundTriggers = function (triggers, names, negate) {
    var namesMap = {};
    
    // Create lookup map for route names
    _.each(names, function (name) {
        namesMap[name] = true;
    });
    
    // Create filtered trigger functions
    var filteredTriggers = _.map(triggers, function (originalTrigger) {
        var modifiedTrigger = function (context, next) {
            var routeName = context.route.name;
            var matched = namesMap[routeName] ? 1 : -1;
            matched = negate ? matched * -1 : matched;
            
            // Only execute trigger if route matches filter
            if (matched === 1) {
                originalTrigger(context, next);
            }
        };
        return modifiedTrigger;
    });
    
    return filteredTriggers;
};

// Execute triggers with proper error handling
Triggers.runTriggers = function (triggers, context, redirectFn, after) {
    var abort = false;
    var inCurrentLoop = true;
    var alreadyRedirected = false;
    
    // Execute each trigger in sequence
    for (var lc = 0; lc < triggers.length; lc++) {
        var trigger = triggers[lc];
        trigger(context, doRedirect, doStop);
        
        if (abort) {
            return;
        }
    }
    
    // Mark completion of current event loop
    inCurrentLoop = false;
    
    // Execute after callback
    after();
    
    // Redirect function for triggers
    function doRedirect(url, params, queryParams) {
        if (alreadyRedirected) {
            throw new Error('already redirected');
        }
        
        if (!inCurrentLoop) {
            throw new Error('redirect needs to be done in sync');
        }
        
        if (!url) {
            throw new Error('redirect url is required');
        }
        
        alreadyRedirected = true;
        abort = true;
        redirectFn(url, params, queryParams);
    }
    
    // Stop function for triggers
    function doStop() {
        abort = true;
    }
};
```

## Usage Examples

### 1. Basic Route Definition
```javascript
// Define a simple route
FlowRouter.route('/dashboard', {
    name: 'dashboard',
    
    // Route action - executed when route is accessed
    action: function (params, queryParams) {
        // Render dashboard component
        BlazeLayout.render('mainLayout', {
            content: 'dashboard'
        });
    },
    
    // Data subscriptions for this route
    subscriptions: function (params, queryParams) {
        // Subscribe to user data
        this.register('userData', Meteor.subscribe('user.profile'));
        
        // Subscribe to dashboard data
        this.register('dashboardData', Meteor.subscribe('dashboard.items'));
    }
});
```

### 2. Route with Parameters
```javascript
// Route with dynamic parameters
FlowRouter.route('/user/:userId', {
    name: 'userProfile',
    
    action: function (params, queryParams) {
        // Access route parameters
        var userId = params.userId;
        
        // Access query parameters
        var tab = queryParams.tab || 'profile';
        
        // Render user profile with parameters
        BlazeLayout.render('mainLayout', {
            content: 'userProfile',
            data: {
                userId: userId,
                activeTab: tab
            }
        });
    },
    
    subscriptions: function (params, queryParams) {
        // Subscribe to user data based on route parameter
        this.register('userProfile', Meteor.subscribe('user.profile', params.userId));
        
        // Subscribe to user posts if posts tab is active
        if (queryParams.tab === 'posts') {
            this.register('userPosts', Meteor.subscribe('user.posts', params.userId));
        }
    }
});
```

### 3. Route Groups
```javascript
// Create a route group for admin functionality
var adminGroup = FlowRouter.group({
    prefix: '/admin',
    name: 'admin',
    
    // Common triggers for all admin routes
    triggersEnter: [
        function (context, redirect) {
            // Check if user is admin
            if (!Meteor.user() || !Meteor.user().isAdmin) {
                redirect('/login');
            }
        }
    ],
    
    // Common subscriptions for admin routes
    subscriptions: function (params, queryParams) {
        this.register('adminData', Meteor.subscribe('admin.data'));
    }
});

// Admin routes inherit group configuration
adminGroup.route('/users', {
    name: 'adminUsers',
    action: function (params, queryParams) {
        BlazeLayout.render('adminLayout', {
            content: 'adminUsers'
        });
    }
});

adminGroup.route('/settings', {
    name: 'adminSettings',
    action: function (params, queryParams) {
        BlazeLayout.render('adminLayout', {
            content: 'adminSettings'
        });
    }
});
```

### 4. Advanced Triggers
```javascript
// Global triggers that run for all routes
FlowRouter.triggers.enter([
    function (context, redirect) {
        // Check authentication
        if (!Meteor.user() && context.route.name !== 'login') {
            redirect('/login');
        }
    },
    
    function (context, redirect) {
        // Check user permissions
        if (Meteor.user() && !context.route.public) {
            var user = Meteor.user();
            if (!user.hasPermission(context.route.name)) {
                redirect('/unauthorized');
            }
        }
    }
]);

// Route-specific triggers
FlowRouter.route('/premium', {
    name: 'premium',
    public: false,  // Custom property for permission checking
    
    triggersEnter: [
        function (context, redirect) {
            // Check premium subscription
            if (!Meteor.user().hasPremiumSubscription) {
                redirect('/upgrade');
            }
        }
    ],
    
    action: function (params, queryParams) {
        BlazeLayout.render('mainLayout', {
            content: 'premium'
        });
    }
});
```

### 5. Navigation and URL Generation
```javascript
// Navigate to a route
FlowRouter.go('/dashboard');

// Navigate with parameters
FlowRouter.go('/user/123?tab=posts');

// Generate URLs for routes
var userUrl = FlowRouter.path('userProfile', { userId: '123' });
var userUrlWithTab = FlowRouter.path('userProfile', { userId: '123' }, { tab: 'posts' });

// Check current route
if (FlowRouter.getRouteName() === 'dashboard') {
    console.log('Currently on dashboard');
}

// Get current parameters
var currentParams = FlowRouter.current().params;
var currentQueryParams = FlowRouter.current().queryParams;

// Watch for route changes
Tracker.autorun(function () {
    var routeName = FlowRouter.getRouteName();
    var params = FlowRouter.current().params;
    
    console.log('Route changed to:', routeName, 'with params:', params);
});
```

## Configuration and Dependencies

### Package Dependencies
```javascript
// Package.js configuration
Package.onUse(function (api) {
    // Core Meteor packages
    api.use('underscore');           // Utility functions
    api.use('tracker');              // Reactivity system
    api.use('reactive-dict');        // Reactive dictionaries
    api.use('reactive-var');         // Reactive variables
    api.use('ejson');                // Extended JSON
    api.use('modules');              // ES6 modules support
    
    // Optional fast-render integration
    api.use('meteorhacks:fast-render@2.14.0', ['client', 'server'], { weak: true });
    
    // Client-side files
    api.addFiles('client/modules.js', 'client');
    api.addFiles('client/triggers.js', 'client');
    api.addFiles('client/router.js', 'client');
    api.addFiles('client/group.js', 'client');
    api.addFiles('client/route.js', 'client');
    api.addFiles('client/_init.js', 'client');
    
    // Server-side files
    api.addFiles('server/router.js', 'server');
    api.addFiles('server/group.js', 'server');
    api.addFiles('server/route.js', 'server');
    api.addFiles('server/_init.js', 'server');
    
    // Fast-render plugin
    api.addFiles('server/plugins/fast_render.js', 'server');
    
    // Shared files
    api.addFiles('lib/router.js', ['client', 'server']);
    
    // Export FlowRouter globally
    api.export('FlowRouter');
});
```

### NPM Dependencies
```javascript
// Custom page.js fork for IE9 support
Npm.depends({
    // Forked page.js with IE9 compatibility
    page: 'https://github.com/kadirahq/page.js/archive/34ddf45ea8e4c37269ce3df456b44fc0efc595c6.tar.gz',
    
    // Query string parsing
    qs: '5.2.0',
});
```

## Advanced Features

### 1. Custom URL Parameters
```javascript
// Route with custom parameter validation
FlowRouter.route('/product/:productId/:slug', {
    name: 'product',
    
    // Custom parameter validation
    action: function (params, queryParams) {
        // Validate product ID format
        if (!/^[a-zA-Z0-9]{24}$/.test(params.productId)) {
            FlowRouter.go('/not-found');
            return;
        }
        
        // Validate slug format
        if (!/^[a-z0-9-]+$/.test(params.slug)) {
            FlowRouter.go('/not-found');
            return;
        }
        
        // Render product page
        BlazeLayout.render('mainLayout', {
            content: 'product',
            data: {
                productId: params.productId,
                slug: params.slug
            }
        });
    }
});
```

### 2. Query Parameter Handling
```javascript
// Route with complex query parameter handling
FlowRouter.route('/search', {
    name: 'search',
    
    action: function (params, queryParams) {
        // Parse and validate query parameters
        var searchTerm = queryParams.q || '';
        var category = queryParams.category || 'all';
        var sortBy = queryParams.sort || 'relevance';
        var page = parseInt(queryParams.page) || 1;
        
        // Validate parameters
        if (searchTerm.length < 2) {
            FlowRouter.go('/search', {}, { q: '', error: 'short-query' });
            return;
        }
        
        // Render search results
        BlazeLayout.render('mainLayout', {
            content: 'searchResults',
            data: {
                searchTerm: searchTerm,
                category: category,
                sortBy: sortBy,
                page: page
            }
        });
    },
    
    subscriptions: function (params, queryParams) {
        var searchTerm = queryParams.q || '';
        var category = queryParams.category || 'all';
        var sortBy = queryParams.sort || 'relevance';
        var page = parseInt(queryParams.page) || 1;
        
        // Subscribe to search results
        this.register('searchResults', Meteor.subscribe('search.results', {
            term: searchTerm,
            category: category,
            sortBy: sortBy,
            page: page
        }));
    }
});
```

### 3. Route Middleware
```javascript
// Custom middleware for route protection
var requireAuth = function (context, redirect) {
    if (!Meteor.user()) {
        redirect('/login');
    }
};

var requireRole = function (role) {
    return function (context, redirect) {
        if (!Meteor.user() || !Meteor.user().hasRole(role)) {
            redirect('/unauthorized');
        }
    };
};

var requireSubscription = function (context, redirect) {
    if (!Meteor.user() || !Meteor.user().subscription.active) {
        redirect('/upgrade');
    }
};

// Apply middleware to routes
FlowRouter.route('/profile', {
    name: 'profile',
    triggersEnter: [requireAuth],
    action: function (params, queryParams) {
        BlazeLayout.render('mainLayout', { content: 'profile' });
    }
});

FlowRouter.route('/admin', {
    name: 'admin',
    triggersEnter: [requireAuth, requireRole('admin')],
    action: function (params, queryParams) {
        BlazeLayout.render('adminLayout', { content: 'admin' });
    }
});

FlowRouter.route('/premium', {
    name: 'premium',
    triggersEnter: [requireAuth, requireSubscription],
    action: function (params, queryParams) {
        BlazeLayout.render('mainLayout', { content: 'premium' });
    }
});
```

## Performance Considerations

### 1. Subscription Management
```javascript
// Efficient subscription handling
FlowRouter.route('/dashboard', {
    name: 'dashboard',
    
    subscriptions: function (params, queryParams) {
        // Use named subscriptions for better management
        this.register('userProfile', Meteor.subscribe('user.profile'));
        
        // Conditional subscriptions based on route state
        if (params.tab === 'analytics') {
            this.register('analytics', Meteor.subscribe('analytics.data'));
        }
        
        // Limit subscription data
        this.register('recentActivity', Meteor.subscribe('activity.recent', 10));
    }
});
```

### 2. Route Caching
```javascript
// Implement route result caching
var routeCache = new Map();

FlowRouter.route('/expensive', {
    name: 'expensive',
    
    action: function (params, queryParams) {
        var cacheKey = JSON.stringify({ params, queryParams });
        
        // Check cache first
        if (routeCache.has(cacheKey)) {
            var cachedResult = routeCache.get(cacheKey);
            BlazeLayout.render('mainLayout', cachedResult);
            return;
        }
        
        // Perform expensive operation
        var result = performExpensiveOperation(params, queryParams);
        
        // Cache result
        routeCache.set(cacheKey, result);
        
        // Render with result
        BlazeLayout.render('mainLayout', result);
    }
});
```

## Testing and Debugging

### 1. Route Testing
```javascript
// Test route definitions
Tinytest.add('FlowRouter - Route Definition', function (test) {
    // Test route registration
    FlowRouter.route('/test', {
        name: 'testRoute',
        action: function () {}
    });
    
    test.equal(FlowRouter._routes.length, 1);
    test.equal(FlowRouter._routes[0].name, 'testRoute');
});

// Test route parameters
Tinytest.add('FlowRouter - Route Parameters', function (test) {
    var route = FlowRouter._routes[0];
    
    // Simulate route activation
    var context = {
        params: { id: '123' },
        queryParams: { tab: 'profile' }
    };
    
    route._actionHandle(context, function () {});
    
    test.equal(FlowRouter.current().params.id, '123');
    test.equal(FlowRouter.current().queryParams.tab, 'profile');
});
```

### 2. Debug Information
```javascript
// Enable debug logging
FlowRouter.route('/debug', {
    name: 'debug',
    
    action: function (params, queryParams) {
        console.log('Route activated:', this.name);
        console.log('Parameters:', params);
        console.log('Query params:', queryParams);
        console.log('Current route:', FlowRouter.current());
        
        BlazeLayout.render('mainLayout', { content: 'debug' });
    }
});

// Debug route matching
FlowRouter.route('/debug/:id', {
    name: 'debugWithId',
    
    action: function (params, queryParams) {
        console.log('Route matched:', this.pathDef);
        console.log('Parameter value:', params.id);
        console.log('Full context:', this);
        
        BlazeLayout.render('mainLayout', { content: 'debugWithId' });
    }
});
```

## Best Practices

### 1. Route Organization
```javascript
// Organize routes by feature
var authRoutes = FlowRouter.group({
    prefix: '/auth',
    name: 'auth'
});

var adminRoutes = FlowRouter.group({
    prefix: '/admin',
    name: 'admin',
    triggersEnter: [requireAuth, requireRole('admin')]
});

var apiRoutes = FlowRouter.group({
    prefix: '/api',
    name: 'api'
});

// Define routes within groups
authRoutes.route('/login', {
    name: 'login',
    action: function () { /* ... */ }
});

adminRoutes.route('/dashboard', {
    name: 'adminDashboard',
    action: function () { /* ... */ }
});
```

### 2. Error Handling
```javascript
// Global error handling
FlowRouter.triggers.enter([
    function (context, redirect) {
        try {
            // Route-specific logic
            if (context.route.name === 'admin' && !Meteor.user().isAdmin) {
                redirect('/unauthorized');
            }
        } catch (error) {
            console.error('Route error:', error);
            redirect('/error');
        }
    }
]);

// Route-specific error handling
FlowRouter.route('/risky', {
    name: 'risky',
    
    action: function (params, queryParams) {
        try {
            // Risky operation
            performRiskyOperation(params);
            
            BlazeLayout.render('mainLayout', { content: 'success' });
        } catch (error) {
            console.error('Operation failed:', error);
            FlowRouter.go('/error', {}, { message: error.message });
        }
    }
});
```

### 3. Performance Optimization
```javascript
// Lazy route loading
FlowRouter.route('/heavy', {
    name: 'heavy',
    
    action: function (params, queryParams) {
        // Load heavy component only when needed
        import('/imports/components/HeavyComponent.js').then((HeavyComponent) => {
            BlazeLayout.render('mainLayout', {
                content: 'heavy',
                data: { component: HeavyComponent }
            });
        });
    }
});

// Efficient subscription management
FlowRouter.route('/data', {
    name: 'data',
    
    subscriptions: function (params, queryParams) {
        // Use reactive variables for dynamic subscriptions
        var limit = new ReactiveVar(10);
        
        this.register('data', Meteor.subscribe('data.items', limit.get()));
        
        // Watch for limit changes
        this.autorun(function () {
            limit.set(queryParams.limit || 10);
        });
    }
});
```

## Troubleshooting

### Common Issues

#### 1. Route Not Matching
```javascript
// Check route definition
console.log('Available routes:', FlowRouter._routes.map(r => r.pathDef));

// Verify route registration
if (FlowRouter._routesMap['routeName']) {
    console.log('Route found:', FlowRouter._routesMap['routeName']);
} else {
    console.log('Route not found');
}
```

#### 2. Triggers Not Executing
```javascript
// Check trigger registration
console.log('Enter triggers:', FlowRouter._triggersEnter);
console.log('Exit triggers:', FlowRouter._triggersExit);

// Verify trigger execution order
FlowRouter.triggers.enter([
    function (context, redirect) {
        console.log('Trigger executing for:', context.route.name);
    }
]);
```

#### 3. Subscriptions Not Working
```javascript
// Check subscription registration
var route = FlowRouter.current().route;
console.log('Route subscriptions:', route._subsMap);

// Verify subscription readiness
this.autorun(function () {
    var ready = route.getSubscription('data').ready();
    console.log('Subscription ready:', ready);
});
```

## Future Enhancements

### Planned Features
- **TypeScript Support**: Full TypeScript integration
- **Modern Router API**: ES6+ router interface
- **Performance Monitoring**: Built-in performance metrics
- **Advanced Caching**: Intelligent route result caching

### Integration Improvements
- **React Router**: React-specific optimizations
- **Vue Router**: Vue.js integration support
- **Modern Build Tools**: Webpack/Vite integration
- **Service Worker**: Offline route handling

## Conclusion

The `flow-router` package provides a robust, feature-rich routing solution for Meteor applications. Its comprehensive feature set, including nested routes, triggers, and subscription management, makes it an excellent choice for complex single-page applications.

Understanding the package's architecture, routing flow, and advanced features is essential for developers building sophisticated Meteor applications with complex navigation requirements. The package's flexibility and performance characteristics make it suitable for both simple and complex routing scenarios. 