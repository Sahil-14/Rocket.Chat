# @rocket.chat/fuselage-ui-kit

## Overview

The `fuselage-ui-kit` package is the **design system components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for Rocket.Chat Apps using the Fuselage design system. This package implements a sophisticated UI kit architecture with full TypeScript support, offering everything from basic form elements to complex interactive surfaces while maintaining consistency with Rocket.Chat's design system and app development patterns.

## 🎯 **Purpose & Role**

### **1. Design System Foundation**
- Provides specialized React components for Rocket.Chat Apps
- Implements consistent design patterns using Fuselage design system
- Offers type-safe component APIs with comprehensive prop validation
- Enables rapid development of app interfaces with design consistency

### **2. App Development Enhancement**
- Delivers intuitive and accessible UI components for apps
- Implements surface rendering for different app contexts
- Provides form elements and interactive components
- Ensures consistent user experience across all Rocket.Chat Apps

### **3. UI Kit Architecture**
- Modular component design for easy maintenance and updates
- Comprehensive surface rendering system for different contexts
- Accessibility compliance with ARIA standards
- Performance optimization for app rendering

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Fuselage UI Kit│◄──►│   Design System │
│   Apps          │    │   (Components)   │    │   (Fuselage)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   UI Kit Library      │
                   │   • Surface Renderers │
                   │   • Form Elements     │
                   │   • Interactive       │
                   │   • Layout Components │
                   │   • State Management  │
                   │   • Context Providers │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **20+ UI Kit Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Surface Rendering System** for different app contexts
- **Accessibility Compliance** with ARIA standards
- **Design System Integration** with Fuselage

## 🔧 **Core Components**

### **1. Surface Renderers**
Surface rendering system for different app contexts:

```typescript
import { createSurfaceRenderer } from './surfaces/createSurfaceRenderer';
import type { UiKitSurface } from '@rocket.chat/ui-kit';

// Modal Surface Renderer
export const ModalSurfaceRenderer = createSurfaceRenderer<UiKitSurface.Modal>('modal');

// Banner Surface Renderer
export const BannerSurfaceRenderer = createSurfaceRenderer<UiKitSurface.Banner>('banner');

// Contextual Bar Surface Renderer
export const ContextualBarSurfaceRenderer = createSurfaceRenderer<UiKitSurface.ContextualBar>('contextual_bar');

// Message Surface Renderer
export const MessageSurfaceRenderer = createSurfaceRenderer<UiKitSurface.Message>('message');
```

### **2. Form Elements**
Interactive form elements for app development:

```typescript
// Button Element
export const ButtonElement = ({ 
  text, 
  value, 
  url, 
  style, 
  actionId,
  ...props 
}: UiKitButtonElement) => {
  const { action } = useUiKitState();
  
  const handleClick = () => {
    action({
      blockId: props.blockId,
      actionId,
      value,
      appId: props.appId,
    });
  };

  return (
    <Button
      onClick={handleClick}
      variant={style === 'danger' ? 'danger' : 'primary'}
      {...props}
    >
      {text}
    </Button>
  );
};

// Plain Text Input Element
export const PlainTextInputElement = ({ 
  placeholder, 
  actionId,
  multiline,
  ...props 
}: UiKitPlainTextInputElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (value: string) => {
    action({
      blockId: props.blockId,
      actionId,
      value,
      appId: props.appId,
    });
  };

  return (
    <TextInput
      placeholder={placeholder}
      onChange={handleChange}
      multiline={multiline}
      {...props}
    />
  );
};

// Checkbox Element
export const CheckboxElement = ({ 
  text, 
  value, 
  actionId,
  ...props 
}: UiKitCheckboxElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (checked: boolean) => {
    action({
      blockId: props.blockId,
      actionId,
      value: checked ? value : undefined,
      appId: props.appId,
    });
  };

  return (
    <CheckBox
      checked={!!value}
      onChange={handleChange}
      {...props}
    >
      {text}
    </CheckBox>
  );
};
```

### **3. Interactive Elements**
Advanced interactive components:

