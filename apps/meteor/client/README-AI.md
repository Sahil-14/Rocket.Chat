# Rocket.Chat Client Architecture & Documentation

## Overview

The Rocket.Chat client is a React-based frontend application built on top of Meteor that provides a real-time chat interface. The client follows a modern architecture with TypeScript, React hooks, and a component-based structure.

## Architecture Overview

### Core Technologies
- **Meteor**: Real-time framework for reactive data
- **React**: UI library for component-based development
- **TypeScript**: Type-safe JavaScript development
- **FlowRouter**: Client-side routing
- **SDK Client**: Unified API for server communication

### Directory Structure

```
client/
├── main.ts                    # Application entry point
├── importPackages.ts          # Package imports
├── startup/                   # Application startup logic
├── lib/                       # Core utilities and helpers
├── components/                # Reusable UI components
├── views/                     # Page-level components
├── hooks/                     # Custom React hooks
├── providers/                 # React context providers
├── contexts/                  # React contexts
├── meteorOverrides/           # Meteor framework overrides
├── omnichannel/              # Omnichannel features
├── voip/                     # Voice over IP functionality
├── sidebar/                  # Sidebar components
├── sidebarv2/                # New sidebar implementation
└── apps/                     # Apps framework integration
```

## Startup Process

### 1. Application Entry (`main.ts`)

The application starts in `main.ts` with the following sequence:

```typescript
// 1. Service worker registration
import './serviceWorker';

// 2. Account initialization
import './startup/accounts';

// 3. FlowRouter setup
FlowRouter.wait();

// 4. Polyfills and core modules
import('@rocket.chat/fuselage-polyfills')
  .then(() => import('./meteorOverrides'))
  .then(() => import('./ecdh'))
  .then(() => import('./importPackages'))
  .then(() => import('./startup'))
  .then(() => import('./omnichannel'))
  .then(() => Promise.all([
    import('./views/admin'), 
    import('./views/marketplace'), 
    import('./views/account')
  ]));
```

### 2. Startup Sequence (`startup/`)

The startup directory contains initialization logic:

- **`startup.ts`**: Main startup logic with user presence and data synchronization
- **`accounts.ts`**: Authentication setup
- **`routes.tsx`**: Route definitions
- **`e2e.ts`**: End-to-end encryption setup
- **`roles.ts`**: User role management
- **`messageTypes.ts`**: Message type definitions

### 3. User Data Synchronization

The client maintains user data synchronization through:

```typescript
// From startup/startup.ts
Tracker.autorun(async () => {
  const uid = Meteor.userId();
  if (!uid) {
    removeLocalUserData();
    return;
  }
  
  const user = await synchronizeUserData(uid);
  // ... user presence and status management
});
```

## Server Communication

### 1. SDK Client (`sdk`)

The primary interface for server communication is the SDK client:

```typescript
import { sdk } from '../../app/utils/client/lib/SDKClient';

// Method calls
await sdk.call('sendMessage', message, previewUrls);

// REST API calls
await sdk.rest.get('/v1/me');
await sdk.rest.post('/v1/video-conference.start', { roomId, title });

// Real-time streams
sdk.stream('notify-user', [`${uid}/userData`], (data) => {
  // Handle real-time updates
});
```

### 2. Communication Patterns

#### Method Calls
```typescript
// Direct method calls
await sdk.call('sendMessage', message);
await sdk.call('userSetUtcOffset', utcOffset);
await sdk.call('slashCommand', { cmd, params, msg, triggerId });
```

#### REST API Calls
```typescript
// GET requests
const userData = await sdk.rest.get('/v1/me');

// POST requests
await sdk.rest.post('/v1/video-conference.start', { roomId, title });
await sdk.rest.post('/v1/statistics.telemetry', { params });

// PUT requests
await sdk.rest.put('/v1/settings/:_id', { value });

// DELETE requests
await sdk.rest.delete('/v1/settings/:_id');
```

#### Real-time Streams
```typescript
// Subscribe to real-time updates
const result = sdk.stream('notify-user', [`${uid}/userData`], (data) => {
  switch (data.type) {
    case 'inserted':
      Users.insert(user);
      break;
    case 'updated':
      Users.upsert({ _id: uid }, { $set: data.diff });
      break;
    case 'removed':
      Users.remove({ _id: uid });
      break;
  }
});
```

### 3. Error Handling

