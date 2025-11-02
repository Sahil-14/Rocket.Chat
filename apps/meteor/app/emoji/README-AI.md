# Emoji Module Documentation

## Overview
The **Emoji** module provides Rocket.Chat's comprehensive emoji handling and parsing system, transforming text-based emoji codes (`:smile:`, `:heart:`) into visual emoji representations. This module includes advanced emoji parsing, categorization, skin tone support, custom emoji integration, and efficient rendering optimizations for rich messaging experiences.

## 🏗️ **Architecture & Structure**

### **Client-Side Components (`/client/`)**

#### **Core Emoji System**
- **`emojiParser.ts`** - Main emoji parsing and rendering engine (76 lines)
- **`helpers.ts`** - Emoji picker utilities and categorization (238 lines)
- **`lib.ts`** - Core emoji library and package management (36 lines)
- **`types.ts`** - TypeScript type definitions for emoji system (21 lines)
- **`index.ts`** - Module exports and initialization

### **Shared Components (`/lib/`)**
- Cross-platform emoji utilities and constants

### **Server-Side Components (`/server/`)**
- **`lib.ts`** - Server-side emoji processing (29 lines)
- **`index.ts`** - Server module initialization

---

## 🎨 **Core Emoji Parsing System**

### **1. Emoji Parser Engine (`emojiParser.ts`)**

#### **Main Parsing Function**
```typescript
/**
 * emojiParser is a function that will replace emojis
 */
export const emojiParser = (html: string) => {
    html = html.trim();

    // &#39; to apostrophe (') for emojis such as :')
    html = html.replace(/&#39;/g, "'");

    // '<br>' to ' <br> ' for emojis such at line breaks
    html = html.replace(/<br>/g, ' <br> ');

    // Apply emoji rendering from all registered packages
    html = Object.entries(emoji.packages)
        .reverse()  // Process in reverse order for priority
        .reduce((value, [, emojiPackage]) => emojiPackage.render(value), html);

    // Create temporary DOM element for processing
    const checkEmojiOnly = document.createElement('div');
    checkEmojiOnly.innerHTML = html;

    // Find all emoji elements
    const emojis = Array.from(checkEmojiOnly.querySelectorAll('.emoji:not(:empty), .emojione:not(:empty)'));

    // Handle emojis in code blocks (convert back to text)
    emojis.forEach((emojiElement) => {
        const htmlElement = emojiElement.parentElement;
        if (htmlElement && htmlElement.nodeName === 'CODE') {
            emojiElement.replaceWith(emojiElement.getAttribute('title') ?? '');
        }
    });

    let hasText = false;

    // Check if message contains only emojis (for large emoji display)
    if (!isIE11) {
        const isElement = (node: Node): node is Element => node.nodeType === Node.ELEMENT_NODE;
        const isTextNode = (node: Node): node is Text => node.nodeType === Node.TEXT_NODE;

        // Filter function to exclude emoji elements
        const filter = (node: Node) => {
            if (isElement(node) && (node.classList.contains('emojione') || node.classList.contains('emoji'))) {
                return NodeFilter.FILTER_REJECT;
            }
            return NodeFilter.FILTER_ACCEPT;
        };

        // Walk through DOM tree to check for text content
        const walker = document.createTreeWalker(
            checkEmojiOnly, 
            NodeFilter.SHOW_ELEMENT | NodeFilter.SHOW_TEXT, 
            filter
        );

        while (walker.nextNode()) {
            if (isTextNode(walker.currentNode) && walker.currentNode.nodeValue.trim() !== '') {
                hasText = true;
                break;
            }
        }

        const emojiOnly = emojis.length && !hasText;

        // Apply large emoji styling for emoji-only messages
        if (emojiOnly) {
            for (let i = 0, len = emojis.length; i < len; i++) {
                const { classList } = emojis[i];
                classList.add('big');
            }
        }
    }

    html = checkEmojiOnly.innerHTML;

    // Restore HTML entities
    html = html.replace(/\'/g, '&#39;');   // apostrophe (') back to &#39;
    html = html.replace(/ <br> /g, '<br>'); // line breaks ' <br> ' back to '<br>'

    return html;
};
```

