# Settings Directory Documentation

## ⚙️ Application Settings System Overview

The `settings/` directory contains all **application configuration settings** that control Rocket.Chat's behavior, features, and functionality. The settings system provides dynamic configuration management with real-time updates and permission-based access control.

## 📁 Settings Directory Structure

```
settings/
├── index.ts                     # 🚀 Settings registration orchestrator
├── general.ts                   # ⚙️ General application settings
├── accounts.ts                  # 👤 User account settings
├── email.ts                     # 📧 Email configuration
├── file-upload.ts               # 📁 File upload settings
├── e2e.ts                       # 🔐 E2E encryption settings
├── federation.ts                # 🌐 Federation settings
├── ldap.ts                      # 🏢 LDAP authentication settings
├── oauth.ts                     # 🔐 OAuth provider settings
├── omnichannel.ts               # 🎧 Omnichannel settings
├── push.ts                      # 📱 Push notification settings
├── rate.ts                      # ⚡ Rate limiting settings
├── retention-policy.ts          # 🗑️ Data retention settings
├── setup-wizard.ts              # 🧙 Setup wizard settings
├── slackbridge.ts               # 🔗 Slack bridge settings
├── smarsh.ts                    # 📋 Compliance settings
├── threads.ts                   # 🧵 Threading settings
├── troubleshoot.ts              # 🔧 Troubleshooting settings
├── userDataDownload.ts          # 📥 Data export settings
├── video-conference.ts          # 📹 Video conference settings
├── webdav.ts                    # 📂 WebDAV settings
├── webrtc.ts                    # 📞 WebRTC settings
├── irc.ts                       # 🐧 IRC integration settings
├── layout.ts                    # 🎨 UI layout settings
├── analytics.ts                 # 📊 Analytics settings
├── assets.ts                    # 🎨 Asset settings
├── bots.ts                      # 🤖 Bot settings
├── call-center.ts               # 📞 Call center settings
├── cas.ts                       # 🎫 CAS authentication settings
├── crowd.ts                     # 👥 Crowd authentication settings
├── custom-emoji.ts              # 😀 Custom emoji settings
├── custom-sounds.ts             # 🔊 Custom sound settings
├── discussions.ts               # 💬 Discussion settings
├── logs.ts                      # 📝 Logging settings
├── message.ts                   # 💬 Message settings
├── meta.ts                      # 🔍 Metadata settings
├── misc.ts                      # 🔧 Miscellaneous settings
├── mobile.ts                    # 📱 Mobile app settings
└── lib/                         # 📚 Settings utilities
    └── [utility files]          # Settings helper functions
```

## 🔧 Core Settings Documentation

### **1. General Settings** (`general.ts`)
**Role**: Core application configuration
- **Functionality**: Site settings, branding, basic configuration
- **Key Features**:
  - Site name and URL
  - Branding settings
  - Language and locale
  - Timezone configuration
  - Basic security settings

#### **General Settings Implementation**
```typescript
// General settings registration
await settingsRegistry.addGroup('General', async function() {
    await this.add('Site_Name', 'Rocket.Chat', {
        type: 'string',
        public: true,
        i18nLabel: 'Site_Name',
        i18nDescription: 'Site_Name_Description'
    });
    
    await this.add('Site_Url', '', {
        type: 'string',
        public: true,
        i18nLabel: 'Site_Url',
        i18nDescription: 'Site_Url_Description'
    });
    
    await this.add('Language', 'en', {
        type: 'select',
        values: [
            { key: 'en', i18nLabel: 'English' },
            { key: 'es', i18nLabel: 'Español' },
            { key: 'fr', i18nLabel: 'Français' }
        ],
        public: true,
        i18nLabel: 'Language',
        i18nDescription: 'Language_Description'
    });
    
    await this.add('Timezone', 'UTC', {
        type: 'select',
        values: [
            { key: 'UTC', i18nLabel: 'UTC' },
            { key: 'America/New_York', i18nLabel: 'Eastern Time' },
            { key: 'Europe/London', i18nLabel: 'London' }
        ],
        public: true,
        i18nLabel: 'Timezone',
        i18nDescription: 'Timezone_Description'
    });
});
```

### **2. Account Settings** (`accounts.ts`)
**Role**: User account and authentication configuration
- **Functionality**: Registration, login, password policies
- **Key Features**:
  - User registration settings
  - Password policies
  - Account verification
  - Login restrictions
  - Session management

