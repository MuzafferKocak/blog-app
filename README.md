# Blog App

Eine Full-Stack-Blog-Anwendung: Nutzer können sich registrieren, Beiträge schreiben, bearbeiten, liken und kommentieren. Frontend (React) und Backend (Node.js/Express/MongoDB) liegen in diesem Repository.

- **Live-Demo:** https://blog-app-murex-two.vercel.app
- **API-Dokumentation (Swagger):** https://my-blog-api-alpha.vercel.app/documents/swagger/

![Startseite der Blog App](frontend/blockapp.png)

## Aufbau

| Ordner | Inhalt | Technik |
|---|---|---|
| [`frontend/`](frontend) | Oberfläche | React, Redux Toolkit, Material UI, Formik/Yup, Axios |
| [`backend/`](backend) | REST-API | Node.js, Express, MongoDB, Mongoose, JWT |

Beide Teile werden auf Vercel bereitgestellt.

## Features

- Registrieren, Anmelden, Abmelden – bei abgelaufener Sitzung automatische Abmeldung
- Beiträge erstellen, bearbeiten und löschen (nur eigene, Admins alle)
- Beiträge liken und kommentieren
- Kategorien und Seitenzahlen
- Dunkles und helles Design
- Verständliche Fehlermeldungen, keine Technik-Details nach außen

## Lokal starten

```bash
git clone https://github.com/MuzafferKocak/blog-app.git
cd blog-app
```

**Backend:** Lege zuerst `backend/.env` an (wird nicht mitgeliefert, weil sie Passwörter enthält):

```env
HOST=127.0.0.1
PORT=8000
MONGODB=mongodb+srv://<benutzer>:<passwort>@<cluster>/<datenbank>
SECRET_KEY=<beliebiger geheimer Text>
ACCESS_KEY=<beliebiger geheimer Text>
REFRESH_KEY=<beliebiger geheimer Text>
PAGE_SIZE=20
```

```bash
cd backend
npm install
node index.js
```

**Frontend** (in einem zweiten Terminal):

```bash
cd frontend
npm install
npm start
```

Das Frontend läuft unter http://localhost:3000. Welches Backend es benutzt, steht in `frontend/.env` (`REACT_APP_BASE_URL`).
