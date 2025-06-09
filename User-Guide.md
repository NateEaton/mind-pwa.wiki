## Using the Application

This guide explains how to use the MIND Diet Tracker app to monitor your adherence to the MIND Diet principles.

## First Time Setup

When you first open the MIND Diet Tracker, you'll be guided through a setup wizard to configure your preferences for the best experience.

### Setup Wizard Steps

The setup wizard will walk you through:

1. **Welcome** - Introduction to the setup process
2. **First Day of Week** - Choose whether your week starts on Sunday or Monday
3. **Cloud Sync** - Decide whether to enable cloud synchronization
4. **Cloud Provider** (if sync enabled) - Choose between Google Drive or Dropbox
5. **Complete** - Finish setup and start using the app

### First Day of Week Selection

Choose which day you'd like your week to start on:
- **Sunday** (default) - Traditional week start
- **Monday** - ISO week standard

**Important:** If you've used this app on other devices, ensure this setting matches to maintain consistent data interpretation across devices.

### Cloud Sync Configuration

During setup, you can choose to:
- **Enable cloud sync** - Access data across devices with automatic backup
- **Keep data local only** - Store data only on the current device

If you enable cloud sync, you'll then choose a provider:
- **Google Drive** - Data stored in your Google Drive AppData folder
- **Dropbox** - Data stored in your Dropbox app folder

You can always change these settings later from the Settings menu.

## App Navigation

The app has four main areas accessible via the navigation bar:

- **Daily**: Record your daily food consumption
- **Weekly**: View your progress toward weekly targets
- **History**: Browse past weeks' data
- **Menu (⋮)**: Access additional options and settings

## Daily View

The Daily view is where you'll record your daily food consumption:

### Selecting the Date

- The Daily Tracker defaults to showing today's date.
- To select a different date, use the **date navigation bar** at the top of the screen.
    - This bar shows the days of the current week.
    - Tap the day you want to view or edit.

### Recording Servings

1. Find the food group you want to track.
2. Use the + and - buttons to adjust the count.
   - Alternatively, enter a number directly in the input field.
3. Counts automatically update in both daily totals and weekly totals.
4. Each food group lists either a target or a limit (per day or per week).
5. The weekly totals are shown in color-coded badges to left of the daily totals.
     - **Light Green**: In progress, below target/limit
     - **Dark Green**: Target met or exceeded
     - **Yellow**: Approaching limit
     - **Red**: Limit exceeded

### Viewing Serving Information

1. Tap the ⓘ icon next to any food group name.
2. A modal will appear with detailed serving size information and examples.
3. Click the X to close the modal when finished.

## Weekly View

The Weekly view shows your progress toward all food group targets. 
- The color-coded indicators of progress are as described above.
- The specific targets or limits are shown for each food group.

## History View

The History view allows you to browse your past tracking data:

### Navigating History

- Use the "Prev Week" and "Next Week" buttons to navigate between weeks.
- Alternatively, use the date picker to jump to a specific week.
- Each week displays with a date range header.

### Viewing Historical Data

- Past weeks display using the same format as Weekly view.
- Color coding shows how you did against targets and limits that week
  - **Green**: Target met or exceeded, or below limit
  - **Yellow**: Approached limit
  - **Red**: Target not met or limit exceeded

### Editing Historical Daily Details

If you need to correct a past entry:
1. Navigate to the desired week in the History view.
2. Click "Edit" next to the week's date.
3. Select the date you would like to edit.
4. Use the + and – buttons to make changes to the totals for any given day.

## Menu

### Menu Options

- Export Data - Create a backup of your tracking data.
- Import Data - Restore data from a previous backup.
- Sync Now - Manually trigger cloud synchronization (when enabled).
- Settings - Configure application options.
- User Guide - Opens this documentation for reference.
- About - View application version and developer information.

## Settings and Configuration

### Accessing Settings

1. Click the Menu button (⋮) in the top navigation bar.
2. Select "Settings" from the menu.
3. The Settings dialog will open with configuration options.

### Available Settings

