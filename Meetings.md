Übersicht aller Projekt-Meetings.
 
| Typ | Beschreibung |
|---|---|
| Sprint Kickoff | Start eines neuen Sprints – Ziele, Backlog, Aufgabenverteilung |
| Sprint Review & Retro | Abschluss eines Sprints – Was wurde fertig? Feedback, Retro, Backlog-Anpassungen |
 
---
 
## Sprint 1 Kickoff Meeting – 06.03.2026
 
| | |
|---|---|
| Datum | 06.03.2026 |
| Zeit | 10:00 |
| Ort / Link | ZHAW O5.03 |
| Sprint | Sprint 1 (Kickoff) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |
 
**Rollenverteilung**
 
| Rolle | Lead | Mitglieder |
|---|---|---|
| Project Lead | Simon | – |
| Frontend | Tim | Myriam, Denis |
| Backend | Angelo | Robin, Umut, Colin |
| Infrastructure | Alex | Denis |
 
**Besprochene Themen**
 
- Rollenverteilung & Teamorganisation festgelegt
- Produktvision ZürImpact: Detaillierung der Projektidee, Hauptfeatures, Ziele und Risiken
- Basisarchitektur und Technologie-Stack definiert (Frontend: React 19 + TypeScript + Tailwind; Backend: Java 24 + Spring Boot + JPA/Hibernate + PostgreSQL; Infra: ZHAW Kubernetes / ArgoCD)
- Erstellung von zwei Repositories: ein Repo für Frontend & Backend, ein separates Repo für Infrastruktur (Kubernetes/IaC)
- Infrastruktur läuft auf dem ZHAW-eigenen Kubernetes-Cluster
- Testing-Konzept besprochen: Unit-Tests, Integration-Tests, UI-Tests (automatisiert via CI/CD)
- Projektmanagement-Tool: Jira (Atlassian) für Backlog, Planning, Sprints
- Product Backlog: Erste User-Stories und Features werden parallel zur Produktvision erarbeitet
- Coding-Standards: werden in der technischen Architekturdokumentation festgehalten
- Möglichkeit als ZHAW Spin-off aufzutreten und aus dem Startup-Topf finanziert zu werden
- Domain-Beschaffung: .org Domain für ZürImpact
**Beschlüsse & Entscheidungen**
 
- Produktvision wird von Colin erstellt und soll gleichzeitig als Pitchdeck für das Projekt dienen
- Technische Architekturdokumentation übernimmt Umut, damit die Abgabefrist eingehalten werden kann
- Infrastruktur läuft auf dem ZHAW Kubernetes-Cluster (kein externer Cloud-Provider nötig)
- Datenbankverbindung über JPA/Hibernate mit Flyway für Migrations-Management
- Anfrage an Dozenten (ZHAW Spin-off & Finanzierung): Umut und Colin teilen sich die Aufgabe
- Jira als zentrales PM-Tool, GitHub Wiki / Confluence für Dokumentation
**Action Items**
 
| Aufgabe | Verantwortlich | Bereich | Fällig |
|---|---|---|---|
| Produktvision erstellen (inkl. Pitchdeck-Format) | Colin | PM | Ende Sprint 1 |
| ZHAW Spin-off & Finanzierung beim Dozenten anfragen | Umut | PM | KW 11 |
| Beim Dozenten anfragen, ob ZHAW im Projekt erwähnt werden darf | Colin | PM | KW 11 |
| Technische Architekturdokumentation erstellen | Umut | Alle | Ende Sprint 1 |
| Frontend Tech-Dokumentation | Tim | Frontend | Ende Sprint 1 |
| Backend Tech-Dokumentation | Angelo | Backend | Ende Sprint 1 |
| Spring Boot Backend aufsetzen & Datenbankanbindung (JPA/Hibernate + Flyway) | Colin | Backend | Ende Sprint 1 |
| Architecture-Dokumentation gegenlesen / cross-referenzieren | Robin | Backend | Ende Sprint 1 |
| Wireframes hochladen (Figma / Repository) | Myriam | Frontend | Ende Sprint 1 |
| GitHub Actions CI/CD Pipeline erstellen (Checks + Deployment-Vorbereitung) | Denis | Infra | Ende Sprint 1 |
| Pitchdeck ZürImpact vorbereiten & .org Domain kaufen | Denis | PM | Ende Sprint 1 |
| Kubernetes-Infrastruktur (ZHAW) finalisieren & Cluster-Setup abschliessen | Alex | Infra | Ende Sprint 1 |
| Zwei GitHub Repositories anlegen (App-Repo + Infra-Repo) & Zugriffsrechte vergeben | Simon / Alex | Infra | KW 11 |
| Jira-Projekt einrichten: Backlog anlegen, erste User-Stories erfassen | Simon | PM | KW 11 |
| Projekteintrag erstellen mit Links auf Tooling & Dokumentation | Simon | PM | KW 11 |
 