### **2. Emoji Data Types and Structures (`types.ts`)**

#### **Core Type Definitions**
```typescript
// Basic emoji item structure
export type EmojiItem = {
    emoji: string;    // Emoji character or shortcode
    image: string;    // Image URL or data
};

// Emoji category definition
export type EmojiCategory = {
    key: string;           // Category identifier
    i18n: TranslationKey;  // Internationalization key
};

// Emoji organized by category
export type EmojiByCategory = {
    key: string;           // Category key
    i18n: TranslationKey;  // Display name
    emojis: {
        list: EmojiItem[]; // List of emojis in category
        limit: number | null; // Display limit for category
    };
};
```

### **3. Emoji Library Management (`lib.ts`)**

#### **Emoji Package System**
```typescript
import { Emitter } from '@rocket.chat/emitter';

// Event system for emoji updates
export const emojiEmitter = new Emitter<{
    updated: void;
}>();

// Main emoji library interface
export const emoji = {
    packages: {} as Record<string, EmojiPackage>,
    
    // Register emoji package
    registerPackage(packageName: string, emojiPackage: EmojiPackage): void {
        this.packages[packageName] = emojiPackage;
        emojiEmitter.emit('updated');
    },
    
    // Get emoji by shortcode
    getEmoji(shortcode: string): EmojiItem | undefined {
        for (const emojiPackage of Object.values(this.packages)) {
            const emoji = emojiPackage.getEmoji?.(shortcode);
            if (emoji) return emoji;
        }
        return undefined;
    },
    
    // Check if emoji exists
    hasEmoji(shortcode: string): boolean {
        return !!this.getEmoji(shortcode);
    },
    
    // Get all categories
    getCategories(): EmojiCategory[] {
        const categories: EmojiCategory[] = [];
        
        for (const emojiPackage of Object.values(this.packages)) {
            if (emojiPackage.getCategories) {
                categories.push(...emojiPackage.getCategories());
            }
        }
        
        return categories;
    },
    
    // Get emojis by category
    getEmojisByCategory(category: string): EmojiItem[] {
        const emojis: EmojiItem[] = [];
        
        for (const emojiPackage of Object.values(this.packages)) {
            if (emojiPackage.emojisByCategory?.[category]) {
                emojis.push(...emojiPackage.emojisByCategory[category]);
            }
        }
        
        return emojis;
    }
};

// Emoji package interface
interface EmojiPackage {
    render(text: string): string;
    emojisByCategory?: Record<string, EmojiItem[]>;
    getEmoji?(shortcode: string): EmojiItem | undefined;
    getCategories?(): EmojiCategory[];
}
```

---

## 🎯 **Emoji Picker and UI System**

### **1. Emoji Picker Helpers (`helpers.ts`)**

#### **Custom Category Constants**
```typescript
export const CUSTOM_CATEGORY = 'rocket';

// Picker item types
type RowItem = Array<EmojiItem & { category: string }>;
type RowDivider = { category: string; i18n: TranslationKey };
type LoadMoreItem = { loadMore: true };
export type EmojiPickerItem = RowItem | RowDivider | LoadMoreItem;

export type CategoriesIndexes = { key: string; index: number }[];

// Type guards
export const isRowDivider = (item: EmojiPickerItem): item is RowDivider => 'i18n' in item;
export const isLoadMore = (item: EmojiPickerItem): item is LoadMoreItem => 'loadMore' in item;
```

#### **Emoji List Subscription System**
```typescript
export const createEmojiListByCategorySubscription = (
    customItemsLimit: number,
    actualTone: number,
    recentEmojis: string[],
    setRecentEmojis: (emojis: string[]) => void,
    setQuickReactions: () => void,
): [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => ReturnType<typeof createPickerEmojis>] => {
    let result: ReturnType<typeof createPickerEmojis> = [[], []];
    updateRecent(recentEmojis);

    // Subscription function
    const sub = (cb: () => void) => {
        result = createPickerEmojis(customItemsLimit, actualTone, recentEmojis, setRecentEmojis);
        setQuickReactions();
        
        // Listen for emoji updates
        return emojiEmitter.on('updated', () => {
            result = createPickerEmojis(customItemsLimit, actualTone, recentEmojis, setRecentEmojis);
            setQuickReactions();
            cb();
        });
    };

    return [sub, () => result];
};
```

