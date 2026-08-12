# CrediSphere Production v5

A production-oriented JSON-backed SaaS foundation for small-shop credit/udhaar management. It is designed to be launchable after environment configuration, payment-provider onboarding, HTTPS deployment, legal/privacy review, and security testing.

## Included
- Multi-shop isolation (`shopId` on all tenant data)
- Owner/admin/staff roles
- Shop signup + login + password change
- Customer CRUD, archive/restore, credit limits
- Customer portal via opaque token link (no customer password required)
- Balance + transaction history
- Customer statement PDF + transaction receipt/invoice PDF
- UPI intent QR
- Razorpay dynamic UPI QR backend + raw-body webhook signature verification + idempotency
- AI customer chat + admin collection insights via Groq
- Hindi/Hinglish voice input/output in supported browsers
- CSV export
- Automatic/manual backups + owner restore
- Audit log
- Subscription plan metadata (billing provider must be connected before charging)
- Vite 7 + React plugin 5 compatibility fix

## Run locally
### Backend
```powershell
cd backend
npm install
copy .env.example .env
npm start
```
Backend: http://localhost:4000

### Frontend
```powershell
cd frontend
npm install
npm run dev
```
Frontend: http://localhost:5173

Default seeded local login is `admin / Admin@12345` only when users.json is empty and `.env` does not override it. Change it immediately.

## AI
Set `GROQ_API_KEY` and optionally `GROQ_MODEL`. AI is disabled when no key is present.

## Payments
UPI QR works from the shop UPI ID. Razorpay QR + verified ledger posting requires a Razorpay account, API credentials, public HTTPS webhook URL, and webhook secret. Do not mark payments as paid from frontend UI.

## Production checklist
1. Use a long random JWT secret and unique admin password.
2. Set `FRONTEND_URL` to the HTTPS domain.
3. Configure a payment provider and verify webhook signatures.
4. Put the backend behind HTTPS/reverse proxy and restrict CORS.
5. Back up the JSON data directory off-server.
6. Add privacy policy, terms, refund/payment policy and business/contact details appropriate to your jurisdiction.
7. Run security, concurrency, restore, payment and failure-mode tests before onboarding paying shops.
8. JSON is intentionally retained for this version; for high concurrency/large scale, migrate the repository layer to a transactional database without changing the API contract.

## Important
This package cannot create your cloud account, domain, payment account, tax/legal documents, or third-party API credentials. Those are external launch steps.

## v5.0.1 maintenance fixes
- Added Active/Archived customer views with restore flow.
- Fixed authenticated CSV/PDF actions that previously opened protected endpoints without the JWT header.
- Fixed new-customer portal link being hidden by immediate modal close.
- Added safer customer/transaction error handling and responsive/mobile polish.