**Jira Tasks / Stories**
 
- Erste User-Stories und Features wurden im Backlog erfasst
- Jira-Projekt wurde eingerichtet und Sprint 1 Board konfiguriert
- Offene Fragen zur Story-Struktur und Akzeptanzkriterien wurden im Meeting geklärt
**Notizen & offene Punkte**
 
> Product-Backlog und User-Stories werden parallel zur Produktvision aufgebaut. Ziel: Am Ende von Sprint 1 liegt eine vollständige Produktvision vor, die direkt als Basis für die Projektdokumentation und als Pitchdeck dienen kann. Testing-Konzept (Unit-, Integration-, UI-Tests) wird im Laufe des Sprints umgesetzt und in der Sprint Review demonstriert.
 
---
 
## Sprint 1 Review – 20.03.2026
 
| | |
|---|---|
| Datum | 20.03.2026 |
| Zeit | 10:00 |
| Ort / Link | ZHAW, Lagerstrasse 41 |
| Sprint | Sprint 1 (Review) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |
 
**Sprint Goal**
 
Teamstruktur und Rollenverteilung aufbauen, die Projektplanung für die kommenden Sprints definieren, die technische Infrastruktur aufsetzen und das Grundfundament für das Projekt legen.
 
**Demo – Fertiggestellte Features**
 
- Wireframes und UI-Design für die Webapplikation erstellt
- Kubernetes-Hosting auf dem ZHAW-Cluster aufgeschaltet
- GitHub Repositories (App-Repo + Infra-Repo) erstellt und Zugriffsrechte vergeben
- Grundlegende Frontend- und Backend-Applikation aufgebaut
- CI/CD Pipeline mit GitHub Actions in einer ersten Version aufgesetzt
**Nicht fertiggestellte Items**
 
CI/CD-Probleme in Kombination mit Einschränkungen der ZHAW-GitHub-Infrastruktur verhinderten ein funktionierendes Deployment auf Staging.
 
**Retrospektive & Beschlüsse**
 
- **GitHub-Wechsel** – Umzug von ZHAW GitHub auf öffentliches github.com, um Einschränkungen beim Deployment und bei der CI/CD-Pipeline zu eliminieren.
- **CI/CD forcieren** – Staging-Umgebung muss priorisiert online gebracht werden, damit das Team kontinuierlich deployen und testen kann.
- **MVP-Definition** – Klare Definition eines Minimum Viable Products, damit ein funktionsfähiges Grundprodukt als Ziel für den nächsten Sprint steht.
- **Agile Planung** – Bisherige Meilensteinplanung verwerfen und auf agiles Arbeiten umstellen. Statt starrer Gesamtplanung werden einzelne, erreichbare Milestones pro Sprint angepeilt.
- **Rollenklärung** – Rollen im Team werden nochmals explizit geklärt. Teammitglieder melden sich proaktiv, falls ihre Aufgaben nicht realistisch sind oder Unterstützung benötigt wird.
- **Dokumentation** – Dokumentationen werden nicht mehr als Markdown-Dateien im Repository gespeichert, sondern neu im GitHub Wiki geführt.
**Jira Tasks / Stories**
 
- Offene Tasks und Stories aus Sprint 1 wurden reviewt und der aktuelle Stand besprochen
- Offene Fragen zu laufenden Stories wurden im Meeting geklärt
---
 
## Sprint 2 Kickoff – 20.03.2026
 
| | |
|---|---|
| Datum | 20.03.2026 |
| Zeit | 11:00 |
| Ort / Link | ZHAW, Lagerstrasse 41 |
| Sprint | Sprint 2 (Kickoff) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |
 
