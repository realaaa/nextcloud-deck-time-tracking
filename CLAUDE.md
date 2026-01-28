# CLAUDE.md - AI Assistant Guide for Nextcloud Deck Time Tracking

## Project Overview

**Deck Time Tracking** is a Nextcloud app that extends the Deck (Kanban) app with time tracking capabilities. It allows users to track time spent on individual Deck cards with start/stop timers, manual timesheet entries, calendar integration, and activity logging.

**Status:** ARCHIVED (v0.2.3) - Development has ceased as the team switched to another time tracking solution.

**Key Features:**
- Start/stop timer button on each Deck card
- Timesheet tab in card details sidebar
- Calendar integration (time records appear as CalDAV events)
- Nextcloud Activity stream integration
- Notifications for timer start/end events
- Reminder notifications for forgotten timers (after 60 minutes)

**Requirements:**
- Nextcloud 27-31
- Deck App installed
- "Show card ID badge" enabled in Deck settings

## Directory Structure

```
nextcloud-deck-time-tracking/
├── appinfo/                    # App configuration
│   ├── info.xml               # App metadata, dependencies, registrations
│   └── routes.php             # API route definitions
├── lib/                       # PHP backend code
│   ├── Activity/              # Activity stream integration
│   ├── AppInfo/               # Application bootstrap
│   ├── Calendar/              # CalDAV calendar integration
│   ├── Controller/            # API controllers
│   ├── Cron/                  # Background jobs
│   ├── Db/                    # Database entities and mappers
│   ├── Listeners/             # Event listeners
│   ├── Middleware/            # Response middleware
│   ├── Migration/             # Database migrations
│   ├── Notification/          # User notification system
│   ├── Provider/              # Service providers
│   └── CustomCard.php         # Extended Card class with timesheet data
├── js/                        # Frontend JavaScript
│   └── deck.js                # Main client-side app (vanilla JS)
├── css/                       # Styling
│   └── deck.css              # Timer buttons and timesheet tables
├── l10n/                      # Translations
├── vendor-bin/                # Dev tools (cs-fixer, psalm, phpunit)
├── composer.json              # PHP dependencies
└── openapi.json               # API specification
```

## Key Files and Their Purposes

### Backend (PHP)

| File | Purpose |
|------|---------|
| `lib/AppInfo/Application.php` | Main bootstrap - registers services, listeners, middleware |
| `lib/Controller/TimesheetController.php` | All API endpoints for CRUD operations |
| `lib/Db/Timesheet.php` | Entity class for timesheet records |
| `lib/Db/TimesheetMapper.php` | Database operations with QBMapper |
| `lib/Notification/NotificationHelper.php` | Sends user notifications |
| `lib/Activity/ActivityManager.php` | Activity stream integration |
| `lib/Middleware/DeckResponseMiddleware.php` | Injects timesheet data into Deck responses |
| `lib/Calendar/TimesheetCalendarBackend.php` | CalDAV backend for calendar events |
| `lib/Cron/ScheduledNotifications.php` | Background job for forgotten timer reminders |
| `lib/Listeners/CardCleanupListener.php` | Deletes timesheets when card is deleted |

### Frontend

| File | Purpose |
|------|---------|
| `js/deck.js` | Client-side app - timer UI, timesheet table, form handling |
| `css/deck.css` | Styling for timer buttons and tables |

## Development Commands

```bash
# Install dependencies
composer install

# PHP linting
composer run lint

# Code style checking
composer run cs:check

# Code style fixing
composer run cs:fix

# Static type analysis
composer run psalm

# Run unit tests (if tests exist)
composer run test:unit

# Generate OpenAPI spec
composer run openapi
```

## API Endpoints

All endpoints are prefixed with `/apps/decktimetracking/`

| Method | Endpoint | Controller Method | Description |
|--------|----------|-------------------|-------------|
| GET | `/card/{cardId}` | `getCardTimesheets` | Get all timesheets for a card |
| POST | `/card/{cardId}` | `startTracking` | Start a new timer |
| PUT | `/card/{id}` | `stopTracking` | Stop an active timer |
| POST | `/timesheet` | `createTimesheet` | Create manual timesheet entry |
| PUT | `/timesheet/{id}` | `editTimesheet` | Edit existing timesheet |
| DELETE | `/timesheet/{id}` | `deleteTimesheet` | Delete timesheet |
| GET | `/card/{cardId}/assignees` | `getAssignedUsers` | Get card assignees for dropdown |

