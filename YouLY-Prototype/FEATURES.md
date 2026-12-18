# YouLY Prototype – Feature Coverage

| Area | Included in this demo |
|---|---|
| Customer app | Catalogue, search, cart, booking, cleaner choice, booking history, reschedule/cancel, refunds, payments demo, family, subscriptions, chat, tracking simulation, support |
| Provider app | Profile/KYC demo, services, accept/reject/start/OTP-complete, calendar, attendance, leave, work proof, wallet, 10% commission, withdrawal, bank demo, incentives |
| Admin panel | Approvals, bookings, customers/providers, service CRUD, admin role simulator, city/area, commission/tax, refunds, withdrawals, complaints, CSV reports, fraud review, audit, backup/restore |
| Shared | Responsive UI, localStorage persistence, validation/toasts/empty states, demo reset |

## Workflow notes
- Customer and Provider profiles must be approved by Admin before service workflows.
- Customer can optionally select an approved Provider. If no Provider is selected, any approved Provider can see the request.
- Provider completion requires the demo OTP `1234`; Customer can view it in booking details.
- YouLY commission is fixed at 10% of completed service amount in the demo.

## QA status
The source ZIP integrity is checked after packaging. A full Vite production build and browser end-to-end test were not completed in this environment because dependency installation timed out. Please run `npm install` and `npm run dev` locally and report any terminal/browser error for correction.