**Sprint Goal**
 
Das MVP definieren und umsetzen – die Webapplikation soll als funktionsfähiges Grundprodukt auf der Staging-Umgebung verfügbar sein. Dazu wird zuerst der genaue Scope des MVPs festgelegt und anschliessend die Umsetzung der definierten Kernfeatures durchgeführt.
 
**Beschlüsse & Entscheidungen**
 
- **Kernfeature GPS-Karte** – Als zentrale Funktion des MVPs wird eine kartenbasierte GPS-Funktion definiert. Nutzer werden anhand ihres GPS-Standorts lokalisiert.
- **GPS-Validierung** – Aufgaben werden durch GPS-basierte Standortprüfung validiert. Sobald alle erforderlichen Punkte besucht wurden, erhält der Nutzer eine Bestätigung über den erfolgreichen Abschluss der Aufgabe.
- **Dashboard-Übersicht** – Im Dashboard wird eine Übersicht aller verfügbaren Aufgaben angezeigt, damit Nutzer sehen können, welche weiteren Aufgaben noch erledigt werden können.
**Jira Tasks / Stories**
 
- Sprint 2 Backlog wurde gemeinsam definiert und Stories für die MVP-Umsetzung angelegt
- Offene Fragen zu Akzeptanzkriterien und Story-Aufteilung wurden im Meeting geklärt
---
 
## Sprint 2 Review & Sprint 3 Planning – 08.04.2026
 
| | |
|---|---|
| Datum | 08.04.2026 |
| Zeit | 17:30 – 19:00 |
| Ort / Link | O5.10 |
| Sprint | Sprint 2 → Sprint 3 |
| Protokollführer | Simon |
| Teilnehmer | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |
 
**Sprint 2 Review**
 
**Sprint Goal:** Das MVP soll vollständig gebaut sein. Ziel war es, alle Kernfeatures bis Ende Sprint 2 fertigzustellen und eine funktionsfähige Demo-Version bereitzustellen.
 
**Demo – Fertiggestellte Features:**
- GPS-basierter Task-Abschluss: Nutzer können sich physisch durch die Stadt bewegen. Tasks werden anhand des GPS-Standorts erkannt und können so abgeschlossen werden.
**Nicht fertiggestellte Items:**
 
| Story / Ticket | Grund | Nächster Sprint? |
|---|---|---|
| Task Frontend & Backend – Documentation | Ongoing Task – alle anderen Items waren abgeschlossen | Ja – weiterführend |
 
**Retrospektive & Beschlüsse:**
 
- **Frontend / Backend Abstimmung** – Problem: Absprache zwischen FE und BE bezüglich Endpunkten war unzureichend. Beschluss: Bei jeder Diskussion zu neuen Features müssen die betroffenen API-Endpunkte explizit besprochen werden.
- **Feiertage & Ferienplanung** – Problem: Aufgrund der Osterfeiertage wurden einige Tasks verspätet abgegeben. Beschluss: Zukünftig wird bei der Sprint-Planung ein expliziter Puffer für Feiertage und Ferien eingerechnet.
- **Pull Requests** – Problem: Mehrere Pull Requests waren zum Meeting-Zeitpunkt noch offen. Beschluss: Je 1 dedizierter Approver für FE und BE. Nach jedem PR wird der Link direkt in der jeweiligen Jira-Story hinterlegt.
- **Jira – Task-Pflege** – Problem: Einige Tasks in Jira waren nicht auf dem aktuellen Stand. Beschluss: Tasks müssen zeitnah aktualisiert werden. Kommentare und Story-Format werden in einer Jira-Strategie dokumentiert.
**Meeting-Struktur (ab sofort):**
 
| Tag | Format |
|---|---|
| Montag | Hybrid – Teams oder physisch vor Ort |
| Freitag | Physisch vor Ort |
 
**Sprint 3 Planning**
 
**Sprint Goal:** Point System implementieren & Security Hardening – das System wird durch ein Punktesystem erweitert und die Codebasis gesichert sowie refactored.
 
**Sprint Backlog:**
 
