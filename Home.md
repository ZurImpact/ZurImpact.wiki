# ZürImpact – Wiki

> **ZürImpact** is a web platform that rewards sustainable behaviour in Zurich.
> Eco-friendly actions by tourists and residents are turned into **credits**, which can be
> redeemed at local partners for experiences, gastronomy and services.

---

## 🎯 Mission & Objective

ZürImpact is a digital platform that rewards sustainable behaviour in Zurich. The application
converts environmentally friendly actions performed by tourists and residents into credits, which
can be redeemed with local partners for experiences, gastronomy and services.

The goal is to create a measurable, positive incentive loop: users are motivated to act
sustainably, local businesses gain new customers, and the city benefits from data-driven insight
into sustainable activity.

---

## 🔍 Scope

A web-based platform that provides three distinct views:

| View | Purpose |
|---|---|
| **End user** | Perform sustainable actions, collect and redeem credits |
| **Local provider** | Offer rewards, manage redemptions, reach engaged users |
| **State / City** | Oversight and aggregated insight into sustainable activity |

---

## ✨ Main Features

- Registration & authentication for end users and partners
- Recording / verifying sustainable actions and crediting the corresponding credits
- Credit wallet with transaction history
- Partner & reward catalogue (experiences, gastronomy, services)
- Redemption flow (credits → vouchers / rewards)
- Map-based discovery of partners and actions
- Multi-language UI (i18n)
- Admin / state view for management and oversight

---

## ✅ Objectives (Definition of Success)

- A working end-to-end loop: **action → credit → redemption**
- All three roles (user, provider, state) usable through the web platform
- Automated **unit and GUI/UI tests** in place and running in CI
- Fully configured infrastructure (VM, database, VCS, CI server, Kubernetes)
- Clean, documented and maintainable codebase following the agreed coding standards

---

## 👥 Team

| Name | Role |
|---|---|
| **Simon Durrer** | Project Manager |
| **Umut Öztürk** | Backend Developer |
| Colin Dubuis | Backend Developer & NoTech Project Recorder |
| Denis Diaferi | Backend & Frontend Developer |
| Robin Good | Backend Developer & NoTech Project Recorder |
| Alex Hilzingen | Infrastructure |
| Angelo Lachnit | Backend Developer(Lead) & Security |
| Miriam Schaad | Frontend Developer |
| Tim Bucher | Frontend Developer(Lead) |

---

## 💬 Communication

- **Two weekly meetings:** Mondays remote · Fridays on-site at school
- All communication in **English**
- **GitHub** for issue tracking
- **Jira** for user stories, tasks and sprint planning

---

## 📚 Table of Contents

| Page | Description |
|---|---|
| [Architecture](https://github.com/ZurImpact/ZurImpact/wiki/Architecture) | System overview, components & data flow |
| [Frontend](https://github.com/ZurImpact/ZurImpact/wiki/Frontend) | React app: setup, structure, routing, i18n |
| [Backend](https://github.com/ZurImpact/ZurImpact/wiki/Backend) | Spring Boot API: setup, structure, database |
| [External Services](https://github.com/ZurImpact/ZurImpact/wiki/External-Services) | Firebase, Google Maps, SendGrid |
| [Deployment](https://github.com/ZurImpact/ZurImpact/wiki/Deployment) | CI/CD pipeline, testing, Kubernetes, ArgoCD |
| [Meetings](https://github.com/ZurImpact/ZurImpact/wiki/Meetings) | Sprint kickoffs, reviews & minutes |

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

## 📋 Project Management – Jira

The project is managed with Atlassian Jira. All user stories, tasks and bugs are recorded as Jira
tickets and organized via sprint boards. A story is only considered complete once the associated
**pull request on GitHub** has been linked in the Jira story and merged. Without a PR link, a ticket
cannot be closed.

---

## 🌿 Branching Strategy