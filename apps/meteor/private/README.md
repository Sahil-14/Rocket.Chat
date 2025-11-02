# Private Folder Documentation

## Overview
The `private` folder in Rocket.Chat's Meteor application contains server-side only assets that are never exposed to the client. These files are accessible exclusively to server-side code and are crucial for internationalization, localization, templates, and sensitive configurations.

## Role and Purpose
- **Primary Role**: Houses server-side only assets and sensitive data
- **Purpose**: Provides secure storage for templates, configuration files, and localization data
- **Security**: Ensures sensitive files are never sent to the client browser
- **Integration**: Supplies assets for server-side processing and functionality

## Folder Structure

```
private/
├── avatars/              # Default avatars and user profile images
├── client/               # Client-side assets for server processing
│   └── imports/         # CSS imports and variables
├── i18n/                # Internationalization language files
├── livechat/            # Live chat widget templates
├── moment-locales/      # Moment.js locale definitions
└── public/              # Public assets for server-side processing
```

## Key Components

### 1. Internationalization (`i18n/`)
**Purpose**: Contains translation files for all supported languages

**Key Features**:
- **Multi-language Support**: 70+ language files with comprehensive translations
- **JSON Format**: Structured JSON files for easy parsing and management
- **Complete Coverage**: Over 6,000+ translation keys per major language
- **Server-side Access**: Used for server-side rendering and email templates

**File Structure**:
```
i18n/
├── en.i18n.json         # English (base language) - 6,894 lines
├── es.i18n.json         # Spanish - 5,097 lines
├── pt-BR.i18n.json      # Portuguese (Brazil) - 6,864 lines
├── fr.i18n.json         # French - 4,896 lines
├── de.i18n.json         # German - 5,427 lines
├── ru.i18n.json         # Russian - 5,097 lines
├── zh.i18n.json         # Chinese (Simplified) - 4,147 lines
├── ja.i18n.json         # Japanese - 4,840 lines
├── ko.i18n.json         # Korean - 4,059 lines
└── [65+ other languages]
```

**Sample Translation Structure**:
```json
{
  "500": "Internal Server Error",
  "API": "API",
  "Admin": "Admin",
  "Administration": "Administration",
  "Add_users": "Add users",
  "Channel_Name": "Channel Name",
  "Create_A_New_Channel": "Create A New Channel",
  "Email": "Email",
  "Login": "Login",
  "Password": "Password",
  "Settings": "Settings",
  "Username": "Username"
}
```

**Usage Example**:
```javascript
// Server-side access to translations
import { Assets } from 'meteor/assets';

const getTranslation = (language, key) => {
  const translations = JSON.parse(Assets.getText(`i18n/${language}.i18n.json`));
  return translations[key] || key;
};

// Email template with translations
const subject = getTranslation('en', 'Welcome_Email_Subject');
```

### 2. Moment.js Locales (`moment-locales/`)
**Purpose**: Contains locale definitions for date/time formatting with Moment.js

**Key Features**:
- **Date Localization**: Locale-specific date and time formatting
- **120+ Locales**: Comprehensive locale support including regional variants
- **Moment.js Integration**: Direct integration with Moment.js library
- **Cultural Adaptation**: Culturally appropriate date/time representations

**File Examples**:
```
moment-locales/
├── en.js              # English
├── es.js              # Spanish
├── fr.js              # French
├── de.js              # German
├── pt-br.js           # Portuguese (Brazil)
├── zh-cn.js           # Chinese (Simplified)
├── zh-tw.js           # Chinese (Traditional)
├── ja.js              # Japanese
├── ko.js              # Korean
├── ar.js              # Arabic
└── [110+ other locales]
```