| Thema | Beschreibung | Verantwortlich |
|---|---|---|
| Security Hardening | Sicherheitsmassnahmen in der gesamten Applikation implementieren | Team |
| Refactoring | Code-Qualität verbessern, Duplikate entfernen | Team |
| Controller Splitting | Controllers aufteilen – Subactions sollen nicht mehr im Haupt-Controller verarbeitet werden | Team |
| Point System | Punktesystem für Nutzer implementieren | Team |
| PostgreSQL Version Check | Sicherstellen, dass PostgreSQL Version 21 verwendet wird | Colin |
 
**Offene Punkte & Entscheidungen:**
 
| # | Thema | Verantwortlich | Deadline |
|---|---|---|---|
| 1 | GitHub ZHAW Repos löschen (public auf github.com – Verwechslungsgefahr) | Simon | ASAP |
| 2 | Jira-Strategie dokumentieren: Kommentare & Story-Format definieren | Simon | Sprint 3 Start |
| 3 | Pull Request Approver festlegen (1× FE, 1× BE) | Team | Sprint 3 Start |
| 4 | PostgreSQL Version auf 21 prüfen und sicherstellen | Colin | Sprint 3 |
 
**Jira Tasks / Stories**
 
- Offene Tasks aus Sprint 2 wurden reviewt, offene Pull Requests direkt im Meeting abgearbeitet
- Sprint 3 Backlog wurde gemeinsam geplant und Stories angelegt
- Beschluss: Jira-Tasks müssen zeitnah aktualisiert werden, Kommentar- und Story-Format wird in einer Jira-Strategie dokumentiert
- Offene Fragen zu Task-Zuständigkeiten und Story-Umfang wurden im Meeting geklärt
**Nächste Schritte:**
- GitHub ZHAW Repos löschen → Simon
- Jira Tasks auf aktuellen Stand bringen → Alle
- PR-Approver festlegen (FE & BE) → Team
- Jira-Strategie für Kommentare / Story-Format erstellen → Simon
- PostgreSQL Version Check Story anlegen & umsetzen → Colin
- Endpoint-Klärung bei Feature-Diskussionen ab sofort etablieren → Alle
*Protokoll erstellt von Simon | 10.04.2026*
 
---
 
## Sprint 3 Review & Retro – 17.04.2026

| | |
|---|---|
| Datum | 17.04.2026 |
| Zeit | 10:30 |
| Ort / Link | ZHAW O5.05 |
| Sprint | Sprint 3 (Review & Retro) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Point System implementieren & Security Hardening – das System wird durch ein Punktesystem erweitert und die Codebasis gesichert sowie refactored.

**Demo – Fertiggestellte Features**

- Punktesystem implementiert: Beim Abschliessen einer Aufgabe werden die Punkte dem Nutzer korrekt gutgeschrieben
- Security Hardening im Backend umgesetzt sowie zusätzliche Sicherheitsmassnahmen in der Infrastruktur implementiert
- Refactoring der Codebasis durchgeführt

**Nicht fertiggestellte Items**

| Story / Ticket | Grund | Nächster Sprint? |
|---|---|---|
| Infrastruktur-Dokumentation | Muss noch näher geprüft und vervollständigt werden | Ja |
| GPS Debugging (Frontend) | Debugging-Funktion für die Staging-Umgebung konnte nicht abgeschlossen werden | Ja – Sprint 4 |

Einige Tasks waren nicht wie geplant abgeschlossen, dies stellte jedoch kein Blocker dar.

**Retrospektive & Beschlüsse**

*Was lief gut:*
- Die Endpoints wurden in diesem Sprint klarer definiert, was Missverständnisse zwischen Frontend und Backend deutlich reduziert hat. Dieser Ansatz soll beibehalten werden.

*Verbesserungen & Beschlüsse:*
- **ADR-Dokumentation** – Wer einen Punkt einbringt, dokumentiert auch die zugehörige ADR. Verantwortlich für die Einführung: Umut.
- **Story-Updates vor Meetings** – Am Abend vor dem Meeting müssen alle Stories auf dem aktuellen Stand sein. Simon prüft dies jeweils vor allen Meetings.
- **PR-Verantwortliche pro Woche** – Es wird ein wöchentlich rotierender PR-Approver pro Team definiert. Nächste Woche: Robin (Backend), Myriam (Frontend). Koordination durch Simon.

**Jira Tasks / Stories**

