# OB56 AFRIN GLORY BOT

## Setup
1. Use Python 3.10 or newer.
2. Create and activate a virtual environment.
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. A `.env` file is included. Both Owner and Admin passwords are set to `afrinapu` as requested. Change them before exposing this panel to the public internet; this is a weak, shared password.
5. Start with `python app.py`. The web interface listens on the configured `PORT` (default 20000).

## Important
- Use only accounts and services you are authorized to access. Game-server compatibility is not guaranteed; the protocol and server endpoints may change independently of this project.
- Do not expose the service publicly without HTTPS, strong secrets, backups, and a firewall. Set `COOKIE_SECURE=1` behind HTTPS.
- Existing SHA-256 password records are upgraded to PBKDF2 after a successful login.
- The server keeps sessions in memory; restarting the process invalidates existing sessions.
- This package has not been validated against the live game service.
