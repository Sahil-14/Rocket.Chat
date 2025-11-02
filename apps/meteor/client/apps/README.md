# Apps Module Documentation

## Overview
The `apps` folder contains the Rocket.Chat Apps Engine client-side integration and management functionality. This module provides the infrastructure for third-party app development, installation, and management within the Rocket.Chat ecosystem.

## Role and Purpose
- **Primary Role**: Manages Rocket.Chat apps framework and third-party integrations
- **Purpose**: Provides app development, installation, and runtime management capabilities
- **Integration**: Works with AppsContext and various providers for app state management

## Folder Structure

```
apps/
├── @types/
│   └── IOrchestrator.ts
├── gameCenter/
├── orchestrator.ts
└── RealAppsEngineUIHost.ts
```

## Key Components

### 1. Orchestrator (`orchestrator.ts`)
**Purpose**: Central management system for apps lifecycle and operations

**Key Features**:
- **App Lifecycle Management**: Handles app installation, updates, and removal
- **Marketplace Integration**: Manages app discovery and installation from marketplace
- **Settings Management**: Handles app-specific configuration and settings
- **Permission Management**: Manages app permissions and user grants
- **Error Handling**: Provides comprehensive error handling for app operations

**Core Functions**:
```typescript
interface IAppsOrchestrator {
  load(): Promise<void>;
  getAppClientManager(): AppClientManager;
  handleError(error: unknown): void;
  getInstalledApps(): Promise<App[]>;
  getAppsFromMarketplace(isAdminUser?: boolean): Promise<{ apps: App[]; error?: unknown }>;
  installApp(appId: string, version: string, permissionsGranted?: IPermission[]): Promise<App>;
  updateApp(appId: string, version: string, permissionsGranted?: IPermission[]): Promise<App>;
  setAppSettings(appId: string, settings: ISetting[]): Promise<void>;
  buildExternalUrl(appId: string, purchaseType?: 'buy' | 'subscription', details?: boolean): Promise<IAppExternalURL>;
}
```

### 2. Real Apps Engine UI Host (`RealAppsEngineUIHost.ts`)
**Purpose**: Provides UI host implementation for apps engine

**Key Features**:
- **UI Component Rendering**: Renders app UI components within Rocket.Chat
- **Event Handling**: Manages app events and interactions
- **State Management**: Handles app state and data flow
- **Integration Layer**: Bridges app UI with Rocket.Chat interface

### 3. Game Center (`gameCenter/`)
**Purpose**: Manages gaming and entertainment apps functionality

**Features**:
- **Game Integration**: Handles game app installations and management
- **Gaming Features**: Provides gaming-specific functionality
- **Score Tracking**: Manages game scores and leaderboards
- **Game State**: Handles game state management

### 4. Type Definitions (`@types/`)
**Purpose**: Provides TypeScript type definitions for apps framework

**Key Types**:
- `IOrchestrator`: Main orchestrator interface
- `IAppExternalURL`: External URL management
- `ICategory`: App category definitions
- `App`: App data structure

## Core Functionality

### App Management
- **Installation**: Install apps from marketplace or private sources
- **Updates**: Handle app updates and version management
- **Removal**: Uninstall apps and clean up resources
- **Configuration**: Manage app settings and preferences

### Marketplace Integration
- **App Discovery**: Browse and search available apps
- **Installation Flow**: Streamlined app installation process
- **Version Management**: Handle app version compatibility
- **Dependency Resolution**: Manage app dependencies

### App Development Support
- **UI Components**: Provide UI component rendering
- **Event System**: Handle app events and interactions
- **State Management**: Manage app state and data
- **API Integration**: Provide app API access

### Security & Permissions
- **Permission Management**: Handle app permission requests
- **Security Validation**: Validate app security
- **Sandboxing**: Provide app isolation
- **Access Control**: Manage app access to Rocket.Chat features

## Technical Implementation

### App Lifecycle
```typescript
// App installation flow
App Discovery → Permission Request → Installation → Configuration → Activation
```

