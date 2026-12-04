<div align="center">

# 🎥 Video Downloader Bot

**A Telegram bot that fetches videos from social media by link**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Node.js](https://img.shields.io/badge/Node.js-16%2B-339933?logo=nodedotjs&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![RapidAPI](https://img.shields.io/badge/API-RapidAPI-0055DA)

</div>

---

## 🚧 Project status

| Part | File | Status |
|---|---|---|
| Download module (platform routing, API calls, file saving) | `downloaders.js` | ✅ Written |
| Configuration via environment variables | `config.js` | ✅ Done |
| Deployment configs (Railway, Render, Procfile) | `railway.json`, `render.yaml`, `Procfile` | ✅ Ready |
| Telegram bot logic (commands, link handling, sending videos) | `bot.js` | ⏳ Not implemented yet — currently only a placeholder |

So the download module can be used on its own today. The Telegram side is the next step.

## 🌐 Supported platforms

| Platform | Method |
|---|---|
| Instagram (posts, reels) | RapidAPI — Instagram Downloader |
| TeraBox | RapidAPI — TeraBox direct link generator |
| TikTok (no watermark) | RapidAPI — TikTok Video No Watermark |
| Facebook (videos, reels) | RapidAPI — Facebook Reel and Video Downloader |
| Twitter / X | RapidAPI — Twitter Downloader |
| YouTube | RapidAPI — YouTube MP3 (audio only) |
| Anything else | RapidAPI — Social Media Video Downloader (generic fallback) |

## ⚙️ How it works

```
link ──► downloadVideo(url, platform)
            │
            ├─ Instagram ─► Instagram API ─┐
            ├─ TikTok ────► TikTok API ────┤
            ├─ ...                         ├─► { success, videoUrl, title }
            └─ other ─────► generic API ───┘
                                                    │
                                  downloadFile(videoUrl) ──► ./downloads/
```

Every downloader returns the same shape — `{ success, videoUrl, title }` on success or `{ success: false, error }` on failure — so the bot layer does not need to know which platform it is dealing with.

## 🚀 Setup

**Requirements:** Node.js 16+, a bot token from [@BotFather](https://t.me/botfather), a [RapidAPI](https://rapidapi.com/) key subscribed to the APIs listed above.

```bash
git clone https://github.com/abdrkhmnv/yangi-video-downloader-bot.git
cd yangi-video-downloader-bot
npm install
cp .env.example .env   # then fill in the values
```

`.env`:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
RAPIDAPI_KEY=your_rapidapi_key_here
```

> Keys are read only from environment variables — never put a real token in `config.js` or commit `.env` (it is already in `.gitignore`).

## 🧩 Using the download module

```js
const { downloadVideo, downloadFile } = require('./downloaders');

const result = await downloadVideo('https://www.tiktok.com/@user/video/123', 'TikTok');
if (result.success) {
  const filePath = await downloadFile(result.videoUrl, 'video.mp4');
  console.log('Saved to', filePath);
} else {
  console.error(result.error);
}
```

## 📁 Project structure

```
├── bot.js             # Telegram bot entry point (placeholder for now)
├── downloaders.js     # Per-platform download logic
├── config.js          # Settings read from environment variables
├── .env.example       # Environment variable template
├── Procfile           # Worker process for Railway/Heroku
├── railway.json       # Railway deploy config
└── render.yaml        # Render deploy config
```

## 🗺 Roadmap

- [ ] Telegram bot in `bot.js`: `/start`, `/help`, link detection, sending the video back
- [ ] Automatic platform detection from the URL
- [ ] Respect Telegram's 50 MB bot upload limit (send a link instead of a file when larger)
- [ ] Clean up `downloads/` after sending

## ⚠️ Limitations and disclaimer

- Telegram bots can send files only up to **50 MB**.
- Free RapidAPI plans have request limits.
- Downloading content may violate the terms of service of these platforms. Only download content you own or have permission to use.

## 🙏 Credits

Based on the Omni-Saver idea. Uses [axios](https://github.com/axios/axios) and RapidAPI services.

---

<div align="center">

Made by <a href="https://github.com/abdrkhmnv">@abdrkhmnv</a>

</div>
