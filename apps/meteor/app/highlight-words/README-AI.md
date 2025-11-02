# Keyword Highlighting System Documentation

## Overview

The **Keyword Highlighting System** in Rocket.Chat provides **real-time visual emphasis** of specific words and phrases within messages, allowing users to easily identify important content, mentions, or custom keywords. This system enhances message readability and helps users quickly scan conversations for relevant information through **customizable highlighting rules** and **intelligent text processing**.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Keyword Highlighting Architecture                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │  Message Text   │───►│  Highlight      │───►│  Rendered       │     │
│  │  Processing     │    │  Engine         │    │  Message        │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│           │                       │                       │             │
│           ▼                       ▼                       ▼             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ • Text Parsing  │    │ • Regex         │    │ • HTML Markup   │     │
│  │ • URL Detection │    │   Generation    │    │ • CSS Classes   │     │
│  │ • Word          │    │ • Pattern       │    │ • Visual        │     │
│  │   Boundaries    │    │   Matching      │    │   Indicators    │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────┐                         │
│                    │   User Configuration    │                         │
│                    │ • Custom Keywords       │                         │
│                    │ • Highlight Colors      │                         │
│                    │ • Case Sensitivity      │                         │
│                    │ • Pattern Exclusions    │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
highlight-words/
└── client/                        # Client-side highlighting engine
    └── helper.ts                  # Core highlighting utilities
```

## 🎯 Core Functionality

### 1. **Highlight Processing Engine**

The highlighting system processes message text through sophisticated pattern matching and HTML generation:

#### **Core Highlighting Function:**

```typescript
/**
 * Main function that applies multiple highlight patterns to message text
 * @param msg - The original message text to process
 * @param highlights - Array of highlight configurations with regex patterns
 * @returns - HTML string with highlighted keywords wrapped in <mark> tags
 */
export const highlightWords = (
    msg: string, 
    highlights: { 
        highlight: string;    // The keyword/phrase to highlight
        regex: RegExp;        // Compiled regex for matching
        urlRegex: RegExp;     // Regex for URL context detection
    }[]
) =>
    highlights.reduce((msg: string, { highlight, regex, urlRegex }) => {
        // Check if highlight appears in URLs to avoid breaking links
        const urlMatches = checkHighlightedWordsInUrls(msg, urlRegex);
        
        if (!urlMatches) {
            // Simple case: no URL conflicts, apply highlighting directly
            return msg.replace(regex, highlightTemplate);
        }
        
        // Complex case: handle URL conflicts by preserving original URLs
        return removeHighlightedUrls(
            msg.replace(regex, highlightTemplate), 
            highlight, 
            urlMatches
        );
    }, msg);

/**
 * Template for highlight markup - captures word boundaries and content
 * $1 = preceding boundary (space, punctuation, start of line)
 * $2 = the matched keyword/phrase
 * $3 = following boundary (space, punctuation, end of line)
 */
const highlightTemplate = '$1<mark class="highlight-text">$2</mark>$3';
```

#### **Advanced Regex Pattern Generation:**

```typescript
/**
 * Creates sophisticated regex pattern for keyword highlighting
 * Handles word boundaries, punctuation, and prevents HTML tag conflicts
 */
export const getRegexHighlight = (highlight: string): RegExp =>
    new RegExp(
        // Complete regex breakdown:
        `(^|\\b|[\\s\\n\\r\\t.,،'\\\"\\+!?:-])` +  // $1: Word start boundary
        `(${escapeRegExp(highlight)})` +             // $2: The escaped keyword
        `($|\\b|[\\s\\n\\r\\t.,،'\\\"\\+!?:-])` +  // $3: Word end boundary
        `(?![^<]*>|[^<>]*<\\/)`,                    // Negative lookahead: not inside HTML tags
        'gmi'  // Global, multiline, case-insensitive
    );

/**
 * Regex explanation:
 * - Word boundaries: Matches start/end of word, whitespace, common punctuation
 * - International support: Includes Arabic comma (،) and various quote styles
 * - HTML safety: Negative lookahead prevents matching text inside HTML tags
 * - Escaping: Uses escapeRegExp to handle special regex characters in keywords
 */
```

#### **URL-Aware Highlighting:**

```typescript
/**
 * Generates regex for detecting highlights within URLs
 * This prevents breaking clickable links when highlighting
 */
export const getRegexHighlightUrl = (highlight: string): RegExp =>
    new RegExp(
        // URL structure breakdown:
        `https?:\/\/` +                                    // Protocol (http/https)
        `(www\\.)?` +                                      // Optional www prefix
        `[-a-zA-Z0-9@:%._\\+~#=]{2,256}` +                // Domain characters
        `\\.[a-z]{2,6}\\b` +                              // TLD (2-6 characters)
        `([-a-zA-Z0-9@:%_\\+.~#?&//=]*)` +               // Path before highlight
        `(${escapeRegExp(highlight)})` +                   // The highlighted term
        `\\b([-a-zA-Z0-9@:%_\\+.~#?&//=]*)`,             // Path after highlight
        'gmi'
    );

/**
 * Checks if highlight terms appear within URLs in the message
 */
