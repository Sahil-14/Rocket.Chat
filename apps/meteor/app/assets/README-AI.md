# Assets Module - README-AI

## Overview

The **Assets Module** is Rocket.Chat's centralized static asset management system that handles the storage, processing, and delivery of application assets such as logos, favicons, backgrounds, and other branding elements. It provides a unified interface for managing visual assets across different themes and configurations.

## Core Functionality

### **Asset Management & Storage**
- **Centralized Storage**: GridFS-based storage for all application assets
- **Asset Types**: Logos, favicons, backgrounds, and custom branding elements
- **Theme Support**: Light and dark theme asset variants
- **Format Support**: Multiple image formats (SVG, PNG, JPG, ICO)

### **Asset Processing & Optimization**
- **Image Processing**: Sharp-based image manipulation and optimization
- **Size Validation**: Enforces dimension constraints for specific assets
- **Format Conversion**: Automatic format optimization and conversion
- **Quality Control**: Maintains consistent asset quality standards

### **Asset Delivery & Caching**
- **CDN Integration**: Configurable CDN support for asset delivery
- **Client Refresh**: Automatic client notification of asset updates
- **Caching Strategy**: Efficient asset caching and invalidation
- **URL Generation**: Dynamic asset URL generation with options

## Architecture Diagram

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Asset Upload  │───▶│  Asset Processor │───▶│  GridFS Storage │
│   (File/Buffer) │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  Settings Sync   │    │  Client Refresh │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │  Asset Delivery  │    │  CDN/Static     │
                       │                  │    │                 │
                       └──────────────────┘    └─────────────────┘
```

## Key Components

### **Assets Configuration (`server/assets.ts`)**
Defines all supported asset types and their constraints.

```typescript
const assets: IRocketChatAssetsConfig = {
    logo: {
        label: 'logo (svg, png, jpg)',
        defaultUrl: 'images/logo/logo.svg',
        constraints: {
            type: 'image',
            extensions: ['svg', 'png', 'jpg', 'jpeg'], // Supports multiple image formats
        },
        wizard: {
            step: 3,        // Setup wizard step for logo configuration
            order: 2,       // Order within the step
        },
    },
    logo_dark: {
        label: 'logo - dark theme (svg, png, jpg)',
        defaultUrl: 'images/logo/logo_dark.svg',
        constraints: {
            type: 'image',
            extensions: ['svg', 'png', 'jpg', 'jpeg'],
        },
    },
    favicon_16: {
        label: 'favicon 16x16 (png)',
        defaultUrl: 'images/logo/favicon-16x16.png',
        constraints: {
            type: 'image',
            extensions: ['png'],
            width: 16,      // Enforces exact width constraint
            height: 16,     // Enforces exact height constraint
        },
    },
    background: {
        label: 'login background (svg, png, jpg)',
        constraints: {
            type: 'image',
            extensions: ['svg', 'png', 'jpg', 'jpeg'],
        },
    },
};
```

### **RocketChatAssets Class (`server/assets.ts`)**
Core class for asset management operations.

```typescript
class RocketChatAssetsClass {
    get assets(): IRocketChatAssets {
        // Returns current asset configuration with all registered asset types
        return assets;
    }

    public async setAssetWithBuffer(
        file: Buffer,
        contentType: string,
        asset: string,
    ): Promise<{
        key: string;
        value: IRocketChatAsset;
    }> {
        // Processes and stores asset from buffer data
        const assetConfig = assets[asset];
        if (!assetConfig) {
            throw new Error(`Asset "${asset}" not found`); // Validates asset type exists
        }

        // Validates file format against asset constraints
        const extension = getExtension(contentType);
        if (!assetConfig.constraints.extensions.includes(extension)) {
            throw new Error(`Invalid file type. Expected: ${assetConfig.constraints.extensions.join(', ')}`);
        }

        // Processes image if constraints specify dimensions
        let processedFile = file;
        if (assetConfig.constraints.width && assetConfig.constraints.height) {
            processedFile = await this.processImage(file, {
                width: assetConfig.constraints.width,
                height: assetConfig.constraints.height,
            });
        }

        // Stores processed asset in GridFS
        const key = `assets_${asset}`;
        await RocketChatAssetsInstance.put(processedFile, {
            filename: `${asset}.${extension}`,
            contentType,
        });

        // Updates settings with new asset information
        const value = {
            url: await this.getURL(asset),
            defaultUrl: assetConfig.defaultUrl,
        };

        await settings.set(key, value);
        return { key, value };
    }

