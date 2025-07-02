## To Contribute or Modify this Application

This page provides information for developers who want to contribute to the MIND Diet Tracker PWA.

## Development Environment Setup

### Prerequisites

- Git for version control
- Node.js (version 18 or higher) for both client and server
- A modern web browser with developer tools
- Text editor or IDE (VS Code recommended)
- Docker and Docker Compose (optional, for full-stack development)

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
   # Install root dependencies
   npm install
   
   # Install server dependencies
   cd server
   npm install
   cd ..
   ```

4. **Generate version file**

   ```bash
   npm run generate-version
   ```

5. **Choose Development Mode**

   The application supports two development modes:

   **Client-Only Development** (Recommended for most development):
   ```bash
   # Configure for client-only development
   echo "VITE_SERVER_FEATURES_ENABLED=false" >> .env
   echo "VITE_DEV_MODE=true" >> .env
   
   # Start client development server
   cd client
   npm run dev
   ```

   **Full-Stack Development** (For cloud sync feature development):
   ```bash
   # Configure for server-enabled development
   echo "VITE_SERVER_FEATURES_ENABLED=true" >> .env
   echo "VITE_DEV_MODE=true" >> .env
   echo "APP_BASE_URL=http://localhost:8080" >> .env
   
   # Optional: Add OAuth credentials for cloud sync testing
   echo "GOOGLE_CLIENT_ID=your_google_client_id" >> .env
   echo "GOOGLE_CLIENT_SECRET=your_google_client_secret" >> .env
   echo "DROPBOX_CLIENT_ID=your_dropbox_app_key" >> .env
   echo "DROPBOX_CLIENT_SECRET=your_dropbox_app_secret" >> .env
   
   # Start both servers
   # Terminal 1: Start the OAuth server
   cd server
   npm run dev
   
   # Terminal 2: Start the client development server
   cd client
   npm run dev
   ```

6. **Access the Application**
   - Client-only mode: `http://localhost:5173` (Vite dev server)
   - Full-stack mode: `http://localhost:8080` (with OAuth server on port 3000)

## Project Structure

