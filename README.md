# TechBoy TV Stream, Download & FimiPay Backend (Render.com)

Node.js (Express) backend service for TechBoy TV Android app. Resolves video streams and processes FimiPay Mobile Money USSD Push server donations (`M-Pesa`, `Mixx by Yas / Tigo Pesa`, `Airtel Money`, `HaloPesa`).

## Render.com Environment Variables (Weka Kwenye Render Dashboard)

Nenda kwenye **Render Dashboard -> Service yako (`techboy-tv-api`) -> Environment**, kisha ongeza:

| Key | Value |
|---|---|
| `FIMIPAY_SECRET_KEY` | Secret Key yako kutoka FimiPay Dashboard (`sk_live_...` au `sk_test_...`) |
| `FIMIPAY_BASE_URL` | `https://fimipay.com/api/v1` (hiari, ndiyo default) |

## Endpoints

- `GET /` - Health check & FimiPay configuration status
- `POST /api/donate/initiate` - Tuma USSD Push (`{ phone, amount, name }`, kiwango cha chini `TZS 2000`)
- `POST /api/donate/status` - Kagua hali ya malipo (`{ order_id }`)
- `GET /api/donate/status/:orderId` - Kagua hali ya malipo kwa Order ID
- `POST /api/donate/webhook` - FimiPay Webhook URL
- `GET /api/download/movie/:tmdbId` - Resolve movie stream URL
- `GET /api/download/tv/:tmdbId/:season/:episode` - Resolve TV series episode stream URL
- `GET /api/proxy?url=...` - Stream proxy with headers
