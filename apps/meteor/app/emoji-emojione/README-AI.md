# EmojiOne Integration Module Documentation

## Overview
The **EmojiOne Integration** module provides Rocket.Chat's comprehensive integration with the EmojiOne emoji library (now JoyPixels), offering a rich collection of standardized emojis with consistent visual representation. This module handles emoji rendering, sprite generation, category management, and skin tone support for a unified emoji experience across all platforms.

## 🏗️ **Architecture & Structure**

### **Library Components (`/lib/`)**
- **`getEmojiConfig.ts`** - Main emoji configuration and data (282 lines)
- **`emojiPicker.ts`** - Comprehensive emoji picker data (1952 lines)
- **`generateEmojiIndex.mjs`** - Build-time emoji index generation (183 lines)
- **`emojione.tpl`** - Template for emoji rendering (31 lines)
- **`isSetNotNull.ts`** - Utility for null checking (11 lines)

### **Server-Side Components (`/server/`)**
- **`lib.ts`** - Server-side EmojiOne integration (46 lines)
- **`callbacks.ts`** - Server callback registration (14 lines)
- **`index.ts`** - Server module initialization

### **Client-Side Components (`/client/`)**
- Client-side emoji rendering and integration

### **Documentation**
- **`README.md`** - Update and sprite generation instructions

---

## 🎨 **EmojiOne Configuration System**

### **1. Core Emoji Configuration (`getEmojiConfig.ts`)**

#### **Emoji Data Structure**
```typescript
// EmojiOne emoji configuration
interface EmojiOneConfig {
    unicode: string;           // Unicode representation
    shortname: string;         // Short name (e.g., ":smile:")
    category: string;          // Emoji category
    emoji_order: number;       // Display order
    skin_variations?: {        // Skin tone variants
        [tone: string]: {
            unicode: string;
            shortname: string;
        };
    };
    keywords?: string[];       // Search keywords
    ascii?: string[];          // ASCII representations
}

// Emoji categories
const EMOJI_CATEGORIES = {
    people: 'People & Body',
    nature: 'Animals & Nature', 
    food: 'Food & Drink',
    activity: 'Activities',
    travel: 'Travel & Places',
    objects: 'Objects',
    symbols: 'Symbols',
    flags: 'Flags',
    modifier: 'Skin Tones'
};

// Skin tone modifiers
const SKIN_TONES = {
    '1f3fb': 'light skin tone',
    '1f3fc': 'medium-light skin tone',
    '1f3fd': 'medium skin tone', 
    '1f3fe': 'medium-dark skin tone',
    '1f3ff': 'dark skin tone'
};
```

#### **Main Configuration Export**
```typescript
export const getEmojiConfig = (): {
    emojisByCategory: Record<string, EmojiOneConfig[]>;
    emojisByShortname: Record<string, EmojiOneConfig>;
    emojisByUnicode: Record<string, EmojiOneConfig>;
    categories: string[];
    skinTones: Record<string, string>;
} => {
    
    // Raw emoji data (would be a large dataset)
    const rawEmojiData = {
        "1f600": {
            "unicode": "😀",
            "shortname": ":grinning:",
            "category": "people",
            "emoji_order": 1,
            "keywords": ["face", "smile", "happy", "joy", "grin"]
        },
        "1f603": {
            "unicode": "😃", 
            "shortname": ":smiley:",
            "category": "people",
            "emoji_order": 2,
            "keywords": ["face", "funny", "haha", "happy", "joy", "laugh", "mouth", "open", "smile"]
        },
        "1f604": {
            "unicode": "😄",
            "shortname": ":smile:",
            "category": "people", 
            "emoji_order": 3,
            "keywords": ["face", "funny", "haha", "happy", "joy", "laugh", "mouth", "open", "smile"],
            "skin_variations": {
                "1f3fb": { "unicode": "😄🏻", "shortname": ":smile_tone1:" },
                "1f3fc": { "unicode": "😄🏼", "shortname": ":smile_tone2:" },
                "1f3fd": { "unicode": "😄🏽", "shortname": ":smile_tone3:" },
                "1f3fe": { "unicode": "😄🏾", "shortname": ":smile_tone4:" },
                "1f3ff": { "unicode": "😄🏿", "shortname": ":smile_tone5:" }
            }
        },
        // ... thousands more emojis
    };

    // Organize emojis by category
    const emojisByCategory: Record<string, EmojiOneConfig[]> = {};
    const emojisByShortname: Record<string, EmojiOneConfig> = {};
    const emojisByUnicode: Record<string, EmojiOneConfig> = {};

    // Process raw data
    Object.entries(rawEmojiData).forEach(([code, emoji]) => {
        // Add to category
        if (!emojisByCategory[emoji.category]) {
            emojisByCategory[emoji.category] = [];
        }
        emojisByCategory[emoji.category].push(emoji as EmojiOneConfig);

        // Index by shortname
        emojisByShortname[emoji.shortname] = emoji as EmojiOneConfig;
        
        // Index by unicode
        emojisByUnicode[emoji.unicode] = emoji as EmojiOneConfig;

        // Add skin tone variations
        if (emoji.skin_variations) {
            Object.entries(emoji.skin_variations).forEach(([tone, variant]) => {
                emojisByShortname[variant.shortname] = {
                    ...emoji,
                    unicode: variant.unicode,
                    shortname: variant.shortname,
                    skin_tone: tone
                } as EmojiOneConfig;
                
                emojisByUnicode[variant.unicode] = {
                    ...emoji,
                    unicode: variant.unicode,
                    shortname: variant.shortname,
                    skin_tone: tone
                } as EmojiOneConfig;
            });
        }
    });

    // Sort categories by display order
    Object.keys(emojisByCategory).forEach(category => {
        emojisByCategory[category].sort((a, b) => a.emoji_order - b.emoji_order);
    });

    return {
        emojisByCategory,
        emojisByShortname,
        emojisByUnicode,
        categories: Object.keys(EMOJI_CATEGORIES),
        skinTones: SKIN_TONES
    };
};
```

