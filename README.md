# Cognitive Attendance System

Attendance that checks understanding, not just presence. The teacher starts a session on a topic, each student answers a short question about it, and the answer is scored. Students whose answers show engagement are marked present.

## How scoring works

Each answer goes through `hybrid_engine.py`, which combines two scores:

- **ML score:** a TF-IDF and logistic regression model trained on `dataset/responses.csv` (up to 70 points).
- **Rule score:** keyword and length checks in `symbolic_engine.py`, such as rewarding a key concept or a reason and penalising "not sure" or very short answers.

A score of 75 or more is "Engaged" and 50 or more is "Partially Engaged". Both count as present. The thresholds are in `config.py`.

## Setup

```bash
pip install -r requirements.txt
python train_model.py        # trains the model and saves it to model/
```

## Run

Start the two apps in separate terminals:

```bash
streamlit run teacher_app.py                       # teacher dashboard
streamlit run student_app.py --server.port 8502    # student answer page
```

Log in to the teacher app with one of the demo accounts in `config.py` (for example `DEMO` / `demo123`), create a session and share its code with students. The live view refreshes every 5 seconds.

`python simulate_classroom.py` runs a quick classroom simulation in the terminal.

## Project layout

| Path | What it does |
| --- | --- |
| `teacher_app.py`, `student_app.py` | Streamlit apps for teachers and students |
| `services/` | Session and scoring logic used by both apps |
| `hybrid_engine.py`, `symbolic_engine.py` | Answer scoring |
| `database.py` | SQLite storage (`attendance.db`) |
| `config.py` | Paths, thresholds, demo accounts and the question bank |
| `train_model.py`, `dataset/` | Model training and its data |
