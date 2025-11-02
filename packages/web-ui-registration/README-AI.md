# @rocket.chat/web-ui-registration

## Overview

The `web-ui-registration` package is the **registration components foundation** for Rocket.Chat, providing a comprehensive set of React components specifically designed for user registration, authentication, and account management. This package implements a sophisticated registration system with full TypeScript support, offering everything from login forms to password reset functionality while maintaining consistency with Rocket.Chat's design system and user onboarding patterns.

## 🎯 **Purpose & Role**

### **1. User Onboarding Foundation**
- Provides comprehensive registration and authentication components
- Implements secure user account creation and management
- Offers type-safe form APIs with comprehensive validation
- Enables rapid development of user onboarding experiences

### **2. Authentication System**
- Delivers intuitive and accessible authentication interfaces
- Implements multi-step registration processes
- Provides password reset and email confirmation functionality
- Ensures consistent user experience across all authentication flows

### **3. Registration Architecture**
- Modular component design for easy customization
- Comprehensive form validation and error handling
- Accessibility compliance with ARIA standards
- Performance optimization for registration workflows

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Web UI Reg     │◄──►│   Authentication│
│   Application   │    │   (Components)   │    │   System        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                               │
                               ▼
                   ┌───────────────────────┐
                   │   Registration Library│
                   │   • Login Forms       │
                   │   • Register Forms    │
                   │   • Password Reset    │
                   │   • Email Confirmation│
                   │   • Guest Access      │
                   │   • CMS Pages         │
                   └───────────────────────┘
```

## 📊 **Package Statistics**

- **15+ Registration Components** with comprehensive functionality
- **Full TypeScript Support** with comprehensive type definitions
- **Form Validation System** with comprehensive error handling
- **Accessibility Compliance** with ARIA standards
- **Multi-language Support** with i18n integration

## 🔧 **Core Components**

### **1. Registration Form**
Main user registration form component:

```typescript
import { RegisterForm } from './RegisterForm';
import type { RegisterFormProps } from './types';

export const RegisterForm = ({ 
  onRegister, 
  onError,
  services = [],
  ...props 
}: RegisterFormProps) => {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: '',
    terms: false,
  });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validateForm = () => {
    const newErrors = {};
    
    if (!formData.username) {
      newErrors.username = 'Username is required';
    }
    
    if (!formData.email) {
      newErrors.email = 'Email is required';
    } else if (!isValidEmail(formData.email)) {
      newErrors.email = 'Invalid email format';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }
    
    if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }
    
    if (!formData.terms) {
      newErrors.terms = 'You must accept the terms and conditions';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!validateForm()) {
      return;
    }
    
    setIsSubmitting(true);
    
    try {
      const result = await onRegister(formData);
      console.log('Registration successful:', result);
    } catch (error) {
      setErrors({ submit: error.message });
      onError?.(error);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <RegisterFormContainer {...props}>
      <RegisterTitle />
      
      <Form onSubmit={handleSubmit}>
        <FormField>
          <FormLabel htmlFor="username">Username</FormLabel>
          <FormInput
            id="username"
            type="text"
            value={formData.username}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              username: e.target.value 
            }))}
            error={errors.username}
            required
          />
        </FormField>
        
        <FormField>
          <FormLabel htmlFor="email">Email</FormLabel>
          <FormInput
            id="email"
            type="email"
            value={formData.email}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              email: e.target.value 
            }))}
            error={errors.email}
            required
          />
        </FormField>
        
        <FormField>
          <FormLabel htmlFor="password">Password</FormLabel>
          <FormInput
            id="password"
            type="password"
            value={formData.password}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              password: e.target.value 
            }))}
            error={errors.password}
            required
          />
        </FormField>
        
        <FormField>
          <FormLabel htmlFor="confirmPassword">Confirm Password</FormLabel>
          <FormInput
            id="confirmPassword"
            type="password"
            value={formData.confirmPassword}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              confirmPassword: e.target.value 
            }))}
            error={errors.confirmPassword}
            required
          />
        </FormField>
        
        <FormField>
          <FormCheckbox
            id="terms"
            checked={formData.terms}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              terms: e.target.checked 
            }))}
            error={errors.terms}
          >
            I accept the terms and conditions
          </FormCheckbox>
        </FormField>
        
        {errors.submit && (
          <FormError>{errors.submit}</FormError>
        )}
        
        <SubmitButton type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Creating Account...' : 'Create Account'}
        </SubmitButton>
      </Form>
      
      <LoginServices services={services} />
    </RegisterFormContainer>
  );
};
```

### **2. Login Form**
User authentication form component:

```typescript
import { LoginForm } from './LoginForm';
import type { LoginFormProps } from './types';

