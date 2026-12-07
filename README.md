# JARVIS — AI-Driven Building Digital Twin

An intelligent building management and predictive maintenance platform built as a Second-Year Engineering EDI project. **JARVIS** centralizes 3D spatial monitoring, live energy and solar telemetry, security feeds, emergency response, workforce tracking, smart parking, waste management, complaints, and an interactive operations assistant into a single web dashboard.

---

## Key Features

- **Interactive 3D Digital Twin (`DigitalTwinView`)**: Multi-floor Three.js building visualization with status-based color coding (`normal`, `warning`, `critical`), auto-rotation controls, and per-floor telemetry inspection (temperature, humidity, electricity usage, occupancy, CCTV status, and alerts).
- **Live Electricity & Solar Telemetry (`EnergyView`)**: Connected to **Supabase** (`energy_readings` and `solar_readings` tables) with 30-second polling for hourly, 7-day weekly, and solar-vs-grid comparisons, tariff cost/savings estimation (`₹7.88/kWh`), and demonstration forecast/weather panels.
- **Operations & Facility Modules**:
  - **Command Dashboard (`DashboardView`)** — Executive KPI overview and quick navigation.
  - **CCTV Monitoring (`CCTVView`)** — Camera feeds and detected object counts.
  - **Fire & Emergency (`EmergencyView`)** — Active alerts and safety equipment inspection schedules.
  - **Workers Attendance (`AttendanceView`)** — On-site workforce presence and attendance metrics.
  - **Smart Parking (`ParkingView`)** — Real-time slot availability and vehicle activity logs.
  - **Complaints (`ComplaintsView`)** — Maintenance/tenant issue tracking and resolution status.
  - **Waste Management (`WasteView`)** — Bin capacity and collection tracking.
  - **Predictive Maintenance (`MaintenanceView`)** — Equipment health indicators and fault risk alerts.
  - **Analytics & Reports (`AnalyticsView`)** — Cross-module performance insights.
- **JARVIS AI Assistant (`JarvisBot`)**: Floating copilot widget for querying building electricity, floor usage, attendance, complaints, maintenance, and parking status.
- **Role-Based Portal (`LoginView`, `Sidebar`)**: Supports `Administrator`, `Facility Manager`, `Security`, and `Resident` views alongside `SettingsView` and `AboutView`.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite |
| **Styling & Icons** | Tailwind CSS, Lucide React |
| **3D Rendering** | Three.js |
| **Charts** | Recharts |
| **Telemetry Database** | Supabase (`@supabase/supabase-js`) |
| **Linting** | Oxlint |

---

## Project Structure

```text
jarvis/
├── index.html
├── package.json
├── tailwind.config.js
└── src/
    ├── App.tsx                     # Root layout, auth state, and view routing
    ├── main.tsx                    # App entry point & Supabase initialization
    ├── components/
    │   ├── common/                 # Badge, JarvisBot, KPICard, Modal
    │   └── layout/                 # Header, Sidebar
    ├── data/
    │   └── mockData.ts             # Simulated building & module datasets
    ├── lib/
    │   └── supabase.ts             # Supabase client setup
    ├── types/
    │   └── index.ts                # Shared TypeScript interfaces
    └── views/                      # Dashboard, DigitalTwin, Energy, CCTV, etc.
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- A **Supabase** project (for live energy & solar telemetry in `EnergyView`)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root (ignored by Git via `*.local`) and provide your Supabase credentials:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

#### Expected Supabase Schema (Energy & Solar)

`src/views/EnergyView.tsx` and `src/lib/supabase.ts` query the following tables (currently filtered by `building_id = 'industrial3'`):

- **`energy_readings`**: `id`, `building_id`, `timestamp_utc`, `grid_import_interval_kwh`
- **`solar_readings`**: `building_id`, `timestamp_utc`, `pv_roof_interval_kwh`, `pv_facade_interval_kwh`

### 3. Run the Development Server

```bash
npm run dev
```

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Type-check (`tsc -b`) and build for production (`vite build`) |
| `npm run lint` | Run `oxlint` across the codebase |
| `npm run preview` | Preview the production build locally |

---

## Data Note

- **Live Data**: `EnergyView` fetches grid import and solar generation readings from Supabase when configured.
- **Simulated Data**: Other operational modules (3D floor telemetry, CCTV, emergency, attendance, parking, complaints, waste, predictive maintenance, and AI chat responses) currently use simulated data defined in `src/data/mockData.ts`, along with UCI Machine Learning Repository & Kaggle Energy dataset attribution.
