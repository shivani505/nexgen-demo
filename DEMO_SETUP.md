# NexGen DEMO copy (separate from your original project)

1. Copy your original `.env` into this folder.
2. In `.env`, change ONLY the database name so the original data is not touched:
   `DATABASE_URL=postgresql://postgres:<password>@localhost:5432/lms_demo`
3. Create the empty database once (pgAdmin, or: `psql -U postgres -c "CREATE DATABASE lms_demo"`).
4. Run: `python -m venv .venv`, `.venv\Scripts\Activate.ps1`, `pip install -r requirements.txt`
5. Start live server: `cd livekit` then `.\livekit-server.exe --config livekit-dev.yaml`
6. Start app (new terminal): `python app.py`  ->  http://localhost:5000
(Stop the original project first if it is running, both use port 5000.)
