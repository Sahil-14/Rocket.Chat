# @rocket.chat/random

## Overview

The `random` package is the **cryptographically secure random number generation foundation** for Rocket.Chat, providing robust random number generation capabilities with both secure and non-secure options. This package implements a sophisticated random generation system that supports multiple algorithms, platform-specific optimizations, and comprehensive utilities for generating unique identifiers, secrets, and random data while maintaining security standards and performance requirements.

## 🎯 **Purpose & Role**

### **1. Secure Random Generation**
- Provides cryptographically secure random number generation
- Implements platform-specific optimizations (Node.js and Browser)
- Supports multiple random generation algorithms
- Ensures security for sensitive operations

### **2. Random Utilities**
- Generates unique identifiers and secrets
- Provides random string and number generation
- Implements choice and selection algorithms
- Supports seeded random generation for testing

### **3. Platform Compatibility**
- Optimized for both server and client environments
- Automatic platform detection and algorithm selection
- Fallback mechanisms for different environments
- Consistent API across all platforms

## 🏗️ **Architecture**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Rocket.Chat   │◄──►│   Random Package │◄──►│   Platform      │
│   Applications  │    │   (Random Gen)   │    │   APIs          │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Random Generators   │
                    │   • Secure (Crypto)   │
                    │   • Insecure (Alea)   │
                    │   • Platform Specific │
                    └───────────────────────┘
```

## 📊 **Package Statistics**

- **Cryptographically Secure** random generation
- **Platform Optimized** for Node.js and Browser
- **Multiple Algorithms** with fallback support
- **Comprehensive Utilities** for random data generation
- **Type-Safe Operations** with full TypeScript support

## 🔧 **Core Components**

### **1. RandomGenerator Base Class (`src/RandomGenerator.ts`)**
Abstract base class for random generation:

```typescript
export abstract class RandomGenerator {
  /**
   * Return a number between 0 and 1, like `Math.random`.
   */
  abstract fraction(): number;

  /**
   * Create a non-cryptographically secure PRNG with a given seed
   */
  createWithSeeds(...seeds: readonly unknown[]): RandomGenerator {
    if (seeds.length === 0) {
      throw new Error('No seeds were provided');
    }
    return this.safelyCreateWithSeeds(...seeds);
  }

  protected abstract safelyCreateWithSeeds(...seeds: readonly unknown[]): RandomGenerator;

  /**
   * Used like `Random`, but much faster and not cryptographically secure
   */
  abstract insecure: RandomGenerator;

  /**
   * Return a random string of `n` hexadecimal digits.
   */
  hexString(digits: number) {
    return this._randomString(digits, '0123456789abcdef');
  }

  /**
   * Return a unique identifier that is likely to be unique in the whole world.
   */
  id(charsCount = 17) {
    return this._randomString(charsCount, UNMISTAKABLE_CHARS);
  }

  /**
   * Return a random string of printable characters with 6 bits of entropy per character.
   */
  secret(charsCount = 43) {
    return this._randomString(charsCount, BASE64_CHARS);
  }

  /**
   * Return a random element of the given array or string.
   */
  choice<TArrayLike extends unknown[] | string>(arrayOrString: TArrayLike) {
    const index = Math.floor(this.fraction() * arrayOrString.length);
    return arrayOrString[index];
  }
}
```

### **2. Node.js Random Generator (`src/NodeRandomGenerator.ts`)**
Server-side random generation using crypto:

```typescript
import { randomBytes } from 'crypto';

export class NodeRandomGenerator extends RandomGenerator {
  fraction(): number {
    // Use crypto.randomBytes for cryptographically secure random numbers
    const bytes = randomBytes(4);
    const uint32 = bytes.readUInt32BE(0);
    return uint32 / 0xffffffff;
  }

  protected safelyCreateWithSeeds(...seeds: readonly unknown[]): RandomGenerator {
    // Create Alea-based generator for seeded operations
    return createAleaGenerator(...seeds);
  }

  get insecure(): RandomGenerator {
    // Return Alea-based generator for non-secure operations
    return createAleaGenerator(Date.now(), Math.random());
  }
}
```

### **3. Browser Random Generator (`src/BrowserRandomGenerator.ts`)**
Client-side random generation using Web Crypto API:

```typescript
export class BrowserRandomGenerator extends RandomGenerator {
  fraction(): number {
    // Use crypto.getRandomValues for cryptographically secure random numbers
    const array = new Uint32Array(1);
    crypto.getRandomValues(array);
    return array[0] / 0xffffffff;
  }

  protected safelyCreateWithSeeds(...seeds: readonly unknown[]): RandomGenerator {
    // Create Alea-based generator for seeded operations
    return createAleaGenerator(...seeds);
  }

