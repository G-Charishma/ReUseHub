# ReUseHub – Campus Reuse & Exchange Platform

ReUseHub is a responsive campus marketplace built with Flask, SQLite, Jinja2, Bootstrap 5, and vanilla JavaScript. Students can list useful items for sale, donation, or exchange; request items; save favorites; and track completed handoffs and their community's reuse activity.

## Features

- Student registration and login with Werkzeug password hashing and Flask sessions.
- SQLite persistence with foreign keys, constraints, indexes, and idempotent sample data.
- Item browsing with search, category/condition/type filters, price sorting, and simple keyword-based matching suggestions.
- Listing creation, editing, image uploads, owner-only listing management, wishlist, recently viewed tracking, and report submissions.
- Request lifecycle with seller acceptance/rejection, item reservation, duplicate active-request prevention, notifications, and completed handoff records.
- Accepted sale requests show a UPI payment QR; buyers also get a one-time handoff QR that sellers scan to confirm completion.
- Admin-only dashboard for users, listings, reports, transactions, and overall statistics.
- Reuse impact dashboard with database-backed counts and category/monthly charts. Environmental outcomes are identified as estimates.
- CSRF protection for forms, upload type/size restrictions, parameterized SQL, and ownership/role checks.

## Requirements

- Windows 10/11
- Python 3.10 or newer
- Internet access for the Bootstrap, Bootstrap Icons, Google Fonts, and Chart.js CDN assets (the application and database run locally).

## Run on Windows

Open PowerShell in this project folder and run:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

If PowerShell blocks activation, allow it for the current terminal only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Open <http://127.0.0.1:5000> in a browser. The SQLite database (`reusehub.db`) and uploaded item photos (`uploads\`) are created automatically. Stop the local server with **Ctrl+C**.

## Demo administrator

- **Email:** `admin@reusehub.local`
- **Password:** `ChangeMe123!`
- Admin sign-in: <http://127.0.0.1:5000/admin/login>

The demo account is created automatically on first startup and the password is stored as a Werkzeug hash. **Change the demo password and set a unique `REUSEHUB_SECRET_KEY` before using this application outside a local demonstration.** The application uses a development fallback secret only to make a fresh local demo easy to run. To generate a key in PowerShell, run:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
$env:REUSEHUB_SECRET_KEY = "paste-the-generated-value-here"
```

Set the environment variable before launching `python app.py`. The admin login page accepts only users whose database role is `admin`; ordinary student accounts are denied access.

## QR payments and handoffs

Sellers add or update their UPI ID from **Profile**. After accepting a sale request, the buyer sees a QR with the seller, amount, and INR currency encoded for their UPI app. The payment happens outside ReUseHub: the seller must verify receipt in their UPI app and confirm it on the handoff page. ReUseHub does not initiate, process, or independently verify payments.

For any accepted request, the buyer can show their handoff QR and the seller scans it with a phone camera. The seller must be signed in to confirm the handoff; the QR cannot complete a request by itself. To use QR scans across devices, set `REUSEHUB_PUBLIC_URL` to the app's HTTPS URL reachable by both users before starting the server. Without it, QR links use the host from the current request, which is suitable only when that host is reachable by the scanning device.

## Database and sample items

`schema.sql` defines users, items, requests, notifications, wishlist entries, reports, transactions, and recently viewed items. `database.py` runs the schema and upgrades existing databases with the UPI, handoff-token, and payment-status fields on startup. It inserts the demonstration administrator and sample listings only when needed. Sample listings are inserted only when the item table is empty, so restarting the app does not duplicate them. Delete `reusehub.db` only if you intentionally want to reset the local demo data.

## Notes

- Sale prices use Indian rupees (₹); donation and exchange listings do not have a cash price.
- Contact details are shown only on the student's listing form and can be entered as a preferred contact method. Coordinate item handoffs safely in public campus locations.
- Uploaded photos are stored locally under `uploads\`; accepted extensions are PNG, JPG/JPEG, GIF, and WEBP, with a 5 MB request limit.
- Chart.js and Bootstrap are loaded from public CDNs. No paid API or external AI service is used.
- For a production deployment, use HTTPS, a managed secret, a production WSGI server, stronger account recovery and email verification, and review the data retention/privacy requirements for your campus.
- 
- # ReUseHub – Campus Reuse & Exchange Platform

🚀 **Live Demo:** https://reusehub-gvqi.onrender.com

ReUseHub is a campus marketplace that helps students sell, donate, exchange, and reuse useful items.

## Features
- Student Registration and Login
- Buy, Sell, Donate and Exchange Items
- Search and Filter Items
- Wishlist
- Item Request Management
- QR-based Payment and Handoff
- Admin Dashboard
- Reuse Impact Dashboard

## Technologies Used
- Python Flask
- SQLite
- HTML5, CSS3
- Bootstrap 5
- JavaScript
- Jinja2

## Live Website
👉 https://reusehub-gvqi.onrender.com