The client implements comprehensive error handling:

```typescript
// From lib/utils/callWithErrorHandling.ts
export const callWithErrorHandling = async <M extends ServerMethodName>(
  method: M,
  ...params: ServerMethodParameters<M>
): Promise<ServerMethodReturn<M>> => {
  try {
    return await sdk.call(method, ...params);
  } catch (error) {
    dispatchToastMessage({ type: 'error', message: error });
    throw error;
  }
};
```

### 4. DDP Over REST

For better performance, the client can use REST instead of DDP:

```typescript
// From meteorOverrides/ddpOverREST.ts
const withDDPOverREST = (_send) => {
  return function _sendOverREST(this, message, ...args) {
    if (shouldBypass(message)) {
      return _send.call(this, message, ...args);
    }
    
    const endpoint = Tracker.nonreactive(() => 
      (!Meteor.userId() ? 'method.callAnon' : 'method.call')
    );
    
    return sdk.rest.post(`/v1/${endpoint}/${method}`, restParams);
  };
};
```

## Component Architecture

### 1. Component Structure

Each component folder follows this structure:
```
ComponentName/
├── index.tsx              # Main component export
├── ContainerComponent.tsx  # Container component
├── contexts/              # Component-specific contexts
├── providers/             # Component-specific providers
├── components/            # Sub-components
├── hooks/                 # Custom hooks
└── libs/                  # Utilities
```

### 2. Component Categories

#### Core Components (`components/`)
- **UI Components**: Reusable UI elements (buttons, modals, etc.)
- **Feature Components**: Feature-specific components (voip, message, etc.)
- **Layout Components**: Layout and structure components

#### Views (`views/`)
- **Page Components**: Full page implementations
- **Feature Views**: Feature-specific page views
- **Admin Views**: Administration interfaces

### 3. State Management

The Rocket.Chat client uses a **hybrid state management approach** combining multiple patterns for optimal performance and developer experience:

#### 1. React Context API (Primary Global State)

The client extensively uses React Context for global state management:

```typescript
// Main context providers hierarchy
<ServerProvider>
  <UserProvider>
    <RoomProvider>
      <SettingsProvider>
        <AuthorizationProvider>
          <OmnichannelProvider>
            {/* App components */}
          </OmnichannelProvider>
        </AuthorizationProvider>
      </SettingsProvider>
    </RoomProvider>
  </UserProvider>
</ServerProvider>
```

**Key Context Providers:**

- **UserProvider**: Manages user data, preferences, and authentication state
- **RoomProvider**: Handles room-specific state and subscriptions
- **SettingsProvider**: Manages application settings and configuration
- **AuthorizationProvider**: Handles permissions and roles
- **OmnichannelProvider**: Manages live chat and omnichannel features

#### 2. Zustand Stores (Local State Management)

For component-specific state and complex local state, the client uses **Zustand**:

```typescript
// Example: Livechat Inquiry Store
export const useLivechatInquiryStore = create<{
  records: (ILivechatInquiryRecord & { alert?: boolean })[];
  add: (record: ILivechatInquiryRecord & { alert?: boolean }) => void;
  merge: (record: ILivechatInquiryRecord & { alert?: boolean }) => void;
  discard: (id: ILivechatInquiryRecord['_id']) => void;
  discardForRoom: (rid: IRoom['_id']) => void;
  discardAll: () => void;
}>()((set) => ({
  records: [],
  add: (record) => {
    set(({ records }) => ({ records: [...records, record] }));
  },
  merge: (record) => {
    set(({ records }) => {
      const index = records.findIndex((r) => r._id === record._id);
      if (index === -1) {
        return { records: [...records, record] };
      }
      records[index] = record;
      return { records: [...records] };
    });
  },
  discard: (id) => {
    set(({ records }) => ({ records: records.filter((r) => r._id !== id) }));
  },
  discardForRoom: (rid) => {
    set(({ records }) => ({ records: records.filter((r) => r.rid !== rid) }));
  },
  discardAll: () => {
    set(() => ({ records: [] }));
  },
}));
```

**Zustand Usage Patterns:**
- **Local Component State**: Complex form state, UI interactions
- **Feature-Specific State**: Livechat inquiries, message selection
- **Cached Data**: Settings, user preferences
- **Real-time Updates**: Message queues, notifications

#### 3. Meteor Collections (Reactive Data)

