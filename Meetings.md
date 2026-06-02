Overview of all project meetings.

| Type | Description |
|---|---|
| Sprint Kickoff | Start of a new sprint – goals, backlog, task distribution |
| Sprint Review & Retro | Conclusion of a sprint – What was completed? Feedback, retro, backlog adjustments |

---

## Sprint 1 Kickoff Meeting – 06.03.2026

| | |
|---|---|
| Date | 06.03.2026 |
| Time | 10:00 |
| Location / Link | ZHAW O5.03 |
| Sprint | Sprint 1 (Kickoff) |
| Lead | Simon |
| Attendees | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |

**Role Distribution**

| Role | Lead | Members |
|---|---|---|
| Project Lead | Simon | – |
| Frontend | Tim | Myriam, Denis |
| Backend | Angelo | Robin, Umut, Colin |
| Infrastructure | Alex | Denis |

**Topics Discussed**

- Role distribution & team organization defined
- Product vision ZürImpact: detailing of the project idea, main features, goals and risks
- Base architecture and technology stack defined (Frontend: React 19 + TypeScript + Tailwind; Backend: Java 24 + Spring Boot + JPA/Hibernate + PostgreSQL; Infra: ZHAW Kubernetes / ArgoCD)
- Creation of two repositories: one repo for frontend & backend, a separate repo for infrastructure (Kubernetes/IaC)
- Infrastructure runs on ZHAW's own Kubernetes cluster
- Testing concept discussed: unit tests, integration tests, UI tests (automated via CI/CD)
- Project management tool: Jira (Atlassian) for backlog, planning, sprints
- Product backlog: first user stories and features are developed in parallel with the product vision
- Coding standards: documented in the technical architecture documentation
- Possibility of operating as a ZHAW spin-off and being funded from the startup fund
- Domain acquisition: .org domain for ZürImpact

**Resolutions & Decisions**

- Product vision is created by Colin and should also serve as the pitch deck for the project
- Umut takes over the technical architecture documentation so that the submission deadline can be met
- Infrastructure runs on the ZHAW Kubernetes cluster (no external cloud provider needed)
- Database connection via JPA/Hibernate with Flyway for migration management
- Inquiry to the lecturer (ZHAW spin-off & funding): Umut and Colin share the task
- Jira as central PM tool, GitHub Wiki / Confluence for documentation

**Action Items**

| Task | Responsible | Area | Due |
|---|---|---|---|
| Create product vision (incl. pitch deck format) | Colin | PM | End of Sprint 1 |
| Inquire with the lecturer about ZHAW spin-off & funding | Umut | PM | CW 11 |
| Ask the lecturer whether ZHAW may be mentioned in the project | Colin | PM | CW 11 |
| Create technical architecture documentation | Umut | All | End of Sprint 1 |
| Frontend tech documentation | Tim | Frontend | End of Sprint 1 |
| Backend tech documentation | Angelo | Backend | End of Sprint 1 |
| Set up Spring Boot backend & database connection (JPA/Hibernate + Flyway) | Colin | Backend | End of Sprint 1 |
| Proofread / cross-reference architecture documentation | Robin | Backend | End of Sprint 1 |
| Upload wireframes (Figma / repository) | Myriam | Frontend | End of Sprint 1 |
| Create GitHub Actions CI/CD pipeline (checks + deployment preparation) | Denis | Infra | End of Sprint 1 |
| Prepare ZürImpact pitch deck & buy .org domain | Denis | PM | End of Sprint 1 |
| Finalize Kubernetes infrastructure (ZHAW) & complete cluster setup | Alex | Infra | End of Sprint 1 |
| Create two GitHub repositories (app repo + infra repo) & assign access rights | Simon / Alex | Infra | CW 11 |
| Set up Jira project: create backlog, capture first user stories | Simon | PM | CW 11 |
| Create project entry with links to tooling & documentation | Simon | PM | CW 11 |

**Jira Tasks / Stories**

- First user stories and features were captured in the backlog
- Jira project was set up and the Sprint 1 board configured
- Open questions about story structure and acceptance criteria were clarified in the meeting

**Notes & Open Points**

> Product backlog and user stories are built up in parallel with the product vision. Goal: By the end of Sprint 1, a complete product vision is available that can directly serve as the basis for the project documentation and as a pitch deck. The testing concept (unit, integration, UI tests) will be implemented over the course of the sprint and demonstrated in the sprint review.

---

## Sprint 1 Review – 20.03.2026

