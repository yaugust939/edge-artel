# EDGE AI ARTEL OS
## Concept for digital infrastructure supporting self-governance and spaces

Status: working concept v0.1, 26 December 2026. **The software has not been implemented.** This document describes purpose, boundaries, scenarios and architectural requirements; module names are not a claim that functions, repositories, a licence or a supplier exist.

Basis: EDGE-ARTEL Manifesto 1.0 (VII, VIII, XVIII-B, XVIII-E); regulations 02, 04, 06; project architecture.

## 1. Purpose

EDGE AI ARTEL OS is a proposed open, modular infrastructure to help EDGE-ARTEL communities and residences carry out daily work without replacing human judgement with blind trust in a platform.

The system should reduce routine work (registers, bookings, tasks, document search, drafting); make decisions transparent (who decided, on what basis, when reviewed); connect people, spaces, assets, projects and money without conflating rights; allow a local node to operate autonomously and export its data on exit; and use AI as an assistant with explainable recommendations and mandatory human review.

**Boundaries:** the OS is not an authority, does not make significant decisions autonomously and does not replace a contract, charter, accounting or public system. A system record does not create ownership, a legal vote or an investment obligation.

## 2. Users and access roles

Access is granted on a least-privilege basis; one account may hold several roles.

| Role | Main tasks | Limits |
|---|---|---|
| Community participant | Profile, consents, bookings, tasks, requests | Sees only permitted information |
| Resident | Access to a residence, bookings, programme participation | No access to others' personal data |
| Module operator | Resource records, inventory, requests, incidents | Within their module |
| Circle lead | Mandate, tasks, decisions, reporting | Budget limit and mandate term |
| Coordinator / secretary | Minutes, registers and calendar | Does not decide for the circle |
| Finance officer | Contributions, expenses, funds, reports | Cannot change rights or rules alone |
| Data responsible person | Data map, access, requests, incidents | Does not view content beyond necessity |
| Node administrator | Deployment, backups, updates | Does not acquire community authority |
| Partner | Signed contracts, requests, reporting | Does not see participants' personal data |
| Guest | Visit registration, limited view | Access only through a host |
| Reviewer / auditor | Read journals and reports | Does not edit data without a separate mandate |

Administrator and developer rights do not equal community rights. An administrator cannot secretly change rules, votes or financial records; significant actions are logged.

## 3. Principles

1. **Local autonomy.** A node can operate without external networks or a central server. Federation is an optional layer, not a prerequisite.
2. **Data minimisation.** Only data needed for a stated purpose is collected, with retention and deletion set in advance.
3. **Transparent decisions.** A decision stores its basis, authority, objections, review date and appeal route.
4. **Separate entities.** Space, asset, labour, capital, fund and income are distinct records with distinct rights.
5. **Human accountability.** AI assists but does not decide admission, sanctions, exclusion, payment or allocation of rights for people.
6. **Right to exit.** Export in documented formats, no vendor lock-in and the ability to move data and continue autonomously.
7. **Accessibility.** A clear interface, keyboard and screen-reader support, RU/EN and understandable error messages.
8. **Open code under a separate licence.** The licence is chosen explicitly; openness does not remove change control.

## 4. Scenarios

**Joining and roles.** A person applies, learns the rules and completes a trial; an authorised circle records status and consents. The system shows which rights open and what data is required.

**Spaces and bookings.** A participant sees resource rules, available slots and compatibility limits and receives a confirmation or a clear refusal. An urgent safety restriction applies immediately and is logged.

**Proposals and decisions.** A participant submits a proposal; the system shows which circle decides and what deadlines and materials apply. After a decision, the basis, objections, review date and responsible person are recorded.

**Tasks and projects.** A team receives a task, deadline, owner and resource links. Results and lessons are kept; unfinished tasks do not disappear when a participant leaves.

**Assets and inventory.** An operator maintains the resource card, condition, access and repairs. The system does not create ownership or replace accounting.

**Contributions, expenses and funds.** The finance officer records authorised transactions, budgets and reports. A contribution record is not an investment agreement.

**AI assistant.** A user asks a question based on community documents; the assistant finds passages and prepares a summary or draft with sources. A human decides. The assistant has no access beyond its permission.

**Incident and request.** A complaint or problem report is logged, routed to a responsible person, tracked against response deadlines, and separated from general journals where personal data is involved.

**Node exit.** An administrator exports data and settings in open formats, disconnects federated exchanges and receives a list of outstanding obligations. Export does not delete data without a separate decision.

## 5. Architecture

### 5.1. Logical layers

1. **Local node core** — database, authentication, roles, audit log, settings, backups.
2. **Functional modules** — the contours below, enabled as needed and each with an owner.
3. **AI assistant layer** — access to permitted documents through a controlled interface, request logging and human review.
4. **Integration layer** — calendar, chat, payment and accounting systems, equipment access and sensors through APIs and explicit consent.
5. **Node exchange layer** — optional federation protocols for knowledge exchange, visiting residencies and joint projects without a single central data store.

### 5.2. Modules and requirements