For server-synchronized data, the client uses **Meteor's reactive collections**:

```typescript
// Reactive collection with Tracker.autorun
Tracker.autorun(async () => {
  const uid = Meteor.userId();
  if (!uid) {
    removeLocalUserData();
    return;
  }
  
  const user = await synchronizeUserData(uid);
  // ... user presence and status management
});

// Collection observers for real-time updates
Messages.find({ rid: roomId }).observe({
  added: (message) => { 
    // Handle new message
    console.log('New message:', message);
  },
  changed: (message) => { 
    // Handle message update
    console.log('Message updated:', message);
  },
  removed: (message) => { 
    // Handle message deletion
    console.log('Message removed:', message);
  }
});
```

**Meteor Collection Features:**
- **Automatic Synchronization**: Data syncs with server automatically
- **Reactive Updates**: UI updates when data changes
- **Offline Support**: Local caching with sync on reconnection
- **Real-time Streaming**: WebSocket-based live updates

#### 4. Custom Hooks (State Logic Encapsulation)

The client uses custom hooks to encapsulate state logic:

```typescript
// Async state management
export const useAsyncState = <T>(initialValue?: T | (() => T)): AsyncStateObject<T> => {
  const [state, setState] = useSafely(
    useState<AsyncState<T>>(() => {
      if (typeof initialValue === 'undefined') {
        return asyncState.loading<T>();
      }
      return asyncState.resolved<T>(
        typeof initialValue === 'function' ? (initialValue as () => T)() : initialValue
      );
    }),
  );

  const resolve = useCallback(
    (value: T | ((prev: T | undefined) => T)) => {
      setState((state) => {
        if (typeof value === 'function') {
          return asyncState.resolve(state, (value as (prev: T | undefined) => T)(state.value));
        }
        return asyncState.resolve(state, value);
      });
    },
    [setState],
  );

  const reject = useCallback(
    (error: Error) => {
      setState((state) => asyncState.reject(state, error));
    },
    [setState],
  );

  return useMemo(
    () => ({
      ...state,
      resolve,
      reject,
      reset,
      update,
    }),
    [state, resolve, reject, reset, update],
  );
};

// Reactive value hook
export const useReactiveValue = <T>(getValue: () => T): T => {
  const [value, setValue] = useState(getValue);
  
  useEffect(() => {
    const computation = Tracker.autorun(() => {
      setValue(getValue());
    });
    
    return () => computation.stop();
  }, [getValue]);
  
  return value;
};
```

#### 5. React Query (Server State Management)

For server state management, the client uses **React Query**:

```typescript
// Example: Marketplace apps query
const { isPending: isMarketplaceDataLoading, data: marketplaceData } = useQuery({
  queryKey: ['marketplace', 'apps-stored', instance.data, marketplace.data],
  queryFn: () => storeQueryFunction(marketplace, instance),
  enabled: marketplace.isFetched && instance.isFetched,
  placeholderData: keepPreviousData,
});

// Example: Settings mutation
const saveSettings = useMethod('saveSettings');
const { mutate: saveSettingsMutation } = useMutation({
  mutationFn: saveSettings,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['settings'] });
  },
});
```

#### 6. Local Storage (Persistent State)

For user preferences and persistent data:

```typescript
// Local storage hooks
const [userLanguage, setUserLanguage] = useLocalStorage('userLanguage', '');
const [recentEmojis, setRecentEmojis] = useLocalStorage<string[]>('emoji.recent', []);
const [frequentEmojis, setFrequentEmojis] = useLocalStorage<[string, number][]>('emoji.frequent', []);
```

#### 7. State Management Architecture

**State Management Hierarchy:**

1. **Global State (Context)**: User, authentication, app-wide settings
2. **Feature State (Zustand)**: Complex feature-specific state
3. **Server State (React Query)**: API calls and server data
4. **Reactive State (Meteor)**: Real-time synchronized data
5. **Local State (useState)**: Component-specific state
6. **Persistent State (LocalStorage)**: User preferences

**State Update Patterns:**

```typescript
// 1. Context updates
const { user, setUser } = useContext(UserContext);

// 2. Zustand updates
const { records, add, merge } = useLivechatInquiryStore();

// 3. Meteor collection updates
Messages.insert(newMessage);

// 4. React Query updates
queryClient.invalidateQueries({ queryKey: ['messages'] });

// 5. Local state updates
const [isLoading, setIsLoading] = useState(false);
```

