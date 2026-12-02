# Hicore Opus28

Spend crypto at Touch 'n Go merchants. Hicore Opus28 is an **instruction-only bridge**: it never holds user crypto
or ringgit and keeps no balances. The user's funds stay in their own Hata account. The backend stores only an
encrypted authorisation, and uses it to send a sell order to that account and a payment instruction paid from it.

```
 Mobile (Expo)  ──HTTPS/JWT──▶  backend/server.js  ──user-authorised orders──▶  Hata (user's own account)
 App.js                         records of instructions  ──payment instruction─▶  Touch 'n Go / payout partner
                                (SQLite, no balances)  ◀──webhooks────────────  payout results
```

## The JIT loop (sell first, pay second)

| Step | Status | What happens |
|---|---|---|
| 1 | `QUOTED` | `POST /v1/quotes` prices the payment from the live Hata bid minus a safety margin and the exchange fee allowance (20 s TTL). Nothing is sent yet. |
| 2 | `SELLING` | `POST /v1/payments/:id/confirm`: with the user's approval, an IOC sell order goes to **their** Hata account at the quote floor price. Hata itself enforces that they hold the crypto. |
| 3 | `SOLD` | Fill confirmed and net proceeds cover the payment. Not filled: `FAILED`, and nothing moved. |
| 4 | `PAYOUT_PENDING` → `PAID` | The payment instruction pays the merchant, and our fee as a separate line, from the user's own account. The payment id is the idempotency key. |
| ✗ | `NOT_PAID` | Sold but not paid out (payout failed, or net proceeds fell short). The ringgit is still in the user's Hata account, so there is nothing for us to refund. |

Because the sale is confirmed before the payment is instructed, a failed sale can never leave a merchant payment
unfunded. A reconciler (every 30 s) resumes any payment stuck mid-flight; Hata orders are looked up by
`clientOrderId` before re-submitting, so a retry cannot double-sell.

**Exchange fee allowance.** Each sale is sized on the quote's floor price *after* Hata's taker fee
(`EXCHANGE_TAKER_FEE_BPS`, default 25; set it to your real tier), so proceeds net of the fee still cover the payment.

## Run it locally (mock mode, no credentials)

```bash
cd backend
npm test                 # 10 end-to-end tests: link gate, happy path, not-paid, pending+webhook, replay, fee allowance, no-custody checks
npm run dev              # http://localhost:8080  (Node >= 22.5, zero npm dependencies)
```

```bash
npx create-expo-app@latest hicore-mobile --template blank && cd hicore-mobile
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs \
  react-native-screens react-native-safe-area-context expo-secure-store expo-local-authentication \
  expo-status-bar @expo/vector-icons
# replace App.js and app.json with the ones in /mobile, add .env from .env.example
npx expo start
```
In mock mode: Hata tab -> enter any code to link, then "Add 100 test USDT", then Pay. Recipients starting `FAIL` force a
payout failure, `PEND` leave it pending until a signed `/v1/webhooks/tng` call. In production the authorisation code
comes from Hata's consent page (an OAuth-style redirect).

## API

| Method | Path | Auth |
|---|---|---|
| POST | `/v1/auth/register`, `/v1/auth/login` | – |
| POST | `/v1/hata/link` · `/v1/hata/unlink` | JWT |
| GET | `/v1/me` (live balances read from the user's Hata account) · `/v1/market/ticker?asset=` | JWT |
| POST | `/v1/quotes` · `/v1/payments/:id/confirm` | JWT |
| GET | `/v1/payments` · `/v1/payments/:id` | JWT |
| POST | `/v1/webhooks/tng` | HMAC (mock) / RSA signature (live) |
| POST | `/v1/dev/mock-fund` | JWT, mock mode only |

## Before you can go live

1. **Provider adapters are unverified.** I could not find a public Hata API spec, and the public Touch 'n Go
   documentation I found covers *accepting* TNG payments through PSPs (Adyen, Checkout.com, Nuvei, HitPay), not paying
   out to a TNG wallet. `liveProviders()` in `server.js` marks every `ADAPTER` point: auth scheme, paths, field names.
   Align them with the specs from your Hata and TNG Digital onboarding, then test in their sandboxes.
2. **The bridge model depends on partner capabilities that nobody has confirmed.** Hata (or a licensed payment partner)
   must let a user authorise us to trade and pay out from their own account, without giving us the right to withdraw to
   anyone else, and must take our service fee as a separate line of the same payment. If a partner cannot do this,
   do not go live: it would force us to hold funds.
3. **Licensing.** Whether an instruction-only bridge needs any licence is a question for Malaysian counsel (Securities
   Commission for digital assets, Bank Negara for payment activity). Get a written opinion before launch.
4. **Scale-out hardening** (deliberately out of scope): Postgres instead of SQLite for multiple instances, Redis-backed
   rate limiting, refresh tokens + MFA, KYC/AML screening, secrets manager/KMS for `GRANT_ENC_KEY`, metrics and paging
   on `MANUAL_REVIEW_REQUIRED` logs.

## Deploy

```bash
cd backend && docker build -t hicore-backend .
docker run -d -p 8080:8080 -v hicore-data:/data --env-file .env hicore-backend   # behind TLS (Caddy/nginx/ALB)
```
