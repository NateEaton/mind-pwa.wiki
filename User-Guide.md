## Using the Application

This guide explains how to use the MIND Diet Tracker app to monitor your adherence to the MIND Diet principles.

## First Time Setup

When you first open the MIND Diet Tracker, you'll be guided through a setup wizard to configure your preferences.

### Setup Wizard Steps

The setup wizard will walk you through:

- **Welcome** - Introduction to the setup process
- **First Day of Week** - Choose whether your week starts on Sunday or Monday
- **Appearance** - Select your preferred theme (light, dark, or auto)
- **Cloud Sync** - Decide whether to enable cloud synchronization (server-enabled deployments only)
- **Cloud Provider** (if sync enabled) - Choose between Google Drive or Dropbox
- **Complete** - Finish setup and start using the app

### Welcome

The welcome step introduces you to the setup process.

**Actions**: Click "Get Started" to proceed.

### First Day of Week

Choose which day your week starts on, which affects how your weekly tracking is organized.

**Options**:
- **Sunday** (default) - Traditional week start
- **Monday** - ISO standard week start

**Important**: If you use this app on multiple devices, ensure this setting matches across all devices.

**Actions**: Select your preferred option and click "Continue".

### Appearance

Choose your preferred theme for the app interface.

**Options**:
- **Light Theme** - Bright interface with dark text
- **Dark Theme** - Dark interface with light text
- **Auto (Follow System)** - Automatically matches your device's system theme

**Actions**: Select your preferred theme and click "Continue".

### Cloud Sync

Decide whether to enable cloud synchronization to access your data across multiple devices.

**Note**: This step only appears in server-enabled deployments.

**Options**:
- **Yes, enable cloud sync** - Proceed to provider selection
- **No, keep my data local only** - Data stays only on this device

**Actions**: Select your preference and click "Continue".

### Cloud Provider (Server-Enabled Deployments Only)

Select which cloud storage provider to use for synchronization.

**Supported Providers**:
- **Google Drive**: Data stored in your Google Drive AppData folder
- **Dropbox**: Data stored in your Dropbox app folder

**Actions**: Select your preferred provider and click "Connect" to authenticate.

### Complete

Confirms that your setup is complete and shows your cloud sync connection status (if enabled).

**Actions**: Click "Start Using App" to begin tracking.

### Starting Fresh

If you want to run the setup wizard again:
1. Clear your browser's local storage for the app domain
2. Reload the app - the setup wizard will run again

## App Navigation

The app has four main areas accessible via the navigation bar:

- **Daily**: Record your daily food consumption
- **Weekly**: View your progress toward weekly targets
- **History**: Browse past weeks' data
- **Menu (⋮)**: Access additional options and settings

## Daily View

The Daily view is where you'll record your daily food consumption:

### Selecting the Date

- The Daily Tracker defaults to showing today's date
- To select a different date, use the **date navigation bar** at the top of the screen
- This bar shows the days of the current week
- Tap the day you want to view or edit

### Recording Servings

1. Find the food group you want to track
2. Use the + and - buttons to adjust the count
   - Alternatively, enter a number directly in the input field
3. Counts automatically update in both daily totals and weekly totals
4. Each food group lists either a target or a limit (per day or per week)
5. The weekly totals are shown in color-coded badges to left of the daily totals:
   - **Light Green**: In progress, below target/limit
   - **Dark Green**: Target met or exceeded
   - **Yellow**: Approaching limit
   - **Red**: Limit exceeded

>Note: The badge color updates dynamically. It calculates if you are on track based on a pro-rated target for the current day of the week, not just the final weekly goal.

### Viewing Serving Information

1. Tap the ⓘ icon next to any food group name
2. A modal will appear with detailed serving size information and examples
3. Click the X to close the modal when finished

## Weekly View

The Weekly view shows your progress toward all food group targets:

### Understanding the Weekly Summary

- **Color-coded progress indicators**: Same color scheme as the Daily view badges
- **Target vs. actual counts**: Shows your current weekly totals compared to targets
- **Visual progress bars**: Quick visual reference for how close you are to each target
- **Limit warnings**: Clear indicators when you're approaching or exceeding recommended limits

### Weekly Targets and Limits

The Weekly view displays the specific targets or limits for each food group:

**Foods to Encourage (targets to meet or exceed)**:
- Leafy Greens: 6+ servings per week
- Other Vegetables: 14+ servings per week  
- Berries: 5+ servings per week
- Whole Grains: 21+ servings per week
- Nuts: 5+ servings per week
- Beans/Legumes: 3+ servings per week
- Fish: 1+ servings per week
- Poultry: 2+ servings per week
- Olive Oil: 14+ servings per week