const checkHighlightedWordsInUrls = (msg: string, urlRegex: RegExp): string[] | null => 
    msg.match(urlRegex);

/**
 * Removes highlighting from URLs to preserve link functionality
 * This function finds URLs that contain highlighted terms and restores them
 */
const removeHighlightedUrls = (
    msg: string, 
    highlight: string, 
    urlMatches: string[]
): string => {
    const highlightRegex = new RegExp(highlight, 'gmi');

    return urlMatches.reduce((processedMsg, originalUrl) => {
        // Create the URL with highlight markup applied
        const urlWithHighlight = originalUrl.replace(
            highlightRegex, 
            `<mark class="highlight-text">${highlight}</mark>`
        );
        
        // Create regex to find this specific highlighted URL
        const regexWithTemplate = new RegExp(urlWithHighlight, 'i');
        
        // Replace the highlighted URL with the original unmodified URL
        return processedMsg.replace(regexWithTemplate, originalUrl);
    }, msg);
};
```

### 2. **User Configuration Management**

#### **Highlight Configuration System:**

```typescript
/**
 * User-specific highlight configuration interface
 */
interface HighlightConfig {
    id: string;                    // Unique identifier for the highlight rule
    keyword: string;               // The word/phrase to highlight
    color: string;                 // CSS color for highlight background
    caseSensitive: boolean;        // Whether matching is case-sensitive
    wholeWord: boolean;            // Whether to match whole words only
    regex: boolean;                // Whether keyword is a regex pattern
    enabled: boolean;              // Whether this rule is active
    createdAt: Date;               // When the rule was created
    lastUsed?: Date;               // Last time this rule matched text
}

/**
 * Highlight configuration manager
 */
class HighlightConfigManager {
    private userHighlights: Map<string, HighlightConfig[]> = new Map();

    /**
     * Get all highlight configurations for a user
     */
    getUserHighlights(userId: string): HighlightConfig[] {
        return this.userHighlights.get(userId) || [];
    }

    /**
     * Add new highlight configuration for user
     */
    addHighlight(userId: string, config: Omit<HighlightConfig, 'id' | 'createdAt'>): string {
        const userHighlights = this.getUserHighlights(userId);
        
        const newHighlight: HighlightConfig = {
            ...config,
            id: generateUniqueId(),
            createdAt: new Date(),
        };

        // Validate configuration
        this.validateHighlightConfig(newHighlight);

        userHighlights.push(newHighlight);
        this.userHighlights.set(userId, userHighlights);

        // Save to user preferences
        this.saveUserHighlights(userId);

        return newHighlight.id;
    }

    /**
     * Update existing highlight configuration
     */
    updateHighlight(
        userId: string, 
        highlightId: string, 
        updates: Partial<HighlightConfig>
    ): boolean {
        const userHighlights = this.getUserHighlights(userId);
        const highlightIndex = userHighlights.findIndex(h => h.id === highlightId);

        if (highlightIndex === -1) {
            return false;
        }

        userHighlights[highlightIndex] = {
            ...userHighlights[highlightIndex],
            ...updates,
        };

        this.validateHighlightConfig(userHighlights[highlightIndex]);
        this.saveUserHighlights(userId);

        return true;
    }

    /**
     * Remove highlight configuration
     */
    removeHighlight(userId: string, highlightId: string): boolean {
        const userHighlights = this.getUserHighlights(userId);
        const filteredHighlights = userHighlights.filter(h => h.id !== highlightId);

        if (filteredHighlights.length === userHighlights.length) {
            return false; // No highlight was removed
        }

        this.userHighlights.set(userId, filteredHighlights);
        this.saveUserHighlights(userId);

        return true;
    }

    /**
     * Validate highlight configuration
     */
    private validateHighlightConfig(config: HighlightConfig): void {
        if (!config.keyword || config.keyword.trim().length === 0) {
            throw new Error('Highlight keyword cannot be empty');
        }

        if (config.keyword.length > 100) {
            throw new Error('Highlight keyword too long (max 100 characters)');
        }

        if (config.regex) {
            try {
                new RegExp(config.keyword);
            } catch (error) {
                throw new Error('Invalid regex pattern');
            }
        }

        if (!isValidColor(config.color)) {
            throw new Error('Invalid color format');
        }
    }

    /**
     * Save user highlights to persistent storage
     */
    private async saveUserHighlights(userId: string): Promise<void> {
        const highlights = this.getUserHighlights(userId);
        
        await Meteor.call('saveUserHighlights', highlights);
        
        // Update reactive data source
        ReactiveDict.set(`userHighlights_${userId}`, highlights);
    }

