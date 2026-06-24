# py-req-flask

`requirements.txt` containing **flask** → framework sniff should detect Flask.

## Expected on deploy
**Language=Python, Framework=Flask, resource = dz-starter** (Flask gets the
lighter recommendation). Served via the committed `Procfile` (gunicorn). Should
build and serve.

## Run
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python app.py    # or: gunicorn app:app
```
