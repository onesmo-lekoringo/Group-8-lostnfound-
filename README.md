# Not Lost — USIU-Africa Campus Lost & Found

**Group 8**

**Not Lost** is a dynamic lost-and-found web application built for the USIU-Africa campus community. Students, staff, faculty, and visitors can report lost or found items, search the live campus register, submit claims or sightings, and campus security officers can verify and release recovered property.

---

## How the App Works

### 1. Home & Campus Register (`/`, `/items`)
- Displays recent lost and found reports along with live counts of open items and pending claims.
- Users can search and filter the register by **keyword/reference**, **type** (Lost / Found), **category**, **campus location**, and **status** (Open, At desk, Closed), with pagination.
- Private reporter contact details (phone/email, student/staff ID) are stripped from public API responses and kept restricted to the Security Desk.

### 2. Reporting a Lost or Found Item (`/report`)
- **Lost report (`LST-YYYY-NNNN`):** Users enter item details, category, colour, date, campus place, and contact info.
- **Found item (`OB-YYYY-NNNN`):** Selecting **I found it** reveals two additional sections:
  - **Match an open lost report (optional):** Dynamically lists open lost items (grouped by the selected category). Picking a pre-listed lost item automatically pre-fills item details and cross-links both records in the register and in **Possible matches**.
  - **Found-item custody:** Tracks whether the item has been handed in to a specific security desk or is still with the finder.

### 3. Item Details, Claims & Sightings (`/items/:ref`)
- Shows full item metadata, current status, and automatically suggested **Possible matches** (scored by finder link, shared keywords, category, colour, and campus location).
- **Claiming a found item:** Owners submit their name, contact info, ID number, and a private identifying detail not shown publicly. The item moves to **Claim in review** for security desk verification.
- **Sending a sighting:** Anyone who spotted a lost item can send a note with the **date seen** (calendar picker) and location details to the security desk.

### 4. Security Desk Operations (`/desk`)
- Protected by a numeric desk passcode stored in `data/register.json` (default: **`2468`**) and an `HttpOnly` session cookie.
- Security staff can:
  - Review **pending claims** and **approve** (marks the item as returned) or **reject** (reopens the item).
  - Record **walk-in releases** for open found items after checking the collector's ID.
  - Lock/sign out of the desk session when done.

---

## Technical Overview

- **Back-end:** Node.js + Express (`app/server.js`) — no `nodemon` used.
- **Front-end:** Plain HTML (`app/public/index.html`), custom responsive CSS (`app/public/css/app.css`), and vanilla JavaScript (`app/public/js/app.js`) using the Fetch API — no front-end JavaScript frameworks.
- **Dynamic Data & Storage:** All items, claims, sightings (leads), settings, and dropdown catalog lists (`categories`, `places`, `desks`, `roles`) are stored in and served dynamically from a single JSON file (`data/register.json`) with atomic file writes and file locking (`app/store.js`).

---

## Project Structure

```text
.
├── app/
│   ├── catalog.js          # Loads categories, campus places, desks, and roles from register.json
│   ├── logic.js            # Validation, filtering, sorting, pagination, and match scoring
│   ├── logic.test.js       # Unit tests for matching, search, validation, and JSON persistence
│   ├── server.js           # Node.js + Express server and REST API endpoints
│   ├── store.js            # Atomic JSON file reader/writer with file locking
│   └── public/
│       ├── index.html      # Single-page shell
│       ├── favicon.svg     # App icon
│       ├── css/app.css     # Responsive styling (desktop & mobile)
│       ├── js/app.js       # Vanilla JS client & router
│       └── fonts/          # Self-hosted Fraunces & Outfit fonts
├── data/
│   └── register.json       # Persistent JSON datastore
├── package.json
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/status` | Desk session status, last updated timestamp, pending claims count |
| `GET` | `/api/catalog` | Categories, campus places, security desks, roles, and today's date |
| `GET` | `/api/items` | Search, filter, sort, and paginate public register records |
| `GET` | `/api/lost/open` | Lists all currently open lost reports (used when logging a found item) |
| `GET` | `/api/items/:id` | Single public item record and suggested matches |
| `POST` | `/api/report` | Submit a new lost or found report |
| `POST` | `/api/items/:id/claim` | Submit an ownership claim on an open found item |
| `POST` | `/api/items/:id/lead` | Submit a sighting note (with date seen) on an open lost item |
| `POST` | `/api/desk/unlock` | Authenticate security desk session using the desk passcode |
| `POST` | `/api/desk/lock` | End security desk session |
| `GET` | `/api/desk` | Full register data for authenticated security staff |
| `POST` | `/api/desk/claims/:id/:action` | `approve` or `reject` a pending claim |
| `POST` | `/api/desk/items/:id/:action` | `release` a found item or `resolve` a lost report |

---

## Getting Started

### Prerequisites
- **Node.js** v18 or higher (v22 recommended)

### Install & Run
```bash
# 1. Install dependencies
npm install

# 2. Start the server
npm start
```
Then open **http://localhost:8080** in your browser.

*(Default Security Desk passcode: `2468`)*

### Run Checks & Tests
```bash
# Syntax check all server modules
npm run build

# Run unit tests
npm test
```
