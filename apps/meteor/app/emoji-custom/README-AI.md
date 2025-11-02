# Custom Emoji Module Documentation

## Overview
The **Custom Emoji** module provides Rocket.Chat's comprehensive custom emoji management system, enabling administrators to upload, manage, and maintain organization-specific emojis. This module handles custom emoji creation, validation, file processing, storage integration, and real-time synchronization across all clients for personalized communication experiences.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core Custom Emoji Library (`/lib/`)**
- **`insertOrUpdateEmoji.ts`** - Main emoji creation and updating logic (152 lines)
- **`uploadEmojiCustom.ts`** - File upload processing and validation (83 lines)

#### **Server Methods (`/methods/`)**
- **`deleteEmojiCustom.ts`** - Custom emoji deletion method (45 lines)
- **`insertOrUpdateEmoji.ts`** - Emoji insertion/update method (32 lines)
- **`uploadEmojiCustom.ts`** - File upload method (26 lines)

#### **Startup Configuration (`/startup/`)**
- **`emoji-custom.ts`** - File storage initialization and configuration

#### **Server Index (`/server/`)**
- **`index.ts`** - Module initialization and exports

---

## 🎨 **Core Custom Emoji Management**

### **1. Emoji Data Structure and Types**

#### **Custom Emoji Data Types**
```typescript
// Core emoji data structure
export type EmojiData = {
    _id?: string;                    // Emoji ID (for updates)
    name: string;                    // Emoji name/shortcode
    aliases?: string;                // Comma-separated aliases
    extension: string;               // File extension
    previousName?: string;           // For updates/renames
    previousExtension?: string;      // For file format changes
    newFile?: boolean;              // Flag for new file uploads
};

// Extended type with parsed aliases
type EmojiDataWithParsedAliases = Omit<EmojiData, 'aliases' | '_id'> & { 
    _id: string; 
    aliases: string[] 
};

// Upload-specific type
export type EmojiDataWithAliases = Omit<EmojiData, 'aliases'> & { 
    aliases?: string | string[] 
};

// Database custom emoji structure
interface ICustomEmojiDescriptor {
    _id: string;
    name: string;
    aliases: string[];
    extension: string;
    _updatedAt: Date;
    userId?: string;
}
```

### **2. Custom Emoji Creation and Updates (`insertOrUpdateEmoji.ts`)**

