# @rocket.chat/ui-client

## Overview

The `ui-client` package is the **client-side UI components foundation** for Rocket.Chat, providing a comprehensive set of reusable React components specifically designed for the client-side application. This package implements a sophisticated component architecture with full TypeScript support, offering everything from basic UI elements to complex interactive components while maintaining consistency with Rocket.Chat's design system and user experience patterns.

## 🎯 **Purpose & Role**

### **1. Client-Side UI Components**
- Provides specialized React components for client-side applications
- Implements consistent design patterns across all client components
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of client-side user interfaces

### **2. User Experience Foundation**
- Delivers intuitive and accessible user interface components
- Implements responsive design patterns for various screen sizes
- Provides interactive components with proper event handling
- Ensures consistent user experience across all client applications

### **3. Component Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive testing with Storybook integration
- Accessibility compliance with ARIA standards
- Performance optimization for client-side rendering

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   UI Client      │◄──►│   Design System │
│   Client Apps   │    │   (Components)   │    │   (Fuselage)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Component Library   │
                   │   • User Interface    │
                   │   • Interactive       │
                   │   • Form Elements     │
                   │   • Navigation        │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **50+ Client Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Storybook Integration** for component documentation and testing
- **Accessibility Compliance** with ARIA standards
- **Responsive Design** for all screen sizes

## 🔧 **Core Components**

### **1. User Interface Components**
Client-side UI elements for user interaction:

```typescript
// User Status Component
export const UserStatus = ({ status, size = 'medium' }: UserStatusProps) => {
  return (
    <Box className={['user-status', `user-status--${status}`, `user-status--${size}`]}>
      <Icon name={getStatusIcon(status)} />
    </Box>
  );
};

// Text Separator Component
export const TextSeparator = ({ children, ...props }: TextSeparatorProps) => {
  return (
    <Box display='flex' alignItems='center' {...props}>
      <Box flexGrow={1} borderBlockStartWidth='default' borderColor='neutral-300' />
      <Box marginInline='x8'>{children}</Box>
      <Box flexGrow={1} borderBlockStartWidth='default' borderColor='neutral-300' />
    </Box>
  );
};

// Tooltip Component
export const TooltipComponent = ({ children, title, ...props }: TooltipProps) => {
  return (
    <Tooltip title={title} {...props}>
      <span>{children}</span>
    </Tooltip>
  );
};
```

### **2. Form Components**
Interactive form elements for data input:

```typescript
// Password Verifier Component
export const PasswordVerifier = ({ password, ...props }: PasswordVerifierProps) => {
  const [checks, setChecks] = useState<PasswordCheck[]>([]);
  
  useEffect(() => {
    const newChecks = validatePassword(password);
    setChecks(newChecks);
  }, [password]);
  
  return (
    <Box {...props}>
      {checks.map((check, index) => (
        <Box key={index} display='flex' alignItems='center' marginBlock='x2'>
          <Icon name={check.valid ? 'check' : 'close'} color={check.valid ? 'success' : 'danger'} />
          <Text size='sm' color={check.valid ? 'success' : 'danger'} marginInlineStart='x4'>
            {check.label}
          </Text>
        </Box>
      ))}
    </Box>
  );
};

// Custom Fields Form Component
export const CustomFieldsForm = ({ fields, values, onChange }: CustomFieldsFormProps) => {
  return (
    <Box>
      {fields.map((field) => (
        <Field key={field.name}>
          <Field.Label>{field.label}</Field.Label>
          <Field.Row>
            <TextInput
              value={values[field.name] || ''}
              onChange={(e) => onChange(field.name, e.target.value)}
              placeholder={field.placeholder}
            />
          </Field.Row>
        </Field>
      ))}
    </Box>
  );
};
```

### **3. Navigation Components**
Header and navigation elements:

```typescript
// Header Component
export const Header = ({ title, subtitle, children, ...props }: HeaderProps) => {
  return (
    <Box display='flex' alignItems='center' justifyContent='space-between' {...props}>
      <Box>
        <Text variant='h3'>{title}</Text>
        {subtitle && <Text variant='body' color='neutral-600'>{subtitle}</Text>}
      </Box>
      <Box display='flex' alignItems='center' gap='x4'>
        {children}
      </Box>
    </Box>
  );
};

// Generic Menu Component
export const GenericMenu = ({ options, onSelect, ...props }: GenericMenuProps) => {
  return (
    <Menu {...props}>
      {options.map((option) => (
        <Menu.Item
          key={option.id}
          icon={option.icon}
          onClick={() => onSelect(option)}
        >
          {option.label}
        </Menu.Item>
      ))}
    </Menu>
  );
};
```

