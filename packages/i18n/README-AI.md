# @rocket.chat/i18n

## Overview

The `i18n` package is the **internationalization foundation** for Rocket.Chat, providing comprehensive multi-language support and localization capabilities using the i18next library. This package implements a sophisticated translation system that supports multiple languages, namespaces, and dynamic content while maintaining type safety and seamless integration with Rocket.Chat's user interface and messaging system.

## 🎯 **Purpose & Role**

### **1. Multi-Language Support**
- Provides comprehensive internationalization (i18n) capabilities
- Supports multiple languages and locales
- Implements dynamic translation loading and caching
- Enables seamless language switching across the platform

### **2. Translation Management**
- Handles translation key organization and namespacing
- Provides type-safe translation key definitions
- Supports interpolation and pluralization
- Implements custom translation loading and validation

### **3. Localization Foundation**
- Integrates with i18next for industry-standard i18n
- Provides translation extraction and namespace management
- Supports custom translation overrides and extensions
- Enables context-aware translations and formatting

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   I18n Package   │◄──►│   Translation   │
│   UI Components │    │   (i18next)      │    │   Resources     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Translation Engine  │
                    │   • Key Management    │
                    │   • Namespace Support │
                    │   • Interpolation     │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **i18next Integration** with full library support
- **Type-Safe Translation Keys** with comprehensive validation
- **Multiple Namespaces** for organized translations
- **Dynamic Content Support** with interpolation
- **Custom Translation Loading** with validation

## 🔧 **Core Components**

### **1. Translation Key Management (`src/index.ts`)**
Type-safe translation key handling:

```typescript
import type { RocketchatI18nKeys } from '../resources';

// Type-safe translation function
declare module 'i18next' {
  interface TFunction {
    (key: RocketchatI18nKeys): string;
    (key: RocketchatI18nKeys, options: TOptions): string;
  }
}

// Translation namespace types
export type TranslationNamespace =
  | (Extract<RocketchatI18nKeys, `${string}.${string}`> extends `${infer T}.${string}` 
    ? (T extends Lowercase<T> ? T : never) 
    : never)
  | 'core';

// Available translation namespaces
export const availableTranslationNamespaces: TranslationNamespace[] = [
  'core',
  'onboarding',
  'registration',
  'cloud',
  'subscription'
];
```

### **2. Translation Namespace Extraction (`src/index.ts`)**
Organizing translations by namespace:

```typescript
export const extractTranslationNamespaces = (
  source: Record<string, string>
): Record<TranslationNamespace, Record<string, string>> => {
  const result: Record<TranslationNamespace, Record<string, string>> = {
    core: {},
    onboarding: {},
    registration: {},
    cloud: {},
    subscription: {},
  };

  for (const [key, value] of Object.entries(source)) {
    const prefix = availableTranslationNamespaces.find((namespace) => 
      key.startsWith(`${namespace}.`)
    );
    const keyWithoutNamespace = prefix ? key.slice(prefix.length + 1) : key;
    const ns = prefix ?? defaultTranslationNamespace;
    result[ns][keyWithoutNamespace] = value;
  }

  return result;
};

// Example usage:
// Input: { 'core.welcome': 'Welcome', 'onboarding.step1': 'Step 1' }
// Output: { core: { welcome: 'Welcome' }, onboarding: { step1: 'Step 1' } }
```

### **3. Custom Translation Application (`src/index.ts`)**
Applying custom translations with validation:

```typescript
export const applyCustomTranslations = (
  i18n: typeof i18next,
  parsedCustomTranslations: Record<string, Record<string, string>>,
  { namespaces, languages }: { namespaces?: string[]; languages?: string[] } = {},
) => {
  const targetNamespaces = namespaces || availableTranslationNamespaces;
  const targetLanguages = languages || ['en'];

  for (const language of targetLanguages) {
    for (const namespace of targetNamespaces) {
      const translations = parsedCustomTranslations[namespace];
      if (translations) {
        i18n.addResourceBundle(language, namespace, translations, true, true);
      }
    }
  }
};
```

### **4. Sprintf Integration (`src/index.ts`)**
String formatting and interpolation support:

```typescript
export const addSprinfToI18n = function (t: any) {
  return function (key: string, ...replaces: any): string {
    if (replaces[0] === undefined) {
      return t(key);
    }

    if (isObject(replaces[0]) && !Array.isArray(replaces[0])) {
      return t(key, replaces[0]);
    }

    return t(key, {
      postProcess: 'sprintf',
      sprintf: replaces,
    });
  };
};
```