**Locale File Structure**:
```javascript
// Example: ar.js (Arabic)
moment.defineLocale('ar', {
    months: 'يناير_فبراير_مارس_أبريل_مايو_يونيو_يوليو_أغسطس_سبتمبر_أكتوبر_نوفمبر_ديسمبر'.split('_'),
    monthsShort: 'يناير_فبراير_مارس_أبريل_مايو_يونيو_يوليو_أغسطس_سبتمبر_أكتوبر_نوفمبر_ديسمبر'.split('_'),
    weekdays: 'الأحد_الإثنين_الثلاثاء_الأربعاء_الخميس_الجمعة_السبت'.split('_'),
    weekdaysShort: 'أحد_إثنين_ثلاثاء_أربعاء_خميس_جمعة_سبت'.split('_'),
    weekdaysMin: 'ح_ن_ث_ر_خ_ج_س'.split('_'),
    weekdaysParseExact: true,
    longDateFormat: {
        LT: 'HH:mm',
        LTS: 'HH:mm:ss',
        L: 'D/M/YYYY',
        LL: 'D MMMM YYYY',
        LLL: 'D MMMM YYYY HH:mm',
        LLLL: 'dddd D MMMM YYYY HH:mm'
    },
    meridiemParse: /ص|م/,
    isPM: function (input) {
        return 'م' === input;
    },
    meridiem: function (hour, minute, isLower) {
        if (hour < 12) {
            return 'ص';
        } else {
            return 'م';
        }
    },
    calendar: {
        sameDay: '[اليوم عند الساعة] LT',
        nextDay: '[غدًا عند الساعة] LT',
        nextWeek: 'dddd [عند الساعة] LT',
        lastDay: '[أمس عند الساعة] LT',
        lastWeek: 'dddd [عند الساعة] LT',
        sameElse: 'L'
    },
    relativeTime: {
        future: 'خلال %s',
        past: 'منذ %s',
        s: 'ثوانِ',
        ss: '%d ثانية',
        m: 'دقيقة',
        mm: '%d دقائق',
        h: 'ساعة',
        hh: '%d ساعات',
        d: 'يوم',
        dd: '%d أيام',
        M: 'شهر',
        MM: '%d أشهر',
        y: 'سنة',
        yy: '%d سنوات'
    },
    preparse: function (string) {
        return string.replace(/[٠-٩]/g, function (match) {
            return numberMap[match];
        }).replace(/،/g, ',');
    },
    postformat: function (string) {
        return string.replace(/\d/g, function (match) {
            return symbolMap[match];
        }).replace(/,/g, '،');
    },
    week: {
        dow: 0, // Sunday is the first day of the week.
        doy: 4  // The week that contains Jan 4th is the first week of the year.
    }
});
```

**Usage Example**:
```javascript
// Server-side moment locale loading
import { Assets } from 'meteor/assets';
import moment from 'moment';

const loadMomentLocale = (locale) => {
  const localeCode = Assets.getText(`moment-locales/${locale}.js`);
  eval(localeCode); // Load locale definition
  moment.locale(locale);
};

// Format date with locale
loadMomentLocale('ar');
const formattedDate = moment().format('LLLL'); // "الأربعاء ١٥ نوفمبر ٢٠٢٣ ١٤:٣٠"
```

### 3. Live Chat Templates (`livechat/`)
**Purpose**: Contains templates and assets for the live chat widget

**Key Features**:
- **Widget Template**: HTML template for live chat widget
- **Embedded Chat**: Template for embedding chat in external websites
- **Standalone Interface**: Self-contained chat interface
- **Asset Loading**: References to live chat JavaScript bundles

**File Content**:
```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>Livechat - Rocket.Chat</title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <script defer="defer" src="livechat/1380.dbe81.js"></script>
    <script defer="defer" src="livechat/polyfills.14a43.js"></script>
    <script defer="defer" src="livechat/303.50078.js"></script>
    <script defer="defer" src="livechat/bundle.d1659.js"></script>
</head>
<body>
    <div id="app"></div>
</body>
</html>
```

**Usage Example**:
```javascript
// Server-side template serving
import { Assets } from 'meteor/assets';

const getLivechatTemplate = () => {
  return Assets.getText('livechat/index.html');
};

// Serve livechat widget
app.get('/livechat', (req, res) => {
  const template = getLivechatTemplate();
  res.send(template);
});
```

### 4. Default Avatars (`avatars/`)
**Purpose**: Contains default avatar images for users and system

**Key Features**:
- **Default Images**: Fallback avatars when users don't set custom ones
- **System Assets**: Default images for system users and bots
- **Branding**: Rocket.Chat mascot and branding images
- **Binary Assets**: PNG and other image formats

**Contents**:
```
avatars/
└── rocketcat.png      # Default Rocket.Chat mascot avatar (16KB)
```

**Usage Example**:
```javascript
// Server-side avatar serving
import { Assets } from 'meteor/assets';

const getDefaultAvatar = () => {
  return Assets.getBinary('avatars/rocketcat.png');
};

// Serve default avatar
app.get('/avatar/default', (req, res) => {
  const avatar = getDefaultAvatar();
  res.setHeader('Content-Type', 'image/png');
  res.send(avatar);
});
```

### 5. Client Assets (`client/`)
**Purpose**: Contains client-side assets processed on the server

**Key Features**:
- **CSS Variables**: Global CSS variables and imports
- **Style Processing**: Server-side style processing and compilation
- **Theme Assets**: Assets for theming and customization
- **Build Assets**: Assets used during build process