- **First Day of Week** - Change which day your week starts on (Sunday or Monday).
- **Cloud Synchronization** - Enable/disable cloud sync and select providers.
- **Sync Options** - Configure sync behavior (Wi-Fi only mode, etc.).

**Note:** Many of these settings can be configured during the initial setup wizard when you first use the app.

## Cloud Synchronization

### Enabling Cloud Sync

1. Open the Settings dialog from the Menu (⋮).
2. In the Cloud Synchronization section, check "Enable cloud sync".
3. Select your preferred provider (Google Drive or Dropbox).
4. Click "Connect" to authenticate with your selected provider.
5. Follow the authentication prompts in the popup window.
6. Once authenticated, the status will show "Connected".

### Manual Sync

You can manually trigger synchronization at any time:

1. Open the Settings dialog.
2. Click "Sync Now" button.
3. Alternatively, select "Sync Now" from the main menu.

### Sync Status

The sync status is displayed in the Settings dialog:

- **Connected**: Sync is enabled and authenticated
- **Not connected**: Authentication required
- **Syncing...**: Sync is currently in progress
- **Offline**: Device is not connected to the internet

## Data Management

### Exporting Data

To back up your data or transfer to another device:

1. Click the Menu button (⋮).
2. Select "Export Data".
3. The app will generate a JSON file that downloads to your device.
4. Save this file in a secure location.

### Importing Data

To restore data from a backup:

1. Click the Menu button (⋮).
2. Select "Import Data".
3. Browse to the previously exported JSON file.
4. Confirm the import when prompted.
5. Your data will be restored.

The app intelligently handles different import scenarios:

- **Same day**: Replaces all current data with imported data
- **Same week**: Updates current week with imported data, preserving daily values
- **Past week**: Adds historical data while preserving current tracking

## Troubleshooting

### Common Issues and Solutions

#### App Installation Issues

1. **Can't Install the App**
   - Make sure you're using a supported browser (Chrome, Safari, Firefox, Edge)
   - Check that you have enough storage space on your device
   - Try clearing your browser cache and reloading the page
   - On iOS, make sure you're using Safari (other browsers may not support installation)

2. **App Not Working Offline**
   - Ensure you've opened the app at least once while online
   - Try closing all browser tabs/windows and reopening the app
   - If still not working, uninstall and reinstall the app

#### Data and Tracking Issues

1. **Daily Counts Not Saving**
   - Check if you're in private/incognito browsing mode (not supported)
   - Ensure your device has available storage space
   - Try refreshing the page
   - If using cloud sync, check your internet connection

2. **Weekly Totals Look Incorrect**
   - Verify the week start date shown at the top
   - Check individual daily entries for unexpected values
   - If numbers seem wrong, try the "Sync Now" option in the menu

#### Cloud Sync Issues

1. **Sync Not Working**
   - Check your internet connection
   - Verify you're signed in (check Settings)
   - Try the "Sync Now" option in the menu
   - If still not working, try disconnecting and reconnecting your cloud account

2. **Data Missing After Sync**
   - Check if you're signed in with the correct account
   - Try manual sync using "Sync Now"
   - Look in History view for your data
   - If needed, use the Import feature with your last backup

#### General Performance Issues

1. **App Running Slowly**
   - Try closing other browser tabs/applications
   - Clear your browser cache
   - Check your device's available storage
   - If installed as an app, try uninstalling and reinstalling

2. **App Freezing or Crashing**
   - Refresh the page
   - Check your device's available memory
   - Try closing and reopening the app
   - If persistent, uninstall and reinstall the app

### When to Contact Support

If you've tried the solutions above and still have issues:

1. Note exactly what you were doing when the problem occurred
2. Take screenshots if possible
3. Note your device type and browser
4. Email the developer with these details

### Data Recovery Options

If you lose access to your data:

1. **If using cloud sync:**
   - Sign in on another device
   - Use "Sync Now" to retrieve your data
   
2. **If you have a backup:**
   - Use the Import feature from the menu
   - Select your backup file
   
3. **If no backup or sync:**
   - Check the History view
   - Look for any remaining data in Weekly view
   - Start fresh if needed
