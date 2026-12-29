<p align="center">
  <img src="./assets/logo.svg" alt="FleetNav Pro Logo" width="88" height="88" />
</p>

<h1 align="center">FLEETNAV PRO</h1>

<p align="center">
  <strong>Visualize every outlet. Navigate with intelligence. Deliver without delay.</strong>
</p>

<p align="center">
  FleetNav Pro is an intelligent store navigation and geospatial mapping platform featuring high-capacity marker clustering, deterministic customer color coding, worldwide search, TomTom traffic-aware routing, and a secured admin dataset portal.
</p>

<p align="center">
  <a href="https://navigation-system3.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/navigation-system/releases/download/v1.1.0/navigation-system-source-v1.1.0.zip"><strong>Download Source Code (v1.1.0)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/navigation-system/releases/tag/v1.1.0"><strong>Release Notes</strong></a>
</p>

---

## About the Project

**FleetNav Pro** helps logistics and field teams visualize and navigate across **4,344+ store/outlet locations** (4,345 dataset records across Delhi NCR districts) with zero framework bloat and production-grade API hardening.

- **High-Capacity Outlet Clustering**: Renders thousands of outlet pins smoothly using Leaflet MarkerCluster while keeping all markers visible underneath active navigation routes.
- **Deterministic Customer Color Coding**: Uses FNV-1a 32-bit hashing with golden-ratio HSL distribution so every customer gets a consistent, high-contrast color across sessions.
- **Traffic-Aware Turn-by-Turn Navigation**: Powered by TomTom Routing API v1 (with kinematic road-network fallback) supporting live GPS tracking, cross-track deviation detection, automatic route recalculation, simulation mode, and Web Speech API voice guidance.
- **Universal Worldwide Search & Reverse Geocoding**: Multi-source search combining TomTom Search API, Photon Geocoder, OpenStreetMap Nominatim, and raw `lat, lng` coordinates.
- **Custom Origins & Route Waypoints**: Pick any starting point (GPS, search, or click on map), swap origin/destination, and inspect live ETA estimates inside a collapsible mobile-friendly HUD.
- **Multi-Attribute Filtering**: Filter dynamically across districts (`DB 1`, `DB 2`, `DB 3`), outlet types (`VISI`, `NVISI`), and combined customer groups.
- **Secured Admin & Dataset Portal**: Upload Excel (`.xlsx`, `.xls`) or `.csv` datasets with SheetJS parsing, file size/row limits, duplicate detection, coordinate bounds validation, CSV formula injection neutralization, append/replace deployment, single-store insertion, and authenticated export.
- **Hardened Backend Architecture**: HMAC-SHA256 bearer-token authentication (`/api/auth`), role-based access control (`ADMIN`, `OPERATOR`, `VIEWER`), SSRF-protected routing proxy (`/api/route`), sliding-window rate limiting, strict CORS, CSP/HSTS headers, SRI-pinned CDN assets, and structured audit logging.

---

## Technology Stack

- **Frontend**: Pure HTML5, CSS3, Vanilla JavaScript (ES6 Modules)
- **Mapping & Data**: Leaflet 1.9.4, Leaflet.markercluster 1.5.3, SheetJS (`xlsx` 0.18.5), Google Maps / OSM / TomTom / CARTO tile layers
- **Routing & Geocoding**: TomTom Routing & Search API v1, Photon Geocoder, OpenStreetMap Nominatim
- **Backend**: Vercel Serverless Functions (Node.js ES Modules), standalone local admin server (`admin_server.js`), HMAC-SHA256 auth, custom rate limiter & audit logger
- **Data Storage**: RFC-4180 CSV geodatabase (`data/outlets.csv`, with optional shared Redis storage for hosted edits)
- **Deployment**: Vercel (static frontend + Node.js serverless API + strict security headers)

---

## Download Source Code

Source files are distributed cleanly as a sanitized release archive with **no API keys, credentials, passkeys, `.env` files, `.vercel` metadata, or `node_modules`** included.

| Property | Value |
| --- | --- |
| **Archive** | `navigation-system-source-v1.1.0.zip` |
| **Version** | `v1.1.0` |
| **Size** | `212.17 KB` (`217,257` bytes) |
| **Direct Download** | [Download navigation-system-source-v1.1.0.zip](https://github.com/PratyushRaj03/navigation-system/releases/download/v1.1.0/navigation-system-source-v1.1.0.zip) |
| **SHA256** | `ac87cd2530bc239a44360a037ec293556bdb774d585bddce4a44a7351bfd33e8` |

### Verify Checksum (Windows PowerShell)

```powershell
Get-FileHash .\navigation-system-source-v1.1.0.zip -Algorithm SHA256
```

See [CHECKSUMS.txt](./CHECKSUMS.txt) and [CHANGELOG.md](./CHANGELOG.md) for verification details and release history.

---

## Quick Local Setup (After Extracting)

```bash
# 1. Copy .env.example to .env and configure your credentials
#    Set TOMTOM_API_KEY (optional free tier), JWT_SECRET, ADMIN_PASSKEY, ADMIN_PASSWORD, OPERATOR_PASSKEY

# 2. Start the customer navigation dashboard (port 8080)
python -m http.server 8080
# or: npx -y serve -l 8080 .

# 3. Start the hardened admin portal API server (port 8081)
node --env-file=.env admin_server.js

# 4. Run automated functional & security test suites
node tests/test_suite.js
node tests/security_test_suite.js
```

Local ports:
- **Customer Map Dashboard**: `http://localhost:8080/`
- **Admin Portal Server**: `http://localhost:8081/`

*Note: Without a TomTom API key, routing automatically falls back to high-fidelity simulation mode so map rendering, clustering, search, filtering, and turn-by-turn UI can still be tested locally.*

---

## Live Demo

Visit the official web app: **https://navigation-system3.vercel.app**

- Public visitors can explore the interactive map, search local outlets and worldwide locations, filter outlets, and calculate routes without signing in.
- Administrative dataset imports, single-store creation, and bulk exports require server-verified credentials configured via Vercel environment variables.

---

## Security & Disclaimer

- No API keys, private tokens, passkeys, or `.env` secrets are published in this repository or release archive. Users supply their own credentials via local `.env` files copied from `.env.example` or through Vercel Project Environment Variables.
- No application is completely invulnerable. Always configure strong secrets, restrict upstream TomTom API key domains, and enable platform WAF protections in production.

---

## Developer

**Pratyush Raj Srivastava**  
GitHub: [https://github.com/PratyushRaj03](https://github.com/PratyushRaj03)

**Contributor**  
Arpit Jain — [https://github.com/arpitt-jain](https://github.com/arpitt-jain)