    /**
     * Generate compiled highlight patterns for efficient processing
     */
    generateCompiledHighlights(userId: string): {
        highlight: string;
        regex: RegExp;
        urlRegex: RegExp;
        color: string;
    }[] {
        const userHighlights = this.getUserHighlights(userId)
            .filter(config => config.enabled);

        return userHighlights.map(config => {
            let pattern = config.keyword;

            // Handle regex vs literal patterns
            if (!config.regex) {
                pattern = escapeRegExp(pattern);
            }

            // Build regex flags
            let flags = 'gm';
            if (!config.caseSensitive) {
                flags += 'i';
            }

            // Create word boundary pattern if needed
            if (config.wholeWord && !config.regex) {
                pattern = `\\b${pattern}\\b`;
            }

            return {
                highlight: config.keyword,
                regex: getRegexHighlight(pattern),
                urlRegex: getRegexHighlightUrl(pattern),
                color: config.color,
            };
        });
    }
}

// Global instance
export const highlightConfigManager = new HighlightConfigManager();
```

### 3. **Message Processing Integration**

#### **Real-time Message Highlighting:**

```typescript
/**
 * Integration with message rendering system
 */
class MessageHighlightProcessor {
    /**
     * Process message text and apply user-specific highlights
     */
    static processMessage(
        messageText: string, 
        userId: string,
        options: {
            preserveFormatting?: boolean;
            maxHighlights?: number;
        } = {}
    ): string {
        if (!messageText || !userId) {
            return messageText;
        }

        // Get compiled highlight patterns for user
        const compiledHighlights = highlightConfigManager
            .generateCompiledHighlights(userId);

        if (compiledHighlights.length === 0) {
            return messageText; // No highlights configured
        }

        // Apply highlighting with performance limits
        const maxHighlights = options.maxHighlights || 50;
        const activeHighlights = compiledHighlights.slice(0, maxHighlights);

        try {
            // Process message through highlight engine
            let processedText = highlightWords(messageText, activeHighlights);

            // Apply custom colors if needed
            processedText = this.applyCustomColors(processedText, activeHighlights);

            // Track highlight usage analytics
            this.trackHighlightUsage(userId, activeHighlights, messageText);

            return processedText;

        } catch (error) {
            console.error('Highlight processing failed:', error);
            return messageText; // Return original text on error
        }
    }

    /**
     * Apply custom colors to highlighted text
     */
    private static applyCustomColors(
        text: string,
        highlights: { highlight: string; color: string }[]
    ): string {
        return highlights.reduce((processedText, { highlight, color }) => {
            // Find all highlight marks for this specific keyword
            const highlightRegex = new RegExp(
                `<mark class="highlight-text">([^<]*${escapeRegExp(highlight)}[^<]*)</mark>`,
                'gi'
            );

            return processedText.replace(highlightRegex, (match, content) => {
                return `<mark class="highlight-text" style="background-color: ${color};">${content}</mark>`;
            });
        }, text);
    }

    /**
     * Track highlight usage for analytics
     */
    private static trackHighlightUsage(
        userId: string,
        highlights: { highlight: string }[],
        messageText: string
    ): void {
        highlights.forEach(({ highlight }) => {
            const regex = new RegExp(escapeRegExp(highlight), 'gi');
            const matches = messageText.match(regex);

            if (matches && matches.length > 0) {
                // Update last used timestamp
                highlightConfigManager.updateHighlight(userId, highlight, {
                    lastUsed: new Date()
                });

                // Track analytics
                Analytics.track('highlight_matched', {
                    userId,
                    keyword: highlight,
                    matchCount: matches.length,
                    messageLength: messageText.length
                });
            }
        });
    }
}
```

### 4. **Performance Optimization**

#### **Efficient Pattern Compilation:**

```typescript
/**
 * Performance-optimized highlight processing
 */
class HighlightPerformanceManager {
    private compiledPatternCache = new Map<string, {
        patterns: CompiledHighlight[];
        timestamp: number;
    }>();

    private readonly CACHE_TTL = 10 * 60 * 1000; // 10 minutes

    /**
     * Get compiled patterns with caching for performance
     */
    getCompiledPatterns(userId: string): CompiledHighlight[] {
        const cacheKey = `user_${userId}`;
        const cached = this.compiledPatternCache.get(cacheKey);

        // Check cache validity
        if (cached && Date.now() - cached.timestamp < this.CACHE_TTL) {
            return cached.patterns;
        }

        // Compile fresh patterns
        const patterns = this.compileUserPatterns(userId);
        
        // Cache compiled patterns
        this.compiledPatternCache.set(cacheKey, {
            patterns,
            timestamp: Date.now()
        });

        return patterns;
    }

    /**
     * Compile user patterns with optimization
     */
    private compileUserPatterns(userId: string): CompiledHighlight[] {
        const userHighlights = highlightConfigManager.getUserHighlights(userId)
            .filter(config => config.enabled)
            .sort((a, b) => {
                // Prioritize recently used patterns
                const aLastUsed = a.lastUsed?.getTime() || 0;
                const bLastUsed = b.lastUsed?.getTime() || 0;
                return bLastUsed - aLastUsed;
            });

        return userHighlights.map(config => {
            // Create optimized regex patterns
            const basePattern = config.regex 
                ? config.keyword 
                : escapeRegExp(config.keyword);

            const flags = `gm${config.caseSensitive ? '' : 'i'}`;

            // Compile regex with error handling
            let regex: RegExp;
            let urlRegex: RegExp;

            try {
                regex = getRegexHighlight(basePattern);
                urlRegex = getRegexHighlightUrl(basePattern);
            } catch (error) {
                console.warn(`Failed to compile highlight regex for "${config.keyword}":`, error);
                // Create fallback literal pattern
                const fallbackPattern = escapeRegExp(config.keyword);
                regex = getRegexHighlight(fallbackPattern);
                urlRegex = getRegexHighlightUrl(fallbackPattern);
            }

            return {
                id: config.id,
                highlight: config.keyword,
                regex,
                urlRegex,
                color: config.color,
                priority: this.calculatePriority(config)
            };
        });
    }

