# YouLY – Complete Frontend Demo Prototype

**Brand:** YouLY  
**Tagline:** Your Home. Your Help.  
**Scope:** Customer App + Provider/Cleaner App + Admin Panel  
**Mode:** Frontend-only interactive demo (React + Vite + browser localStorage)

## Run locally
1. Extract the ZIP.
2. Open the `YouLY-Prototype` folder in VS Code.
3. Open Terminal in that folder.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local URL shown by Vite (normally `http://localhost:5173/`).

## Demo login
Choose Customer, Provider, or Admin on the login screen. Enter a name, email and any password of at least 4 characters. For Admin, the email must contain `admin` (example: `admin@youly.demo`). Customer and Provider profiles require completion and Admin approval before booking/provider work is enabled.

## Suggested end-to-end demo
1. Sign in as a Customer, complete profile and submit it for approval.
2. Sign out; sign in as Admin using `admin@youly.demo`; open Approvals and approve the Customer.
3. Sign out; sign in as Provider, complete provider profile (include service specialization and bank demo details), submit it.
4. Sign in as Admin and approve the Provider.
5. Sign in as Customer, browse services, add services, optionally select an approved cleaner in **Find a Cleaner**, then submit a booking.
6. Sign in as the selected Provider (or any approved Provider if no cleaner was selected), accept the request and start the job.
7. Open Customer booking details to view the demo completion OTP (`1234`). Enter it from the Provider booking screen to complete the job.
8. Check Customer booking history, Provider earnings/wallet and Admin reports/withdrawals/refunds.

## Included workspaces and prototype features
### Customer
- Home dashboard and full 6-category / 118-service catalogue.
- Search, category filters, service details, booking list and booking request.
- Find & compare approved cleaner profiles; preferred cleaner selection.
- Booking history, details, timeline, reschedule and cancellation.
- Refund requests/status, saved payment method demo, subscriptions.
- Favourites, family profiles, saved addresses, recurring bookings and reminders.
- Chat board, simulated live tracking, support and emergency support ticket.

### Provider / Cleaner
- Profile setup and manual admin approval.
- Service selection, booking requests, accept/reject/start/complete workflow.
- Completion OTP simulation (`1234` for demo bookings).
- Work calendar, attendance, leave, work-proof image upload.
- Gross earnings, fixed 10% YouLY commission, net wallet and withdrawal request.
- Bank & settlement demo, performance and incentive requests.

### Admin
- Dashboard, bookings, customer/provider activity and profile/KYC approvals.
- Service catalogue add/enable/disable/delete and service/pricing views.
- Admin role simulator, city/area management, commission/tax settings.
- Complaints, refunds, withdrawal approvals, reports/CSV, fraud review and audit log.
- Platform integration readiness checklist and browser JSON backup/restore.
- Reset demo data control in Backup & Restore.

### Shared prototype behaviour
- LocalStorage persistence for demo records in the same browser/device.
- Form checks, empty states, status feedback/toasts and responsive layouts.
- Booking status history and demo commission calculations.

## Important limitations – not production software
- No backend, MongoDB, cloud sync, secure authentication or production authorization.
- No real payment collection, refunds, bank transfer, SMS OTP, push notifications or real-time chat.
- GPS/tracking is illustrative only; no live device location is read.
- Completion OTP is a fixed demo code (`1234`), not a secure OTP service.
- KYC, bank verification, admin roles, tax, fraud and support are simulations.
- Do not enter real Aadhaar, PAN, bank, card or other sensitive details. Use dummy demo data only.
- Data is local to the browser/device. Clearing browser storage removes demo records. Export a JSON backup before resetting.

This ZIP is intended for product demonstration and prototype testing only. Production launch requires backend engineering, security/privacy review, real integrations and independent QA.

## Public demo login accounts
The login screen visibly displays the demo credentials and lets visitors select a role to autofill the login form:

| Role | Demo ID | Password |
|---|---|---|
| Admin | admin@gmail.com | 1234 |
| Customer | cutomer@gmail.com | 1234 |
| Provider | provider@gmail.com | 1234 |

These credentials are intentionally public for demonstration purposes only. Do not use them for real accounts or production authentication.
