# Face Attendance System (College-ready)

An end-to-end face-recognition–based attendance system for colleges. It includes:
- Web UI (Flask) for **enrollment** and **attendance**
- On-device face recognition via `face_recognition` (dlib)
- SQLite database
- CSV export
- Works **offline** once installed

> Tested on Python 3.9–3.11 on Windows/Linux. macOS works but `dlib` install can be trickier.

## Features
- Enroll students from the browser with webcam (multiple samples → robust encoding)
- One-click "Mark Attendance" page (webcam + instant match)
- Auto-creates daily attendance records with timestamps
- CSV export with filters (date/class/subject)
- Basic role-based nav (Admin vs. Operator toggle in UI only for demo)
- Privacy-friendly: data stays on your machine

## Quick Start

### 1) Create and activate a virtual environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate
```

### 2) Install dependencies
> If `dlib`/`face_recognition` fails on Windows, install from prebuilt wheels or use WSL.
```bash
pip install -r requirements.txt
```

### 3) Run the server
```bash
python app/app.py
```
Open: http://127.0.0.1:5000

### 4) Enroll a few students
- Go to **Enroll** → capture 5–10 samples per student.
- Provide **Name**, **Roll No.**, **Class/Section**.

### 5) Mark attendance
- Open **Attendance** → press **Start Camera** and **Mark** for each student.

### 6) Export CSV
- Go to **Reports** page → filter (optional) → Export.

---

## Project Structure
```
face_attendance/
├─ app/
│  ├─ app.py                # Flask server (routes + API)
│  ├─ db.py                 # SQLite helpers
│  ├─ face_engine.py        # Face encoding/matching logic
│  ├─ templates/
│  │  ├─ base.html
│  │  ├─ index.html
│  │  ├─ enroll.html
│  │  ├─ attendance.html
│  │  └─ reports.html
│  └─ static/
│     ├─ css/styles.css
│     └─ js/webcam.js
├─ data/
│  └─ database.sqlite       # auto-created on first run
├─ exports/                 # CSV exports
├─ scripts/
│  ├─ import_from_csv.py    # optional bulk import of student roster
│  └─ rebuild_encodings.py  # recompute encodings if needed
├─ tests/                   # simple smoke tests
├─ requirements.txt
└─ README.md
```

## Dependencies
- Flask
- opencv-python
- numpy
- pandas
- face-recognition

## Notes
- Lighting matters: use consistent lighting for enrollment + attendance.
- Camera quality: 720p recommended.
- Use **subject** and **class** fields when exporting for lecture-wise reports.
- This demo keeps things simple. Add auth/roles and HTTPS before production.

## License
MIT


## v2 additions (quick list)
- Admin login (default admin/admin)
- Settings (tolerance) page for admin
- Multi-camera selection and device ID input
- Timetable + subject dropdown
- Simple liveness: frontend captures two frames and backend checks presence

Change default credentials and `app.secret_key` before production.


## v3 additions
- Strong secret key stored in data/secret.key (auto-generated)
- Challenge-response liveness mode 'turn' (frontend can request challenge=turn)
- Auto-scan group photo endpoint /api/auto_scan + frontend auto-scan toggle with client-side duplicate suppression
- Bulk import script: scripts/bulk_import_images.py (build encodings from folder of images named by roll)

Security note: change default admin password and secret.key before production. For serious deployments, use HTTPS, Flask-Login/Flask-Security and a proper user management flow.


## v4 additions
- Flask-Login integration for better auth handling.
- Change Password UI (logged-in users can change their password).
- Blink detection helpers added (requires `dlib` and the `shape_predictor_68_face_landmarks.dat` file).

### Blink detection setup
1. Download `shape_predictor_68_face_landmarks.dat` and place it in the `data/` folder of the project.
2. Install `dlib` (prefer wheel on Windows) and `numpy`.
3. The blink helper function `detect_blinks_bounding` is available in `app/face_engine.py` — the attendance page can be extended to call it for liveness.

Security reminder: change the default admin password and keep `data/secret.key` safe.
