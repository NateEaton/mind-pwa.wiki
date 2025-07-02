## Configuring the App on First Run

The MIND Diet Tracker includes a setup wizard that runs automatically when you first use the app. This guide provides detailed information about each step of the setup process.

## When the Setup Wizard Runs

The setup wizard will automatically appear when:
- You open the app for the first time on a new device
- The app detects that initial setup has not been completed
- You've cleared your browser data and the app no longer recognizes your previous setup

## Setup Wizard Steps

### Step 1: Welcome

The welcome step introduces you to the setup process and explains that you'll be configuring preferences for the best experience with the app.

**Actions**: Click "Get Started" to proceed to the first configuration step.

### Step 2: First Day of Week

This step allows you to choose which day your week starts on, which affects how your weekly tracking is organized and displayed.

**Options**:
- **Sunday** (default) - Traditional week start, common in North America
- **Monday** - ISO standard week start, common in Europe and other regions

**Important Considerations**:
- If you've used this app on other devices, ensure this setting matches across all devices
- Mismatched settings can affect how historical data is interpreted
- This setting determines when your weekly totals reset to zero

**Actions**: Select your preferred option and click "Continue".

### Step 3: Cloud Sync

This step asks whether you want to enable cloud synchronization to access your data across multiple devices and keep it backed up.

**Benefits of Cloud Sync**:
- Access your data on multiple devices (phone, tablet, computer)
- Automatic backup of your tracking data
- Seamless experience when switching between devices

**Options**:
- **Yes, enable cloud sync** - Proceed to provider selection
- **No, keep my data local only** - Data stays only on this device

**Note**: You can always enable cloud sync later from the Settings menu if you choose not to enable it during setup.

**Important**: Cloud sync features are only available when the app is deployed in server-enabled mode. If you're using a client-only deployment (like the hosted demo), this step will be skipped automatically.

**Actions**: Select your preference and click "Continue".

### Step 4: Cloud Provider (Conditional)

This step only appears if you chose to enable cloud sync in the previous step. You'll select which cloud storage provider to use.

**Supported Providers**:

- **Google Drive**
  - Data stored in your Google Drive AppData folder
  - Not visible in your regular Drive file listing
  - Requires Google account authentication

- **Dropbox**
  - Data stored in your Dropbox app folder
  - Accessible only by the MIND Diet Tracker app
  - Requires Dropbox account authentication

**Authentication Process**:
- After selecting a provider and clicking "Connect", you'll be redirected to authenticate
- **Google Drive**: Opens a popup window for authentication
- **Dropbox**: Redirects to Dropbox authentication page
- After successful authentication, you'll return to the setup wizard

**Actions**: Select your preferred provider and click "Connect" to begin authentication.

### Step 5: Complete

The final step confirms that your setup is complete and shows the status of your configuration.

**Setup Summary**:
- Confirms your first day of week setting
- Shows cloud sync status (enabled/disabled)
- If cloud sync is enabled, shows connection status with your chosen provider

**Possible Connection Messages**:
- "Successfully connected to [Provider]!" - Everything is working correctly
- "Failed to connect to [Provider]" - Authentication didn't complete successfully
- "Cloud sync setup was not completed" - You can finish setup later from Settings

**Actions**: Click "Start Using App" to close the setup wizard and begin tracking.

## Troubleshooting Setup Issues

### Cloud Authentication Problems

**Google Drive Issues**:
- Ensure popups are allowed for the app domain
- Check that you're signed in to the correct Google account
- Try clearing browser cache and attempting setup again

**Dropbox Issues**:
- Ensure you complete the authentication on the Dropbox page
- Check that you're signed in to the correct Dropbox account
- If redirected back to setup too quickly, try the process again

### Setup Wizard Not Appearing

If the setup wizard doesn't appear when you expect it to:
- Clear your browser's local storage and reload the app
- Check if you're in private/incognito browsing mode (not fully supported)
- Ensure you're using a supported browser (Chrome, Firefox, Safari, Edge)

### Incomplete Setup

If you close the setup wizard before completion:
- The wizard will reappear the next time you open the app
- Previously selected settings within the same session are usually preserved
- You can complete the setup process at any time

## Post-Setup Configuration

After completing the setup wizard, you can modify any of these settings:

- **First Day of Week**: Change in Settings > General
- **Cloud Sync**: Enable/disable in Settings > Cloud Synchronization
- **Cloud Provider**: Change provider in Settings > Cloud Synchronization

## Privacy and Data Handling

During setup:
- No personal data is transmitted until you choose to enable cloud sync
- Local preferences are stored in your browser's local storage
- Cloud authentication tokens are stored securely in your browser
- The app only accesses the specific folders/areas of your cloud account needed for data sync

## Starting Fresh

If you want to run the setup wizard again:
1. Go to Settings and disable cloud sync (if enabled)
2. Clear your browser's local storage for the app domain
3. Reload the app - the setup wizard will run again 