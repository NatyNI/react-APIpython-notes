# 📝 Notes Manager: React + Python API

A full-stack notes app: a **React** frontend talking to a **Python (Flask) REST API** backed by **MySQL**. Notes can be listed, edited in a modal and deleted.

![Notes Manager](docs/screenshot.png)

<sub>Screenshot uses sample notes.</sub>

## Features

- 📋 List all notes from MySQL
- ✏️ Edit a note's title and text in a modal (`react-modal`)
- 🗑️ Delete notes
- 🔌 REST API with CORS, configured through environment variables

## Tech stack

`React 19` · `Vite` · `Axios` · `Python` · `Flask` · `flask-cors` · `MySQL` · `python-dotenv`

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/get` | Return all notes |
| `PUT` | `/put` | Update a note: `{ "nr", "title", "note" }` |
| `DELETE` | `/delete/<nr>` | Delete a note by number |

## Project structure

```
application/
├── python/
│   ├── pythonserver.py   # Flask API (port 5001)
│   └── .env.example      # DB credentials template
└── react/
    └── src/
        ├── App.jsx        # loads notes from the API
        └── Notes/         # table + edit modal
```

## Run locally

**1. Database**

```sql
CREATE DATABASE notes_db;
USE notes_db;
CREATE TABLE notes (
  Nr INT AUTO_INCREMENT PRIMARY KEY,
  Title VARCHAR(255),
  Note TEXT
);
```

**2. API**

```bash
cd application/python
cp .env.example .env          # then fill in your MySQL credentials
pip install flask flask-cors mysql-connector-python python-dotenv
python3 pythonserver.py       # http://127.0.0.1:5001
```

**3. Frontend**

```bash
cd application/react
npm install
npm run dev                   # http://localhost:5173
```

## Roadmap

- [ ] `POST` endpoint and form for creating notes
- [ ] Refresh the list automatically after edit and delete