**Performance Optimizations:**

- **Selective Re-renders**: Using `useShallow` with Zustand
- **Memoization**: `useMemo` and `useCallback` for expensive computations
- **Debounced Updates**: `useDebouncedState` for frequent updates
- **Lazy Loading**: Code splitting and dynamic imports
- **Reactive Subscriptions**: Efficient Meteor collection observers

**State Synchronization:**

```typescript
// Real-time synchronization with server
const result = sdk.stream('notify-user', [`${uid}/userData`], (data) => {
  switch (data.type) {
    case 'inserted':
      Users.insert(user);
      break;
    case 'updated':
      Users.upsert({ _id: uid }, { $set: data.diff });
      break;
    case 'removed':
      Users.remove({ _id: uid });
      break;
  }
});
```

This hybrid approach provides:
- **Performance**: Optimized re-renders and minimal state updates
- **Developer Experience**: Clear patterns and predictable state flow
- **Scalability**: Modular state management for different features
- **Real-time Capabilities**: Seamless server synchronization
- **Offline Support**: Local caching with sync capabilities

## State Management Implementation Locations

### 1. React Context Providers

**Main Provider Hierarchy** (`providers/MeteorProvider.tsx`):
```typescript
// Complete provider hierarchy
<ConnectionStatusProvider>
  <ServerProvider>
    <RouterProvider>
      <SettingsProvider>
        <TranslationProvider>
          <SessionProvider>
            <TooltipProvider>
              <ToastMessagesProvider>
                <AvatarUrlProvider>
                  <UserProvider>
                    <LayoutProvider>
                      <AuthenticationProvider>
                        <CustomSoundProvider>
                          <DeviceProvider>
                            <ModalProvider>
                              <AuthorizationProvider>
                                <EmojiPickerProvider>
                                  <OmnichannelRoomIconProvider>
                                    <UserPresenceProvider>
                                      <ActionManagerProvider>
                                        <VideoConfProvider>
                                          <VoipProvider>
                                            <OmnichannelCallProvider>
                                              <OmnichannelProvider>
                                                {children}
                                              </OmnichannelProvider>
                                            </OmnichannelCallProvider>
                                          </VoipProvider>
                                        </VideoConfProvider>
                                      </ActionManagerProvider>
                                    </UserPresenceProvider>
                                  </OmnichannelRoomIconProvider>
                                </EmojiPickerProvider>
                              </AuthorizationProvider>
                            </ModalProvider>
                          </DeviceProvider>
                        </CustomSoundProvider>
                      </AuthenticationProvider>
                    </LayoutProvider>
                  </UserProvider>
                </AvatarUrlProvider>
              </ToastMessagesProvider>
            </TooltipProvider>
          </SessionProvider>
        </TranslationProvider>
      </SettingsProvider>
    </RouterProvider>
  </ServerProvider>
</ConnectionStatusProvider>
```

**Key Provider Files:**
- **UserProvider**: `providers/UserProvider/UserProvider.tsx`
- **SettingsProvider**: `providers/SettingsProvider.tsx`
- **AuthorizationProvider**: `providers/AuthorizationProvider.tsx`
- **OmnichannelProvider**: `providers/OmnichannelProvider.tsx`
- **SessionProvider**: `providers/SessionProvider.tsx`
- **RouterProvider**: `providers/RouterProvider.tsx`
- **ServerProvider**: `providers/ServerProvider.tsx`

### 2. Context Definitions

**Context Files** (`contexts/`):
- **AppsContext**: `contexts/AppsContext.tsx` - Apps framework state
- **CallContext**: `contexts/CallContext.ts` - Voice/video call state
- **EmojiPickerContext**: `contexts/EmojiPickerContext.ts` - Emoji picker state
- **ImageGalleryContext**: `contexts/ImageGalleryContext.ts` - Image gallery state
- **OmnichannelContext**: `contexts/OmnichannelContext.ts` - Live chat state

**Room-specific Contexts** (`views/room/contexts/`):
- **RoomContext**: `views/room/contexts/RoomContext.ts` - Room state
- **ChatContext**: `views/room/contexts/ChatContext.ts` - Chat state
- **UserCardContext**: `views/room/contexts/UserCardContext.ts` - User card state

### 3. Zustand Stores

