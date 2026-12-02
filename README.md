# assmus

An experimental repository that combines a small Three.js "exercise simulation" scene with two Flask stubs. It is an early-stage prototype, not a finished application.

## Features

- `src/index.html`: a Three.js (r128, loaded from a CDN) scene with a floor and two boxes (red and blue). Press `ArrowLeft` to make the left box jump and `ArrowRight` to make the right box jump.
- `app.py`: a Flask app with a `/` route that renders `index.html` and a placeholder `POST /api/update_scene` endpoint that currently returns a fixed success message.
- `server/server.py`: a Flask app with a `POST /predict` endpoint that takes JSON `{"text": "..."}` and returns `{"sentiment": ...}` from a model loaded with `joblib` from `sentiment_analysis_model.joblib`.

## Tech stack

- JavaScript, HTML, [Three.js](https://threejs.org/)
- Python, [Flask](https://flask.palletsprojects.com/), joblib (the sentiment model is presumably scikit-learn based)

## Project structure

```
.
├── app.py              # Flask app serving the page and a stub API
├── package.json        # npm dependency: three
├── server/
│   └── server.py       # Flask sentiment prediction endpoint
└── src/
    ├── index.html      # Three.js scene
    └── main.js         # empty
```

## Installation

```bash
git clone https://github.com/JeerasakAnanta/assmus.git
cd assmus
npm install
pip install flask joblib scikit-learn
```

## Usage

Open the scene directly: open `src/index.html` in a browser (internet access is needed for the Three.js CDN script).

Run the sentiment API:

```bash
cd server
python server.py
```

Then send a request:

```bash
curl -X POST http://127.0.0.1:5000/predict -H "Content-Type: application/json" -d '{"text": "I love this"}'
```

## Known gaps

- TODO: `sentiment_analysis_model.joblib` is not included in the repository, so `server/server.py` will fail to start until a trained model is placed next to it.
- TODO: `app.py` calls `render_template('index.html')`, but there is no `templates/` directory, so the `/` route will fail until the page is moved or the template folder is configured.
- There is no `requirements.txt`; the Python packages listed above are inferred from the imports.