#### **Account Settings Implementation**
```typescript
// Account settings registration
await settingsRegistry.addGroup('Accounts', async function() {
    await this.add('Accounts_RegistrationForm', 'Public', {
        type: 'select',
        values: [
            { key: 'Public', i18nLabel: 'Public' },
            { key: 'Disabled', i18nLabel: 'Disabled' },
            { key: 'Secret URL', i18nLabel: 'Secret_URL' }
        ],
        public: true,
        i18nLabel: 'Accounts_RegistrationForm',
        i18nDescription: 'Accounts_RegistrationForm_Description'
    });
    
    await this.add('Accounts_RequirePasswordVerification', false, {
        type: 'boolean',
        public: true,
        i18nLabel: 'Accounts_RequirePasswordVerification',
        i18nDescription: 'Accounts_RequirePasswordVerification_Description'
    });
    
    await this.add('Accounts_PasswordReset', true, {
        type: 'boolean',
        public: true,
        i18nLabel: 'Accounts_PasswordReset',
        i18nDescription: 'Accounts_PasswordReset_Description'
    });
});
```

### **3. Email Settings** (`email.ts`)
**Role**: Email server and notification configuration
- **Functionality**: SMTP settings, email templates, notifications
- **Key Features**:
  - SMTP server configuration
  - Email templates
  - Notification settings
  - Email verification
  - Newsletter settings

#### **Email Settings Implementation**
```typescript
// Email settings registration
await settingsRegistry.addGroup('Email', async function() {
    await this.add('SMTP_Host', '', {
        type: 'string',
        i18nLabel: 'SMTP_Host',
        i18nDescription: 'SMTP_Host_Description'
    });
    
    await this.add('SMTP_Port', 587, {
        type: 'int',
        i18nLabel: 'SMTP_Port',
        i18nDescription: 'SMTP_Port_Description'
    });
    
    await this.add('SMTP_Username', '', {
        type: 'string',
        i18nLabel: 'SMTP_Username',
        i18nDescription: 'SMTP_Username_Description'
    });
    
    await this.add('SMTP_Password', '', {
        type: 'password',
        i18nLabel: 'SMTP_Password',
        i18nDescription: 'SMTP_Password_Description'
    });
    
    await this.add('From_Email', 'noreply@example.com', {
        type: 'string',
        i18nLabel: 'From_Email',
        i18nDescription: 'From_Email_Description'
    });
});
```

### **4. File Upload Settings** (`file-upload.ts`)
**Role**: File upload and storage configuration
- **Functionality**: File size limits, storage providers, security
- **Key Features**:
  - File size limits
  - Allowed file types
  - Storage provider configuration
  - Security settings
  - Virus scanning

#### **File Upload Settings Implementation**
```typescript
// File upload settings registration
await settingsRegistry.addGroup('FileUpload', async function() {
    await this.add('FileUpload_MaxFileSize', 104857600, {
        type: 'int',
        public: true,
        i18nLabel: 'FileUpload_MaxFileSize',
        i18nDescription: 'FileUpload_MaxFileSize_Description'
    });
    
    await this.add('FileUpload_MediaTypeWhiteList', 'image/*,video/*,audio/*,application/pdf', {
        type: 'string',
        public: true,
        i18nLabel: 'FileUpload_MediaTypeWhiteList',
        i18nDescription: 'FileUpload_MediaTypeWhiteList_Description'
    });
    
    await this.add('FileUpload_Storage_Type', 'GridFS', {
        type: 'select',
        values: [
            { key: 'GridFS', i18nLabel: 'GridFS' },
            { key: 'FileSystem', i18nLabel: 'FileSystem' },
            { key: 'AmazonS3', i18nLabel: 'AmazonS3' }
        ],
        public: true,
        i18nLabel: 'FileUpload_Storage_Type',
        i18nDescription: 'FileUpload_Storage_Type_Description'
    });
});
```

### **5. E2E Encryption Settings** (`e2e.ts`)
**Role**: End-to-end encryption configuration
- **Functionality**: Encryption settings, key management, security
- **Key Features**:
  - E2E encryption enable/disable
  - Key rotation settings
  - Encryption algorithms
  - Security policies

#### **E2E Settings Implementation**
```typescript
// E2E encryption settings registration
await settingsRegistry.addGroup('E2E', async function() {
    await this.add('E2E_Enable', false, {
        type: 'boolean',
        public: true,
        i18nLabel: 'E2E_Enable',
        i18nDescription: 'E2E_Enable_Description'
    });
    
    await this.add('E2E_KeyRotationInterval', 86400000, {
        type: 'int',
        public: true,
        i18nLabel: 'E2E_KeyRotationInterval',
        i18nDescription: 'E2E_KeyRotationInterval_Description'
    });
    
    await this.add('E2E_EncryptionAlgorithm', 'AES-256-GCM', {
        type: 'select',
        values: [
            { key: 'AES-256-GCM', i18nLabel: 'AES-256-GCM' },
            { key: 'AES-256-CBC', i18nLabel: 'AES-256-CBC' }
        ],
        public: true,
        i18nLabel: 'E2E_EncryptionAlgorithm',
        i18nDescription: 'E2E_EncryptionAlgorithm_Description'
    });
});
```