    public async unsetAsset(asset: string): Promise<void> {
        // Removes asset and resets to default
        const key = `assets_${asset}`;
        const assetConfig = assets[asset];
        
        if (!assetConfig) {
            throw new Error(`Asset "${asset}" not found`);
        }

        // Removes asset from GridFS storage
        await RocketChatAssetsInstance.delete(key);
        
        // Resets setting to default URL
        await settings.set(key, { defaultUrl: assetConfig.defaultUrl });
        
        // Notifies clients of asset change
        this.refreshClients();
    }

    public refreshClients(): boolean {
        // Triggers client refresh to pick up asset changes
        return WebAppInternals.reloadClientPrograms();
    }
}
```

### **Asset Processing Functions (`server/assets.ts`)**
Image processing and optimization utilities.

```typescript
async function processAsset(settingKey: string, settingValue: any): Promise<Record<string, any> | undefined> {
    // Processes asset settings and handles file uploads
    if (settingValue && typeof settingValue === 'object' && settingValue.file) {
        const asset = settingKey.replace('assets_', ''); // Extracts asset name from setting key
        const assetConfig = assets[asset];
        
        if (!assetConfig) {
            return; // Skips processing for unknown asset types
        }

        try {
            // Processes uploaded file and stores in assets
            const result = await RocketChatAssets.setAssetWithBuffer(
                settingValue.file,
                settingValue.contentType,
                asset,
            );
            
            // Returns processed asset information
            return {
                [settingKey]: result.value,
            };
        } catch (error) {
            console.error(`Error processing asset ${asset}:`, error);
            throw error;
        }
    }
}

async function processImage(file: Buffer, options: { width: number; height: number }): Promise<Buffer> {
    // Uses Sharp library for image processing and resizing
    const { width, height } = options;
    
    try {
        // Resizes image to exact dimensions while maintaining aspect ratio
        const processedImage = await sharp(file)
            .resize(width, height, {
                fit: 'contain',      // Maintains aspect ratio
                background: { r: 0, g: 0, b: 0, alpha: 0 } // Transparent background
            })
            .png()                  // Converts to PNG for consistency
            .toBuffer();
        
        return processedImage;
    } catch (error) {
        console.error('Image processing error:', error);
        throw new Error('Failed to process image');
    }
}
```

### **Asset URL Generation (`server/assets.ts`)**
Dynamic URL generation for asset delivery.

```typescript
public getURL(assetName: string, options = { cdn: false, full: true }): string {
    // Generates asset URL with configurable options
    const asset = this.assets[assetName];
    if (!asset) {
        throw new Error(`Asset "${assetName}" not found`);
    }

    // Constructs URL based on configuration
    if (options.cdn && settings.get('CDN_PREFIX')) {
        // Uses CDN prefix if configured and requested
        return `${settings.get('CDN_PREFIX')}/${asset.url}`;
    }

    if (options.full) {
        // Generates full URL including domain
        return getURL(asset.url);
    }

    // Returns relative URL
    return asset.url;
}

export async function addAssetToSetting(asset: string, value: IRocketChatAsset, options?: Partial<ISetting>): Promise<void> {
    // Adds asset to settings with optional configuration
    const key = `assets_${asset}`;
    
    // Registers setting with asset configuration
    await settingsRegistry.add(key, {
        group: 'Assets',
        section: 'Assets',
        type: 'asset',
        public: true,
        ...options,
    });

    // Sets initial asset value
    await settings.set(key, value);
}
```

## Working Flow Diagrams

### **Asset Upload Flow**
```
1. File Upload (Buffer/File)
   ↓
2. Asset Validation - Check type and constraints
   ↓
3. Image Processing - Resize/optimize if needed
   ↓
4. GridFS Storage - Store processed asset
   ↓
5. Settings Update - Update asset configuration
   ↓
6. Client Refresh - Notify clients of changes
   ↓
