# Quantum Mus V2.2 – Copilot Instructions

## Project Overview
Quantum Mus is a 4-player card game that blends the rules of the traditional Spanish card game "Mus" with quantum physics concepts (superposition, entanglement, Dirac notation). The project consists of a vanilla JavaScript/HTML/CSS frontend and a Python (Flask + SocketIO) backend.

## Repository Structure
- **frontend/** – HTML5, CSS3, vanilla JavaScript. Entry point: `frontend/index.html`.
- **backend/** – Python Flask server with SocketIO for real-time play. Entry point: `backend/server.py`.
- **backend/Logica_cuantica/** – Quantum game logic (cards, deck, players, tunnel effect).

## Tech Stack
- **Frontend**: HTML5, CSS3, JavaScript (no framework).
- **Backend**: Python 3, Flask, Flask-SocketIO, Flask-SQLAlchemy, eventlet.
- **Quantum libraries**: NumPy, Qiskit, Qiskit-Aer.

## How to Run

### Frontend only
```bash
cd frontend
python -m http.server 8000
```

### Backend
```bash
cd backend
pip install -r requirements.txt
python server.py
```

### Production
```bash
cd backend
gunicorn --worker-class eventlet -w 1 -b 0.0.0.0:$PORT server:app
```

## Code Conventions
- Frontend code is in Spanish (variable names, comments).
- Backend code mixes Spanish and English.
- CSS uses custom properties with a teal/violet/coral/gold palette.
- Game state is managed via SocketIO events between frontend and backend.

## Testing
- Backend tests are located in `backend/test_*.py` files.
- Run tests with: `cd backend && python -m pytest`