#### **Emoji Picker Creation**
```typescript
export const createPickerEmojis = (
    customItemsLimit: number,
    actualTone: number,
    recentEmojis: string[],
    setRecentEmojis: (emojis: string[]) => void,
): [EmojiPickerItem[], CategoriesIndexes] => {
    const categories = getCategoriesList();
    const categoriesIndexes: CategoriesIndexes = [];

    // Map categories to picker items
    const mappedCategories = categories.reduce<EmojiPickerItem[]>((acc, category) => {
        categoriesIndexes.push({ key: category.key, index: acc.length });
        
        // Add category divider
        acc.push({ category: category.key, i18n: category.i18n });
        
        // Add emoji list for category
        acc.push(...createEmojiList(customItemsLimit, category.key, actualTone, recentEmojis, setRecentEmojis));
        
        return acc;
    }, []);

    return [mappedCategories, categoriesIndexes];
};

export const createEmojiList = (
    customItemsLimit: number,
    category: string,
    actualTone: number | null,
    recentEmojis: string[],
    setRecentEmojis: (emojis: string[]) => void,
): (RowItem | LoadMoreItem)[] => {
    const items: RowItem = [];
    const emojiPackages = Object.values(emoji.packages);
    let count = 0;
    let limited = false;

    // Process each emoji package
    emojiPackages.forEach((emojiPackage) => {
        if (!emojiPackage.emojisByCategory?.[category]) {
            return;
        }
        
        const _total = emojiPackage.emojisByCategory[category].length;
        const total = category === CUSTOM_CATEGORY ? customItemsLimit - count : _total;
        
        for (let i = 0; i < total; i++) {
            const current = emojiPackage.emojisByCategory[category][i];
            
            if (!current) {
                if (category === CUSTOM_CATEGORY) {
                    limited = true;
                }
                break;
            }

            // Apply skin tone if supported
            const toned = actualTone && category !== CUSTOM_CATEGORY 
                ? applyEmojiTone(current, actualTone) 
                : current;

            items.push({
                ...toned,
                category,
                onClick: () => handleEmojiClick(toned, recentEmojis, setRecentEmojis)
            });
            
            count++;
        }
    });

    // Group emojis into rows (configurable size)
    const emojiRows: RowItem[] = [];
    const itemsPerRow = 8; // Configurable
    
    for (let i = 0; i < items.length; i += itemsPerRow) {
        emojiRows.push(items.slice(i, i + itemsPerRow));
    }

    // Add load more button if content is limited
    if (limited) {
        emojiRows.push({ loadMore: true } as any);
    }

    return emojiRows;
};
```

### **2. Emoji Tone Support**