7. Asset Delivery - Serve asset via URL
```

### **Asset Retrieval Flow**
```
1. Asset Request
   ↓
2. Settings Lookup - Find asset configuration
   ↓
3. URL Generation - Build delivery URL
   ↓
4. CDN Check - Apply CDN prefix if configured
   ↓
5. Asset Delivery - Serve from GridFS or CDN
   ↓
6. Client Caching - Browser caches asset
```

### **Asset Update Flow**
```
1. Asset Replacement
   ↓
2. Old Asset Removal - Delete from GridFS
   ↓
3. New Asset Processing - Validate and process
   ↓
4. Storage Update - Store new asset
   ↓
5. Settings Sync - Update configuration
   ↓
6. Client Notification - Trigger refresh
   ↓
7. Cache Invalidation - Clear old asset cache
```

## Usage Examples

### **Setting Asset from Buffer**
```typescript
import { RocketChatAssets } from './assets';

// Upload logo from buffer
const logoBuffer = fs.readFileSync('logo.png');
const result = await RocketChatAssets.setAssetWithBuffer(
    logoBuffer,
    'image/png',
    'logo'
);

console.log('Asset stored:', result.key, result.value.url);
```

### **Retrieving Asset URL**
```typescript
// Get asset URL with different options
const logoUrl = RocketChatAssets.getURL('logo');
const logoUrlFull = RocketChatAssets.getURL('logo', { full: true });
const logoUrlCDN = RocketChatAssets.getURL('logo', { cdn: true });

console.log('Logo URL:', logoUrl);
console.log('Full URL:', logoUrlFull);
console.log('CDN URL:', logoUrlCDN);
```

### **Removing Asset**
```typescript
// Remove custom asset and reset to default
await RocketChatAssets.unsetAsset('logo');
// Asset is now reset to default logo from public/images/logo/logo.svg
```

### **Custom Asset Registration**
```typescript
// Add custom asset type to configuration
const customAssets = {
    ...assets,
    custom_logo: {
        label: 'Custom Logo',
        defaultUrl: 'images/custom/default.svg',
        constraints: {
            type: 'image',
            extensions: ['svg', 'png'],
            width: 200,
            height: 100,
        },
    },
};
```

## Configuration

### **Asset Types & Constraints**
- **Logo Assets**: Main application logos for light/dark themes
- **Favicon Assets**: Browser tab icons in multiple sizes
- **Background Assets**: Login and background images
- **Custom Assets**: Extensible asset system for custom branding

### **Settings**
- **`CDN_PREFIX`**: CDN URL prefix for asset delivery
- **`Site_Url`**: Base URL for asset URL generation
- **`uniqueID`**: Unique identifier for asset caching

### **Environment Variables**
- **`ASSETS_STORAGE_PATH`**: Custom storage path for assets
- **`ASSETS_CDN_ENABLED`**: Enable/disable CDN integration
- **`ASSETS_CACHE_TTL`**: Asset cache time-to-live

## Performance Considerations

### **Storage Optimization**
- **GridFS Storage**: Efficient binary storage for large assets
- **Image Processing**: On-demand processing and optimization
- **Caching Strategy**: Browser and CDN caching for fast delivery

### **Delivery Optimization**
- **CDN Integration**: Global asset delivery through CDN
- **Format Optimization**: Automatic format conversion for best performance
- **Size Constraints**: Enforced dimensions for consistent loading

## Security Features

### **Input Validation**
- **File Type Validation**: Strict extension and MIME type checking
- **Size Constraints**: Enforced dimensions and file size limits
- **Content Validation**: Image format and integrity verification

### **Access Control**
- **Permission Checks**: Asset management requires appropriate permissions
- **URL Security**: Secure asset URL generation and delivery
- **Storage Isolation**: GridFS-based secure storage

## Integration Points

### **Core Rocket.Chat**
- **Settings Module**: Uses for asset configuration storage
- **File System**: Integrates with Rocket.Chat's file management
- **WebApp**: Client refresh and asset delivery integration

### **External Dependencies**
- **Sharp**: Image processing and optimization
- **GridFS**: MongoDB-based file storage
- **Connect**: HTTP middleware for asset serving

## Monitoring & Debugging

### **Asset Health Checks**
```typescript
// Check asset availability
const assetStatus = await Promise.all(
    Object.keys(RocketChatAssets.assets).map(async (asset) => {
        try {
            const url = RocketChatAssets.getURL(asset);
            const exists = await checkAssetExists(url);
            return { asset, exists, url };
        } catch (error) {
            return { asset, exists: false, error: error.message };
        }
    })
);
```

### **Storage Monitoring**
```typescript
// Monitor GridFS storage usage
const stats = await RocketChatAssetsInstance.stats();
console.log('Assets storage:', {
    totalSize: stats.totalSize,
    fileCount: stats.fileCount,
    averageFileSize: stats.totalSize / stats.fileCount
});
```

## Troubleshooting

### **Common Issues**

#### **Asset Not Loading**
```typescript
// Check asset configuration
const asset = RocketChatAssets.assets['logo'];
console.log('Asset config:', asset);