**Foods to Limit (stay below these amounts)**:
- Red Meat: Less than 4 servings per week
- Butter/Margarine: Less than 7 servings per week
- Cheese: Less than 1 serving per week
- Pastries & Sweets: Minimize consumption
- Fried & Fast Food: Less than 1 serving per week

### Reading Your Progress

- **Green indicators**: You're meeting targets or staying below limits - great job!
- **Yellow indicators**: You're close to limits - be mindful of choices for the rest of the week
- **Red indicators**: You've exceeded limits or fallen short of targets - consider adjustments

## History View

The History view allows you to browse your past tracking data:

### Navigating History

- Use the "Prev Week" and "Next Week" buttons to navigate between weeks
- Alternatively, use the date picker to jump to a specific week
- Each week displays with a date range header

### Viewing Historical Data

- Past weeks display using the same format as Weekly view
- Color coding shows how you did against targets and limits that week:
  - **Green**: Target met or exceeded, or below limit
  - **Yellow**: Approached limit
  - **Red**: Target not met or limit exceeded

### Editing Historical Daily Details

If you need to correct a past entry:
1. Navigate to the desired week in the History view
2. Click "Edit" next to the week's date
3. Select the date you would like to edit
4. Use the + and – buttons to make changes to the totals for any given day

## Menu

### Menu Options

- **Export Data** - Create a backup of your tracking data
- **Import Data** - Restore data from a previous backup
- **Sync Now** - Manually trigger cloud synchronization (server-enabled deployments only)
- **Settings** - Configure application options
- **User Guide** - Opens this documentation for reference
- **About** - View application version and developer information

## Settings and Configuration

### Accessing Settings

1. Click the Menu button (⋮) in the top navigation bar
2. Select "Settings" from the menu
3. The Settings dialog will open with configuration options

### Available Settings

- **Appearance** - Choose your preferred theme (light, dark, or auto)
- **Cloud Synchronization** - Enable/disable cloud sync and select providers (server-enabled deployments only)
- **Sync Options** - Configure sync behavior like Wi-Fi only mode (server-enabled deployments only)

## Cloud Synchronization

**Note**: Cloud synchronization features are only available in server-enabled deployments. If you're using a client-only deployment (like the hosted demo), these features will not be available and you can use the import/export features instead for data portability.

For detailed information about cloud synchronization setup and troubleshooting, see the [Cloud Sync Guide](Cloud-Sync-Guide).

### Enabling Cloud Sync (Server-Enabled Deployments Only)

1. Open the Settings dialog from the Menu (⋮)
2. In the Cloud Synchronization section, check "Enable cloud sync"
3. Select your preferred provider (Google Drive or Dropbox)
4. Click "Connect" to authenticate with your selected provider
5. Follow the authentication prompts in the popup window
6. Once authenticated, the status will show "Connected"

### Manual Sync

You can manually trigger synchronization at any time:

1. Open the Settings dialog
2. Click "Sync Now" button
3. Alternatively, select "Sync Now" from the main menu

### Sync Status

The sync status is displayed in the Settings dialog:

- **Connected**: Sync is enabled and authenticated
- **Not connected**: Authentication required
- **Syncing...**: Sync is currently in progress
- **Offline**: Device is not connected to the internet

## Data Management

### Exporting Data

To back up your data or transfer to another device:

1. Click the Menu button (⋮)
2. Select "Export Data"
3. The app will generate a JSON file that downloads to your device
4. Save this file in a secure location

### Importing Data

To restore data from a backup:

1. Click the Menu button (⋮)
2. Select "Import Data"
3. Browse to the previously exported JSON file
4. Confirm the import when prompted
5. Your data will be restored

The app intelligently handles different import scenarios:

- **Same day**: Replaces all current data with imported data
- **Same week**: Updates current week with imported data, preserving daily values
- **Past week**: Adds historical data while preserving current tracking

## Troubleshooting

### Installation & Setup

**Can't Install the App**
- Use a supported browser (Chrome, Safari, Firefox, Edge)
- Clear browser cache and check available storage space
- On iOS, use Safari (other browsers may not support installation)

**App Not Working Offline**
- Ensure you've visited the app at least once while online
- Close all browser tabs/windows and reopen the app
- If still not working, uninstall and reinstall the app

### Data & Tracking

**Daily Counts Not Saving**
- Exit private/incognito browsing mode (not supported)
- Check available device storage space
- Refresh the page or check internet connection

**Sync Not Working (Server-Enabled Deployments)**
- Check internet connection and verify you're signed in (Settings)
- Try "Sync Now" from menu or Settings
- If still not working, disconnect and reconnect your cloud account

### Performance

**App Running Slowly or Freezing**
- Close other browser tabs and applications
- Clear browser cache and check available storage
- Refresh the page or restart the app
- If persistent, uninstall and reinstall the app