| | |
|---|---|
| Date | 20.03.2026 |
| Time | 10:00 |
| Location / Link | ZHAW, Lagerstrasse 41 |
| Sprint | Sprint 1 (Review) |
| Lead | Simon |
| Attendees | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |

**Sprint Goal**

Build up team structure and role distribution, define the project planning for the upcoming sprints, set up the technical infrastructure and lay the basic foundation for the project.

**Demo – Completed Features**

- Wireframes and UI design for the web application created
- Kubernetes hosting on the ZHAW cluster brought online
- GitHub repositories (app repo + infra repo) created and access rights assigned
- Basic frontend and backend application set up
- CI/CD pipeline with GitHub Actions set up in a first version

**Items Not Completed**

CI/CD problems in combination with limitations of the ZHAW GitHub infrastructure prevented a working deployment to staging.

**Retrospective & Resolutions**

- **GitHub switch** – Migration from ZHAW GitHub to public github.com in order to eliminate limitations in deployment and the CI/CD pipeline.
- **Force CI/CD** – The staging environment must be prioritized and brought online so that the team can continuously deploy and test.
- **MVP definition** – Clear definition of a minimum viable product so that a functional base product stands as the goal for the next sprint.
- **Agile planning** – Discard the previous milestone planning and switch to agile working. Instead of rigid overall planning, individual, achievable milestones per sprint are targeted.
- **Role clarification** – Roles in the team are again explicitly clarified. Team members proactively speak up if their tasks are not realistic or if support is needed.
- **Documentation** – Documentation is no longer stored as Markdown files in the repository, but newly maintained in the GitHub Wiki.

**Jira Tasks / Stories**

- Open tasks and stories from Sprint 1 were reviewed and the current status discussed
- Open questions about ongoing stories were clarified in the meeting

---

## Sprint 2 Kickoff – 20.03.2026

| | |
|---|---|
| Date | 20.03.2026 |
| Time | 11:00 |
| Location / Link | ZHAW, Lagerstrasse 41 |
| Sprint | Sprint 2 (Kickoff) |
| Lead | Simon |
| Attendees | Simon, Angelo, Robin, Umut, Colin, Tim, Myriam, Denis, Alex |

**Sprint Goal**

Define and implement the MVP – the web application should be available as a functional base product on the staging environment. To this end, the exact scope of the MVP is defined first, followed by the implementation of the defined core features.

**Resolutions & Decisions**

- **Core feature GPS map** – As the central function of the MVP, a map-based GPS function is defined. Users are located based on their GPS position.
- **GPS validation** – Tasks are validated through GPS-based location checks. Once all required points have been visited, the user receives a confirmation of the successful completion of the task.
- **Dashboard overview** – The dashboard displays an overview of all available tasks, so that users can see which further tasks can still be completed.

**Jira Tasks / Stories**

- Sprint 2 backlog was defined together and stories for the MVP implementation created
- Open questions about acceptance criteria and story splitting were clarified in the meeting

---

## Sprint 2 Review & Sprint 3 Planning – 08.04.2026

| | |
|---|---|
| Date | 08.04.2026 |
| Time | 17:30 – 19:00 |
| Location / Link | O5.10 |
| Sprint | Sprint 2 → Sprint 3 |
| Lead | Simon |
| Attendees | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint 2 Review**

**Sprint Goal:** The MVP should be fully built. The goal was to complete all core features by the end of Sprint 2 and to provide a functional demo version.

**Demo – Completed Features:**
- GPS-based task completion: Users can physically move through the city. Tasks are recognized based on the GPS position and can thus be completed.

**Items Not Completed:**

| Story / Ticket | Reason | Next sprint? |
|---|---|---|
| Task Frontend & Backend – Documentation | Ongoing task – all other items were completed | Yes – continued |

**Retrospective & Resolutions:**

- **Frontend / Backend coordination** – Problem: Coordination between FE and BE regarding endpoints was insufficient. Resolution: For every discussion of new features, the affected API endpoints must be explicitly discussed.
- **Holidays & vacation planning** – Problem: Due to the Easter holidays, some tasks were delivered late. Resolution: In the future, an explicit buffer for holidays and vacations is factored into sprint planning.
- **Pull requests** – Problem: Several pull requests were still open at the time of the meeting. Resolution: 1 dedicated approver each for FE and BE. After every PR, the link is added directly to the respective Jira story.
- **Jira – task maintenance** – Problem: Some tasks in Jira were not up to date. Resolution: Tasks must be updated promptly. Comments and story format are documented in a Jira strategy.

**Meeting Structure (effective immediately):**

| Day | Format |
|---|---|
| Monday | Hybrid – Teams or physically on site |
| Friday | Physically on site |

