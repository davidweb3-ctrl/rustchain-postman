# RustChain API Postman Collection

Complete Postman collection for RustChain API.

## Import

1. Open Postman
2. Click "Import" → "File"
3. Select `rustchain-api-collection.json`

## Endpoints

| Name | Method | URL |
|------|--------|-----|
| Health Check | GET | /health |
| Get Miners | GET | /api/miners |
| Get Epoch | GET | /epoch |
| Wallet Balance | GET | /wallet/balance?wallet_id={id} |

## Variables

- `wallet_id`: Your RustChain wallet ID (default: RTCdefault)

## Bounty

Submitted for [Postman Collection Bounty](https://github.com/Scottcjn/rustchain-bounties/issues/1617)

**Reward:** 3 RTC