- Offene Tasks und Stories aus Sprint 3 wurden reviewt und der aktuelle Stand besprochen
- Nicht abgeschlossene Items wurden für Sprint 4 übernommen
- Offene Fragen wurden im Meeting geklärt

*Protokoll erstellt von Simon | 17.04.2026*
 
---

## Sprint 4 Kickoff 17.04.2026

| | |
|---|---|
| Datum | 17.04.2026 |
| Zeit | 10:00 |
| Ort / Link | ZHAW O5.05 |
| Sprint | Sprint 4 (Kickoff) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Voucher Redemption, User Management und Action-Erstellung implementieren, Bugfixes durchführen sowie das Non-Tech Produkt (Promotionsvideo) starten.

**Non-Tech Produkt**

Verantwortlich: Colin, Robin & Simon
Promotionsvideo gemäss definiertem Konzept (siehe Non-Tech Produkt Seite).

**Sprint Backlog**

| Story | Bereich | Beschreibung |
|---|---|---|
| Voucher Redemption | FE / BE | Einlösung von Vouchers durch Nutzer implementieren |
| Creation of Actions | Frontend | Erstellen neuer Actions über das Frontend ermöglichen |
| Mocked GPS Tests / Data | Frontend | Debugging-Boxen für simulierte GPS-Daten zum Testen einbauen |
| User Management | Backend | Benutzerverwaltung implementieren, Strukturänderung notwendig |
| SonarQube | Infra | SonarQube für statische Code-Analyse aufsetzen |
| Arc42 → Wiki | Doku | Arc42-Dokumentation ins GitHub Wiki migrieren |
| Bug: Action Refresh | Backend | Actions sollen nach Refresh weiterhin als ongoing angezeigt werden |
| Translation of Text in DB | Backend | Übersetzbare Texte in der Datenbank hinterlegen |

**Jira Tasks / Stories**

- Sprint 4 Backlog wurde gemeinsam definiert und Stories angelegt
- Offene Fragen zu Akzeptanzkriterien und Story-Aufteilung wurden im Meeting geklärt

*Protokoll erstellt von Simon | 17.04.2026*

---
 
## Sprint 4 Review & Retro – 04.05.2026

| | |
|---|---|
| Datum | 04.05.2026 |
| Zeit | 20:15 |
| Ort / Link | ZHAW O5.05 |
| Sprint | Sprint 4 (Review & Retro) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Voucher Redemption, User Management und Action-Erstellung implementieren, Bugfixes durchführen sowie das Non-Tech Produkt (Promotionsvideo) starten.

**Demo – Fertiggestellte Features**

- 

**Nicht fertiggestellte Items**

| Story / Ticket | Grund | Nächster Sprint? |
|---|---|---|
| Infrastruktur-Dokumentation | Muss noch näher geprüft und vervollständigt werden | Ja |
| GPS Debugging (Frontend) | Debugging-Funktion für die Staging-Umgebung konnte nicht abgeschlossen werden | Ja – Sprint 4 |
| Creation of Actions | Nicht erledigt aus zeitlichen Gründen | Ja – wird in den nächsten Sprint verschoben |
| Language switch | Definiert: Englisch. Für den PoC nicht zwingend nötig, die Sprache kann später angepasst werden | Nein (geklärt) |

Einige Tasks waren nicht wie geplant abgeschlossen, dies stellte jedoch kein Blocker dar.

**Retrospektive & Beschlüsse**

*Was lief gut:*
- Verantwortliche Person für Pull Requests wurde definiert, diese definierten Personen haben pro Woche alles entsprechend reviewed
- ADRs werden konsequent getrackt

*Verbesserungen & Beschlüsse:*
- Umgang mit nicht zugewiesenen Stories: Die ursprünglich verantwortliche Person ist dafür zuständig, die Story neu zuzuweisen, falls sie aus zeitlichen Gründen nicht dazu kommt.
- Neu erstellte Tasks sollen im Status "Discussed" landen und im nächsten Meeting besprochen werden. Dabei handelte es sich mehrheitlich um Tasks, welche nie zugewiesen waren.

*Protokoll erstellt von Simon | 04.05.2026*
 
---

## Sprint 5 Kickoff 04.05.2026

