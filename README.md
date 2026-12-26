# Campus Match Bot

## Deploying alongside another service on a Linux VPS

The bot can run as a separate process on the same server. In polling mode it
also starts a small health-check HTTP server on port `10001` by default. Set
`PORT` in this project's `.env` to another unused port if needed; the listener
binds to `0.0.0.0` and serves `/health`. Render's injected `PORT` continues to
be used in webhook mode.

1. Give this deployment its own `.env` containing `BOT_TOKEN`,
   `DATABASE_URL`, and (if `10001` is already in use) `PORT=10002`.
2. Install `requirements.txt` in this project's own virtual environment.
3. Run `python main.py` from this project directory. For unattended operation,
   run it as its own `systemd` service with this directory as its working
   directory, separate from the existing service.
4. If the health endpoint needs to be reachable remotely, allow the chosen
   port through the VPS firewall. Telegram polling itself does not require an
   inbound port.

Use a **different Telegram bot token** from any other running instance. In
polling mode this application removes the webhook for its token; two instances
using the same token cannot safely run independently. Use a separate database
as well if their data must remain isolated. A separate port prevents listener
conflicts, but does not isolate shared CPU, memory, or disk usage.
