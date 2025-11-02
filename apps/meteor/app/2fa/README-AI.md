# Two-Factor Authentication (2FA) System

## Overview

The Two-Factor Authentication (2FA) system in Rocket.Chat provides an additional layer of security beyond username and password authentication. This system supports multiple authentication methods including TOTP (Time-based One-Time Password) and email-based verification codes.

## Architecture

The 2FA system is built with a modular architecture that separates concerns into distinct components:

```
app/2fa/
├── server/
│   ├── index.ts              # Main entry point and imports
│   ├── loginHandler.ts       # Handles 2FA during login process
│   ├── twoFactorRequired.ts  # Decorator for methods requiring 2FA
│   ├── MethodInvocationOverride.js # Overrides method invocation for 2FA
│   ├── methods/              # Server methods for 2FA operations
│   ├── code/                 # Code verification implementations
│   ├── lib/                  # Utility libraries (TOTP generation)
│   ├── definitions/          # Type definitions and interfaces
│   └── functions/            # Helper functions
```

## Core Components

### 1. Login Handler (`loginHandler.ts`)

The login handler integrates with Meteor's authentication system to enforce 2FA during the login process.

**Key Features:**
- Registers a custom login handler for TOTP codes
- Validates 2FA codes during login attempts
- Integrates with OAuth flow for seamless 2FA experience

**Code Example:**
```typescript
// Registers a custom login handler for TOTP authentication
Accounts.registerLoginHandler('totp', function (options) {
    if (!options.totp?.code) {
        return;
    }
    // Processes TOTP-based login
    return Accounts._runLoginHandlers(this, options.totp.login);
});
```

**Explanation:** This code creates a custom login handler that intercepts login attempts containing TOTP codes and processes them through the standard Meteor authentication flow.

### 2. Two-Factor Required Decorator (`twoFactorRequired.ts`)

A decorator function that can be applied to any Meteor method to enforce 2FA verification before execution.

**Usage:**
```typescript
// Wraps a method to require 2FA verification
const protectedMethod = twoFactorRequired(originalMethod, {
    disablePasswordFallback: true
});
```

**Code Example:**
```typescript
export function twoFactorRequired<TFunction extends (this: Meteor.MethodThisType, ...args: any[]) => any>(
    fn: TFunction,
    options?: ITwoFactorOptions,
): (this: Meteor.MethodThisType, ...args: Parameters<TFunction>) => Promise<ReturnType<TFunction>> {
    return async function (this: Meteor.MethodThisType, ...args: Parameters<TFunction>): Promise<ReturnType<TFunction>> {
        // Extracts 2FA options from the last argument
        const twoFactor = args.pop();
        if (twoFactor) {
            if (twoFactor.twoFactorCode && twoFactor.twoFactorMethod) {
                // Validates the provided 2FA code
                await checkCodeForUser({
                    user: this.userId,
                    connection: this.connection || undefined,
                    code: twoFactor.twoFactorCode,
                    method: twoFactor.twoFactorMethod,
                    options,
                });
                this.twoFactorChecked = true;
            } else {
                // If not 2FA options, restores the argument
                args.push(twoFactor);
            }
        }
        // ... rest of validation logic
    };
}
```

**Explanation:** This decorator function wraps methods to automatically check for 2FA verification. It extracts 2FA parameters from method arguments, validates them, and marks the method as 2FA-verified.

### 3. Code Verification System (`code/index.ts`)

The core verification logic that supports multiple authentication methods.

**Supported Methods:**
- **TOTP**: Time-based one-time passwords using authenticator apps
- **Email**: Email-based verification codes
- **Password Fallback**: Optional password-based fallback for emergency access

**Key Functions:**
```typescript
// Main verification function
export async function checkCodeForUser({ 
    user, 
    code, 
    method, 
    options = {}, 
    connection 
}: ICheckCodeForUser): Promise<boolean> {
    // Determines which verification method to use
    const secondFactorMethod = getSecondFactorMethod(user, method, options);
    
    if (!secondFactorMethod) {
        throw new Meteor.Error('error-2fa-method-not-found');
    }
    
    // Verifies the provided code
    return secondFactorMethod.verify(user, code, connection);
}
```

**Explanation:** This function is the central hub for 2FA verification. It determines the appropriate verification method based on user settings and validates the provided code against that method.

## Server Methods

### Enable 2FA (`methods/enable.ts`)

Enables 2FA for a user account by generating a new TOTP secret.