## 📁 **Translation Categories**

### **🌐 Core Translations**
- **User Interface**: Buttons, labels, and form elements
- **Navigation**: Menu items and navigation elements
- **Messages**: System messages and notifications
- **Errors**: Error messages and validation text

### **🚀 Onboarding Translations**
- **Welcome Flow**: Welcome messages and introductions
- **Setup Steps**: Configuration and setup instructions
- **Tutorials**: Help text and guidance messages
- **Progress Indicators**: Step indicators and progress text

### **📝 Registration Translations**
- **Sign-up Process**: Registration form and validation
- **Account Creation**: Account setup and configuration
- **Verification**: Email verification and confirmation
- **Terms**: Terms of service and privacy policy

### **☁️ Cloud Translations**
- **Cloud Features**: Cloud-specific functionality
- **Subscription Management**: Billing and subscription text
- **Service Status**: Cloud service status messages
- **Integration**: Cloud integration descriptions

### **💳 Subscription Translations**
- **Billing**: Payment and billing information
- **Plans**: Subscription plan descriptions
- **Features**: Feature descriptions and limitations
- **Support**: Support and help text

## 🚀 **Usage Examples**

### **Basic Translation Usage**
```typescript
import { t } from '@rocket.chat/i18n';

// Simple translation
const welcomeMessage = t('core.welcome');
console.log(welcomeMessage); // "Welcome"

// Translation with interpolation
const greetingMessage = t('core.greeting', { name: 'John' });
console.log(greetingMessage); // "Hello, John!"

// Translation with pluralization
const messageCount = t('core.message_count', { count: 5 });
console.log(messageCount); // "5 messages"

// Translation with sprintf
const formattedMessage = t('core.formatted_message', 'John', 'Doe');
console.log(formattedMessage); // "Hello, John Doe"
```

### **Namespace-Specific Translations**
```typescript
import { t } from '@rocket.chat/i18n';

// Onboarding translations
const onboardingSteps = [
  t('onboarding.step1_title'),
  t('onboarding.step1_description'),
  t('onboarding.step2_title'),
  t('onboarding.step2_description')
];

// Registration translations
const registrationForm = {
  title: t('registration.form_title'),
  emailLabel: t('registration.email_label'),
  passwordLabel: t('registration.password_label'),
  submitButton: t('registration.submit_button')
};

// Cloud translations
const cloudFeatures = {
  title: t('cloud.features_title'),
  description: t('cloud.features_description'),
  benefits: t('cloud.benefits_list')
};
```

### **Dynamic Translation Loading**
```typescript
import { applyCustomTranslations } from '@rocket.chat/i18n';

// Load custom translations
const customTranslations = {
  core: {
    'custom_welcome': 'Custom Welcome Message',
    'custom_greeting': 'Hello, {{name}}!'
  },
  onboarding: {
    'custom_step': 'Custom Onboarding Step'
  }
};

// Apply custom translations
applyCustomTranslations(i18n, customTranslations, {
  namespaces: ['core', 'onboarding'],
  languages: ['en', 'es']
});

// Use custom translations
const customMessage = t('core.custom_welcome');
const customGreeting = t('core.custom_greeting', { name: 'Alice' });
```

### **Translation Key Extraction**
```typescript
import { extractTranslationNamespaces, extractTranslationKeys } from '@rocket.chat/i18n';

// Extract namespaces from flat translation object
const flatTranslations = {
  'core.welcome': 'Welcome',
  'core.greeting': 'Hello, {{name}}!',
  'onboarding.step1': 'Step 1: Setup',
  'onboarding.step2': 'Step 2: Configure',
  'registration.title': 'Create Account',
  'registration.submit': 'Sign Up'
};

const namespacedTranslations = extractTranslationNamespaces(flatTranslations);
console.log(namespacedTranslations);
// {
//   core: {
//     welcome: 'Welcome',
//     greeting: 'Hello, {{name}}!'
//   },
//   onboarding: {
//     step1: 'Step 1: Setup',
//     step2: 'Step 2: Configure'
//   },
//   registration: {
//     title: 'Create Account',
//     submit: 'Sign Up'
//   }
// }

// Extract specific translation keys
const coreKeys = extractTranslationKeys(flatTranslations, 'core');
const onboardingKeys = extractTranslationKeys(flatTranslations, 'onboarding');
```

