# Global Search Functionality Documentation

## Overview

The **Global Search System** in Rocket.Chat provides comprehensive **real-time search capabilities** across messages, rooms, and users. This system utilizes a **provider-based architecture** that allows for different search implementations (MongoDB text search, external search engines like Elasticsearch) while maintaining a consistent API interface for the client.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Global Search Architecture                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  Search Input   │───►│  Search Service │───►│  Search         │     │
│  │  (User Query)   │    │  Orchestration  │    │  Provider       │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Query Parsing │    │ • Provider      │    │ • MongoDB       │     │
│  │ • Autocomplete  │    │   Management    │    │   Text Search   │     │
│  │ • Suggestions   │    │ • Validation    │    │ • Regex Search  │     │
│  │ • Filters       │    │ • Permission    │    │ • Index Queries │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   Result Processing     │                         │
│                    │ • Permission Filtering  │                         │
│                    │ • Result Ranking        │                         │
│                    │ • Pagination            │                         │
│                    │ • Response Formatting   │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
search/
└── server/                        # Server-side search engine
    ├── provider/                  # Search provider implementations
    │   └── DefaultProvider.ts     # MongoDB-based search provider
    ├── service/                   # Core search services
    │   ├── SearchProviderService.ts      # Provider management
    │   ├── SearchResultValidationService.ts  # Result validation
    │   └── index.ts               # Service exports
    ├── model/                     # Data models and interfaces
    │   ├── SearchProvider.ts      # Abstract search provider
    │   ├── ISearchResult.ts       # Search result types
    │   └── Settings.ts            # Provider settings
    ├── events/                    # Search-related events
    ├── logger/                    # Search logging
    │   └── logger.ts             # Search-specific logger
    ├── methods.ts                 # Meteor search methods
    ├── startup.ts                 # Search system initialization
    └── index.ts                   # Main entry point
```

## 🎯 Core Functionality

### 1. **Search Provider Architecture**

The search system uses an **extensible provider pattern** that allows different search implementations:

#### **Abstract Search Provider Base:**

```typescript
// Base class for all search providers
export abstract class SearchProvider<TPayload = any> {
    private _key: string;
    protected _settings: Settings;

    constructor(key: string) {
        if (!key.match(/^[A-Za-z0-9]+$/)) {
            throw new Error(`cannot instantiate provider: ${key} does not match key-pattern`);
        }

        SearchLogger.info(`create search provider ${key}`);
        this._key = key;
        this._settings = new Settings(key);
    }

    /* --- Provider Properties --- */
    get key() { return this._key; }
    get i18nLabel(): TranslationKey { return 'Default_provider'; }
    get i18nDescription(): TranslationKey { return 'Provider_description'; }
    get iconName(): string { return 'magnifier'; }
    get resultTemplate(): string { return 'DefaultSearchResultTemplate'; }
    get suggestionItemTemplate(): string { return 'DefaultSuggestionItemTemplate'; }
    get supportsSuggestions(): boolean { return false; }

    /* --- Abstract Methods --- */
    /**
     * Main search function that must be implemented by providers
     * @param userId - User performing the search
     * @param text - Search query text
     * @param context - Search context (room ID, user ID)
     * @param payload - Provider-specific search options
     * @param callback - Result callback function
     */
    public abstract search(
        userId: string,
        text: string,
        context: { uid?: IUser['_id']; rid: IRoom['_id'] },
        payload?: TPayload,
        callback?: (error: Error | null, result: IRawSearchResult) => void,
    ): Promise<void>;

    /**
     * Optional suggestion function for autocomplete
     */
    suggest(
        text: string,
        context: { uid?: IUser['_id']; rid: IRoom['_id'] },
        payload: TPayload,
        callback?: (error: Error | null, result: IMessageSearchSuggestion[]) => void,
    ) {
        callback?.(null, []);
    }

    /* --- Lifecycle Methods --- */
    /**
     * Initialize provider (called when provider becomes active)
     */
    async run(reason: 'startup' | 'update' | 'switch'): Promise<void> {
        SearchLogger.debug(`Starting provider '${this.key}' (reason: ${reason})`);
        // Default implementation - providers can override
    }

    /**
     * Cleanup provider (called when provider is deactivated)
     */
    stop(callback: () => void): void {
        SearchLogger.debug(`Stopping provider '${this.key}'`);
        callback();
    }
}
```

#### **Default MongoDB Provider Implementation:**

```typescript
// MongoDB-based search provider (default implementation)
export class DefaultProvider extends SearchProvider<{ searchAll?: boolean; limit?: number }> {
    constructor() {
        super('defaultProvider');
        
        // Register provider-specific settings
        this._settings.add('GlobalSearchEnabled', 'boolean', false, {
            i18nLabel: 'Global_Search',
            alert: 'This feature is currently in beta and could decrease the application performance',
        });
        
        this._settings.add('PageSize', 'int', 10, {
            i18nLabel: 'Search_Page_Size',
        });
    }