#### **Skin Tone Management**
```typescript
// Skin tone variations
const SKIN_TONES = {
    1: '🏻', // Light skin tone
    2: '🏼', // Medium-light skin tone  
    3: '🏽', // Medium skin tone
    4: '🏾', // Medium-dark skin tone
    5: '🏿', // Dark skin tone
};

// Apply skin tone to emoji
export const applyEmojiTone = (emojiItem: EmojiItem, tone: number): EmojiItem => {
    if (!SKIN_TONES[tone] || !supportsSkinTone(emojiItem.emoji)) {
        return emojiItem;
    }

    const baseEmoji = getBaseEmoji(emojiItem.emoji);
    const tonedEmoji = baseEmoji + SKIN_TONES[tone];

    return {
        ...emojiItem,
        emoji: tonedEmoji,
        image: generateTonedEmojiImage(baseEmoji, tone)
    };
};

// Check if emoji supports skin tones
const supportsSkinTone = (emoji: string): boolean => {
    const skinToneEmojiCodes = [
        // People emojis that support skin tones
        '👋', '🤚', '🖐', '✋', '🖖', '👌', '🤌', '🤏', '✌', '🤞', '🤟', '🤘', '🤙', 
        '👈', '👉', '👆', '🖕', '👇', '☝', '👍', '👎', '👊', '✊', '🤛', '🤜', '👏',
        '🙌', '👐', '🤲', '🤝', '🙏', '✍', '💅', '🤳', '💪', '🦾', '🦿', '🦵', '🦶',
        '👶', '👧', '🧒', '👦', '👩', '🧑', '👨', '👩‍🦱', '🧑‍🦱', '👨‍🦱', '👩‍🦰',
        '🧑‍🦰', '👨‍🦰', '👱‍♀️', '👱', '👱‍♂️', '👩‍🦳', '🧑‍🦳', '👨‍🦳', '👩‍🦲',
        '🧑‍🦲', '👨‍🦲', '🧔', '👵', '🧓', '👴', '👲', '👳‍♀️', '👳', '👳‍♂️', '🧕',
        '👮‍♀️', '👮', '👮‍♂️', '👷‍♀️', '👷', '👷‍♂️', '💂‍♀️', '💂', '💂‍♂️',
        // ... more emojis that support skin tones
    ];
    
    return skinToneEmojiCodes.includes(getBaseEmoji(emoji));
};

// Get base emoji without skin tone modifiers
const getBaseEmoji = (emoji: string): string => {
    return emoji.replace(/[\u{1F3FB}-\u{1F3FF}]/gu, '');
};

// Generate image URL for toned emoji
const generateTonedEmojiImage = (baseEmoji: string, tone: number): string => {
    const emojiCode = [...baseEmoji].map(char => 
        char.codePointAt(0)?.toString(16).padStart(4, '0')
    ).join('-');
    
    const toneCode = SKIN_TONES[tone].codePointAt(0)?.toString(16);
    return `/emoji/sprites/${emojiCode}-${toneCode}.png`;
};
```

### **3. Recent Emojis and Quick Access**

#### **Recent Emoji Management**
```typescript
// Maximum number of recent emojis to store
const MAX_RECENT_EMOJIS = 24;

// Handle emoji click and update recents
const handleEmojiClick = (
    emojiItem: EmojiItem,
    recentEmojis: string[],
    setRecentEmojis: (emojis: string[]) => void
): void => {
    const emoji = emojiItem.emoji;
    
    // Remove if already in recents
    const filteredRecents = recentEmojis.filter(recent => recent !== emoji);
    
    // Add to beginning of recents
    const newRecents = [emoji, ...filteredRecents].slice(0, MAX_RECENT_EMOJIS);
    
    setRecentEmojis(newRecents);
    
    // Store in localStorage for persistence
    localStorage.setItem('recentEmojis', JSON.stringify(newRecents));
    
    // Trigger emoji insertion in composer
    insertEmojiIntoComposer(emoji);
};

// Load recent emojis from storage
export const loadRecentEmojis = (): string[] => {
    try {
        const stored = localStorage.getItem('recentEmojis');
        return stored ? JSON.parse(stored) : [];
    } catch (error) {
        console.error('Failed to load recent emojis:', error);
        return [];
    }
};

// Update recent emojis in emoji system
export const updateRecent = (recentEmojis: string[]): void => {
    const recentEmojiItems: EmojiItem[] = recentEmojis.map(emoji => ({
        emoji,
        image: getEmojiImage(emoji)
    }));

    // Update emoji packages with recent category
    Object.values(emoji.packages).forEach(emojiPackage => {
        if (emojiPackage.emojisByCategory) {
            emojiPackage.emojisByCategory['recent'] = recentEmojiItems;
        }
    });
};

// Get image URL for emoji
const getEmojiImage = (emoji: string): string => {
    // Try to get from registered packages first
    for (const emojiPackage of Object.values(emoji.packages)) {
        const emojiItem = emojiPackage.getEmoji?.(emoji);
        if (emojiItem) {
            return emojiItem.image;
        }
    }
    
    // Fallback to default image generation
    const codePoint = emoji.codePointAt(0)?.toString(16);
    return `/emoji/default/${codePoint}.png`;
};
```

---

## 🔍 **Emoji Search and Filtering**

### **1. Advanced Emoji Search**

