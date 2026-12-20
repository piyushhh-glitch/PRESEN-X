# PRESEN-X

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![librosa](https://img.shields.io/badge/librosa-Audio%20AI-6A1B9A)](https://librosa.org/)

PRESEN-X is an AI-powered attendance system for classrooms. It combines face recognition and voice biometrics with a teacher/student portal so attendance can be captured, reviewed, and stored with minimal manual work.

**Live application:** [presenx.streamlit.app](https://presenx-landing.vercel.app/)

**Landing page:** [PRESEN-X Frontend](https://github.com/piyushhh-glitch/PRESEN-X-Frontend)

## Features

- Teacher registration and password-based login
- Student registration and face-based login
- Optional voice enrollment for students
- Face-recognition attendance from camera snapshots or uploaded classroom photos
- Voice-recognition attendance from classroom audio
- Subject and section management for teachers
- Student enrollment through a shareable subject code or QR code
- Student attendance dashboard
- Teacher attendance history and session summaries
- Supabase/PostgreSQL persistence
- Separate Flask landing page for product presentation

## Screenshots

### Landing page

![PRESEN-X landing page](image.png)

### Teacher dashboard

![Teacher dashboard](image-1.png)

### Face-recognition attendance

![Face-recognition attendance](image-2.png)

### Voice attendance

![Voice attendance](image-3.png)

### Attendance records

![Attendance records](image-4.png)

### Student dashboard

![Student dashboard](image-5.png)

## How it works

1. A teacher creates an account and signs in to the teacher portal.
2. The teacher creates a subject and shares its join code or QR code.
3. A student joins the subject, registers a face, and may optionally register a voice sample.
4. The teacher captures classroom photos or records classroom audio.
5. PRESEN-X identifies enrolled students and generates a present/absent review table.
6. The teacher confirms the results and saves the attendance session.

## Technology stack

| Layer | Technology |
|---|---|
| Main application | Python, Streamlit |
| Face recognition | dlib, `face_recognition_models`, NumPy, scikit-learn SVM |
| Voice recognition | Resemblyzer, librosa |
| Database | Supabase / PostgreSQL |
| Authentication | bcrypt for teacher passwords |
| QR codes | Segno |
| Landing page | Flask, HTML, CSS, JavaScript |

## Project structure

```text
PRESEN-X/
├── app.py                         # Streamlit entry point
├── requirements.txt               # Python dependencies
├── database/
│   └── schema.sql                 # Supabase database schema
├── src/
│   ├── components/                # Dialogs, cards, headers, and UI components
│   ├── database/                  # Supabase client and data-access functions
│   ├── pipelines/                 # Face and voice recognition pipelines
│   ├── screens/                   # Home, student, and teacher screens
│   └── ui/                        # Shared Streamlit styling
└── .streamlit/
    └── secrets.toml               # Local Supabase credentials; do not commit
```

The landing page is maintained separately in [`PRESEN-X-Frontend`](https://github.com/piyushhh-glitch/PRESEN-X-Frontend).

## Database model

The Supabase schema contains five core tables:

- `teachers` — teacher accounts and bcrypt password hashes
- `students` — student names and biometric embeddings
- `subjects` — subject metadata owned by teachers
- `subject_students` — student-to-subject enrollment relationships
- `attendance` — timestamped attendance results for each subject and student
