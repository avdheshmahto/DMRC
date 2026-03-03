# DMRC Passenger Information & Announcement System (PIDS/PAS)

A web-based control and monitoring platform for managing Passenger Information Display Systems (PIDS) and Public Address Systems (PAS) across metro rail stations. The system handles real-time train announcements, LED/TFT display broadcasts, audio PA, device health monitoring, scheduling, and logging across an OCC/BCC/Station hierarchy.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Directory Structure](#directory-structure)
- [Core Modules](#core-modules)
- [User Roles & Access Control](#user-roles--access-control)
- [Real-Time Communication](#real-time-communication)
- [Key Features](#key-features)
- [API Reference](#api-reference)
- [Database Collections](#database-collections)
- [Startup](#startup)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                        Frontend (Browser)                    │
│   AngularJS SPA  ─── WebSocket ─── REST API (/api/*)        │
└──────────────────────────┬───────────────────────────────────┘
                           │ HTTP / WebSocket
┌──────────────────────────▼───────────────────────────────────┐
│                  Django Backend (Python)                      │
│   views.py  ·  urls.py  ·  pidsmanager.py  ·  vasu.py       │
│                                                              │
│   ┌────────────┐   ┌────────────┐   ┌───────────────────┐   │
│   │  MongoDB   │   │   Redis    │   │  Audio Engine     │   │
│   │ (primary   │   │ (session / │   │  (pydub, lameenc, │   │
│   │  datastore)│   │  pub-sub)  │   │   pyaudio, WAV)   │   │
│   └────────────┘   └────────────┘   └───────────────────┘   │
└──────────────────────────┬───────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
    LED Displays      TFT Displays      PAS (NEXO)
    (per station)    (per station)     Audio Amplifiers
```

The system runs one Django instance per station/OCC/BCC node. Each node is identified by its IP address. The entry point `vasu.py` bootstraps the node: it resolves its station identity from MongoDB, starts background threads for WebSocket, heartbeat watchdog, ping, and LED device connections, then launches the Django development server.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3, Django |
| Frontend | AngularJS 1.x, Bootstrap 5, jQuery |
| Database | MongoDB (primary), Redis (sessions/cache) |
| Real-time | WebSocket (custom handler in `lib/websockethandler.py`) |
| Audio | pydub, pyaudio, lameenc, WAV/MP3 |
| Routing | AngularJS `ngRoute` (SPA client-side routing) |
| Timezone | Asia/Kolkata (IST) throughout |

---

## Directory Structure

```
/
├── vasu.py                  # Node bootstrap & entry point
├── views.py                 # Main Django view handlers
├── urls.py                  # URL routing configuration
├── pidsmanager.py           # PIDS broadcast orchestration
│
├── app.js                   # AngularJS app module definition
├── route.js                 # Client-side SPA route definitions
├── factory.js               # AngularJS factories (data access)
├── service.js / ser.js      # WebSocket & shared data services
├── directive.js             # Custom AngularJS directives (LED, TFT, etc.)
├── filter.js                # AngularJS filters
│
├── broadcast.js             # Broadcast controller (main)
├── new_broadcast.js         # Refactored broadcast controller
├── schedule_broadcast.js    # Scheduled message broadcast
├── pas.js / pas_archive.js  # PAS logs (live & archive)
├── pids.js / pids_archive.js# PIDS logs (live & archive)
│
├── dashboard.js             # Station device status dashboard
├── fault_status.js          # Fault/alarm status monitoring
├── event_logs.js            # Event audit log viewer
├── dcs_logs.js              # DCS communication logs
├── sip_logs.js              # SIP call logs
├── recordings_log.js        # Audio recording history
├── train_info.js            # Train timetable management
├── advertisement.js         # Advertisement media management
├── graphics.js              # Graphics/media management
│
├── station.js               # Station configuration
├── zone.js                  # Zone management
├── region.js                # Region management
├── user.js                  # User management
├── roles.js                 # Role management
├── settings.js              # System settings
├── server.js                # Server configuration
├── layout.js                # Display layout management
├── template_creation.js     # PIDS template builder
├── template_edit.js         # PIDS template editor
├── modules.js               # Module configuration
├── licence.js               # Licence management
│
├── *.html                   # Django templates (one per page/module)
└── lib/                     # Shared Python libraries (heartbeat, audio, utils, globals)
```

---

## Core Modules

### Bootstrap (`vasu.py`)
The node entry point. On startup it:
1. Looks up its own station record in MongoDB by IP.
2. Calls `hb()` (heartbeat initialisation) to load device lists (LEDs, TFTs, PAS units) into global state.
3. Spawns daemon threads: WebSocket server, heartbeat watchdog, ping sender, LED device connector.
4. Launches the Django HTTP server on the configured port.

### Backend (`views.py`)
Handles all HTTP requests. Key responsibilities:
- Session-based authentication (MD5 password, session cookie).
- MongoDB CRUD operations via `listcol`, `find`, `update`, `delrow` helpers.
- Broadcast start/stop, announcement start/stop, message scheduling.
- Audio recording management (WAV/MP3, FTP transfer to central server).
- ATS (Automatic Train Supervision) data processing for display content.
- Event/audit logging (`conf_event_logs`) for all configuration changes.
- Server and device status aggregation.

### PIDS Manager (`pidsmanager.py`)
Orchestrates display broadcasts:
- Routes broadcast commands to the correct station controller via WebSocket.
- Manages LED and TFT broadcast start/stop lifecycle.
- Handles heartbeat-based device reachability checks before sending commands.

### Frontend SPA
An AngularJS single-page application served from `index.html`. Client-side routing via `ngRoute` loads view/controller pairs for each functional area. The app communicates with the backend through:
- **REST calls** (`$http`) to `/api/*` endpoints.
- **WebSocket** (`$socket` service) for real-time push updates (device status, broadcast events, diagnostics, emergency alerts).

---

## User Roles & Access Control

The system enforces a three-tier hierarchy. User type is stored in the session and checked in both backend views and frontend controllers.

| Role | Scope | Capabilities |
|---|---|---|
| **OCC** (Operations Control Centre) | Full line or all lines | All stations, all configurations, all logs |
| **BCC** (Backup Control Centre) | Assigned line | Same as OCC but scoped to their line |
| **Station** | Single station | Own station only; limited config access |

Permissions are checked on every relevant API call. For example, recording logs filter by `location` for station users, by `line` for OCC/BCC users, and return all records for a superuser OCC account.

---

## Real-Time Communication

Two WebSocket services exist on the frontend:

- **`ser.js` / `$socket`** — Primary socket used by the broadcast and dashboard pages. Handles message types including: `leddiagnostic`, `tftdiagnostic`, `template_edit`, `heartbeat`, `emergency`, and `priority_log`.
- **`service.js` / `$socket`** — A simpler socket service used by secondary pages.

Both implement exponential backoff reconnection. Messages are JSON-encoded with a `type` field that routes them to the appropriate `$rootScope.$broadcast` handlers in AngularJS controllers.

On the backend, `lib/websockethandler.py` manages the WebSocket server. The heartbeat subsystem (`lib/heartbeat/`) runs in a background thread, periodically pinging all registered LED, TFT, and PAS devices and updating their `ping_status` in MongoDB and global state.

---

## Key Features

**Broadcast Management** — Operators select zones, messages (preformatted or custom), languages, priority, and cycle count, then broadcast simultaneously to LED displays, TFT screens, and PAS audio zones across one or more stations.

**Live Announcement** — Operators initiate live microphone announcements to selected PAS zones. The start/stop lifecycle is managed through `/api/announcement/start/` and `/api/announcement/stop/`.

**Scheduled Broadcasts** — Messages can be scheduled by date/time with weekly or date-based recurrence. Schedules auto-deactivate after the configured end time.

**Train Information (Timetable)** — OCC operators manage train timetables (departure times, destinations, halt durations, platforms) per line and direction. Station users can view and update their own station's data only. Timetable data drives ATS display content on TFT screens.

**Fault & Alarm Monitoring** — The dashboard shows live device health (MMI/KVM, PAS amplifiers, LED displays, TFT screens, zone line monitoring) colour-coded by status (green/yellow/red). Fault events are logged with timestamps.

**Audio Recording** — Broadcasts and announcements can be recorded as WAV/MP3 files. Recordings are stored locally and optionally transferred via FTP to a central server. OCC/BCC users access recordings via UNC network paths.

**Advertisement Management** — Media files (video, images) can be scheduled for display on PIDS screens during idle periods.

**PIDS Template Editor** — A visual template builder allows creation and editing of LED and TFT display layouts, stored in MongoDB and pushed to devices in real time.

**Logs & Audit Trail** — Comprehensive logging across: event logs, DCS communication logs, SIP call logs, PAS activity logs, PIDS activity logs, priority logs, and recording logs, all with date range filtering, pagination, and archive/historical views.

---

## API Reference

All endpoints are prefixed with `/api/` (or root paths for some broadcast routes).

| Method | Path | Description |
|---|---|---|
| POST | `/login/` | Session login (Basic Auth header) |
| GET | `/api/list/<collection>/` | List documents from a MongoDB collection |
| POST | `/api/save/<collection>/` | Create or update a document |
| DELETE | `/api/del/<collection>/<id>/` | Soft-delete a document |
| GET | `/api/livedata/` | Fetch live device/station status |
| POST | `/api/announcement/start/` | Start live PA announcement |
| POST | `/api/announcement/stop/` | Stop live PA announcement |
| POST | `/broadcast/start/` | Start PIDS/LED/TFT broadcast |
| POST | `/broadcast/stop/` | Stop broadcast |
| POST | `/api/broadcast/preformat/` | Start preformatted PAS broadcast |
| POST | `/api/save_timetable_list/` | Save train timetable |
| GET | `/api/server_conf` | List server configurations |
| PUT/POST | `/api/server_conf/<id>` | Create or update server config |
| GET | `/api/alarm/` | Fetch real-time alarm/fault data |
| GET | `/api/chimes/` | List chime audio files |

---

## Database Collections

Key MongoDB collections (all accessed through the primary `pids_pas_db` database):

| Collection | Purpose |
|---|---|
| `station` | Station master data (IP, SIP config, device patterns, line) |
| `zone` | Audio/display zones per station |
| `zone_type` | Zone type definitions (concourse, platform, interchange, etc.) |
| `devices` | Individual device records (LED, TFT, PAS, KVM) |
| `equipments` | Equipment records (NEO amps, KVM switches) |
| `user` | User accounts with type, line, and station assignments |
| `templates` | PIDS display templates (LED and TFT) |
| `message` | Preformatted announcement messages |
| `scheduled_message` | Scheduled broadcast entries |
| `config` | System configuration (basic_conf, line_conf, etc.) |
| `server` | Server/node registry |
| `rt_pas_status` | Real-time PAS zone status |
| `rt_tft_message` | Real-time TFT display data |
| `advertisement` | Advertisement media metadata |
| `recordings` | Audio recording metadata and file paths |
| `fsr_recordings` | Free-space recording logs |
| `event_logs` | Configuration change audit trail |
| `dcs_logs` | DCS communication logs |
| `sip_logs` | SIP call event logs |

Soft-deletion is used throughout: documents are marked `is_deleted: true` rather than being removed, and all `listcol` queries exclude them by default.

---

## Startup

```bash
# Start a station/OCC node (runs WebSocket threads + Django server)
python vasu.py <hostname-or-ip>
```

The hostname is resolved to an IP, matched against the `station` collection in MongoDB, and used to configure the node identity. The Django server binds to that IP on the port defined in `config.basic_conf.webserver_port`.

Dependencies include Django, pymongo, redis, pydub, pyaudio, lameenc, pytz, and pandas. Audio processing also requires `ffmpeg` or `libav` on the system path for pydub format conversion.