```typescript
// Toggle Switch Element
export const ToggleSwitchElement = ({ 
  text, 
  value, 
  actionId,
  ...props 
}: UiKitToggleSwitchElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (checked: boolean) => {
    action({
      blockId: props.blockId,
      actionId,
      value: checked ? 'true' : 'false',
      appId: props.appId,
    });
  };

  return (
    <Box display='flex' alignItems='center' gap='x4'>
      <ToggleSwitch
        checked={value === 'true'}
        onChange={handleChange}
        {...props}
      />
      <Text>{text}</Text>
    </Box>
  );
};

// Date Picker Element
export const DatePickerElement = ({ 
  placeholder, 
  actionId,
  ...props 
}: UiKitDatePickerElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (date: Date) => {
    action({
      blockId: props.blockId,
      actionId,
      value: date.toISOString(),
      appId: props.appId,
    });
  };

  return (
    <DatePicker
      placeholder={placeholder}
      onChange={handleChange}
      {...props}
    />
  );
};

// Time Picker Element
export const TimePickerElement = ({ 
  placeholder, 
  actionId,
  ...props 
}: UiKitTimePickerElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (time: string) => {
    action({
      blockId: props.blockId,
      actionId,
      value: time,
      appId: props.appId,
    });
  };

  return (
    <TimePicker
      placeholder={placeholder}
      onChange={handleChange}
      {...props}
    />
  );
};
```

### **4. Selection Elements**
Selection and choice components:

```typescript
// Static Select Element
export const StaticSelectElement = ({ 
  placeholder, 
  options, 
  actionId,
  ...props 
}: UiKitStaticSelectElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (value: string) => {
    action({
      blockId: props.blockId,
      actionId,
      value,
      appId: props.appId,
    });
  };

  return (
    <Select
      placeholder={placeholder}
      options={options.map(option => ({
        value: option.value,
        label: option.text.text,
      }))}
      onChange={handleChange}
      {...props}
    />
  );
};

// Multi Static Select Element
export const MultiStaticSelectElement = ({ 
  placeholder, 
  options, 
  actionId,
  ...props 
}: UiKitMultiStaticSelectElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (values: string[]) => {
    action({
      blockId: props.blockId,
      actionId,
      value: values.join(','),
      appId: props.appId,
    });
  };

  return (
    <MultiSelect
      placeholder={placeholder}
      options={options.map(option => ({
        value: option.value,
        label: option.text.text,
      }))}
      onChange={handleChange}
      {...props}
    />
  );
};

// Radio Button Element
export const RadioButtonElement = ({ 
  options, 
  actionId,
  ...props 
}: UiKitRadioButtonElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (value: string) => {
    action({
      blockId: props.blockId,
      actionId,
      value,
      appId: props.appId,
    });
  };

  return (
    <RadioGroup onChange={handleChange} {...props}>
      {options.map((option) => (
        <Radio key={option.value} value={option.value}>
          {option.text.text}
        </Radio>
      ))}
    </RadioGroup>
  );
};
```

### **5. Display Elements**
Content display components:

```typescript
// Plain Text Element
export const PlainTextElement = ({ 
  text, 
  emoji,
  ...props 
}: UiKitPlainTextElement) => {
  return (
    <Text {...props}>
      {emoji ? text : text}
    </Text>
  );
};

// Markdown Text Element
export const MarkdownTextElement = ({ 
  text,
  ...props 
}: UiKitMarkdownTextElement) => {
  return (
    <MarkdownText {...props}>
      {text}
    </MarkdownText>
  );
};

// Image Element
export const ImageElement = ({ 
  imageUrl, 
  altText,
  ...props 
}: UiKitImageElement) => {
  return (
    <Box {...props}>
      <Image
        src={imageUrl}
        alt={altText}
        maxWidth='full'
        borderRadius='x2'
      />
    </Box>
  );
};

// Linear Scale Element
export const LinearScaleElement = ({ 
  min, 
  max, 
  actionId,
  ...props 
}: UiKitLinearScaleElement) => {
  const { action } = useUiKitState();
  
  const handleChange = (value: number) => {
    action({
      blockId: props.blockId,
      actionId,
      value: value.toString(),
      appId: props.appId,
    });
  };

  return (
    <Box {...props}>
      <Text>Rate from {min} to {max}</Text>
      <Slider
        min={min}
        max={max}
        onChange={handleChange}
      />
    </Box>
  );
};
```

## 📋 **Component Categories**

### **1. Surface Components**
- **ModalSurface**: Modal dialog surface renderer
- **BannerSurface**: Banner notification surface renderer
- **ContextualBarSurface**: Contextual bar surface renderer
- **MessageSurface**: Message surface renderer

### **2. Form Elements**
- **ButtonElement**: Interactive button component
- **PlainTextInputElement**: Text input component
- **CheckboxElement**: Checkbox selection component
- **ToggleSwitchElement**: Toggle switch component

### **3. Selection Elements**
- **StaticSelectElement**: Single selection dropdown
- **MultiStaticSelectElement**: Multi-selection dropdown
- **RadioButtonElement**: Radio button group
- **DatePickerElement**: Date selection component
- **TimePickerElement**: Time selection component

