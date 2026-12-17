Nice Kahoot Bot flooder

## Setup

1. Run `bash scripts/setup.sh` on a Debian/Ubuntu system. It installs the
   dependencies, stores `TELEGRAM_TOKEN` in `.env`, and can start the bot as a
   systemd service or in a `screen` session.
2. Optional environment variables:
   - `AUTH_PIN` — dashboard PIN (default: `2602`).
3. To run manually:
   ```bash
   source .venv/bin/activate
   python cloud_bot.py
   ```

The bot reads `.env` automatically with `python-dotenv`.
