# PeakPick Deployment

Repo này chạy bản PeakPick đã tách microservices. Mỗi backend service được build từ một repo riêng, có Dockerfile riêng và có PostgreSQL database riêng khi service cần lưu dữ liệu.

## Repo Cần Đặt Cùng Cấp

```text
peakpick-api-gateway
peakpick-identity-service
peakpick-catalog-service
peakpick-order-service
peakpick-slot-service
peakpick-store-ops-service
peakpick-inventory-service
peakpick-notification-service
peakpick-analytics-service
peakpick-frontend
peakpick-deployment
```

## Kiến Trúc Runtime

```text
Frontend
-> API Gateway
-> REST đến từng microservice

Order / Slot / Store Ops / Inventory / Notification / Analytics
-> RabbitMQ domain events

Identity DB
Catalog DB
Order DB
Slot DB
Store Ops DB
Inventory DB
Notification DB
Analytics DB
```

## Chạy Local

```bash
docker compose up --build
```

URL local:

| Thành phần | URL |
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

## Free Domain

Có thể dùng `sslip.io` cho domain miễn phí không cần tài khoản. Nếu IP server là `103.90.225.235`, domain có thể là:

```text
peakpick-103-90-225-235.sslip.io
```

File `.env.production` ví dụ:

```env
PEAKPICK_AUTH_SECRET=replace-with-long-random-secret
PUBLIC_DOMAIN=peakpick-103-90-225-235.sslip.io
PUBLIC_API_BASE_URL=https://peakpick-103-90-225-235.sslip.io
CORS_ORIGINS=https://peakpick-103-90-225-235.sslip.io
```

Nếu server chưa có reverse proxy:

```bash
docker compose --env-file .env.production --profile caddy up -d --build
```

Nếu server đã có Nginx trên port `80` và `443`, không bật Caddy. Dùng Nginx để proxy:

```text
/health, /routes, /identity/*, /catalog/*, /orders/*, /slots/*,
/store/*, /inventory/*, /notifications/*, /analytics/*
-> http://127.0.0.1:8000

/*
-> http://127.0.0.1:5173
```

## Deploy Trên VPS Hiện Tại

```bash
cd /opt/peakpick-split/peakpick-deployment
docker compose --env-file .env.production up -d --build
```

App đang live tại:

```text
https://peakpick-103-90-225-235.sslip.io
```