// Verify asset URL
const url = RocketChatAssets.getURL('logo');
console.log('Asset URL:', url);

// Check if asset exists in storage
const exists = await RocketChatAssetsInstance.exists('assets_logo');
console.log('Asset exists:', exists);
```

#### **Image Processing Errors**
```typescript
// Check image constraints
const constraints = assets['logo'].constraints;
console.log('Constraints:', constraints);

// Validate file format
const extension = getExtension(contentType);
console.log('File extension:', extension, 'Allowed:', constraints.extensions);
```

#### **Client Refresh Issues**
```typescript
// Force client refresh
const refreshed = RocketChatAssets.refreshClients();
console.log('Clients refreshed:', refreshed);

// Check WebApp status
console.log('WebApp ready:', WebAppInternals.isReady());
```

### **Debug Mode**
```typescript
// Enable detailed asset logging
if (process.env.NODE_ENV === 'development') {
    console.log('Available assets:', Object.keys(RocketChatAssets.assets));
    console.log('Asset configuration:', RocketChatAssets.assets);
}
```

## Best Practices

### **Asset Management**
- **Consistent Naming**: Use descriptive asset names for easy identification
- **Format Standards**: Prefer SVG for logos, PNG for icons, optimized JPG for photos
- **Size Optimization**: Use appropriate dimensions for each asset type

### **Performance Optimization**
- **CDN Usage**: Enable CDN for global asset delivery
- **Image Compression**: Use appropriate image formats and compression
- **Caching Strategy**: Implement proper cache headers for assets

## Future Enhancements

### **Planned Features**
- **Asset Versioning**: Version control for asset updates
- **Advanced Processing**: AI-powered image optimization
- **Asset Analytics**: Usage tracking and performance metrics

### **Architecture Improvements**
- **Distributed Storage**: Multi-region asset storage
- **Smart Caching**: Intelligent cache invalidation
- **Asset Optimization**: Automatic format and size optimization

## Contributing

### **Development Setup**
```bash
# Navigate to the assets module
cd apps/meteor/app/assets

# Install dependencies
npm install

# Run tests
npm test
```

### **Adding New Asset Types**
```typescript
// Define new asset in configuration
const newAsset = {
    label: 'New Asset Type',
    defaultUrl: 'images/default/new-asset.svg',
    constraints: {
        type: 'image',
        extensions: ['svg', 'png'],
        width: 300,
        height: 200,
    },
};

// Register in assets configuration
assets.newAssetType = newAsset;
```

### **Testing**
```typescript
// Test asset operations
describe('Assets Module', () => {
    it('should set asset from buffer', async () => {
        const buffer = Buffer.from('test image data');
        const result = await RocketChatAssets.setAssetWithBuffer(
            buffer,
            'image/png',
            'test_asset'
        );
        expect(result.key).toBe('assets_test_asset');
    });
});
```

## Related Documentation

- [Rocket.Chat File System](../../file/README.md)
- [Settings Module](../../settings/README.md)
- [WebApp Integration](../../../client/README.md)
- [GridFS Documentation](https://docs.mongodb.com/manual/core/gridfs/)
- [Sharp Image Processing](https://sharp.pixelplumbing.com/)

---

*This module provides the foundation for Rocket.Chat's visual identity management, ensuring consistent branding and efficient asset delivery across all client applications.* 