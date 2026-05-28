Welcome to the ZurImpact wiki!
# ZürImpact – Wiki

ZürImpact is a web platform that rewards sustainable actions in Zurich with credits, which can be redeemed at local partners.

---
## 📚 Table of Contents
| Page | Description |
|---|---|
| [[Architecture](https://github.com/ZurImpact/ZurImpact/wiki/Architecture)] | System overview, components & data flow |
| [[Frontend](https://github.com/ZurImpact/ZurImpact/wiki/Frontend)] | React app: setup, structure, routing, i18n |
| [[Backend](https://github.com/ZurImpact/ZurImpact/wiki/Backend)] | Spring Boot API: setup, structure, database |
| [[External Services](https://github.com/ZurImpact/ZurImpact/wiki/External-Services)] | Firebase, Google Maps, SendGrid |
| [[Deployment](https://github.com/ZurImpact/ZurImpact/wiki/Deployment)] | CI/CD pipeline, testing, Kubernetes, ArgoCD |
| [[Meetings](https://github.com/ZurImpact/ZurImpact/wiki/Meetings)] | Sprint kickoffs, reviews & minutes |

---

## 🛠️ Tech Stack at a Glance
| Area | Technologies |
|---|---|
| Frontend | React 19 (TypeScript) · Tailwind CSS · React Router · i18next |
| Backend | Java 21 · Spring Boot · PostgreSQL 16 · Redis (optional) |
| External | Firebase Authentication · Google Maps API · SendGrid |
| Infrastructure | ZHAW Kubernetes · Rancher · ArgoCD · GitHub Actions |
| Project Management | Atlassian Jira · GitHub Pull Requests |

---

**📋 Project Management – Jira**

The project is managed with Atlassian Jira. All user stories, tasks and bugs are recorded as Jira tickets and organized via sprint boards. A story is only considered complete once the associated **pull request on GitHub** has been linked in the Jira story and merged. Without a PR link, a ticket cannot be closed.

---

## 🌿 Branching Strategy

```
feature/<initials>/<jira-ticket-nr>/<n>
bugfix/<initials>/<jira-ticket-nr>/<n>
release/
```