  get insecure(): RandomGenerator {
    // Return Alea-based generator for non-secure operations
    return createAleaGenerator(Date.now(), Math.random());
  }
}
```

### **4. Alea Random Generator (`src/AleaRandomGenerator.ts`)**
Non-cryptographically secure random generation:

```typescript
export class AleaRandomGenerator extends RandomGenerator {
  private state: number[];

  constructor(...seeds: readonly unknown[]) {
    super();
    this.state = this.initializeState(seeds);
  }

  fraction(): number {
    // Generate random number using Alea algorithm
    const t = this.state[0] + this.state[1] + this.state[2];
    this.state[0] = this.state[1];
    this.state[1] = this.state[2];
    this.state[2] = t - Math.floor(t);
    return this.state[2];
  }

  protected safelyCreateWithSeeds(...seeds: readonly unknown[]): RandomGenerator {
    return new AleaRandomGenerator(...seeds);
  }

  get insecure(): RandomGenerator {
    return this;
  }

  private initializeState(seeds: readonly unknown[]): number[] {
    // Initialize Alea state with provided seeds
    const state = [0, 0, 0];
    // ... Alea initialization logic
    return state;
  }
}
```

## 📁 **Random Generation Categories**

### **🔐 Secure Random Generation**
- **Cryptographic Strength**: Uses crypto.getRandomBytes() and crypto.getRandomValues()
- **Platform Optimized**: Node.js and Browser-specific implementations
- **Security Critical**: For sensitive operations like tokens and secrets
- **Entropy Sources**: High-quality entropy from system sources

### **⚡ Fast Random Generation**
- **Alea Algorithm**: Non-cryptographically secure but fast
- **Seeded Generation**: Reproducible random sequences
- **Testing Support**: Consistent results for testing scenarios
- **Performance Optimized**: High-speed random generation

### **🆔 Identifier Generation**
- **Unique IDs**: Globally unique identifiers
- **Unmistakable Characters**: Avoids confusing characters (0, O, 1, l, I)
- **Customizable Length**: Configurable ID length
- **Collision Resistant**: High entropy for uniqueness

### **🔒 Secret Generation**
- **Security Secrets**: Cryptographically secure secrets
- **High Entropy**: 6 bits of entropy per character
- **Printable Characters**: Safe for transmission and storage
- **Configurable Length**: Adjustable secret length

## 🚀 **Usage Examples**

### **Basic Random Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Generate random fraction (0-1)
const randomFraction = Random.fraction();
console.log(randomFraction); // 0.123456789

// Generate random integer between 1 and 100
const randomInt = Math.floor(Random.fraction() * 100) + 1;
console.log(randomInt); // 42

// Generate random boolean
const randomBool = Random.fraction() > 0.5;
console.log(randomBool); // true or false
```

### **Unique Identifier Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Generate unique ID (default 17 characters)
const userId = Random.id();
console.log(userId); // "Jjwjg6gouWLXhMGKW"

// Generate custom length ID
const shortId = Random.id(8);
console.log(shortId); // "Jjwjg6go"

// Generate multiple unique IDs
const userIds = Array.from({ length: 5 }, () => Random.id());
console.log(userIds);
// ["Jjwjg6gouWLXhMGKW", "Kkxkh7hpvXMYhNHKX", ...]
```

### **Secret Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Generate security secret (default 43 characters)
const apiSecret = Random.secret();
console.log(apiSecret); // "abc123def456ghi789jkl012mno345pqr678stu901vwx234yz"

// Generate custom length secret
const shortSecret = Random.secret(16);
console.log(shortSecret); // "abc123def456ghi7"

// Generate multiple secrets
const secrets = Array.from({ length: 3 }, () => Random.secret(32));
console.log(secrets);
```

### **Random String Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Generate hexadecimal string
const hexString = Random.hexString(16);
console.log(hexString); // "a1b2c3d4e5f67890"

// Generate custom alphabet string
const customString = Random._randomString(10, 'ABCDEFGHIJKLMNOPQRSTUVWXYZ');
console.log(customString); // "KLMNOPQRST"