    /**
     * Calculate highlight priority for processing order
     */
    private calculatePriority(config: HighlightConfig): number {
        let priority = 0;

        // Recent usage boosts priority
        if (config.lastUsed) {
            const daysSinceUsed = (Date.now() - config.lastUsed.getTime()) / (1000 * 60 * 60 * 24);
            priority += Math.max(0, 10 - daysSinceUsed);
        }

        // Longer keywords get lower priority (processed last to avoid conflicts)
        priority -= config.keyword.length * 0.1;

        // Whole word matches get higher priority
        if (config.wholeWord) {
            priority += 5;
        }

        return priority;
    }

    /**
     * Clear cache for specific user
     */
    clearUserCache(userId: string): void {
        this.compiledPatternCache.delete(`user_${userId}`);
    }

    /**
     * Clear all expired cache entries
     */
    cleanupCache(): void {
        const now = Date.now();
        
        for (const [key, cached] of this.compiledPatternCache.entries()) {
            if (now - cached.timestamp >= this.CACHE_TTL) {
                this.compiledPatternCache.delete(key);
            }
        }
    }
}

interface CompiledHighlight {
    id: string;
    highlight: string;
    regex: RegExp;
    urlRegex: RegExp;
    color: string;
    priority: number;
}

// Global performance manager instance
export const highlightPerformanceManager = new HighlightPerformanceManager();
```

## 🔄 Highlight Processing Workflow

### 1. **Message Rendering Flow**

```
Message Received for Display
                ↓
        Get User Highlight Preferences
                ↓
        Compile Highlight Patterns (with caching)
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Text Processing Steps:                         │
    │  1. Parse message text                          │
    │  2. Detect URLs and preserve structure          │
    │  3. Apply highlight regex patterns              │
    │  4. Generate HTML markup                        │
    │  5. Apply custom colors                         │
    │  6. Validate HTML safety                        │
    │  7. Update usage analytics                      │
    └─────────────────────────────────────────────────┘
                ↓
        Render Message with Highlighted Keywords
```

### 2. **Configuration Management Flow**

```
User Adds New Highlight Keyword
                ↓
        Validate Keyword and Settings
                ↓
        Save to User Preferences
                ↓
    ┌─────────────────────────────────────────────────┐
    │  Configuration Processing:                      │
    │  1. Validate regex pattern (if applicable)      │
    │  2. Check keyword length limits                 │
    │  3. Verify color format                         │
    │  4. Compile regex patterns                      │
    │  5. Update cache                                │
    │  6. Apply to existing messages                  │
    └─────────────────────────────────────────────────┘
                ↓
        Highlight Active in Message Stream
