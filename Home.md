Welcome to the ZurImpact wiki!

# ZürImpact – Wiki

ZürImpact ist eine Web-Plattform, die nachhaltige Aktionen in Zürich mit Credits belohnt, welche bei lokalen Partner einlösbar sind.

---

## 📚 Inhaltsverzeichnis

| Seite | Beschreibung |
|---|---|
| [[Architecture](https://github.com/ZurImpact/ZurImpact/wiki/Architecture)] | System-Übersicht, Komponenten & Datenfluss |
| [[Frontend](https://github.com/ZurImpact/ZurImpact/wiki/Frontend)] | React-App: Setup, Struktur, Routing, i18n |
| [[Backend](https://github.com/ZurImpact/ZurImpact/wiki/Backend)] | Spring Boot API: Setup, Struktur, Datenbank |
| [[External Services](https://github.com/ZurImpact/ZurImpact/wiki/External-Services)] | Firebase, Google Maps, SendGrid |
| [[Deployment](https://github.com/ZurImpact/ZurImpact/wiki/Deployment)] | CI/CD Pipeline, Testing, Kubernetes, ArgoCD |

---

## 🛠️ Tech Stack auf einen Blick

**Frontend:** React 19 (TypeScript) · Tailwind CSS · React Router · i18next

**Backend:** Java 21 · Spring Boot · PostgreSQL 16 · Redis (optional)

**External:** Firebase Authentication · Google Maps API · SendGrid

**Infrastructure:** ZHAW Kubernetes · Rancher · ArgoCD · GitHub Actions

---

## 🌿 Branching-Strategie

```
feature/<initials>/<jira-ticket-nr>/<n>
bugfix/<initials>/<jira-ticket-nr>/<n>
release/
```