export const LoginForm = ({ 
  onLogin, 
  onError,
  services = [],
  ...props 
}: LoginFormProps) => {
  const [formData, setFormData] = useState({
    username: '',
    password: '',
    remember: false,
  });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validateForm = () => {
    const newErrors = {};
    
    if (!formData.username) {
      newErrors.username = 'Username is required';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!validateForm()) {
      return;
    }
    
    setIsSubmitting(true);
    
    try {
      const result = await onLogin(formData);
      console.log('Login successful:', result);
    } catch (error) {
      setErrors({ submit: error.message });
      onError?.(error);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <LoginFormContainer {...props}>
      <LoginTitle />
      
      <Form onSubmit={handleSubmit}>
        <FormField>
          <FormLabel htmlFor="username">Username or Email</FormLabel>
          <FormInput
            id="username"
            type="text"
            value={formData.username}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              username: e.target.value 
            }))}
            error={errors.username}
            required
          />
        </FormField>
        
        <FormField>
          <FormLabel htmlFor="password">Password</FormLabel>
          <FormInput
            id="password"
            type="password"
            value={formData.password}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              password: e.target.value 
            }))}
            error={errors.password}
            required
          />
        </FormField>
        
        <FormField>
          <FormCheckbox
            id="remember"
            checked={formData.remember}
            onChange={(e) => setFormData(prev => ({ 
              ...prev, 
              remember: e.target.checked 
            }))}
          >
            Remember me
          </FormCheckbox>
        </FormField>
        
        {errors.submit && (
          <FormError>{errors.submit}</FormError>
        )}
        
        <SubmitButton type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Signing In...' : 'Sign In'}
        </SubmitButton>
      </Form>
      
      <LoginServices services={services} />
      <LoginTerms />
      <LoginPoweredBy />
    </LoginFormContainer>
  );
};
```

### **3. Password Reset Form**
Password reset functionality component:

```typescript
import { ResetPasswordForm } from './ResetPasswordForm';
import type { ResetPasswordFormProps } from './types';

export const ResetPasswordForm = ({ 
  onResetPassword, 
  onError,
  ...props 
}: ResetPasswordFormProps) => {
  const [email, setEmail] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSubmitted, setIsSubmitted] = useState(false);
  const [error, setError] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!email) {
      setError('Email is required');
      return;
    }
    
    if (!isValidEmail(email)) {
      setError('Invalid email format');
      return;
    }
    
    setIsSubmitting(true);
    setError('');
    
    try {
      await onResetPassword(email);
      setIsSubmitted(true);
    } catch (error) {
      setError(error.message);
      onError?.(error);
    } finally {
      setIsSubmitting(false);
    }
  };

  if (isSubmitted) {
    return (
      <ResetPasswordSuccessContainer {...props}>
        <SuccessIcon size="x48" />
        <Title>Check Your Email</Title>
        <Text>
          We've sent a password reset link to <strong>{email}</strong>
        </Text>
        <Text>
          Please check your email and click the link to reset your password.
        </Text>
        <BackToLoginButton onClick={() => window.location.href = '/login'}>
          Back to Login
        </BackToLoginButton>
      </ResetPasswordSuccessContainer>
    );
  }

  return (
    <ResetPasswordFormContainer {...props}>
      <ResetPasswordTitle />
      
      <Form onSubmit={handleSubmit}>
        <FormField>
          <FormLabel htmlFor="email">Email Address</FormLabel>
          <FormInput
            id="email"
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            error={error}
            placeholder="Enter your email address"
            required
          />
        </FormField>
        
        {error && (
          <FormError>{error}</FormError>
        )}
        
        <SubmitButton type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Sending...' : 'Send Reset Link'}
        </SubmitButton>
      </Form>
      
      <BackToLoginLink href="/login">
        Back to Login
      </BackToLoginLink>
    </ResetPasswordFormContainer>
  );
};
```

### **4. Email Confirmation Form**
Email confirmation component:

```typescript
import { EmailConfirmationForm } from './EmailConfirmationForm';
import type { EmailConfirmationFormProps } from './types';

