## Installing the Application

This guide provides detailed instructions for installing and setting up the MIND Diet Tracker application, both for end users and for developers who want to self-host the application.

## End User Installation

As a Progressive Web App (PWA), the MIND Diet Tracker can be used directly in your browser or installed on your device for offline use.

### Browser Access

1. Open any modern web browser (Chrome, Firefox, Safari, Edge)
2. Navigate to the app URL
3. Complete the first-time setup wizard to configure your preferences
4. Start using the app immediately

### Mobile Device Installation

#### For iOS Devices:

1. Open Safari and navigate to the app URL
2. Tap the Share icon (square with up arrow) at the bottom of the screen
3. Scroll down and tap "Add to Home Screen"
4. Give the app a name (or keep the default) and tap "Add"
5. The app icon will appear on your home screen
6. When you first open the app, complete the setup wizard to configure your preferences

#### For Android Devices:

1. Open Chrome and navigate to the app URL
2. Tap the menu button (⋮) in the upper right corner
3. Tap "Add to Home Screen" or "Install App"
4. Follow the prompts to complete installation
5. The app icon will appear on your home screen
6. When you first open the app, complete the setup wizard to configure your preferences

### Desktop Installation

1. Open Chrome, Edge, or another compatible browser
2. Navigate to the app URL
3. Look for the install icon in the address bar (often appears as a "+" or computer icon)
4. Click the icon and follow the prompts to install
5. The app will open in its own window and be available from your Start menu/Applications folder
6. When you first open the app, complete the setup wizard to configure your preferences

## Self-Hosting Setup

This section is for developers or users who want to host their own instance of the MIND Diet Tracker.

### Option 1: Docker Deployment (Recommended)

The easiest way to self-host the MIND Diet Tracker is using Docker, which handles both the client and server components automatically.

#### Prerequisites

- Docker and Docker Compose installed
- Domain name with HTTPS support (required for OAuth callbacks)
- Basic knowledge of Docker commands

#### Step-by-Step Setup

1. **Get the Code:**
   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Configure Environment Variables:**
   
   Create a `.env` file in the project root with the following variables:
   ```bash
   # Required: Your domain (must be HTTPS for OAuth)
   APP_BASE_URL=https://yourdomain.com
   
   # Google OAuth (required for Google Drive sync)
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   
   # Dropbox OAuth (required for Dropbox sync)
   DROPBOX_CLIENT_ID=your_dropbox_app_key
   DROPBOX_CLIENT_SECRET=your_dropbox_app_secret
   
   # Optional: Development mode
   VITE_DEV_MODE=false
   NODE_ENV=production
   ```

3. **Deploy with Docker:**
   ```bash
   docker-compose up -d
   ```

4. **Access the Application:**
   - Navigate to your domain to access the app
   - The server will be available on port 3000 (internal)
   - Nginx will serve the client files and proxy OAuth requests to the server

#### Docker Configuration Details

The `docker-compose.yml` file sets up:
- **Client**: Served by Nginx on port 8080
- **Server**: Node.js OAuth server on port 3000
- **Nginx**: Reverse proxy that serves static files and forwards OAuth requests

### Option 2: Traditional Web Server Deployment

For users who prefer traditional web server deployment or cannot use Docker.

#### Prerequisites

- A web server capable of serving static files (Apache, Nginx, etc.)
- Node.js (version 18 or higher) for the OAuth server
- Domain name with HTTPS support
- Basic knowledge of web server configuration

#### Step-by-Step Setup

1. **Get the Code:**
   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Set Up the OAuth Server:**
   ```bash
   cd server
   npm install
   ```

3. **Configure Environment Variables:**
   
   Create a `.env` file in the server directory:
   ```bash
   APP_BASE_URL=https://yourdomain.com
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   DROPBOX_CLIENT_ID=your_dropbox_app_key
   DROPBOX_CLIENT_SECRET=your_dropbox_app_secret
   PORT=3000
   ```

4. **Deploy Client Files:**
   - Copy all files from the `client/` directory to your web server's document root
   - Ensure the files are accessible via HTTPS