### **6. OAuth Settings** (`oauth.ts`)
**Role**: OAuth provider configuration
- **Functionality**: OAuth providers, authentication flows
- **Key Features**:
  - Google OAuth
  - GitHub OAuth
  - GitLab OAuth
  - Custom OAuth providers
  - OAuth flow configuration

#### **OAuth Settings Implementation**
```typescript
// OAuth settings registration
await settingsRegistry.addGroup('OAuth', async function() {
    await this.add('Accounts_OAuth_Google', false, {
        type: 'boolean',
        public: true,
        i18nLabel: 'Accounts_OAuth_Google',
        i18nDescription: 'Accounts_OAuth_Google_Description'
    });
    
    await this.add('Accounts_OAuth_Google_id', '', {
        type: 'string',
        i18nLabel: 'Accounts_OAuth_Google_id',
        i18nDescription: 'Accounts_OAuth_Google_id_Description'
    });
    
    await this.add('Accounts_OAuth_Google_secret', '', {
        type: 'password',
        i18nLabel: 'Accounts_OAuth_Google_secret',
        i18nDescription: 'Accounts_OAuth_Google_secret_Description'
    });
});
```

### **7. Omnichannel Settings** (`omnichannel.ts`)
**Role**: Customer service and live chat configuration
- **Functionality**: Live chat, agent management, routing
- **Key Features**:
  - Live chat enable/disable
  - Agent management
  - Queue configuration
  - Routing rules
  - Customer service features

### **8. Push Notification Settings** (`push.ts`)
**Role**: Push notification configuration
- **Functionality**: Push providers, notification settings
- **Key Features**:
  - Push notification enable/disable
  - Provider configuration
  - Notification settings
  - Mobile app integration

### **9. Rate Limiting Settings** (`rate.ts`)
**Role**: API rate limiting configuration
- **Functionality**: Rate limits, throttling, protection
- **Key Features**:
  - API rate limits
  - User rate limits
  - IP-based limiting
  - Protection settings

### **10. Retention Policy Settings** (`retention-policy.ts`)
**Role**: Data retention and cleanup configuration
- **Functionality**: Data retention, cleanup policies
- **Key Features**:
  - Message retention
  - File retention
  - User data retention
  - Cleanup schedules

## 🔄 Settings Flow Patterns

### **Settings Registration Pattern**
```typescript
// Settings registration pattern
await settingsRegistry.addGroup('GroupName', async function() {
    await this.add('Setting_ID', defaultValue, {
        type: 'string|boolean|int|select|password',
        public: true, // Visible to clients
        private: false, // Server-only setting
        i18nLabel: 'Setting_Label',
        i18nDescription: 'Setting_Description',
        enableQuery: { _id: 'Other_Setting', value: true }, // Conditional visibility
        displayQuery: { _id: 'Other_Setting', value: true }, // Conditional display
        section: 'Section_Name', // Grouping
        group: 'Group_Name' // Sub-grouping
    });
});
```

### **Settings Update Pattern**
```typescript
// Settings update pattern
const updateSetting = async (settingId, value) => {
    // Validate setting
    const setting = await settingsRegistry.getSetting(settingId);
    if (!setting) {
        throw new Error('Setting not found');
    }
    
    // Validate value
    const validatedValue = await validateSettingValue(setting, value);
    
    // Update setting
    await settings.updateValueById(settingId, validatedValue);
    
    // Broadcast change
    await settings.broadcastChange(settingId, validatedValue);
    
    // Trigger dependent actions
    await triggerSettingDependencies(settingId, validatedValue);
};
```

### **Settings Validation Pattern**
```typescript
// Settings validation pattern
const validateSettingValue = async (setting, value) => {
    // Type validation
    if (setting.type === 'boolean' && typeof value !== 'boolean') {
        throw new Error('Invalid boolean value');
    }
    
    if (setting.type === 'int' && !Number.isInteger(Number(value))) {
        throw new Error('Invalid integer value');
    }
    
    // Range validation
    if (setting.min !== undefined && value < setting.min) {
        throw new Error(`Value must be at least ${setting.min}`);
    }
    
    if (setting.max !== undefined && value > setting.max) {
        throw new Error(`Value must be at most ${setting.max}`);
    }
    
    // Custom validation
    if (setting.validate) {
        const validationResult = await setting.validate(value);
        if (!validationResult.valid) {
            throw new Error(validationResult.error);
        }
    }
    
    return value;
};
```

## 🏗️ Settings Architecture Patterns