export const EmailConfirmationForm = ({ 
  onConfirmEmail, 
  onError,
  ...props 
}: EmailConfirmationFormProps) => {
  const [token, setToken] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isConfirmed, setIsConfirmed] = useState(false);
  const [error, setError] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!token) {
      setError('Confirmation token is required');
      return;
    }
    
    setIsSubmitting(true);
    setError('');
    
    try {
      await onConfirmEmail(token);
      setIsConfirmed(true);
    } catch (error) {
      setError(error.message);
      onError?.(error);
    } finally {
      setIsSubmitting(false);
    }
  };

  if (isConfirmed) {
    return (
      <EmailConfirmationSuccessContainer {...props}>
        <SuccessIcon size="x48" />
        <Title>Email Confirmed!</Title>
        <Text>
          Your email has been successfully confirmed. You can now sign in to your account.
        </Text>
        <SignInButton onClick={() => window.location.href = '/login'}>
          Sign In
        </SignInButton>
      </EmailConfirmationSuccessContainer>
    );
  }

  return (
    <EmailConfirmationFormContainer {...props}>
      <EmailConfirmationTitle />
      
      <Form onSubmit={handleSubmit}>
        <FormField>
          <FormLabel htmlFor="token">Confirmation Token</FormLabel>
          <FormInput
            id="token"
            type="text"
            value={token}
            onChange={(e) => setToken(e.target.value)}
            error={error}
            placeholder="Enter the confirmation token from your email"
            required
          />
        </FormField>
        
        {error && (
          <FormError>{error}</FormError>
        )}
        
        <SubmitButton type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Confirming...' : 'Confirm Email'}
        </SubmitButton>
      </Form>
    </EmailConfirmationFormContainer>
  );
};
```

### **5. Guest Form**
Guest access component:

```typescript
import { GuestForm } from './GuestForm';
import type { GuestFormProps } from './types';