    get i18nLabel() { return 'Default_provider' as const; }
    get i18nDescription() { return 'You_can_search_using_RegExp_eg' as const; }

    /**
     * Performs search using MongoDB text search and regex capabilities
     */
    async search(
        userId: string,
        text: string,
        context: { uid?: IUser['_id']; rid: IRoom['_id'] },
        payload: { searchAll?: boolean; limit?: number } = {},
        callback?: (error: Error | null, result: IRawSearchResult) => void,
    ): Promise<void> {
        // Determine search scope (room-specific or global)
        const searchRoomId = payload.searchAll ? undefined : context.rid;
        
        // Get search limit from payload or settings
        const searchLimit = payload.limit || this._settings.get<number>('PageSize');

        try {
            // Use core messageSearch function with MongoDB queries
            const result = await messageSearch(userId, text, searchRoomId, searchLimit);
            
            if (callback && result !== false) {
                return callback(null, result);
            }
        } catch (error) {
            SearchLogger.error('Search failed:', error);
            if (callback) {
                return callback(error as Error, { message: { docs: [] } });
            }
        }
    }
}
```

### 2. **Core Message Search Implementation**

The heart of the search system is the `messageSearch` function that handles MongoDB queries:

#### **Advanced Message Search Function:**

```typescript
/**
 * Core message search function with comprehensive filtering and permissions
 */
export const messageSearch = async function (
    userId: string,
    text: string,
    rid?: string,        // Room ID for scoped search
    limit?: number,      // Result limit
    offset?: number,     // Pagination offset
): Promise<IRawSearchResult | false> {
    // Input validation
    check(text, String);
    check(rid, Match.Maybe(String));
    check(limit, Match.Optional(Number));
    check(offset, Match.Optional(Number));

    // Step 1: Room access validation
    if (rid) {
        // Verify user can access the specific room
        if (!(await canAccessRoomIdAsync(rid, userId))) {
            return false;
        }
    } else if (settings.get('Search.defaultProvider.GlobalSearchEnabled') !== true) {
        // Global search disabled - return empty results
        return { message: { docs: [] } };
    }

    // Step 2: Get user context for search
    const user = (await Meteor.userAsync()) as IUser | undefined;

    // Step 3: Parse and construct search query
    const { query, options } = parseMessageSearchQuery(text, {
        user,
        offset,
        limit,
        forceRegex: settings.get('Message_AlwaysSearchRegExp'),  // Force regex search
    });

    // Early return if no valid query constructed
    if (Object.keys(query).length === 0) {
        return { message: { docs: [] } };
    }

    // Step 4: Add message filtering constraints
    query.t = {
        $ne: 'rm',  // Exclude removed messages
    };
    query._hidden = {
        $ne: true,  // Exclude hidden messages
    };

    // Step 5: Determine search scope
    if (rid) {
        // Room-specific search
        query.rid = rid;
    } else {
        // Global search - limit to user's accessible rooms
        const userSubscriptions = user?._id 
            ? await Subscriptions.findByUserId(user._id).toArray()
            : [];
        
        query.rid = {
            $in: userSubscriptions.map((subscription: ISubscription) => subscription.rid)
        };
    }

    // Step 6: Execute search with optimized database query
    return {
        message: {
            docs: await Messages.find(query, {
                // Use read preference for better performance
                readPreference: readSecondaryPreferred(Messages.col.s.db),
                ...options,  // Include sorting, pagination, projection
            }).toArray(),
        },
    };
};
```

#### **Query Parser for Advanced Search:**

```typescript
/**
 * Parses search text into MongoDB query with advanced operators
 */