**Structure**:
```
client/
└── imports/
    └── general/
        └── variables.css    # Global CSS variables and theme definitions
```

**Usage Example**:
```javascript
// Server-side CSS processing
import { Assets } from 'meteor/assets';

const getCSSVariables = () => {
  return Assets.getText('client/imports/general/variables.css');
};

// Process CSS for theme compilation
const processTheme = (themeName) => {
  const variables = getCSSVariables();
  // Process and compile theme with variables
};
```

## Core Functionality

### Internationalization Support
- **Multi-language**: Support for 70+ languages with comprehensive translations
- **Server Rendering**: Server-side internationalization for emails and templates
- **Dynamic Loading**: Dynamic language file loading based on user preferences
- **Fallback System**: Fallback to English for missing translations

### Date/Time Localization
- **Cultural Adaptation**: Culturally appropriate date/time formatting
- **Regional Variants**: Support for regional variants (e.g., pt-BR vs pt)
- **Calendar Systems**: Support for different calendar systems
- **Time Zones**: Integration with time zone handling

### Template Management
- **Server Templates**: Server-side template processing and rendering
- **Widget Generation**: Dynamic widget generation for external embedding
- **Asset Compilation**: Compilation and optimization of templates
- **Cache Management**: Template caching for performance

### Asset Serving
- **Binary Assets**: Serving of binary assets like images
- **Content Types**: Proper content type handling for different asset types
- **Caching**: Asset caching strategies for performance
- **Security**: Secure asset serving without exposing server structure

## Technical Implementation

### File Access Pattern
```javascript
// Assets API usage pattern
import { Assets } from 'meteor/assets';

// Text files (JSON, HTML, CSS, JS)
const textContent = Assets.getText('path/to/file.json');

// Binary files (images, fonts, etc.)
const binaryContent = Assets.getBinary('path/to/file.png');

// Check if file exists
const exists = Assets.absoluteFilePath('path/to/file.json') !== null;
```

### Internationalization Implementation
```javascript
// Server-side i18n helper
class I18nServer {
  static translations = new Map();
  
  static loadLanguage(lang) {
    if (!this.translations.has(lang)) {
      try {
        const content = Assets.getText(`i18n/${lang}.i18n.json`);
        this.translations.set(lang, JSON.parse(content));
      } catch (error) {
        console.warn(`Failed to load language ${lang}:`, error);
        return false;
      }
    }
    return true;
  }
  
  static translate(lang, key, ...args) {
    this.loadLanguage(lang);
    const translations = this.translations.get(lang) || this.translations.get('en');
    let translation = translations?.[key] || key;
    
    // Handle placeholder replacement
    args.forEach((arg, index) => {
      translation = translation.replace(`{${index}}`, arg);
    });
    
    return translation;
  }
}

// Usage
const welcomeMessage = I18nServer.translate('es', 'Welcome_to_s', 'Rocket.Chat');
```

### Moment Locale Management
```javascript
// Server-side moment locale loader
class MomentLocaleLoader {
  static loadedLocales = new Set();
  
  static loadLocale(locale) {
    if (this.loadedLocales.has(locale)) {
      return true;
    }
    
    try {
      const localeCode = Assets.getText(`moment-locales/${locale}.js`);
      // Safely evaluate locale definition
      const vm = require('vm');
      const context = { moment, require };
      vm.createContext(context);
      vm.runInContext(localeCode, context);
      
      this.loadedLocales.add(locale);
      return true;
    } catch (error) {
      console.warn(`Failed to load moment locale ${locale}:`, error);
      return false;
    }
  }
  
  static formatDate(date, format, locale = 'en') {
    this.loadLocale(locale);
    return moment(date).locale(locale).format(format);
  }
}

// Usage
const arabicDate = MomentLocaleLoader.formatDate(new Date(), 'LLLL', 'ar');
```

## Usage Examples

### Email Template with Internationalization
```javascript
import { Assets } from 'meteor/assets';

class EmailService {
  static getTranslation(lang, key) {
    const translations = JSON.parse(Assets.getText(`i18n/${lang}.i18n.json`));
    return translations[key] || key;
  }
  
  static sendWelcomeEmail(user) {
    const lang = user.language || 'en';
    const subject = this.getTranslation(lang, 'Welcome_Email_Subject');
    const body = this.getTranslation(lang, 'Welcome_Email_Body');
    
    // Send email with localized content
    Email.send({
      to: user.email,
      subject: subject,
      html: body.replace('{username}', user.username)
    });
  }
}
```