### **2. Emoji Picker Integration (`emojiPicker.ts`)**

#### **Comprehensive Emoji Picker Data**
```typescript
// Massive emoji picker configuration (1952 lines)
export const emojiPickerData = {
    // Categories with emoji arrays
    categories: {
        people: {
            name: 'People & Body',
            icon: '😀',
            emojis: [
                // Face emojis
                { u: '1F600', n: 'grinning face', s: ':grinning:', k: ['face', 'smile', 'happy'] },
                { u: '1F603', n: 'grinning face with big eyes', s: ':smiley:', k: ['face', 'happy'] },
                { u: '1F604', n: 'grinning face with smiling eyes', s: ':smile:', k: ['face', 'happy'] },
                { u: '1F601', n: 'beaming face with smiling eyes', s: ':grin:', k: ['face', 'happy'] },
                { u: '1F606', n: 'grinning squinting face', s: ':laughing:', k: ['face', 'happy'] },
                { u: '1F605', n: 'grinning face with sweat', s: ':sweat_smile:', k: ['face', 'happy'] },
                
                // Hand gestures
                { u: '1F44D', n: 'thumbs up', s: ':+1:', k: ['hand', 'thumb', 'up', 'yes'] },
                { u: '1F44E', n: 'thumbs down', s: ':-1:', k: ['hand', 'thumb', 'down', 'no'] },
                { u: '1F44F', n: 'clapping hands', s: ':clap:', k: ['hand', 'clap', 'applause'] },
                
                // People with skin tone support
                { 
                    u: '1F64B-200D-2642-FE0F', 
                    n: 'man raising hand', 
                    s: ':man-raising-hand:', 
                    k: ['man', 'hand', 'gesture'],
                    skin_variations: {
                        '1F3FB': { u: '1F64B-1F3FB-200D-2642-FE0F', s: ':man-raising-hand_tone1:' },
                        '1F3FC': { u: '1F64B-1F3FC-200D-2642-FE0F', s: ':man-raising-hand_tone2:' },
                        '1F3FD': { u: '1F64B-1F3FD-200D-2642-FE0F', s: ':man-raising-hand_tone3:' },
                        '1F3FE': { u: '1F64B-1F3FE-200D-2642-FE0F', s: ':man-raising-hand_tone4:' },
                        '1F3FF': { u: '1F64B-1F3FF-200D-2642-FE0F', s: ':man-raising-hand_tone5:' }
                    }
                }
            ]
        },
        
        nature: {
            name: 'Animals & Nature',
            icon: '🌱',
            emojis: [
                { u: '1F436', n: 'dog face', s: ':dog:', k: ['animal', 'pet', 'dog'] },
                { u: '1F431', n: 'cat face', s: ':cat:', k: ['animal', 'pet', 'cat'] },
                { u: '1F42D', n: 'mouse face', s: ':mouse:', k: ['animal', 'mouse'] },
                { u: '1F439', n: 'hamster face', s: ':hamster:', k: ['animal', 'hamster'] },
                { u: '1F330', n: 'chestnut', s: ':chestnut:', k: ['food', 'nut'] }
            ]
        },
        
        food: {
            name: 'Food & Drink',
            icon: '🍎',
            emojis: [
                { u: '1F34E', n: 'red apple', s: ':apple:', k: ['fruit', 'apple', 'red'] },
                { u: '1F34A', n: 'tangerine', s: ':tangerine:', k: ['fruit', 'orange'] },
                { u: '1F34C', n: 'banana', s: ':banana:', k: ['fruit', 'banana', 'yellow'] },
                { u: '1F347', n: 'grapes', s: ':grapes:', k: ['fruit', 'grapes', 'purple'] },
                { u: '1F353', n: 'strawberry', s: ':strawberry:', k: ['fruit', 'berry', 'red'] }
            ]
        },
        
        activity: {
            name: 'Activities',
            icon: '⚽',
            emojis: [
                { u: '26BD', n: 'soccer ball', s: ':soccer:', k: ['sport', 'ball', 'football'] },
                { u: '1F3C0', n: 'basketball', s: ':basketball:', k: ['sport', 'ball', 'hoop'] },
                { u: '1F3C8', n: 'american football', s: ':football:', k: ['sport', 'ball'] },
                { u: '26BE', n: 'baseball', s: ':baseball:', k: ['sport', 'ball'] },
                { u: '1F3BE', n: 'tennis', s: ':tennis:', k: ['sport', 'ball', 'racquet'] }
            ]
        },
        
        travel: {
            name: 'Travel & Places',
            icon: '🚗',
            emojis: [
                { u: '1F697', n: 'automobile', s: ':car:', k: ['vehicle', 'car', 'auto'] },
                { u: '1F695', n: 'taxi', s: ':taxi:', k: ['vehicle', 'car', 'yellow'] },
                { u: '1F68C', n: 'bus', s: ':bus:', k: ['vehicle', 'bus', 'transportation'] },
                { u: '1F68E', n: 'trolleybus', s: ':trolleybus:', k: ['vehicle', 'bus'] },
                { u: '1F3CE', n: 'racing car', s: ':racing_car:', k: ['car', 'racing', 'sport'] }
            ]
        },
        
        objects: {
            name: 'Objects',
            icon: '💡',
            emojis: [
                { u: '1F4A1', n: 'light bulb', s: ':bulb:', k: ['light', 'idea', 'bright'] },
                { u: '1F4F1', n: 'mobile phone', s: ':iphone:', k: ['phone', 'mobile', 'device'] },
                { u: '1F4BB', n: 'laptop computer', s: ':computer:', k: ['computer', 'laptop', 'pc'] },
                { u: '1F4FA', n: 'television', s: ':tv:', k: ['television', 'tv', 'screen'] },
                { u: '1F4F7', n: 'camera', s: ':camera:', k: ['camera', 'photo', 'picture'] }
            ]
        },
        
        symbols: {
            name: 'Symbols',
            icon: '❤️',
            emojis: [
                { u: '2764-FE0F', n: 'red heart', s: ':heart:', k: ['love', 'heart', 'red'] },
                { u: '1F49B', n: 'yellow heart', s: ':yellow_heart:', k: ['love', 'heart', 'yellow'] },
                { u: '1F49A', n: 'green heart', s: ':green_heart:', k: ['love', 'heart', 'green'] },
                { u: '1F499', n: 'blue heart', s: ':blue_heart:', k: ['love', 'heart', 'blue'] },
                { u: '1F49C', n: 'purple heart', s: ':purple_heart:', k: ['love', 'heart', 'purple'] }
            ]
        },
        
        flags: {
            name: 'Flags',
            icon: '🏁',
            emojis: [
                { u: '1F3C1', n: 'chequered flag', s: ':checkered_flag:', k: ['flag', 'racing'] },
                { u: '1F3F3-FE0F', n: 'white flag', s: ':white_flag:', k: ['flag', 'white'] },
                { u: '1F3F4', n: 'black flag', s: ':black_flag:', k: ['flag', 'black'] },
                { u: '1F1FA-1F1F8', n: 'flag: United States', s: ':us:', k: ['flag', 'usa', 'america'] },
                { u: '1F1EC-1F1E7', n: 'flag: United Kingdom', s: ':gb:', k: ['flag', 'uk', 'britain'] }
            ]
        }
    },
    
    // Emoji search index
    searchIndex: {
        // Keyword to emoji mapping for fast search
        'smile': ['1F600', '1F603', '1F604', '1F601'],
        'happy': ['1F600', '1F603', '1F604', '1F601', '1F606'],
        'love': ['2764-FE0F', '1F49B', '1F49A', '1F499', '1F49C'],
        'heart': ['2764-FE0F', '1F49B', '1F49A', '1F499', '1F49C'],
        'animal': ['1F436', '1F431', '1F42D', '1F439'],
        'sport': ['26BD', '1F3C0', '1F3C8', '26BE', '1F3BE'],
        // ... many more keyword mappings
    },
    
    // Frequently used emojis (default set)
    frequentlyUsed: [
        '1F600', '2764-FE0F', '1F602', '1F44D', '1F44E', 
        '1F606', '1F605', '1F923', '1F60D', '1F618'
    ],
    
    // Emoji metadata
    metadata: {
        version: '13.1',      // Unicode emoji version
        count: 3521,          // Total emoji count
        categories: 8,        // Number of categories
        skinToneSupport: 338, // Emojis with skin tone support
        lastUpdated: '2021-01-01'
    }
};
```

