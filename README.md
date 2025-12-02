# Quasar Demo (quasar-demo-app)

A cross-platform Quasar demo app with Vue.js. This project supports building for multiple platforms including Web (SPA/PWA/SSR), Mobile (iOS/Android via Capacitor or Cordova), Desktop (Electron), and Browser Extensions.

## Features

- **Vue.js 3** with Composition API
- **Quasar Framework v2** with Material Design components
- **Vite** for fast development and building
- **ESLint + Prettier** for code quality and formatting
- **Pinia** for state management
- **SCSS** support for styling

## Cross-Platform Support

This app can be built for:
- **Web SPA** - Single Page Application
- **Web PWA** - Progressive Web App
- **Web SSR** - Server-Side Rendering
- **Mobile** - iOS/Android via Capacitor or Cordova
- **Desktop** - Windows/macOS/Linux via Electron
- **Browser Extension** - Chrome/Firefox extensions

## Install the dependencies

```bash
npm install
```

## Development

### Start the app in development mode (hot-code reloading, error reporting, etc.)

```bash
npx quasar dev
```

### Lint the files

```bash
npm run lint
```

### Format the files

```bash
npm run format
```

## Building for Production

### Build for Web (SPA)

```bash
npx quasar build
```

### Build for Mobile (Capacitor)

```bash
# Add Capacitor mode first
npx quasar mode add capacitor

# Build for Android
npx quasar build -m capacitor -T android

# Build for iOS
npx quasar build -m capacitor -T ios
```

### Build for Desktop (Electron)

```bash
# Add Electron mode first
npx quasar mode add electron

# Build for desktop
npx quasar build -m electron
```

### Build for PWA

```bash
# Add PWA mode first
npx quasar mode add pwa

# Build PWA
npx quasar build -m pwa
```

## Customize the configuration

See [Configuring quasar.config.js](https://v2.quasar.dev/quasar-cli-vite/quasar-config-js).

## Documentation

- [Quasar Framework](https://quasar.dev)
- [Vue.js](https://vuejs.org)
- [Capacitor](https://capacitorjs.com) - for mobile apps
- [Electron](https://electronjs.org) - for desktop apps