export const parseMessageSearchQuery = (
    text: string,
    options: {
        user?: IUser;
        offset?: number;
        limit?: number;
        forceRegex?: boolean;
    }
) => {
    const { user, offset = 0, limit = 50, forceRegex = false } = options;
    
    // Initialize query and options
    const query: any = {};
    const queryOptions: any = {
        sort: { ts: -1 },  // Most recent first
        skip: offset,
        limit: Math.min(limit, 100),  // Cap at 100 results
    };

    // Parse search text for special operators
    const searchText = text.trim();
    
    // Handle special search operators
    if (searchText.includes('from:')) {
        // User-specific search: "from:@username search terms"
        const fromMatch = searchText.match(/from:@?([^\s]+)/);
        if (fromMatch) {
            query['u.username'] = fromMatch[1];
            // Remove from: operator from search text
            text = searchText.replace(/from:@?[^\s]+\s*/, '').trim();
        }
    }

    if (searchText.includes('in:')) {
        // Room-specific search: "in:#channel search terms"
        const inMatch = searchText.match(/in:#?([^\s]+)/);
        if (inMatch) {
            query.roomName = inMatch[1];  // Will be resolved to rid later
            text = searchText.replace(/in:#?[^\s]+\s*/, '').trim();
        }
    }

    if (searchText.includes('before:') || searchText.includes('after:')) {
        // Date range search: "before:2024-01-01 after:2023-12-01 search terms"
        const beforeMatch = searchText.match(/before:(\d{4}-\d{2}-\d{2})/);
        const afterMatch = searchText.match(/after:(\d{4}-\d{2}-\d{2})/);
        
        if (beforeMatch || afterMatch) {
            query.ts = {};
            
            if (beforeMatch) {
                query.ts.$lt = new Date(beforeMatch[1]);
                text = text.replace(/before:\d{4}-\d{2}-\d{2}\s*/, '').trim();
            }
            
            if (afterMatch) {
                query.ts.$gt = new Date(afterMatch[1]);
                text = text.replace(/after:\d{4}-\d{2}-\d{2}\s*/, '').trim();
            }
        }
    }

    // Handle main search text
    if (text.length > 0) {
        if (forceRegex || text.startsWith('/') && text.endsWith('/')) {
            // Regex search
            const regexText = text.startsWith('/') && text.endsWith('/') 
                ? text.slice(1, -1) 
                : text;
            
            try {
                query.msg = { $regex: regexText, $options: 'i' };
            } catch (error) {
                // Invalid regex - fall back to text search
                query.$text = { $search: text };
            }
        } else {
            // Text search (if text index available) or regex fallback
            if (hasTextIndex()) {
                query.$text = { $search: text };
                queryOptions.sort = { score: { $meta: 'textScore' } };  // Relevance sorting
            } else {
                // Fallback to regex search
                query.msg = { $regex: escapeRegExp(text), $options: 'i' };
            }
        }
    }

    return { query, options: queryOptions };
};
```

### 3. **Search Provider Management**

#### **Provider Service for Dynamic Search Backend:**

```typescript
/**
 * Manages search providers and handles provider switching
 */
export class SearchProviderService {
    public providers: Record<string, SearchProvider> = {};
    public activeProvider?: SearchProvider;

    /**
     * Register a search provider during system startup
     */
    register(provider: SearchProvider) {
        this.providers[provider.key] = provider;
        SearchLogger.info(`Registered search provider: ${provider.key}`);
    }

    /**
     * Switch to a different search provider
     * @param providerId - The ID of the provider to activate
     */
    async use(providerId: SearchProvider['key']) {
        if (!this.providers[providerId]) {
            throw new Error(`Search provider ${providerId} not found`);
        }

        let reason: 'startup' | 'update' | 'switch';

        // Determine the reason for provider change
        if (!this.activeProvider) {
            reason = 'startup';
        } else if (this.activeProvider.key === providerId) {
            reason = 'update';  // Same provider, just updating settings
        } else {
            reason = 'switch';  // Switching to different provider
        }

        // Stop current provider if exists
        if (this.activeProvider) {
            const currentProvider = this.activeProvider;
            SearchLogger.debug(`Stopping provider '${currentProvider.key}'`);

            await new Promise<void>((resolve) => currentProvider.stop(resolve));
        }

        this.activeProvider = undefined;

        // Start new provider
        SearchLogger.debug(`Starting provider '${providerId}' (reason: ${reason})`);
        await this.providers[providerId].run(reason);
        this.activeProvider = this.providers[providerId];

        SearchLogger.info(`Search provider switched to: ${providerId}`);
    }

    /**
     * Get current active provider information
     */
    getActiveProviderInfo(): IMessageSearchProvider | undefined {
        const provider = this.activeProvider;
        if (!provider) return undefined;

        return {
            key: provider.key,
            description: provider.i18nDescription,
            icon: provider.iconName,
            resultTemplate: provider.resultTemplate,
            supportsSuggestions: provider.supportsSuggestions,
            suggestionItemTemplate: provider.suggestionItemTemplate,
            settings: Object.fromEntries(
                Object.values(provider.settingsAsMap).map(
                    (setting) => [setting.key, setting.value] as const
                )
            ),
        };
    }
}
```

### 4. **Search Result Validation and Security**

#### **Comprehensive Result Validation:**

```typescript
/**
 * Validates search results and enforces permission-based access
 */
export class SearchResultValidationService {
    // Memoized functions for performance
    private getSubscription = mem(async (rid: IRoom['_id'], uid?: IUser['_id']) => {
        if (!rid) return;

        const room = await Rooms.findOneById(rid);
        if (!room) return;

        if (!uid || !(await canAccessRoomAsync(room, { _id: uid }))) {
            return;
        }

        return room;
    });

    private getUser = mem(async (uid: IUser['_id']) => {
        if (!uid) return;
        return Users.findOneById(uid, { projection: { username: 1 } });
    });

    /**
     * Validates and enriches search results with permission checks
     */
    async validateSearchResult(result: IRawSearchResult): Promise<ISearchResult> {
        const currentUserId = Meteor.userId() ?? undefined;
        const validatedResult: ISearchResult = {};

        // Validate message search results
        if (result.message) {
            validatedResult.message = {
                docs: (
                    await Promise.all(
                        result.message.docs.map(async (msg) => {
                            // Get message author information
                            const user = await this.getUser(msg.u._id);
                            
                            // Verify user can access the message's room
                            const subscription = await this.getSubscription(msg.rid, currentUserId);

                            // Build validated message object
                            const validatedMessage = {
                                ...msg,
                                user: msg.u._id,
                                rid: msg.rid,
                                username: user?.username,
                                valid: !!(subscription && user),  // Mark as valid if accessible
                            };

                            // Add room information if available
                            if (subscription) {
                                validatedMessage.r = {
                                    name: subscription.name || subscription.fname,
                                    t: subscription.t,
                                };
                            }

                            return validatedMessage;
                        })
                    )
                ).filter(isTruthy),  // Remove null/undefined results
            };
        }

        // Validate room search results
        if (result.room) {
            validatedResult.room = {
                docs: (
                    await Promise.all(
                        result.room.docs.map(async (room) => {
                            // Check if user can access this room
                            const subscription = await this.getSubscription(room._id, currentUserId);
                            
                            return subscription ? {
                                _id: room._id,
                                valid: true,
                                t: subscription.t,
                                name: subscription.name || subscription.fname,
                            } : null;
                        })
                    )
                ).filter(isTruthy),
            };
        }

        SearchLogger.debug('Search result validation completed', {
            originalMessages: result.message?.docs.length || 0,
            validatedMessages: validatedResult.message?.docs.length || 0,
            originalRooms: result.room?.docs.length || 0,
            validatedRooms: validatedResult.room?.docs.length || 0,
        });

        return validatedResult;
    }
}
```

## 🔄 Search Workflow

### 1. **Search Request Flow**

```
User Types Search Query
                ↓
        Parse Query for Special Operators
                ↓
        Route to Active Search Provider
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Search Processing Steps:                       │
    │  1. Validate user permissions                   │
    │  2. Determine search scope (room/global)        │
    │  3. Construct database query                    │
    │  4. Execute search with optimization            │
    │  5. Filter results by accessibility             │
    │  6. Rank and sort results                       │
    │  7. Apply pagination                            │
    │  8. Return formatted results                    │
    └─────────────────────────────────────────────────┘
                ↓
        Display Search Results to User
```

### 2. **Global vs Room Search Flow**

```
Search Input Received
        ↓
┌─────────────────┐      ┌─────────────────┐
│   Room Search   │      │  Global Search  │
│   (rid present) │      │   (no rid)      │
└─────────────────┘      └─────────────────┘
        ↓                        ↓
Verify Room Access        Check Global Setting
        ↓                        ↓
Search in Single Room     Get User Subscriptions
        ↓                        ↓
Apply Room Filters        Search Across All Rooms
        ↓                        ↓
        └────────┬────────────────┘
                 ↓
         Return Combined Results
```

## 🎨 User Interface Integration

### 1. **Search Input Component**

```typescript
// Advanced search input with autocomplete and filters
const SearchInput: React.FC<{
    onSearch: (query: string, filters: SearchFilters) => void;
    roomId?: string;
    placeholder?: string;
}> = ({ onSearch, roomId, placeholder = "Search messages..." }) => {
    const [query, setQuery] = useState('');
    const [suggestions, setSuggestions] = useState<IMessageSearchSuggestion[]>([]);
    const [showAdvanced, setShowAdvanced] = useState(false);
    const [filters, setFilters] = useState<SearchFilters>({
        searchAll: false,
        dateRange: { from: null, to: null },
        fromUser: '',
        messageType: 'all'
    });

    // Debounced search suggestions
    const debouncedSuggestions = useMemo(
        () => debounce(async (searchText: string) => {
            if (searchText.length < 2) {
                setSuggestions([]);
                return;
            }

            try {
                const suggestions = await Meteor.call('rocketchatSearch.suggest', 
                    searchText, 
                    { rid: roomId }, 
                    {}
                );
                setSuggestions(suggestions);
            } catch (error) {
                console.error('Search suggestions failed:', error);
                setSuggestions([]);
            }
        }, 300),
        [roomId]
    );

    // Handle search input changes
    const handleQueryChange = (value: string) => {
        setQuery(value);
        debouncedSuggestions(value);
    };

    // Execute search
    const handleSearch = () => {
        if (query.trim().length === 0) return;

        // Build search query with filters
        let searchQuery = query.trim();
        
        if (filters.fromUser) {
            searchQuery = `from:${filters.fromUser} ${searchQuery}`;
        }
        
        if (filters.dateRange.from) {
            searchQuery = `after:${filters.dateRange.from.toISOString().split('T')[0]} ${searchQuery}`;
        }
        
        if (filters.dateRange.to) {
            searchQuery = `before:${filters.dateRange.to.toISOString().split('T')[0]} ${searchQuery}`;
        }

        // Track search analytics
        Analytics.track('search_performed', {
            query: query,
            roomId: roomId,
            hasFilters: Object.values(filters).some(Boolean),
            searchType: roomId ? 'room' : 'global'
        });

        onSearch(searchQuery, filters);
    };

    // Handle keyboard shortcuts
    const handleKeyDown = (e: React.KeyboardEvent) => {
        if (e.key === 'Enter' && !e.shiftKey) {
            e.preventDefault();
            handleSearch();
        }
        
        if (e.key === 'Escape') {
            setQuery('');
            setSuggestions([]);
        }
    };

    return (
        <div className="search-input-container">
            <div className="search-input-wrapper">
                <Icon name="magnifier" className="search-icon" />
                
                <input
                    type="text"
                    value={query}
                    onChange={(e) => handleQueryChange(e.target.value)}
                    onKeyDown={handleKeyDown}
                    placeholder={placeholder}
                    className="search-input"
                    autoComplete="off"
                />

                <button
                    onClick={() => setShowAdvanced(!showAdvanced)}
                    className={`advanced-search-toggle ${showAdvanced ? 'active' : ''}`}
                    title="Advanced search options"
                >
                    <Icon name="filter" />
                </button>

                <button
                    onClick={handleSearch}
                    disabled={query.trim().length === 0}
                    className="search-submit"
                    title="Search"
                >
                    <Icon name="arrow-right" />
                </button>
            </div>

            {/* Search Suggestions */}
            {suggestions.length > 0 && (
                <div className="search-suggestions">
                    {suggestions.map((suggestion, index) => (
                        <div
                            key={index}
                            className="search-suggestion-item"
                            onClick={() => {
                                setQuery(suggestion.text);
                                setSuggestions([]);
                                handleSearch();
                            }}
                        >
                            <Icon name="clock" />
                            <span>{suggestion.text}</span>
                        </div>
                    ))}
                </div>
            )}

            {/* Advanced Search Filters */}
            {showAdvanced && (
                <div className="advanced-search-panel">
                    <div className="filter-row">
                        <label>From user:</label>
                        <input
                            type="text"
                            value={filters.fromUser}
                            onChange={(e) => setFilters(prev => ({
                                ...prev,
                                fromUser: e.target.value
                            }))}
                            placeholder="@username"
                        />
                    </div>

                    <div className="filter-row">
                        <label>Date range:</label>
                        <DateRangePicker
                            value={filters.dateRange}
                            onChange={(range) => setFilters(prev => ({
                                ...prev,
                                dateRange: range
                            }))}
                        />
                    </div>

                    <div className="filter-row">
                        <label>
                            <input
                                type="checkbox"
                                checked={filters.searchAll}
                                onChange={(e) => setFilters(prev => ({
                                    ...prev,
                                    searchAll: e.target.checked
                                }))}
                            />
                            Search all rooms
                        </label>
                    </div>
                </div>
            )}
        </div>
    );
};
```

### 2. **Search Results Display**

```typescript
// Search results component with highlighting and navigation
const SearchResults: React.FC<{
    results: ISearchResult;
    query: string;
    onResultClick: (message: IMessage) => void;
    loading: boolean;
}> = ({ results, query, onResultClick, loading }) => {
    const [selectedIndex, setSelectedIndex] = useState(-1);

    // Keyboard navigation
    useEffect(() => {
        const handleKeyDown = (e: KeyboardEvent) => {
            if (!results.message?.docs.length) return;

            switch (e.key) {
                case 'ArrowDown':
                    e.preventDefault();
                    setSelectedIndex(prev => 
                        Math.min(prev + 1, results.message!.docs.length - 1)
                    );
                    break;
                case 'ArrowUp':
                    e.preventDefault();
                    setSelectedIndex(prev => Math.max(prev - 1, 0));
                    break;
                case 'Enter':
                    if (selectedIndex >= 0) {
                        onResultClick(results.message!.docs[selectedIndex]);
                    }
                    break;
            }
        };

        document.addEventListener('keydown', handleKeyDown);
        return () => document.removeEventListener('keydown', handleKeyDown);
    }, [results, selectedIndex, onResultClick]);

    if (loading) {
        return <SearchResultsSkeleton />;
    }

    if (!results.message?.docs.length && !results.room?.docs.length) {
        return (
            <div className="search-results-empty">
                <Icon name="magnifier" size="large" />
                <h3>No results found</h3>
                <p>Try different keywords or adjust your search filters</p>
                <SearchTips />
            </div>
        );
    }

    return (
        <div className="search-results">
            {/* Message Results */}
            {results.message?.docs.length > 0 && (
                <div className="search-results-section">
                    <h3>Messages ({results.message.docs.length})</h3>
                    <div className="search-results-list">
                        {results.message.docs.map((message, index) => (
                            <SearchMessageItem
                                key={message._id}
                                message={message}
                                query={query}
                                selected={index === selectedIndex}
                                onClick={() => onResultClick(message)}
                            />
                        ))}
                    </div>
                </div>
            )}

            {/* Room Results */}
            {results.room?.docs.length > 0 && (
                <div className="search-results-section">
                    <h3>Rooms ({results.room.docs.length})</h3>
                    <div className="search-results-list">
                        {results.room.docs.map((room) => (
                            <SearchRoomItem
                                key={room._id}
                                room={room}
                                query={query}
                                onClick={() => navigateToRoom(room._id)}
                            />
                        ))}
                    </div>
                </div>
            )}
        </div>
    );
};
```

### 3. **Search Result Item with Highlighting**

```typescript
// Individual search result item with content highlighting
const SearchMessageItem: React.FC<{
    message: ISearchResult['message']['docs'][0];
    query: string;
    selected: boolean;
    onClick: () => void;
}> = ({ message, query, selected, onClick }) => {
    // Highlight search terms in message content
    const highlightedContent = useMemo(() => {
        if (!query || !message.msg) return message.msg;

        const searchTerms = query.split(/\s+/).filter(term => 
            !term.startsWith('from:') && 
            !term.startsWith('in:') && 
            !term.startsWith('before:') && 
            !term.startsWith('after:')
        );

        let highlighted = message.msg;
        
        searchTerms.forEach(term => {
            const regex = new RegExp(`(${escapeRegExp(term)})`, 'gi');
            highlighted = highlighted.replace(regex, '<mark>$1</mark>');
        });

        return highlighted;
    }, [message.msg, query]);

    return (
        <div
            className={`search-message-item ${selected ? 'selected' : ''}`}
            onClick={onClick}
        >
            <div className="message-header">
                <UserAvatar username={message.username} size="small" />
                <span className="username">@{message.username}</span>
                <span className="room-name">
                    #{message.r?.name || 'Unknown Room'}
                </span>
                <time className="timestamp">
                    {formatRelativeTime(message.ts)}
                </time>
            </div>

            <div 
                className="message-content"
                dangerouslySetInnerHTML={{ __html: highlightedContent }}
            />

            {/* Message Attachments */}
            {message.attachments?.length > 0 && (
                <div className="message-attachments">
                    {message.attachments.map((attachment, index) => (
                        <AttachmentPreview key={index} attachment={attachment} />
                    ))}
                </div>
            )}

            <div className="search-actions">
                <button
                    onClick={(e) => {
                        e.stopPropagation();
                        jumpToMessage(message.rid, message._id);
                    }}
                    className="jump-to-message"
                    title="Jump to message"
                >
                    <Icon name="jump" />
                </button>
            </div>
        </div>
    );
};
```

## ⚡ Performance Optimizations

### 1. **Database Indexing Strategy**

```typescript
// Optimal database indexes for search performance
const SearchIndexes = {
    // Text search index for message content
    'messages_text': {
        msg: 'text',
        'u.username': 'text',
        'u.name': 'text'
    },

    // Compound indexes for filtered searches
    'messages_room_timestamp': {
        rid: 1,
        ts: -1
    },

    'messages_user_timestamp': {
        'u._id': 1,
        ts: -1
    },

    'messages_room_user': {
        rid: 1,
        'u._id': 1,
        ts: -1
    },

    // Index for message visibility
    'messages_visible': {
        t: 1,
        _hidden: 1,
        rid: 1,
        ts: -1
    }
};

// Index creation with proper options
const createSearchIndexes = async () => {
    // Text search index with weights
    await Messages.createIndex({
        msg: 'text',
        'u.username': 'text'
    }, {
        weights: {
            msg: 10,           // Message content has highest weight
            'u.username': 5    // Username has medium weight
        },
        background: true,
        name: 'search_text_index'
    });

    // Compound indexes for efficient filtering
    await Messages.createIndex({
        rid: 1,
        ts: -1,
        t: 1,
        _hidden: 1
    }, {
        background: true,
        sparse: true
    });
};
```

### 2. **Search Caching System**

```typescript
// In-memory search result caching
class SearchCache {
    private cache = new Map<string, {
        result: ISearchResult;
        timestamp: number;
        expires: number;
    }>();

    private readonly TTL = 5 * 60 * 1000; // 5 minutes

    // Generate cache key from search parameters
    private getCacheKey(
        userId: string,
        query: string,
        context: { rid?: string; uid?: string },
        payload: any
    ): string {
        return `${userId}:${query}:${context.rid || 'global'}:${JSON.stringify(payload)}`;
    }

    // Get cached search result
    get(
        userId: string,
        query: string,
        context: { rid?: string; uid?: string },
        payload: any
    ): ISearchResult | null {
        const key = this.getCacheKey(userId, query, context, payload);
        const cached = this.cache.get(key);

        if (!cached || Date.now() > cached.expires) {
            this.cache.delete(key);
            return null;
        }

        return cached.result;
    }

    // Cache search result
    set(
        userId: string,
        query: string,
        context: { rid?: string; uid?: string },
        payload: any,
        result: ISearchResult
    ): void {
        const key = this.getCacheKey(userId, query, context, payload);
        
        this.cache.set(key, {
            result,
            timestamp: Date.now(),
            expires: Date.now() + this.TTL
        });

        // Cleanup expired entries periodically
        if (this.cache.size % 100 === 0) {
            this.cleanup();
        }
    }

    // Remove expired cache entries
    private cleanup(): void {
        const now = Date.now();
        for (const [key, value] of this.cache.entries()) {
            if (now > value.expires) {
                this.cache.delete(key);
            }
        }
    }

    // Clear all cache entries
    clear(): void {
        this.cache.clear();
    }

    // Clear cache for specific user
    clearForUser(userId: string): void {
        for (const key of this.cache.keys()) {
            if (key.startsWith(`${userId}:`)) {
                this.cache.delete(key);
            }
        }
    }
}

// Global cache instance
export const searchCache = new SearchCache();
```

## 📊 Analytics and Monitoring

### 1. **Search Usage Analytics**

```typescript
// Search analytics collection and reporting
const SearchAnalytics = {
    // Track search query
    async trackSearch(
        userId: string,
        query: string,
        context: { rid?: string },
        resultCount: number,
        executionTime: number
    ) {
        await Analytics.track('search_performed', {
            userId,
            query: query.length > 50 ? query.substring(0, 50) + '...' : query,
            queryLength: query.length,
            roomId: context.rid,
            searchType: context.rid ? 'room' : 'global',
            resultCount,
            executionTime,
            timestamp: new Date(),
            hasSpecialOperators: /(?:from:|in:|before:|after:)/.test(query)
        });
    },

    // Get search statistics
    async getSearchStats(timeRange: { from: Date; to: Date }) {
        const pipeline = [
            {
                $match: {
                    event: 'search_performed',
                    timestamp: {
                        $gte: timeRange.from,
                        $lte: timeRange.to
                    }
                }
            },
            {
                $group: {
                    _id: null,
                    totalSearches: { $sum: 1 },
                    uniqueUsers: { $addToSet: '$userId' },
                    avgResultCount: { $avg: '$resultCount' },
                    avgExecutionTime: { $avg: '$executionTime' },
                    globalSearches: {
                        $sum: { $cond: [{ $eq: ['$searchType', 'global'] }, 1, 0] }
                    },
                    roomSearches: {
                        $sum: { $cond: [{ $eq: ['$searchType', 'room'] }, 1, 0] }
                    },
                    advancedSearches: {
                        $sum: { $cond: ['$hasSpecialOperators', 1, 0] }
                    }
                }
            }
        ];

        const result = await Analytics.aggregate(pipeline).toArray();
        return result[0] || {
            totalSearches: 0,
            uniqueUsers: [],
            avgResultCount: 0,
            avgExecutionTime: 0,
            globalSearches: 0,
            roomSearches: 0,
            advancedSearches: 0
        };
    },

    // Get popular search terms
    async getPopularSearchTerms(limit: number = 20) {
        return Analytics.aggregate([
            {
                $match: {
                    event: 'search_performed',
                    timestamp: { $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) } // Last 30 days
                }
            },
            {
                $group: {
                    _id: '$query',
                    count: { $sum: 1 },
                    avgResultCount: { $avg: '$resultCount' },
                    lastUsed: { $max: '$timestamp' }
                }
            },
            { $sort: { count: -1 } },
            { $limit: limit }
        ]).toArray();
    }
};
```

## 🔧 Configuration and Settings

### 1. **Search System Settings**

```typescript
// Search-related system settings
export const createSearchSettings = () =>
    settingsRegistry.addGroup('Search', async function () {
        await this.section('General', async function () {
            await this.add('Search.defaultProvider.GlobalSearchEnabled', false, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Enable global search across all rooms',
                alert: 'This feature may impact performance on large instances'
            });

            await this.add('Search.defaultProvider.PageSize', 25, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Search.defaultProvider.GlobalSearchEnabled', value: true },
                i18nDescription: 'Number of search results per page'
            });

            await this.add('Message_AlwaysSearchRegExp', false, {
                type: 'boolean',
                public: false,
                i18nDescription: 'Always use regular expressions for message search'
            });

            await this.add('Search_CacheEnabled', true, {
                type: 'boolean',
                public: false,
                i18nDescription: 'Enable search result caching for better performance'
            });
        });

        await this.section('Advanced', async function () {
            await this.add('Search_MaxQueryLength', 500, {
                type: 'int',
                public: false,
                i18nDescription: 'Maximum allowed search query length'
            });

            await this.add('Search_MinQueryLength', 2, {
                type: 'int',
                public: false,
                i18nDescription: 'Minimum required search query length'
            });

            await this.add('Search_TimeoutMs', 10000, {
                type: 'int',
                public: false,
                i18nDescription: 'Search operation timeout in milliseconds'
            });
        });
    });