**Sprint 3 Planning**

**Sprint Goal:** Implement point system & security hardening – the system is extended by a points system and the codebase is secured and refactored.

**Sprint Backlog:**

| Topic | Description | Responsible |
|---|---|---|
| Security Hardening | Implement security measures across the entire application | Team |
| Refactoring | Improve code quality, remove duplicates | Team |
| Controller Splitting | Split controllers – subactions should no longer be processed in the main controller | Team |
| Point System | Implement a points system for users | Team |
| PostgreSQL Version Check | Ensure that PostgreSQL version 21 is used | Colin |

**Open Points & Decisions:**

| # | Topic | Responsible | Deadline |
|---|---|---|---|
| 1 | Delete GitHub ZHAW repos (public on github.com – risk of confusion) | Simon | ASAP |
| 2 | Document Jira strategy: define comments & story format | Simon | Sprint 3 start |
| 3 | Define pull request approver (1× FE, 1× BE) | Team | Sprint 3 start |
| 4 | Check and ensure PostgreSQL version is 21 | Colin | Sprint 3 |

**Jira Tasks / Stories**

- Open tasks from Sprint 2 were reviewed, open pull requests handled directly in the meeting
- Sprint 3 backlog was planned together and stories created
- Resolution: Jira tasks must be updated promptly, comment and story format is documented in a Jira strategy
- Open questions about task responsibilities and story scope were clarified in the meeting

**Next Steps:**
- Delete GitHub ZHAW repos → Simon
- Bring Jira tasks up to date → All
- Define PR approver (FE & BE) → Team
- Create Jira strategy for comments / story format → Simon
- Create & implement PostgreSQL version check story → Colin
- Establish endpoint clarification in feature discussions from now on → All

*Notes taken by Simon | 10.04.2026*

---

## Sprint 3 Review & Retro – 17.04.2026

| | |
|---|---|
| Date | 17.04.2026 |
| Time | 10:30 |
| Location / Link | ZHAW O5.05 |
| Sprint | Sprint 3 (Review & Retro) |
| Lead | Simon |
| Attendees | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Implement point system & security hardening – the system is extended by a points system and the codebase is secured and refactored.

**Demo – Completed Features**

- Points system implemented: When completing a task, the points are correctly credited to the user
- Security hardening implemented in the backend as well as additional security measures implemented in the infrastructure
- Refactoring of the codebase carried out

**Items Not Completed**

| Story / Ticket | Reason | Next sprint? |
|---|---|---|
| Infrastructure documentation | Still needs to be examined more closely and completed | Yes |
| GPS Debugging (Frontend) | Debugging function for the staging environment could not be completed | Yes – Sprint 4 |

Some tasks were not completed as planned, but this was not a blocker.

**Retrospective & Resolutions**

*What went well:*
- The endpoints were defined more clearly in this sprint, which significantly reduced misunderstandings between frontend and backend. This approach should be maintained.

*Improvements & Resolutions:*
- **ADR documentation** – Whoever introduces a point also documents the corresponding ADR. Responsible for the introduction: Umut.
- **Story updates before meetings** – On the evening before the meeting, all stories must be up to date. Simon checks this before every meeting.
- **PR responsible per week** – A weekly rotating PR approver per team is defined. Next week: Robin (Backend), Myriam (Frontend). Coordination by Simon.

**Jira Tasks / Stories**

- Open tasks and stories from Sprint 3 were reviewed and the current status discussed
- Items not completed were carried over to Sprint 4
- Open questions were clarified in the meeting

*Notes taken by Simon | 17.04.2026*

---

## Sprint 4 Kickoff 17.04.2026

| | |
|---|---|
| Date | 17.04.2026 |
| Time | 10:00 |
| Location / Link | ZHAW O5.05 |
| Sprint | Sprint 4 (Kickoff) |
| Lead | Simon |
| Attendees | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Implement voucher redemption, user management and action creation, perform bug fixes, and start the non-tech product (promotional video).

**Non-Tech Product**

Responsible: Colin, Robin & Simon
Promotional video according to the defined concept (see Non-Tech Product page).

**Sprint Backlog**

| Story | Area | Description |
|---|---|---|
| Voucher Redemption | FE / BE | Implement redemption of vouchers by users |
| Creation of Actions | Frontend | Enable creation of new actions via the frontend |
| Mocked GPS Tests / Data | Frontend | Build in debugging boxes for simulated GPS data for testing |
| User Management | Backend | Implement user management, structural change necessary |
| SonarQube | Infra | Set up SonarQube for static code analysis |
| Arc42 → Wiki | Docs | Migrate Arc42 documentation into the GitHub Wiki |
| Bug: Action Refresh | Backend | Actions should continue to be shown as ongoing after a refresh |
| Translation of Text in DB | Backend | Store translatable texts in the database |

