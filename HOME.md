Welcome to the MIND Diet Tracker Wiki! This wiki provides detailed documentation for the MIND Diet Tracker Progressive Web App.

## Quick Navigation
- [About the MIND Diet](About-the-MIND-Diet)
- [User Guide](User-Guide)
- [Features](Features)
- [Technical Documentation](Technical-Documentation)
- [Development](Development)

The MIND Diet Tracker is a Progressive Web App designed to help users track their daily and weekly adherence to the principles of the MIND Diet. This wiki contains comprehensive documentation about the app, its features, and how to use it effectively.

---

# Features

## Color Coding System

The MIND Diet Tracker uses a consistent color coding system to help you quickly assess your progress:

### For Positive Target Foods (foods to consume)

| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Target met or exceeded |
| White | White background | In progress, not yet met target |
| Red | Red background with red left border | Weekly period over, target not met |

### For Limited Foods (foods to restrict)

| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Below limit (good) |
| Yellow | Yellow background with yellow left border | Approaching limit (caution) |
| Red | Red background with red left border | Exceeded limit (warning) |

The app assigns colors based on your progress toward targets:
- Positive foods turn green when you meet their minimum target
- Limited foods stay green while below limit, turn yellow when approaching limit (>75%), and red when exceeding limit

## Automatic Resets and Archiving

### Daily Reset

The app automatically resets daily counters at midnight local time:
- Daily food counts return to zero
- Previous day's data gets added to weekly totals
- No action required from the user

### Weekly Archiving

At the end of each week (Sunday by default):
- Weekly data is automatically archived
- A new week begins with zeroed counters
- Previous week becomes accessible in History view

### Data Persistence

All data is stored locally on your device:
- Daily and weekly state in localStorage
- Historical data in IndexedDB
- No account or cloud storage required

## Offline Functionality

As a Progressive Web App (PWA), the MIND Diet Tracker works without an internet connection:

- After first visit, app is cached locally
- All features remain available offline
- Data syncs automatically when connection resumes
- No differences in functionality between online and offline use

---

# Technical Documentation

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

---

# Development

## Local Setup

*[Stub - To be expanded with detailed setup instructions]*

Basic steps:
1. Clone the repository
2. Set up pre-commit hooks if needed
3. Generate version.json
4. Open index.html or use a local server

## Project Structure

*[Stub - To be expanded with detailed file/folder organization]*

High-level overview:
- HTML/CSS/JS core files
- Module organization
- Asset management

## Contribution Guidelines

*[Stub - To be expanded with detailed contribution process]*

Basic workflow:
1. Fork the repository
2. Create a feature branch
3. Make changes
4. Submit a pull request

## Debugging and Testing

*[Stub - To be expanded with debugging tools and testing procedures]*