#### **Main Insert/Update Function**
```typescript
export async function insertOrUpdateEmoji(userId: string | null, emojiData: EmojiData): Promise<EmojiDataWithParsedAliases> {
    // Permission validation
    if (!userId || !(await hasPermissionAsync(userId, 'manage-emoji'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Name validation
    if (!trim(emojiData.name)) {
        throw new Meteor.Error('error-the-field-is-required', 'The field Name is required', {
            method: 'insertOrUpdateEmoji',
            field: 'Name',
        });
    }

    // Normalize name using limax (URL-safe slugification)
    emojiData.name = limax(emojiData.name, { replacement: '_' });

    // Character validation patterns
    // Allow all characters except colon, whitespace, comma, >, <, &, ", ', /, \, (, )
    const nameValidation = /[\s,:><&"'\/\\\(\)]/;
    const aliasValidation = /[:><&\|"'\/\\\(\)]/;

    // Strip colons silently (allows uploading :emojiname: as emojiname)
    emojiData.name = emojiData.name.replace(/:/g, '');
    emojiData.aliases = emojiData.aliases?.replace(/:/g, '');

    // Validate name format
    if (nameValidation.test(emojiData.name)) {
        throw new Meteor.Error('error-input-is-not-a-valid-field', `${emojiData.name} is not a valid name`, {
            method: 'insertOrUpdateEmoji',
            input: emojiData.name,
            field: 'Name',
        });
    }

    // Process aliases
    let aliases: string[] = [];
    if (emojiData.aliases) {
        if (aliasValidation.test(emojiData.aliases)) {
            throw new Meteor.Error('error-input-is-not-a-valid-field', `${emojiData.aliases} is not a valid alias set`, {
                method: 'insertOrUpdateEmoji',
                input: emojiData.aliases,
                field: 'Alias_Set',
            });
        }
        
        // Parse and normalize aliases
        aliases = emojiData.aliases
            .split(/\s*,\s*/)                                    // Split by comma
            .filter(Boolean)                                     // Remove empty strings
            .map((alias) => limax(alias, { replacement: '_' }))  // Normalize each alias
            .filter((alias) => alias !== emojiData.name);       // Remove duplicates of main name
    }

    // Handle SVG conversion
    emojiData.extension = emojiData.extension === 'svg+xml' ? 'png' : emojiData.extension;

    let matchingResults = [];

    // Check for naming conflicts
    if (emojiData._id) {
        // Update case - check conflicts excluding current emoji
        matchingResults = await EmojiCustom.findByNameOrAliasExceptID(emojiData.name, emojiData._id).toArray();
        for await (const alias of aliases) {
            matchingResults = matchingResults.concat(
                await EmojiCustom.findByNameOrAliasExceptID(alias, emojiData._id).toArray()
            );
        }
    } else {
        // Create case - check all conflicts
        matchingResults = await EmojiCustom.findByNameOrAlias(emojiData.name).toArray();
        for await (const alias of aliases) {
            matchingResults = matchingResults.concat(
                await EmojiCustom.findByNameOrAlias(alias).toArray()
            );
        }
    }

    // Validate uniqueness
    if (matchingResults.length > 0) {
        throw new Meteor.Error('Custom_Emoji_Error_Name_Or_Alias_Already_In_Use', 'Name or alias already in use', {
            method: 'insertOrUpdateEmoji',
        });
    }

    let emojiToUpdate: EmojiDataWithParsedAliases;

    if (emojiData._id) {
        // Update existing emoji
        emojiToUpdate = { ...emojiData, _id: emojiData._id, aliases };
        
        await EmojiCustom.setName(emojiData._id, emojiData.name);
        await EmojiCustom.setAliases(emojiData._id, aliases);
        await EmojiCustom.setExtension(emojiData._id, emojiData.extension);
        
        // Handle file changes
        if (emojiData.newFile) {
            // Delete old file if extension changed
            if (emojiData.previousName && emojiData.previousExtension) {
                await RocketChatFileEmojiCustomInstance.deleteFile(
                    encodeURIComponent(`${emojiData.previousName}.${emojiData.previousExtension}`)
                );
            }
        } else if (emojiData.previousName && emojiData.previousName !== emojiData.name) {
            // Rename file if name changed
            await RocketChatFileEmojiCustomInstance.rename(
                encodeURIComponent(`${emojiData.previousName}.${emojiData.extension}`),
                encodeURIComponent(`${emojiData.name}.${emojiData.extension}`)
            );
        }
    } else {
        // Create new emoji
        const _id = await EmojiCustom.create({
            name: emojiData.name,
            aliases,
            extension: emojiData.extension,
        });
        
        emojiToUpdate = { ...emojiData, _id, aliases };
    }

    // Broadcast emoji update to all clients
    void api.broadcast('emoji.updateCustom', emojiToUpdate);

    return emojiToUpdate;
}
```

### **3. File Upload Processing (`uploadEmojiCustom.ts`)**

