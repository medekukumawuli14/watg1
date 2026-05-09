# WhatsApp ↔ Telegram Bridge — Blueprint

Here's a compact but detailed blueprint covering all entity types, especially channels which are the trickiest part.

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  BRIDGE SERVER (Node.js)             │
│                                                      │
│  ┌──────────────┐          ┌──────────────────────┐  │
│  │ Baileys      │          │ Telegram Bot API     │  │
│  │ WA Client    │◄────────►│ (node-telegram-bot-  │  │
│  │              │          │  api / grammy)       │  │
│  └──────────────┘          └──────────────────────┘  │
│          │                          │                 │
│          └────────┐   ┌─────────────┘                │
│                   ▼   ▼                              │
│             ┌──────────────┐                         │
│             │  Route Map   │  (JSON / SQLite)        │
│             │  + Queue     │                         │
│             └──────────────┘                         │
└─────────────────────────────────────────────────────┘
```

---

## 2. Entity Types & What's Possible

| Entity | WhatsApp (Baileys) | Telegram (Bot API) | Bridgeable? |
|---|---|---|---|
| **DM** | ✅ Read & Send | ✅ Read & Send | ✅ Yes |
| **Group** | ✅ Read & Send | ✅ Bot must be member | ✅ Yes |
| **Channel (WA Newsletter)** | ⚠️ Read-only (follow) | ✅ Bot must be admin | ⚠️ WA→TG only (see note) |
| **Channel (TG Channel)** | — | ✅ Post if admin | ⚠️ TG→WA only possible via group |

> **Critical Note on WA Channels:** Baileys can **receive** messages from WhatsApp Channels you follow, but **posting to a WA Channel** requires the connected WA account to own/admin that channel. Posting as a subscriber is not possible — this is a WhatsApp limitation, not a Baileys one.

---

## 3. Route Map (Config File)

This is the core of the bridge — a JSON map that defines which WA entity links to which TG entity:

```json
{
  "routes": [
    {
      "id": "route_1",
      "label": "Legit Source Group",
      "whatsapp": {
        "type": "group",
        "jid": "1234567890-1234567890@g.us"
      },
      "telegram": {
        "type": "group",
        "chatId": "-1001234567890"
      },
      "direction": "both"
    },
    {
      "id": "route_2",
      "label": "WA Channel → TG Channel",
      "whatsapp": {
        "type": "newsletter",
        "jid": "123456789@newsletter"
      },
      "telegram": {
        "type": "channel",
        "chatId": "-1009876543210"
      },
      "direction": "wa_to_tg"
    },
    {
      "id": "route_3",
      "label": "TG Channel → WA Group",
      "whatsapp": {
        "type": "group",
        "jid": "9876543210-1234567890@g.us"
      },
      "telegram": {
        "type": "channel",
        "chatId": "-1001111111111"
      },
      "direction": "tg_to_wa"
    }
  ]
}
```

**Direction values:** `"both"` | `"wa_to_tg"` | `"tg_to_wa"`

---

## 4. Message Flow — WA → Telegram

```
Baileys fires messages.upsert
        │
        ▼
Is the message.key.remoteJid in any route? (wa side)
        │ YES
        ▼
Is direction "both" or "wa_to_tg"?
        │ YES
        ▼
Build Telegram payload:
  - Prefix sender name (from pushName or phone)
  - Attach media if present
        │
        ▼
Call Telegram sendMessage / sendPhoto / sendVideo / sendDocument
        │
        ▼
Store message ID mapping:
  { waMessageId → tgMessageId }   ← needed for reply threading
```

---

## 5. Message Flow — Telegram → WA

```
Telegram bot receives update
        │
        ▼
Is update.message.chat.id in any route? (tg side)
        │ YES
        ▼
Is direction "both" or "tg_to_wa"?
        │ YES
        ▼
Is WA target a group? → sock.sendMessage(groupJid, ...)
Is WA target a newsletter? → sock.sendMessage(newsletterJid, ...) [owner only]
        │
        ▼
Build WA payload (text, image, video, doc, audio)
        │
        ▼
Send with random delay (800ms–2500ms) to avoid WA ban
        │
        ▼
Store tgMessageId → waMessageId mapping
```

---

## 6. Media Handling (Both Directions)

```
Incoming media → download to /tmp/bridge/
                       │
         ┌─────────────┴──────────────┐
     WA→TG                         TG→WA
  Use Telegram                  Use Baileys
  sendPhoto / sendVideo /       sendMessage with
  sendAudio / sendDocument      { image/video/audio/document: { url } }
         │                              │
         └──────────── delete /tmp file after send ──────────┘
```

**Supported types:**
- `imageMessage` / `photo` → image
- `videoMessage` / `video` → video
- `audioMessage` / `voice` → audio/PTT
- `documentMessage` / `document` → document
- `stickerMessage` → convert to image (WebP → PNG using sharp)

---

## 7. Reply Threading

Store a bidirectional ID map in SQLite:

```sql
CREATE TABLE message_map (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  route_id TEXT,
  wa_message_id TEXT,
  tg_message_id TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

When a reply comes in:
- Check if `quoted message ID` exists in the map
- Use `reply_to_message_id` in Telegram or `quoted` in Baileys accordingly

---

## 8. Sender Labeling Format

Since WA and TG accounts differ, messages should be prefixed clearly:

**WA → TG:**
```
[WhatsApp] John Doe:
Hello everyone 👋
```

**TG → WA:**
```
[Telegram] @username:
Hello from Telegram!
```

This prevents confusion and makes the bridge transparent to both sides.

---

## 9. Startup Sequence

```
1. Load routes.json
2. Init Baileys (sock) — restore session from auth_info_multi
3. Init Telegram bot — set polling or webhook
4. For each route where WA type = "newsletter":
     → sock.subscribeNewsletterUpdates(jid)  [follow channel if not already]
5. Register Baileys event: messages.upsert → WA→TG handler
6. Register Telegram event: message → TG→WA handler
7. Bridge is live ✅
```

---

## 10. Error Handling Rules

| Scenario | Handling |
|---|---|
| WA send fails | Retry once after 3s, then log and skip |
| TG send fails | Retry once after 2s, log with route ID |
| Media download fails | Send text-only with `[media could not be forwarded]` |
| Baileys disconnects | Auto-reconnect with exponential backoff |
| TG bot kicked from group | Mark route as `inactive` in config, alert admin |
| WA banned/logged out | Halt bridge, notify via Telegram DM to admin |

---

## 11. File Structure

```
bridge/
├── index.js              ← entry point
├── routes.json           ← your entity map
├── config.js             ← tokens, API keys
├── wa/
│   ├── client.js         ← Baileys init
│   └── handler.js        ← WA → TG logic
├── tg/
│   ├── bot.js            ← Telegram bot init
│   └── handler.js        ← TG → WA logic
├── core/
│   ├── router.js         ← route lookup logic
│   ├── mediaHelper.js    ← download/convert/upload
│   └── db.js             ← SQLite message ID map
└── auth_info_multi/      ← Baileys session (gitignored)
```

---

## Summary of Limitations to Accept Upfront

1. **WA Channel posting** — only possible if your linked WA number **owns** the channel
2. **WA groups** — the bot number must be a **member** of the group
3. **TG channels** — the bot must be an **admin** with post permission
4. **WA ban risk** — forwarding high-volume TG → WA with no delay will get the number flagged. Always use random delays

---

Once you confirm this blueprint looks right, I'll write the full code for each module. Want me to adjust anything — especially around how channels are handled?
