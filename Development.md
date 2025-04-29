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
├── app.js                       # Main application logic
├── appUtils.js                  # Utility functions
├── cloudSync.js                 # Cloud sync manager
├── cloudProviders/              # Provider implementations
│   ├── googleDriveProvider.js   # Google Drive implementation
│   └── dropboxProvider.js       # Dropbox implementation
├── dataService.js               # Data storage and retrieval
├── index.html                   # Main HTML file
├── manifest.json                # PWA manifest
├── pre-commit.example           # Git hook template
├── scripts/                     # Development scripts
│   └── generateConfig.js        # Creates config.js from env vars
├── serviceWorker.js             # PWA service worker
├── stateManager.js              # State management
├── style.css                    # Application styles
└── uiRenderer.js                # UI rendering functions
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

## Testing Features

### Test Date Mode

Test day/week transitions without waiting for actual date changes:

1. Open the "About" dialog from the menu
2. Find the "Developer Controls" section
3. Set a test date and click "Apply"
4. The app will use this date instead of the system date

### Cloud Sync Testing

To test cloud synchronization:

1. Configure cloud provider credentials
2. Use different browsers or devices to test sync
3. Use incognito/private browsing window as a second device
4. Testing sequence:
   - Make changes on device 1
   - Sync device 1
   - Open app on device 2
   - Verify data appears on device 2
   - Make different changes on device 2
   - Sync device 2
   - Verify merged changes on both devices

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

     // Implement other required methods
   }

   export default NewProvider;
   ```

2. Add the provider to CloudSyncManager in `cloudSync.js`:

   ```javascript
   import NewProvider from "./cloudProviders/newProvider.js";

   // In initialize method
   if (providerName === "newprovider") {
     this.provider = new NewProvider();
   }
   ```

3. Update the Settings UI to include the new provider option

4. Test the new provider implementation

## Debugging Tips

### State Management

To debug state changes:

- Add console logs in stateManager's dispatcher
- Use browser devtools to monitor localStorage
- Add a Redux DevTools-like state monitor (optional enhancement)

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