#### **File Processing and Upload**
```typescript
// Process file for different formats
const getFile = async (file: Buffer, extension: string) => {
    if (extension !== 'svg+xml') {
        return file;
    }

    // Convert SVG to PNG using Sharp
    return sharp(file).png().toBuffer();
};

// Upload custom emoji with binary content
export async function uploadEmojiCustom(
    userId: string | null,
    binaryContent: string,
    contentType: string,
    emojiData: EmojiDataWithAliases,
) {
    return uploadEmojiCustomWithBuffer(userId, Buffer.from(binaryContent, 'binary'), contentType, emojiData);
}

// Main upload function with buffer
export async function uploadEmojiCustomWithBuffer(
    userId: string | null,
    buffer: Buffer,
    contentType: string,
    emojiData: EmojiDataWithAliases,
): Promise<void> {
    // Permission check
    if (!userId || !(await hasPermissionAsync(userId, 'manage-emoji'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Handle aliases format
    if (!Array.isArray(emojiData.aliases)) {
        // Delete aliases for notification purposes if not array
        delete emojiData.aliases;
    }

    // Normalize emoji name
    emojiData.name = limax(emojiData.name, { replacement: '_' });

    // Determine file extension from content type
    let extension = '';
    switch (contentType) {
        case 'image/jpeg':
            extension = 'jpg';
            break;
        case 'image/png':
            extension = 'png';
            break;
        case 'image/gif':
            extension = 'gif';
            break;
        case 'image/svg+xml':
            extension = 'svg+xml';
            break;
        case 'image/webp':
            extension = 'webp';
            break;
        default:
            throw new Meteor.Error('Custom_Emoji_Error_Invalid_Image_Type', 'Invalid image type', {
                method: 'uploadEmojiCustom',
            });
    }

    // Process file (convert SVG if needed)
    const processedFile = await getFile(buffer, extension);

    // Create emoji data with extension
    const completeEmojiData: EmojiData = {
        ...emojiData,
        extension: extension === 'svg+xml' ? 'png' : extension,
        newFile: true,
        aliases: Array.isArray(emojiData.aliases) ? emojiData.aliases.join(', ') : emojiData.aliases
    };

    // Insert or update emoji in database
    const emoji = await insertOrUpdateEmoji(userId, completeEmojiData);

    // Store file in file system
    const fileName = encodeURIComponent(`${emoji.name}.${emoji.extension}`);
    await RocketChatFileEmojiCustomInstance.insert({
        fileName,
        buffer: processedFile,
    });

    // Update media service if available
    if (Media.isImage(processedFile)) {
        await Media.store(processedFile, `custom-emoji/${fileName}`);
    }

    console.log(`Custom emoji uploaded successfully: ${emoji.name} (${emoji.extension})`);
}
```

### **4. Custom Emoji Deletion (`deleteEmojiCustom.ts`)**

#### **Safe Emoji Deletion**
```typescript
export const deleteEmojiCustom = async (userId: string, emojiID: ICustomEmojiDescriptor['_id']): Promise<boolean> => {
    // Permission validation
    if (!(await hasPermissionAsync(userId, 'manage-emoji'))) {
        throw new Meteor.Error('not_authorized');
    }

    // Find emoji to delete
    const emoji = await EmojiCustom.findOneById(emojiID);
    if (emoji == null) {
        throw new Meteor.Error('Custom_Emoji_Error_Invalid_Emoji', 'Invalid emoji', {
            method: 'deleteEmojiCustom',
        });
    }

    // Delete file from storage
    await RocketChatFileEmojiCustomInstance.deleteFile(encodeURIComponent(`${emoji.name}.${emoji.extension}`));
    
    // Remove from database
    await EmojiCustom.removeById(emojiID);
    
    // Broadcast deletion to all clients
    void api.broadcast('emoji.deleteCustom', emoji);

    return true;
};

// Meteor method wrapper
Meteor.methods<ServerMethods>({
    async deleteEmojiCustom(emojiID) {
        if (!this.userId) {
            throw new Meteor.Error('not_authorized');
        }

        return deleteEmojiCustom(this.userId, emojiID);
    },
});
```

---

## 🗂️ **File Storage and Management**

### **1. File Storage System**

#### **Custom Emoji File Instance**
```typescript
// File storage configuration for custom emojis
export const RocketChatFileEmojiCustomInstance = new RocketChatFile({
    name: 'custom_emoji',
    
    // Storage path configuration
    path: process.env.CUSTOM_EMOJI_PATH || 'uploads/custom_emoji',
    
    // File validation
    filter: {
        maxSize: 1024 * 1024, // 1MB maximum file size
        allowedTypes: ['image/jpeg', 'image/png', 'image/gif', 'image/svg+xml', 'image/webp']
    },
    
    // File processing options
    transformWrite: async (file: Buffer, fileName: string) => {
        // Optimize images
        if (fileName.endsWith('.png') || fileName.endsWith('.jpg') || fileName.endsWith('.jpeg')) {
            return sharp(file)
                .resize(512, 512, { 
                    fit: 'inside',
                    withoutEnlargement: true 
                })
                .png({ 
                    quality: 90,
                    compressionLevel: 6 
                })
                .toBuffer();
        }
        
        // Convert SVG to PNG
        if (fileName.endsWith('.svg')) {
            return sharp(file)
                .resize(512, 512, { 
                    fit: 'inside',
                    withoutEnlargement: true 
                })
                .png({ quality: 90 })
                .toBuffer();
        }
        
        return file;
    },
    
    // Access control
    onRead: async (fileName: string, req: any, res: any) => {
        // Allow public access to emoji files
        res.setHeader('Cache-Control', 'public, max-age=31536000'); // 1 year cache
        res.setHeader('Content-Type', 'image/png');
        return true;
    }
});
```

