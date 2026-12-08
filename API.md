# FoodBridge – Schema, API & Architecture
## Architecture
Browser (React + Tailwind, served statically) → Express REST API (JWT, role middleware) → MongoDB (Mongoose). `ai_modules/` is called by the API (matching, forecast, impact, assistant). All AI output is rule-based/statistical and labelled "simulated".
## Collections
- **User**: name, email (unique), password (bcrypt), role (donor|organizer|ngo|volunteer|admin), verified, address, lat, lng, accepts[], capacity
- **Donation**: donor→User, name, category, quantity(kg), preparedAt, expiresAt, storage, allergens, address, lat, lng, pickupTime, imageUrl, status, requestedBy→User, volunteer→User
- **Notification**: user→User, message, read
## Endpoints (JWT in `Authorization: Bearer <token>`)
| Method | Path | Roles |
|---|---|---|
| POST | /api/auth/register, /api/auth/login | public |
| GET | /api/donations?category=&minQty= | any (role-scoped view) |
| POST | /api/donations | donor, organizer |
| POST | /api/donations/:id/request | verified NGO |
| POST | /api/donations/:id/status {status} | donor/organizer (accept, reject, ready, cancel), volunteer (picked, delivered) |
| GET | /api/donations/:id/matches | donor, organizer |
| GET | /api/analytics | any |
| GET | /api/notifications | any |
| POST | /api/assistant {q} | public |
| GET | /api/admin/users, PATCH /api/admin/users/:id/verify | admin |
## Status flow
available → requested → accepted → ready → picked → delivered. Past `expiresAt`, unfinished donations become **expired** and cannot be requested. Donors may cancel before pickup.
## Future enhancements
Image upload, Google Maps embed, email notifications, reviews, separate Request/Delivery collections, real ML forecasting, automated tests, Vite/React build.
