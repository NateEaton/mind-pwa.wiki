## Overview of Technology

This document provides technical details about the MIND Diet Tracker PWA for developers who want to understand, modify, or extend the application.

## Architecture Overview

The application follows a modular architecture with these key components:

```
MIND Diet Tracker
├── Core Modules (core/)
│   ├── appManager.js           - Application lifecycle and coordination
│   ├── dataService.js          - Data handling (localStorage and IndexedDB)
│   ├── stateManager.js         - Centralized state management
│   ├── eventHandlers.js        - Event handling and user interactions
│   ├── settingsManager.js      - Settings and configuration management
│   ├── setupWizard.js          - First-time user setup wizard
│   ├── historyModalManager.js  - Historical data editing functionality
│   ├── importExportManager.js  - Data import/export operations
│   ├── trackingEngine.js       - Date tracking and reset logic
│   ├── devTools.js            - Developer utilities and debugging
│   └── logger.js              - Configurable logging system
├── User Interface (ui/)
│   ├── renderer.js            - UI rendering based on application state
│   ├── components.js          - Reusable UI components
│   └── templates.js           - HTML templates for dynamic content
├── Utilities (utils/)
│   ├── appUtils.js            - General application utilities
│   └── dateUtils.js           - Date manipulation and formatting
├── Cloud Synchronization (cloudSync/)
│   ├── cloudSync.js           - Main cloud sync manager
│   ├── changeDetectionService.js - Detects data changes for sync
│   ├── fileMetadataManager.js - Manages file metadata for sync
│   ├── mergeCoordinator.js    - Coordinates data merging operations
│   ├── mergeStrategies.js     - Implements merge conflict resolution
│   ├── syncOperationHandler.js - Handles individual sync operations
│   └── syncUtils.js           - Cloud sync utility functions
├── Cloud Provider Implementations (cloudProviders/)
│   ├── googleDriveProvider.js - Google Drive implementation
│   └── dropboxProvider.js     - Dropbox implementation
├── Web Components
│   ├── app.js                 - Main application entry point
│   ├── index.html             - Main application HTML
│   └── style.css             - Application styling
└── PWA Components
    ├── serviceWorker.js       - Offline functionality
    ├── manifest.json          - PWA installation configuration
    └── version.json          - Application version information
```

## State Management

The application uses a publisher/subscriber pattern for state management:

- **State Storage**: Current state held in memory with persistence to localStorage
- **Actions**: State modifications occur through defined action types
- **Subscribers**: UI components subscribe to state changes

Example state structure:
```javascript
{
  // Current tracking day (YYYY-MM-DD)
  currentDayDate: "2025-04-29",
  
  // Current week start (YYYY-MM-DD)
  currentWeekStartDate: "2025-04-27",
  
  // Daily food group counts per day
  dailyCounts: {
    "2025-04-27": { "whole_grains": 2, ... },
    "2025-04-28": { "leafy_greens": 1, ... }
  },
  
  // Weekly accumulated counts
  weeklyCounts: { 
    "whole_grains": 5,
    ...
  },
  
  // Array of past week objects
  history: [...],
  
  // Currently viewed history week
  currentHistoryIndex: 0,
  
  // Food group configuration
  foodGroups: [...],
  
  // Metadata for sync and state management
  metadata: {
    currentWeekDirty: false,
    historyDirty: false,
    lastModified: 1619712000000
  }
}
```

### Action Types

The state manager recognizes these primary action types:

| Action Type | Description |
|------------|-------------|
| `INITIALIZE_STATE` | Set initial state values |
| `SET_SELECTED_TRACKER_DATE` | Set the date being viewed in the tracker |
| `UPDATE_DAILY_COUNT` | Modify a daily food count |
| `UPDATE_WEEKLY_COUNT` | Modify a weekly food count |
| `RESET_DAILY_COUNTS` | Zero out all daily counts |
| `RESET_WEEKLY_COUNTS` | Zero out all weekly counts |
| `SET_CURRENT_DAY` | Update the current day |
| `SET_CURRENT_WEEK` | Update the current week |
| `SET_HISTORY` | Update the history array |
| `UPDATE_METADATA` | Update state metadata (used for sync) |

## Setup Wizard

The application includes a guided setup wizard (`setupWizard.js`) that runs on first use to configure essential preferences:

### Wizard Flow

1. **Welcome Screen** - Introduction and overview
2. **Week Start Day** - Configure whether weeks start on Sunday or Monday
3. **Cloud Sync Decision** - Choose whether to enable cloud synchronization
4. **Provider Selection** - Select Google Drive or Dropbox (if sync enabled)
5. **Authentication** - Complete OAuth flow for selected provider
6. **Completion** - Summary and transition to main application

