# Home

Welcome to the MIND Diet Tracker Wiki! This wiki provides detailed documentation for the MIND Diet Tracker Progressive Web App.

## Quick Navigation
- [About the MIND Diet](About-the-MIND-Diet)
- [User Guide](User-Guide)
- [Features](Features)
- [Technical Documentation](Technical-Documentation)
- [Development](Development)

The MIND Diet Tracker is a Progressive Web App designed to help users track their daily and weekly adherence to the principles of the MIND Diet. This wiki contains comprehensive documentation about the app, its features, and how to use it effectively.

---

# About the MIND Diet

## What is the MIND Diet?

The MIND (Mediterranean-DASH Intervention for Neurodegenerative Delay) diet was developed by researchers at Rush University Medical Center, led by the late Dr. Martha Clare Morris. It combines elements of the Mediterranean and DASH (Dietary Approaches to Stop Hypertension) diets, focusing specifically on foods and nutrients that scientific research has shown may promote brain health and potentially reduce the risk of cognitive decline.

### Key Components

#### Foods to Encourage:
- **Vegetables**: 2+ servings daily (including 1 serving of leafy greens)
- **Whole Grains**: 3 servings daily
- **Beans/Legumes**: 3 times weekly
- **Nuts**: 5 servings weekly
- **Berries**: 5 servings weekly (especially blueberries)
- **Olive Oil**: 2 tablespoons extra virgin olive oil daily
- **Fish**: At least once weekly
- **Poultry**: Twice weekly
- **Wine**: Moderate consumption (optional)

#### Foods to Limit:
- **Red Meat**: Less than 4 servings weekly
- **Butter/Margarine**: Less than 1 tablespoon daily
- **Cheese**: Less than 1 serving weekly
- **Pastries & Sweets**: Limited servings
- **Fried & Fast Food**: Less than 1 serving weekly

### Research Background

The diet has shown promising results in observational studies, with research suggesting that even moderate adherence to the MIND diet principles may be associated with reduced risk of Alzheimer's disease and slower cognitive decline. The MIND diet is currently being further evaluated in clinical trials.

### Serving Size Guidelines

| Food Group | Standard Serving Size |
|------------|----------------------|
| Leafy Greens | 1 cup raw or ½ cup cooked |
| Other Vegetables | ½ cup cooked or 1 cup raw |
| Berries | ½ cup fresh or frozen |
| Whole Grains | 1 slice bread, ½ cup cooked grains, ½ cup cereal |
| Nuts | ¼ cup or 2 Tbsp nut butter |
| Beans | ½ cup cooked |
| Fish | 3-4 oz cooked |
| Poultry | 3-4 oz cooked |
| Wine | 5 oz glass |

### Further Reading

