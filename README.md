# 🎙️ Gemora-Your Personal AI Assistant

Real-time AI voice assistant with weather, web search, and email capabilities.

## Features

- 🗣️ Voice conversations with Google Realtime API
- 🌤️ Weather updates
- 🔍 Web search (DuckDuckGo)
- 📧 Email sending (Gmail)
- 🎧 Noise cancellation

## Quick Start

1. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

2. **Setup environment**

   ```bash
   cp .env.example .env
   # Add your API keys to .env
   ```

3. **Run**
   ```bash
   python main.py
   ```

## Environment Variables

```env
# Google API
GOOGLE_API_KEY=your_google_api_key

# Gmail
GMAIL_USER=your_email@gmail.com
GMAIL_APP_PASSWORD=your_16_char_app_password

# LiveKit
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
```
