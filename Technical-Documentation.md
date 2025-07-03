## Overview of Technology

This document provides technical details about the MIND Diet Tracker PWA for developers who want to understand, modify, or extend the application.

## Architecture Overview

The application follows a modular architecture with these key components:

```
MIND Diet Tracker
├── Client (client/)
│   ├── Core Modules (core/)
│   │   ├── appManager.js           - Application lifecycle and coordination
│   │   ├── dataService.js          - Data handling (localStorage and IndexedDB)
│   │   ├── stateManager.js         - Centralized state management
│   │   ├── eventHandlers.js        - Event handling and user interactions
│   │   ├── settingsManager.js      - Settings and configuration management
│   │   ├── themeManager.js         - Light/dard theme management
│   │   ├── setupWizard.js          - First-time user setup wizard
│   │   ├── historyModalManager.js  - Historical data editing functionality
│   │   ├── importExportManager.js  - Data import/export operations
│   │   ├── trackingEngine.js       - Date tracking and reset logic
│   │   ├── devTools.js            - Developer utilities and debugging
│   │   └── logger.js              - Configurable logging system
│   ├── User Interface (ui/)
│   │   ├── renderer.js            - UI rendering based on application state
│   │   ├── components.js          - Reusable UI components
│   │   └── templates.js           - HTML templates for dynamic content
│   ├── Utilities (utils/)
│   │   ├── config.js              - Expose environment variables to app
│   │   ├── appUtils.js            - General application utilities
│   │   └── dateUtils.js           - Date manipulation and formatting
│   ├── Cloud Synchronization (cloudSync/)
│   │   ├── cloudSync.js           - Main cloud sync manager
│   │   ├── changeDetectionService.js - Detects data changes for sync
│   │   ├── fileMetadataManager.js - Manages file metadata for sync
│   │   ├── mergeCoordinator.js    - Coordinates data merging operations
│   │   ├── mergeStrategies.js     - Implements merge conflict resolution
│   │   ├── syncOperationHandler.js - Handles individual sync operations
│   │   └── syncUtils.js           - Cloud sync utility functions
│   ├── Cloud Provider Implementations (cloudProviders/)
│   │   ├── googleDriveProvider.js - Google Drive implementation
│   │   └── dropboxProvider.js     - Dropbox implementation
│   ├── Web Components
│   │   ├── app.js                 - Main application entry point
│   │   ├── index.html             - Main application HTML
│   │   ├── icons/                 - Application icons
│   │   └── style.css              - Application styling
│   └── PWA Components
│       ├── serviceWorker.js       - Offline functionality
│       ├── manifest.json          - PWA installation configuration
│       └── version.json          - Application version information
├── Server (server/)
│   ├── server.js                  - Express.js OAuth server
│   ├── logger.js                  - Server-side logging
│   └── package.json               - Server dependencies
├── Infrastructure
│   ├── .env                       - Build-time environment variable definitions
│   ├── src/vite.config.js         - VITE configuration
│   ├── scripts/pre-commit.example    - Example for controlling update-version.cjs during commit
│   ├── scripts/update-version.cjs    - Update version.json during commit 
│   ├── docker-compose.yml         - Docker deployment configuration
│   ├── docker-compose.client-only.yml  - Docker deployment configuration for client-only deployment
│   ├── nginx/nginx.conf           - Nginx reverse proxy configuration
│   ├── nginx/nginx.client-only.conf    - Nginx reverse proxy configuration for client-only deployment
│   ├── deploy-server.sh           - Deployment script for server-enabled 
│   ├── deploy-client.sh           - Deployment script for client-only 
│   ├── start-server.sh            - Container management script for server-enabled deployment
│   └── start-client-only.sh       - Container management script for client-only deployment 
└── Documentation
    ├── README.md                  - Project overview
    ├── LICENSE                    - GPL v3 license
    ├── screenshots/               - Application screenshots
    ├── docs/index.html            - Github Pages web page for application
    └── wiki/                      - Complete documentation
```

