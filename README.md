# TikTok LIVE Giveaway Picker

A browser-based giveaway picker for TikTok LIVE. It connects to a creator's LIVE comments, collects viewers who comment the configured entry keyword, and randomly selects winners. A separate browser-source overlay displays the winner animation and sound.

## Features

- Connect to a TikTok LIVE using its URL.
- Configure one or more entry keywords (comma-separated; default: `JOIN`).
- Collect unique participants by TikTok username.
- Draw one or more winners and keep previous winners in the list.
- Remove a previous winner to make that viewer eligible again.
- Copy a private overlay URL for OBS or another browser-source application.
- Separate browser sessions have separate in-memory giveaway state.

## Requirements

- Python 3.11 or newer is recommended.
- Internet connection.
- A TikTok LIVE that is accessible to the TikTokLive library.
- A modern browser. For streaming, use OBS or another app that supports browser sources.

## Run locally (Windows)

1. Install Python and make sure `python` and `pip` work in Command Prompt or PowerShell.
2. Download or clone this repository and open a terminal in the project folder.
3. Create a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, you can use Command Prompt instead:

   ```bat
   .venv\Scripts\activate.bat
   ```

4. Install the dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Copy `.env.example` to a new file named `.env`.
6. Generate a unique session secret:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```

   Paste the generated value into `.env` as `SESSION_SECRET`. Do not share or commit your `.env` file.
7. Start the application:

   ```bash
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```

8. Open http://127.0.0.1:8000 in your browser.

## Configure the giveaway

1. Paste the creator's TikTok LIVE URL in the connection field.
2. Enter the exact comment keyword viewers must use. Multiple keywords can be separated with commas.
3. Click **Connect to LIVE**.
4. Wait for the connection status to show **Connected**.
5. Viewers must comment one of the configured keywords. Each TikTok username is added only once.
6. Choose the number of winners and click **Draw Winner**.

The picker compares the entire trimmed comment with the configured keyword, without case sensitivity. For example, `JOIN` matches `join`, but not `JOIN PLEASE`.

## Use the overlay in OBS

1. Open the picker dashboard.
2. Find the **TikTok LIVE Overlay** section and copy the generated Browser Source URL.
3. In OBS, add a **Browser** source and paste the URL.
4. Set the source dimensions to suit your scene (for example, 800 × 600).
5. Keep the URL private. It contains a token that authorizes access to that session's overlay events. If it is exposed, reset/restart the session to generate a new token.

The overlay uses browser-generated audio. Make sure the Browser Source audio is enabled and that the source is not muted in OBS.

## Deploy on Render

Create a new **Web Service** connected to this repository.

- **Runtime:** Python
- **Build command:** `pip install -r requirements.txt`
- **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

Add these environment variables in the Render service settings:

| Variable | Value |
| --- | --- |
| `SESSION_SECRET` | A newly generated, private random value |
| `COOKIE_SECURE` | `true` |

Do not upload your local `.env` file to GitHub or enter another person's session secret.

## Important limitations

- Giveaway sessions, participants, winners, and overlay events are stored in application memory. They are temporary and are lost when the server process restarts or the service redeploys.
- Run a single application worker/instance. Multiple workers or instances do not share the in-memory session data.
- This project relies on the third-party TikTokLive Python library. TikTok may change its services or access behavior, which can affect connectivity. Compatibility is not guaranteed.
- Do not use the tool to mislead viewers or misrepresent how winners are selected. Follow applicable platform rules and local laws.

## Project structure

```text
app/
  main.py
  static/
    index.html
    overlay.html
requirements.txt
.env.example
.gitignore
test_tiktok.py
```

## Security notes

- Keep `.env` private. Never publish `SESSION_SECRET`, deployment credentials, or a private overlay URL.
- Use a different random `SESSION_SECRET` for every deployment.
- Use HTTPS in production and set `COOKIE_SECURE=true`.
- The test script `test_tiktok.py` is a standalone connectivity check; it is not required to run the web application.

## Third-party software

This project depends on FastAPI, Uvicorn, TikTokLive, itsdangerous, and python-dotenv. Their respective licenses and terms apply to those components. Review their current license terms before redistributing the dependencies as part of a commercial package.

## Disclaimer

This is an independent community-made tool and is not affiliated with, endorsed by, or sponsored by TikTok. TikTok and related marks belong to their respective owners.
