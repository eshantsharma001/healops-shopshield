# HealOps & ShopShield

A self-healing multi-service Python e-commerce prototype featuring the **ShopShield** storefront, a dedicated **Product Service**, and the **HealOps Control Room** for real-time health monitoring, chaos testing, and automated recovery.

## Screenshots

### HealOps Control Room (Watchdog, Chaos Lab & Incident History)
![HealOps Control Room](screenshots/healops-control-room.png.png)

### ShopShield E-Commerce Storefront
![ShopShield Storefront](screenshots/shopshield-storefront.png.png)

### Product Service Health Check (`GET /`)
```json
{
  "service": "product_service",
  "status": "online",
  "endpoints": [
    "/health",
    "/api/stock/1",
    "/api/stock/decrement",
    "/chaos/toggle-fail",
    "/chaos/set-delay"
  ]
}
```

## Features

- **ShopShield Storefront (`:5000`):** E-commerce web app with product search, categories, cart, sign-in, admin panel, and local UPI QR / Cash on Delivery checkout.
- **Product Service (`:5001`):** Microservice handling stock lookups, decrements, and chaos fault-injection endpoints (`/chaos/toggle-fail`, `/chaos/set-delay`).
- **HealOps Control Room (`:5050`):** Autonomous watchdog supervisor with live service health cards, Chaos Lab failure triggers (crash, latency, 500 error, traffic spike, corrupt DB), load shedding (HTTP 429), and an SQLite incident ledger.

## Local Setup

1. Install Python and create a virtual environment:
   ```powershell
   python -m venv .venv
   ```
2. Activate the virtual environment:
   ```powershell
   .venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Start the complete system:
   ```powershell
   python run_all.py
   ```

## Services & Ports

- **ShopShield Storefront:** `http://127.0.0.1:5000`
- **Admin Panel:** `http://127.0.0.1:5000/admin`
- **Product Service:** `http://127.0.0.1:5001`
- **HealOps Control Room:** `http://127.0.0.1:5050`

## Configuration & Payments

- **`SHOPSHIELD_SECRET_KEY`** — Set this to a persistent, randomly generated secret before deploying so customer sessions survive application restarts.
- **`SHOPSHIELD_UPI_ID`** — Set this to the store's actual merchant VPA to enable UPI QR payments. The QR code is generated locally and records a 12-digit UTR for manual reconciliation (it does not verify payment settlement).
- **Other Payment Methods** — Card and NetBanking orders are unavailable until a payment provider integration is configured. Cash on Delivery remains available without payment-provider credentials.
