## Understanding the MIND Diet Tracker

The MIND Diet Tracker is designed to make tracking your adherence to the MIND Diet simple and effective. This page outlines the key features and functionality of the application.

## Core Features

- **Daily Tracking System**: Easily record your daily servings of each MIND Diet food group
- **Weekly Summary View**: Monitor your progress toward targets with visual indicators
- **Historical Data**: Review past weeks to track long-term adherence patterns
- **Food Information**: Access detailed serving size guidelines for each food group
- **Edit Functionality**: Modify weekly totals for both current and historical data
- **Cloud Synchronization**: Keep your data consistent across multiple devices (optional)
- **Import/Export Tools**: Create backups or transfer data between devices
- **Offline Capability**: Use all features without an internet connection

## Edit Functionality

The app allows you to edit your tracking data:

- **Current week**: Edit weekly totals through the Weekly view
- **Historical data**: Edit previous weeks through the History view
- All edits are automatically saved and synchronized (if cloud sync is enabled)

## Offline Functionality

As a Progressive Web App (PWA), the MIND Diet Tracker works without an internet connection:

- After first visit, app is cached locally
- All tracking features remain available offline
- Data syncs automatically when connection resumes
- Full functionality with or without internet connection

## Color Coding System

The MIND Diet Tracker uses color coding to help you quickly assess your progress. The color coding behaves differently in the Weekly Summary view versus the History view:

### Weekly Summary View (Current Week)

In the Weekly Summary view for the current week in progress:

#### For Positive Target Foods (foods to consume)
| Status | Color | Meaning |
|--------|-------|---------|
| White | White background | In progress, below target |
| Green | Green background with green left border | Target met or exceeded |

#### For Limited Foods (foods to restrict)
| Status | Color | Meaning |
|--------|-------|---------|
| White | White background | Two or more servings below limit (good) |
| Yellow | Yellow background with yellow left border | One serving below or at limit (caution) |
| Red | Red background with red left border | Exceeded limit (warning) |

In the current week view, items remain white until they reach their target (positive foods) or approach/exceed their limit (limited foods).

### History View (Completed Weeks)

In the History view for completed weeks:

#### For Positive Target Foods (foods to consume)
| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Target was met or exceeded |
| Red | Red background with red left border | Week ended, target not met |

#### For Limited Foods (foods to restrict)
| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Stayed below limit (good) |
| Yellow | Yellow background with yellow left border | Approached limit but didn't exceed |
| Red | Red background with red left border | Exceeded limit (warning) |

### Color Assignment Rules

The app assigns colors based on your progress toward targets:

* **Positive foods**:
  * Start as white in the current week view
  * Turn green when you meet or exceed their minimum target
  * Show as red in history view if the target wasn't met by the end of the week

* **Limited foods**:
  * Start as white in the current week view
  * Stay green while below limit in history week view
  * Turn yellow when one serving away from the limit
  * Turn red when exceeding the limit
  
## Automatic Resets and Archiving

### Daily Reset

The app automatically resets daily counters at midnight local time:

- Daily food counts return to zero
- Previous day's data gets added to weekly totals
- No action required from the user

### Weekly Archiving

At the end of each week (Sunday by default):

- Weekly data is automatically archived
- A new week begins with zeroed counters
- Previous week becomes accessible in History view

## Data Storage and Synchronization

### Local Storage

All data is stored locally on your device by default:

- Daily and weekly state in localStorage
- Historical data in IndexedDB
- No account required

### Cloud Synchronization (Optional)

You can optionally enable cloud synchronization to keep your data consistent across multiple devices:

- **Supported providers**:

  - Google Drive (data stored in your personal AppData folder)
  - Dropbox (data stored in your personal app folder)

- **Sync behavior**:

  - Automatic sync when app is opened
  - Automatic sync when device goes online after being offline
  - Automatic sync before the app is closed
  - Manual sync available through menu

- **Conflict resolution**:

  - For food counts, the higher value always wins
  - For date-related changes, the most recent change takes precedence
  - When a week is reset on one device but not another, the reset takes precedence

- **Network constraints**:
  - Optional "Sync only on Wi-Fi" setting to conserve mobile data

## Import/Export Functionality

The app provides data portability options:

- **Export data** to a JSON file (through menu)

  - Creates a complete backup of all your tracking data
  - Can be stored for safekeeping or transferred to another device

- **Import data** from previously exported files (through menu)
  - Intelligently merges imported data with existing data
  - Handles various scenarios (same day, same week, past week)