### Implementation Details

- **Modal-based Interface**: Uses a custom modal system with step-by-step navigation
- **State Persistence**: Each step saves user selections to localStorage
- **OAuth Integration**: Handles provider-specific authentication flows
- **Error Recovery**: Graceful handling of authentication failures
- **Progressive Enhancement**: Wizard can be completed without cloud sync

### Configuration Storage

Wizard selections are stored as user preferences:
- `firstDayOfWeek`: "sunday" or "monday"
- `cloudSyncEnabled`: boolean
- `cloudSyncProvider`: "gdrive" or "dropbox"
- `initialSetupCompleted`: boolean (marks wizard completion)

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
│   └── Value: {
│       weekStartDate,
│       weekEndDate,
│       dailyBreakdown,
│       totals,
│       targets,
│       metadata
│     }
├── userPreferences
│   ├── Key: preferenceId
│   └── Value: {
│       id,
│       value,
│       metadata
│     }
└── syncLog
    ├── Key: autoIncrement
    └── Value: {
        timestamp,
        recordType,
        operation,
        recordId,
        data
      }
```

## Cloud Synchronization

The cloud sync system uses a modular, provider-agnostic architecture with specialized components for different aspects of synchronization.

### Architecture Components

#### CloudSyncManager (`cloudSync/cloudSync.js`)
Central manager class that coordinates all sync operations:
- Manages provider initialization and authentication
- Orchestrates the sync process flow
- Handles network constraints and retry logic
- Manages auto-sync scheduling

#### Change Detection (`cloudSync/changeDetectionService.js`)
Detects what data has changed and needs synchronization:
- Monitors state metadata for dirty flags
- Tracks file modification timestamps
- Determines sync priority and scope

#### File Metadata Management (`cloudSync/fileMetadataManager.js`)
Manages metadata about synced files:
- Tracks file IDs and revision information
- Maintains sync timestamps and status
- Handles metadata persistence and retrieval

#### Merge Coordination (`cloudSync/mergeCoordinator.js`)
Coordinates the merging of local and remote data:
- Determines merge strategy based on data type
- Handles conflict detection and resolution
- Manages the merge process flow

#### Merge Strategies (`cloudSync/mergeStrategies.js`)
Implements specific conflict resolution strategies:
- **Food Counts**: Higher value wins
- **Timestamps**: Most recent change wins
- **Week Transitions**: Resets take precedence
- **Metadata**: Remote metadata preferred for sync state

#### Sync Operations (`cloudSync/syncOperationHandler.js`)
Handles individual sync operations:
- File upload and download operations
- Error handling and retry logic
- Progress tracking and status updates

#### Sync Utilities (`cloudSync/syncUtils.js`)
Common utility functions for sync operations:
- Data serialization and deserialization
- Validation and sanitization
- Common sync calculations

### Provider Interface

Common interface implemented by all cloud providers:

| Method | Description |
|--------|-------------|
| `initialize()` | Set up the provider |
| `authenticate()` | Authenticate with the provider |
| `checkAuth()` | Check if authentication is valid |
| `findOrCreateFile(filename)` | Find or create a file in the cloud |
| `downloadFile(fileId)` | Download file content |
| `uploadFile(fileId, content)` | Upload file content |
| `getFileMetadata(fileId)` | Get file metadata (revision info) |

### Enhanced Sync Process

1. **Initialization**
   - Load provider configuration
   - Check authentication status
   - Initialize change detection

2. **Change Detection**
   - Scan local state for dirty flags
   - Compare with remote metadata
   - Determine sync scope

3. **Current Week Sync**
   - Download remote data if it exists
   - Merge with local data using conflict resolution
   - Upload merged data to the cloud
   - Update local metadata

4. **History Sync**
   - Sync the history index first
   - Determine which weeks need syncing
   - Sync each week individually
   - Handle partial sync failures gracefully

5. **Metadata Update**
   - Update local sync timestamps
   - Clear dirty flags
   - Log sync operations

### Network Constraints

The sync system respects network constraints:
- **Wi-Fi Only Mode**: Optional setting to sync only on Wi-Fi
- **Connection Monitoring**: Detects network status changes
- **Retry Logic**: Automatic retry with exponential backoff
- **Offline Handling**: Queues sync operations when offline

## Date Handling

Date management is critical for proper tracking.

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

The service worker (`serviceWorker.js`) provides offline capabilities:
- Caches application assets for offline use
- Intercepts fetch requests to serve cached content
- Handles cache versioning for updates

### Web App Manifest

The `manifest.json` file defines:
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
       /* Initialize provider-specific settings */
     }
     async authenticate() {
       /* Handle OAuth or other authentication */
     }
     async checkAuth() {
       /* Verify authentication status */
     }
     async findOrCreateFile(filename) {
       /* Find existing file or create new one */
     }
     async downloadFile(fileId) {
       /* Download file content */
     }
     async uploadFile(fileId, content) {
       /* Upload file content */
     }
     async getFileMetadata(fileId) {
       /* Get file metadata for sync */
     }
   }
   export default OneDriveProvider;
   ```