**Jira Tasks / Stories**

- Sprint 4 backlog was defined together and stories created
- Open questions about acceptance criteria and story splitting were clarified in the meeting

*Notes taken by Simon | 17.04.2026*

---

## Sprint 4 Review & Retro – 04.05.2026

| | |
|---|---|
| Date | 04.05.2026 |
| Time | 20:15 |
| Location / Link | ZHAW O5.05 |
| Sprint | Sprint 4 (Review & Retro) |
| Lead | Simon |
| Attendees | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Implement voucher redemption, user management and action creation, perform bug fixes, and start the non-tech product (promotional video).

**Demo – Completed Features**

- 

**Items Not Completed**

| Story / Ticket | Reason | Next sprint? |
|---|---|---|
| Infrastructure documentation | Still needs to be examined more closely and completed | Yes |
| GPS Debugging (Frontend) | Debugging function for the staging environment could not be completed | Yes – Sprint 4 |
| Creation of Actions | Not done for time reasons | Yes – moved to the next sprint |
| Language switch | Defined: English. Not strictly necessary for the PoC, the language can be adjusted later | No (clarified) |

Some tasks were not completed as planned, but this was not a blocker.

**Retrospective & Resolutions**

*What went well:*
- A person responsible for pull requests was defined; these defined persons reviewed everything accordingly per week
- ADRs are consistently tracked

*Improvements & Resolutions:*
- Handling of unassigned stories: The originally responsible person is in charge of reassigning the story if they cannot get to it for time reasons.
- Newly created tasks should land in the status "Discussed" and be discussed in the next meeting. These were mostly tasks that were never assigned.

*Notes taken by Simon | 04.05.2026*

---

## Sprint 5 Kickoff 04.05.2026

| | |
|---|---|
| Date | 04.05.2026 |
| Time | 20:15 |
| Location / Link | ZHAW O5.05 |
| Sprint | Sprint 5 (KickOff) |
| Lead | Simon |
| Attendees | Simon, Umut, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Enhanced user management & frontend optimization.

**Non-Tech Product**

The non-tech product is already defined. The recordings are to be made in Sprint 5 & 6.

**Sprint Backlog**

- Complete User Management (Register, Login, Reset Password) – Enhanced
- Populate database with content (gifts, etc.)
- Landing Page – design a more appealing landing page
- FAQ Page – common questions about the project should be answerable there
- About Us Page – short description of what the project aims to achieve and who is involved

*Notes taken by Simon | 04.05.2026*

---

## Sprint 5 Review & Retro – 15.05.2026

| | |
|---|---|
| Date | 15.05.2026 |
| Time | 10:30 |
| Location / Link | ZHAW O5.15 |
| Sprint | Sprint 5 (Review & Retro) |
| Lead | Simon |
| Attendees | Simon, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Enhanced user management & frontend optimization.

**Items Not Completed**

Some tasks were not completed as planned, but this was not a showstopper.
The main goals of Sprint 5 were achieved.

**Retrospective & Resolutions**

*Improvements & Resolutions:*
- Manual testing of the entire application still needs to be carried out. Currently the automated tests were run, but bugs were not deliberately searched for manually. → Responsible: Simon
- The handover to Umut was somewhat delayed. Umut is absent for a longer period due to health reasons. This handover was done, but at the last possible moment. → Measure: The PL (Simon) will track this more closely in the future and accompany such absences more actively.
- Illness case in the team → Taking over was difficult, story updates were missing. Measure: The team was actively informed that story comments are important. The PL (Simon) will track this more actively.
- Updates to stories were sometimes too late, shortly before the meeting. Measure: When the sprint closing meeting takes place on Friday, all stories must already be completed by Wednesday evening. → The PL (Simon) will track this.

*Notes taken by Simon | 15.05.2026*

---

## Sprint 6 Kickoff 15.05.2026

| | |
|---|---|
| Date | 15.05.2026 |
| Time | 11:00 |
| Location / Link | ZHAW O5.15 |
| Sprint | Sprint 6 (KickOff) |
| Lead | Simon |
| Attendees | Simon, Colin, Denis, Myriam, Robin, Tim |

**Sprint Goal**

Finalization of the application: stabilization, manual testing, ADR documentation and preparation of the release for the final submission.