**Zustand Store Files:**
- **Livechat Inquiry Store**: `hooks/useLivechatInquiryStore.ts`
- **Editable Settings Store**: `views/admin/EditableSettingsContext.ts`
- **Document Map Store**: `lib/cachedCollections/DocumentMapStore.ts`

**Zustand Usage Examples:**
```typescript
// Livechat inquiry store
export const useLivechatInquiryStore = create<{
  records: (ILivechatInquiryRecord & { alert?: boolean })[];
  add: (record: ILivechatInquiryRecord & { alert?: boolean }) => void;
  merge: (record: ILivechatInquiryRecord & { alert?: boolean }) => void;
  discard: (id: ILivechatInquiryRecord['_id']) => void;
  discardForRoom: (rid: IRoom['_id']) => void;
  discardAll: () => void;
}>()((set) => ({
  records: [],
  add: (record) => {
    set(({ records }) => ({ records: [...records, record] }));
  },
  // ... other methods
}));
```

### 4. Meteor Collections (Reactive Data)

**Collection Files** (`app/models/client/`):
- **Messages**: `app/models/client/Messages.ts` - Message collection
- **Rooms**: `app/models/client/Rooms.ts` - Room collection
- **Subscriptions**: `app/models/client/Subscriptions.ts` - Subscription collection
- **Users**: `app/models/client/Users.ts` - User collection
- **Roles**: `app/models/client/Roles.ts` - Role collection

**Reactive Collection Usage:**
```typescript
// From startup/startup.ts
Tracker.autorun(async () => {
  const uid = Meteor.userId();
  if (!uid) {
    removeLocalUserData();
    return;
  }
  
  const user = await synchronizeUserData(uid);
  // ... user presence and status management
});

// From startup/incomingMessages.ts
sdk.stream('notify-user', [`${Meteor.userId()}/message`], (msg: IMessage) => {
  msg.u = msg.u || { username: 'rocket.cat' };
  msg.private = true;
  return Messages.state.store(msg);
});
```

**Collection Observers:**
```typescript
// From views/room/providers/hooks/useUsersNameChanged.ts
Messages.use((state) => state.update);

// From views/room/MessageList/hooks/useMessages.ts
Messages.use(useShallow((state) => 
  state.filter(predicate).sort((a, b) => a.ts.getTime() - b.ts.getTime())
));
```

### 5. Custom Hooks

**State Management Hooks** (`hooks/`):
- **useAsyncState**: `hooks/useAsyncState.ts` - Async state management
- **useReactiveValue**: `hooks/useReactiveValue.ts` - Reactive value hook
- **useUnread**: `hooks/useUnread.ts` - Unread message tracking
- **useLivechatInquiryStore**: `hooks/useLivechatInquiryStore.ts` - Livechat store

**Room-specific Hooks** (`views/room/hooks/`):
- **useMessages**: `views/room/MessageList/hooks/useMessages.ts` - Message state
- **useUsersNameChanged**: `views/room/providers/hooks/useUsersNameChanged.ts` - User name updates

### 6. React Query Implementation

**Query Usage Examples:**
```typescript
// From providers/OmnichannelProvider.tsx
const { data: { priorities = [] } = {} } = useQuery({
  queryKey: ['/v1/livechat/priorities'],
  queryFn: () => getPriorities({ sort: JSON.stringify({ sortItem: 1 }) }),
  staleTime: Infinity,
  enabled: isPrioritiesEnabled,
});

// From views/marketplace/AppDetailsPage/AppDetailsPage.tsx
const { isPending: isMarketplaceDataLoading, data: marketplaceData } = useQuery({
  queryKey: ['marketplace', 'apps-stored', instance.data, marketplace.data],
  queryFn: () => storeQueryFunction(marketplace, instance),
  enabled: marketplace.isFetched && instance.isFetched,
  placeholderData: keepPreviousData,
});
```

### 7. Local Storage Implementation

**Local Storage Usage:**
```typescript
// From providers/UserProvider/UserProvider.tsx
const [userLanguage, setUserLanguage] = useLocalStorage('userLanguage', '');
const [preferedLanguage, setPreferedLanguage] = useLocalStorage('preferedLanguage', '');

// From providers/EmojiPickerProvider/EmojiPickerProvider.tsx
const [recentEmojis, setRecentEmojis] = useLocalStorage<string[]>('emoji.recent', []);
const [frequentEmojis, setFrequentEmojis] = useLocalStorage<[string, number][]>('emoji.frequent', []);
const [actualTone, setActualTone] = useLocalStorage('emoji.tone', 0);
```