### **3. Build-time Index Generation (`generateEmojiIndex.mjs`)**

#### **Automated Emoji Index Creation**
```javascript
// Node.js script for generating emoji indices
import { writeFileSync, readFileSync } from 'fs';
import { join } from 'path';

// Generate comprehensive emoji index for efficient runtime lookups
export const generateEmojiIndex = () => {
    console.log('Generating EmojiOne index...');
    
    // Read emoji data from various sources
    const emojiOneData = JSON.parse(readFileSync('./emojione-data.json', 'utf8'));
    const emojiTestData = JSON.parse(readFileSync('./emoji-test.txt', 'utf8'));
    
    const index = {
        byUnicode: new Map(),
        byShortcode: new Map(),
        byCategory: new Map(),
        searchKeywords: new Map(),
        skinToneVariations: new Map(),
        sequences: new Map() // For complex emoji sequences
    };
    
    // Process each emoji
    Object.entries(emojiOneData).forEach(([code, emoji]) => {
        const processed = processEmojiData(emoji, code);
        
        // Add to unicode index
        index.byUnicode.set(processed.unicode, processed);
        
        // Add to shortcode index
        index.byShortcode.set(processed.shortcode, processed);
        
        // Add to category index
        if (!index.byCategory.has(processed.category)) {
            index.byCategory.set(processed.category, []);
        }
        index.byCategory.get(processed.category).push(processed);
        
        // Add search keywords
        if (processed.keywords) {
            processed.keywords.forEach(keyword => {
                if (!index.searchKeywords.has(keyword)) {
                    index.searchKeywords.set(keyword, []);
                }
                index.searchKeywords.get(keyword).push(processed.shortcode);
            });
        }
        
        // Process skin tone variations
        if (processed.skinVariations) {
            Object.entries(processed.skinVariations).forEach(([tone, variant]) => {
                index.byUnicode.set(variant.unicode, { ...processed, ...variant });
                index.byShortcode.set(variant.shortcode, { ...processed, ...variant });
                
                if (!index.skinToneVariations.has(processed.shortcode)) {
                    index.skinToneVariations.set(processed.shortcode, {});
                }
                index.skinToneVariations.get(processed.shortcode)[tone] = variant;
            });
        }
        
        // Handle emoji sequences (e.g., ZWJ sequences)
        if (processed.sequence) {
            index.sequences.set(processed.sequence, processed);
        }
    });
    
    // Convert Maps to Objects for JSON serialization
    const serializedIndex = {
        byUnicode: Object.fromEntries(index.byUnicode),
        byShortcode: Object.fromEntries(index.byShortcode),
        byCategory: Object.fromEntries(index.byCategory),
        searchKeywords: Object.fromEntries(index.searchKeywords),
        skinToneVariations: Object.fromEntries(index.skinToneVariations),
        sequences: Object.fromEntries(index.sequences),
        metadata: {
            generated: new Date().toISOString(),
            totalEmojis: index.byUnicode.size,
            categories: index.byCategory.size,
            keywords: index.searchKeywords.size
        }
    };
    
    // Write optimized index file
    writeFileSync(
        './generated/emoji-index.json',
        JSON.stringify(serializedIndex, null, 2)
    );
    
    // Generate TypeScript definitions
    generateTypeScriptDefinitions(serializedIndex);
    
    console.log(`Generated index with ${serializedIndex.metadata.totalEmojis} emojis`);
};

// Process individual emoji data
const processEmojiData = (emoji, code) => {
    return {
        code,
        unicode: emoji.unicode || codeToUnicode(code),
        shortcode: emoji.shortcode || `:${emoji.name}:`,
        name: emoji.name,
        category: emoji.category,
        order: emoji.order || 0,
        keywords: emoji.keywords || [],
        tags: emoji.tags || [],
        skinVariations: emoji.skin_variations,
        sequence: emoji.sequence,
        version: emoji.version || '1.0',
        status: emoji.status || 'fully-qualified'
    };
};

// Convert hex code to Unicode character
const codeToUnicode = (code) => {
    return String.fromCodePoint(...code.split('-').map(c => parseInt(c, 16)));
};

// Generate TypeScript type definitions
const generateTypeScriptDefinitions = (index) => {
    const types = `
