## Installing the Application

This guide provides detailed instructions for installing and setting up the MIND Diet Tracker application, both for end users and for developers who want to self-host the application.

## End User Installation

As a Progressive Web App (PWA), the MIND Diet Tracker can be used directly in your browser or installed on your device for offline use.

### Browser Access

1. Open any modern web browser (Chrome, Firefox, Safari, Edge)
2. Navigate to the app URL
3. Start using the app immediately

### Mobile Device Installation

#### For iOS Devices:

1. Open Safari and navigate to the app URL
2. Tap the Share icon (square with up arrow) at the bottom of the screen
3. Scroll down and tap "Add to Home Screen"
4. Give the app a name (or keep the default) and tap "Add"
5. The app icon will appear on your home screen

#### For Android Devices:

1. Open Chrome and navigate to the app URL
2. Tap the menu button (⋮) in the upper right corner
3. Tap "Add to Home Screen" or "Install App"
4. Follow the prompts to complete installation
5. The app icon will appear on your home screen

### Desktop Installation

1. Open Chrome, Edge, or another compatible browser
2. Navigate to the app URL
3. Look for the install icon in the address bar (often appears as a "+" or computer icon)
4. Click the icon and follow the prompts to install
5. The app will open in its own window and be available from your Start menu/Applications folder

## Self-Hosting Setup

This section is for developers or users who want to host their own instance of the MIND Diet Tracker.

### Basic Self-Hosting

1. **Prerequisites**:

   - A web server capable of serving static files (Apache, Nginx, etc.)
   - Basic knowledge of web server configuration

2. **Get the Code**:

   - Clone the repository: `git clone https://github.com/NateEaton/mind-pwa.git`
   - Or download the source code as a ZIP file from GitHub

3. **Setup**:

   - Copy all files to a web-accessible directory on your server
   - No database setup required (app uses client-side storage)

4. **Configuration**:

   - No configuration needed for basic functionality
   - To enable version tracking, run `npm run generate-version` to create version.json
   - For cloud sync, additional setup is required (see below)

5. **Access**:
   - Navigate to the URL where you hosted the files
   - For full PWA functionality, use HTTPS

### Cloud Synchronization Setup

To enable cloud synchronization in your self-hosted instance, you need to set up API keys for the cloud providers.

#### Google Drive API Setup

1. **Create a Google Cloud Project**:

   - Go to the [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project
   - Note your Project ID

2. **Enable the Google Drive API**:

   - In your project, go to "APIs & Services" > "Library"
   - Search for "Google Drive API" and enable it

3. **Create OAuth Credentials**:

   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Set the application type to "Web application"
   - Add your app's domain to the "Authorized JavaScript origins"
   - Add your app's domain + "/oauth2callback" to "Authorized redirect URIs"
   - Save and note your Client ID and Client Secret

4. **API Key Creation**:
   - In the same Credentials page, click "Create Credentials" > "API Key"
   - Restrict the API key to Google Drive API only
   - Note the API key

#### Dropbox API Setup

1. **Create a Dropbox App**:

   - Go to the [Dropbox Developer Console](https://www.dropbox.com/developers/apps)
   - Click "Create app"
   - Choose "Scoped access" API
   - Choose "App folder" access type
   - Name your app and click "Create app"

2. **Configure Permissions**:

   - In the app settings, under "Permissions", select:
     - files.metadata.read
     - files.metadata.write
     - files.content.read
     - files.content.write

3. **Configure Redirect URIs**:

   - Add your app's domain to the "Redirect URIs" section
   - Example: `https://yourdomain.com`

4. **Get Your App Key**:
   - Note the App key (shown in the app settings page)
   - You can also generate an access token for testing

#### Integrating API Keys with the Application

1. **Create Config File**:
   - Create a file named `config.js` in the root directory
   - Use the following template:

```javascript
export const CONFIG = {
  GOOGLE_API_KEY: "YOUR_GOOGLE_API_KEY",
  GOOGLE_CLIENT_ID: "YOUR_GOOGLE_CLIENT_ID",
  DROPBOX_APP_KEY: "YOUR_DROPBOX_APP_KEY",
};
```

2. **Generate Config with Environment Variables** (alternative method):

   - Set environment variables:
     - GOOGLE_API_KEY
     - GOOGLE_CLIENT_ID
     - DROPBOX_APP_KEY
   - Run `node scripts/generateConfig.js` to create the config file

3. **Verify Configuration**:
   - Ensure the `config.js` file is properly loaded by the application
   - Test cloud sync functionality with each provider

## Troubleshooting Installation Issues

### PWA Not Installing

- Ensure you're using a compatible browser (Chrome, Edge, Safari 16.4+)
- Make sure the site is served over HTTPS
- Check if your device supports PWAs

### Cloud Sync Not Working

- Verify API keys are correctly entered in `config.js`
- Check browser console for any authentication errors
- Ensure redirect URIs are correctly configured in the developer consoles
- Test authentication flow to see specific error messages

### App Data Not Persisting

- Check if your browser is in private/incognito mode
- Ensure browser settings allow local storage and IndexedDB
- Check available storage space on your device

## Development Setup

If you want to contribute to the development of the MIND Diet Tracker:

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Set Up Git Hooks** (optional):

   - Copy `pre-commit.example` to `.git/hooks/pre-commit`
   - Make it executable: `chmod +x .git/hooks/pre-commit`

3. **Install Development Tools** (optional):

   - For version generation: `npm install`

4. **Local Development Server**:

   - You can use any simple HTTP server, e.g.:
     - Python: `python -m http.server 8000`
     - Node.js: `npx http-server`
     - VS Code Live Server extension

5. **Testing**:
   - Test across multiple devices and browsers
   - Use the developer testing features in the About dialog for date simulation
