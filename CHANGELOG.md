# Changelog

## v1.1.0

The download contains fictional sample outlets only. Updated the map, location prompt and admin interface. Added local outlet search, keyboard controls, stricter sign-in checks and improved CSV handling. Hosted edits require shared Redis storage. See REVIEW.md in the source archive for configuration.

## v1.0.0 — 2026-12-24

- Initial public release of **FleetNav Pro (Navigation System)** packaged as a clean, sanitized source archive (`navigation-system-source-v1.0.0.zip`).
- High-performance outlet visualization and traffic-aware navigation platform built with pure HTML5, CSS3, Vanilla ES6 Modules, Leaflet, MarkerCluster, and Vercel Serverless Functions.
- Added deterministic FNV-1a customer color coding across 4,344+ valid outlets and multi-district clustering (`DB 1`, `DB 2`, `DB 3`).
- Integrated universal worldwide place, apartment, landmark, and coordinate search powered by TomTom Search API, Photon Geocoder, and OpenStreetMap Nominatim.
- Added turn-by-turn navigation with live GPS tracking, cross-track deviation detection, automatic route recalculation, simulation mode, voice guidance, custom origin selection, and collapsible outlet HUD.
- Implemented hardened backend security: HMAC-SHA256 bearer-token authentication (`/api/auth`), role-based access control (`ADMIN`, `OPERATOR`, `VIEWER`), CSV formula injection defense, coordinate bounds validation, SSRF-protected routing proxy (`/api/route`), sliding-window rate limiting, strict CORS, CSP/HSTS security headers, SRI hashes, and structured audit logging.
- Verified with automated functional (`tests/test_suite.js` — 130 passing) and security (`tests/security_test_suite.js` — 57 passing) test suites.
- Sanitized `.env.example` template and source archive with zero API keys, `.env` files, passkeys, or secrets included.