// Auto-generated EmojiOne type definitions
export interface EmojiOneEmoji {
    code: string;
    unicode: string;
    shortcode: string;
    name: string;
    category: string;
    order: number;
    keywords: string[];
    tags: string[];
    skinVariations?: Record<string, { unicode: string; shortcode: string }>;
    sequence?: string;
    version: string;
    status: string;
}

export interface EmojiOneIndex {
    byUnicode: Record<string, EmojiOneEmoji>;
    byShortcode: Record<string, EmojiOneEmoji>;
    byCategory: Record<string, EmojiOneEmoji[]>;
    searchKeywords: Record<string, string[]>;
    skinToneVariations: Record<string, Record<string, any>>;
    sequences: Record<string, EmojiOneEmoji>;
    metadata: {
        generated: string;
        totalEmojis: number;
        categories: number;
        keywords: number;
    };
}

export declare const emojiIndex: EmojiOneIndex;
`;
    
    writeFileSync('./generated/emoji-types.d.ts', types);
};

// Run generation if called directly
if (import.meta.url === `file://${process.argv[1]}`) {
    generateEmojiIndex();
}
```

---

## 🎭 **Emoji Rendering System**

### **1. Server-Side Integration (`server/lib.ts`)**

#### **EmojiOne Package Registration**
```typescript
import { emoji } from '../../emoji/server';
import { emojiPickerData } from '../lib/emojiPicker';