export const GuestForm = ({ 
  onGuestAccess, 
  onError,
  ...props 
}: GuestFormProps) => {
  const [guestName, setGuestName] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!guestName.trim()) {
      setError('Guest name is required');
      return;
    }
    
    setIsSubmitting(true);
    setError('');
    
    try {
      await onGuestAccess({ name: guestName.trim() });
    } catch (error) {
      setError(error.message);
      onError?.(error);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <GuestFormContainer {...props}>
      <GuestTitle />
      
      <Form onSubmit={handleSubmit}>
        <FormField>
          <FormLabel htmlFor="guestName">Your Name</FormLabel>
          <FormInput
            id="guestName"
            type="text"
            value={guestName}
            onChange={(e) => setGuestName(e.target.value)}
            error={error}
            placeholder="Enter your name"
            required
          />
        </FormField>
        
        {error && (
          <FormError>{error}</FormError>
        )}
        
        <SubmitButton type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Joining...' : 'Join as Guest'}
        </SubmitButton>
      </Form>
      
      <GuestInfo>
        <InfoIcon size="x16" />
        <Text>
          Guest access allows you to join the chat without creating an account.
        </Text>
      </GuestInfo>
    </GuestFormContainer>
  );
};
```

## 📋 **Component Categories**

### **1. Authentication Components**
- **LoginForm**: User authentication form
- **RegisterForm**: User registration form
- **GuestForm**: Guest access form
- **SecretRegisterForm**: Secret registration form

### **2. Password Management**
- **ResetPasswordForm**: Password reset form
- **ResetPasswordPage**: Password reset page
- **EmailConfirmationForm**: Email confirmation form

### **3. Page Components**
- **RegistrationPageRouter**: Registration page router
- **RegisterTemplate**: Registration page template
- **CMSPage**: Content management page
- **RegisterSecretPageRouter**: Secret registration router

### **4. UI Components**
- **LoginServices**: Login service buttons
- **LoginServicesButton**: Individual service button
- **LoginSwitchLanguageFooter**: Language switcher
- **LoginTerms**: Terms and conditions
- **LoginPoweredBy**: Powered by branding
- **RegisterTitle**: Registration title

## 💡 **Usage Examples**

### **1. Basic Registration Integration**
```typescript
import { RegisterForm } from '@rocket.chat/web-ui-registration';

const RegistrationPage = () => {
  const handleRegister = async (formData) => {
    try {
      const response = await fetch('/api/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData),
      });
      
      if (!response.ok) {
        throw new Error('Registration failed');
      }
      
      return await response.json();
    } catch (error) {
      throw new Error(error.message);
    }
  };

  return (
    <RegisterForm
      onRegister={handleRegister}
      onError={(error) => console.error('Registration error:', error)}
      services={[
        { name: 'google', label: 'Google', icon: 'google' },
        { name: 'github', label: 'GitHub', icon: 'github' },
      ]}
    />
  );
};
```

### **2. Login Form Integration**
```typescript
import { LoginForm } from '@rocket.chat/web-ui-registration';

const LoginPage = () => {
  const handleLogin = async (formData) => {
    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData),
      });
      
      if (!response.ok) {
        throw new Error('Login failed');
      }
      
      const result = await response.json();
      localStorage.setItem('token', result.token);
      return result;
    } catch (error) {
      throw new Error(error.message);
    }
  };

  return (
    <LoginForm
      onLogin={handleLogin}
      onError={(error) => console.error('Login error:', error)}
      services={[
        { name: 'google', label: 'Google', icon: 'google' },
        { name: 'github', label: 'GitHub', icon: 'github' },
      ]}
    />
  );
};
```

### **3. Password Reset Integration**
```typescript
import { ResetPasswordForm } from '@rocket.chat/web-ui-registration';

const ResetPasswordPage = () => {
  const handleResetPassword = async (email) => {
    try {
      const response = await fetch('/api/reset-password', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email }),
      });
      
      if (!response.ok) {
        throw new Error('Password reset failed');
      }
      
      return await response.json();
    } catch (error) {
      throw new Error(error.message);
    }
  };

  return (
    <ResetPasswordForm
      onResetPassword={handleResetPassword}
      onError={(error) => console.error('Reset error:', error)}
    />
  );
};
```

### **4. Guest Access Integration**
```typescript
import { GuestForm } from '@rocket.chat/web-ui-registration';

const GuestAccessPage = () => {
  const handleGuestAccess = async (guestData) => {
    try {
      const response = await fetch('/api/guest-access', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(guestData),
      });
      
      if (!response.ok) {
        throw new Error('Guest access failed');
      }
      
      const result = await response.json();
      localStorage.setItem('guestToken', result.token);
      return result;
    } catch (error) {
      throw new Error(error.message);
    }
  };

  return (
    <GuestForm
      onGuestAccess={handleGuestAccess}
      onError={(error) => console.error('Guest access error:', error)}
    />
  );
};
```

### **5. Registration Router Integration**
```typescript
import RegistrationPageRouter from '@rocket.chat/web-ui-registration';