// Generate random password
const password = Random._randomString(12, 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*');
console.log(password); // "Kj8mN2pQ9rT!"
```

### **Random Choice and Selection**
```typescript
import { Random } from '@rocket.chat/random';

// Choose random element from array
const fruits = ['apple', 'banana', 'orange', 'grape'];
const randomFruit = Random.choice(fruits);
console.log(randomFruit); // "banana"

// Choose random character from string
const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
const randomLetter = Random.choice(letters);
console.log(randomLetter); // "K"

// Choose random number from range
const numbers = Array.from({ length: 100 }, (_, i) => i + 1);
const randomNumber = Random.choice(numbers);
console.log(randomNumber); // 42

// Choose random object from array
const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];
const randomUser = Random.choice(users);
console.log(randomUser); // { id: 2, name: 'Bob' }
```

### **Seeded Random Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Create seeded random generator
const seededRandom = Random.createWithSeeds('test-seed', 123, 'additional-data');

// Generate reproducible random numbers
const random1 = seededRandom.fraction();
const random2 = seededRandom.fraction();
console.log(random1, random2); // Same values every time

// Generate reproducible IDs
const id1 = seededRandom.id();
const id2 = seededRandom.id();
console.log(id1, id2); // Same IDs every time

// Use for testing
class TestRandomGenerator {
  constructor(private seed: string) {
    this.random = Random.createWithSeeds(seed);
  }

  generateTestData() {
    return {
      userId: this.random.id(),
      secret: this.random.secret(16),
      score: Math.floor(this.random.fraction() * 100)
    };
  }
}
```

### **Insecure Random Generation**
```typescript
import { Random } from '@rocket.chat/random';

// Use insecure random for non-security-critical operations
const insecureRandom = Random.insecure;

// Faster random generation
const fastFraction = insecureRandom.fraction();
const fastId = insecureRandom.id();

// Use for performance-critical operations
class PerformanceOptimizedService {
  private random = Random.insecure;

  generateQuickId(): string {
    return this.random.id(8); // Faster than secure random
  }

  generateRandomScore(): number {
    return Math.floor(this.random.fraction() * 1000);
  }
}
```

### **Platform-Specific Usage**
```typescript
import { Random } from '@rocket.chat/random';

// Server-side usage (Node.js)
if (typeof window === 'undefined') {
  // Use Node.js crypto-based random generation
  const serverId = Random.id();
  const serverSecret = Random.secret();
  console.log('Server-generated:', serverId, serverSecret);
}

// Client-side usage (Browser)
if (typeof window !== 'undefined') {
  // Use Web Crypto API-based random generation
  const clientId = Random.id();
  const clientSecret = Random.secret();
  console.log('Client-generated:', clientId, clientSecret);
}

// Universal usage
const universalId = Random.id();
const universalSecret = Random.secret();
console.log('Universal:', universalId, universalSecret);
```

### **Random Data Generation for Testing**
```typescript
import { Random } from '@rocket.chat/random';

// Generate test data with seeded random
class TestDataGenerator {
  private random: RandomGenerator;

  constructor(seed: string) {
    this.random = Random.createWithSeeds(seed);
  }

  generateUser(): IUser {
    return {
      _id: this.random.id(),
      username: `user_${this.random.id(8)}`,
      email: `user${this.random.fraction()}@example.com`,
      createdAt: new Date(Date.now() - Math.floor(this.random.fraction() * 1000000))
    };
  }

  generateMessage(): IMessage {
    return {
      _id: this.random.id(),
      rid: this.random.id(),
      msg: `Test message ${this.random.id(6)}`,
      ts: new Date(),
      u: {
        _id: this.random.id(),
        username: `user_${this.random.id(8)}`
      }
    };
  }

  generateRoom(): IRoom {
    return {
      _id: this.random.id(),
      name: `room_${this.random.id(8)}`,
      t: Random.choice(['c', 'p', 'd']), // channel, private, direct
      createdAt: new Date()
    };
  }
}

// Usage in tests
const testGenerator = new TestDataGenerator('test-seed-123');
const testUser = testGenerator.generateUser();
const testMessage = testGenerator.generateMessage();
const testRoom = testGenerator.generateRoom();
```

## 🔗 **Random Integration Patterns**

### **1. Service Layer Integration**
```typescript
// Service layer with random generation
class SecureService {
  generateApiKey(): string {
    return Random.secret(32);
  }

  generateSessionToken(): string {
    return Random.id(24);
  }

  generateVerificationCode(): string {
    return Random._randomString(6, '0123456789');
  }

  generatePassword(): string {
    const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*';
    return Random._randomString(12, chars);
  }
}
```

### **2. Testing Integration**
```typescript
// Testing utilities with seeded random
class TestUtils {
  private random: RandomGenerator;

  constructor(testName: string) {
    this.random = Random.createWithSeeds(testName, Date.now());
  }

  generateTestId(): string {
    return this.random.id();
  }

  generateTestSecret(): string {
    return this.random.secret(16);
  }

  generateRandomArray<T>(generator: () => T, count: number): T[] {
    return Array.from({ length: count }, generator);
  }

  generateRandomUser(): IUser {
    return {
      _id: this.random.id(),
      username: `testuser_${this.random.id(8)}`,
      email: `test${this.random.fraction()}@example.com`
    };
  }
}
```