### **4. Modal Components**
Modal and dialog components:

```typescript
// Modal Provider
export const ModalProvider = ({ children }: ModalProviderProps) => {
  const [modals, setModals] = useState<Modal[]>([]);
  
  const openModal = (modal: Modal) => {
    setModals(prev => [...prev, modal]);
  };
  
  const closeModal = (id: string) => {
    setModals(prev => prev.filter(modal => modal.id !== id));
  };
  
  return (
    <ModalContext.Provider value={{ modals, openModal, closeModal }}>
      {children}
      <ModalRegion />
    </ModalContext.Provider>
  );
};

// Generic Modal Component
export const GenericModal = ({ 
  title, 
  children, 
  onClose, 
  confirmText = 'OK',
  cancelText = 'Cancel',
  onConfirm,
  ...props 
}: GenericModalProps) => {
  return (
    <Modal {...props}>
      <Modal.Header>
        <Modal.Title>{title}</Modal.Title>
        <Modal.Close onClick={onClose} />
      </Modal.Header>
      <Modal.Content>
        {children}
      </Modal.Content>
      <Modal.Footer>
        <ButtonGroup>
          <Button onClick={onClose}>{cancelText}</Button>
          {onConfirm && <Button primary onClick={onConfirm}>{confirmText}</Button>}
        </ButtonGroup>
      </Modal.Footer>
    </Modal>
  );
};
```

## 📋 **Component Categories**

### **1. User Interface Elements**
- **UserStatus**: User status indicators and avatars
- **TextSeparator**: Visual separators with text
- **TooltipComponent**: Hover tooltips and help text
- **ExternalLink**: External link handling with security
- **DotLeader**: Dotted line leaders for lists

### **2. Form Components**
- **PasswordVerifier**: Password strength validation
- **CustomFieldsForm**: Dynamic form field generation
- **UserAutoComplete**: User search and selection
- **MultiSelectCustom**: Multi-selection components

### **3. Navigation Components**
- **Header/HeaderV2**: Application headers and navigation
- **GenericMenu**: Context menus and dropdowns
- **FeaturePreview**: Feature preview and announcement banners

### **4. Modal Components**
- **ModalProvider**: Modal state management
- **GenericModal**: Reusable modal dialogs
- **ModalRegion**: Modal rendering container

### **5. Interactive Components**
- **EmojiPicker**: Emoji selection and display
- **AnchorPortal**: Portal-based component rendering
- **AnnouncementBanner**: System announcements

## 💡 **Usage Examples**

### **1. Basic Component Usage**
```typescript
import { UserStatus, TextSeparator, TooltipComponent } from '@rocket.chat/ui-client';

// User status display
<UserStatus status="online" size="large" />

// Text separator
<TextSeparator>Section Title</TextSeparator>

// Tooltip
<TooltipComponent title="Help text">
  <Icon name="info" />
</TooltipComponent>
```

### **2. Form Component Integration**
```typescript
import { PasswordVerifier, CustomFieldsForm } from '@rocket.chat/ui-client';

// Password validation
<PasswordVerifier 
  password={password}
  onChange={(isValid) => setPasswordValid(isValid)}
/>

// Custom form fields
<CustomFieldsForm
  fields={customFields}
  values={formValues}
  onChange={handleFieldChange}
/>
```

### **3. Modal Integration**
```typescript
import { ModalProvider, GenericModal } from '@rocket.chat/ui-client';

// Modal provider setup
<ModalProvider>
  <App />
</ModalProvider>

// Modal usage
const { openModal } = useModal();

openModal({
  id: 'confirm-dialog',
  component: GenericModal,
  props: {
    title: 'Confirm Action',
    onConfirm: handleConfirm,
    onClose: handleClose,
  }
});
```

### **4. Header and Navigation**
```typescript
import { Header, GenericMenu } from '@rocket.chat/ui-client';

// Application header
<Header 
  title="Rocket.Chat"
  subtitle="Team Communication"
>
  <Button>Settings</Button>
</Header>

// Context menu
<GenericMenu
  options={menuOptions}
  onSelect={handleMenuSelect}
/>
```