For detailed information about the project structure, see the [Technical Documentation](Technical-Documentation#architecture-overview).

## Server Development

The OAuth server is a Node.js Express application that handles authentication flows for cloud providers.

### Server Features

- **OAuth Endpoints**: Handles authentication flows for Google Drive and Dropbox
- **Token Refresh**: Manages token refresh for both providers
- **Security**: Implements sensitive data masking and CORS configuration
- **Logging**: Comprehensive logging with configurable levels

### Development Commands

```bash
# Start server in development mode (with auto-restart)
cd server
npm run dev

# Start server in production mode
npm start

# Check server logs
docker-compose logs server
```

### Testing OAuth Flows

To test OAuth flows in development:

1. **Set up OAuth credentials** in Google Cloud Console and Dropbox Developer Console
2. **Configure redirect URIs** to point to your development server:
   - Google: `http://localhost:8080/api/gdrive/callback`
   - Dropbox: `http://localhost:8080/api/dropbox/callback`
3. **Start both servers** (client and server)
4. **Test authentication** through the app's setup wizard or settings

## Cloud Providers Configuration

For cloud sync development, you need to set up OAuth credentials for the cloud providers.

### Google Drive API Setup

1. **Create a Google Cloud Project:**
   - Go to the [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project
   - Note your Project ID

2. **Enable the Google Drive API:**
   - In your project, go to "APIs & Services" > "Library"
   - Search for "Google Drive API" and enable it

3. **Create OAuth Credentials:**
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Set the application type to "Web application"
   - Add your development URL to "Authorized JavaScript origins": `http://localhost:8080`
   - Add your callback URL to "Authorized redirect URIs": `http://localhost:8080/api/gdrive/callback`
   - Save and note your Client ID and Client Secret

### Dropbox API Setup

1. **Create a Dropbox App:**
   - Go to the [Dropbox Developer Console](https://www.dropbox.com/developers/apps)
   - Click "Create app"
   - Choose "Scoped access" API
   - Choose "App folder" access type
   - Name your app and click "Create app"

2. **Configure Permissions:**
   - In the app settings, under "Permissions", select:
     - files.metadata.read
     - files.metadata.write
     - files.content.read
     - files.content.write

3. **Configure Redirect URIs:**
   - Add your development callback URL: `http://localhost:8080/api/dropbox/callback`

4. **Get Your App Credentials:**
   - Note the App key (Client ID) and App secret (Client Secret)

## Build Workflow

The application uses a build-time environment variable to control feature inclusion:

### Build Modes

**Client-Only Build:**
```bash
# Build without cloud sync features
./deploy-client.sh

# Or manually:
cd client
VITE_SERVER_FEATURES_ENABLED=false npm run build
```

**Server-Enabled Build:**
```bash
# Build with cloud sync features
./deploy-server.sh

# Or manually:
cd client
VITE_SERVER_FEATURES_ENABLED=true npm run build
```

### Build Process

1. **Environment Variable Processing**: Vite loads environment variables from the project root
2. **Feature Gating**: Code inside `if (SERVER_FEATURES_ENABLED)` blocks is conditionally included
3. **Tree Shaking**: Unused code is automatically removed from the final bundle
4. **Output**: Built files are placed in `client/dist/` directory

### Development Workflow

1. **Feature Branches**

   - Create a new branch for each feature or bugfix
   - Use descriptive branch names (e.g., `feature/cloud-sync-ui`)

2. **Testing**

   - Test features across multiple browsers
   - Test PWA installation
   - Test offline functionality
   - Test OAuth flows with both providers (server mode only)
   - For date transitions, use the test date feature in About dialog
   - Test both client-only and server-enabled builds

3. **Code Style**

   - Follow existing code patterns
   - Use ES6+ features, but maintain compatibility
   - Document functions with JSDoc comments
   - Follow the established module structure
   - Use feature gating for cloud sync functionality

4. **Committing Changes**

   - Make small, focused commits
   - Write descriptive commit messages
   - The pre-commit hook will update version.json

5. **Pull Requests**
   - Create a PR to merge your feature branch
   - Include a description of changes and testing performed
   - Test both deployment modes if changes affect cloud sync features
   - Test both client and server components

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

1. Set up provider credentials in environment variables
2. Use multiple devices or private/incognito windows
3. Make edits, sync, then verify sync behavior across sessions
4. Use developer file tools (see below) to clear or inspect stored cloud files
5. Test OAuth flows and token refresh scenarios

### Cloud File Tools (Developer Only)

These tools help ensure proper state resets between tests and troubleshoot sync issues.

## Common Development Tasks

### Adding a New Cloud Provider

1. Create a new provider class in `client/src/cloudProviders/`
2. Implement the required interface methods
3. Add OAuth endpoints to the server
4. Update the setup wizard and settings UI
5. Test the complete authentication flow

### Modifying Food Groups

1. Update the food groups configuration in the core modules
2. Modify the UI templates to reflect changes
3. Update the color coding logic if needed
4. Test with existing data to ensure compatibility

### Adding New Features

1. Follow the established module structure
2. Add appropriate logging for debugging
3. Update the state management system
4. Test offline functionality
5. Update documentation

## Debugging Tips

### Client-Side Debugging

- Use the browser's developer tools to inspect localStorage and IndexedDB
- Enable developer mode for additional debugging features
- Check the console for error messages and logs
- Use the network tab to monitor API calls

### Server-Side Debugging

- Check server logs for OAuth flow issues
- Verify environment variables are correctly set
- Test OAuth endpoints directly with curl or Postman
- Monitor token refresh operations

### Common Issues

- **OAuth redirect errors**: Check redirect URI configuration
- **Token refresh failures**: Verify client secrets and refresh tokens
- **CORS issues**: Ensure server CORS configuration is correct
- **Environment variable problems**: Check variable names and values

## Building for Production

### Client Build

The client uses Vite for building and bundling:

```bash
cd client
npm run build
```

This creates optimized static files in the `client/dist/` directory.

### Server Deployment

For production deployment, see the [Installation Guide](Installation-Guide) for detailed instructions on Docker and traditional deployment methods.

### Environment Configuration

Ensure all production environment variables are correctly set, especially:
- `APP_BASE_URL` with HTTPS protocol
- OAuth credentials for cloud providers
- `NODE_ENV=production`
- `VITE_DEV_MODE=false`