## Build System

### Feature Gating Mechanism

The application uses a sophisticated build-time feature gating system to control which features are included in the final bundle:

#### Environment Variable Control
- **`VITE_SERVER_FEATURES_ENABLED`**: Controls whether cloud sync features are included
- **Build-time Constants**: Environment variables are converted to build-time constants for security and performance
- **Tree Shaking**: Unused cloud sync code is automatically removed when features are disabled

#### Build-time vs Runtime Variables
- **Build-time Constants**: `__SERVER_FEATURES_ENABLED__`, `__DEV_MODE__`, `__DEMO_MODE__`
  - Set during the build process and embedded in the final bundle
  - Cannot be changed after deployment
  - Used for feature gating and conditional code inclusion
- **Runtime Variables**: `VITE_*` variables available to client code
  - Can be changed between deployments
  - Used for configuration that might vary between environments

#### How Feature Gating Works
1. **Build Process**: Vite reads `VITE_SERVER_FEATURES_ENABLED` from environment
2. **Constant Generation**: Creates `__SERVER_FEATURES_ENABLED__` build-time constant
3. **Code Inclusion**: Conditionally includes cloud sync modules based on the constant
4. **Tree Shaking**: Removes unused code when features are disabled
5. **Bundle Optimization**: Results in smaller, faster bundles for client-only deployments

### Deployment Modes

The application supports two deployment modes controlled by the `VITE_SERVER_FEATURES_ENABLED` environment variable:

#### Client-Only Mode (`VITE_SERVER_FEATURES_ENABLED=false`)
- **Purpose**: Lightweight deployment without cloud sync features
- **Use Cases**: Static hosting platforms, NAS deployment, demo environments
- **Features**: Local data storage, theme selection, import/export
- **Build Output**: Smaller bundle size due to tree-shaking of cloud sync code

#### Server-Enabled Mode (`VITE_SERVER_FEATURES_ENABLED=true`)
- **Purpose**: Full-featured deployment with cloud sync capabilities
- **Use Cases**: Self-hosted instances with OAuth server
- **Features**: All client-only features plus Google Drive and Dropbox sync
- **Requirements**: Backend OAuth server and cloud provider credentials

### Vite Build Configuration

The client application uses Vite as its build tool for development and production builds.

#### Configuration

The Vite configuration (`client/vite.config.js`) handles:

- **Environment Variable Loading**: Automatically loads environment variables from the project root
- **Path Resolution**: Configures module resolution for the project structure
- **Build Optimization**: Optimizes assets for production deployment
- **Feature Gating**: Conditionally includes cloud sync code based on `VITE_SERVER_FEATURES_ENABLED`

#### Environment Variable Handling

Vite provides built-in environment variable support:

- **Client Access**: Variables prefixed with `VITE_` are automatically available to client code
- **Build-time Replacement**: Environment variables are replaced at build time for security
- **Configuration Bridge**: `client/src/config.js` makes Vite environment variables available throughout the application

**Key Environment Variables:**
- `VITE_SERVER_FEATURES_ENABLED`: Controls cloud sync feature inclusion
- `VITE_DEV_MODE`: Enables development mode features
- `VITE_APP_BASE_URL`: Base URL for the application

#### Build Process

**Development:**
```bash
cd client
npm run dev  # Starts Vite dev server with hot reload
```

**Production - Client-Only:**
```bash
cd client
VITE_SERVER_FEATURES_ENABLED=false npm run build
```

**Production - Server-Enabled:**
```bash
cd client
VITE_SERVER_FEATURES_ENABLED=true npm run build
```

The build process:
1. Loads environment variables from project root
2. Conditionally includes cloud sync modules based on `VITE_SERVER_FEATURES_ENABLED`
3. Bundles all JavaScript modules with tree-shaking
4. Optimizes and minifies code
5. Processes CSS with vendor prefixing
6. Generates static assets with content hashing
7. Creates service worker for offline functionality