| | |
|---|---|
| Datum | 04.05.2026 |
| Zeit | 20:15 |
| Ort / Link | ZHAW O5.05 |
| Sprint | Sprint 5 (KickOff) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Enhanced User Management & Frontend-Optimierung.

**Non-Tech Produkt**

Das Non-Tech Produkt ist bereits definiert. Die Aufnahmen sollen in Sprint 5 & 6 gemacht werden.

**Sprint Backlog**

- Complete User Management (Register, Login, Reset Password) – Enhanced
- Datenbank mit Inhalten befüllen (Gifts etc.)
- Landing Page – eine ansprechendere Landing Page gestalten
- FAQ-Page – gängige Fragen zum Projekt sollen dort beantwortet werden können
- About-Us-Page – kurze Beschreibung, was das Projekt erreichen möchte und wer dabei ist

*Protokoll erstellt von Simon | 04.05.2026*

---

## Sprint 5 Review & Retro – 15.05.2026

| | |
|---|---|
| Datum | 15.05.2026 |
| Zeit | 10:30 |
| Ort / Link | ZHAW O5.15 |
| Sprint | Sprint 5 (Review & Retro) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Enhanced User Management & Frontend-Optimierung.

**Nicht fertiggestellte Items**

Einige Tasks waren nicht wie geplant abgeschlossen, dies stellte jedoch kein ShowStoper dar.
Die Hauptziele vom Sprint 5 wurden erreicht.

**Retrospektive & Beschlüsse**

*Verbesserungen & Beschlüsse:*
- Manual Testing der gesamten Applikation muss noch durchgeführt werden. Aktuell wurden die automatischen Tests durchgeführt, jedoch Bugs nicht bewusst manuell gesucht. → Verantwortlich: Simon
- Übergabe an Umut hat sich etwas verzögert. Umut ist aufgrund von Gesundheit eine längere Zeit abwesend. Diese Übergabe wurde gemacht, jedoch auf den letzten möglichen Zeitpunkt. -> Massnahme: PL(Simon) wird dies in Zukunft genauer tracken und solche Abwesenheiten aktiver begleiten.
- Krankheitsfall im Team → Übernahme war schwierig, Story-Updates haben gefehlt. Massnahme: Team wurde aktiv informiert, dass Story Kommentare wichtig sind. PL(Simon) wird dies aktiver tracken.
- Updates zu Stories erfolgten teils zu spät, kurz vor dem Meeting. Massnahme: Wenn am Freitag jeweils das Sprint Abschluss Meeting stattfindet, müssen alle Stories bereits am Mittwochabend abgeschlossen sein. -> PL(Simon) wird dies tracken

*Protokoll erstellt von Simon | 15.05.2026*

---

## Sprint 6 Kickoff 15.05.2026

| | |
|---|---|
| Datum | 15.05.2026 |
| Zeit | 11:00 |
| Ort / Link | ZHAW O5.15 |
| Sprint | Sprint 6 (KickOff) |
| Protokollführer | Simon |
| Teilnehmer | Simon, Colin, Denis, Myriam, Robin, Tim |

**Sprint Goal**

Finalisierung der Applikation: Stabilisierung, manuelles Testing, ADR-Dokumentation und Vorbereitung des Release für die finale Abgabe.

**Non-Tech Produkt**

Die Aufnahmen für das Non-Tech Produkt werden in Sprint 6 abgeschlossen.
Auch wird der entsprechende Film zusammengeschnitten.

**Sprint Backlog**

- Mailversand bei Registrierung (Frontend & Backend) – Alex
- Testing & Bugfixing (übergreifend) – Simon
- Manuelles Testing Frontend – Tim
- Manuelles Testing Backend – Robin
- Planung der finalen Abgabe – Simon (Besprechung am Montag)
- Partner-Page hinzufügen – Myriam
- Action "valid until" – Verhalten beim Erreichen des Enddatums klären und umsetzen – Robin
- Profil-Funktionen: Passwort ändern, Name ändern, E-Mail ändern, Account löschen
- Release für Produktion – nach Behebung des Login-Bugs – Alex
- ADR-Dokumentation Frontend prüfen und bei Bedarf ergänzen
- ADR-Dokumentation Backend prüfen und bei Bedarf ergänzen
- Allgemeine Sichtung & Review der ADR-Dokumentation

*Protokoll erstellt von Simon | 15.05.2026*