### Live Chat Widget Serving
```javascript
import { Assets } from 'meteor/assets';

// API endpoint for livechat widget
WebApp.connectHandlers.use('/livechat', (req, res, next) => {
  try {
    const template = Assets.getText('livechat/index.html');
    
    // Customize template with configuration
    const customizedTemplate = template
      .replace('{{SITE_NAME}}', Meteor.settings.public.siteName)
      .replace('{{API_URL}}', Meteor.absoluteUrl('api/v1'));
    
    res.writeHead(200, {
      'Content-Type': 'text/html',
      'Cache-Control': 'public, max-age=86400' // Cache for 1 day
    });
    res.end(customizedTemplate);
  } catch (error) {
    console.error('Error serving livechat widget:', error);
    res.writeHead(500);
    res.end('Internal Server Error');
  }
});
```

### Avatar Service
```javascript
import { Assets } from 'meteor/assets';

class AvatarService {
  static getDefaultAvatar() {
    return Assets.getBinary('avatars/rocketcat.png');
  }
  
  static getUserAvatar(userId) {
    const user = Users.findOne(userId);
    
    if (user?.avatar) {
      // Return user's custom avatar
      return user.avatar;
    }
    
    // Return default avatar
    return this.getDefaultAvatar();
  }
}

// API endpoint for avatars
WebApp.connectHandlers.use('/avatar/:userId', (req, res, next) => {
  const { userId } = req.params;
  
  try {
    const avatar = AvatarService.getUserAvatar(userId);
    
    res.writeHead(200, {
      'Content-Type': 'image/png',
      'Cache-Control': 'public, max-age=3600' // Cache for 1 hour
    });
    res.end(avatar);
  } catch (error) {
    console.error('Error serving avatar:', error);
    res.writeHead(404);
    res.end('Avatar not found');
  }
});
```

## Security Considerations

### File Access Security
- **Server-only Access**: Files are never exposed to client-side code
- **No Direct URLs**: Files cannot be accessed via direct HTTP requests
- **Controlled Access**: Access only through Meteor's Assets API
- **Input Validation**: Validate file paths to prevent directory traversal

### Sensitive Data Protection
- **No Client Exposure**: Sensitive configuration never reaches the client
- **Secure Storage**: Sensitive data stored securely on server
- **Access Control**: Proper access control for sensitive operations
- **Audit Trail**: Logging of sensitive file access

### Template Security
- **XSS Prevention**: Proper escaping in templates
- **Content Validation**: Validation of template content
- **Injection Protection**: Protection against code injection
- **Sanitization**: Sanitization of user-provided data in templates

## Performance Considerations

### File Caching
- **Memory Caching**: Cache frequently accessed files in memory
- **Asset Optimization**: Optimize assets for better performance
- **Lazy Loading**: Load files only when needed
- **Cache Invalidation**: Proper cache invalidation strategies

### Internationalization Performance
- **Language Caching**: Cache loaded language files
- **Selective Loading**: Load only required language keys
- **Compression**: Compress large translation files
- **Background Loading**: Load languages in background

### Asset Optimization
- **Image Optimization**: Optimize images for web delivery
- **Minification**: Minify CSS and JavaScript assets
- **Compression**: Compress assets for faster delivery
- **CDN Integration**: Integration with CDN for global delivery

## Best Practices

### File Organization
- **Logical Grouping**: Group related files together
- **Consistent Naming**: Use consistent naming conventions
- **Clear Structure**: Maintain clear folder structure
- **Documentation**: Document file purposes and usage

### Internationalization
- **Complete Translations**: Ensure complete translations for all languages
- **Consistent Keys**: Use consistent translation keys
- **Context Information**: Provide context for translators
- **Regular Updates**: Keep translations up to date

### Template Management
- **Version Control**: Track template changes
- **Testing**: Test templates thoroughly
- **Fallbacks**: Provide fallback templates
- **Performance**: Optimize template performance

## Future Enhancements

### Advanced Internationalization
- **Pluralization Rules**: Advanced pluralization support
- **Gender Rules**: Gender-specific translations
- **Regional Variants**: Better support for regional variants
- **RTL Support**: Enhanced right-to-left language support

### Template System
- **Dynamic Templates**: More dynamic template generation
- **Template Inheritance**: Template inheritance system
- **Conditional Content**: Conditional content in templates
- **Real-time Updates**: Real-time template updates

### Asset Management
- **Asset Pipeline**: Advanced asset processing pipeline
- **Automatic Optimization**: Automatic asset optimization
- **Progressive Loading**: Progressive asset loading
- **Smart Caching**: Intelligent caching strategies

### Developer Experience
- **Better Tooling**: Enhanced development tools
- **Hot Reloading**: Hot reloading for development
- **Asset Preview**: Asset preview in development
- **Error Handling**: Better error handling and debugging