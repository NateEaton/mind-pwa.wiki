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