### 8. State Synchronization

**Real-time Streams** (`startup/`):
- **incomingMessages.ts**: Message synchronization
- **roles.ts**: Role synchronization
- **e2e.ts**: End-to-end encryption state
- **startup.ts**: User data synchronization

**Stream Examples:**
```typescript
// From startup/incomingMessages.ts
sdk.stream('notify-user', [`${Meteor.userId()}/message`], (msg: IMessage) => {
  return Messages.state.store(msg);
});

// From startup/roles.ts
sdk.stream('roles', ['roles'], (role) => {
  events[role.type]?.(role);
});
```

### 9. Performance Optimizations

**Memoization and Optimization:**
```typescript
// From providers/UserProvider/UserProvider.tsx
const contextValue = useMemo(
  (): ContextType<typeof UserContext> => ({
    userId,
    user,
    queryPreference: createReactiveSubscriptionFactory(
      <T,>(key: string, defaultValue?: T) => getUserPreference(userId, key, defaultValue) as T,
    ),
    // ... other values
  }),
  [userId, user, querySubscriptions],
);

// From providers/OmnichannelProvider.tsx
const queue = useLivechatInquiryStore(
  useShallow((state) => {
    if (!manuallySelected) {
      return undefined;
    }
    return state.records
      .filter((inquiry) => inquiry.status === LivechatInquiryStatus.QUEUED)
      .sort(createComparatorFromSort(getOmniChatSortQuery(omnichannelSortingMechanism)))
      .slice(...(omnichannelPoolMaxIncoming > 0 ? [0, omnichannelPoolMaxIncoming] : []));
  }),
);
```

### 10. State Management Architecture Summary

**File Structure by State Type:**

1. **Global State (Context)**: `providers/` directory
2. **Feature State (Zustand)**: `hooks/` and specific feature directories
3. **Server State (React Query)**: Scattered throughout components
4. **Reactive State (Meteor)**: `app/models/client/` and `startup/`
5. **Local State (useState)**: Individual component files
6. **Persistent State (LocalStorage)**: Provider files and hooks

**Key Directories:**
- `providers/` - Context providers
- `contexts/` - Context definitions
- `hooks/` - Custom state management hooks
- `app/models/client/` - Meteor collections
- `startup/` - State initialization and synchronization
- `views/room/contexts/` - Room-specific contexts
- `views/room/hooks/` - Room-specific hooks

This comprehensive state management system provides:
- **Modularity**: Each state type has its dedicated location
- **Performance**: Optimized re-renders and efficient updates
- **Developer Experience**: Clear patterns and predictable structure
- **Scalability**: Easy to add new state management patterns
- **Real-time Capabilities**: Seamless server synchronization

## Admin Setup Flow

### 1. Setup Wizard Detection

The application determines if admin setup is required through the `Show_Setup_Wizard` setting:

```typescript
// From startup/useRedirectToSetupWizard.ts
export const useRedirectToSetupWizard = (): void => {
  const userId = useUserId();
  const setupWizardState = useSetting('Show_Setup_Wizard');
  const router = useRouter();
  const isAdmin = useRole('admin');

  const isWizardInProgress = userId && isAdmin && setupWizardState === 'in_progress';
  const mustRedirect = (!userId && setupWizardState === 'pending') || isWizardInProgress;
  
  useEffect(() => {
    if (mustRedirect) {
      router.navigate('/setup-wizard');
    }
  }, [mustRedirect, router]);
};
```

### 2. Setup Wizard States

The `Show_Setup_Wizard` setting can have the following values:
- **`pending`**: No admin account exists, setup required
- **`in_progress`**: Setup wizard is currently being used
- **`completed`**: Admin setup is complete
- **`null`/`undefined`**: No setup wizard state (normal operation)

### 3. Setup Wizard Flow

#### Step 1: Admin Account Creation
```typescript
// From views/setupWizard/steps/AdminInfoStep.tsx
const AdminInfoStep = (): ReactElement => {
  const { currentStep, validateEmail, registerAdminUser, maxSteps } = useSetupWizardContext();

  const handleSubmit = async (data) => {
    registerAdminUser(data);
  };

  return (
    <AdminInfoPage
      validatePassword={(password) => password.length > 0}
      validateUsername={validateUsername}
      validateEmail={validateEmail}
      currentStep={currentStep}
      stepCount={maxSteps}
      onSubmit={handleSubmit}
    />
  );
};
```