### **React Component Integration**
```typescript
import React from 'react';
import { useTranslation } from '@rocket.chat/i18n';

const WelcomeComponent: React.FC = () => {
  const { t } = useTranslation();

  return (
    <div>
      <h1>{t('core.welcome_title')}</h1>
      <p>{t('core.welcome_description')}</p>
      <button>{t('core.get_started_button')}</button>
    </div>
  );
};

const OnboardingStep: React.FC<{ step: number }> = ({ step }) => {
  const { t } = useTranslation();

  return (
    <div className="onboarding-step">
      <h2>{t(`onboarding.step${step}_title`)}</h2>
      <p>{t(`onboarding.step${step}_description`)}</p>
      <div className="step-indicator">
        {t('onboarding.step_indicator', { current: step, total: 5 })}
      </div>
    </div>
  );
};
```

### **Server-Side Translation**
```typescript
import { t } from '@rocket.chat/i18n';

// Server-side translation for emails
const sendWelcomeEmail = async (user: IUser, language: string) => {
  const emailContent = {
    subject: t('registration.welcome_email_subject', { lng: language }),
    body: t('registration.welcome_email_body', { 
      lng: language,
      name: user.name,
      username: user.username 
    })
  };

  await sendEmail(user.email, emailContent);
};

// Server-side translation for notifications
const sendSystemNotification = async (userId: string, notificationType: string) => {
  const notification = {
    title: t(`notifications.${notificationType}_title`),
    message: t(`notifications.${notificationType}_message`),
    action: t(`notifications.${notificationType}_action`)
  };

  await sendNotification(userId, notification);
};
```

### **Language Switching**
```typescript
import { i18n } from '@rocket.chat/i18n';

// Language switching functionality
class LanguageManager {
  async switchLanguage(language: string) {
    try {
      await i18n.changeLanguage(language);
      
      // Update UI elements
      document.documentElement.lang = language;
      document.title = t('core.page_title');
      
      // Trigger UI updates
      this.updateTranslations();
      
      console.log(`Language switched to: ${language}`);
    } catch (error) {
      console.error('Failed to switch language:', error);
    }
  }
  
  private updateTranslations() {
    // Update all translatable elements
    const elements = document.querySelectorAll('[data-i18n]');
    elements.forEach(element => {
      const key = element.getAttribute('data-i18n');
      if (key) {
        element.textContent = t(key);
      }
    });
  }
  
  getCurrentLanguage(): string {
    return i18n.language;
  }
  
  getAvailableLanguages(): string[] {
    return i18n.languages;
  }
}
```

### **Translation Validation**
```typescript
import { validateTranslationKeys } from '@rocket.chat/i18n';

// Validate translation keys
const validateTranslations = (translations: Record<string, string>) => {
  const missingKeys: string[] = [];
  const invalidKeys: string[] = [];
  
  for (const [key, value] of Object.entries(translations)) {
    // Check if key exists in type definitions
    if (!isValidTranslationKey(key)) {
      invalidKeys.push(key);
    }
    
    // Check if translation value is provided
    if (!value || value.trim() === '') {
      missingKeys.push(key);
    }
  }
  
  return {
    isValid: missingKeys.length === 0 && invalidKeys.length === 0,
    missingKeys,
    invalidKeys
  };
};

// Usage
const translations = {
  'core.welcome': 'Welcome',
  'core.greeting': 'Hello, {{name}}!',
  'invalid.key': 'Invalid Key',
  'core.empty': ''
};

const validation = validateTranslations(translations);
if (!validation.isValid) {
  console.error('Translation validation failed:', validation);
}
```

## 🔗 **I18n Integration Patterns**

### **1. Component Integration**
```typescript
// React component with translation support
const TranslatableComponent: React.FC = () => {
  const { t, i18n } = useTranslation();
  
  const handleLanguageChange = (language: string) => {
    i18n.changeLanguage(language);
  };
  
  return (
    <div>
      <h1>{t('core.component_title')}</h1>
      <p>{t('core.component_description')}</p>
      
      <select onChange={(e) => handleLanguageChange(e.target.value)}>
        <option value="en">English</option>
        <option value="es">Español</option>
        <option value="fr">Français</option>
      </select>
    </div>
  );
};
```

### **2. Service Layer Integration**
```typescript
// Service layer with translation support
class LocalizedService {
  constructor(private language: string) {}
  
  async sendLocalizedNotification(userId: string, notificationType: string) {
    const notification = {
      title: t(`notifications.${notificationType}_title`, { lng: this.language }),
      message: t(`notifications.${notificationType}_message`, { lng: this.language }),
      action: t(`notifications.${notificationType}_action`, { lng: this.language })
    };
    
    await this.sendNotification(userId, notification);
  }
  
  async generateLocalizedEmail(template: string, data: any) {
    const emailContent = {
      subject: t(`emails.${template}_subject`, { lng: this.language, ...data }),
      body: t(`emails.${template}_body`, { lng: this.language, ...data })
    };
    
    return emailContent;
  }
}
```

