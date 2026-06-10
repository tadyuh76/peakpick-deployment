# PeakPick Deployment

This repo runs the split PeakPick microservices locally.

The source code lives in sibling repositories:

- `peakpick-api-gateway`
- `peakpick-identity-service`
- `peakpick-catalog-service`
- `peakpick-order-service`
- `peakpick-slot-service`
- `peakpick-store-ops-service`
- `peakpick-inventory-service`
- `peakpick-notification-service`
- `peakpick-analytics-service`
- `peakpick-frontend`

Each backend service is built from its own repo and owns its own PostgreSQL database. RabbitMQ is shared as the event broker.

Run from this repo:

```bash
docker compose up --build
```

Free domain option:

`sslip.io` and `nip.io` map a hostname with an embedded IP address back to that IP. For example, if the server IP is `203.0.113.10`, use:

```env
PUBLIC_DOMAIN=peakpick-203-0-113-10.sslip.io
PUBLIC_API_BASE_URL=https://peakpick-203-0-113-10.sslip.io
CORS_ORIGINS=https://peakpick-203-0-113-10.sslip.io
```

Then run:

```bash
docker compose --profile caddy up -d --build caddy frontend api-gateway
```

Caddy listens on ports `80` and `443`, proxies API paths to the API Gateway, and proxies the rest to the frontend.
If the server already has Nginx on `80` and `443`, do not enable the Caddy profile. Use Nginx as the public reverse proxy instead.

Useful URLs:

| Component | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API Gateway | http://localhost:8000 |
| RabbitMQ UI | http://localhost:15672 |
| Identity Service | http://localhost:8008/docs |
| Catalog Service | http://localhost:8001/docs |
| Order Service | http://localhost:8002/docs |
| Slot Service | http://localhost:8003/docs |
| Store Operations Service | http://localhost:8004/docs |
| Inventory Service | http://localhost:8005/docs |
| Notification Service | http://localhost:8006/docs |
| Analytics Service | http://localhost:8007/docs |