// Register EmojiOne package with emoji system
export const initializeEmojiOne = () => {
    emoji.registerPackage('emojione', {
        // Render function to convert shortcodes to HTML
        render(text: string): string {
            return text.replace(
                /:([\w\-\+]+?):/g,
                (match, shortcode) => {
                    const emojiData = emojiPickerData.searchIndex[shortcode];
                    if (emojiData) {
                        const unicode = emojiData.unicode;
                        const name = emojiData.name;
                        
                        return `<span class="emojione" title="${name}" data-shortcode="${shortcode}">${unicode}</span>`;
                    }
                    return match; // Return unchanged if not found
                }
            );
        },
        
        // Emojis organized by category
        emojisByCategory: Object.fromEntries(
            Object.entries(emojiPickerData.categories).map(([key, category]) => [
                key,
                category.emojis.map(emoji => ({
                    emoji: String.fromCodePoint(...emoji.u.split('-').map(c => parseInt(c, 16))),
                    image: `/emoji-sprites/${emoji.u.toLowerCase()}.png`,
                    shortcode: emoji.s,
                    name: emoji.n,
                    keywords: emoji.k,
                    category: key
                }))
            ])
        ),
        
        // Get specific emoji by shortcode
        getEmoji(shortcode: string) {
            // Search through all categories
            for (const [categoryName, category] of Object.entries(emojiPickerData.categories)) {
                const found = category.emojis.find(emoji => emoji.s === shortcode);
                if (found) {
                    return {
                        emoji: String.fromCodePoint(...found.u.split('-').map(c => parseInt(c, 16))),
                        image: `/emoji-sprites/${found.u.toLowerCase()}.png`,
                        shortcode: found.s,
                        name: found.n,
                        keywords: found.k,
                        category: categoryName
                    };
                }
            }
            return undefined;
        },
        
        // Get available categories
        getCategories() {
            return Object.entries(emojiPickerData.categories).map(([key, category]) => ({
                key,
                i18n: category.name as any,
                icon: category.icon
            }));
        }
    });
};

// Initialize on server startup
Meteor.startup(() => {
    initializeEmojiOne();
});
```

### **2. Emoji Sprite System**

#### **Efficient Sprite-based Rendering**
```typescript
// EmojiOne sprite configuration
export class EmojiOneSprites {
    private static readonly SPRITE_CONFIG = {
        baseUrl: '/packages/emojione/sprites/',
        spriteSize: 32,      // Individual emoji size in sprite
        sheetSize: 1024,     // Total sprite sheet size
        columns: 32,         // Emojis per row
        format: 'png'        // Sprite format
    };
    
    // Generate CSS class for emoji sprite positioning
    static generateSpriteCSS(emojiCode: string): string {
        const position = this.getEmojiPosition(emojiCode);
        if (!position) return '';
        
        const { x, y } = position;
        const spriteUrl = `${this.SPRITE_CONFIG.baseUrl}emojione-sprite.${this.SPRITE_CONFIG.format}`;
        
        return `
            background-image: url(${spriteUrl});
            background-position: -${x * this.SPRITE_CONFIG.spriteSize}px -${y * this.SPRITE_CONFIG.spriteSize}px;
            background-size: ${this.SPRITE_CONFIG.sheetSize}px ${this.SPRITE_CONFIG.sheetSize}px;
            width: ${this.SPRITE_CONFIG.spriteSize}px;
            height: ${this.SPRITE_CONFIG.spriteSize}px;
            display: inline-block;
        `;
    }
    
    // Calculate emoji position in sprite sheet
    private static getEmojiPosition(emojiCode: string): { x: number; y: number } | null {
        // Convert emoji code to sprite position
        // This would use the actual EmojiOne sprite mapping
        const emojiIndex = this.getEmojiIndex(emojiCode);
        if (emojiIndex === -1) return null;
        
        const x = emojiIndex % this.SPRITE_CONFIG.columns;
        const y = Math.floor(emojiIndex / this.SPRITE_CONFIG.columns);
        
        return { x, y };
    }
    
    // Get emoji index in sprite sheet
    private static getEmojiIndex(emojiCode: string): number {
        // This would map emoji codes to their position in the sprite
        // Using the generated emoji index
        const emojiOrder = emojiPickerData.spriteOrder || {};
        return emojiOrder[emojiCode] || -1;
    }
    
    // Generate complete sprite CSS
    static generateCompleteCSS(): string {
        let css = `
        .emojione {
            background-repeat: no-repeat;
            background-size: contain;
            vertical-align: middle;
            display: inline-block;
            overflow: hidden;
            text-indent: -9999px;
        }
        
        .emojione.big {
            width: 48px;
            height: 48px;
        }
        `;
        
        // Generate CSS for each emoji
        Object.entries(emojiPickerData.categories).forEach(([categoryName, category]) => {
            category.emojis.forEach(emoji => {
                const spriteCSS = this.generateSpriteCSS(emoji.u);
                if (spriteCSS) {
                    css += `.emojione[data-emoji="${emoji.u}"] { ${spriteCSS} }\n`;
                }
            });
        });
        
        return css;
    }
}
```

### **3. Advanced Emoji Processing**

#### **Unicode and Skin Tone Handling**
```typescript
// Advanced emoji processing utilities
export class EmojiOneProcessor {
    
