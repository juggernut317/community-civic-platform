# CommUnity — Responsive Civic Engagement Platform (Prototype)

A modern, responsive, interactive frontend prototype demonstrating how **Citizens, Students, Universities, Industries, and Government Authorities** can collaborate to identify, track, and resolve local civic problems.

## Quick Start (Run Locally)

No build tools, API keys, or backend servers are required.

1. **VS Code Live Server (Recommended):**
   - Open this folder in VS Code.
   - Right-click `index.html` and select **Open with Live Server**.
2. **Or Python Built-in Server:**
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

## File Structure

- `index.html` — Semantic HTML5 structure (Landing page, Auth modal, App shell, Role views, Problem Detail & Action modals).
- `style.css` — Responsive CSS3 design system (desktop sidebar, tablet drawer, mobile bottom navigation, breakpoints for 1440px, 1024px, 768px, and 390px).
- `data.js` — Realistic Indian urban civic sample data (10 problems across 9 categories, 5 demo accounts, initiatives, petitions, simulated funding campaigns) and `LocalStorage` state persistence.
- `script.js` — Application logic, role-specific dashboards, client-side content moderation, Geolocation API + demo fallback, and interactive workflows.
- `assets/` — Local SVG logo and civic issue illustrations.

## Demo Login Credentials

All demo accounts also have **1-click login buttons** on the Landing Page and Sign-In Modal.

| Role | Name / Organization | Email | Password |
| :--- | :--- | :--- | :--- |
| **Citizen** | Ananya Sharma | `ananya.citizen@community.demo` | `demo123` |
| **Student** | Arjun Nair (Civil Engg.) | `arjun.student@community.demo` | `demo123` |
| **University** | Metro Tech University | `civiccell@metrotech.demo` | `demo123` |
| **Industry** | Apex Infra & Solar Solutions | `csr@apexinfra.demo` | `demo123` |
| **Government** | Ward 151 Municipal Office | `ward151@municipality.demo` | `demo123` |
| **Admin** | Platform Admin | `admin@community.demo` | `demo123` |

## Implemented Features

- **5 Role-Specific Dashboards:** Tailored metrics, feeds, and actions for Citizen, Student, University, Industry, and Government accounts.
- **Problem Reporting System:** Title, category, location, description, live image upload preview, Browser Geolocation API capture with Demo Coordinates fallback, and client-side content moderation + validation.
- **Problem Discovery Feed:** Search by keyword/location, filter by category and status, sort by newest/most supported/most discussed, and toggle support.
- **6-Stage Resolution Lifecycle:** `Reported` → `Under Verification` → `Open for Collaboration` → `In Progress` → `Resolved` → `Resolution Verified` with role-based status controls and discussion threads.
- **Initiatives, Petitions & Simulated Funding:** Join/volunteer, propose solutions, launch university initiatives, pledge industrial resources, sign petitions (duplicate-prevented), create petitions, and simulate crowdfunding contributions.
- **LocalStorage Persistence & Demo Reset:** All changes persist across refreshes; reset anytime from **Profile & Demo → Restore Default Demo Data**.

## Simulated Features & Future Scope

The following are intentionally simulated in the frontend for this prototype and represent future production requirements:
- Backend database, cloud authentication, and institutional/government KYC verification.
- AI-powered content moderation and ML-based problem clustering/recommendations.
- Cryptographic authenticity verification of uploaded photographs and GPS coordinates.
- Real-time push notifications, municipal API integrations, and live payment gateway processing.