### **2. Image Processing Pipeline**

#### **Advanced Image Optimization**
```typescript
// Image processing utilities for custom emojis
export class EmojiImageProcessor {
    
    // Standard emoji dimensions
    private static readonly EMOJI_SIZES = {
        small: 16,
        medium: 24,
        large: 32,
        xlarge: 64,
        original: 512
    };

    // Process uploaded emoji image
    static async processEmojiImage(
        buffer: Buffer,
        originalFormat: string,
        targetSize: number = this.EMOJI_SIZES.original
    ): Promise<Buffer> {
        
        let pipeline = sharp(buffer);

        // Optimize based on format
        switch (originalFormat.toLowerCase()) {
            case 'svg':
            case 'svg+xml':
                // Convert SVG to PNG with proper sizing
                pipeline = pipeline
                    .resize(targetSize, targetSize, {
                        fit: 'inside',
                        withoutEnlargement: true,
                        background: { r: 0, g: 0, b: 0, alpha: 0 }
                    })
                    .png({
                        quality: 90,
                        compressionLevel: 6,
                        palette: true
                    });
                break;

            case 'gif':
                // Preserve GIF animation (if supported)
                if (await this.isAnimatedGif(buffer)) {
                    // Keep original for animated GIFs
                    return buffer;
                } else {
                    // Convert static GIF to PNG
                    pipeline = pipeline
                        .resize(targetSize, targetSize, { fit: 'inside', withoutEnlargement: true })
                        .png({ quality: 90 });
                }
                break;

            case 'webp':
                // Optimize WebP
                pipeline = pipeline
                    .resize(targetSize, targetSize, { fit: 'inside', withoutEnlargement: true })
                    .webp({ quality: 85, effort: 4 });
                break;

            case 'png':
                // Optimize PNG
                pipeline = pipeline
                    .resize(targetSize, targetSize, { fit: 'inside', withoutEnlargement: true })
                    .png({
                        quality: 90,
                        compressionLevel: 6,
                        palette: true,
                        effort: 7
                    });
                break;

            case 'jpg':
            case 'jpeg':
                // Convert JPEG to PNG for transparency support
                pipeline = pipeline
                    .resize(targetSize, targetSize, { 
                        fit: 'inside', 
                        withoutEnlargement: true,
                        background: { r: 255, g: 255, b: 255, alpha: 1 }
                    })
                    .png({ quality: 90 });
                break;

            default:
                throw new Error(`Unsupported image format: ${originalFormat}`);
        }

        return pipeline.toBuffer();
    }

    // Check if GIF is animated
    private static async isAnimatedGif(buffer: Buffer): Promise<boolean> {
        try {
            const metadata = await sharp(buffer).metadata();
            return metadata.pages !== undefined && metadata.pages > 1;
        } catch {
            return false;
        }
    }

    // Generate multiple sizes for responsive display
    static async generateEmojiSizes(buffer: Buffer, baseName: string): Promise<{
        original: Buffer;
        sizes: Record<string, Buffer>;
    }> {
        const sizes: Record<string, Buffer> = {};
        
        // Generate different sizes
        await Promise.all(
            Object.entries(this.EMOJI_SIZES).map(async ([sizeName, dimensions]) => {
                if (sizeName === 'original') return;
                
                sizes[sizeName] = await sharp(buffer)
                    .resize(dimensions, dimensions, {
                        fit: 'inside',
                        withoutEnlargement: true
                    })
                    .png({ quality: 90 })
                    .toBuffer();
            })
        );

        return {
            original: buffer,
            sizes
        };
    }

    // Validate emoji image requirements
    static async validateEmojiImage(buffer: Buffer): Promise<{
        valid: boolean;
        errors: string[];
        metadata?: any;
    }> {
        const errors: string[] = [];
        
        try {
            const metadata = await sharp(buffer).metadata();
            
            // Size validations
            if (metadata.width && metadata.height) {
                if (metadata.width > 1024 || metadata.height > 1024) {
                    errors.push('Image dimensions exceed maximum of 1024x1024 pixels');
                }
                
                if (metadata.width < 16 || metadata.height < 16) {
                    errors.push('Image dimensions below minimum of 16x16 pixels');
                }
                
                // Aspect ratio check
                const aspectRatio = metadata.width / metadata.height;
                if (aspectRatio < 0.5 || aspectRatio > 2) {
                    errors.push('Image aspect ratio should be between 1:2 and 2:1');
                }
            }
            
            // File size check
            if (buffer.length > 1024 * 1024) { // 1MB
                errors.push('File size exceeds maximum of 1MB');
            }
            
            // Format validation
            const supportedFormats = ['png', 'jpeg', 'gif', 'webp', 'svg'];
            if (metadata.format && !supportedFormats.includes(metadata.format)) {
                errors.push(`Unsupported format: ${metadata.format}`);
            }

            return {
                valid: errors.length === 0,
                errors,
                metadata
            };
            
        } catch (error) {
            return {
                valid: false,
                errors: ['Invalid or corrupted image file']
            };
        }
    }
}
```

