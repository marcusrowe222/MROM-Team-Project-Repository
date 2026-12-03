# Spinlog: Final Design Report

## Table of Contents

1. [Team Names, Advisor, and Project Abstract](#1-team-names-advisor-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names, Advisor, and Project Abstract

**Project:** Spinlog

**Team members:** Marcus Rowe (rowems@mail.uc.edu), Owen Mueller (muelleor@mail.uc.edu)

**Advisor:** Prof. Seokki Lee

**Abstract** :

> Spinlog helps vinyl collectors catalog records, track what a collection is worth, and log plays. A phone app adds records by barcode or by hand and charts daily value from nightly Discogs prices. Tapping an NFC tag on a record sleeve logs a play through an ESP32 reader. A FastAPI and PostgreSQL backend runs on a team computer.



---

## 2. Project Description

Summary: [Project-Description.md](Project-Description.md) (original three-phase vision). The scope of the first release is fixed in [Requirements_Document.md](Requirements_Document.md), section 2:

- In scope: phone app for the collection (add, filter, search, edit, soft remove, value over time); NFC play logging with tag linking, reader setup, and offline taps; nightly Discogs pricing.
- Out of scope: real-time audio play tracking, sharing, selling, app-store publishing.

---

## 3. User Stories and Design Diagrams

- [Requirements Document](Requirements_Document.md) ([PDF](Requirements_Document.pdf))
- [Technical Specification](Technical_Specification.md) ([PDF](Technical_Specifications.pdf))
- [Test_Plan.md](Test_Plan.md)

### 3.1 User stories
[User_Stories.md](User_Stories.md) ([PDF](User_Stories.pdf)). Stories US-01 to US-05 feed the requirements.

### 3.2 Design diagrams and conventions

**D0 block diagram**

![Spinlog D0 block diagram](Design_Diagrams/images/D0_Block_Diagram.png)

**D1 data model**

![Spinlog D1 data model](Design_Diagrams/images/D1_Data_Model.png)

Other diagrams and documents:

| Level | Document | Other diagrams |
|---|---|---|
| D0 | [D0_High_Level_Design.md](Design_Diagrams/D0_High_Level_Design.md) ([PDF](Design_Diagrams/D0_High_Level_Design.pdf)) | Data flow [A](Design_Diagrams/images/D0_Data_Flow_Diagram_A.png), [B](Design_Diagrams/images/D0_Data_Flow_Diagram_B.png), [C](Design_Diagrams/images/D0_Data_Flow_Diagram_C.png) |
| D1 | [D1_Detailed_Design.md](Design_Diagrams/D1_Detailed_Design.md) ([PDF](Design_Diagrams/D1_Detailed_Design.pdf)) | |
| D2 | [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md) ([PDF](Design_Diagrams/D2_Detailed_Design.pdf)) | [C1 session state machine](Design_Diagrams/images/D2_C1_Session_State_Machine.png), [C6 refresh token lifecycle](Design_Diagrams/images/D2_C6_Refresh_Token_Lifecycle.png) |

Conventions legend: [D2_Conventions_Legend.png](Design_Diagrams/images/D2_Conventions_Legend.png). Editable sources are in [Design_Diagrams/drawio](Design_Diagrams/drawio).

### 3.3 Components

| ID | Component | Purpose |
|---|---|---|
| C1 | Client App Frontend | React Native phone app: library, value chart, play counts, barcode scan, reader setup. |
| C2 | NFC Reader Device | ESP32 that reads a tag UID, reports the tap, and shows the result on a light. |
| C3 | Plays | Records each play exactly once, from the reader or by hand. |
| C4 | Valuation | Nightly job that stores one Discogs price snapshot per release per day. |
| C5 | Collection | Records, filters, barcode lookup, link sessions, value history. |
| C6 | Authentication | Sign-in through the identity provider; session, refresh, and pairing tokens. |
| C7 | Database | PostgreSQL storage for users, devices, records, tags, plays, snapshots. |

External systems: E1 NFC tag, E2 identity provider, E3 Discogs.

### 3.4 Traceability matrix

Canonical IDs are the **REQ/NFR/CON** IDs from the Requirements Document. D2 section 4 still uses **FR-xx** for the same requirements; FR-n = REQ-n for n = 01 to 12. Test case IDs are those used in Technical Specification section 6.

| Req | Statement (short) | Design element (component and document) | Test |
|---|---|---|---|
| REQ-01 | Add record from Discogs barcode match or by hand | C1, C5, C7; POST /records, /records/manual, GET /releases/lookup; D2 2.4; D0 I7, I14 | TC-01 |
| REQ-02 | List, filter, keyword search, total count | C5; GET /records; D2 2.4 | TC-02 |
| REQ-03 | Edit condition/notes; soft remove keeps past totals | C5, C7; PATCH/DELETE /records/{id}; D1 s2 | TC-03 |
| REQ-04 | Daily value from newest snapshot on or before each day | C4, C5, C7; GET /value-history; D2 2.3, 2.4 | TC-04 |
| REQ-05 | Exactly one play per tap; retries and 10 s double taps ignored | C2, C3, C7; POST /taps; D1 s3, s5; D2 2.2 | TC-05 |
| REQ-06 | Reader queues 100 taps in flash, resends with same IDs | C2; D2 2.2 | TC-06 |
| REQ-07 | Tag linking only in a 2-minute link session; not a play | C3, C5, C7; /link-sessions, /tags; D2 2.4 | TC-07 |
| REQ-08 | Pair reader over Bluetooth; reject after revoke | C1, C2, C6; /devices; D0 I5, I16; D2 2.5 | TC-08 |
| REQ-09 | Play count and last-played date | C5, C7; GET /records | TC-09 |
| REQ-10 | Log a play by hand | C1, C3; POST /plays (proposed) | TC-10 |
| REQ-11 | Sign in, 15-min session, 30-day rotating refresh, sign out | C1, C6, C7; /auth/*; D2 2.5 | TC-11 |
| REQ-12 | Only the signed-in collector's data; refuse and log others | C5, C6, C7; user_id scoping; D2 s3 | TC-12 |
| NFR-01 | Reader light within 2 s | C2, C3; D1 s3 | TC-13 |
| NFR-02 | 1,000 records/user, under 20 users | C5, C7; 409 limit_reached | TC-14 |
| NFR-03 | TLS 1.2+ | all interfaces; deferred for demo | TC-15 |
| NFR-04 | Discogs limits and terms | C4, C5; I14, I15 | TC-16 |
| NFR-05 | Only token hashes stored | C6, C7 | TC-17 |
| NFR-06 | Failures visible to user and team | D2 2.6 | TC-18 |
| NFR-07 | Later team can run and extend | D2 2.6, s3 | TC-19 |
| NFR-08 | Reader plus tags under $20 | C2; D0 s6 | TC-20 |
| CON-01 | 1,000 records minimum | C5 paging | TC-21 |
| CON-02 | Hardware under $20 | C2 | TC-22 |
| CON-03 | TLS 1.2+ for user data | all interfaces | TC-23 |
| CON-04 | Personal funds | hosting and stack choices | TC-24 |

Reverse check (no orphan design elements): D2 section 4.3. Spec matrix: [Technical_Specification.md](Technical_Specification.md), section 6.

---

## 4. Project Tasks and Timeline

- Task list: [Tasklist.md](Tasklist.md) (T1 to T12, split between Marcus and Owen)
- Milestones, timeline, and effort matrix: [Planning PDF](Planning/Task%20List_Milestones_Timeline_Effort%20Matrix.pdf)

| Milestone | Document | Status |
|---|---|---|
| User stories | [User_Stories.md](User_Stories.md) | Complete |
| D0 high level design | [D0_High_Level_Design.md](Design_Diagrams/D0_High_Level_Design.md) | Complete |
| D1 detailed design | [D1_Detailed_Design.md](Design_Diagrams/D1_Detailed_Design.md) | Complete |
| D2 detailed design | [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md) | Complete |
| Requirements document | [Requirements_Document.md](Requirements_Document.md) | Complete |
| Technical specification | [Technical_Specification.md](Technical_Specification.md) | Complete |
| Test plan | [Test_Plan.md](Test_Plan.md) | Complete |
| Ethics and responsible-use statement | [Ethics_Statement.md](Ethics_Statement.md) | Complete |
| Task list | [Tasklist.md](Tasklist.md) | Complete |
| Draft presentation and advisor feedback | [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) | Complete |

Planned build phase: January 2027, ending with a live Expo demo. 

---

## 5. ABET Concerns Essay

 [Constraints_Essay.md](Constraints_Essay.md) (social, economic, security)\
 [Ethics_Statement.md](Ethics_Statement.md) (privacy, security, licensing, AI use).

## 6. PPT Slideshow

- [Spinlog_Final_Presentation.pptx](Presentation/Spinlog_Final_Presentation.pptx) 
- [Run sheet](Presentation/Run_Sheet.md)
- [Advisor feedback record](Presentation/Advisor_Feedback.md)
---

## 7. Self-Assessment Essays

Marcus Rowe:

I’ve grown this semester through all of the details I’ve had to think about that I wouldn’t usually. I would never plan to the depth that we do in this class by myself, so I learned a lot about authentication and hosting that I’ve never heard before. A decision I’m proud of is the decision to use an ESP32 for the reader device. I think this will work well for the NFC reading, and more importantly it’s expandable to any future additions we may want. 

What I would make differently is I want to eventually have a device that functions have a physical version of a spotify tracker. Right now we only have plans to manually tap each album and that doesn’t say anything about the songs or lengths you listen to. I want to have a device that automatically detects the song and tracks it without you having to do anything except play the record. The least certain part of the design is authentication currently. We don’t have a provider chosen and haven’t implemented anything yet, so our entire authentication pipeline could just be wrong when we start building it and we’ll have to correct it. 


Owen Mueller:

This semester, I got better at doing design work before writing any code. On earlier projects I usually started building and let the structure build from there. On this project, I spent more time mapping out features, data flow, and what each part of the app needs to be done first. That made the scope clearer and showed me which parts were riskier.

The decision I am most proud of is focusing on the collection side of the app instead of real time play tracking. Real time tracking would have brought in more hardware integration and live analytics, which would have stretched the project past what we could complete in the time given. The tradeoff is that we cannot give statistics for each individual song, only for a whole album/record. I think it was the right call for this project, but something I would want to do differently in the future is add that listening device. 

The least certain parts of the design, for me, are the ESP device integration. While Marcus has experience with an ESP device, I do not have any experience. So I do not know for sure how the NFC reader will behave in practice, how reliable it is, and how much debugging it will take. 

---

## 8. Professional Biographies

- [Marcus Rowe](Marcus_Rowe_Professional_Biography_.md)
- [Owen Mueller](Professional_Biography_Owen_Mueller.md)

---

## 9. Budget

Expenses to date: No items have been purchased yet. 

Donated items: No items have been donated yet. 

Planned hardware cost (NFR-08 target under $20 for the reader and tags)

Development is self-funded (CON-04).

---

## 10. Appendix

### 10.1 References
- Discogs API documentation and terms: https://www.discogs.com/developers
- OAuth 2.0 with PKCE
- PostgreSQL: https://www.postgresql.org/
- Python: https://www.python.org/
- psycopg 3: https://github.com/psycopg/psycopg
- SQLAlchemy: https://github.com/sqlalchemy/sqlalchemy
- FastAPI: https://github.com/fastapi/fastapi
- Pydantic: https://github.com/pydantic/pydantic
- Uvicorn: https://github.com/Kludex/uvicorn
- React Native: https://github.com/facebook/react-native
- ESP-IDF: https://github.com/espressif/esp-idf
- esptool: https://github.com/espressif/esptool
- Docker Engine: https://github.com/moby/moby
- PN532 driver (jef-sure/pn532): https://components.espressif.com/components/jef-sure/pn532/versions/0.8.2/readme

### 10.2 Repository
- https://github.com/marcusrowe222/MROM-Team-Project-Repository
- Final tag: `cs5001-final`

### 10.3 Meeting notes
- 16 Nov 2026 advisor meeting: [Advisor_Feedback.md](Presentation/Advisor_Feedback.md)

### 10.4 Evidence of 45 hours per member

- [Marcus Rowe notebook](notebooks/rowe_notebook.md)
- [Owen Mueller notebook](notebooks/mueller_notebook.md)