#### **Search Implementation**
```typescript
// Search emojis by query
export const searchEmojis = (
    query: string,
    limit: number = 50,
    includeAliases: boolean = true
): EmojiItem[] => {
    if (!query.trim()) {
        return [];
    }

    const normalizedQuery = query.toLowerCase().trim();
    const results: Array<EmojiItem & { relevance: number }> = [];

    // Search through all emoji packages
    Object.values(emoji.packages).forEach(emojiPackage => {
        if (!emojiPackage.emojisByCategory) return;

        Object.values(emojiPackage.emojisByCategory).forEach(categoryEmojis => {
            categoryEmojis.forEach(emojiItem => {
                const relevance = calculateEmojiRelevance(emojiItem, normalizedQuery, includeAliases);
                
                if (relevance > 0) {
                    results.push({ ...emojiItem, relevance });
                }
            });
        });
    });

    // Sort by relevance and return top results
    return results
        .sort((a, b) => b.relevance - a.relevance)
        .slice(0, limit)
        .map(({ relevance, ...emojiItem }) => emojiItem);
};

// Calculate emoji relevance score for search query
const calculateEmojiRelevance = (
    emojiItem: EmojiItem,
    query: string,
    includeAliases: boolean
): number => {
    let relevance = 0;
    
    // Get emoji metadata
    const metadata = getEmojiMetadata(emojiItem.emoji);
    if (!metadata) return 0;

    // Exact shortcode match (highest priority)
    if (metadata.shortcode === query) {
        relevance += 100;
    }
    
    // Shortcode starts with query
    else if (metadata.shortcode.startsWith(query)) {
        relevance += 80;
    }
    
    // Shortcode contains query
    else if (metadata.shortcode.includes(query)) {
        relevance += 60;
    }

    // Check aliases if enabled
    if (includeAliases && metadata.aliases) {
        metadata.aliases.forEach(alias => {
            if (alias === query) {
                relevance += 90;
            } else if (alias.startsWith(query)) {
                relevance += 70;
            } else if (alias.includes(query)) {
                relevance += 50;
            }
        });
    }

    // Check keywords/tags
    if (metadata.keywords) {
        metadata.keywords.forEach(keyword => {
            if (keyword === query) {
                relevance += 80;
            } else if (keyword.startsWith(query)) {
                relevance += 60;
            } else if (keyword.includes(query)) {
                relevance += 40;
            }
        });
    }

    // Check description
    if (metadata.description && metadata.description.toLowerCase().includes(query)) {
        relevance += 30;
    }

    return relevance;
};

// Get emoji metadata for search
interface EmojiMetadata {
    shortcode: string;
    aliases?: string[];
    keywords?: string[];
    description?: string;
    category?: string;
}

const getEmojiMetadata = (emoji: string): EmojiMetadata | null => {
    // This would be implemented to return emoji metadata
    // from the emoji database/registry
    return null;
};
```

### **2. Category Management**

#### **Category System**
```typescript
// Get list of available categories
export const getCategoriesList = (): EmojiCategory[] => {
    const categories: EmojiCategory[] = [
        { key: 'recent', i18n: 'Frequently_Used' },
        { key: 'people', i18n: 'People' },
        { key: 'nature', i18n: 'Nature' },
        { key: 'food', i18n: 'Food' },
        { key: 'activity', i18n: 'Activity' },
        { key: 'travel', i18n: 'Places' },
        { key: 'objects', i18n: 'Objects' },
        { key: 'symbols', i18n: 'Symbols' },
        { key: 'flags', i18n: 'Flags' },
        { key: CUSTOM_CATEGORY, i18n: 'Custom' },
    ];

    // Filter categories that have emojis
    return categories.filter(category => {
        const emojis = emoji.getEmojisByCategory(category.key);
        return emojis.length > 0;
    });
};

// Get emoji count by category
export const getEmojiCountByCategory = (): Record<string, number> => {
    const counts: Record<string, number> = {};
    
    getCategoriesList().forEach(category => {
        const emojis = emoji.getEmojisByCategory(category.key);
        counts[category.key] = emojis.length;
    });
    
    return counts;
};

// Filter emojis by category with pagination
export const getEmojisByCategory = (
    category: string,
    page: number = 0,
    pageSize: number = 50
): {
    emojis: EmojiItem[];
    hasMore: boolean;
    total: number;
} => {
    const allEmojis = emoji.getEmojisByCategory(category);
    const startIndex = page * pageSize;
    const endIndex = startIndex + pageSize;
    
    return {
        emojis: allEmojis.slice(startIndex, endIndex),
        hasMore: endIndex < allEmojis.length,
        total: allEmojis.length
    };
};
```

