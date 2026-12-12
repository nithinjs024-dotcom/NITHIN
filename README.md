# BriefReady — Combined Welcome + 3D Dashboard

The project opens with one cinematic Earth welcome screen. Selecting **Enter BriefReady** (or **Skip welcome**) fades it away to reveal the original BriefReady dashboard on the same page. The dashboard retains its animated 3D ambient background, and the original FastAPI analysis endpoints and engine are included unchanged.

## Run on Windows

Open a terminal in the folder containing `requirements.txt`, then run:

```powershell
py -m pip install -r requirements.txt
py -m uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000. Do not use VS Code Live Server for the application; use the Python server above.

The welcome background video is loaded from an external URL and requires internet access.