const App = () => {
  return (
    <Router>
      <Routes>
        <Route path="/register" element={<RegistrationPageRouter />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/reset-password" element={<ResetPasswordPage />} />
        <Route path="/guest" element={<GuestAccessPage />} />
      </Routes>
    </Router>
  );
};
```

## 🔗 **Registration Integration Patterns**

### **1. Form Validation Integration**
```typescript
// Integrating form validation with custom rules
const useFormValidation = () => {
  const [errors, setErrors] = useState({});
  
  const validateField = useCallback((name, value, rules) => {
    const fieldErrors = [];
    
    if (rules.required && !value) {
      fieldErrors.push(`${name} is required`);
    }
    
    if (rules.email && value && !isValidEmail(value)) {
      fieldErrors.push('Invalid email format');
    }
    
    if (rules.minLength && value && value.length < rules.minLength) {
      fieldErrors.push(`${name} must be at least ${rules.minLength} characters`);
    }
    
    if (rules.pattern && value && !rules.pattern.test(value)) {
      fieldErrors.push(`${name} format is invalid`);
    }
    
    setErrors(prev => ({ ...prev, [name]: fieldErrors }));
    return fieldErrors.length === 0;
  }, []);
  
  return { errors, validateField };
};
```

### **2. Authentication State Management**
```typescript
// Integrating authentication state with React Context
const useAuthState = () => {
  const [user, setUser] = useState(null);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  
  const login = useCallback(async (credentials) => {
    setIsLoading(true);
    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials),
      });
      
      if (!response.ok) {
        throw new Error('Login failed');
      }
      
      const userData = await response.json();
      setUser(userData);
      setIsAuthenticated(true);
      localStorage.setItem('token', userData.token);
    } catch (error) {
      throw error;
    } finally {
      setIsLoading(false);
    }
  }, []);
  
  const logout = useCallback(() => {
    setUser(null);
    setIsAuthenticated(false);
    localStorage.removeItem('token');
  }, []);
  
  return { user, isAuthenticated, isLoading, login, logout };
};
```

### **3. Service Integration**
```typescript
// Integrating third-party authentication services
const useAuthServices = () => {
  const [services, setServices] = useState([]);
  
  const initializeServices = useCallback(async () => {
    try {
      const response = await fetch('/api/auth/services');
      const availableServices = await response.json();
      setServices(availableServices);
    } catch (error) {
      console.error('Failed to load auth services:', error);
    }
  }, []);
  
  const authenticateWithService = useCallback(async (serviceName) => {
    try {
      const response = await fetch(`/api/auth/${serviceName}`);
      const authUrl = await response.json();
      window.location.href = authUrl.url;
    } catch (error) {
      console.error(`Failed to authenticate with ${serviceName}:`, error);
    }
  }, []);
  
  return { services, initializeServices, authenticateWithService };
};
```

## 📁 **File Structure**

```
src/
├── components/            # Registration components
│   ├── LoginPoweredBy.tsx # Powered by branding
│   ├── LoginSwitchLanguageFooter.tsx # Language switcher
│   ├── LoginTerms.tsx    # Terms and conditions
│   └── RegisterTitle.tsx # Registration title
├── hooks/                # Custom hooks
├── template/             # Page templates
├── ResetPassword/        # Password reset components
├── LoginForm.tsx         # Login form component
├── RegisterForm.tsx      # Registration form component
├── RegisterFormDisabled.tsx # Disabled registration form
├── RegisterSecretPageRouter.tsx # Secret registration router
├── RegisterTemplate.tsx  # Registration template
├── RegistrationPageRouter.tsx # Registration page router
├── ResetPasswordForm.tsx # Password reset form
├── SecretRegisterForm.tsx # Secret registration form
├── SecretRegisterInvalidForm.tsx # Invalid secret form
├── CMSPage.tsx           # Content management page
├── EmailConfirmationForm.tsx # Email confirmation form
├── GuestForm.tsx         # Guest access form
├── LoginServices.tsx     # Login services component
├── LoginServicesButton.tsx # Login service button
└── index.ts              # Main package exports
```

## 🔄 **Component Lifecycle**

### **1. Form Initialization**
- Form state setup and validation rules
- Service integration and configuration
- Error handling setup
- Accessibility compliance

### **2. User Interaction**
- Form input handling and validation
- Real-time error feedback
- Service authentication flows
- State management and updates

### **3. Submission Process**
- Form data validation and sanitization
- API communication and error handling
- Success/error state management
- Navigation and redirection

### **4. Cleanup and Disposal**
- Form state cleanup
- Event listener cleanup
- Memory management
- Component unmounting

## 🎯 **Benefits for Rocket.Chat**

### **1. User Onboarding Excellence**
- Seamless user registration and authentication
- Consistent onboarding experience across all platforms
- Comprehensive form validation and error handling
- Multi-language support and accessibility

### **2. Development Efficiency**
- Reusable registration components reduce development time
- Type-safe APIs prevent runtime errors
- Comprehensive form validation system

### **3. Maintainability**
- Modular component architecture for easy updates
- Clear separation of concerns and responsibilities
- Comprehensive documentation and examples

### **4. Performance**
- Optimized form rendering and validation
- Efficient state management and updates
- Minimal bundle size with tree-shaking support

## 🔗 **Integration with Rocket.Chat Ecosystem**

### **1. Design System Integration**
- Seamless integration with Fuselage design system
- Consistent theming and styling patterns
- Icon system integration with @rocket.chat/icons

### **2. Form Integration**
- Integration with react-hook-form for form management
- Consistent validation patterns
- Error handling and user feedback

### **3. Internationalization**
- Integration with @rocket.chat/i18n for multi-language support
- Consistent translation patterns
- Locale-specific formatting

### **4. Performance Integration**
- Efficient form rendering
- State optimization and caching
- Memory management and cleanup

## 📦 **Package Dependencies**

### **Core Dependencies**
- **react**: React library for component development
- **react-dom**: React DOM rendering
- **react-hook-form**: Form handling and validation
- **react-i18next**: Internationalization
- **dompurify**: Content sanitization

### **UI Framework Dependencies**
- **@rocket.chat/fuselage**: Design system components
- **@rocket.chat/fuselage-hooks**: UI component hooks
- **@rocket.chat/ui-contexts**: Context providers
- **@rocket.chat/ui-client**: Client UI components

### **Development Dependencies**
- **@rocket.chat/core-typings**: Core type definitions
- **@rocket.chat/i18n**: Internationalization
- **@rocket.chat/rest-typings**: REST API types
- **@rocket.chat/tools**: Development tools

## 🚀 **Development Philosophy**

### **1. Form-First Architecture**
- Modular form design for reusability
- Clear separation of concerns and responsibilities
- Comprehensive validation interfaces

### **2. Type Safety**
- Full TypeScript support for all components
- Comprehensive type definitions and interfaces
- Compile-time error detection and prevention

### **3. User Experience**
- Intuitive and accessible form interfaces
- Real-time validation and feedback
- Comprehensive error handling

### **4. Performance Optimization**
- Efficient form rendering and validation
- Minimal re-renders with proper memoization
- Optimized bundle size with tree-shaking

### **5. Accessibility Excellence**
- ARIA compliance for screen readers
- Keyboard navigation support
- Focus management and visual indicators

The `web-ui-registration` package serves as the foundation for all user registration and authentication functionality in Rocket.Chat, providing a comprehensive set of reusable, type-safe, and accessible registration components that enable rapid development of user onboarding experiences with secure authentication capabilities. 