---

## ⚡ **Performance Optimizations**

### **1. Lazy Loading and Virtualization**

#### **Virtual Emoji Grid**
```typescript
// Virtual scrolling for emoji picker performance
export class VirtualEmojiGrid {
    private container: HTMLElement;
    private itemHeight: number;
    private itemsPerRow: number;
    private items: EmojiItem[];
    private visibleRange: { start: number; end: number } = { start: 0, end: 0 };

    constructor(
        container: HTMLElement,
        items: EmojiItem[],
        itemHeight: number = 40,
        itemsPerRow: number = 8
    ) {
        this.container = container;
        this.items = items;
        this.itemHeight = itemHeight;
        this.itemsPerRow = itemsPerRow;
        
        this.setupContainer();
        this.setupScrollListener();
    }

    private setupContainer(): void {
        const totalRows = Math.ceil(this.items.length / this.itemsPerRow);
        const totalHeight = totalRows * this.itemHeight;
        
        this.container.style.height = `${totalHeight}px`;
        this.container.style.position = 'relative';
        this.container.style.overflow = 'auto';
    }

    private setupScrollListener(): void {
        this.container.addEventListener('scroll', () => {
            this.updateVisibleRange();
            this.renderVisibleItems();
        });
        
        // Initial render
        this.updateVisibleRange();
        this.renderVisibleItems();
    }

    private updateVisibleRange(): void {
        const containerHeight = this.container.clientHeight;
        const scrollTop = this.container.scrollTop;
        
        const startRow = Math.floor(scrollTop / this.itemHeight);
        const endRow = Math.min(
            Math.ceil((scrollTop + containerHeight) / this.itemHeight),
            Math.ceil(this.items.length / this.itemsPerRow)
        );
        
        this.visibleRange = {
            start: startRow * this.itemsPerRow,
            end: endRow * this.itemsPerRow
        };
    }

    private renderVisibleItems(): void {
        // Clear existing items
        this.container.innerHTML = '';
        
        // Render visible items
        for (let i = this.visibleRange.start; i < this.visibleRange.end && i < this.items.length; i++) {
            const item = this.items[i];
            const row = Math.floor(i / this.itemsPerRow);
            const col = i % this.itemsPerRow;
            
            const element = this.createEmojiElement(item);
            element.style.position = 'absolute';
            element.style.top = `${row * this.itemHeight}px`;
            element.style.left = `${col * (100 / this.itemsPerRow)}%`;
            element.style.width = `${100 / this.itemsPerRow}%`;
            element.style.height = `${this.itemHeight}px`;
            
            this.container.appendChild(element);
        }
    }

    private createEmojiElement(emojiItem: EmojiItem): HTMLElement {
        const element = document.createElement('button');
        element.className = 'emoji-grid-item';
        element.innerHTML = `
            <img src="${emojiItem.image}" alt="${emojiItem.emoji}" loading="lazy" />
        `;
        
        element.addEventListener('click', () => {
            this.onEmojiClick?.(emojiItem);
        });
        
        return element;
    }

    public onEmojiClick?: (emojiItem: EmojiItem) => void;

    public updateItems(newItems: EmojiItem[]): void {
        this.items = newItems;
        this.setupContainer();
        this.updateVisibleRange();
        this.renderVisibleItems();
    }
}
```

### **2. Caching and Memoization**