### **5. User Interface Integration**
```typescript
import { UserAutoComplete, MultiSelectCustom } from '@rocket.chat/ui-client';

// User autocomplete
<UserAutoComplete
  value={selectedUser}
  onChange={setSelectedUser}
  placeholder="Search users..."
/>

// Multi-select component
<MultiSelectCustom
  options={availableOptions}
  value={selectedOptions}
  onChange={setSelectedOptions}
  placeholder="Select options..."
/>
```

## 🔗 **Client Integration Patterns**

### **1. Component Composition**
```typescript
// Building complex UI from simple components
const UserProfile = ({ user }) => (
  <Box>
    <Header title={user.name} subtitle={user.email}>
      <UserStatus status={user.status} />
    </Header>
    <TextSeparator>Profile Information</TextSeparator>
    <CustomFieldsForm fields={profileFields} values={user} />
  </Box>
);
```

### **2. State Management Integration**
```typescript
// Integrating with React state management
const useClientComponents = () => {
  const [modals, setModals] = useState([]);
  const [formData, setFormData] = useState({});
  
  const openModal = useCallback((modal) => {
    setModals(prev => [...prev, modal]);
  }, []);
  
  const updateForm = useCallback((field, value) => {
    setFormData(prev => ({ ...prev, [field]: value }));
  }, []);
  
  return { modals, formData, openModal, updateForm };
};
```

### **3. Theme Integration**
```typescript
// Theme-aware component usage
const ThemedComponent = ({ theme }) => (
  <Box backgroundColor={theme.colors.surface}>
    <Text color={theme.colors.text}>
      Themed content
    </Text>
  </Box>
);
```

## 📁 **File Structure**

```
src/
├── components/           # Client-side UI components
│   ├── UserStatus/      # User status indicators
│   ├── UserAutoComplete/ # User search components
│   ├── MultiSelectCustom/ # Multi-selection components
│   ├── PasswordVerifier/ # Password validation
│   ├── Modal/           # Modal and dialog components
│   ├── Header/          # Header components
│   ├── FeaturePreview/  # Feature preview components
│   ├── GenericMenu/     # Menu components
│   ├── EmojiPicker/     # Emoji selection
│   ├── AnnouncementBanner/ # Announcement components
│   └── index.ts         # Component exports
├── hooks/               # Custom React hooks
├── providers/           # Context providers
├── helpers/             # Utility functions
└── index.ts            # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Component Initialization**
- Component mounting with proper TypeScript types
- Props validation and default value assignment
- Context integration and state initialization

### **2. User Interaction**
- Event handling with proper TypeScript event types
- State updates and re-rendering optimization
- Accessibility compliance and keyboard navigation

### **3. Component Updates**
- Props change detection and re-rendering
- Performance optimization with React.memo
- State synchronization across components

### **4. Component Cleanup**
- Event listener cleanup and memory management
- Context unsubscription and state cleanup
- Modal and portal cleanup

## 🎯 **Benefits for Rocket.Chat**

### **1. Consistent User Experience**
- Unified design language across all client components
- Consistent interaction patterns and visual feedback
- Accessibility compliance for all users

### **2. Development Efficiency**
- Reusable components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive testing with Storybook integration

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized rendering with React best practices
- Efficient state management and updates
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. State Management**
- Integration with React Context for state management
- Modal provider for application-wide modal management
- Form state integration with react-hook-form

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

### **4. Testing Integration**
- Storybook integration for component documentation
- Comprehensive unit testing with Jest
- Integration testing with React Testing Library

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/icons**: Icon library
- **@rocket.chat/ui-avatar**: Avatar components
- **@rocket.chat/ui-contexts**: Context providers

### **Development Dependencies**
- **@rocket.chat/storybook-config**: Storybook configuration
- **@rocket.chat/jest-presets**: Testing configuration
- **@rocket.chat/tsconfig**: TypeScript configuration

### **Security Dependencies**
- **dompurify**: HTML sanitization for security

## 🚀 **Development Philosophy**

### **1. Component-First Architecture**
- Modular component design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive prop interfaces and validation

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Accessibility First**
- ARIA compliance for all interactive components
- Keyboard navigation support
- Screen reader compatibility

### **4. Performance Optimization**
- Efficient rendering with React best practices
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Testing Excellence**
- Comprehensive unit testing for all components
- Storybook integration for visual testing
- Integration testing for component interactions

The `ui-client` package serves as the foundation for all client-side UI components in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible components that enable rapid development of consistent and high-quality user interfaces. 