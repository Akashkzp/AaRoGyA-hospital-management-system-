# Arogya Ultra: Enterprise Healthcare Grid 🏥🚀

**Arogya Ultra** is a full-stack, distributed healthcare operating system specifically engineered to bridge the digital divide in rural sectors. It acts as an interconnected web connecting **Patients**, **Doctors**, **ASHA Workers (Community Providers)**, **Diagnostic Labs**, **Pharmacies**, and high-level **Administrators**.

---

## 🌟 Core Micro-Applications (Role-Based Dashboards)

Our architecture dynamically shifts based on the authenticated user's role, loading vastly different enterprise hubs:

1. **Patient Portal (`PatientDashboard.jsx`)**
   - **Triage AI Bot**: Conversational intelligent diagnostics right from the dashboard.
   - **Tactical Wellness Score**: A gamified, dynamic `<svg>` ring grading health based on recent activity.
   - **Digital Wallet**: Simulated Arogya Shield topography with UI Top-Up flows.

2. **Doctor Command Center (`DoctorDashboard.jsx`)**
   - **LLM Scribe Integration**: An AI-powered glowing ⚡ action button instantly parses patient notes into verified medical transcriptions.
   - **Consultation Room**: Includes an immersive robotic Telemetry HUD (E2E Latency, Jitter indicators) simulating high-grade WebRTC environments.

3. **ASHA Frontline Hub (`AshaDashboard.jsx`)**
   - **Citizen Mapping**: Real-time geospatial tracking of localized village zones.
   - **Interactive Wiki Modal**: Quick-reference medical protocols covering maternal, neonatal, and outbreak scenarios.

4. **Laboratory Diagnostics (`LabDashboard.jsx`)**
   - **Spectral Auto-Analyze**: Employs backend-mocked time simulations (`setTimeout`) to simulate fast-path AI pathology scans on incoming blood/lab requests.

5. **Pharmacy Control (`PharmacyDashboard.jsx`)**
   - **Predictive Restocking Intelligence**: A system widget intelligently advising automated medication supply chain scaling based on regional heatmap outbreak data.

6. **Admin Telemetry Tower (`Dashboard.jsx` / `NetMap`)**
   - **Real-Time Drone Logistics**: An automated tracker for mapping emergency drug deliveries.
   - **Satellite Heatmaps**: Deep visualizations of sector-wide anomalies and triage overloads.

---

## 🛠️ Technical Stack & Architecture

- **Frontend Core**: React 18, Vite, React Router (`react-router-dom`)
- **Aesthetics Elements**: Custom CSS Keyframes (`index.css`), Glassmorphism Panels (`rgba(255,255,255,0.85)`), Lucide-React (`lucide-react`)
- **Backend Node Service**: Express.js, Socket.io, Node-Cache (`backend/`)
- **Database Architecture**: Connects seamlessly with Aiven-hosted MySQL databases routing Auth, Vitals, and Medical Orders.

---

## 🏃 Launch Instructions

### 1. Boot up the Backend Server
```bash
cd backend
npm install
npm run dev
```
*(Runs on localhost:5000)*

### 2. Launch the Front-End Hub
```bash
cd frontend-web
npm install
npm run dev
```
*(Runs on localhost:5173)*

### 3. Exploring the Platform
Log in universally via `http://localhost:5173/login`. Depending on the mock JWT token scope or hardcoded mock roles in the Global Navigation menu, you can hit the "Switch Perspective" dropdown to hot-swap into any of the 6 specialized enterprise dashboards to view the various AI mechanics and networking features.

---

> Built rigorously over **20 independent iterative phases** — ensuring UI integrity, predictive supply-chain automation, LLM simulation, and real-time frontend event reactivity.