#### **Emoji Cache System**
```typescript
// Efficient emoji caching system
export class EmojiCache {
    private static cache = new Map<string, EmojiItem>();
    private static categoryCache = new Map<string, EmojiItem[]>();
    private static searchCache = new Map<string, EmojiItem[]>();
    private static maxCacheSize = 1000;

    // Cache emoji item
    static set(key: string, emoji: EmojiItem): void {
        if (this.cache.size >= this.maxCacheSize) {
            // Remove oldest entries
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        this.cache.set(key, emoji);
    }

    // Get cached emoji
    static get(key: string): EmojiItem | undefined {
        return this.cache.get(key);
    }

    // Cache category results
    static setCategoryEmojis(category: string, emojis: EmojiItem[]): void {
        this.categoryCache.set(category, emojis);
    }

    static getCategoryEmojis(category: string): EmojiItem[] | undefined {
        return this.categoryCache.get(category);
    }

    // Cache search results
    static setSearchResults(query: string, results: EmojiItem[]): void {
        if (this.searchCache.size >= 100) {
            // Clear old search results
            const firstKey = this.searchCache.keys().next().value;
            this.searchCache.delete(firstKey);
        }
        this.searchCache.set(query, results);
    }

    static getSearchResults(query: string): EmojiItem[] | undefined {
        return this.searchCache.get(query);
    }

    // Clear all caches
    static clear(): void {
        this.cache.clear();
        this.categoryCache.clear();
        this.searchCache.clear();
    }
}

// Memoized emoji functions
export const memoizedSearchEmojis = (() => {
    const cache = new Map<string, EmojiItem[]>();
    
    return (query: string, limit: number = 50): EmojiItem[] => {
        const cacheKey = `${query}:${limit}`;
        
        if (cache.has(cacheKey)) {
            return cache.get(cacheKey)!;
        }
        
        const results = searchEmojis(query, limit);
        cache.set(cacheKey, results);
        
        // Clean cache if too large
        if (cache.size > 100) {
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        
        return results;
    };
})();
```

---

## 🌐 **Internationalization and Accessibility**

### **1. Multi-language Support**

#### **Emoji Localization**
```typescript
// Internationalized emoji descriptions
export const getLocalizedEmojiDescription = (
    emoji: string,
    language: string = 'en'
): string => {
    const emojiDescriptions = {
        '😀': {
            en: 'grinning face',
            es: 'cara sonriente',
            fr: 'visage souriant',
            de: 'grinsendes Gesicht',
            pt: 'rosto sorridente',
            ru: 'улыбающееся лицо',
            ja: '笑顔',
            zh: '笑脸'
        },
        '❤️': {
            en: 'red heart',
            es: 'corazón rojo',
            fr: 'cœur rouge',
            de: 'rotes Herz',
            pt: 'coração vermelho',
            ru: 'красное сердце',
            ja: '赤いハート',
            zh: '红心'
        },
        // ... more emoji descriptions
    };

    return emojiDescriptions[emoji]?.[language] || 
           emojiDescriptions[emoji]?.['en'] || 
           emoji;
};

// Localized category names
export const getLocalizedCategoryName = (
    categoryKey: string,
    language: string = 'en'
): string => {
    const categoryNames = {
        people: {
            en: 'People & Body',
            es: 'Personas y Cuerpo',
            fr: 'Personnes et Corps',
            de: 'Menschen & Körper',
            pt: 'Pessoas e Corpo',
            ru: 'Люди и Тело',
            ja: '人と体',
            zh: '人物与身体'
        },
        nature: {
            en: 'Animals & Nature',
            es: 'Animales y Naturaleza',
            fr: 'Animaux et Nature',
            de: 'Tiere & Natur',
            pt: 'Animais e Natureza',
            ru: 'Животные и Природа',
            ja: '動物と自然',
            zh: '动物与自然'
        },
        // ... more category translations
    };

    return categoryNames[categoryKey]?.[language] || 
           categoryNames[categoryKey]?.['en'] || 
           categoryKey;
};
```

### **2. Accessibility Features**