### **Conditional Settings Pattern**
```typescript
// Conditional settings based on other settings
await settingsRegistry.addGroup('Advanced', async function() {
    await this.add('Feature_Enabled', false, {
        type: 'boolean',
        public: true,
        i18nLabel: 'Feature_Enabled'
    });
    
    await this.add('Feature_Advanced_Option', 'default', {
        type: 'select',
        values: [
            { key: 'default', i18nLabel: 'Default' },
            { key: 'advanced', i18nLabel: 'Advanced' }
        ],
        public: true,
        i18nLabel: 'Feature_Advanced_Option',
        enableQuery: { _id: 'Feature_Enabled', value: true } // Only show if feature is enabled
    });
});
```

### **Settings Dependencies Pattern**
```typescript
// Settings with dependencies
const handleSettingChange = async (settingId, value) => {
    // Update dependent settings
    const dependencies = await getSettingDependencies(settingId);
    
    for (const dependency of dependencies) {
        if (dependency.condition(value)) {
            await settings.updateValueById(dependency.settingId, dependency.value);
        }
    }
    
    // Trigger callbacks
    const callbacks = await getSettingCallbacks(settingId);
    for (const callback of callbacks) {
        await callback(value);
    }
};
```

### **Settings Broadcasting Pattern**
```typescript
// Real-time settings broadcasting
const broadcastSettingChange = async (settingId, value) => {
    // Broadcast to all connected clients
    StreamerCentral.instances.get('notify-all').emit('settings-changed', {
        settingId,
        value,
        timestamp: new Date()
    });
    
    // Update client-side settings
    await updateClientSettings(settingId, value);
    
    // Log setting change
    Logger.info('Setting changed', {
        settingId,
        value,
        userId: this.userId
    });
};
```

## 🔧 Development Guidelines

### **Creating New Settings**
1. **Setting Structure**:
   ```typescript
   // New setting registration
   await settingsRegistry.addGroup('NewFeature', async function() {
       await this.add('NewFeature_Enabled', false, {
           type: 'boolean',
           public: true,
           i18nLabel: 'NewFeature_Enabled',
           i18nDescription: 'NewFeature_Enabled_Description'
       });
       
       await this.add('NewFeature_Option', 'default', {
           type: 'select',
           values: [
               { key: 'default', i18nLabel: 'Default' },
               { key: 'custom', i18nLabel: 'Custom' }
           ],
           public: true,
           i18nLabel: 'NewFeature_Option',
           enableQuery: { _id: 'NewFeature_Enabled', value: true }
       });
   });
   ```

2. **Setting Usage**:
   ```typescript
   // Using settings in code
   const isFeatureEnabled = settings.get('NewFeature_Enabled');
   const featureOption = settings.get('NewFeature_Option');
   
   if (isFeatureEnabled) {
       // Feature logic
   }
   ```

### **Settings Best Practices**
- **Descriptive Names**: Use clear, descriptive setting IDs
- **Internationalization**: Always provide i18n labels and descriptions
- **Validation**: Implement proper value validation
- **Dependencies**: Handle setting dependencies correctly
- **Documentation**: Document all settings and their effects
- **Testing**: Test settings in different configurations

## 📊 Settings Performance & Monitoring

### **Settings Performance Tracking**
```typescript
// Settings performance monitoring
const settingsMetrics = {
    totalSettings: settingsCount,
    publicSettings: publicSettingsCount,
    privateSettings: privateSettingsCount,
    settingsChanges: changesCount,
    broadcastTime: broadcastDuration
};

// Log settings metrics
Logger.info('Settings metrics', {
    metrics: settingsMetrics
});
```

### **Settings Health Monitoring**
```typescript
// Settings health monitoring
const settingsHealth = {
    invalidSettings: invalidSettingsCount,
    missingDependencies: missingDependenciesCount,
    circularDependencies: circularDependenciesCount,
    validationErrors: validationErrorsCount
};
```

## 🔍 Debugging & Troubleshooting

### **Settings Debugging**
```typescript
// Enable settings debugging
Logger.debug('Setting change', {
    settingId,
    oldValue,
    newValue,
    userId: this.userId,
    timestamp: new Date()
});
```

### **Common Settings Issues**
1. **Validation Errors**: Check setting value types and constraints
2. **Dependency Issues**: Verify setting dependencies and conditions
3. **Broadcasting Issues**: Check real-time settings distribution
4. **Performance Issues**: Monitor settings loading and caching
5. **Permission Issues**: Verify setting access permissions

## 🎯 Key Takeaways

1. **Dynamic Configuration**: Settings provide runtime configuration changes
2. **Permission-Based**: Settings have proper access control
3. **Real-time Updates**: Settings changes are broadcast to all clients
4. **Validation**: Comprehensive setting value validation
5. **Internationalization**: Full i18n support for all settings

The settings system provides **flexible**, **secure**, and **user-friendly** configuration management for Rocket.Chat. 