## Database Schema

Single table: `deck_timesheet`

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Primary key |
| `card_id` | integer | Reference to deck_cards |
| `user_id` | string | Nextcloud user ID |
| `start` | integer | Unix timestamp when timer started |
| `end` | integer | Unix timestamp when timer stopped (null if running) |
| `description` | string | Optional description |
| `reminder` | integer | Timestamp when reminder was sent |

## Code Conventions

### PHP

- **Namespacing:** `OCA\DeckTimeTracking\` with PSR-4 autoloading
- **Strict types:** All files use `declare(strict_types=1)`
- **Attributes:** Use PHP 8 attributes for annotations (`#[NoAdminRequired]`)
- **Typed properties:** All class properties have explicit types
- **DocBlocks:** Include type hints and descriptions

### JavaScript

- Vanilla JavaScript (no framework)
- IIFE pattern for scoping
- Uses native Fetch API
- MutationObserver for DOM change detection
- Global state variables for app configuration

### Naming Conventions

- **Classes:** PascalCase (`TimesheetMapper`)
- **Methods:** camelCase (`findByCardId`)
- **Database columns:** snake_case (`card_id`)
- **API responses:** snake_case keys

## Architecture Patterns

1. **Dependency Injection** - Services registered in Application.php
2. **Mapper Pattern** - Database access via QBMapper (ORM-like)
3. **Event Listeners** - React to card/user deletion events
4. **Middleware** - Intercept and enrich Deck API responses
5. **Observer Pattern** - JS uses MutationObserver for DOM changes

## Permission Model

- Uses Deck's ACL system (`Acl::PERMISSION_EDIT`, `Acl::PERMISSION_MANAGE`)
- Only card assignees can start timers on their own behalf
- Board managers can edit/delete any timesheet
- Card editors can edit timesheets of assigned users
- Activity and calendar events respect board visibility

## Data Flow

```
Frontend (JS) → API Controller → Permission Check → Mapper → Database
                       ↓
                Activity/Notification
                       ↓
                  Calendar Sync
```

## Common Development Tasks

### Adding a new API endpoint

1. Add route in `appinfo/routes.php`
2. Add method in `lib/Controller/TimesheetController.php`
3. Add appropriate `#[NoAdminRequired]` attribute
4. Implement permission checks using Deck's ACL
5. Update `openapi.json` if needed

### Adding a database column

1. Create new migration in `lib/Migration/`
2. Follow naming: `Version{version}Date{YYYYMMDDHHmmss}.php`
3. Update `Timesheet.php` entity with new property
4. Update mapper methods as needed

### Modifying frontend behavior

1. Edit `js/deck.js`
2. Use `MutationObserver` pattern for detecting DOM changes
3. Access API via `fetch()` with appropriate auth headers
4. Update `css/deck.css` for styling changes

## Testing

Currently no automated tests in the repository. Quality assurance relies on:
- PHP linting (`composer run lint`)
- Static analysis with Psalm (`composer run psalm`)
- Code style checking (`composer run cs:check`)

## Known Limitations

1. Doesn't work on upcoming cards or Deck widgets
2. Groups can't be assigned to individual timesheet records
3. Users can track multiple cards simultaneously
4. Removed users can't stop their own timers
5. Datetime picker strips seconds
6. Manual edits don't sync with UI (requires page reload)
7. Timers run indefinitely (no maximum duration)

## Dependencies

**Runtime:**
- PHP 8.1+
- Nextcloud 27-31
- Deck app 1.0+

**Development:**
- nextcloud/coding-standard (code style)
- vimeo/psalm (static analysis)
- phpunit/phpunit (testing)
- nextcloud/openapi-extractor (API docs)

## Important Notes for AI Assistants

1. **Always check permissions** - Every controller method must verify ACL
2. **Use QBMapper** - Never write raw SQL queries
3. **Respect Deck's architecture** - This app extends Deck, don't duplicate functionality
4. **Maintain type safety** - Use strict types and typed properties
5. **Follow Nextcloud patterns** - Use IDBConnection, IUserSession, IManager interfaces
6. **Test locally** - No CI/CD pipeline exists; manual testing is required
7. **Project is archived** - Major changes should only be made if forking the project