#### Step 2: Organization Information
```typescript
// From views/setupWizard/steps/OrganizationInfoStep.tsx
const OrganizationInfoStep = (): ReactElement => {
  const {
    setupWizardData: { organizationData },
    saveOrganizationData,
    goToNextStep,
  } = useSetupWizardContext();

  const handleSubmit = async (data) => {
    await saveOrganizationData(data);
    goToNextStep();
  };

  return (
    <OrganizationInfoPage
      initialValues={organizationData}
      onSubmit={handleSubmit}
      // ... other props
    />
  );
};
```

#### Step 3: Server Registration
```typescript
// From views/setupWizard/steps/RegisterServerStep.tsx
const RegisterServerStep = (): ReactElement => {
  const { registerServer, goToNextStep } = useSetupWizardContext();

  const handleSubmit = async (data) => {
    await registerServer(data);
    goToNextStep();
  };

  return (
    <RegisterServerPage
      onSubmit={handleSubmit}
      // ... other props
    />
  );
};
```

#### Step 4: Cloud Account Confirmation
```typescript
// From views/setupWizard/steps/CloudAccountConfirmation.tsx
const CloudAccountConfirmation = (): ReactElement => {
  const { completeSetupWizard } = useSetupWizardContext();

  const handleSubmit = async () => {
    await completeSetupWizard();
  };

  return (
    <CloudAccountConfirmationPage
      onSubmit={handleSubmit}
      // ... other props
    />
  );
};
```

### 4. Admin Detection Logic

The application uses multiple checks to determine admin status:

```typescript
// From views/setupWizard/hooks/useStepRouting.ts
export const useStepRouting = (): [number, Dispatch<SetStateAction<number>>] => {
  const hasAdminRole = useRole('admin');
  const hasOrganizationData = !!useSetting('Organization_Name');

  const [currentStep, setCurrentStep] = useState<number>(() => {
    const initialStep = (() => {
      switch (true) {
        case hasOrganizationData: {
          return 3; // Skip to server registration
        }
        case hasAdminRole: {
          return 2; // Skip to organization info
        }
        default: {
          return 1; // Start with admin creation
        }
      }
    })();
    return initialStep;
  });
};
```

### 5. Route Protection

The setup wizard is protected by route locks:

```typescript
// From views/setupWizard/hooks/useRouteLock.ts
export const useRouteLock = (): boolean => {
  const setupWizardState = useSetting('Show_Setup_Wizard');
  const userId = useUserId();
  const user = useDebouncedValue(useUser(), 100);
  const hasAdminRole = useRole('admin');

  useEffect(() => {
    const isComplete = setupWizardState === 'completed';
    const noUserLoggedInAndIsNotPending = locked && !user && setupWizardState !== 'pending';
    const userIsLoggedInButIsNotAdmin = !!user && !hasAdminRole;

    const mustRedirect = isComplete || noUserLoggedInAndIsNotPending || userIsLoggedInButIsNotAdmin;

    if (mustRedirect) {
      router.navigate('/home');
      return;
    }

    setLocked(false);
  }, [router, setupWizardState, userId, user, hasAdminRole, locked]);

  return locked;
};
```

### 6. Setup Completion

When setup is completed:

```typescript
// From views/setupWizard/providers/SetupWizardProvider.tsx
const completeSetupWizard = useCallback(async (): Promise<void> => {
  await setShowSetupWizard('completed');
  await invalidateLicenseQuery();
  router.navigate('/home');
}, [setShowSetupWizard, invalidateLicenseQuery, router]);
```

### 7. Admin Setup Flow Summary

1. **Application Start**: Check `Show_Setup_Wizard` setting
2. **No Admin**: Redirect to `/setup-wizard` if `pending`
3. **Admin Creation**: Step 1 - Create admin account
4. **Organization Info**: Step 2 - Set organization details
5. **Server Registration**: Step 3 - Register with Rocket.Chat cloud
6. **Cloud Confirmation**: Step 4 - Confirm cloud account
7. **Completion**: Set `Show_Setup_Wizard` to `completed`
8. **Normal Operation**: Redirect to home page

This flow ensures that every Rocket.Chat instance has a properly configured admin account and organization information before normal operation begins. 