---

## 🔄 **Real-time Synchronization**

### **1. Emoji Broadcasting System**

#### **Client Synchronization**
```typescript
// Real-time emoji updates across all clients
export class CustomEmojiSync {
    
    // Broadcast emoji creation/update
    static broadcastEmojiUpdate(emoji: ICustomEmojiDescriptor): void {
        void api.broadcast('emoji.updateCustom', {
            type: 'updated',
            emoji: {
                _id: emoji._id,
                name: emoji.name,
                aliases: emoji.aliases,
                extension: emoji.extension,
                url: this.getEmojiUrl(emoji),
                _updatedAt: emoji._updatedAt
            }
        });
    }

    // Broadcast emoji deletion
    static broadcastEmojiDeletion(emoji: ICustomEmojiDescriptor): void {
        void api.broadcast('emoji.deleteCustom', {
            type: 'deleted',
            emoji: {
                _id: emoji._id,
                name: emoji.name
            }
        });
    }

    // Get emoji URL for client access
    private static getEmojiUrl(emoji: ICustomEmojiDescriptor): string {
        const fileName = encodeURIComponent(`${emoji.name}.${emoji.extension}`);
        return `/custom-emoji/${fileName}`;
    }

    // Batch emoji updates for efficiency
    static broadcastBatchUpdate(emojis: ICustomEmojiDescriptor[]): void {
        void api.broadcast('emoji.batchUpdate', {
            type: 'batch',
            emojis: emojis.map(emoji => ({
                _id: emoji._id,
                name: emoji.name,
                aliases: emoji.aliases,
                extension: emoji.extension,
                url: this.getEmojiUrl(emoji),
                _updatedAt: emoji._updatedAt
            }))
        });
    }
}

// Client-side emoji cache management
export class ClientEmojiCache {
    private static cache = new Map<string, ICustomEmojiDescriptor>();
    private static lastUpdate: Date | null = null;

    // Initialize cache from server
    static async initialize(): Promise<void> {
        try {
            const response = await fetch('/api/v1/emoji-custom');
            const data = await response.json();
            
            if (data.success) {
                data.emojis.forEach((emoji: ICustomEmojiDescriptor) => {
                    this.cache.set(emoji._id, emoji);
                    this.cache.set(emoji.name, emoji); // Also index by name
                });
                
                this.lastUpdate = new Date();
            }
        } catch (error) {
            console.error('Failed to initialize emoji cache:', error);
        }
    }

    // Handle real-time updates
    static handleUpdate(data: any): void {
        switch (data.type) {
            case 'updated':
                this.cache.set(data.emoji._id, data.emoji);
                this.cache.set(data.emoji.name, data.emoji);
                break;
                
            case 'deleted':
                this.cache.delete(data.emoji._id);
                this.cache.delete(data.emoji.name);
                break;
                
            case 'batch':
                data.emojis.forEach((emoji: ICustomEmojiDescriptor) => {
                    this.cache.set(emoji._id, emoji);
                    this.cache.set(emoji.name, emoji);
                });
                break;
        }
        
        // Trigger UI updates
        emojiEmitter.emit('updated');
    }

    // Get emoji from cache
    static getEmoji(nameOrId: string): ICustomEmojiDescriptor | undefined {
        return this.cache.get(nameOrId);
    }

    // Get all cached emojis
    static getAllEmojis(): ICustomEmojiDescriptor[] {
        const emojis = new Map<string, ICustomEmojiDescriptor>();
        
        // Deduplicate by _id
        this.cache.forEach((emoji, key) => {
            if (key === emoji._id) {
                emojis.set(emoji._id, emoji);
            }
        });
        
        return Array.from(emojis.values());
    }

    // Search cached emojis
    static searchEmojis(query: string): ICustomEmojiDescriptor[] {
        const normalizedQuery = query.toLowerCase();
        const results: ICustomEmojiDescriptor[] = [];
        
        this.getAllEmojis().forEach(emoji => {
            // Search in name
            if (emoji.name.toLowerCase().includes(normalizedQuery)) {
                results.push(emoji);
                return;
            }
            
            // Search in aliases
            if (emoji.aliases?.some(alias => alias.toLowerCase().includes(normalizedQuery))) {
                results.push(emoji);
            }
        });
        
        return results;
    }
}
```