    // Convert emoji shortcode to unicode
    static shortcodeToUnicode(shortcode: string): string {
        // Remove colons if present
        const cleanShortcode = shortcode.replace(/:/g, '');
        
        // Search in all categories
        for (const category of Object.values(emojiPickerData.categories)) {
            const emoji = category.emojis.find(e => e.s === `:${cleanShortcode}:`);
            if (emoji) {
                return String.fromCodePoint(...emoji.u.split('-').map(c => parseInt(c, 16)));
            }
        }
        
        return shortcode; // Return original if not found
    }
    
    // Convert unicode to shortcode
    static unicodeToShortcode(unicode: string): string {
        const codePoint = Array.from(unicode).map(char => 
            char.codePointAt(0)?.toString(16).toUpperCase().padStart(4, '0')
        ).join('-');
        
        // Search for matching emoji
        for (const category of Object.values(emojiPickerData.categories)) {
            const emoji = category.emojis.find(e => e.u === codePoint);
            if (emoji) {
                return emoji.s;
            }
        }
        
        return unicode; // Return original if not found
    }
    
    // Apply skin tone to emoji
    static applySkinTone(emojiCode: string, skinTone: string): string {
        // Find emoji with skin tone variations
        for (const category of Object.values(emojiPickerData.categories)) {
            const emoji = category.emojis.find(e => e.u === emojiCode);
            if (emoji?.skin_variations?.[skinTone]) {
                return emoji.skin_variations[skinTone].u;
            }
        }
        
        return emojiCode; // Return original if no skin tone variant
    }
    
    // Extract all emojis from text
    static extractEmojisFromText(text: string): Array<{
        emoji: string;
        position: number;
        length: number;
        unicode: string;
        shortcode?: string;
    }> {
        const emojis: Array<any> = [];
        
        // Unicode emoji regex (comprehensive)
        const emojiRegex = /(\p{Emoji_Presentation}|\p{Emoji}\uFE0F)/gu;
        
        let match;
        while ((match = emojiRegex.exec(text)) !== null) {
            const unicode = match[0];
            const shortcode = this.unicodeToShortcode(unicode);
            
            emojis.push({
                emoji: unicode,
                position: match.index,
                length: unicode.length,
                unicode,
                shortcode: shortcode !== unicode ? shortcode : undefined
            });
        }
        
        // Also search for shortcode patterns
        const shortcodeRegex = /:([a-zA-Z0-9_+-]+):/g;
        while ((match = shortcodeRegex.exec(text)) !== null) {
            const shortcode = match[0];
            const unicode = this.shortcodeToUnicode(shortcode);
            
            if (unicode !== shortcode) {
                emojis.push({
                    emoji: shortcode,
                    position: match.index,
                    length: shortcode.length,
                    unicode,
                    shortcode
                });
            }
        }
        
        // Sort by position
        return emojis.sort((a, b) => a.position - b.position);
    }
    
    // Count emojis in text
    static countEmojis(text: string): number {
        return this.extractEmojisFromText(text).length;
    }
    
    // Replace emojis in text with custom renderer
    static replaceEmojis(
        text: string, 
        renderer: (emoji: string, shortcode?: string) => string
    ): string {
        const emojis = this.extractEmojisFromText(text);
        let result = text;
        let offset = 0;
        
        emojis.forEach(({ emoji, position, length, unicode, shortcode }) => {
            const replacement = renderer(unicode, shortcode);
            const actualPosition = position + offset;
            
            result = result.substring(0, actualPosition) + 
                    replacement + 
                    result.substring(actualPosition + length);
                    
            offset += replacement.length - length;
        });
        
        return result;
    }
}
```

---

## 🔧 **Build and Maintenance Tools**

### **1. Sprite Generation Process**

#### **Automated Sprite Building**
```bash
# EmojiOne sprite generation workflow

# 1. Clone EmojiOne repository
git clone https://github.com/joypixels/emojione.git
cd emojione

# 2. Replace sprite template
cp ../emojione.sprites.mustache assets/sprites/emojione.sprites.mustache

# 3. Generate sprite sheets
grunt sprite

# 4. Compile SCSS to CSS
sass --sourcemap=none assets/sprites/emojione.sprites.scss sprites.css

