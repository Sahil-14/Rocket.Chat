# @rocket.chat/ui-contexts

## Overview

The `ui-contexts` package is the **React contexts for UI state foundation** for Rocket.Chat, providing a comprehensive set of React Context providers and custom hooks that manage application-wide state and provide type-safe access to shared data. This package implements a sophisticated context architecture with full TypeScript support, offering everything from user authentication to routing state while maintaining consistency with Rocket.Chat's state management patterns and performance requirements.

## 🎯 **Purpose & Role**

### **1. State Management Foundation**
- Provides React Context providers for application-wide state
- Implements type-safe state management with comprehensive interfaces
- Offers custom hooks for easy state access and manipulation
- Enables centralized state management across all UI components

### **2. Context Architecture**
- Modular context design for easy maintenance and updates
- Comprehensive TypeScript support with strict type definitions
- Performance optimization with context splitting and memoization
- Accessibility compliance with proper context usage patterns

### **3. Application State Coordination**
- Coordinates state across different application layers
- Provides real-time state synchronization
- Implements efficient state updates and subscriptions
- Ensures consistent state management patterns

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI Contexts    │◄──►│   Application   │
│   Components    │    │   (State Mgmt)   │    │   State         │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Context Providers   │
                   │   • User Context      │
                   │   • Router Context    │
                   │   • Settings Context  │
                   │   • Modal Context     │
                   │   • Translation Context│
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **20+ Context Providers** with comprehensive functionality
- **50+ Custom Hooks** for state access and manipulation
- **Full TypeScript Support** with comprehensive type definitions
- **Performance Optimized** with context splitting
- **Real-time State Sync** with subscription patterns

## 🔧 **Core Contexts**

### **1. User Context**
User authentication and profile management:

```typescript
import type { IRoom, ISubscription, IUser } from '@rocket.chat/core-typings';
import type { OffCallbackHandler } from '@rocket.chat/emitter';
import type { ObjectId, Filter, FindOptions as MongoFindOptions, Document } from 'mongodb';
import { createContext } from 'react';

export type UserContextValue = {
  userId: string | null;
  user: IUser | null;
  queryPreference: <T>(
    key: string | ObjectId,
    defaultValue?: T,
  ) => [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => T | undefined];
  querySubscription: (
    query: Filter<Pick<ISubscription, 'rid' | 'name'>>,
    fields?: MongoFindOptions<ISubscription>['projection'],
    sort?: MongoFindOptions<ISubscription>['sort'],
  ) => [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => ISubscription | undefined];
  queryRoom: (
    query: Filter<Pick<IRoom, '_id'>>,
    fields?: Fields,
    sort?: Sort,
  ) => [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => IRoom | undefined];
  querySubscriptions: (
    query: SubscriptionQuery,
    options?: FindOptions,
  ) => [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => SubscriptionWithRoom[]];
  logout: () => Promise<void>;
  onLogout: (callback: () => void) => OffCallbackHandler;
};

export const UserContext = createContext<UserContextValue>({
  userId: null,
  user: null,
  queryPreference: () => [() => (): void => undefined, (): undefined => undefined],
  querySubscription: () => [() => (): void => undefined, (): undefined => undefined],
  queryRoom: () => [() => (): void => undefined, (): undefined => undefined],
  querySubscriptions: () => [() => (): void => undefined, (): [] => []],
  logout: () => Promise.resolve(),
  onLogout: () => (): void => undefined,
});
```

### **2. Router Context**
Application routing and navigation:

```typescript
import type { RoomType, RoomRouteData, DirectRoomRouteData, OmnichannelRoomRouteData, ChannelRouteData } from '@rocket.chat/core-typings';
import type { ReactNode } from 'react';
import { createContext } from 'react';

export type RouterContextValue = {
  subscribeToRouteChange(onRouteChange: () => void): () => void;
  getLocationPathname(): LocationPathname;
  getLocationSearch(): LocationSearch;
  getRouteParameters(): RouteParameters;
  getSearchParameters(): SearchParameters;
  getRouteName(): RouteName | undefined;
  buildRoutePath(to: To): LocationPathname | `${LocationPathname}?${LocationSearch}`;
  navigate(to: To, options?: { replace?: boolean; state?: any; relative?: RelativeRoutingType }): void;
  navigate(delta: number): void;
  defineRoutes(routes: RouteObject[]): () => void;
  getRoutes(): RouteObject[];
  subscribeToRoutesChange(onRoutesChange: () => void): () => void;
  getRoomRoute(
    roomType: RoomType,
    routeData: RoomRouteData,
  ): {
    path: LocationPathname;
  };
};

export const RouterContext = createContext<RouterContextValue>({
  subscribeToRouteChange: () => () => undefined,
  getLocationPathname: () => {
    throw new Error('not implemented');
  },
  getRouteParameters: () => {
    throw new Error('not implemented');
  },
  getLocationSearch: () => {
    throw new Error('not implemented');
  },
  getSearchParameters: () => {
    throw new Error('not implemented');
  },
  getRouteName: () => {
    throw new Error('not implemented');
  },
  buildRoutePath: () => {
    throw new Error('not implemented');
  },
  navigate: () => undefined,
  defineRoutes: () => () => undefined,
  getRoutes: () => {
    throw new Error('not implemented');
  },
  getRoomRoute: () => {
    throw new Error('not implemented');
  },
  subscribeToRoutesChange: () => () => undefined,
});
```

### **3. Settings Context**
Application settings and configuration:

```typescript
import type { ISetting } from '@rocket.chat/core-typings';
import { createContext } from 'react';

export type SettingsContextValue = {
  settings: Record<string, ISetting>;
  dispatch: (action: SettingsAction) => void;
  query: (
    query: Filter<ISetting>,
    options?: FindOptions,
  ) => [subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => ISetting[]];
};

export type SettingsContextQuery = {
  subscribe: (onStoreChange: () => void) => () => void;
  getSnapshot: () => ISetting[];
};

export const SettingsContext = createContext<SettingsContextValue>({
  settings: {},
  dispatch: () => undefined,
  query: () => [() => (): void => undefined, (): [] => []],
});
```

### **4. Authentication Context**
User authentication and login services:

```typescript
import type { ILoginService } from '@rocket.chat/core-typings';
import { createContext } from 'react';

export type AuthenticationContextValue = {
  isAuthenticated: boolean;
  isLoading: boolean;
  loginWithPassword: (username: string, password: string) => Promise<void>;
  loginWithService: (service: string) => Promise<void>;
  loginWithToken: (token: string) => Promise<void>;
  logout: () => Promise<void>;
  loginServices: ILoginService[];
};

export type LoginService = {
  service: string;
  clientId: string;
  custom: boolean;
  buttonLabelText?: string;
  buttonColor?: string;
  buttonIcon?: string;
};

export const AuthenticationContext = createContext<AuthenticationContextValue>({
  isAuthenticated: false,
  isLoading: false,
  loginWithPassword: () => Promise.resolve(),
  loginWithService: () => Promise.resolve(),
  loginWithToken: () => Promise.resolve(),
  logout: () => Promise.resolve(),
  loginServices: [],
});
```

### **5. Modal Context**
Modal state management:

```typescript
import type { ReactElement } from 'react';
import { createContext } from 'react';

export type ModalContextValue = {
  setModal: (modal: ReactElement | null) => void;
  currentModal: ReactElement | null;
};

export const ModalContext = createContext<ModalContextValue>({
  setModal: () => undefined,
  currentModal: null,
});
```

### **6. Translation Context**
Internationalization and localization:

```typescript
import type { TranslationKey, TranslationLanguage } from '@rocket.chat/i18n';
import { createContext } from 'react';

export type TranslationContextValue = {
  language: TranslationLanguage;
  languages: TranslationLanguage[];
  loadLanguage: (language: TranslationLanguage) => Promise<void>;
  t: (key: TranslationKey, options?: any) => string;
  has: (key: TranslationKey) => boolean;
};

export const TranslationContext = createContext<TranslationContextValue>({
  language: 'en',
  languages: [],
  loadLanguage: () => Promise.resolve(),
  t: (key) => key,
  has: () => false,
});
```

## 📋 **Context Categories**

### **1. User Management Contexts**
- **UserContext**: User authentication and profile data
- **UserPresenceContext**: User online/offline status
- **AvatarUrlContext**: User avatar URL management
- **AuthorizationContext**: User permissions and roles

### **2. Application State Contexts**
- **SettingsContext**: Application settings and configuration
- **SessionContext**: User session management
- **ConnectionStatusContext**: Server connection status
- **DeviceContext**: Device capabilities and constraints

### **3. UI State Contexts**
- **ModalContext**: Modal dialog state management
- **LayoutContext**: Application layout state
- **ToastMessagesContext**: Toast notification state
- **TooltipContext**: Tooltip state management

### **4. Communication Contexts**
- **RouterContext**: Application routing and navigation
- **ServerContext**: Server information and endpoints
- **AttachmentContext**: File attachment handling
- **CustomSoundContext**: Audio notification management

### **5. Feature Contexts**
- **ActionManagerContext**: Action management system
- **AuthenticationContext**: Login and authentication
- **TranslationContext**: Internationalization support

## 💡 **Usage Examples**

### **1. User Context Usage**
```typescript
import { useUser, useUserId, useUserSubscription } from '@rocket.chat/ui-contexts';

const UserProfile = () => {
  const user = useUser();
  const userId = useUserId();
  const subscription = useUserSubscription('room-id');
  
  if (!user) {
    return <div>Loading...</div>;
  }
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>User ID: {userId}</p>
      {subscription && (
        <p>Room: {subscription.name}</p>
      )}
    </div>
  );
};
```

### **2. Router Context Usage**
```typescript
import { useRouter, useRoute, useRouteParameter } from '@rocket.chat/ui-contexts';

const NavigationComponent = () => {
  const router = useRouter();
  const route = useRoute();
  const roomId = useRouteParameter('rid');
  
  const handleNavigate = () => {
    router.navigate({
      name: 'home',
      params: { tab: 'channels' }
    });
  };
  
  return (
    <div>
      <p>Current route: {route}</p>
      <p>Room ID: {roomId}</p>
      <button onClick={handleNavigate}>
        Go to Home
      </button>
    </div>
  );
};
```

### **3. Settings Context Usage**
```typescript
import { useSetting, useSettings, useSettingsDispatch } from '@rocket.chat/ui-contexts';

const SettingsComponent = () => {
  const theme = useSetting('theme');
  const settings = useSettings();
  const dispatch = useSettingsDispatch();
  
  const handleThemeChange = (newTheme) => {
    dispatch({
      type: 'SET_SETTING',
      payload: { key: 'theme', value: newTheme }
    });
  };
  
  return (
    <div>
      <p>Current theme: {theme}</p>
      <button onClick={() => handleThemeChange('dark')}>
        Dark Theme
      </button>
      <button onClick={() => handleThemeChange('light')}>
        Light Theme
      </button>
    </div>
  );
};
```

### **4. Modal Context Usage**
```typescript
import { useModal, useSetModal } from '@rocket.chat/ui-contexts';

const ModalComponent = () => {
  const currentModal = useModal();
  const setModal = useSetModal();
  
  const openModal = () => {
    setModal(
      <div>
        <h2>Modal Content</h2>
        <button onClick={() => setModal(null)}>
          Close
        </button>
      </div>
    );
  };
  
  return (
    <div>
      <button onClick={openModal}>
        Open Modal
      </button>
      {currentModal && (
        <div className="modal-overlay">
          {currentModal}
        </div>
      )}
    </div>
  );
};
```