**Non-Tech Product**

The recordings for the non-tech product will be completed in Sprint 6.
The corresponding film will also be edited together.

**Sprint Backlog**

- Email dispatch on registration (frontend & backend) – Alex
- Testing & bug fixing (cross-cutting) – Simon
- Manual testing frontend – Tim
- Manual testing backend – Robin
- Planning the final submission – Simon (discussion on Monday)
- Add partner page – Myriam
- Action "valid until" – clarify and implement behavior when the end date is reached – Robin
- Profile functions: change password, change name, change email, delete account
- Release for production – after fixing the login bug – Alex
- Review ADR documentation frontend and supplement if needed
- Review ADR documentation backend and supplement if needed
- General review & review of the ADR documentation

*Notes taken by Simon | 15.05.2026*

---

## Sprint 6 Review & Retro – 02.06.2026

| | |
|---|---|
| Date | 02.06.2026 |
| Time | 19:00 |
| Location / Link | Teams Meeting |
| Sprint | Sprint 6 (Review & Retro) |
| Lead | Simon |
| Attendees | Simon, Colin, Denis, Myriam, Robin, Angelo, Tim |

**Sprint Goal**

Finalization of the application: stabilization, manual testing, ADR documentation and preparation of the release for the final submission.

**Demo – Completed Features**

- Application fully stabilized and release-ready for final submission
- Manual testing completed across all features
- ADR documentation finalized
- All Sprint 6 stories completed — no carry-over items

**Jira Tasks / Stories**

- All remaining stories and tasks from Sprint 6 were reviewed and confirmed as completed
- No open items — backlog is cleared for final submission

**Retrospective & Resolutions**

*What went well:*

- The project was successfully completed and delivered on time. The final sprint showed clearly how well the team had grown together over the course of the project. Reliability and commitment were at their highest during the closing phase — every team member delivered consistently and on time.
- Managing a larger team of eight people was a challenge at the beginning of the project, but by the end it was no longer an issue. The team found its rhythm, communication improved sprint by sprint, and responsibilities were clear to everyone.
- A strong testing and documentation culture established itself organically: every team member consistently wrote tests and updated documentation alongside their code changes, rather than treating these as afterthoughts.
- The pull request review process worked reliably throughout the later sprints. The designated weekly reviewers took their responsibility seriously, which resulted in higher code quality and fewer issues reaching staging.
- The decision to define endpoints clearly between frontend and backend (introduced in Sprint 3) paid off significantly — miscommunication was virtually eliminated by the final sprints.

*Looking back – Key learnings across the project:*

- Starting with a clear MVP definition earlier would have helped focus the first sprints. The shift to agile milestone planning after Sprint 1 was the right call and should be adopted from the start in future projects.
- The move from ZHAW GitHub to public GitHub in Sprint 1 was a turning point for CI/CD stability. Infrastructure decisions like these should be evaluated critically before Sprint 1 rather than corrected later.
- Clearly defining API endpoints between frontend and backend, introduced as a resolution in Sprint 2, was one of the most impactful process improvements. Miscommunication dropped significantly from Sprint 3 onward and was virtually eliminated by the final sprints.
- Rotating PR reviewers per week, introduced in Sprint 3, created accountability without overburdening individuals. The practice matured over time and by Sprint 4 the reviewers consistently covered all incoming pull requests.
- The ADR documentation process, where the person who raises a point also documents the ADR, took a sprint to establish but led to consistent architectural documentation by Sprint 5.
- Handling team absences and handovers needs to be addressed proactively. The delayed handover in Sprint 5 due to a health-related absence showed that the project lead should track and accompany such situations earlier rather than waiting for the last moment.
- Story hygiene was a recurring topic across multiple sprints, from outdated Jira tasks in Sprint 2, to missing story comments in Sprint 5, to the resolution that all stories must be completed by Wednesday evening before a Friday meeting. Establishing clear update deadlines from Sprint 1 would have saved repeated discussions.
- Introducing a "Discussed" status for newly created tasks in Sprint 4 solved the problem of unassigned stories falling through the cracks, a simple but effective process fix.
- Manual testing was underestimated for most of the project. Automated tests were run consistently, but deliberate manual testing was only formally introduced in Sprint 5. In future projects, manual testing should be part of every sprint from the start.
- A larger team of eight people requires clear structures, roles and processes to function well. The first sprints were challenging from a coordination perspective, but the combination of fixed meeting cadence, rotating responsibilities and clear documentation culture allowed the team to find its rhythm by mid-project.


*Notes taken by Simon | 02.06.2026*