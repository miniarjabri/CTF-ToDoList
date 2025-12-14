Category/Title: WEB/TODO-List
Port: 3123
Points: 100

Short description:
A vulnerable TODO list web app demonstrating chained CSRF -> Stored XSS leading to flag exfiltration via an admin-support portal.

Run (local testing):
- Start the support portal: `python solution/support_portal.py` (listens on port 3124)
- From the package root: `docker-compose -f docker-compose.local.yml up --build`

Included files:
- `challenge/` : Flask app, keys, templates, static
- `solution/` : exploit scripts and PoC payload
- `docker-compose.local.yml` : local compose for testing
- `challenge.yml` : CTF metadata (flag, author, points)