### **5. Translation Context Usage**
```typescript
import { useTranslation, useLanguage, useLoadLanguage } from '@rocket.chat/ui-contexts';

const LocalizedComponent = () => {
  const { t, language, loadLanguage } = useTranslation();
  const currentLanguage = useLanguage();
  
  const handleLanguageChange = async (newLanguage) => {
    await loadLanguage(newLanguage);
  };
  
  return (
    <div>
      <h1>{t('welcome_message')}</h1>
      <p>Current language: {currentLanguage}</p>
      <button onClick={() => handleLanguageChange('es')}>
        {t('switch_to_spanish')}
      </button>
      <button onClick={() => handleLanguageChange('en')}>
        {t('switch_to_english')}
      </button>
    </div>
  );
};
```

### **6. Authentication Context Usage**
```typescript
import { useLoginWithPassword, useLoginServices, useLogout } from '@rocket.chat/ui-contexts';

const LoginComponent = () => {
  const loginWithPassword = useLoginWithPassword();
  const loginServices = useLoginServices();
  const logout = useLogout();
  
  const handleLogin = async (username, password) => {
    try {
      await loginWithPassword(username, password);
      console.log('Login successful');
    } catch (error) {
      console.error('Login failed:', error);
    }
  };
  
  const handleLogout = async () => {
    await logout();
    console.log('Logout successful');
  };
  
  return (
    <div>
      <form onSubmit={(e) => {
        e.preventDefault();
        const formData = new FormData(e.target);
        handleLogin(formData.get('username'), formData.get('password'));
      }}>
        <input name="username" placeholder="Username" />
        <input name="password" type="password" placeholder="Password" />
        <button type="submit">Login</button>
      </form>
      
      {loginServices.map(service => (
        <button key={service.service} onClick={() => loginWithService(service.service)}>
          Login with {service.buttonLabelText}
        </button>
      ))}
      
      <button onClick={handleLogout}>Logout</button>
    </div>
  );
};
```

## 🔗 **Context Integration Patterns**

### **1. Context Provider Composition**
```typescript
// Composing multiple context providers
const AppProviders = ({ children }) => {
  return (
    <UserContext.Provider value={userContextValue}>
      <SettingsContext.Provider value={settingsContextValue}>
        <RouterContext.Provider value={routerContextValue}>
          <ModalContext.Provider value={modalContextValue}>
            <TranslationContext.Provider value={translationContextValue}>
              {children}
            </TranslationContext.Provider>
          </ModalContext.Provider>
        </RouterContext.Provider>
      </SettingsContext.Provider>
    </UserContext.Provider>
  );
};
```

### **2. Custom Hook Composition**
```typescript
// Composing custom hooks for complex state
const useUserWithPermissions = () => {
  const user = useUser();
  const permissions = useAllPermissions();
  const isAdmin = useAtLeastOnePermission(['admin']);
  
  return {
    user,
    permissions,
    isAdmin,
    canManageUsers: permissions.includes('manage-users'),
    canManageRooms: permissions.includes('manage-rooms'),
  };
};

const useRoomWithSubscription = (roomId) => {
  const room = useUserRoom(roomId);
  const subscription = useUserSubscription(roomId);
  
  return {
    room,
    subscription,
    isSubscribed: !!subscription,
    isFavorite: subscription?.f || false,
  };
};
```

### **3. State Synchronization**
```typescript
// Synchronizing state across contexts
const useSynchronizedState = () => {
  const user = useUser();
  const settings = useSettings();
  const language = useLanguage();
  
  useEffect(() => {
    if (user && settings) {
      // Sync user preferences with settings
      const userPreferences = user.settings || {};
      Object.entries(userPreferences).forEach(([key, value]) => {
        if (settings[key] !== value) {
          // Update setting if different
        }
      });
    }
  }, [user, settings]);
  
  return { user, settings, language };
};
```

## 📁 **File Structure**