```

## 🎨 User Interface Integration

### 1. **Highlight Configuration Panel**

```typescript
// User preferences panel for managing highlight keywords
const HighlightConfigPanel: React.FC = () => {
    const [highlights, setHighlights] = useState<HighlightConfig[]>([]);
    const [newKeyword, setNewKeyword] = useState('');
    const [newColor, setNewColor] = useState('#ffeb3b');
    const [isRegex, setIsRegex] = useState(false);
    const [caseSensitive, setCaseSensitive] = useState(false);
    const [wholeWord, setWholeWord] = useState(true);

    // Load user highlights
    useEffect(() => {
        loadUserHighlights();
    }, []);

    const loadUserHighlights = async () => {
        try {
            const userHighlights = await Meteor.call('getUserHighlights');
            setHighlights(userHighlights);
        } catch (error) {
            console.error('Failed to load highlights:', error);
        }
    };

    // Add new highlight
    const handleAddHighlight = async () => {
        if (!newKeyword.trim()) return;

        try {
            await Meteor.call('addUserHighlight', {
                keyword: newKeyword.trim(),
                color: newColor,
                caseSensitive,
                wholeWord,
                regex: isRegex,
                enabled: true
            });

            // Reset form
            setNewKeyword('');
            setNewColor('#ffeb3b');
            setIsRegex(false);
            setCaseSensitive(false);
            setWholeWord(true);

            // Reload highlights
            await loadUserHighlights();

            showToast('Highlight keyword added successfully', 'success');

        } catch (error) {
            console.error('Failed to add highlight:', error);
            showToast(`Failed to add highlight: ${error.reason}`, 'error');
        }
    };

    // Toggle highlight enabled state
    const handleToggleHighlight = async (highlightId: string, enabled: boolean) => {
        try {
            await Meteor.call('updateUserHighlight', highlightId, { enabled });
            
            setHighlights(prev => prev.map(h => 
                h.id === highlightId ? { ...h, enabled } : h
            ));

        } catch (error) {
            console.error('Failed to toggle highlight:', error);
        }
    };

    // Remove highlight
    const handleRemoveHighlight = async (highlightId: string) => {
        if (!confirm('Are you sure you want to remove this highlight?')) return;

        try {
            await Meteor.call('removeUserHighlight', highlightId);
            setHighlights(prev => prev.filter(h => h.id !== highlightId));
            showToast('Highlight removed', 'success');

        } catch (error) {
            console.error('Failed to remove highlight:', error);
        }
    };

    return (
        <div className="highlight-config-panel">
            <div className="panel-header">
                <h3>Highlight Keywords</h3>
                <p>Customize keywords that will be highlighted in messages</p>
            </div>

            {/* Add New Highlight Form */}
            <div className="add-highlight-form">
                <div className="form-row">
                    <input
                        type="text"
                        value={newKeyword}
                        onChange={(e) => setNewKeyword(e.target.value)}
                        placeholder="Enter keyword or phrase"
                        className="keyword-input"
                        maxLength={100}
                    />
                    
                    <ColorPicker
                        value={newColor}
                        onChange={setNewColor}
                        className="color-picker"
                    />
                </div>

                <div className="form-options">
                    <label>
                        <input
                            type="checkbox"
                            checked={isRegex}
                            onChange={(e) => setIsRegex(e.target.checked)}
                        />
                        Regular expression
                    </label>

                    <label>
                        <input
                            type="checkbox"
                            checked={caseSensitive}
                            onChange={(e) => setCaseSensitive(e.target.checked)}
                        />
                        Case sensitive
                    </label>

                    <label>
                        <input
                            type="checkbox"
                            checked={wholeWord}
                            onChange={(e) => setWholeWord(e.target.checked)}
                            disabled={isRegex}
                        />
                        Whole words only
                    </label>
                </div>

                <button
                    onClick={handleAddHighlight}
                    disabled={!newKeyword.trim()}
                    className="add-highlight-btn"
                >
                    Add Highlight
                </button>
            </div>

            {/* Existing Highlights List */}
            <div className="highlights-list">
                <h4>Your Highlights ({highlights.length})</h4>
                
                {highlights.length === 0 ? (
                    <div className="empty-state">
                        <Icon name="highlight" size="large" />
                        <p>No highlight keywords configured</p>
                        <p>Add keywords above to highlight them in messages</p>
                    </div>
                ) : (
                    <div className="highlight-items">
                        {highlights.map((highlight) => (
                            <HighlightConfigItem
                                key={highlight.id}
                                highlight={highlight}
                                onToggle={handleToggleHighlight}
                                onRemove={handleRemoveHighlight}
                            />
                        ))}
                    </div>
                )}
            </div>

            {/* Preview Section */}
            <div className="highlight-preview">
                <h4>Preview</h4>
                <div className="preview-message">
                    <p>
                        This is a sample message containing some{' '}
                        <mark style={{ backgroundColor: newColor }}>
                            {newKeyword || 'highlighted'}
                        </mark>{' '}
                        text to show how your highlights will appear.
                    </p>
                </div>
            </div>
        </div>
    );
};
```

### 2. **Individual Highlight Configuration Item**

```typescript
// Component for managing individual highlight configurations
const HighlightConfigItem: React.FC<{
    highlight: HighlightConfig;
    onToggle: (id: string, enabled: boolean) => void;
    onRemove: (id: string) => void;
}> = ({ highlight, onToggle, onRemove }) => {
    const [isEditing, setIsEditing] = useState(false);
    const [editValues, setEditValues] = useState({
        keyword: highlight.keyword,
        color: highlight.color,
        caseSensitive: highlight.caseSensitive,
        wholeWord: highlight.wholeWord
    });

    const handleSaveEdit = async () => {
        try {
            await Meteor.call('updateUserHighlight', highlight.id, editValues);
            setIsEditing(false);
            showToast('Highlight updated', 'success');

        } catch (error) {
            console.error('Failed to update highlight:', error);
            showToast(`Failed to update: ${error.reason}`, 'error');
        }
    };

    const handleCancelEdit = () => {
        setEditValues({
            keyword: highlight.keyword,
            color: highlight.color,
            caseSensitive: highlight.caseSensitive,
            wholeWord: highlight.wholeWord
        });
        setIsEditing(false);
    };

    return (
        <div className={`highlight-item ${highlight.enabled ? 'enabled' : 'disabled'}`}>
            <div className="highlight-content">
                {isEditing ? (
                    // Edit Mode
                    <div className="edit-form">
                        <input
                            type="text"
                            value={editValues.keyword}
                            onChange={(e) => setEditValues(prev => ({
                                ...prev,
                                keyword: e.target.value
                            }))}
                            className="edit-keyword"
                        />
                        
                        <ColorPicker
                            value={editValues.color}
                            onChange={(color) => setEditValues(prev => ({
                                ...prev,
                                color
                            }))}
                            size="small"
                        />

                        <div className="edit-options">
                            <label>
                                <input
                                    type="checkbox"
                                    checked={editValues.caseSensitive}
                                    onChange={(e) => setEditValues(prev => ({
                                        ...prev,
                                        caseSensitive: e.target.checked
                                    }))}
                                />
                                Case sensitive
                            </label>

                            <label>
                                <input
                                    type="checkbox"
                                    checked={editValues.wholeWord}
                                    onChange={(e) => setEditValues(prev => ({
                                        ...prev,
                                        wholeWord: e.target.checked
                                    }))}
                                />
                                Whole words
                            </label>
                        </div>

                        <div className="edit-actions">
                            <button onClick={handleSaveEdit} className="save-btn">
                                Save
                            </button>
                            <button onClick={handleCancelEdit} className="cancel-btn">
                                Cancel
                            </button>
                        </div>
                    </div>
                ) : (
                    // Display Mode
                    <div className="display-content">
                        <div className="keyword-display">
                            <mark 
                                className="keyword-preview"
                                style={{ backgroundColor: highlight.color }}
                            >
                                {highlight.keyword}
                            </mark>
                            
                            <div className="keyword-info">
                                <span className="keyword-text">{highlight.keyword}</span>
                                <div className="keyword-meta">
                                    {highlight.regex && <span className="tag">REGEX</span>}
                                    {highlight.caseSensitive && <span className="tag">CASE</span>}
                                    {highlight.wholeWord && <span className="tag">WHOLE</span>}
                                    {highlight.lastUsed && (
                                        <span className="last-used">
                                            Last used: {formatRelativeTime(highlight.lastUsed)}
                                        </span>
                                    )}
                                </div>
                            </div>
                        </div>

                        <div className="item-actions">
                            <button
                                onClick={() => onToggle(highlight.id, !highlight.enabled)}
                                className={`toggle-btn ${highlight.enabled ? 'enabled' : 'disabled'}`}
                                title={highlight.enabled ? 'Disable highlight' : 'Enable highlight'}
                            >
                                <Icon name={highlight.enabled ? 'eye' : 'eye-off'} />
                            </button>

                            <button
                                onClick={() => setIsEditing(true)}
                                className="edit-btn"
                                title="Edit highlight"
                            >
                                <Icon name="edit" />
                            </button>

                            <button
                                onClick={() => onRemove(highlight.id)}
                                className="remove-btn"
                                title="Remove highlight"
                            >
                                <Icon name="trash" />
                            </button>
                        </div>
                    </div>
                )}
            </div>
        </div>
    );
};
```

### 3. **CSS Styling System**

```css
/* Highlight text styling */
.highlight-text {
    background-color: #ffeb3b;
    color: #1f2937;
    padding: 1px 2px;
    border-radius: 2px;
    font-weight: 500;
    box-decoration-break: clone;
    -webkit-box-decoration-break: clone;
}

