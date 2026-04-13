# stellartrade-api

> StellarTrade backend API — off-chain data aggregation, KYC middleware, analytics, and price feeds.

---

## Overview

The backend API serves the frontend with off-chain data, handles KYC flows, aggregates price feeds, and indexes Soroban contract events for fast querying.

---

## Structure

```
stellartrade-api/
├── src/
│   ├── routes/
│   │   ├── assets.ts       # Asset list and price data
│   │   ├── portfolio.ts    # User portfolio queries
│   │   ├── trades.ts       # Trade history
│   │   ├── yield.ts        # Yield product data
│   │   ├── kyc.ts          # KYC verification flows
│   │   └── ecosystem.ts    # Discovery layer data
│   ├── services/
│   │   ├── horizon.ts      # Stellar Horizon API client
│   │   ├── prices.ts       # Price feed aggregation
│   │   ├── kyc.ts          # KYC provider integration
│   │   └── notifications.ts# Alert and notification service
│   ├── middleware/
│   │   ├── auth.ts         # Wallet signature verification
│   │   ├── rateLimit.ts    # Rate limiting
│   │   └── validate.ts     # Request validation
│   ├── db/
│   │   ├── schema.sql      # PostgreSQL schema
│   │   ├── migrations/     # Database migrations
│   │   └── queries/        # SQL query helpers
│   └── index.ts
├── tests/
├── .env.example
└── package.json
```

---

## API Endpoints

### Assets
```
GET  /api/assets                    — list all supported tokenized assets
GET  /api/assets/:code              — asset details + current price
GET  /api/assets/:code/chart        — OHLC price history (1D/1W/1M)
GET  /api/assets/:code/whales       — smart wallets holding this asset
```

### Portfolio
```
GET  /api/portfolio/:address        — user's full portfolio
GET  /api/portfolio/:address/trades — trade history for address
GET  /api/portfolio/:address/pnl    — realized and unrealized P&L
```

### Yield
```
GET  /api/yield                     — available yield products + APY
GET  /api/yield/:product            — product details
GET  /api/yield/:product/:address   — user's position in a product
```

### Ecosystem Discovery
```
GET  /api/ecosystem/projects        — all listed Stellar RWA projects
GET  /api/ecosystem/projects/:id    — individual project details
POST /api/ecosystem/submit          — submit a project for listing
```

### KYC
```
POST /api/kyc/tier1/start           — initiate Tier 1 KYC (email + phone)
POST /api/kyc/tier1/verify          — verify Tier 1 OTP
POST /api/kyc/tier2/start           — initiate Tier 2 KYC (ID + selfie)
GET  /api/kyc/status/:address       — get KYC tier for wallet address
```

---

## Database Schema

```sql
CREATE TABLE users (
  wallet_address  VARCHAR(56) PRIMARY KEY,
  kyc_tier        INTEGER DEFAULT 0,
  kyc_verified_at TIMESTAMP,
  created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE trades (
  id              SERIAL PRIMARY KEY,
  wallet_address  VARCHAR(56) NOT NULL,
  asset_code      VARCHAR(12) NOT NULL,
  direction       VARCHAR(4) NOT NULL,
  usdc_amount     NUMERIC NOT NULL,
  asset_amount    NUMERIC NOT NULL,
  price_usd       NUMERIC NOT NULL,
  tx_hash         VARCHAR(64),
  created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE asset_prices (
  asset_code      VARCHAR(12) NOT NULL,
  price_usd       NUMERIC NOT NULL,
  recorded_at     TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (asset_code, recorded_at)
);

CREATE TABLE ecosystem_projects (
  id              SERIAL PRIMARY KEY,
  name            VARCHAR(100) NOT NULL,
  description     TEXT,
  website         VARCHAR(200),
  category        VARCHAR(50),
  tvl_usd         NUMERIC,
  token_address   VARCHAR(56),
  verified        BOOLEAN DEFAULT FALSE,
  created_at      TIMESTAMP DEFAULT NOW()
);
```

---

## Getting Started

```bash
npm install
cp .env.example .env
npm run migrate
npm run dev
```

---

## Environment Variables

```env
PORT=3001
DATABASE_URL=postgresql://user:password@localhost:5432/stellartrade
STELLAR_NETWORK=testnet
HORIZON_URL=https://horizon-testnet.stellar.org
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
KYC_PROVIDER_API_KEY=
KYC_PROVIDER_URL=
PRICE_FEED_API_KEY=
JWT_SECRET=
ADMIN_API_KEY=
```

---

## Related Repos

- [stellartrade-app](https://github.com/Juwonlo/stellartrade-app) — Frontend that queries this API
- [stellartrade-indexer](https://github.com/Juwonlo/stellartrade-indexer) — Indexer that writes to the same database
