## Overview of Technology

This document provides technical details about the MIND Diet Tracker PWA for developers who want to understand, modify, or extend the application.

## Architecture Overview

The application follows a modular architecture with these key components:

```
MIND Diet Tracker
├── Core Modules
│   ├── app.js - Main application entry point and controller
│   ├── dataService.js - Data handling (localStorage and IndexedDB)
│   ├── stateManager.js - Centralized state management
│   ├── uiRenderer.js - UI rendering based on application state
│   ├── appUtils.js - Utility functions
│   └── cloudSync.js - Cloud synchronization functionality
├── Cloud Provider Implementations
│   ├── cloudProviders/googleDriveProvider.js - Google Drive implementation
│   └── cloudProviders/dropboxProvider.js - Dropbox implementation
├── Web Components
│   ├── index.html - Main application HTML
│   └── style.css - Application styling
└── PWA Components
    ├── serviceWorker.js - Offline functionality
    ├── manifest.json - PWA installation configuration
    └── version.json - Application version information
```

## State Management

The application uses a publisher/subscriber pattern for state management:

- **State storage** - Current state held in memory with persistence to localStorage
- **Actions** - State modifications occur through defined action types
- **Subscribers** - UI components subscribe to state changes

```javascript
// Example of state structure
{
  currentDayDate: "2025-04-29",            // Current tracking day (YYYY-MM-DD)
  currentWeekStartDate: "2025-04-27",      // Current week start (YYYY-MM-DD)
  dailyCounts: { "whole_grains": 2, ... }, // Daily food group counts
  weeklyCounts: { "whole_grains": 5, ... },// Weekly accumulated counts
  history: [...],                          // Array of past week objects
  currentHistoryIndex: 0,                  // Currently viewed history week
  foodGroups: [...],                       // Food group configuration
  metadata: {                              // Metadata for sync and state management
    currentWeekDirty: false,
    historyDirty: false,
    lastModified: 1619712000000
  }
}
```

### Action Types

The state manager recognizes these primary action types:

- `INITIALIZE_STATE` - Set initial state values
- `UPDATE_DAILY_COUNT` - Modify a daily food count
- `UPDATE_WEEKLY_COUNT` - Modify a weekly food count
- `RESET_DAILY_COUNTS` - Zero out all daily counts
- `RESET_WEEKLY_COUNTS` - Zero out all weekly counts
- `SET_CURRENT_DAY` - Update the current day
- `SET_CURRENT_WEEK` - Update the current week
- `SET_HISTORY` - Update the history array
- `UPDATE_METADATA` - Update state metadata (used for sync)

## Data Storage

The application uses a combination of storage mechanisms:

### localStorage

Used for current state data:

- Current day date and week start date
- Daily and weekly food counts
- Metadata flags and timestamps

### IndexedDB

Used for storing:

- Historical week data (completed weeks)
- User preferences
- Synchronization logs

Database Structure:

```
IndexedDB (MindDietTrackerDB)
├── weeklyHistory
│   ├── Key: weekStartDate (YYYY-MM-DD)
│   └── Value: {weekStartDate, weekEndDate, totals, targets, metadata}
├── userPreferences
│   ├── Key: preferenceId
│   └── Value: {id, value, metadata}
└── syncLog
    ├── Key: autoIncrement
    └── Value: {timestamp, recordType, operation, recordId, data}
```

## Cloud Synchronization

The cloud sync system uses a provider-agnostic architecture with provider-specific implementations:

### CloudSyncManager

Central manager class that coordinates sync operations:

- Manages provider initialization and authentication
- Determines what data needs synchronization
- Handles conflict resolution
- Manages network constraints

### Provider Interface

Common interface implemented by all cloud providers:

- `initialize()` - Set up the provider
- `authenticate()` - Authenticate with the provider
- `checkAuth()` - Check if authentication is valid
- `findOrCreateFile(filename)` - Find or create a file in the cloud
- `downloadFile(fileId)` - Download file content
- `uploadFile(fileId, content)` - Upload file content
- `getFileMetadata(fileId)` - Get file metadata (revision info)

### Sync Process