### **4. Display Elements**
- **PlainTextElement**: Simple text display
- **MarkdownTextElement**: Markdown text rendering
- **ImageElement**: Image display component
- **LinearScaleElement**: Rating scale component

### **5. Specialized Elements**
- **UsersSelectElement**: User selection component
- **ChannelsSelectElement**: Channel selection component
- **OverflowElement**: Overflow menu component
- **TabElement**: Tab navigation component

## 💡 **Usage Examples**

### **1. Basic UI Kit Integration**
```typescript
import { 
  ModalSurfaceRenderer, 
  ButtonElement, 
  PlainTextInputElement 
} from '@rocket.chat/fuselage-ui-kit';

const AppModal = () => {
  return (
    <ModalSurfaceRenderer
      blocks={[
        {
          type: 'input',
          element: {
            type: 'plain_text_input',
            actionId: 'text_input',
            placeholder: 'Enter your message'
          }
        },
        {
          type: 'actions',
          elements: [
            {
              type: 'button',
              text: { type: 'plain_text', text: 'Submit' },
              actionId: 'submit_button'
            }
          ]
        }
      ]}
    />
  );
};
```

### **2. Form with Multiple Elements**
```typescript
import { 
  CheckboxElement, 
  ToggleSwitchElement, 
  StaticSelectElement 
} from '@rocket.chat/fuselage-ui-kit';

const SettingsForm = () => {
  return (
    <Box>
      <CheckboxElement
        text="Enable notifications"
        actionId="notifications"
        blockId="settings"
      />
      
      <ToggleSwitchElement
        text="Dark mode"
        actionId="dark_mode"
        blockId="settings"
      />
      
      <StaticSelectElement
        placeholder="Select language"
        options={[
          { text: { text: 'English' }, value: 'en' },
          { text: { text: 'Spanish' }, value: 'es' }
        ]}
        actionId="language"
        blockId="settings"
      />
    </Box>
  );
};
```

### **3. Interactive Surface**
```typescript
import { 
  BannerSurfaceRenderer, 
  ButtonElement 
} from '@rocket.chat/fuselage-ui-kit';

const NotificationBanner = () => {
  return (
    <BannerSurfaceRenderer
      blocks={[
        {
          type: 'section',
          text: {
            type: 'mrkdwn',
            text: 'New update available!'
          }
        },
        {
          type: 'actions',
          elements: [
            {
              type: 'button',
              text: { type: 'plain_text', text: 'Update Now' },
              actionId: 'update_now',
              style: 'primary'
            }
          ]
        }
      ]}
    />
  );
};
```

### **4. Message Surface Integration**
```typescript
import { 
  MessageSurfaceRenderer, 
  ImageElement, 
  MarkdownTextElement 
} from '@rocket.chat/fuselage-ui-kit';

const RichMessage = () => {
  return (
    <MessageSurfaceRenderer
      blocks={[
        {
          type: 'section',
          text: {
            type: 'mrkdwn',
            text: '**Welcome to Rocket.Chat!**'
          }
        },
        {
          type: 'section',
          accessory: {
            type: 'image',
            imageUrl: 'https://example.com/logo.png',
            altText: 'Rocket.Chat Logo'
          }
        }
      ]}
    />
  );
};
```

### **5. Contextual Bar with Forms**
```typescript
import { 
  ContextualBarSurfaceRenderer, 
  PlainTextInputElement,
  MultiStaticSelectElement 
} from '@rocket.chat/fuselage-ui-kit';

const AppSettings = () => {
  return (
    <ContextualBarSurfaceRenderer
      blocks={[
        {
          type: 'input',
          label: { type: 'plain_text', text: 'App Name' },
          element: {
            type: 'plain_text_input',
            actionId: 'app_name',
            placeholder: 'Enter app name'
          }
        },
        {
          type: 'input',
          label: { type: 'plain_text', text: 'Categories' },
          element: {
            type: 'multi_static_select',
            actionId: 'categories',
            options: [
              { text: { text: 'Productivity' }, value: 'productivity' },
              { text: { text: 'Communication' }, value: 'communication' }
            ]
          }
        }
      ]}
    />
  );
};
```

## 🔗 **UI Kit Integration Patterns**

### **1. State Management Integration**
```typescript
// Integrating with UI Kit state management
const useUiKitState = () => {
  const [state, setState] = useState({});
  const [loading, setLoading] = useState(false);
  
  const action = useCallback(async (actionData) => {
    setLoading(true);
    try {
      // Handle action with app backend
      const result = await handleAction(actionData);
      setState(prev => ({ ...prev, [actionData.actionId]: result }));
    } catch (error) {
      console.error('Action failed:', error);
    } finally {
      setLoading(false);
    }
  }, []);
  
  return { state, loading, action };
};
```

