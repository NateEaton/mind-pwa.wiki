## Understanding the MIND Diet Tracker

The MIND Diet Tracker is designed to make tracking your adherence to the MIND Diet simple and effective. This page outlines the key features and functionality of the application.

## Core Features

- **Setup Wizard**: First-time guided setup for preferences and cloud sync configuration.
- **Daily Tracking**: Easily record your daily servings of each MIND Diet food group for any day in the current week.  
- **Date Navigation**: A horizontal navigation bar at the top of the Daily view allows you to select a specific date within the current week.
- **Weekly Summary**: Monitor your progress toward targets with visual indicators.
- **Historical Data**: Review past weeks to track long-term adherence patterns.
- **Edit Historical Daily Details**: Modify daily entries for previous weeks through the History view.
- **Food Information**: Access serving size guidelines for each food group.
- **Cloud Synchronization**: Keep your data consistent across multiple devices (optional).
- **Import/Export Tools**: Create backups or transfer data between devices.
- **Offline Capability**: Use all features without an internet connection.
- **Material Design Icons**: Uses Material Design Icons for a cleaner and modern look.

## Edit Functionality

The app allows you to edit your tracking data:

- **Historical Daily Details**: Modify historical data by going to a prior week in the History View. Use the edit button to launch the editor where you can modify food servings for any day of that week.
- All saved edits are automatically synchronized if cloud sync is enabled.

## Offline Functionality

As a Progressive Web App (PWA), the MIND Diet Tracker works without an internet connection:

- After first visit, app is cached locally
- All tracking features remain available offline
- Data syncs automatically when connection resumes
- Full functionality with or without internet connection

## Color Coding System

The MIND Diet Tracker uses color coding to help you quickly assess your progress. The color coding behaves differently in each view:

### Daily Tracker View

In the Daily Tracker view, each food group item displays a weekly count badge that shows your progress, a small circular badge with the current weekly total. These badges are color-coded to provide at-a-glance feedback:

| Status | Badge Color | Target/Limit | Meaning |
|--------|-------------|:------------:|---------|
| In Progress | Light Green | ✅ 🚫 | Default state |
| Target Met | Dark Green | ✅ | Weekly target has been met or exceeded |
| Near Limit | Yellow/Orange | 🚫 | Within 1 serving of reaching the limit |
| Limit Exceeded | Red | 🚫 | The recommended limit has been exceeded |

The badge colors update immediately as you increment or decrement the daily counts, helping you stay aware of your weekly progress while making daily entries.

Note that the color of the badge is dynamically calculated based on your current progress and the day of the week - for example, if a food item has a weekly target of 7 servings (1 per day), the badge will turn green once you've reached the prorated target for the current day (e.g., 3 servings by Wednesday).

### Weekly Summary View (Current Week)

In the Weekly Summary view for the current week in progress:

#### ✅ For Positive Target Foods (foods to consume)
| Status | Color | Meaning |
|--------|-------|---------|
| In Progress | White | Below target |
| Target Met | Green | Target met or exceeded |

#### 🚫 For Limited Foods (foods to restrict)
| Status | Color | Meaning |
|--------|-------|---------|
| In Progress | White | Two or more servings below limit (good) |
| Near Limit | Yellow | One serving below or at limit (caution) |
| Limit Exceeded | Red | Exceeded limit (warning) |

In the current week view, items remain white until they reach their target (positive foods) or approach/exceed their limit (limited foods).

### History View (Completed Weeks)

In the History view for completed weeks:

#### ✅ For Positive Target Foods (foods to consume)
| Status | Color | Meaning |
|--------|-------|---------|
| Target Met | Green | Target was met or exceeded |
| Target Not Met | Red | Target not met for the week |

#### 🚫 For Limited Foods (foods to restrict)
| Status | Color | Meaning |
|--------|-------|---------|
| Below Limit | Green | Stayed below limit (good) |
| Near Limit | Yellow | Approached limit but didn't exceed |
| Limit Exceeded | Red | Exceeded limit (warning) |

## Automatic Resets and Archiving

### Daily Reset

The app automatically advances to the next day within current week at midnight local time:

### Weekly Archiving

At the start of each week (midnight local time Saturday night / Sunday morning by default):

- Weekly data from the previous week is automatically archived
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