**Code Example:**
```typescript
Meteor.methods<ServerMethods>({
    async '2fa:enable'() {
        const userId = Meteor.userId();
        if (!userId) {
            throw new Meteor.Error('not-authorized');
        }
        
        const user = await Meteor.userAsync();
        
        // Validates user has verified email
        const hasUnverifiedEmail = user.emails?.some((email) => !email.verified);
        if (hasUnverifiedEmail) {
            throw new Meteor.Error('error-invalid-user', 'You need to verify your emails before setting up 2FA');
        }
        
        // Generates new TOTP secret
        const secret = TOTP.generateSecret();
        
        // Stores temporary secret in user account
        await Users.disable2FAAndSetTempSecretByUserId(userId, secret.base32);
        
        return {
            secret: secret.base32,
            url: TOTP.generateOtpauthURL(secret, user.username),
        };
    },
});
```

**Explanation:** This method enables 2FA by generating a new TOTP secret and QR code URL. It ensures the user has verified their email first and stores a temporary secret that must be confirmed before activation.

### Disable 2FA (`methods/disable.ts`)

Disables 2FA for a user account after proper verification.

### Regenerate Codes (`methods/regenerateCodes.ts`)

Generates new backup codes for emergency access.

### Validate Temporary Token (`methods/validateTempToken.ts`)

Validates temporary tokens during the 2FA setup process.

## Authentication Flow

### 1. User Login Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server
    participant 2FA as 2FA System
    
    U->>C: Enter username/password
    C->>S: Login request
    S->>S: Validate credentials
    S->>2FA: Check if 2FA required
    2FA->>S: 2FA required
    S->>C: Request 2FA code
    C->>U: Prompt for 2FA code
    U->>C: Enter 2FA code
    C->>S: Submit 2FA code
    S->>2FA: Validate 2FA code
    2FA->>S: Code valid
    S->>C: Login successful
    C->>U: Access granted
```

### 2. 2FA Setup Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server
    participant 2FA as 2FA System
    
    U->>C: Request 2FA setup
    C->>S: Call 2fa:enable
    S->>2FA: Generate TOTP secret
    2FA->>S: Return secret + QR URL
    S->>C: Return setup data
    C->>U: Display QR code
    U->>U: Scan with authenticator app
    U->>C: Enter verification code
    C->>S: Validate and confirm
    S->>2FA: Activate 2FA
    2FA->>S: 2FA enabled
    S->>C: Setup complete
    C->>U: 2FA activated
```

## Configuration Options

### Two-Factor Options Interface

```typescript
export interface ITwoFactorOptions {
    disablePasswordFallback?: boolean;    // Disables password fallback
    disableRememberMe?: boolean;         // Disables "remember me" functionality
    requireSecondFactor?: boolean;        // Forces 2FA even for remembered sessions
}
```

### Settings

The system integrates with Rocket.Chat's settings system:

- `Accounts_TwoFactorAuthentication_RememberFor`: Duration to remember 2FA verification
- `Accounts_TwoFactorAuthentication_ByEmail`: Enable/disable email-based 2FA
- `Accounts_TwoFactorAuthentication_Enabled`: Global 2FA enable/disable

## Security Features

### 1. Rate Limiting
- Prevents brute force attacks on 2FA codes
- Configurable limits for code attempts

### 2. Session Management
- Supports "remember me" functionality for trusted devices
- Automatic session expiration for security

### 3. Fallback Mechanisms
- Email-based recovery codes
- Optional password fallback for emergency access
- Backup code generation for account recovery

## Integration Points

### 1. Meteor Methods
The 2FA system integrates with Meteor's method system through the `twoFactorRequired` decorator.

### 2. OAuth Flow
Special handling for OAuth-based authentication to ensure 2FA works seamlessly with third-party logins.

### 3. API Integration
The 2FA system integrates with Rocket.Chat's REST API through the `processTwoFactor` method in the API class.

## Error Handling

The system provides comprehensive error handling for various scenarios:

- Invalid 2FA codes
- Expired codes
- Unsupported methods
- User not found
- Method not enabled

## Testing

The 2FA system includes comprehensive test coverage:

- Unit tests for individual components
- Integration tests for authentication flows
- Mock providers for testing scenarios

## Best Practices

### 1. Implementation
- Always use the `twoFactorRequired` decorator for sensitive operations
- Implement proper error handling for 2FA failures
- Use appropriate timeout values for code expiration

### 2. Security
- Regularly rotate backup codes
- Implement proper rate limiting
- Monitor for suspicious 2FA activity

### 3. User Experience
- Provide clear error messages
- Support multiple authentication methods
- Implement graceful fallback mechanisms

## Troubleshooting

### Common Issues

1. **2FA Not Working After Login**
   - Check if user has 2FA enabled
   - Verify code expiration settings
   - Check for method conflicts

2. **Backup Codes Not Working**
   - Ensure codes haven't been used
   - Check for proper code format
   - Verify user permissions

3. **Integration Issues**
   - Check method decorator usage
   - Verify API endpoint configuration
   - Review error logs for details

## Future Enhancements

- Support for hardware security keys (FIDO2/U2F)
- Biometric authentication integration
- Advanced threat detection
- Multi-device 2FA management
- Enhanced backup and recovery options 