---

## 🔧 **Administration and Management**

### **1. Bulk Operations**

#### **Bulk Emoji Management**
```typescript
// Bulk operations for custom emoji management
export class BulkEmojiOperations {
    
    // Import multiple emojis from a zip file
    static async importFromZip(
        userId: string,
        zipBuffer: Buffer,
        options: {
            overwrite?: boolean;
            prefix?: string;
            skipInvalid?: boolean;
        } = {}
    ): Promise<{
        imported: number;
        skipped: number;
        errors: string[];
    }> {
        if (!(await hasPermissionAsync(userId, 'manage-emoji'))) {
            throw new Meteor.Error('not_authorized');
        }

        const JSZip = require('jszip');
        const zip = await JSZip.loadAsync(zipBuffer);
        
        const results = {
            imported: 0,
            skipped: 0,
            errors: []
        };

        // Process each file in the zip
        for (const [fileName, file] of Object.entries(zip.files)) {
            if (file.dir) continue;
            
            try {
                const buffer = await file.async('nodebuffer');
                const extension = path.extname(fileName).slice(1).toLowerCase();
                const name = path.basename(fileName, path.extname(fileName));
                
                // Validate file type
                const validExtensions = ['png', 'jpg', 'jpeg', 'gif', 'svg', 'webp'];
                if (!validExtensions.includes(extension)) {
                    results.errors.push(`Skipping ${fileName}: unsupported format`);
                    results.skipped++;
                    continue;
                }

                // Check if emoji already exists
                const finalName = options.prefix ? `${options.prefix}_${name}` : name;
                const existing = await EmojiCustom.findOneByName(finalName);
                
                if (existing && !options.overwrite) {
                    results.errors.push(`Skipping ${fileName}: emoji '${finalName}' already exists`);
                    results.skipped++;
                    continue;
                }

                // Upload emoji
                await uploadEmojiCustomWithBuffer(
                    userId,
                    buffer,
                    `image/${extension === 'jpg' ? 'jpeg' : extension}`,
                    {
                        name: finalName,
                        extension: extension === 'svg' ? 'svg+xml' : extension,
                        aliases: undefined
                    }
                );

                results.imported++;
                
            } catch (error) {
                const errorMessage = error instanceof Error ? error.message : 'Unknown error';
                results.errors.push(`Failed to import ${fileName}: ${errorMessage}`);
                
                if (!options.skipInvalid) {
                    throw error;
                }
                
                results.skipped++;
            }
        }

        return results;
    }

    // Export all custom emojis to a zip file
    static async exportToZip(userId: string): Promise<Buffer> {
        if (!(await hasPermissionAsync(userId, 'manage-emoji'))) {
            throw new Meteor.Error('not_authorized');
        }

        const JSZip = require('jszip');
        const zip = new JSZip();
        
        const allEmojis = await EmojiCustom.find({}).toArray();
        
        // Add each emoji file to zip
        await Promise.all(
            allEmojis.map(async (emoji) => {
                try {
                    const fileName = `${emoji.name}.${emoji.extension}`;
                    const fileBuffer = await RocketChatFileEmojiCustomInstance.getFileBuffer(fileName);
                    
                    if (fileBuffer) {
                        zip.file(fileName, fileBuffer);
                        
                        // Add metadata file
                        const metadata = {
                            name: emoji.name,
                            aliases: emoji.aliases,
                            extension: emoji.extension,
                            _id: emoji._id,
                            _updatedAt: emoji._updatedAt
                        };
                        
                        zip.file(`${emoji.name}.json`, JSON.stringify(metadata, null, 2));
                    }
                } catch (error) {
                    console.error(`Failed to export emoji ${emoji.name}:`, error);
                }
            })
        );

        // Generate zip buffer
        return zip.generateAsync({ type: 'nodebuffer', compression: 'DEFLATE' });
    }

    // Bulk delete emojis by IDs
    static async bulkDelete(userId: string, emojiIds: string[]): Promise<{
        deleted: number;
        errors: string[];
    }> {
        if (!(await hasPermissionAsync(userId, 'manage-emoji'))) {
            throw new Meteor.Error('not_authorized');
        }

        const results = {
            deleted: 0,
            errors: []
        };

        await Promise.all(
            emojiIds.map(async (emojiId) => {
                try {
                    await deleteEmojiCustom(userId, emojiId);
                    results.deleted++;
                } catch (error) {
                    const errorMessage = error instanceof Error ? error.message : 'Unknown error';
                    results.errors.push(`Failed to delete emoji ${emojiId}: ${errorMessage}`);
                }
            })
        );

        return results;
    }

    // Update multiple emojis with new aliases
    static async bulkUpdateAliases(
        userId: string,
        updates: Array<{ _id: string; aliases: string[] }>
    ): Promise<{
        updated: number;
        errors: string[];
    }> {
        if (!(await hasPermissionAsync(userId, 'manage-emoji'))) {
            throw new Meteor.Error('not_authorized');
        }

        const results = {
            updated: 0,
            errors: []
        };

        await Promise.all(
            updates.map(async ({ _id, aliases }) => {
                try {
                    await EmojiCustom.setAliases(_id, aliases);
                    
                    // Broadcast update
                    const emoji = await EmojiCustom.findOneById(_id);
                    if (emoji) {
                        CustomEmojiSync.broadcastEmojiUpdate(emoji);
                    }
                    
                    results.updated++;
                } catch (error) {
                    const errorMessage = error instanceof Error ? error.message : 'Unknown error';
                    results.errors.push(`Failed to update emoji ${_id}: ${errorMessage}`);
                }
            })
        );

        return results;
    }
}
```

