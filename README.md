# YSSE Main Portal (React + Tailwind CSS + REST API)

A responsive, data-driven multi-page website for the future YSSE Main Portal, upgraded for the **Week 9 internship assignment**. Building upon the Week 8 React Router and Tailwind CSS foundation, this version transitions the **Notice** and **Event** sections from static data to dynamic API-driven rendering using the JavaScript **Fetch API**, React hooks (`useState`, `useEffect`), and a local **JSON Server** REST API.

> All notices, programs, events, and about-page content are **sample data** for demonstration only. They are not real YSSE announcements, programs, events, or statistics.

## Features

- **Dynamic Notice Section**: Fetches structured notice data from `GET /notices`, displaying the latest notices on the Home page and the full searchable/filterable list on the Notices page (with category filtering, search by title/description, sorting, and Read More details).
- **Dynamic Event Section**: Fetches structured event data from `GET /events`, displaying upcoming events on the Home page and the full Events section/page with Upcoming vs. Past status separation, category/status filters, and filter reset controls.
- **Complete UI State Handling**: Dedicated conditional rendering for **Loading** (skeleton/spinner indicators), **Error** (user-friendly failure alerts with a working **Retry** button), and **Empty** states (clear feedback when no records or filter matches exist).
- **Multi-Page Navigation**: Client-side routing with React Router DOM (`Home`, `About`, `Notices`, `Events`, `Programs`, `Program Details`, `Contact`, and a custom `404` page) using a shared `MainLayout`.
- **Interactive UI & Theme**: Responsive navbar with mobile menu, light and dark mode toggle, scroll progress bar, back-to-top button, and smooth reveal animations.

## Technologies Used

- **React 19** (Vite)
- **React Router DOM**
- **Tailwind CSS v4** (`@tailwindcss/vite`)
- **JavaScript Fetch API** (`async/await`)
- **JSON Server** (Mock REST API)

## API Setup & Endpoints

The application retrieves notice and event records via HTTP requests from a local JSON Server backed by `db.json` in the project root:

- `GET http://localhost:3000/notices` — Returns all sample notice records
- `GET http://localhost:3000/events` — Returns all sample event records

## Installation and Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rairai651/dispatch-board.git
   ```
2. **Navigate into the project folder:**
   ```bash
   cd dispatch-board
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start the mock REST API (Terminal 1):**
   ```bash
   npm run api
   ```
   *(Or run `npx json-server db.json --port 3000` — the API will run at `http://localhost:3000`)*
5. **Start the frontend development server (Terminal 2):**
   ```bash
   npm run dev
   ```
6. **Open the application:**
   Open the local URL shown in your terminal (usually `http://localhost:5173`).

To verify a production build, run `npm run build`.

## Project Structure

```text
├── db.json             # Mock REST API database (notices and events)
├── public/             # Static icons and favicon
└── src/
    ├── assets/         # Hero and visual assets
    ├── components/     # Reusable UI & state components (NoticeCard, EventCard,
    │                   # LoadingState, ErrorState, EmptyState, Navbar, Footer,
    │                   # FilterChip, ProgramCard, Button, Badge, Reveal, etc.)
    ├── data/           # Static reference data (programs, about)
    ├── hooks/          # Custom hooks (useNotices, useEvents, useInView)
    ├── layouts/        # Shared MainLayout with Outlet
    ├── pages/          # Route pages (Home, About, Notices, Events, Programs,
    │                   # ProgramDetails, Contact, NotFound)
    ├── services/       # Fetch API service functions (api.js)
    ├── utils/          # Helper utilities
    ├── App.jsx         # Route definitions
    ├── index.css       # Tailwind CSS v4 import and @theme tokens
    └── main.jsx        # Application entry point with BrowserRouter
```

## Routes

| Page | Route |
| --- | --- |
| Home | `/` |
| About | `/about` |
| Notices | `/notices` |
| Events | `/events` |
| Programs | `/programs` |
| Program Details | `/programs/:id` |
| Contact | `/contact` |
| Not Found | `*` |

## Author

**Raisha Afroz** — YSSE Internship (IT Department – Web Development & CMS Wing), Week 9
