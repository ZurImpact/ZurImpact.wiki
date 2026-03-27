# Architecture

## System-Übersicht

```
┌─────────────────────────────────────────────────────┐
│                      Browser                        │
│              React 19 (TypeScript)                  │
└────────────────────────┬────────────────────────────┘
                         │ REST / HTTPS
┌────────────────────────▼────────────────────────────┐
│              Backend (Spring Boot)                  │
│                  Java 24 · REST API                 │
├─────────────┬──────────────────────┬────────────────┤
│  PostgreSQL │        Redis         │  Firebase Auth │
│  (primary)  │  (cache, optional)   │  (JWT verify)  │
└─────────────┴──────────────────────┴────────────────┘
         │                                  │
┌────────▼──────────┐          ┌────────────▼────────┐
│   Google Maps API │          │  SendGrid (E-Mail)   │
└───────────────────┘          └─────────────────────┘
```

## Komponenten

### Frontend
- Kommuniziert via REST mit dem Backend
- Authentifizierung über Firebase (ID-Token wird an Backend weitergegeben)
- Kartenintegration via Google Maps API direkt im Browser

### Backend
- Validiert Firebase JWT-Tokens bei jedem geschützten Endpoint
- Verwaltet Business-Logik (Credits, Actions, Partner)
- Schreibt/liest Daten aus PostgreSQL
- Sendet E-Mails via SendGrid

### Datenfluss (Beispiel: GPS Check-in)
1. User öffnet Action → Frontend lädt Punkte vom Backend
2. Google Maps rendert Karte mit Checkpoints
3. User checkt ein → Frontend sendet Request mit Koordinaten + Firebase-Token
4. Backend validiert Token, prüft Radius, schreibt Check-in in PostgreSQL
5. Backend gutschreibt Credits dem User