### **2. Analytics and Usage Tracking**

#### **Custom Emoji Analytics**
```typescript
// Analytics for custom emoji usage
export class CustomEmojiAnalytics {
    
    // Track emoji usage in messages
    static async trackEmojiUsage(
        emojiName: string,
        messageId: string,
        userId: string,
        roomId: string
    ): Promise<void> {
        const usageData = {
            emojiName,
            messageId,
            userId,
            roomId,
            timestamp: new Date(),
            type: 'message'
        };

        // Store usage data (implement according to your analytics system)
        await this.storeUsageData(usageData);
    }

    // Get popular custom emojis
    static async getPopularCustomEmojis(
        timeframe: 'day' | 'week' | 'month' = 'week',
        limit: number = 20
    ): Promise<Array<{
        name: string;
        usageCount: number;
        _id: string;
        url: string;
    }>> {
        const days = timeframe === 'day' ? 1 : timeframe === 'week' ? 7 : 30;
        const startDate = new Date(Date.now() - days * 24 * 60 * 60 * 1000);

        // Aggregation pipeline to get popular emojis
        const pipeline = [
            {
                $match: {
                    ts: { $gte: startDate },
                    // Match messages containing custom emojis
                    msg: { $regex: /:[a-zA-Z0-9_+-]+:/ }
                }
            },
            {
                $project: {
                    customEmojis: {
                        $regexFindAll: {
                            input: '$msg',
                            regex: ':([a-zA-Z0-9_+-]+):',
                            options: 'g'
                        }
                    }
                }
            },
            {
                $unwind: '$customEmojis'
            },
            {
                $group: {
                    _id: '$customEmojis.captures',
                    usageCount: { $sum: 1 }
                }
            },
            {
                $lookup: {
                    from: 'custom_emoji',
                    localField: '_id',
                    foreignField: 'name',
                    as: 'emojiData'
                }
            },
            {
                $match: {
                    'emojiData.0': { $exists: true }
                }
            },
            {
                $project: {
                    name: '$_id',
                    usageCount: 1,
                    _id: '$emojiData.0._id',
                    extension: '$emojiData.0.extension'
                }
            },
            {
                $sort: { usageCount: -1 }
            },
            {
                $limit: limit
            }
        ];

        const results = await Messages.aggregate(pipeline).toArray();
        
        return results.map(result => ({
            name: result.name,
            usageCount: result.usageCount,
            _id: result._id,
            url: `/custom-emoji/${encodeURIComponent(result.name)}.${result.extension}`
        }));
    }

    // Get emoji usage statistics
    static async getEmojiStats(): Promise<{
        totalCustomEmojis: number;
        totalUsage: number;
        averageUsagePerEmoji: number;
        mostActiveUsers: Array<{ userId: string; usageCount: number }>;
        usageTrends: Array<{ date: string; count: number }>;
    }> {
        const totalCustomEmojis = await EmojiCustom.countDocuments();
        
        // Calculate total usage (simplified - would need proper usage tracking)
        const last30Days = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);
        
        const usageStats = await Messages.aggregate([
            {
                $match: {
                    ts: { $gte: last30Days },
                    msg: { $regex: /:[a-zA-Z0-9_+-]+:/ }
                }
            },
            {
                $group: {
                    _id: null,
                    totalMessages: { $sum: 1 },
                    users: { $addToSet: '$u._id' }
                }
            }
        ]).toArray();

        const totalUsage = usageStats[0]?.totalMessages || 0;
        const averageUsagePerEmoji = totalCustomEmojis > 0 ? totalUsage / totalCustomEmojis : 0;

        return {
            totalCustomEmojis,
            totalUsage,
            averageUsagePerEmoji,
            mostActiveUsers: [], // Would implement based on usage tracking
            usageTrends: []      // Would implement based on usage tracking
        };
    }

    private static async storeUsageData(usageData: any): Promise<void> {
        // Implement usage data storage
        // This could be in a separate collection, analytics service, etc.
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Animated Emoji Support**: Enhanced GIF and APNG handling
- **Emoji Packs**: Organized collections of related emojis
- **Emoji Reactions Integration**: Seamless integration with message reactions
- **Smart Categorization**: AI-powered emoji categorization and tagging

### **2. Performance Improvements**
- **CDN Integration**: Global emoji asset delivery
- **Lazy Loading**: On-demand emoji loading for large collections
- **Image Optimization**: Advanced compression and format selection
- **Caching Strategy**: Multi-tier caching for optimal performance

### **3. Management Enhancements**
- **Advanced Admin Interface**: Rich emoji management dashboard
- **Usage Analytics**: Comprehensive emoji usage insights
- **Approval Workflow**: Moderated emoji submission process
- **Backup and Restore**: Automated emoji backup and recovery

---

*The Custom Emoji module provides a comprehensive system for organizations to create and manage their unique visual communication identity, offering robust file processing, real-time synchronization, and advanced management capabilities for personalized messaging experiences.*