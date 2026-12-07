# Set up your own ChatMBR

ChatMBR is the small web service behind the `!ai` / `!chatmbr` commands of the
[YouTube Livestream Chatbot](https://github.com/ThemeMasterOS/YouTube_Livestream_Chatbot).
It sends the viewer's question to an AI model on [Groq](https://groq.com) and returns a short reply.

You run **your own copy** with **your own Groq API key**, so the usage limits are yours.

## What you need

- A free [Groq](https://console.groq.com) account and an **API key** (Console → API Keys).
  Groq's limits and prices can change, so check [Groq's own pages](https://console.groq.com/docs/rate-limits) for the current numbers.
- A place to run ChatMBR. Pick **one**:
  - **Option A: Vercel** (recommended): always on, nothing to keep running on your computer.
  - **Option B: A Node.js host** (SillyDev, a VPS, or the same computer as your bot).

> **Important:** the address you give the bot must be reachable from **wherever the bot runs**, not just from your own browser.

---

## Option A: Vercel (recommended)

1. Click **Fork** on this repo (top right) so you have your own copy on GitHub.
2. Sign in to [vercel.com](https://vercel.com) and choose **Add New → Project**, then import your fork.
3. Before deploying, open **Environment Variables** and add:

   | Name | Value |
   |---|---|
   | `GROQ_API_KEY` | your Groq API key (**required**) |
   | `DEFAULT_CHAR_LIMIT` | optional, maximum reply length (default `300`; the bot asks for 200 on YouTube) |

4. Click **Deploy**. When it finishes, Vercel shows your address, e.g. `https://your-project.vercel.app`.
5. Test it in your browser (replace the address):

   ```
   https://your-project.vercel.app/api/chat?query=hello&user=Test&platform=YouTube
   ```

   You should see a short friendly reply as plain text.

Your bot address is: `https://your-project.vercel.app/api/chat`

> Changed a variable later? Redeploy so Vercel uses the new value.

---

## Option B: Node.js host (standalone)

`server.js` runs ChatMBR as an always-on server. It has no dependencies.

1. Use **Node.js 22 or newer** (the code uses modern JavaScript modules; older versions may not run it).
2. Upload this repo's files to your host (at least `server.js` and the `api` folder).
3. Set your key as `GROQ_API_KEY`:
   - on a hosting panel, put it in the panel's environment/startup variables (never in a file in a public repo), or
   - in a `.env` file next to `server.js` containing `GROQ_API_KEY=your_key_here`.
4. Optional: `SERVER_PORT` (or `PORT`) sets the port (default `3000`), and `DEFAULT_CHAR_LIMIT` sets the maximum reply length.
5. Start it with `node server.js`. On SillyDev, `sillydev.conf` already sets the main file to `server.js`.
6. Test it (replace host and port):

   ```
   http://YOUR-HOST:PORT/health          → OK
   http://YOUR-HOST:PORT/api/chat?query=hello&user=Test&platform=YouTube
   ```

Your bot address is: `http://YOUR-HOST:PORT/api/chat`

If the bot and ChatMBR run on the **same computer**, `http://localhost:3000/api/chat` works. Don't host ChatMBR on a home PC while the bot runs somewhere else: it stops working whenever the PC sleeps or its address changes.

---

## Connect it to your bot

Add this line to the `.env` file next to the bot's `bot.py` (copy `.env.example` if you don't have one):

```
CHATMBR_API_URL=https://your-project.vercel.app/api/chat
```

The address must start with `http://` or `https://` and end with `/api/chat`. Restart the bot, then type `!ai hello` in your stream chat.

Optional: `CHATMBR_PERSONALITY=friendly` in the bot's `.env` (also `energetic`, `professional` or `funny`).

---

## Troubleshooting

| What you see in chat | What it means |
|---|---|
| "The owner of this bot hasn't set up ChatMBR yet." | `CHATMBR_API_URL` is empty or doesn't start with `http://` / `https://`. Fix `.env` and restart the bot. |
| "Unable to reach ChatMBR right now." | The bot couldn't reach your address (wrong URL, the server is down, or no answer within 12 seconds). Open the address in a browser to check. |
| "ChatMBR is currently offline due to high traffic!..." | Groq or ChatMBR had a temporary problem. Try again in a bit. |
| "ChatMBR has temporarily reached its API token quota limit!..." | Your Groq limit was hit. Wait a little, or check your Groq usage page. |
| "ChatMBR is having a brief auth hiccup..." | Check that `GROQ_API_KEY` is set correctly and still valid. |
| "ChatMBR is still answering your last question..." | Normal: that viewer asked again before the first answer finished. |

## Keep it safe

- **Never** put your Groq key in a file you commit to GitHub. Use the host's environment variables.
- Anyone who learns your ChatMBR address can use it and use up **your** Groq limit, so don't share it publicly.
- Use a **private** repo for any `.env` backup.

ChatMBR is MIT licensed: use it, change it, and share it.