#### Output Structure

The build generates:
```
client/dist/
├── index.html              # Main HTML file
├── assets/                 # Optimized assets
│   ├── app-[hash].js       # Main application bundle
│   ├── app-[hash].css      # Styles bundle
│   └── [hash].png          # Optimized images
└── serviceWorker.js        # Service worker for PWA
```

## Server-Side Architecture

The application includes a server-side component that handles OAuth authentication flows for cloud synchronization. This provides enhanced security, reliability, and maintainability compared to client-side OAuth implementations.

### Architecture Benefits

#### Security Improvements
- **Server-side Token Exchange**: OAuth client secrets are never exposed to the client
- **Secure Token Storage**: Tokens are handled server-side during the exchange process
- **Reduced Attack Surface**: Client-side code doesn't need to handle sensitive OAuth operations

#### Reliability Enhancements
- **Centralized Error Handling**: Consistent error handling across all OAuth providers
- **Token Refresh Management**: Server handles token refresh with proper error recovery
- **Logging and Monitoring**: Comprehensive server-side logging for debugging

#### Maintainability
- **Provider Agnostic**: Easy to add new cloud providers
- **Consistent API**: Standardized OAuth flow across providers
- **Environment Configuration**: Centralized configuration management

### OAuth Server Implementation

#### Technology Stack
- **Runtime**: Node.js (version 18 or higher)
- **Framework**: Express.js
- **HTTP Client**: Axios for OAuth token exchanges
- **Logging**: Custom logger with configurable levels
- **CORS**: Cross-origin resource sharing for client communication

#### File Structure
```
server/
├── server.js          # Main Express server with OAuth endpoints
├── logger.js          # Server-side logging implementation
└── package.json       # Server dependencies
```

#### Dependencies
```json
{
  "express": "^4.19.2",
  "axios": "^1.7.2",
  "cors": "^2.8.5"
}
```

### OAuth Endpoints

The Express.js server handles OAuth flows for both Google Drive and Dropbox:

#### Key Features

- **OAuth Endpoints**: `/api/gdrive/auth`, `/api/gdrive/callback`, `/api/dropbox/auth`, `/api/dropbox/callback`
- **Token Refresh**: `/api/gdrive/refresh`, `/api/dropbox/refresh`
- **Security**: Sensitive data masking in logs, CORS configuration
- **Error Handling**: Comprehensive error handling with user-friendly redirects

#### Environment Variables

```bash
# Required
APP_BASE_URL=https://yourdomain.com

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Dropbox OAuth
DROPBOX_CLIENT_ID=your_dropbox_app_key
DROPBOX_CLIENT_SECRET=your_dropbox_app_secret

# Optional
PORT=3000
NODE_ENV=production
VITE_DEV_MODE=false
```

#### OAuth Flow Implementation

The server implements standard OAuth 2.0 flows:

1. **Authentication Initiation**: Client redirects to server OAuth endpoint
2. **Provider Redirect**: Server redirects to cloud provider with proper parameters
3. **Token Exchange**: Server exchanges authorization code for access and refresh tokens
4. **Client Return**: Server redirects back to client with tokens for secure storage

#### Google Drive OAuth Endpoints

**Authentication Initiation:**
```
GET /api/gdrive/auth?state={state}
```
- **Parameters**: `state` (optional) - Random string for CSRF protection
- **Response**: Redirects to Google OAuth authorization page
- **Functionality**: Constructs Google OAuth URL with proper parameters

**OAuth Callback:**
```
GET /api/gdrive/callback?code={code}&state={state}
```
- **Parameters**: `code` - Authorization code from Google, `state` (optional) - CSRF protection
- **Response**: Redirects to client with tokens in URL parameters
- **Functionality**: Exchanges authorization code for access and refresh tokens