1. **Authentication** - Verify credentials with the provider
2. **Determine Changes** - Check dirty flags in metadata
3. **Current Week Sync**:
   - Download remote data if it exists
   - Merge with local data using conflict resolution rules
   - Upload merged data to the cloud
4. **History Sync**:
   - Sync the history index first
   - Determine which weeks need syncing
   - Sync each week individually (download or upload)

### Conflict Resolution Strategy

When conflicts occur between local and remote data:

- **Food counts**: Higher value wins
- **Timestamps**: Most recent change wins
- **Week transitions**: Resets take precedence over non-resets

## Date Handling

Date management is critical for proper tracking:

### Day Changes

The `checkDateAndReset()` function in stateManager.js:

1. Compares current day date with system date
2. If different, resets daily counts
3. Updates metadata with reset information

### Week Changes

When a new week begins:

1. Archive current week data to history
2. Reset both daily and weekly counts
3. Update current week start date

### Absence Handling

The app handles multi-day and multi-week absences:

1. Detect gap between last used date and current date
2. For multi-week gaps, archive only the completed week
3. Reset to current date without creating empty weeks

## Progressive Web App Features

### Service Worker

The service worker (serviceWorker.js) provides offline capabilities:

- Caches application assets for offline use
- Intercepts fetch requests to serve cached content
- Handles cache versioning for updates

### Web App Manifest

The manifest.json file defines:

- App name and description
- Icons for different device sizes
- Display mode (standalone)
- Theme and background colors
- Start URL and scope

## Extending the Application

### Adding New Food Groups

To add a new food group, extend the `foodGroups` array in `app.js`:

```javascript
{
  id: "new_food_group",          // Unique identifier
  name: "New Food Group",        // Display name
  frequency: "day",              // "day" or "week"
  target: 3,                     // Target number of servings
  unit: "servings",              // Unit label
  type: "positive",              // "positive" or "limit"
  description: "Serving info..." // Serving size information
}
```

### Adding New Cloud Providers

To add a new cloud provider:

1. Create a new provider implementation in `cloudProviders/`:

   ```javascript
   // Example: oneDriveProvider.js
   class OneDriveProvider {
     async initialize() {
       /* ... */
     }
     async authenticate() {
       /* ... */
     }
     // Implement other required methods
   }
   export default OneDriveProvider;
   ```

2. Update CloudSyncManager to support the new provider:

   ```javascript
   // In cloudSync.js
   import OneDriveProvider from "./cloudProviders/oneDriveProvider.js";

   // In initialize method
   if (providerName === "onedrive") {
     this.provider = new OneDriveProvider();
   }
   ```

3. Add UI elements to select the new provider in Settings


## Developer Utilities

The application includes several tools for testing date transitions and inspecting sync state during development.

### Developer Mode

Enabling Developer Mode unlocks a set of tools in the About dialog:

- **Test Date Override**: Simulate any calendar date (for daily/weekly reset logic)
- **Cloud File Tools**:
  - List files synced to the cloud
  - Delete files remotely for clean-state testing
- **Debug Info**: Display current test date, sync status, and local/remote file IDs

Developer Mode can be toggled manually by setting:

```javascript
localStorage.setItem('devMode', true);
```

Or via an in-app toggle in the About dialog (if implemented).

### Date Override Logic

When a test date is set:
- It replaces `new Date()` in logic for state updates
- It does **not** override browser/system date globally—only within app logic
- Triggers normal daily/weekly reset handling

This ensures predictable and repeatable testing scenarios.


## Performance Considerations

The application is optimized for:

- **Minimal DOM updates** - UI changes are batched
- **Efficient data structure** - Flat objects for state
- **Background processing** - Sync operations run asynchronously
- **Lazy loading** - History data loaded on demand
- **Local caching** - Cloud files are cached locally

## Code Organization Best Practices

When extending the application, follow these patterns:

1. **Module Separation** - Keep functionality in appropriate modules
2. **Publish/Subscribe Pattern** - Use state manager for updates
3. **Async/Await** - Use for all asynchronous operations
4. **Error Boundaries** - Wrap operations in try/catch
5. **Feature Flags** - Use metadata for experimental features
