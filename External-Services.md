## Firebase Authentication

**Zweck:** User-Registrierung, Login, Token-Ausstellung

- Frontend nutzt Firebase SDK direkt für Sign-in
- Backend nutzt Firebase Admin SDK zur Token-Validierung
- Konfiguration: Firebase Console → Projekt-Einstellungen → Service Account


---

## Google Maps API

**Zweck:** Karte mit GPS-Punkten auf der Action Detail Page

- Wird im **Frontend** direkt eingebunden
- API Key ist auf spezifische Domains beschränkt (kein unrestricted Key!)


---

## SendGrid

**Zweck:** Transaktions-E-Mails (z. B. Willkommens-Mail, Credit-Bestätigung)

- Wird im **Backend** via SendGrid Java SDK verwendet


---

> ⚠️ **Wichtig:** Alle API Keys und Secrets gehören **nicht** ins Repository. Sie werden als Kubernetes Secrets oder GitHub Actions Secrets verwaltet.