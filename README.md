# FoodBridge – Smart Food Waste Sharing Platform
Node.js/Express + MongoDB backend, React + Tailwind frontend (loaded via CDN, no build step), rule-based AI modules.
## Run
1. Install Node 18+ and MongoDB (running locally, or use an Atlas URI).
2. `cp .env.example .env` and set `JWT_SECRET`.
3. `npm install`
4. `npm run seed` (sample data)
5. `npm start` → open http://localhost:5000 (internet needed for the CDN scripts).
## Test logins
| Role | Email | Password |
|---|---|---|
| Admin | admin@foodbridge.test | Admin@123 |
| Donor | donor@foodbridge.test | Test@123 |
| NGO (verified) | ngo@foodbridge.test | Test@123 |
| NGO (pending) | pending-ngo@foodbridge.test | Test@123 |
| Volunteer | volunteer@foodbridge.test | Test@123 |
Try: donor creates a donation → NGO requests → donor accepts → marks ready → volunteer picks up → delivers. Admin verifies the pending NGO.
## Scope of this version
Implemented: JWT auth, bcrypt, role-based API, donation lifecycle with expiry blocking, NGO verification, in-app notifications, analytics + Chart.js forecast, AI matching, rule-based assistant, Google Maps links.
Not included yet: image upload, embedded Google Maps, email notifications, reviews, automated tests, separate pages for every item in the spec (pages are consolidated by role). This build has not been run against a live MongoDB; run the seed and the manual flow above first.
See `documentation/API.md` for schema, endpoints and architecture.