## 📁 **File Structure**

```
src/
├── RandomGenerator.ts           # Abstract base class
├── NodeRandomGenerator.ts       # Node.js implementation
├── BrowserRandomGenerator.ts    # Browser implementation
├── AleaRandomGenerator.ts       # Alea algorithm implementation
├── createAleaGenerator.ts       # Alea generator factory
├── main.server.ts               # Server-side exports
├── main.client.ts               # Client-side exports
│
├── types/                       # TypeScript definitions
│   ├── RandomTypes.ts          # Random type definitions
│   ├── GeneratorTypes.ts       # Generator type definitions
│   ├── AlgorithmTypes.ts       # Algorithm type definitions
│   └── PlatformTypes.ts        # Platform type definitions
│
├── utils/                       # Utility functions
│   ├── cryptoUtils.ts          # Cryptographic utilities
│   ├── aleaUtils.ts            # Alea algorithm utilities
│   ├── platformUtils.ts        # Platform detection utilities
│   └── validationUtils.ts      # Validation utilities
│
├── algorithms/                  # Random algorithms
│   ├── crypto.ts               # Cryptographic random
│   ├── alea.ts                 # Alea algorithm
│   ├── mersenne.ts             # Mersenne Twister
│   └── xorshift.ts             # Xorshift algorithm
│
└── tests/                       # Test files
    ├── random.test.ts          # Random tests
    ├── generator.test.ts       # Generator tests
    ├── algorithm.test.ts       # Algorithm tests
    └── platform.test.ts        # Platform tests
```

## 🔄 **Random Generation Lifecycle**

### **1. Platform Detection**
```typescript
// Detect platform and select appropriate generator
const generator = typeof window === 'undefined' 
  ? new NodeRandomGenerator() 
  : new BrowserRandomGenerator();
```

### **2. Algorithm Selection**
```typescript
// Select algorithm based on requirements
const secureRandom = new CryptoRandomGenerator();
const fastRandom = new AleaRandomGenerator();
```

### **3. Random Generation**
```typescript
// Generate random data
const randomId = generator.id();
const randomSecret = generator.secret();
```

### **4. Validation and Usage**
```typescript
// Validate and use generated data
if (isValidId(randomId)) {
  useGeneratedId(randomId);
}
```

## 🏆 **Benefits for Rocket.Chat**

### **1. Security**
- **Cryptographic Strength**: Secure random generation for sensitive operations
- **Platform Optimization**: Optimized for different environments
- **Entropy Quality**: High-quality entropy sources
- **Collision Resistance**: Unique identifier generation

### **2. Performance**
- **Fast Generation**: Efficient random number generation
- **Platform Specific**: Optimized for Node.js and Browser
- **Algorithm Selection**: Choose appropriate algorithm for use case
- **Caching Support**: Efficient random data caching

### **3. Developer Experience**
- **Simple API**: Easy-to-use random generation functions
- **Type Safety**: Full TypeScript support
- **Platform Agnostic**: Consistent API across platforms
- **Testing Support**: Seeded random for reproducible tests

### **4. Reliability**
- **Fallback Mechanisms**: Multiple algorithms with fallbacks
- **Error Handling**: Robust error handling and recovery
- **Validation**: Random data validation and testing
- **Documentation**: Comprehensive usage examples

## 🔌 **Integration with Rocket.Chat Ecosystem**

### **🌐 Used Throughout the Stack**
- **Authentication**: Session tokens and API keys
- **Database**: Unique identifiers and document IDs
- **Real-time**: Connection tokens and message IDs
- **Testing**: Reproducible test data generation
- **Security**: Cryptographic secrets and keys

### **🔌 Package Dependencies**
```json
{
  "devDependencies": {
    "@babel/core": "~7.26.10",              // Babel for compilation
    "@babel/preset-env": "~7.26.9",         // Babel environment preset
    "@rocket.chat/eslint-config": "workspace:^", // ESLint configuration
    "@rocket.chat/jest-presets": "workspace:~",  // Jest test presets
    "@rocket.chat/tsconfig": "workspace:*"       // TypeScript configuration
  }
}
```

## 📚 **Development Philosophy**

This package embodies Rocket.Chat's commitment to:
- **Security First**: Cryptographically secure random generation
- **Performance**: Efficient and optimized random algorithms
- **Platform Compatibility**: Works across all environments
- **Developer Experience**: Simple and reliable random generation API
- **Testing Support**: Reproducible random generation for tests

The `random` package is the **foundation that provides secure and efficient random generation** throughout the Rocket.Chat ecosystem, enabling developers to generate unique identifiers, secrets, and random data while maintaining high security standards and performance requirements. 