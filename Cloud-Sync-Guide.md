## Using the Cloud for Cross-device Synchronization

The MIND Diet Tracker PWA supports optional cloud synchronization to keep your data consistent across multiple devices. This guide explains how to set up and use this feature.

## Overview

Cloud synchronization allows you to:

- Access your tracking data on multiple devices
- Automatically back up your data to the cloud
- Seamlessly continue tracking regardless of which device you use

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
- No data is transmitted to third-party servers
- All synchronization occurs directly between your device and your cloud account

## Troubleshooting

If you encounter synchronization issues:

1. **Check your internet connection**

   - Ensure your device is online
   - Try visiting other websites to verify connectivity

2. **Verify authentication**

   - Go to Settings and check the sync status
   - If it shows "Not connected," click "Connect" to re-authenticate

3. **Try a manual sync**

   - Click "Sync Now" in Settings
   - Check for any error messages

4. **Clear browser cache**

   - In some cases, clearing your browser cache can resolve sync issues
   - Note: This won't delete your tracking data if sync is enabled

5. **Re-authenticate**
   - Disable cloud sync and then re-enable it
   - Follow the authentication process again

## Technical Setup (for Self-Hosting)

If you're self-hosting the MIND Diet Tracker app and want to enable cloud synchronization, you'll need to set up API keys for the cloud providers:

### Google Drive Setup

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the Google Drive API
3. Create OAuth 2.0 credentials
4. Add these credentials to your app's `config.js` file

### Dropbox Setup

1. Create an app in the [Dropbox Developer Console](https://www.dropbox.com/developers)
2. Set the app permissions to allow file access to its own folder
3. Generate an API key
4. Add this API key to your app's `config.js` file

See the [Installation Guide](Installation-Guide) for detailed instructions on configuring cloud providers for self-hosting.
