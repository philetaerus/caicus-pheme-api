# Pheme API 🔔

> The public REST API by [Caicus](https://web.caicus.net) to trigger automated phone calls with text-to-speech — in a single HTTP request.

Named after *Phémé*, the Greek goddess of announcements and communication, Pheme exposes Caicus's telephony capabilities through a simple, secure, and fully documented REST interface.

📖 **Interactive documentation**: [pheme.caicus.net/swagger-ui.html](https://pheme.caicus.net/swagger-ui.html)

---

## Features

- 📞 **Outbound calls** — trigger a phone call to any French number with a custom voice message
- 🗣️ **Text-to-speech** — French, English, and German voices (male or female)
- 📊 **Real-time status** — track every call event: ringing, answered, keypresses, hangup
- 🔐 **Secure by design** — time-limited API keys (4h), mandatory phone verification
- ⚡ **No SDK required** — standard REST API, documented with Swagger UI
- 🇫🇷 **Made for France** — French numbers, French voices, French support

---

## Quick Start

### 1. Create an account

[Sign up at web.caicus.net](https://web.caicus.net/signup) — free, no credit card required.

### 2. Get your API key

```bash
curl -X POST https://pheme.caicus.net/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "your@email.com", "password": "your-password"}'
```

**Response:**
```json
{
  "apiKey": "ff196e5beabd46fa9ccf185b81c2a198",
  "expiresAt": "2026-04-16T21:47:39",
  "error": null
}
```

### 3. Trigger a phone call

```bash
curl -X POST https://pheme.caicus.net/v1/call/initiate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ff196e5beabd46fa9ccf185b81c2a198" \
  -d '{
    "numberToCall": "0033666123456",
    "speechText": "Hello, this is a reminder for your appointment tomorrow at 2pm.",
    "speechLanguage": "en",
    "speechGender": "female"
  }'
```

**Response:**
```json
{
  "callId": "1776268206600:0033666123456:525:-1",
  "message": "Call initiated successfully",
  "initiatedAt": "2026-04-16T17:50:07"
}
```

### 4. Check call status

```bash
curl -X GET https://pheme.caicus.net/v1/call/1776268206600:0033666123456:525:-1/status \
  -H "X-API-Key: ff196e5beabd46fa9ccf185b81c2a198"
```

**Response:**
```json
{
  "callId": "1776268206600:0033666123456:525:-1",
  "status": "completed",
  "events": [
    { "eventType": "RINGING",                           "eventTime": "2026-04-16T17:50:07" },
    { "eventType": "ANSWER",                            "eventTime": "2026-04-16T17:50:18" },
    { "eventType": "Called person listening to speech", "eventTime": "2026-04-16T17:50:19" },
    { "eventType": "HANGUP",                            "eventTime": "2026-04-16T17:50:20" }
  ]
}
```

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/auth/login` | Authenticate and get an API key (valid 4h) |
| `GET`  | `/v1/member/me` | Get authenticated member profile |
| `POST` | `/v1/member/signupverification` | Verify your phone number (required once) |
| `POST` | `/v1/call/initiate` | Trigger an outbound call |
| `GET`  | `/v1/call/{callId}/status` | Get the status and events of a call |

Full interactive documentation: [pheme.caicus.net/swagger-ui.html](https://pheme.caicus.net/swagger-ui.html)

---

## Rate Limits

Limits reset every **60 seconds** per API key.

| Endpoint | Limit |
|----------|-------|
| `GET /v1/member/**` | 10 req/min |
| `POST /v1/call/initiate` | 60 req/min |
| `GET /v1/call/{callId}/status` | 120 req/min |

Rate limit headers are included in every response:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1713278460000
```

---

## Use Cases

- **Appointment reminders** — call your customers automatically the day before
- **Critical alerts** — notify your team by phone on incidents or deadlines
- **Order confirmations** — send a personalized voice confirmation after each purchase
- **Automated follow-ups** — reach inactive prospects with a targeted voice message

---

## Tech Stack

- Java 17
- Spring Boot
- Maven
- Swagger UI / OpenAPI 3

---

## License

This project is proprietary. © [Caicus](https://web.caicus.net) — All rights reserved.

---

## Links

- 🌐 Website: [web.caicus.net](https://web.caicus.net)
- 📖 API Docs: [pheme.caicus.net/swagger-ui.html](https://pheme.caicus.net/swagger-ui.html)
- 💼 LinkedIn: [linkedin.com/company/caicus](https://www.linkedin.com/company/caicus)