# 5. Copy generated files to Rocket.Chat
cp sprites.css ../../../packages/rocketchat-emoji-emojione/sprites.css
cp -r assets/sprites/*.png ../../../public/emoji-sprites/

# 6. Update emoji index
node --experimental-modules generateEmojiIndex.mjs

# 7. Optimize sprite files
for file in ../../../public/emoji-sprites/*.png; do
    pngquant --quality=80-95 --output "$file" --force "$file"
done
```

#### **Custom Sprite Template (`emojione.tpl`)**
```mustache
{{!-- Custom EmojiOne sprite template --}}
{{#sprites}}
.emojione[data-emoji="{{name}}"] {
    background-position: {{px.offset_x}} {{px.offset_y}};
}
{{/sprites}}

{{!-- Base emoji styles --}}
.emojione {
    background-image: url('/emoji-sprites/emojione-sprite.png');
    background-repeat: no-repeat;
    background-size: {{px.total_width}} {{px.total_height}};
    width: {{px.width}};
    height: {{px.height}};
    display: inline-block;
    vertical-align: middle;
    text-indent: -9999px;
    overflow: hidden;
}

{{!-- Size variations --}}
.emojione.small { width: 16px; height: 16px; }
.emojione.medium { width: 24px; height: 24px; }
.emojione.large { width: 32px; height: 32px; }
.emojione.big { width: 48px; height: 48px; }

{{!-- High DPI support --}}
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
    .emojione {
        background-image: url('/emoji-sprites/emojione-sprite@2x.png');
    }
}
```

### **2. Version Update Process**

#### **EmojiOne Update Workflow**
```typescript
// Automated EmojiOne version update process
export class EmojiOneUpdater {
    
    // Check for new EmojiOne version
    static async checkForUpdates(): Promise<{
        currentVersion: string;
        latestVersion: string;
        updateAvailable: boolean;
    }> {
        const currentVersion = emojiPickerData.metadata.version;
        
        try {
            // Check JoyPixels API for latest version
            const response = await fetch('https://api.joypixels.com/v1/version');
            const data = await response.json();
            const latestVersion = data.version;
            
            return {
                currentVersion,
                latestVersion,
                updateAvailable: currentVersion !== latestVersion
            };
        } catch (error) {
            console.error('Failed to check for EmojiOne updates:', error);
            return {
                currentVersion,
                latestVersion: currentVersion,
                updateAvailable: false
            };
        }
    }
    
    // Download and integrate new emoji data
    static async updateEmojiData(version: string): Promise<{
        success: boolean;
        newEmojis: number;
        updatedEmojis: number;
        errors: string[];
    }> {
        const results = {
            success: false,
            newEmojis: 0,
            updatedEmojis: 0,
            errors: []
        };
        
        try {
            // Download new emoji data
            const newEmojiData = await this.downloadEmojiData(version);
            
            // Compare with existing data
            const comparison = this.compareEmojiData(emojiPickerData, newEmojiData);
            
            // Update emoji picker data
            await this.updatePickerData(newEmojiData);
            
            // Regenerate sprites
            await this.regenerateSprites(newEmojiData);
            
            // Update search indices
            await this.updateSearchIndices(newEmojiData);
            
            results.success = true;
            results.newEmojis = comparison.new.length;
            results.updatedEmojis = comparison.updated.length;
            
        } catch (error) {
            results.errors.push(error.message);
        }
        
        return results;
    }
    
    // Download emoji data from JoyPixels
    private static async downloadEmojiData(version: string): Promise<any> {
        const dataUrl = `https://cdn.joypixels.com/data/${version}/emoji.json`;
        const response = await fetch(dataUrl);
        
        if (!response.ok) {
            throw new Error(`Failed to download emoji data: ${response.statusText}`);
        }
        
        return response.json();
    }
    
    // Compare emoji datasets
    private static compareEmojiData(current: any, latest: any): {
        new: any[];
        updated: any[];
        removed: any[];
    } {
        const comparison = {
            new: [],
            updated: [],
            removed: []
        };
        
        // Compare emojis (simplified logic)
        const currentCodes = new Set(Object.keys(current.categories).flatMap(cat => 
            current.categories[cat].emojis.map(e => e.u)
        ));
        
        const latestCodes = new Set(Object.keys(latest.categories).flatMap(cat => 
            latest.categories[cat].emojis.map(e => e.u)
        ));
        
        // Find new emojis
        latestCodes.forEach(code => {
            if (!currentCodes.has(code)) {
                comparison.new.push(code);
            }
        });
        
        // Find removed emojis
        currentCodes.forEach(code => {
            if (!latestCodes.has(code)) {
                comparison.removed.push(code);
            }
        });
        
        return comparison;
    }
    
    // Update picker data file
    private static async updatePickerData(newData: any): Promise<void> {
        const fs = require('fs');
        const path = './lib/emojiPicker.ts';
        
        // Generate new picker data
        const newPickerData = this.generatePickerData(newData);
        
        // Write updated file
        const content = `// Auto-generated EmojiOne picker data
export const emojiPickerData = ${JSON.stringify(newPickerData, null, 2)};`;
        
        fs.writeFileSync(path, content);
    }
    
    // Generate new sprites
    private static async regenerateSprites(newData: any): Promise<void> {
        // This would trigger the sprite generation workflow
        const { exec } = require('child_process');
        
        return new Promise((resolve, reject) => {
            exec('./scripts/generate-sprites.sh', (error, stdout, stderr) => {
                if (error) {
                    reject(error);
                } else {
                    resolve();
                }
            });
        });
    }
}
```

---

## 🚀 **Performance and Optimization**

### **1. Lazy Loading Strategy**

#### **Efficient Emoji Loading**
```typescript
// Lazy loading for emoji sprites and data
export class EmojiOneLazyLoader {
    private static loadedCategories = new Set<string>();
    private static loadingPromises = new Map<string, Promise<void>>();
    
    // Load emoji category on demand
    static async loadCategory(category: string): Promise<void> {
        if (this.loadedCategories.has(category)) {
            return; // Already loaded
        }
        
        if (this.loadingPromises.has(category)) {
            return this.loadingPromises.get(category)!; // Already loading
        }
        
        const loadPromise = this.performCategoryLoad(category);
        this.loadingPromises.set(category, loadPromise);
        
        try {
            await loadPromise;
            this.loadedCategories.add(category);
        } finally {
            this.loadingPromises.delete(category);
        }
    }
    
    private static async performCategoryLoad(category: string): Promise<void> {
        // Load sprite sheet for category
        await this.loadSpriteSheet(category);
        
        // Preload frequently used emojis from category
        await this.preloadFrequentEmojis(category);
        
        // Update UI to show loaded emojis
        this.notifyUIUpdate(category);
    }
    
    private static async loadSpriteSheet(category: string): Promise<void> {
        return new Promise((resolve, reject) => {
            const img = new Image();
            img.onload = () => resolve();
            img.onerror = () => reject(new Error(`Failed to load sprite for ${category}`));
            img.src = `/emoji-sprites/${category}-sprite.png`;
        });
    }
    
    private static async preloadFrequentEmojis(category: string): Promise<void> {
        const categoryData = emojiPickerData.categories[category];
        if (!categoryData) return;
        
        // Preload most frequently used emojis
        const frequentEmojis = categoryData.emojis
            .filter(emoji => emojiPickerData.frequentlyUsed.includes(emoji.u))
            .slice(0, 10);
        
        await Promise.all(
            frequentEmojis.map(emoji => this.preloadEmojiImage(emoji.u))
        );
    }
    
    private static async preloadEmojiImage(emojiCode: string): Promise<void> {
        return new Promise((resolve) => {
            const img = new Image();
            img.onload = img.onerror = () => resolve();
            img.src = `/emoji-sprites/${emojiCode.toLowerCase()}.png`;
        });
    }
    
    private static notifyUIUpdate(category: string): void {
        emojiEmitter.emit('categoryLoaded', { category });
    }
}
```

### **2. Caching and CDN Integration**

#### **Optimized Asset Delivery**
```typescript
// Advanced caching for EmojiOne assets
export class EmojiOneCacheManager {
    private static readonly CACHE_NAME = 'emojione-assets-v1';
    private static readonly CDN_BASE = 'https://cdn.joypixels.com';
    
    // Initialize service worker caching
    static async initializeCache(): Promise<void> {
        if ('serviceWorker' in navigator) {
            try {
                const registration = await navigator.serviceWorker.register('/emoji-sw.js');
                console.log('EmojiOne service worker registered:', registration);
            } catch (error) {
                console.error('EmojiOne service worker registration failed:', error);
            }
        }
    }
    
    // Preload essential emoji assets
    static async preloadEssentialAssets(): Promise<void> {
        const essentialAssets = [
            '/emoji-sprites/emojione-sprite.png',
            '/css/emojione-sprites.css',
            ...emojiPickerData.frequentlyUsed.map(code => 
                `/emoji-sprites/${code.toLowerCase()}.png`
            )
        ];
        
        if ('caches' in window) {
            const cache = await caches.open(this.CACHE_NAME);
            await cache.addAll(essentialAssets);
        }
    }
    
    // Get emoji asset with fallback
    static async getEmojiAsset(assetPath: string): Promise<string> {
        // Try cache first
        if ('caches' in window) {
            const cache = await caches.open(this.CACHE_NAME);
            const response = await cache.match(assetPath);
            
            if (response) {
                return assetPath; // Use cached version
            }
        }
        
        // Try CDN with fallback to local
        const cdnUrl = `${this.CDN_BASE}${assetPath}`;
        
        try {
            const response = await fetch(cdnUrl);
            if (response.ok) {
                // Cache for future use
                if ('caches' in window) {
                    const cache = await caches.open(this.CACHE_NAME);
                    cache.put(assetPath, response.clone());
                }
                return cdnUrl;
            }
        } catch (error) {
            console.warn('CDN fetch failed, using local asset:', error);
        }
        
        // Fallback to local asset
        return assetPath;
    }
    
    // Clean old cache entries
    static async cleanCache(): Promise<void> {
        if ('caches' in window) {
            const cacheNames = await caches.keys();
            const oldCaches = cacheNames.filter(name => 
                name.startsWith('emojione-assets-') && name !== this.CACHE_NAME
            );
            
            await Promise.all(oldCaches.map(name => caches.delete(name)));
        }
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Unicode 14.0+ Support**: Latest emoji standards and sequences
- **Advanced Search**: Semantic emoji search with AI assistance  
- **Custom Variants**: User-generated emoji variations
- **Animation Support**: Animated emoji with performance optimization

### **2. Performance Improvements**
- **WebP Support**: Modern image format for better compression
- **Vector Sprites**: SVG-based emoji rendering for scalability
- **Progressive Enhancement**: Graceful fallbacks for older browsers
- **Edge Computing**: CDN-based emoji processing and delivery

### **3. Integration Features**
- **Real-time Updates**: Live emoji data updates without deployment
- **Analytics Integration**: Emoji usage analytics and insights
- **A11y Enhancements**: Advanced accessibility features
- **Cross-platform Sync**: Consistent emoji rendering across platforms

---

*The EmojiOne Integration module provides a comprehensive, standards-compliant emoji system that delivers consistent, high-quality emoji experiences while maintaining optimal performance and compatibility across all platforms and devices.*