```

## 📚 API Reference

### **Server Methods**

```typescript
// Search-related Meteor methods
interface SearchMethods {
    // Get current search provider information
    'rocketchatSearch.getProvider'(): IMessageSearchProvider | undefined;

    // Perform search with current provider
    'rocketchatSearch.search'(
        text: string,
        context: { uid?: string; rid: string },
        payload: any
    ): Promise<ISearchResult>;

    // Get search suggestions for autocomplete
    'rocketchatSearch.suggest'(
        text: string,
        context: { uid?: string; rid: string },
        payload: any
    ): Promise<IMessageSearchSuggestion[]>;

    // Core message search (fallback)
    messageSearch(
        text: string,
        rid?: string,
        limit?: number,
        offset?: number
    ): Promise<IRawSearchResult | false>;
}
```

### **Search Query Operators**

```typescript
// Advanced search operators supported by the system
const SearchOperators = {
    // User-specific search
    'from:@username': 'Search messages from specific user',
    
    // Room-specific search (when in global mode)
    'in:#channel': 'Search messages in specific room',
    
    // Date range filters
    'before:YYYY-MM-DD': 'Search messages before date',
    'after:YYYY-MM-DD': 'Search messages after date',
    
    // Regex search
    '/pattern/': 'Search using regular expression',
    
    // Exact phrase search
    '"exact phrase"': 'Search for exact phrase match'
};
```

## 🔗 Integration Points

### **With Permission System**
- Room access validation for search results
- User-based search scope limitations
- Admin controls for global search features

### **With Message System**
- Real-time search index updates
- Message visibility and privacy respect
- Thread and reply context in results

### **With Notification System**
- Search result notifications
- Saved search alerts
- Search activity tracking

### **With Apps Framework**
- Custom search provider registration
- Search result modification hooks
- External search engine integration

This comprehensive search system provides powerful, scalable search capabilities while maintaining security, performance, and extensibility for Rocket.Chat's diverse deployment scenarios.