# AraraHQ Postman Collection

[![Docs](https://img.shields.io/badge/Docs-docs.ararahq.com-orange)](https://docs.ararahq.com)

Official Postman collection for the [AraraHQ API](https://ararahq.com). Try the main endpoints without writing code.

AraraHQ: WhatsApp for Brazilian companies. Team inbox with AI, campaigns and systems connected through the API.

## Quick Start

1. **Import** — Open Postman → Import → drag `AraraHQ.postman_collection.json`
2. **Set API Key** — Go to the collection's Variables tab → set `api_key` to your `ara_live_...` key
3. **Send** — Pick any request and hit Send

## What's Included

| Folder | Requests | Description |
|--------|----------|-------------|
| Messages | 10 | Templates, freeform, media, scheduling, batch, SMS, email, upload |
| Templates | 6 | Create, list, status, analytics, delete |
| Campaigns | 5 | Create, list, get, estimate cost, cancel |
| Conversations | 4 | List, history, reply, 24h window |
| Contacts | 4 | List, get, batch upsert, stats |
| AI Brain | 7 | Knowledge base, configuration, test, handoffs |
| Phone Numbers | 1 | List organization numbers |
| Wallet & Metrics | 5 | Balance, statement, metrics, message history |
| Webhook Deliveries | 4 | Delivery log, retry, test |
| Public | 1 | Health check |

**47 requests** for the main API key endpoints. The full reference is at [docs.ararahq.com](https://docs.ararahq.com). API keys and the webhook URL are managed in the dashboard.

## Authentication

All requests use Bearer token auth with your API key:

```
Authorization: Bearer ara_live_...
```

Every key is a production key (`ara_live_...`): requests send real messages.

## Get Your API Key

1. Open the AraraHQ dashboard at [app.ararahq.com](https://app.ararahq.com)
2. Go to API Keys
3. Create a key

## License

MIT - [AraraHQ](https://ararahq.com)