### State Management
- Uses AppsContext for global app state
- Local state for app-specific functionality
- Real-time updates for app status changes
- Persistent storage for app settings

### Integration Points
- **AppsContext**: Global app state management
- **REST API**: Server communication for app operations
- **WebSocket**: Real-time app status updates
- **Local Storage**: App settings persistence

## Usage Examples

### App Installation
```typescript
import { useAppsOrchestrator } from '../contexts/AppsContext';

const AppInstaller = () => {
  const { orchestrator } = useAppsOrchestrator();
  
  const handleInstall = async (appId: string, version: string) => {
    try {
      const app = await orchestrator.installApp(appId, version);
      console.log('App installed:', app.name);
    } catch (error) {
      console.error('Installation failed:', error);
    }
  };
  
  return (
    <AppInstallButton 
      appId="my-app"
      version="1.0.0"
      onInstall={handleInstall}
    />
  );
};
```

### App Settings Management
```typescript
import { useAppsOrchestrator } from '../contexts/AppsContext';

const AppSettings = () => {
  const { orchestrator } = useAppsOrchestrator();
  
  const handleSettingsUpdate = async (appId: string, settings: ISetting[]) => {
    try {
      await orchestrator.setAppSettings(appId, settings);
      console.log('Settings updated successfully');
    } catch (error) {
      console.error('Settings update failed:', error);
    }
  };
  
  return (
    <AppSettingsForm 
      appId="my-app"
      onSave={handleSettingsUpdate}
    />
  );
};
```

### Marketplace Integration
```typescript
import { useAppsOrchestrator } from '../contexts/AppsContext';

const Marketplace = () => {
  const { orchestrator } = useAppsOrchestrator();
  
  const loadApps = async () => {
    try {
      const { apps } = await orchestrator.getAppsFromMarketplace();
      return apps;
    } catch (error) {
      console.error('Failed to load apps:', error);
      return [];
    }
  };
  
  return (
    <MarketplaceGrid 
      loadApps={loadApps}
      onInstall={handleInstall}
    />
  );
};
```

## App Development

### Creating App UI Components
```typescript
import { useAppsEngineUIHost } from '../apps/RealAppsEngineUIHost';

const AppComponent = () => {
  const { renderComponent, handleEvent } = useAppsEngineUIHost();
  
  const handleAppAction = (action: string, data: any) => {
    handleEvent('app-action', { action, data });
  };
  
  return (
    <div>
      {renderComponent('my-app-component', {
        onAction: handleAppAction
      })}
    </div>
  );
};
```

### App Event Handling
```typescript
import { useAppsEngineUIHost } from '../apps/RealAppsEngineUIHost';

const AppEventHandler = () => {
  const { handleEvent, subscribeToEvents } = useAppsEngineUIHost();
  
  useEffect(() => {
    const unsubscribe = subscribeToEvents((event) => {
      switch (event.type) {
        case 'app-message':
          handleAppMessage(event.data);
          break;
        case 'app-action':
          handleAppAction(event.data);
          break;
      }
    });
    
    return unsubscribe;
  }, []);
  
  return <AppInterface />;
};
```

## Dependencies
- `@rocket.chat/apps-engine`: Apps engine core functionality
- `@rocket.chat/core-typings`: Type definitions
- `@rocket.chat/ui-contexts`: UI context utilities
- `react`: Core React functionality

## Error Handling
- App installation failures
- Permission request denials
- App runtime errors
- Marketplace connectivity issues
- Version compatibility conflicts

## Security Considerations
- App sandboxing and isolation
- Permission validation
- Code execution security
- Data access controls
- App signature verification

## Performance Considerations
- App loading optimization
- Memory management for app instances
- Lazy loading of app components
- Efficient app state updates

## Future Enhancements
- Advanced app marketplace features
- App analytics and metrics
- Enhanced app development tools
- Multi-app integration capabilities
- App performance monitoring 