**Token Refresh:**
```
POST /api/gdrive/refresh
Content-Type: application/json
{
  "refresh_token": "refresh_token_here"
}
```
- **Response**: `{ "access_token": "new_token", "expires_in": 3600 }`
- **Functionality**: Uses refresh token to obtain new access token

#### Dropbox OAuth Endpoints

**Authentication Initiation:**
```
GET /api/dropbox/auth?state={state}
```
- **Parameters**: `state` (optional) - Random string for CSRF protection
- **Response**: Redirects to Dropbox OAuth authorization page
- **Functionality**: Constructs Dropbox OAuth URL with app folder access

**OAuth Callback:**
```
GET /api/dropbox/callback?code={code}&state={state}
```
- **Parameters**: `code` - Authorization code from Dropbox, `state` (optional) - CSRF protection
- **Response**: Redirects to client with tokens in URL parameters
- **Functionality**: Exchanges authorization code for access and refresh tokens

**Token Refresh:**
```
POST /api/dropbox/refresh
Content-Type: application/json
{
  "refresh_token": "refresh_token_here"
}
```
- **Response**: `{ "access_token": "new_token", "expires_in": 14400 }`
- **Functionality**: Uses refresh token to obtain new access token

#### Security Features

**Sensitive Data Masking:**
- Comprehensive masking of OAuth tokens, authorization codes, and client secrets in logs
- Automatic detection and masking of sensitive data in log output

**CORS Configuration:**
- Configured to allow cross-origin requests from the client application
- Enables PWA to communicate with OAuth server

**Request Logging:**
- All requests logged with sensitive data protection
- Includes user agent, IP address, and masked query parameters

#### Error Handling

**OAuth Error Responses:**
- User-friendly error handling with appropriate HTTP status codes
- Redirects back to client with error information when OAuth flows fail

**Token Refresh Error Handling:**
- Returns appropriate HTTP status codes (400 for missing tokens, 401 for failed refresh)
- Logs detailed error information for debugging

#### Logging

**Log Levels:**
- Configurable levels (ERROR, WARN, INFO, DEBUG)
- Automatic level selection based on development mode

**Log Configuration:**
- Timestamp display and color coding for development environments
- Automatic sensitive data masking

**Example Log Output:**
```
[INFO] Server starting with log level: INFO
[INFO] --- Server Environment Variables ---
[DEBUG] DROPBOX_CLIENT_ID: ***SET***
[DEBUG] GOOGLE_CLIENT_ID: ***SET***
[INFO] --- End Server Environment ---
[INFO] MIND PWA OAuth server listening on port 3000
```

### Docker Configuration

The application includes Docker support for both deployment modes:

#### Server-Enabled Mode (`docker-compose.yml`)
```yaml
services:
  server:
    image: node:18-alpine
    container_name: mind-pwa-server
    restart: unless-stopped
    working_dir: /app
    volumes:
      - ./server:/app
    env_file:
      - .env
    command: >
      sh -c "npm install && npm start"

  nginx:
    image: nginx:latest
    container_name: mind-pwa-nginx
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./client/dist:/usr/share/nginx/html
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - server
```

#### Client-Only Mode (`docker-compose.client-only.yml`)
```yaml
services:
  nginx:
    image: nginx:latest
    container_name: mind-pwa-nginx-client
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./client/dist:/usr/share/nginx/html
      - ./nginx/nginx.client-only.conf:/etc/nginx/conf.d/default.conf
```

#### Deployment Scripts

The application includes automated deployment scripts:

- `deploy-client.sh`: Builds client-only version and prepares for deployment
- `deploy-server.sh`: Builds server-enabled version with cloud sync features
- `start-client-only.sh`: Starts client-only nginx container
- `start-server.sh`: Starts full server stack with OAuth server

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
| `RECALCULATE_WEEKLY_TOTALS` | Recalculate weekly food counts from daily totals |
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
- **OAuth Integration**: Handles provider-specific authentication flows through server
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
- OAuth tokens (access and refresh tokens)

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