### **2. Surface Rendering Integration**
```typescript
// Integrating surface rendering with app context
const useSurfaceRenderer = (surfaceType) => {
  const { action } = useUiKitState();
  
  const renderSurface = useCallback((blocks) => {
    return blocks.map((block) => {
      switch (block.type) {
        case 'input':
          return renderInputElement(block, action);
        case 'actions':
          return renderActionElements(block, action);
        case 'section':
          return renderSectionElement(block);
        default:
          return null;
      }
    });
  }, [action]);
  
  return { renderSurface };
};
```

### **3. Accessibility Integration**
```typescript
// Accessibility-focused UI Kit usage
const AccessibleUiKitComponent = ({ blocks }) => {
  const { action } = useUiKitState();
  
  return (
    <div role="application" aria-label="Rocket.Chat App Interface">
      {blocks.map((block, index) => (
        <div key={index} role="region" aria-label={`Block ${index + 1}`}>
          {/* Render block with accessibility attributes */}
        </div>
      ))}
    </div>
  );
};
```

## 📁 **File Structure**

```
src/
├── surfaces/              # Surface renderers
│   ├── ModalSurface.tsx   # Modal surface renderer
│   ├── BannerSurface.tsx  # Banner surface renderer
│   ├── ContextualBarSurface.tsx # Contextual bar renderer
│   ├── MessageSurface.tsx # Message surface renderer
│   └── createSurfaceRenderer.tsx # Surface renderer factory
├── elements/              # UI elements
│   ├── ButtonElement.tsx  # Button component
│   ├── PlainTextInputElement.tsx # Text input component
│   ├── CheckboxElement.tsx # Checkbox component
│   ├── ToggleSwitchElement.tsx # Toggle switch component
│   ├── StaticSelectElement.tsx # Select dropdown component
│   ├── MultiStaticSelectElement.tsx # Multi-select component
│   ├── RadioButtonElement.tsx # Radio button component
│   ├── DatePickerElement.tsx # Date picker component
│   ├── TimePickerElement.tsx # Time picker component
│   ├── PlainTextElement.tsx # Text display component
│   ├── MarkdownTextElement.tsx # Markdown text component
│   ├── ImageElement.tsx   # Image display component
│   ├── LinearScaleElement.tsx # Rating scale component
│   ├── TabElement.tsx     # Tab navigation component
│   ├── OverflowElement.tsx # Overflow menu component
│   ├── UsersSelectElement/ # User selection component
│   └── ChannelsSelectElement/ # Channel selection component
├── hooks/                 # Custom hooks
├── contexts/              # Context providers
├── utils/                 # Utility functions
├── blocks/                # Block components
├── stories/               # Storybook stories
└── index.ts              # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. UI Kit Initialization**
- Surface renderer setup and configuration
- State management initialization
- Context provider setup

### **2. Element Rendering**
- Block parsing and element creation
- State synchronization and updates
- Action handling and callbacks

### **3. Surface Management**
- Surface type detection and routing
- Context-specific rendering
- State persistence and restoration

### **4. Cleanup and Disposal**
- State cleanup and memory management
- Event listener cleanup
- Resource disposal

## 🎯 **Benefits for Rocket.Chat**

### **1. Consistent App Development**
- Unified UI components across all Rocket.Chat Apps
- Consistent design patterns and user experience
- Standardized form elements and interactions

### **2. Development Efficiency**
- Reusable UI Kit components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive surface rendering system

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized rendering with design system integration
- Efficient state management and updates
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. App Engine Integration**
- Integration with @rocket.chat/apps-engine for app development
- Surface rendering for different app contexts
- Action handling and state management

### **3. Accessibility**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

### **4. Performance Integration**
- Efficient surface rendering
- State optimization and caching
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **typescript**: TypeScript support and type checking
- **@rocket.chat/ui-kit**: UI Kit core functionality
- **@rocket.chat/gazzodown**: Markdown processing

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/ui-avatar**: Avatar components

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/icons**: Icon library
- **@rocket.chat/styled**: Styled components

## 🚀 **Development Philosophy**

### **1. Component-First Architecture**
- Modular component design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive prop interfaces and validation

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Standardized component APIs

### **4. Performance Optimization**
- Efficient surface rendering
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

The `fuselage-ui-kit` package serves as the foundation for all UI components in Rocket.Chat Apps, providing a comprehensive set of reusable, type-safe, and accessible components that enable rapid development of consistent and high-quality app interfaces using the Fuselage design system. 