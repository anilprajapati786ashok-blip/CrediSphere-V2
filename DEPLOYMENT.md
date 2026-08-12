# CrediSphere v5 deployment map

## Recommended launch architecture
- Frontend: Vercel/Netlify/static hosting OR serve `frontend/dist` from a reverse proxy.
- Backend: Ubuntu VPS/container behind Nginx/Caddy with HTTPS.
- JSON data: persistent volume, plus off-server backup.
- Payment webhook: public HTTPS endpoint `POST /api/payments/razorpay/webhook`.

## Environment
Set all values in `backend/.env` and never commit the file.

Required for production:
- `JWT_SECRET`
- `ADMIN_PASSWORD` for first seed only
- `FRONTEND_URL`
- Razorpay keys + `RAZORPAY_WEBHOOK_SECRET` if gateway payments are enabled
- `GROQ_API_KEY` if AI is enabled

## HTTPS and reverse proxy
Terminate TLS at Nginx/Caddy. Proxy `/api` to backend port 4000. If using the combined Dockerfile, proxy the whole domain to port 4000 and let the backend serve the built frontend.

## Payment webhook
Configure the provider webhook to:
`https://YOUR-DOMAIN.example/api/payments/razorpay/webhook`

The backend uses the raw request body for HMAC verification and ignores duplicate event IDs.

## Important production limitation
This v5 intentionally keeps JSON persistence because that was the requested product constraint. JSON is suitable for a controlled pilot/small deployment but is not the ideal long-term storage engine for high concurrency. Before large scale, migrate the repository layer to a transactional database while keeping the API contract stable.

## Legal/operational launch
Before charging businesses, add your company/contact details, privacy policy, terms, payment/refund policy, support process, applicable tax/invoicing setup, and data retention/deletion process appropriate to your jurisdiction. Payment-provider onboarding and merchant verification are external requirements.
