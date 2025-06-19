## To Contribute or Modify this Application

This page provides information for developers who want to contribute to the MIND Diet Tracker PWA.

## Development Environment Setup

### Prerequisites

- Git for version control
- Node.js (for npm and development scripts)
- A modern web browser with developer tools
- Text editor or IDE (VS Code recommended)

### Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Set up Git hooks** (Optional but recommended)

   ```bash
   cp pre-commit.example .git/hooks/pre-commit
   chmod +x .git/hooks/pre-commit
   ```

3. **Install development dependencies**

   ```bash
   npm install
   ```

4. **Generate version file**

   ```bash
   npm run generate-version
   ```

5. **Configure cloud providers** (Optional, for cloud sync development)

   - Create `config.js` in the root directory (see below)

6. **Start a local development server**

   ```bash
   # Using Python
   python -m http.server 8000

   # OR using Node
   npx http-server

   # OR use VS Code Live Server extension
   ```

## Project Structure

```
mind-pwa/
├── Core Modules (core/)
│   ├── appManager.js            # Application lifecycle and coordination
│   ├── dataService.js           # Data storage and retrieval
│   ├── stateManager.js          # State management
│   ├── eventHandlers.js         # Event handling and user interactions
│   ├── settingsManager.js       # Settings and configuration management
│   ├── setupWizard.js           # First-time user setup wizard
│   ├── historyModalManager.js   # Historical data editing functionality
│   ├── importExportManager.js   # Data import/export operations
│   ├── trackingEngine.js        # Date tracking and reset logic
│   ├── devTools.js             # Developer utilities and debugging
│   └── logger.js               # Configurable logging system
├── User Interface (ui/)
│   ├── renderer.js             # UI rendering based on application state
│   ├── components.js           # Reusable UI components
│   └── templates.js            # HTML templates for dynamic content
├── Utilities (utils/)
│   ├── appUtils.js             # General application utilities
│   └── dateUtils.js            # Date manipulation and formatting
├── Cloud Synchronization (cloudSync/)
│   ├── cloudSync.js            # Main cloud sync manager
│   ├── changeDetectionService.js - Detects data changes for sync
│   ├── fileMetadataManager.js  - Manages file metadata for sync
│   ├── mergeCoordinator.js     - Coordinates data merging operations
│   ├── mergeStrategies.js      - Implements merge conflict resolution
│   ├── syncOperationHandler.js - Handles individual sync operations
│   └── syncUtils.js            # Cloud sync utility functions
├── Cloud Provider Implementations (cloudProviders/)
│   ├── googleDriveProvider.js  # Google Drive implementation
│   └── dropboxProvider.js      # Dropbox implementation
├── Web Components
│   ├── app.js                  # Main application entry point
│   ├── index.html              # Main application HTML
│   └── style.css              # Application styling
├── PWA Components
│   ├── serviceWorker.js        # Offline functionality
│   ├── manifest.json           # PWA installation configuration
│   └── version.json           # Application version information
├── Configuration & Build
│   ├── config.template.js      # Configuration template
│   ├── package.json            # Node.js package configuration
│   ├── scripts/                # Development scripts
│   └── icons/                  # PWA icons
└── Documentation
    ├── README.md               # Project overview
    ├── LICENSE                 # GPL v3 license
    ├── screenshots/            # Application screenshots
    └── wiki/                   # Complete documentation
```

## Cloud Providers Configuration

For cloud sync development, create a `config.js` file in the root directory:

```javascript
export const CONFIG = {
  GOOGLE_API_KEY: "YOUR_GOOGLE_API_KEY",
  GOOGLE_CLIENT_ID: "YOUR_GOOGLE_CLIENT_ID",
  DROPBOX_APP_KEY: "YOUR_DROPBOX_APP_KEY",
};
```

Alternatively, set environment variables and generate the config file:

```bash
export GOOGLE_API_KEY="your-api-key"
export GOOGLE_CLIENT_ID="your-client-id"
export DROPBOX_APP_KEY="your-dropbox-key"
node scripts/generateConfig.js
```

## Development Workflow

1. **Feature Branches**

   - Create a new branch for each feature or bugfix
   - Use descriptive branch names (e.g., `feature/cloud-sync-ui`)

2. **Testing**

   - Test features across multiple browsers
   - Test PWA installation
   - Test offline functionality
   - For date transitions, use the test date feature in About dialog

3. **Code Style**

   - Follow existing code patterns
   - Use ES6+ features, but maintain compatibility
   - Document functions with JSDoc comments

4. **Committing Changes**

   - Make small, focused commits
   - Write descriptive commit messages
   - The pre-commit hook will update version.json

5. **Pull Requests**
   - Create a PR to merge your feature branch
   - Include a description of changes and testing performed


## Developer Tools & Testing Features

The MIND Diet Tracker includes tools to help developers test and debug behavior under various conditions including centralized logging. These tools are accessible via the "About" dialog and can be toggled using **Developer Mode**.

### Enabling Developer Mode

To expose developer features in the About dialog:

1. Open the app in development or staging mode.
2. Toggle the **"Enable Developer Mode"** switch in the About dialog (if hidden, enable via `localStorage.setItem('devMode', true)`).

With Developer Mode active, you'll see extra utilities for time manipulation, cloud file management, and debug info.

### Test Date Override

Simulate future/past days or weeks for validating app behavior:

1. Go to the **About** dialog → **Developer Controls**
2. Set a custom test date and apply
3. The app will use this date instead of the system date
4. Reset to the actual date by clearing the override

This is especially useful for validating:
- Day/week transitions
- Reset logic and archival behavior
- Visualizations for edge cases

### Cloud Sync Testing

To validate synchronization:

1. Set up provider credentials in `config.js`
2. Use multiple devices or private/incognito windows
3. Make edits, sync, then verify sync behavior across sessions
4. Use developer file tools (see below) to clear or inspect stored cloud files

### Cloud File Tools (Developer Only)

When in Developer Mode, the About dialog includes buttons for:
- **List Cloud Files**: Shows synced file metadata
- **Delete Cloud Files**: Clears remote data (use with caution)

These tools help ensure proper state resets between tests and troubleshoot sync issues.


## Common Development Tasks

### Adding a New Food Group

1. Add the food group definition to the `foodGroups` array in `app.js`:

   ```javascript
   {
     id: "new_food_group",
     name: "New Food Group",
     frequency: "day",  // "day" or "week"
     target: 3,
     unit: "servings",
     type: "positive",  // "positive" or "limit"
     description: "Serving details..."
   }
   ```

2. Test the new food group:
   - Verify it appears in the tracker
   - Check daily/weekly behavior
   - Verify sync functionality with the new food group

### Adding a New Cloud Provider

1. Create a new provider implementation in `cloudProviders/`:

   ```javascript
   // newProvider.js
   class NewProvider {
     constructor() {
       this.API_KEY = null;
       // Initialize provider-specific properties
     }

     async initialize() {
       // Set up the provider
       return true; // Return success status
     }

     async authenticate() {
       // Authenticate with the provider
       return true; // Return authentication status
     }

     async checkAuth() {
       // Check if authentication is valid
       return true; // Return auth status
     }

     async findOrCreateFile(filename) {
       // Find existing file or create new one
       return { fileId: 'id', exists: false };
     }

     async downloadFile(fileId) {
       // Download file content
       return 'file content';
     }

     async uploadFile(fileId, content) {
       // Upload file content
       return true; // Return success status
     }

     async getFileMetadata(fileId) {
       // Get file metadata for sync
       return { revision: 'rev', modified: Date.now() };
     }
   }

   export default NewProvider;
   ```

2. Add the provider to CloudSyncManager in `cloudSync/cloudSync.js`:

   ```javascript
   import NewProvider from "../cloudProviders/newProvider.js";

   // In initialize method
   if (providerName === "newprovider") {
     this.provider = new NewProvider();
   }
   ```

3. Update the Settings UI in `core/settingsManager.js` to include the new provider option

4. Test the new provider implementation using the developer tools

## Debugging Tips

### State Management

To debug state changes:

- Add console logs in stateManager's dispatcher
- Use browser devtools to monitor localStorage
- Add a Redux DevTools-like state monitor (optional enhancement)

### Using Developer Tools to Aid Debugging

- Update the verbosity of logging:
  - **ERROR**: Critical errors that may cause application malfunction.
  - **WARN**: Potential issues or non-critical errors.
  - **INFO**: General application events and status messages. (default if DEV_MODE = false)
  - **DEBUG**: Detailed debugging information. (default if DEV_MODE = true)
  - **TRACE**: Fine-grained tracing of code execution.
- Toggle test dates to explore edge cases (e.g., skipped weeks).
- Use cloud file deletion to reset server-side state between test runs.
- Examine sync metadata directly via the console or cloud debug output.
- If syncing issues arise, add `debug: true` to `CloudSyncManager` instantiation.

### Viewing Log Output

To view application logs:

1. Open browser DevTools
2. Go to the "Console" tab
3. All `logger.js` messages will be displayed alongside other console output

### Persisted Logs for Issue Reporting

1.  Enable persist Logs in the logger settings. 
2. Open browser DevTools
3. Go to Application tab
4. Select 'local Storage' section
5.  Report the application logs for help with any troubleshooting.

### Cloud Sync Issues

For troubleshooting sync:

- Check browser console for sync errors
- Add `debug: true` parameter to CloudSyncManager constructor
- Use network tab to monitor API requests
- Use Application tab to inspect IndexedDB and localStorage

### IndexedDB Inspection

To inspect the database:

1. Open browser DevTools
2. Go to Application tab
3. Expand IndexedDB section
4. Select MindDietTrackerDB

## Building for Production

1. Ensure all files are properly minified (optional)
2. Update version information:
   ```bash
   npm run generate-version
   ```
3. Test the production build:
   - Verify PWA installation
   - Verify offline functionality
   - Verify cloud sync
4. Deploy to web server
