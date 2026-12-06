# Seva — Emergency Assistance Web App

Seva is a full-stack web application that helps people request emergency help quickly. Citizens report an incident from a live map dashboard, and an admin console lets dispatchers track and update every request in real time.

## Features

**Citizen dashboard**
- OTP-based sign-in (name + phone number)
- Report an emergency in a few taps: Medical, Fire, Police, Road Accident, Rescue, or Other
- Live GPS location on an interactive map (Leaflet + OpenStreetMap)
- Nearby hospitals, police stations and fire stations with distance, fetched from OpenStreetMap data (Overpass API), with sample data as a fallback
- Track your own reports and their status (Pending → Assigned → Resolved)

**Admin console** (`/admin`)
- Dashboard counters for total, pending, assigned and resolved requests
- View all emergency requests and update their status
- User activity log (page visits, logins, location updates, category selections)

**Real-time updates**
- WebSocket connection (`/ws`) pushes new emergency pins and status changes to open pages without refreshing

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3, aiohttp (async HTTP + WebSocket server) |
| Database | MySQL (`mysql-connector-python`) |
| Frontend | HTML, CSS, vanilla JavaScript |
| Maps & data | Leaflet, OpenStreetMap, Overpass API |

## Project Structure

```
seva/
├── backend/
│   └── server.py          # aiohttp server, REST API, WebSocket
├── database/
│   ├── db_connection.py   # MySQL connection and queries
│   └── schema.sql         # Database schema
├── static/
│   ├── css/style.css
│   └── js/                # main.js (dashboard), admin.js (admin console)
├── templates/
│   ├── index.html         # Citizen dashboard
│   └── admin.html         # Admin console
├── requirements.txt
└── README.md
```

## Database

Four tables: `users`, `emergency_requests`, `nearby_services` and `user_activity`. The schema is in `database/schema.sql`, and the server also creates any missing tables on startup.

## API Overview

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/send-otp`, `/api/verify-otp` | Sign in with OTP |
| POST | `/api/logout` | Sign out |
| GET | `/api/session` | Current session |
| POST | `/api/emergency` | Create an emergency request |
| GET | `/api/emergency-requests` | List requests |
| PUT | `/api/emergency/{id}` | Update request status |
| GET | `/api/nearby-services` | Nearby hospitals, police, fire stations |
| GET | `/api/activities` | Recent user activity |
| GET | `/ws` | WebSocket for live updates |

## Getting Started

**Requirements:** Python 3 and a running MySQL server.

1. **Clone the repository**
   ```bash
   git clone https://github.com/prajwal669/seva-emergency-assistance.git
   cd seva-emergency-assistance
   ```

2. **Create the database.** Run `database/schema.sql` in MySQL Workbench, or in PowerShell:
   ```powershell
   Get-Content database\schema.sql | mysql -u root -p
   ```

3. **Install dependencies**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

4. **Configure MySQL** (only if your settings differ from the defaults)
   ```powershell
   $env:SEVA_DB_HOST="localhost"
   $env:SEVA_DB_NAME="seva"
   $env:SEVA_DB_USER="root"
   $env:SEVA_DB_PASSWORD="your_password"
   ```
   Defaults: `localhost`, `seva`, `root`, `1234`.

5. **Run the server**
   ```powershell
   python backend\server.py
   ```

6. **Open the app**
   - Dashboard: http://localhost:8001
   - Admin console: http://localhost:8001/admin

> **Note:** The one-time login code (OTP) is printed in the server terminal. SMS delivery is not integrated. Port `8001` must be free.

## Future Improvements

- SMS delivery for OTP (e.g. a Twilio integration)
- Role-based admin login
- Push notifications for status changes
- Docker setup for one-command start