For more information about the MIND diet and the research behind it, visit [Rush University's MIND Diet information page](https://www.rushu.rush.edu/news/rushs-mind-diet-again-ranked-among-best).

---

# User Guide

## Getting Started

### Installation as a PWA

The MIND Diet Tracker is a Progressive Web App (PWA), which means you can use it directly in your browser or install it on your device for offline use:

1. **Browser Access**: 
   - Open any modern web browser
   - Navigate to [app URL]
   - Start using the app immediately

2. **Install on Mobile Device**:
   - Open the app URL in your mobile browser
   - For iOS: Tap the Share icon, then "Add to Home Screen"
   - For Android: Tap the menu (⋮), then "Add to Home Screen" or "Install App"

3. **Install on Desktop**:
   - Open the app URL in Chrome, Edge, or other compatible browser
   - Look for the install icon in the address bar
   - Click and follow the prompts to install

### App Navigation

The app has four main views accessible via the navigation bar:
- **Daily Tracker**: Record your daily food consumption
- **Weekly**: View your progress toward weekly targets
- **History**: Browse past weeks' data
- **Menu**: Access additional options and settings

## Daily Tracking

The Daily Tracker view is where you'll record your daily food consumption:

### Recording Servings

1. Find the food group you want to track
2. Use the + and - buttons to adjust the count
   - Alternatively, enter a number directly in the input field
3. Counts automatically update in both daily and weekly totals

### Viewing Serving Information

1. Tap the ⓘ icon next to any food group name
2. A modal will appear with detailed serving size information and examples
3. Click the X to close the modal when finished

### Daily vs. Weekly Foods

The tracker separates items into two categories:
- **Daily Goals**: Foods tracked on a daily basis (shown at top)
- **Weekly Goals**: Foods with weekly targets (shown below daily items)

## Weekly Summary

The Weekly view shows your progress toward all food group targets:

### Reading the Summary

- Each food item shows current servings and target
- Color coding indicates your progress:
  - **Green**: Target met or limit respected
  - **Yellow**: Approaching but not yet meeting target (or approaching limit)
  - **Red**: Target not met or limit exceeded

### Editing Weekly Totals

If you need to adjust your weekly totals manually:

1. Click the "Edit Weekly Totals" button at the bottom of the screen
2. Use the + and - buttons to adjust totals for any food group
3. Click "Save Changes" to update or "Cancel" to discard changes

## History View

The History view allows you to browse your past tracking data:

### Navigating History

- Use the "Prev Week" and "Next Week" buttons to navigate between weeks
- Alternatively, use the date picker to jump to a specific week
- Each week displays with a date range header

### Viewing Historical Data

- Past weeks display using the same format as Weekly Summary
- Color coding shows whether you met targets that week
- Click "Edit This Week's Totals" to make corrections to historical data

## Data Management

### Exporting Data

To back up your data or transfer to another device:

1. Click the Menu button (☰)
2. Select "Export Data"
3. The app will generate a JSON file that downloads to your device
4. Save this file in a secure location

### Importing Data

To restore data from a backup:

1. Click the Menu button (☰)
2. Select "Import Data"
3. Browse to the previously exported JSON file
4. Confirm the import when prompted
5. Your data will be restored

**Note**: Importing data will replace all current data in the app.

---

# Features

## Color Coding System

The MIND Diet Tracker uses a consistent color coding system to help you quickly assess your progress:

### For Positive Target Foods (foods to consume)

| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Target met or exceeded |
| White | White background | In progress, not yet met target |
| Red | Red background with red left border | Weekly period over, target not met |

### For Limited Foods (foods to restrict)

| Status | Color | Meaning |
|--------|-------|---------|
| Green | Green background with green left border | Below limit (good) |
| Yellow | Yellow background with yellow left border | Approaching limit (caution) |
| Red | Red background with red left border | Exceeded limit (warning) |

The app assigns colors based on your progress toward targets:
- Positive foods turn green when you meet their minimum target
- Limited foods stay green while below limit, turn yellow when approaching limit (>75%), and red when exceeding limit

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

### Data Persistence

All data is stored locally on your device:
- Daily and weekly state in localStorage
- Historical data in IndexedDB
- No account or cloud storage required

## Offline Functionality

As a Progressive Web App (PWA), the MIND Diet Tracker works without an internet connection:

- After first visit, app is cached locally
- All features remain available offline
- Data syncs automatically when connection resumes
- No differences in functionality between online and offline use

---

# Technical Documentation

## Architecture Overview

The MIND Diet Tracker is built using a modular JavaScript architecture that separates concerns into distinct components:

### Core Modules

- **Data Service**: Handles data persistence and retrieval
- **State Manager**: Manages application state and updates
- **UI Renderer**: Handles DOM updates and UI rendering
- **Event Handlers**: Processes user interactions
- **App Utils**: Provides utility functions across the application

### Data Flow

1. User interacts with the UI
2. Event handlers capture interactions and dispatch actions
3. State manager processes actions and updates state
4. UI renderer receives state changes and updates the DOM
5. Data service persists changes to local storage

## Data Storage

The application uses two primary storage mechanisms:

### LocalStorage

- Stores current state information:
  - Current day date
  - Current week start date
  - Daily counters
  - Weekly counters
- Fast access and simple key-value storage
- Limited to approximately 5MB

### IndexedDB

- Stores historical data:
  - Archives of past weeks
  - Week start/end dates
  - Food group totals
  - Target information
- Provides more robust storage for larger datasets
- Supports complex queries and indexing

## PWA Implementation

The application implements Progressive Web App features for an enhanced user experience:

### Service Worker

The service worker manages caching and offline access:
```javascript
// Key files cached for offline use
const urlsToCache = [
  "/",
  "/index.html",
  "/style.css",
  "/app.js",
  "/db.js",
  "/manifest.json",
  // Icons and other assets
];
```

### Web App Manifest

The manifest.json file defines the app's appearance when installed:
```json
{
  "name": "MIND Diet Tracker",
  "short_name": "MIND Tracker",
  "description": "Track your adherence to the MIND Diet principles.",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#4CAF50",
  "icons": [...]
}
```

---

# Development

## Local Setup

*[Stub - To be expanded with detailed setup instructions]*

Basic steps:
1. Clone the repository
2. Set up pre-commit hooks if needed
3. Generate version.json
4. Open index.html or use a local server

## Project Structure

*[Stub - To be expanded with detailed file/folder organization]*

High-level overview:
- HTML/CSS/JS core files
- Module organization
- Asset management

## Contribution Guidelines

*[Stub - To be expanded with detailed contribution process]*

Basic workflow:
1. Fork the repository
2. Create a feature branch
3. Make changes
4. Submit a pull request

## Debugging and Testing

*[Stub - To be expanded with debugging tools and testing procedures]*