| Module | First-version scope | It does not |
|---|---|---|
| **PEOPLE & ROLES** | Participants, roles, statuses, consents, mandates, access map | Reveal unnecessary data or sell votes |
| **GOVERNANCE** | Proposals, discussions, minutes, decision register, appeals | Make a vote legally valid |
| **SPACE** | Sites, rooms, resources, bookings, compatibility limits and quiet hours | Override safety rules or owner rights |
| **ASSETS** | Inventory, responsible people, repairs, equipment access, incidents | Treat a record as a legal title |
| **PROJECTS** | Initiatives, tasks, teams, deadlines, results, attachments | Appropriate participants' authorship |
| **CAPITAL** | Contributions, obligations, reserves, change history | Act as a contract or security |
| **INVEST** | Investment projects, risk disclosure, rights, reporting | Promise returns or execute trades |
| **FUNDS** | Earmarked funds, budget allocations, limits, authorisation | Create a legal entity automatically |
| **YIELD** | Actual results, distributions, reconciliations | Replace accounting records |
| **ECOSYSTEM & GOV** | Partners, local requests, regulatory duties, contracts | Replace public procedures |

### 5.3. Conceptual data model

Entities include Person / Role / Mandate / Consent; Space / Resource / Booking / Restriction; Proposal / Decision / Objection / Appeal; Task / Project / Deliverable; Asset / Incident / Maintenance; Contribution / Fund / Expense / Distribution; Partner / Request / LocalProject; Document / Version / Licence; and AIRequest / AIResponse / Review.

Identifiers, versions and source references are mandatory for records affecting rights and money. Personal data is separated from statistics and journals.

## 6. First version: minimum useful scope

Version 0.1 should not implement all ten modules at once. The proposed MVP covers participant and role register, statuses, consents and mandate map; spaces, resources, calendar, limits and confirmations; simple tasks, owners, deadlines and results; a decision register (proposal, discussion, decision, basis, review date); a basic document-search and drafting AI assistant with source references, human review and an off switch; and audit logging, backup and export from day one.

Economy, investment, federation and sensors come later, after validating the MVP at one node. Even in the MVP a user must see what data is collected and why.

## 7. AI layer

### Permitted tasks
Searching community documents and regulations; classifying requests and proposals; preparing draft answers, minutes or agendas; identifying missed deadlines and obligations; analysing resource consumption using anonymised or permitted data; translating drafts between RU and EN marked “requires review”.

### Prohibited uses
Covert surveillance, rating people or profiling beliefs; autonomous decisions on admission, sanctions, exclusion, payment or allocation of rights; impersonation and falsification of voice, video or images; transferring personal or sensitive data to external models without a lawful basis and contractual terms; access beyond role and consent.

### Assistant requirements
Every response cites documents or explicitly says there is no confirmation. Recommendations explain their basis and do not present probability as fact. Requests, responses and human decisions are logged sufficiently for review. An immediate stop/disable control exists; roles and limits are set in advance. For significant decisions, a mandated person confirms the outcome in the system or in writing. Assistant errors are corrected through feedback without erasing history.

Local AI is preferred, but an external service is permitted after reviewing applicable law, processing terms, cross-border transfer, security and migration options.

## 8. Security, data and access

Data minimisation based on the node's data map; role-based and need-to-know access; encryption of channels and backups; account protection and regular updates; an audit log of logins, role changes, bookings, decisions, financial records, exports and administrator actions; scheduled backups with tested restoration; retention and deletion or anonymisation; export for participants and nodes; incident logging, containment, investigation and notification within legally required periods. Data is not sold or used for advertising profiles. Administrator and developer access is restricted to technical necessity and logged. Production changes are versioned and traceable.

## 9. Non-functional requirements

Operation without a permanent external network and predictable synchronisation; open export formats, no lock-in and self-hosting; documented APIs and data portability between nodes; accessible interfaces and plain language in RU/EN; observability through logs and error metrics without tracking people; modular delivery; a code licence chosen before publication; dependency and vulnerability management.

## 10. Roadmap and validation

| Stage | Content | Exit criterion |
|---|---|---|
| 0. Discovery | Scenarios, participant interviews, data and rights map, product owner | Approved MVP requirements and owner |
| 1. Prototype | Data skeleton, sign-in, roles, resources, bookings, decision log | An end-to-end community scenario works in a test environment |
| 2. MVP pilot | One node, limited users, feedback | No critical incidents; data exports; users understand the rules |
| 3. Expansion | Tasks, assets, AI search, basic finance | Separate risk assessment and community approval |
| 4. Federation | Exchange between nodes and portability | Two-node pilot and exit test without data loss |

**MVP acceptance criteria:** a clear data map; reviewed roles and access; audit log; backup and restoration; export; AI can be disabled; no hidden ratings; documentation and an incident plan.

## 11. Risks and measures

| Risk | Measure |
|---|---|
| The system becomes a control tool | Prohibit covert surveillance, minimise data, require human review, logging and appeal |
| AI confidently errs | Source references, uncertainty labels, human review, restricted authority |
| Dependence on one administrator or supplier | Documented export, local hosting, backups, several trained people |
| Feature overload | An MVP of 4–6 contours, phased expansion, modules declined when unnecessary |
| Data leak | Encryption, need-to-know access, retention limits, incident plan |
| A record is mistaken for a legal right | Explicit interface caveats, separated entities, contracts kept separate |

## 12. Open questions

Product owner and architecture owner; budget, team and schedule; technology stack, hosting and deployment model; code licence and contribution rules; which external services are permitted and on what terms; the data-responsible person and consent handling; MVP module set and stop criteria; accessibility and language requirements; federation protocol and compatibility.

## 13. Minimum acceptance criteria for the concept

- [ ] Module names are described as architecture, not finished software.
- [ ] Rights of people, administrators and AI are separated.
- [ ] AI does not make significant decisions autonomously.
- [ ] An export and node-exit route exists.
- [ ] Data, security and incidents are documented before development.
- [ ] The MVP is limited and testable at one node.
