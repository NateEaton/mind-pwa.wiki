## Using the Application

This guide explains how to use the MIND Diet Tracker app to monitor your adherence to the MIND Diet principles.

## App Navigation

The app has four main areas accessible via the navigation bar:

- **Daily**: Record your daily food consumption
- **Weekly**: View your progress toward weekly targets
- **History**: Browse past weeks' data
- **Menu (⋮)**: Access additional options and settings

## Daily View

The Daily tracker view is where you'll record your daily food consumption:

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
4. The weekly totals are shown in color-coded badges to left of the daily totals.
     - **Light Green**: In progress, below target/limit
     - **Dark Green**: Target met or exceeded
     - **Yellow**: Approaching limit
     - **Red**: Limit exceeded

### Viewing Serving Information

1. Each food group lists either a target or a limit (per day or per week).
2. Tap the ⓘ icon next to any food group name.
3. A modal will appear with detailed serving size information and examples.
4. Click the X to close the modal when finished.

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
2. Click "Edit" next to the week’s date.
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

- **Cloud Synchronization** - Enable/disable cloud sync and select providers.
- **Sync Options** - Configure sync behavior (Wi-Fi only mode, etc.).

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

### Data Not Syncing

If your data isn't syncing between devices:

1. Check your internet connection.
2. Verify sync is enabled in Settings.
3. Check authentication status (may need to reconnect).
4. Try manual sync using the "Sync Now" button.
5. Check that both devices are using the same cloud provider.

### Lost Data Recovery

If you lose data due to browser clearing or device switching:

1. If cloud sync was enabled, open the app on a new device to recover data.
2. If you have a manual export, use the Import Data feature.
3. Check the History view to see if previous weeks are still available.
