
# Gold (XAU/USD) Signal Bot - GitHub Ready (Render + UptimeMonitor)

This package is ready to upload to GitHub and deploy to Render for free hosting. It includes a small Flask web endpoint so you can use UptimeRobot (or similar) to ping the service and keep it awake.

## Files
- `main.py` - main application (bot loop + Flask keep-alive endpoint). BOT_TOKEN and CHAT_ID are pre-filled.
- `requirements.txt` - Python dependencies.
- `Procfile` - for Render to run the web process.
- `README.md` - this file.

## Deploy steps (quick)
1. Create a GitHub repo (public) named e.g., `gold-usd-signal-bot`.
2. Upload all files from this package to the repo and commit.
3. On Render.com, create a **New Web Service** and connect your GitHub repo.
   - Branch: `main`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python main.py`
4. After deploy, open the service URL (e.g., `https://your-service.onrender.com/`) — it should return `{"status":"ok"...}`.

## Keep it awake (UptimeRobot)
- Sign up at https://uptimerobot.com (free).
- Create a new HTTP(s) monitor that pings your Render service root URL every 5 minutes.
- This keeps the Render free instance awake so your bot runs continuously.

## Security note
- The token and chat id are embedded for convenience. **Keep this GitHub repo private** if you don't want the token public. Render requires public repos on free plan, so consider rotating the token after deployment or switching to environment variables.

