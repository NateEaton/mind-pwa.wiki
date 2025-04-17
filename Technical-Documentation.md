## Architecture Overview

The MIND Diet Tracker is built using a modular JavaScript architecture that separates concerns into distinct components:

### Core Modules

- **Data Service**: Handles data persistence and retrieval
- **State Manager**: Manages application state and updates
- **UI Renderer**: Handles DOM updates and UI rendering
- **Event Handlers**: Processes user interactions
- **App Utils**: Provides utility functions across the application

### Data Flow

1. User interacts with the UI
2. Event handlers capture interactions and dispatch actions
3. State manager processes actions and updates state
4. UI renderer receives state changes and updates the DOM
5. Data service persists changes to local storage

## Data Storage

The application uses two primary storage mechanisms:

### LocalStorage

- Stores current state information:
  - Current day date
  - Current week start date
  - Daily counters
  - Weekly counters
- Fast access and simple key-value storage
- Limited to approximately 5MB

### IndexedDB

- Stores historical data:
  - Archives of past weeks
  - Week start/end dates
  - Food group totals
  - Target information
- Provides more robust storage for larger datasets
- Supports complex queries and indexing

## PWA Implementation

The application implements Progressive Web App features for an enhanced user experience:

### Service Worker

The service worker manages caching and offline access:
```javascript
// Key files cached for offline use
const urlsToCache = [
  "/",
  "/index.html",
  "/style.css",
  "/app.js",
  "/db.js",
  "/manifest.json",
  // Icons and other assets
];
```

### Web App Manifest

The manifest.json file defines the app's appearance when installed:
```json
{
  "name": "MIND Diet Tracker",
  "short_name": "MIND Tracker",
  "description": "Track your adherence to the MIND Diet principles.",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#4CAF50",
  "icons": [...]
}
```
