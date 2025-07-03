## Installing the Application

This guide provides detailed instructions for installing and setting up the MIND Diet Tracker application.

## For End Users

If you want to use the MIND Diet Tracker app, you have several options:

### Option 1: Use the Hosted Demo (Recommended for Most Users)

The easiest way to try the app is through the hosted demo:
- **URL**: [https://mind-pwa-fawn.vercel.app/](https://mind-pwa-fawn.vercel.app/)
- **Features**: Complete MIND Diet tracking, local data storage, import/export
- **Limitations**: No cloud sync (client-only deployment)
- **No Setup Required**: Just open the URL and start using

### Option 2: Install as a PWA

You can install the app on your device for offline use:

#### Mobile Installation
- **iOS**: Open Safari, navigate to the app URL, tap Share → "Add to Home Screen"
- **Android**: Open Chrome, navigate to the app URL, tap Menu → "Add to Home Screen"

#### Desktop Installation
- **Chrome/Edge**: Look for the install icon in the address bar
- **Firefox**: Click the install icon in the address bar

### Option 3: Self-Hosted Instance

If you have access to a self-hosted instance (provided by your organization or community), simply navigate to the provided URL and follow the setup wizard.

## For Developers and Self-Hosting

If you want to host your own instance of the MIND Diet Tracker, follow the instructions below.

## Self-Hosting Setup

This section is for developers or users who want to host their own instance of the MIND Diet Tracker.

### Deployment Modes

The MIND Diet Tracker supports two deployment modes:

1. **Client-Only Mode**: Lightweight build without cloud sync features, perfect for static hosting or NAS deployment
2. **Server-Enabled Mode**: Full-featured build with cloud sync capabilities, requires backend OAuth server

Choose the mode that best fits your needs:
- **Use Client-Only Mode** if you don't need cloud sync or want to deploy to static hosting platforms
- **Use Server-Enabled Mode** if you want full cloud sync functionality with Google Drive or Dropbox

### Option 1: Docker Deployment (Recommended)

The easiest way to self-host the MIND Diet Tracker is using Docker, which handles both the client and server components automatically.

#### Prerequisites

- Docker and Docker Compose installed
- Domain name with HTTPS support (required for OAuth callbacks in server mode)
- Basic knowledge of Docker commands

#### Step-by-Step Setup

> **Note on Volume Paths:** The provided deployment scripts and `docker-compose.yml` files use volume paths (e.g., `/volume1/web/...`) configured for a Synology NAS environment. You may need to adjust these paths to match your server's directory structure.

1. **Get the Code:**
   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Choose Deployment Mode:**

   **For Client-Only Mode:**
   ```bash
   # Build and deploy client-only version
   ./deploy-client.sh
   
   # Start client-only nginx container
   ./start-client-only.sh
   ```

   **For Server-Enabled Mode:**
   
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

   Then deploy:
   ```bash
   # Build with server features enabled
   ./deploy-server.sh
   
   # Start server containers
   ./start-server.sh
   ```

3. **Access the Application:**
   - Navigate to your domain to access the app
   - Client-only mode: Available on port 8080
   - Server-enabled mode: The server will be available on port 3000 (internal), with Nginx serving the client files and proxying OAuth requests

#### Docker Configuration Details

The `docker-compose.yml` file sets up:
- **Client**: Served by Nginx on port 8080
- **Server**: Node.js OAuth server on port 3000
- **Nginx**: Reverse proxy that serves static files and forwards OAuth requests

### Option 2: Traditional Web Server Deployment

For users who prefer traditional web server deployment or cannot use Docker.

#### Prerequisites

- A web server capable of serving static files (Apache, Nginx, etc.)
- Node.js (version 18 or higher) for the OAuth server (server mode only)
- Domain name with HTTPS support
- Basic knowledge of web server configuration

#### Step-by-Step Setup

1. **Get the Code:**
   ```bash
   git clone https://github.com/NateEaton/mind-pwa.git
   cd mind-pwa
   ```

2. **Choose Deployment Mode:**

   **For Client-Only Mode:**
   ```bash
   # Build client-only version
   ./deploy-client.sh
   
   # Copy built files to your web server
   cp -r client/dist/* /path/to/your/web/root/
   ```

   **For Server-Enabled Mode:**
   
   Set up the OAuth server:
   ```bash
   cd server
   npm install
   ```

   Configure environment variables by creating a `.env` file in the project root:
   ```bash
   APP_BASE_URL=https://yourdomain.com
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   DROPBOX_CLIENT_ID=your_dropbox_app_key
   DROPBOX_CLIENT_SECRET=your_dropbox_app_secret
   PORT=3000
   ```

   Build and deploy:
   ```bash
   # Build with server features enabled
   ./deploy-server.sh
   
   # Copy built files to your web server
   cp -r client/dist/* /path/to/your/web/root/
   ```

3. **Configure Web Server (Server Mode Only):**
   
   Configure your web server to proxy OAuth requests to the Node.js server. For Nginx:
   ```nginx
   server {
       listen 443 ssl;
       server_name yourdomain.com;
       
       # Serve static files
       location / {
           root /path/to/your/web/root;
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

4. **Start the Server (Server Mode Only):**
   ```bash
   cd server
   npm start
   ```

5. **Access the Application:**
   - Navigate to your domain to access the app
   - For server mode, ensure the OAuth server is running and accessible

### Environment Variable Handling

The application uses different environment variable handling for client and server components:

#### Client Environment Variables (Vite)

The client uses Vite for build tooling and environment variable handling:

- **Vite Configuration**: `client/vite.config.js` loads environment variables from the project root
- **Variable Access**: Client code accesses variables via `import.meta.env.VITE_*`
- **Build Process**: Vite automatically replaces environment variables during build
- **Configuration**: `client/src/config.js` makes Vite environment variables available to the app

**Key Client Variables:**
- `VITE_SERVER_FEATURES_ENABLED`: Controls whether cloud sync features are included in the build
- `VITE_DEV_MODE`: Enables development mode features
- `VITE_APP_BASE_URL`: Base URL for the application

#### Server Environment Variables (Node.js)

The server uses standard Node.js environment variable handling:

- **Direct Access**: Server code accesses variables via `process.env.*`
- **Loading**: Environment variables are loaded from `.env` file in the project root
- **Configuration**: No additional configuration needed beyond the `.env` file

**Note**: Server environment variables are only required when deploying in server-enabled mode.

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
| `VITE_SERVER_FEATURES_ENABLED` | No | Enable cloud sync features (default: false) | `true` |
| `VITE_DEV_MODE` | No | Development mode (default: false) | `false` |
| `VITE_APP_BASE_URL` | No | Base URL for the application | `https://yourdomain.com` |
| `APP_BASE_URL` | Yes* | Your domain with HTTPS | `https://yourdomain.com` |
| `GOOGLE_CLIENT_ID` | Yes* | Google OAuth client ID | `123456789-abc...` |
| `GOOGLE_CLIENT_SECRET` | Yes* | Google OAuth client secret | `GOCSPX-abc...` |
| `DROPBOX_CLIENT_ID` | Yes* | Dropbox app key | `abc123def456` |
| `DROPBOX_CLIENT_SECRET` | Yes* | Dropbox app secret | `abc123def456` |
| `PORT` | No | Server port (default: 3000) | `3000` |
| `NODE_ENV` | No | Environment (default: development) | `production` |

*Required only for server-enabled mode with cloud synchronization

> **Note on Base URLs:** `APP_BASE_URL` is used by the Node.js server for OAuth redirects. The client-side build process uses the corresponding `VITE_APP_BASE_URL`. In a server-enabled deployment, both should be set to your application's public domain (e.g., `https://yourdomain.com`).

### Deployment Platform Guides

#### Static Hosting Platforms (Client-Only)

**Vercel/Netlify:**
- Build Command: `npm run build`
- Output Directory: `client/dist`
- Root Directory: `client`
- Environment Variables: Set `VITE_SERVER_FEATURES_ENABLED=false`

**GitHub Pages:**
- Build the client-only version locally first
- Upload contents of `client/dist` to your repository
- Enable GitHub Pages in repository settings

#### NAS/Home Server (Client-Only)

**Synology NAS:**
- Use the provided deployment scripts: `./deploy-client.sh`
- Files are automatically copied to `/volume1/web/mind-pwa-deploy/`
- Configure your NAS web server to serve from this directory

**Docker (Client-Only):**
```bash
./deploy-client.sh
./start-client-only.sh
```

#### Full-Stack Deployment (Server-Enabled)

**Docker Compose (Recommended):**
```bash
./deploy-server.sh
./start-server.sh
```

**Traditional VPS:**
- Follow the traditional web server deployment instructions above
- Ensure HTTPS is configured for OAuth functionality
- Set up proper firewall rules for ports 80, 443, and 3000

## Security and Privacy

### Data Storage and Privacy

The MIND Diet Tracker is designed with privacy as a core principle:

#### Local Data Storage
- **Default Behavior**: All data is stored locally on your device by default
- **No Account Required**: You can use the app without creating any accounts
- **No Data Transmission**: No personal data is sent to external servers unless you explicitly enable cloud sync

#### Cloud Synchronization (Optional)
- **Your Data, Your Control**: Cloud sync is completely optional and disabled by default
- **Personal Cloud Storage**: If enabled, data is stored in your personal cloud account (Google Drive or Dropbox)
- **Limited Access**: The app only accesses the specific app folder in your cloud account
- **No Third-Party Access**: Data is never shared with third parties beyond your chosen cloud provider

#### OAuth Security
- **Server-Side Token Exchange**: OAuth client secrets are never exposed to your browser
- **Secure Token Storage**: Authentication tokens are stored locally and handled securely
- **Automatic Token Refresh**: Tokens are automatically refreshed when needed
- **No Persistent Server Storage**: The server does not store your data or tokens

#### Privacy Features
- **No Analytics**: The app does not collect usage analytics or tracking data
- **No Advertising**: No ads or tracking scripts are included
- **Open Source**: The complete source code is available for review
- **Local Processing**: All data processing happens on your device

### Security Considerations for Self-Hosting

If you're self-hosting the application:

#### HTTPS Requirements
- **Production Requirement**: OAuth providers require HTTPS in production
- **SSL Certificate**: Ensure you have a valid SSL certificate for your domain
- **Secure Headers**: The application includes security headers for enhanced protection

#### Environment Variables
- **Secure Storage**: Store OAuth credentials securely in environment variables
- **No Hardcoding**: Never hardcode sensitive credentials in the source code
- **Access Control**: Limit access to your server and environment configuration

#### Network Security
- **Firewall Configuration**: Configure firewalls to allow only necessary ports
- **Regular Updates**: Keep your server and dependencies updated
- **Monitoring**: Monitor server logs for unusual activity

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