## 📁 **File Structure**

```
src/
├── index.ts                    # Main i18n implementation
├── resources.ts                # Translation key definitions
├── scripts/                    # Build and generation scripts
│   ├── build.mjs              # Build script
│   ├── extract.mjs            # Translation extraction
│   └── validate.mjs           # Translation validation
├── locales/                    # Translation files
│   ├── en/                    # English translations
│   ├── es/                    # Spanish translations
│   ├── fr/                    # French translations
│   └── [...other languages]
│
├── types/                      # TypeScript definitions
│   ├── TranslationTypes.ts    # Translation type definitions
│   ├── NamespaceTypes.ts      # Namespace type definitions
│   ├── KeyTypes.ts            # Key type definitions
│   └── ValidationTypes.ts     # Validation type definitions
│
├── utils/                      # Utility functions
│   ├── keyUtils.ts            # Key utility functions
│   ├── namespaceUtils.ts      # Namespace utility functions
│   ├── validationUtils.ts     # Validation utility functions
│   └── interpolationUtils.ts  # Interpolation utility functions
│
├── middleware/                 # Middleware implementations
│   ├── languageMiddleware.ts  # Language detection middleware
│   ├── translationMiddleware.ts # Translation middleware
│   ├── validationMiddleware.ts # Validation middleware
│   └── cacheMiddleware.ts     # Caching middleware
│
└── tests/                      # Test files
    ├── i18n.test.ts           # I18n tests
    ├── translation.test.ts     # Translation tests
    ├── namespace.test.ts       # Namespace tests
    └── validation.test.ts     # Validation tests
```

## 🔄 **Translation Lifecycle**

### **1. Translation Key Definition**
```typescript
// Define translation keys
export type RocketchatI18nKeys = 
  | 'core.welcome'
  | 'core.greeting'
  | 'onboarding.step1_title'
  | 'registration.form_title';
```

### **2. Translation File Creation**
```typescript
// Create translation files
const enTranslations = {
  core: {
    welcome: 'Welcome',
    greeting: 'Hello, {{name}}!'
  },
  onboarding: {
    step1_title: 'Step 1: Setup'
  }
};
```

### **3. Translation Loading**
```typescript
// Load translations
i18n.addResourceBundle('en', 'core', enTranslations.core);
i18n.addResourceBundle('en', 'onboarding', enTranslations.onboarding);
```

### **4. Translation Usage**
```typescript
// Use translations
const message = t('core.welcome');
const greeting = t('core.greeting', { name: 'John' });
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Internationalization**
- **Multi-Language Support**: Comprehensive language support
- **Type Safety**: Type-safe translation keys
- **Dynamic Loading**: Efficient translation loading
- **Context Awareness**: Context-aware translations

### **2. Developer Experience**
- **Simple API**: Easy-to-use translation functions
- **Type Safety**: Compile-time translation key validation
- **Namespace Organization**: Organized translation structure
- **Validation Tools**: Translation validation and testing

### **3. User Experience**
- **Seamless Switching**: Smooth language switching
- **Consistent Translations**: Consistent translation quality
- **Localized Content**: Properly localized content
- **Accessibility**: Improved accessibility with translations

### **4. Maintenance**
- **Organized Structure**: Well-organized translation files
- **Validation**: Translation validation and testing
- **Extraction**: Automated translation key extraction
- **Documentation**: Comprehensive translation documentation

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Web Client**: User interface translations
- **Mobile Apps**: Mobile app translations
- **Desktop App**: Desktop app translations
- **Server APIs**: Server-side translations
- **Email Templates**: Email content translations

### **🔌 Package Dependencies**
```json
{
  "peerDependencies": {
    "@rocket.chat/tools": "workspace:~",    // Utility functions
    "i18next": "*"                          // I18n library
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Global Accessibility**: Comprehensive multi-language support
- **Type Safety**: Type-safe translation key management
- **Developer Experience**: Simple and intuitive translation API
- **Performance**: Efficient translation loading and caching
- **Maintainability**: Well-organized and validated translations

The `i18n` package is the **foundation that provides comprehensive internationalization** throughout the Rocket.Chat ecosystem, enabling developers to create truly global applications while maintaining high quality and consistency across all languages. 