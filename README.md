# ChatMBR

A tiny AI chat service for livestream bots, powered by [Groq](https://groq.com). It answers one question at a time in a short, chat-friendly message.

It powers `!ai` / `!chatmbr` in the [YouTube Livestream Chatbot](https://github.com/ThemeMasterOS/YouTube_Livestream_Chatbot).

**Want it for your own bot? Read [SETUP_CHATMBR.md](SETUP_CHATMBR.md).** You run your own copy with your own Groq API key (Vercel or any Node.js host).

## How it works

`GET /api/chat` with these query parameters:

| Parameter | Meaning |
|---|---|
| `query` | The viewer's question |
| `user` | The viewer's display name |
| `platform` | e.g. `YouTube` |
| `limit` | Maximum reply length |
| `title` | Optional: the stream title, for context |
| `personality` | Optional: `friendly` (default), `energetic`, `professional` or `funny` |

It always answers with HTTP 200 and plain text, because chat bots only relay successful responses.

## Files

| File | Purpose |
|---|---|
| `api/chat.js` | The handler (used by Vercel, and by `server.js`) |
| `server.js` | Standalone Node.js server (`/api/chat`, `/health`) |
| `sillydev.conf` | Settings for SillyDev hosting |
| `SETUP_CHATMBR.md` | Setup guide |

## License

[MIT](LICENSE)
