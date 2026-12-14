# bwell SDK Examples

This repository contains example applications demonstrating the capabilities and usage of the b.well SDK across multiple platforms and languages. These examples serve as practical guides for developers looking to integrate b.well services into their own applications.

## Available Examples

### 📱 [Android/Kotlin Example](./bwell-kotlin-android/)
A native Android application built with Kotlin that demonstrates b.well SDK integration using Android best practices.

**Dependencies:**
- [`com.bwell:bwell-sdk-kotlin`](https://artifacts.icanbwell.com/repository/bwell-public/) from b.well's Maven repository

**Features:**
- Native Android UI with Jetpack Compose
- Authentication flow
- Health data retrieval
- Firebase messaging integration

### 🌐 [TypeScript/React Web Example](./bwell-typescript-react/)
A modern web application built with React, Redux Toolkit, and Vite that showcases b.well SDK usage in web browsers.

**Dependencies:**
- [`@icanbwell/bwell-sdk-ts`](https://www.npmjs.com/package/@icanbwell/bwell-sdk-ts) from NPM

**Features:**
- Material-UI components
- Redux state management
- Health data visualization with data grids
- Playwright E2E testing

### 🌐 [TypeScript/React Web Example (v2)](./bwell-typescript-react-v2/)
A branded reference app for the b.well TypeScript SDK that walks the full member journey: login (Descope, external IdP token, or b.well tokens), terms of service, connecting records (CLEAR or provider search), viewing health data, chat, and settings. It sits alongside the original example above, which is unchanged.

**Dependencies:**
- [`@icanbwell/bwell-sdk-ts`](https://www.npmjs.com/package/@icanbwell/bwell-sdk-ts) from NPM

**Features:**
- Material-UI components
- Descope, external IdP token, and b.well token sign-in
- CLEAR identity verification and provider search for connecting records
- Health data views and chat with the b.well health assistant

### 🍎 [Swift/iOS Example](./bwell-swift-ios/)
A native iOS application built with SwiftUI that demonstrates b.well SDK integration using modern Swift patterns.

**Dependencies:**
- [`BWellSDK`](https://github.com/icanbwell/bwell-sdk-swift-package) Swift Package

**Features:**
- Native SwiftUI with TabView navigation
- All 65 SDK methods exercised across 9 managers
- SwiftUI Charts for vitals and labs
- Protocol-oriented dependency injection
- Auto-login from .env for debug builds

### 📲 [React Native/Expo Example](./bwell-react-native/)
A cross-platform mobile application built with React Native and Expo that demonstrates b.well SDK integration for iOS and Android.

**Dependencies:**
- [`@icanbwell/bwell-sdk-ts`](https://www.npmjs.com/package/@icanbwell/bwell-sdk-ts) from NPM

**Features:**
- Cross-platform mobile app
- Expo development workflow
- Health summary display
- Allergy intolerances viewer

## SDK Package Information

### External Package Links

- **Android/Kotlin SDK**: Available from [b.well's Maven Repository](https://artifacts.icanbwell.com/repository/bwell-public/)
  - Package: `com.bwell:bwell-sdk-kotlin`
  - Repository URL: `https://artifacts.icanbwell.com/repository/bwell-public/`

- **TypeScript SDK**: Available from [NPM](https://www.npmjs.com/package/@icanbwell/bwell-sdk-ts)
  - Package: `@icanbwell/bwell-sdk-ts`
  - Works with React, React Native, Node.js, and other TypeScript/JavaScript environments

## Getting Started

Choose the example that matches your development environment:

1. **For Android development**: Navigate to [`./bwell-kotlin-android/`](./bwell-kotlin-android/) and follow the Android-specific setup instructions.

2. **For web development**: Navigate to [`./bwell-typescript-react/`](./bwell-typescript-react/) (original) or [`./bwell-typescript-react-v2/`](./bwell-typescript-react-v2/) (member-journey sample) and follow the React web app setup instructions.

3. **For mobile app development**: Navigate to [`./bwell-react-native/`](./bwell-react-native/) and follow the React Native/Expo setup instructions.

Each example includes its own detailed README with specific setup instructions, prerequisites, and usage guidelines.

## Common Requirements

All examples require:
- Valid b.well API credentials
- Authentication tokens (JWT)
- Network connectivity for API calls

Refer to each individual example's README for platform-specific setup instructions.

## Contributing: keep lockfiles on public npmjs

Clients must be able to install the examples without b.well credentials, so
every committed `package-lock.json` must resolve packages from
`https://registry.npmjs.org/`. If you install through a private npm mirror,
adding or updating a package writes the mirror's URLs into the lockfile; make
dependency changes with your `.npmrc` moved aside. `.npmrc` is gitignored;
don't commit it.

CI enforces this for `package-lock.json` and `npm-shrinkwrap.json`. It also
rejects `package.json` dependencies that don't come from the registry (`file:`,
`link:`, git or `github:` specs, tarball URLs, and local
[yalc](https://github.com/wclr/yalc) SDK builds), and any committed `.npmrc`.
Run the same check locally from the repo root:

```bash
.github/scripts/check-public-npm-registry.sh
```

If you change the check, run its fixture tests too:

```bash
.github/scripts/test-check-public-npm-registry.sh
```
