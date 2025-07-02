## Using the Cloud for Cross-device Synchronization

The MIND Diet Tracker PWA supports optional cloud synchronization to keep your data consistent across multiple devices. This guide explains how to set up and use this feature.

## Overview

Cloud synchronization allows you to:

- Access your tracking data on multiple devices
- Automatically back up your data to the cloud
- Seamlessly continue tracking regardless of which device you use

**Important**: Cloud sync features are only available when the app is deployed in server-enabled mode. Client-only deployments (like the hosted demo) do not include cloud sync functionality.

If you're using the hosted demo or a client-only deployment, you can still use the app's import/export features to transfer data between devices manually.

## Supported Providers

Currently, the app supports two cloud storage providers:

1. **Google Drive**

   - Data is stored in your Google Drive account
   - Uses the AppData folder (not visible in your normal Drive file listing)
   - Requires a Google account

2. **Dropbox**
   - Data is stored in your Dropbox account
   - Uses the app's private folder
   - Requires a Dropbox account

## Architecture

The cloud synchronization system uses a server-side OAuth architecture for enhanced security and reliability:

- **Client**: The PWA handles data synchronization and file operations
- **Server**: Express.js server manages OAuth authentication flows
- **Security**: OAuth tokens are handled server-side, reducing client-side security risks
- **Reliability**: Automatic token refresh and error handling

### Server-Side OAuth Flow

The authentication process works as follows:

1. **Client Initiation**: User clicks "Connect" in the app
2. **Server Redirect**: App redirects to the server's OAuth endpoint (`/api/gdrive/auth` or `/api/dropbox/auth`)
3. **Provider Authentication**: Server redirects to the cloud provider's OAuth page
4. **User Authorization**: User grants permissions to the app
5. **Provider Callback**: Provider redirects back to the server with authorization code
6. **Token Exchange**: Server exchanges code for access and refresh tokens (client secrets never exposed)
7. **Client Return**: Server redirects back to the app with tokens
8. **Secure Storage**: App stores tokens locally for future use

This architecture provides several advantages over client-side OAuth:
- **Enhanced Security**: Client secrets are never exposed to the browser
- **Better Error Handling**: Centralized error management and user-friendly redirects
- **Token Management**: Server handles token refresh and validation
- **Provider Consistency**: Standardized OAuth flow across all providers

## Enabling Cloud Sync

### During First-Time Setup

The easiest way to enable cloud sync is during the initial setup wizard when you first use the app:

1. Open the app for the first time
2. Complete the setup wizard steps
3. When prompted about cloud sync, choose "Yes, enable cloud sync"
4. Select your preferred provider (Google Drive or Dropbox)
5. Click "Connect" and follow the authentication prompts
6. Complete the setup wizard

### From Settings (Existing Users)

If you've already completed the initial setup, you can enable cloud sync through Settings:

1. Open the app and click the "Menu" button (⋮) in the top navigation bar
2. Select "Settings" from the menu
3. In the Settings dialog, find the "Cloud Synchronization" section
4. Check the "Enable cloud sync" checkbox
5. Select your preferred provider (Google Drive or Dropbox)
6. Click the "Connect" button
7. Follow the authentication prompts for your selected provider
8. Once authenticated, the status will change to "Connected"

## Authentication Flow

The authentication process works as follows:

1. **Initiation**: User clicks "Connect" in the app
2. **Redirect**: App redirects to the server's OAuth endpoint
3. **Provider Auth**: Server redirects to the cloud provider's OAuth page
4. **Authorization**: User grants permissions to the app
5. **Callback**: Provider redirects back to the server with authorization code
6. **Token Exchange**: Server exchanges code for access and refresh tokens
7. **Return**: Server redirects back to the app with tokens
8. **Storage**: App stores tokens locally for future use

## Sync Behavior

Once enabled, cloud sync works as follows:

- **Automatic sync** occurs:

  - When the app is opened
  - When the device goes online after being offline
  - Periodically in the background (if the tab remains open)
  - Before the app is closed

- **Manual sync** can be triggered:
  - By clicking "Sync Now" in the Settings dialog
  - By selecting "Sync Now" from the main menu

## Token Management

The app automatically manages OAuth tokens:

- **Access Tokens**: Used for API calls, automatically refreshed when expired
- **Refresh Tokens**: Stored locally and used to obtain new access tokens
- **Automatic Refresh**: When an API call fails due to expired token, the app automatically refreshes it
- **Re-authentication**: If refresh fails, user is prompted to re-authenticate

## Conflict Resolution

If you make changes on multiple devices while offline, the app uses the following rules to resolve conflicts:

- For food counts, the higher value wins
- For date-related changes, the most recent change wins
- When a week is reset on one device but not another, the reset takes precedence

## Network Constraints

To conserve data usage, you can enable the "Sync only on Wi-Fi" option in Settings. When enabled, synchronization will only occur when connected to a Wi-Fi network.

## Privacy and Security

- All data is stored in your personal cloud account (Google Drive or Dropbox)
- The app does not have access to any other files in your cloud account
- OAuth tokens are handled securely through the server
- No data is transmitted to third-party servers beyond your chosen cloud provider
- All synchronization occurs directly between your device and your cloud account

## Troubleshooting

If you encounter synchronization issues:

1. **Check your internet connection**

   - Ensure your device is online
   - Try visiting other websites to verify connectivity

2. **Verify authentication**

   - Go to Settings and check the sync status
   - If it shows "Not connected," click "Connect" to re-authenticate
   - Check that the OAuth server is running (for self-hosted instances)

3. **Try a manual sync**

   - Click "Sync Now" in Settings
   - Check for any error messages

4. **Clear browser cache**

   - In some cases, clearing your browser cache can resolve sync issues
   - Note: This won't delete your tracking data if sync is enabled

5. **Re-authenticate**
   - Disable cloud sync and then re-enable it
   - Follow the authentication process again

6. **Check server logs** (for self-hosted instances)
   - Verify the OAuth server is running and accessible
   - Check server logs for authentication errors
   - Ensure environment variables are correctly configured

## Technical Setup (for Self-Hosting)

If you're self-hosting the MIND Diet Tracker app and want to enable cloud synchronization, you'll need to set up OAuth credentials for the cloud providers and configure the server.

### Server Configuration

The OAuth server requires the following environment variables:

```bash
# Required: Your domain (must be HTTPS for OAuth)
APP_BASE_URL=https://yourdomain.com

# Google OAuth (required for Google Drive sync)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Dropbox OAuth (required for Dropbox sync)
DROPBOX_CLIENT_ID=your_dropbox_app_key
DROPBOX_CLIENT_SECRET=your_dropbox_app_secret
```

### Google Drive Setup

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the Google Drive API
3. Create OAuth 2.0 credentials
4. Add your domain + "/api/gdrive/callback" to the authorized redirect URIs
5. Add these credentials to your server's environment variables

### Dropbox Setup

1. Create an app in the [Dropbox Developer Console](https://www.dropbox.com/developers)
2. Set the app permissions to allow file access to its own folder
3. Add your domain + "/api/dropbox/callback" to the redirect URIs
4. Add the app credentials to your server's environment variables

See the [Installation Guide](Installation-Guide) for detailed instructions on configuring cloud providers for self-hosting.