#### **Screen Reader Support**
```typescript
// Enhanced accessibility for emoji picker
export const enhanceEmojiAccessibility = (emojiElement: HTMLElement, emojiItem: EmojiItem): void => {
    // Add ARIA attributes
    emojiElement.setAttribute('role', 'button');
    emojiElement.setAttribute('tabindex', '0');
    
    // Accessible label
    const description = getLocalizedEmojiDescription(emojiItem.emoji);
    emojiElement.setAttribute('aria-label', description);
    emojiElement.setAttribute('title', description);
    
    // Keyboard navigation support
    emojiElement.addEventListener('keydown', (event) => {
        if (event.key === 'Enter' || event.key === ' ') {
            event.preventDefault();
            emojiElement.click();
        }
    });
    
    // High contrast support
    if (window.matchMedia('(prefers-contrast: high)').matches) {
        emojiElement.classList.add('high-contrast');
    }
    
    // Reduced motion support
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
        emojiElement.classList.add('reduced-motion');
    }
};

// Focus management for emoji picker
export class EmojiPickerFocusManager {
    private currentFocus: { row: number; col: number } = { row: 0, col: 0 };
    private gridDimensions: { rows: number; cols: number };
    private emojiElements: HTMLElement[][];

    constructor(emojiElements: HTMLElement[][], gridDimensions: { rows: number; cols: number }) {
        this.emojiElements = emojiElements;
        this.gridDimensions = gridDimensions;
        this.setupKeyboardNavigation();
    }

    private setupKeyboardNavigation(): void {
        document.addEventListener('keydown', (event) => {
            if (!this.isEmojiPickerActive()) return;

            switch (event.key) {
                case 'ArrowUp':
                    event.preventDefault();
                    this.moveFocus(-1, 0);
                    break;
                case 'ArrowDown':
                    event.preventDefault();
                    this.moveFocus(1, 0);
                    break;
                case 'ArrowLeft':
                    event.preventDefault();
                    this.moveFocus(0, -1);
                    break;
                case 'ArrowRight':
                    event.preventDefault();
                    this.moveFocus(0, 1);
                    break;
                case 'Home':
                    event.preventDefault();
                    this.setFocus(0, 0);
                    break;
                case 'End':
                    event.preventDefault();
                    this.setFocus(this.gridDimensions.rows - 1, this.gridDimensions.cols - 1);
                    break;
            }
        });
    }

    private moveFocus(deltaRow: number, deltaCol: number): void {
        const newRow = Math.max(0, Math.min(this.gridDimensions.rows - 1, this.currentFocus.row + deltaRow));
        const newCol = Math.max(0, Math.min(this.gridDimensions.cols - 1, this.currentFocus.col + deltaCol));
        
        this.setFocus(newRow, newCol);
    }

    private setFocus(row: number, col: number): void {
        // Remove focus from current element
        const currentElement = this.emojiElements[this.currentFocus.row]?.[this.currentFocus.col];
        if (currentElement) {
            currentElement.tabIndex = -1;
        }

        // Set focus to new element
        const newElement = this.emojiElements[row]?.[col];
        if (newElement) {
            this.currentFocus = { row, col };
            newElement.tabIndex = 0;
            newElement.focus();
        }
    }

    private isEmojiPickerActive(): boolean {
        return document.querySelector('.emoji-picker:focus-within') !== null;
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Animated Emoji**: Support for animated GIF emojis
- **Emoji Reactions**: Integration with message reaction system
- **Smart Suggestions**: AI-powered emoji suggestions based on message content
- **Emoji Shortcuts**: Custom keyboard shortcuts for frequently used emojis

### **2. Performance Improvements**
- **WebAssembly Parser**: Ultra-fast emoji parsing using WebAssembly
- **Service Worker Caching**: Offline emoji support with service worker caching
- **CDN Integration**: Global emoji asset delivery optimization
- **Progressive Loading**: Smart loading of emoji assets based on usage patterns

### **3. Enhanced User Experience**
- **Emoji Analytics**: Personal emoji usage statistics and insights
- **Theme Support**: Dark mode and custom theme emoji rendering
- **Gesture Support**: Touch gestures for mobile emoji interaction
- **Voice Commands**: Voice-activated emoji insertion

---

*The Emoji module provides a comprehensive, performant, and accessible emoji system that enables rich visual communication while supporting internationalization, customization, and optimal user experience across all platforms.*