5. **Configure Web Server Proxy:**
   
   Configure your web server to proxy OAuth requests to the Node.js server. For Nginx:
   ```nginx
   server {
       listen 443 ssl;
       server_name yourdomain.com;
       
       # Serve static files
       location / {
           root /path/to/client/files;
           try_files $uri $uri/ /index.html;
       }
       
       # Proxy OAuth requests to Node.js server
       location /api/ {
           proxy_pass http://localhost:3000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

6. **Start the Server:**
   ```bash
   cd server
   npm start
   ```

7. **Access the Application:**
   - Navigate to your domain to access the app
   - Ensure the OAuth server is running and accessible

### Environment Variable Handling

The application uses different environment variable handling for client and server components:

#### Client Environment Variables (Vite)

The client uses Vite for build tooling and environment variable handling:

- **Vite Configuration**: `client/vite.config.js` loads environment variables from the project root
- **Variable Access**: Client code accesses variables via `import.meta.env.VITE_*`
- **Build Process**: Vite automatically replaces environment variables during build
- **Configuration**: `client/src/config.js` makes Vite environment variables available to the app

#### Server Environment Variables (Node.js)

The server uses standard Node.js environment variable handling:

- **Direct Access**: Server code accesses variables via `process.env.*`
- **Loading**: Environment variables are loaded from `.env` file in the project root
- **Configuration**: No additional configuration needed beyond the `.env` file

### Cloud Provider API Setup

To enable cloud synchronization, you need to set up API credentials for the cloud providers.

#### Google Drive API Setup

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
   - Add your app's domain to the "Authorized JavaScript origins"
   - Add your app's domain + "/api/gdrive/callback" to "Authorized redirect URIs"
   - Save and note your Client ID and Client Secret

#### Dropbox API Setup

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
   - Add your app's domain + "/api/dropbox/callback" to the "Redirect URIs" section
   - Example: `https://yourdomain.com/api/dropbox/callback`

4. **Get Your App Credentials:**
   - Note the App key (Client ID) and App secret (Client Secret)
   - These are shown in the app settings page

### Environment Variables Reference

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `APP_BASE_URL` | Yes | Your domain with HTTPS | `https://yourdomain.com` |
| `GOOGLE_CLIENT_ID` | Yes* | Google OAuth client ID | `123456789-abc...` |
| `GOOGLE_CLIENT_SECRET` | Yes* | Google OAuth client secret | `GOCSPX-abc...` |
| `DROPBOX_CLIENT_ID` | Yes* | Dropbox app key | `abc123def456` |
| `DROPBOX_CLIENT_SECRET` | Yes* | Dropbox app secret | `abc123def456` |
| `PORT` | No | Server port (default: 3000) | `3000` |
| `NODE_ENV` | No | Environment (default: development) | `production` |
| `VITE_DEV_MODE` | No | Development mode (default: false) | `false` |

*Required only if you want to enable cloud synchronization

## Troubleshooting Installation Issues

### PWA Not Installing

- Ensure you're using a compatible browser (Chrome, Edge, Safari 16.4+)
- Make sure the site is served over HTTPS
- Check if your device supports PWAs

### OAuth Authentication Issues

- Verify all environment variables are correctly set
- Ensure your domain is properly configured in the OAuth provider settings
- Check that redirect URIs match exactly (including protocol and path)
- Verify the server is running and accessible
- Check server logs for detailed error messages

### Cloud Sync Not Working

- Verify API credentials are correctly entered in environment variables
- Check browser console for any authentication errors
- Ensure redirect URIs are correctly configured in the developer consoles
- Test authentication flow to see specific error messages
- Verify the OAuth server is running and accessible

### App Data Not Persisting

- Check if your browser is in private/incognito mode
- Ensure browser settings allow local storage and IndexedDB
- Check available storage space on your device

### Docker Issues

- Ensure Docker and Docker Compose are properly installed
- Check that all environment variables are set in the `.env` file
- Verify the domain is accessible and HTTPS is configured
- Check Docker logs: `docker-compose logs server`

### Traditional Server Issues

- Ensure Node.js version 18 or higher is installed
- Verify the server is running: `npm start` in the server directory
- Check that the web server proxy configuration is correct
- Verify firewall settings allow the server port

