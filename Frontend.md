# Frontend

## Tech Stack
- **React 19** mit TypeScript
- **Tailwind CSS** für Styling
- **React Router** für Navigation
- **i18next** für Mehrsprachigkeit

## Ordnerstruktur

```
frontend/
├── src/
│   ├── assets/          # Bilder, Icons, statische Dateien
│   ├── components/      # Wiederverwendbare UI-Komponenten
│   ├── pages/           # Seitenkomponenten (1 pro Route)
│   ├── hooks/           # Custom React Hooks
│   ├── services/        # API-Aufrufe (fetch/axios Wrapper)
│   ├── store/           # Globaler State (Context / Zustand)
│   ├── types/           # TypeScript Interfaces & Types
│   ├── i18n/            # Übersetzungsdateien
│   └── App.tsx          # Root-Komponente & Router-Setup
├── public/
├── index.html
├── tailwind.config.ts
└── vite.config.ts / package.json
```

## Routing

React Router wird für clientseitiges Routing verwendet. Routen sind in `App.tsx` definiert.

Geschützte Routen prüfen ob ein Firebase-User eingeloggt ist, sonst Redirect auf `/login`.

## Internationalisierung (i18n)

- Library: `i18next` + `react-i18next`
- Übersetzungsdateien liegen unter `src/i18n/`
- Unterstützte Sprachen: _[hier ergänzen]_

## Authentifizierung

- Firebase Authentication übernimmt Login/Signup
- Nach Login wird der Firebase ID-Token lokal gespeichert und bei jedem API-Request im `Authorization`-Header mitgeschickt:
  ```
  Authorization: Bearer <firebase-id-token>
  ```

## Lokaler Start

```bash
cd frontend
yarn install
yarn dev
```

App läuft auf `http://localhost:5173`