2. Update CloudSyncManager to support the new provider:

   ```javascript
   // In cloudSync/cloudSync.js
   import OneDriveProvider from "../cloudProviders/oneDriveProvider.js";

   // In initialize method
   if (providerName === "onedrive") {
     this.provider = new OneDriveProvider();
   }
   ```

3. Update the settings manager to include the new provider option:

   ```javascript
   // In core/settingsManager.js
   // Add provider option to the UI configuration
   ```

### Adding New UI Components

To add new UI components:

1. Create the component in `ui/components.js`:

   ```javascript
   export function createNewComponent(data) {
     // Component creation logic
   }
   ```

2. Add the template in `ui/templates.js` if needed:

   ```javascript
   export const NEW_COMPONENT_TEMPLATE = `
     <div class="new-component">
       <!-- Template HTML -->
     </div>
   `;
   ```

3. Integrate with the renderer in `ui/renderer.js`:

   ```javascript
   import { createNewComponent } from './components.js';
   
   // In appropriate render method
   const component = createNewComponent(data);
   ```

### Adding New Event Handlers

To add new event handlers:

1. Add the handler to `core/eventHandlers.js`:

   ```javascript
   class EventHandlers {
     // ... existing methods ...
     
     handleNewEvent(event) {
       // Event handling logic
     }
   }
   ```

2. Register the event listener in the setup method:

   ```javascript
   setupEventListeners() {
     // ... existing listeners ...
     element.addEventListener('event', this.handleNewEvent.bind(this));
   }
   ```

### Adding New Settings

To add new application settings:

1. Add the setting to `core/settingsManager.js`:

   ```javascript
   // In the settings configuration
   const settingsConfig = {
     // ... existing settings ...
     newSetting: {
       type: 'boolean', // or 'string', 'number', 'select'
       default: false,
       label: 'New Setting',
       description: 'Description of the setting'
     }
   };
   ```

2. Add the UI elements in the settings template

3. Handle the setting in the appropriate core modules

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

### Centralized Logging

The application utilizes a centralized logging system via the `logger.js` module for debugging and tracing events. This system provides configurable log levels, persistent console output, and module-specific configurations.

- **Implementation**

  - The `logger.js` module exports a default logger instance and a `createLogger()` function for module-specific loggers.
  - Each module should create its own logger instance using `createLogger('moduleName')`.
  - Consistent log levels are defined as constants in `logger.js` and used throughout the application (ERROR, WARN, INFO, DEBUG, TRACE).
  - To output a log message, call one of the functions such as `logger.info("message")`, `logger.debug("detail")`, `logger.warn("issue")` or `logger.error("serious issue")`.

- **Log Levels**

  - **ERROR**: Critical errors that may cause application malfunction.
  - **WARN**: Potential issues or non-critical errors.
  - **INFO**: General application events and status messages.
  - **DEBUG**: Detailed debugging information.
  - **TRACE**: Fine-grained tracing of code execution.

- **Configuration**

  - **Default Level:** The default log level for all modules is determined by the `defaultLevel` configuration.
  - **Module-Specific Configuration:** You can override the log level for individual modules.

- **Dev Mode Impact**

  - In non-production environments (typically development or staging), it's recommended to set the log level to `DEBUG` or `TRACE` to get more information.
  - The `DEV_MODE` setting in `config.js`, if available, may be leveraged to set a higher default for local instances automatically.  However, individual selection in about setting shall overwrite.

- **Controlling Log Level**

  - The log level is configurable via About -> Developer Tools and then the dropdown. Note that you must select 'Apply' to persist it to localStorage.
- **Viewing Log Output**

   To view application logs:

    1. Open browser DevTools.
    2. Go to the "Console" tab.
    3. All `logger.js` messages will be displayed alongside other console output.

- **Enabling Persisted Logs**

  For help with debugging any issues, persist the logs and report them.
  To Report Persisted Logs:

    1. Click persist Logs in the logger settings.
    2. Open browser DevTools.
    3. Go to Application tab.
    4. Select 'Local Storage' section.
    5. Report the application logs for help with any troubleshooting.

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