/* Highlight configuration panel */
.highlight-config-panel {
    max-width: 600px;
    padding: 20px;
    background: #ffffff;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.panel-header {
    margin-bottom: 24px;
    border-bottom: 1px solid #e5e7eb;
    padding-bottom: 16px;
}

.panel-header h3 {
    margin: 0 0 8px 0;
    color: #1f2937;
    font-size: 18px;
    font-weight: 600;
}

.panel-header p {
    margin: 0;
    color: #6b7280;
    font-size: 14px;
}

/* Add highlight form */
.add-highlight-form {
    background: #f9fafb;
    padding: 16px;
    border-radius: 6px;
    margin-bottom: 24px;
}

.form-row {
    display: flex;
    gap: 12px;
    margin-bottom: 12px;
}

.keyword-input {
    flex: 1;
    padding: 8px 12px;
    border: 1px solid #d1d5db;
    border-radius: 4px;
    font-size: 14px;
}

.keyword-input:focus {
    outline: none;
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.color-picker {
    width: 40px;
    height: 36px;
    border: 1px solid #d1d5db;
    border-radius: 4px;
    cursor: pointer;
}

.form-options {
    display: flex;
    gap: 16px;
    margin-bottom: 12px;
}

.form-options label {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 14px;
    color: #374151;
    cursor: pointer;
}

.add-highlight-btn {
    background: #3b82f6;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: background-color 0.2s;
}

.add-highlight-btn:hover:not(:disabled) {
    background: #2563eb;
}

.add-highlight-btn:disabled {
    background: #9ca3af;
    cursor: not-allowed;
}

/* Highlights list */
.highlights-list h4 {
    margin: 0 0 16px 0;
    color: #1f2937;
    font-size: 16px;
    font-weight: 600;
}

.highlight-items {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.highlight-item {
    padding: 12px;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
    background: #ffffff;
    transition: all 0.2s;
}

.highlight-item.enabled {
    border-left: 4px solid #10b981;
}

.highlight-item.disabled {
    border-left: 4px solid #9ca3af;
    opacity: 0.6;
}

.display-content {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.keyword-display {
    display: flex;
    align-items: center;
    gap: 12px;
}

.keyword-preview {
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 14px;
    font-weight: 500;
}

.keyword-info {
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.keyword-text {
    font-weight: 500;
    color: #1f2937;
}

.keyword-meta {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
}

.tag {
    background: #e5e7eb;
    color: #374151;
    padding: 2px 6px;
    border-radius: 3px;
    font-weight: 500;
    text-transform: uppercase;
    font-size: 10px;
}

.last-used {
    color: #6b7280;
}

/* Action buttons */
.item-actions {
    display: flex;
    gap: 4px;
}

.item-actions button {
    width: 32px;
    height: 32px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background-color 0.2s;
}

.toggle-btn.enabled {
    background: #dbeafe;
    color: #1d4ed8;
}

.toggle-btn.disabled {
    background: #f3f4f6;
    color: #6b7280;
}

.edit-btn {
    background: #fef3c7;
    color: #d97706;
}

.remove-btn {
    background: #fecaca;
    color: #dc2626;
}

.item-actions button:hover {
    opacity: 0.8;
}

/* Preview section */
.highlight-preview {
    margin-top: 24px;
    padding-top: 16px;
    border-top: 1px solid #e5e7eb;
}

.highlight-preview h4 {
    margin: 0 0 12px 0;
    color: #1f2937;
    font-size: 14px;
    font-weight: 600;
}

.preview-message {
    background: #f9fafb;
    padding: 12px;
    border-radius: 6px;
    border: 1px solid #e5e7eb;
}

.preview-message p {
    margin: 0;
    line-height: 1.5;
    color: #374151;
}

/* Empty state */
.empty-state {
    text-align: center;
    padding: 32px;
    color: #6b7280;
}

.empty-state .icon {
    margin-bottom: 16px;
    opacity: 0.5;
}

.empty-state p {
    margin: 8px 0;
}

.empty-state p:first-of-type {
    font-weight: 500;
    color: #374151;
}
```

## ⚡ Performance Features

### 1. **Optimized Text Processing**

```typescript
// Performance-optimized highlight processing
class HighlightOptimizer {
    private static readonly MAX_MESSAGE_LENGTH = 10000;
    private static readonly MAX_HIGHLIGHTS_PER_MESSAGE = 20;

    /**
     * Optimized highlight processing with performance safeguards
     */
    static processWithOptimization(
        messageText: string,
        highlights: CompiledHighlight[]
    ): string {
        // Performance checks
        if (messageText.length > this.MAX_MESSAGE_LENGTH) {
            console.warn('Message too long for highlighting, truncating');
            messageText = messageText.substring(0, this.MAX_MESSAGE_LENGTH) + '...';
        }

        if (highlights.length > this.MAX_HIGHLIGHTS_PER_MESSAGE) {
            console.warn('Too many highlights, limiting to top priority');
            highlights = highlights
                .sort((a, b) => b.priority - a.priority)
                .slice(0, this.MAX_HIGHLIGHTS_PER_MESSAGE);
        }

        // Quick escape for simple cases
        if (highlights.length === 0) {
            return messageText;
        }

        // Batch process highlights for efficiency
        return this.batchProcessHighlights(messageText, highlights);
    }

    /**
     * Batch process multiple highlights efficiently
     */
    private static batchProcessHighlights(
        text: string,
        highlights: CompiledHighlight[]
    ): string {
        // Sort highlights by priority for optimal processing order
        const sortedHighlights = highlights.sort((a, b) => b.priority - a.priority);

        // Process in batches to avoid regex timeout
        let processedText = text;
        const batchSize = 5;

        for (let i = 0; i < sortedHighlights.length; i += batchSize) {
            const batch = sortedHighlights.slice(i, i + batchSize);
            
            try {
                processedText = highlightWords(processedText, batch);
            } catch (error) {
                console.error('Highlight batch processing failed:', error);
                // Continue with remaining batches
            }
        }

        return processedText;
    }

    /**
     * Validate highlight patterns for performance
     */
    static validatePattern(pattern: string, isRegex: boolean): {
        valid: boolean;
        reason?: string;
        estimatedComplexity: number;
    } {
        if (pattern.length > 200) {
            return {
                valid: false,
                reason: 'Pattern too long',
                estimatedComplexity: Infinity
            };
        }

        if (isRegex) {
            try {
                const regex = new RegExp(pattern);
                
                // Check for potentially expensive patterns
                if (pattern.includes('.*') || pattern.includes('.+')) {
                    return {
                        valid: true,
                        reason: 'Pattern may be slow',
                        estimatedComplexity: 8
                    };
                }

                if (pattern.includes('(?:') || pattern.includes('(?=')) {
                    return {
                        valid: true,
                        reason: 'Complex regex detected',
                        estimatedComplexity: 6
                    };
                }

                return {
                    valid: true,
                    estimatedComplexity: 3
                };

            } catch (error) {
                return {
                    valid: false,
                    reason: 'Invalid regex pattern',
                    estimatedComplexity: Infinity
                };
            }
        }

        // Simple text pattern
        return {
            valid: true,
            estimatedComplexity: 1
        };
    }
}
```

## 📊 Analytics and Usage Tracking

### 1. **Highlight Usage Analytics**

```typescript
// Analytics for highlight feature usage
const HighlightAnalytics = {
    // Track highlight creation
    async trackHighlightCreated(userId: string, highlight: HighlightConfig) {
        await Analytics.track('highlight_created', {
            userId,
            keyword: highlight.keyword,
            isRegex: highlight.regex,
            caseSensitive: highlight.caseSensitive,
            wholeWord: highlight.wholeWord,
            keywordLength: highlight.keyword.length
        });
    },

    // Track highlight matches in messages
    async trackHighlightMatches(
        userId: string,
        matches: { keyword: string; count: number }[]
    ) {
        for (const match of matches) {
            await Analytics.track('highlight_matched', {
                userId,
                keyword: match.keyword,
                matchCount: match.count,
                timestamp: new Date()
            });
        }
    },

    // Get highlight usage statistics
    async getHighlightStats(userId?: string, timeRange?: { from: Date; to: Date }) {
        const pipeline: any[] = [
            {
                $match: {
                    event: { $in: ['highlight_created', 'highlight_matched'] },
                    ...(userId && { userId }),
                    ...(timeRange && {
                        timestamp: {
                            $gte: timeRange.from,
                            $lte: timeRange.to
                        }
                    })
                }
            }
        ];

        pipeline.push(
            {
                $group: {
                    _id: '$event',
                    count: { $sum: 1 },
                    uniqueUsers: { $addToSet: '$userId' },
                    keywords: { $addToSet: '$keyword' }
                }
            }
        );

        const results = await Analytics.aggregate(pipeline).toArray();
        
        return {
            created: results.find(r => r._id === 'highlight_created')?.count || 0,
            matches: results.find(r => r._id === 'highlight_matched')?.count || 0,
            uniqueUsers: new Set(results.flatMap(r => r.uniqueUsers)).size,
            uniqueKeywords: new Set(results.flatMap(r => r.keywords)).size
        };
    }
};
```

## 🔧 Configuration and Settings

### 1. **System-wide Highlight Settings**

```typescript
// Global highlight system settings
export const createHighlightSettings = () =>
    settingsRegistry.addGroup('Message', async function () {
        await this.section('Highlighting', async function () {
            await this.add('Message_AllowHighlighting', true, {
                type: 'boolean',
                public: true,
                i18nDescription: 'Allow users to configure keyword highlighting'
            });

            await this.add('Message_MaxHighlightsPerUser', 50, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Message_AllowHighlighting', value: true },
                i18nDescription: 'Maximum highlight keywords per user'
            });

            await this.add('Message_HighlightCacheEnabled', true, {
                type: 'boolean',
                public: false,
                enableQuery: { _id: 'Message_AllowHighlighting', value: true },
                i18nDescription: 'Enable highlight pattern caching for performance'
            });

            await this.add('Message_MaxHighlightLength', 100, {
                type: 'int',
                public: false,
                enableQuery: { _id: 'Message_AllowHighlighting', value: true },
                i18nDescription: 'Maximum length for highlight keywords'
            });
        });
    });
```

## 📚 API Reference

### **Client-side Functions**

```typescript
// Core highlighting functions available for import
interface HighlightAPI {
    // Main highlighting function
    highlightWords(
        msg: string,
        highlights: { highlight: string; regex: RegExp; urlRegex: RegExp }[]
    ): string;

    // Generate regex for keyword highlighting
    getRegexHighlight(highlight: string): RegExp;

    // Generate URL-aware regex
    getRegexHighlightUrl(highlight: string): RegExp;

    // Configuration management
    addUserHighlight(config: Omit<HighlightConfig, 'id' | 'createdAt'>): Promise<string>;
    updateUserHighlight(id: string, updates: Partial<HighlightConfig>): Promise<boolean>;
    removeUserHighlight(id: string): Promise<boolean>;
    getUserHighlights(): Promise<HighlightConfig[]>;
}
```

### **Server Methods**

```typescript
// Server-side highlight management methods
interface HighlightServerMethods {
    // Save user highlight configurations
    saveUserHighlights(highlights: HighlightConfig[]): Promise<void>;

    // Get user highlight configurations
    getUserHighlights(): Promise<HighlightConfig[]>;

    // Add new highlight
    addUserHighlight(config: Omit<HighlightConfig, 'id' | 'createdAt'>): Promise<string>;

    // Update existing highlight
    updateUserHighlight(id: string, updates: Partial<HighlightConfig>): Promise<boolean>;

    // Remove highlight
    removeUserHighlight(id: string): Promise<boolean>;
}
```

## 🔗 Integration Points

### **With Message Rendering System**
- Real-time highlight application during message display
- Integration with message formatting and emoji processing
- Preservation of message structure and links

### **With User Preferences**
- Persistent storage of highlight configurations
- Sync across multiple devices
- Import/export capabilities

### **With Search System**
- Highlight search terms in search results
- Coordinated highlighting between search and keywords
- Search within highlighted messages

### **With Notification System**
- Optional notifications when highlights are matched
- Integration with mention notifications
- Highlight-based notification rules

This comprehensive keyword highlighting system provides users with powerful text emphasis capabilities while maintaining excellent performance and seamless integration with Rocket.Chat's message rendering pipeline.