```
src/
├── UserContext.ts              # User authentication and profile
├── RouterContext.ts            # Application routing
├── SettingsContext.ts          # Application settings
├── AuthenticationContext.ts    # Login and authentication
├── ModalContext.ts             # Modal state management
├── TranslationContext.ts       # Internationalization
├── LayoutContext.ts            # Application layout
├── SessionContext.ts           # User session
├── ConnectionStatusContext.ts  # Server connection
├── DeviceContext.ts            # Device capabilities
├── UserPresenceContext.ts      # User online status
├── AvatarUrlContext.ts         # Avatar management
├── AuthorizationContext.ts     # User permissions
├── AttachmentContext.ts        # File attachments
├── CustomSoundContext.ts       # Audio notifications
├── ToastMessagesContext.ts     # Toast notifications
├── TooltipContext.ts           # Tooltip state
├── ActionManagerContext.ts     # Action management
├── ServerContext/              # Server information
├── hooks/                      # Custom hooks
│   ├── useUser.ts             # User-related hooks
│   ├── useRouter.ts           # Routing hooks
│   ├── useSettings.ts         # Settings hooks
│   ├── useTranslation.ts      # Translation hooks
│   └── useDevice.ts           # Device hooks
├── types/                      # Type definitions
└── index.ts                   # Main package exports
```

## 🔄 **Context Lifecycle**

### **1. Context Initialization**
- Context creation with default values
- Provider setup and value assignment
- Type-safe context value definition

### **2. State Management**
- Real-time state updates and subscriptions
- Efficient re-rendering with context optimization
- State synchronization across providers

### **3. Context Updates**
- State change propagation to consumers
- Performance optimization with context splitting
- Memory management and cleanup

### **4. Context Cleanup**
- Subscription cleanup and memory management
- Context provider unmounting
- State reset and cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Centralized State Management**
- Single source of truth for application state
- Consistent state management patterns
- Reduced prop drilling and component complexity

### **2. Type Safety**
- Full TypeScript support for all contexts
- Compile-time error detection for state access
- Comprehensive type definitions and interfaces

### **3. Performance Optimization**
- Context splitting for minimal re-renders
- Efficient subscription patterns
- Memory management and cleanup

### **4. Developer Experience**
- Custom hooks for easy state access
- Comprehensive documentation and examples
- Consistent API patterns across contexts

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Core Typings Integration**
- Integration with @rocket.chat/core-typings for type definitions
- Consistent data structures across the application
- Type-safe state management

### **2. DDP Client Integration**
- Real-time state synchronization with DDP client
- Subscription management for live updates
- Connection status monitoring

### **3. REST API Integration**
- Integration with @rocket.chat/rest-typings for API calls
- Type-safe API communication
- Error handling and retry logic

### **4. Internationalization Integration**
- Integration with @rocket.chat/i18n for translations
- Dynamic language switching
- Locale-specific formatting

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for context and hooks
- **typescript**: TypeScript support and type checking
- **@rocket.chat/password-policies**: Password validation

### **Peer Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/ddp-client**: Real-time communication
- **@rocket.chat/emitter**: Event emission system
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/i18n**: Internationalization
- **@rocket.chat/rest-typings**: REST API types

### **Development Dependencies**
- **@rocket.chat/tools**: Development utilities
- **mongodb**: Database types and interfaces

## 🚀 **Development Philosophy**

### **1. Context-First Architecture**
- Modular context design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive context value interfaces

### **2. Type Safety**
- Full TypeScript support for all contexts
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Performance First**
- Context splitting for minimal re-renders
- Efficient subscription patterns
- Memory management and cleanup

### **4. Developer Experience**
- Custom hooks for easy state access
- Comprehensive documentation and examples
- Consistent API patterns across contexts

### **5. Real-time Integration**
- Live state synchronization with DDP
- Efficient subscription management
- Connection status monitoring

The `ui-contexts` package serves as the foundation for all state management in Rocket.Chat, providing a comprehensive set of React Context providers and custom hooks that enable centralized, type-safe, and performant state management across the entire application. 