# Deliverable 1 – Movie Reviews (Project Definition)

## 1  Introduction  

Movie Reviews is a lightweight web platform where people can publish short opinions
about classic and contemporary films, discover new titles, and follow other users’
recommendations.

### 1.1  Product perspective  
Movie Reviews is a **self-contained, small-footprint** solution built with Django 5 and
Bootstrap 5.  
The codebase is intentionally compact (≈ 600 LOC) so it can be deployed, audited, and
extended quickly.

* **Deployment context**  Runs in any Python 3.12 container (Docker or local venv).  
* **Interfaces**  HTTP/REST for data; responsive HTML + CSS for users.  
* **External services (future)**  Amazon S3 for media storage and OpenAI (ChatGPT) for
  smart recommendations.  
* **Resource footprint**  < 200 MB RAM and < 50 MB disk on a small cloud VM.  
* **Data scope**  Only public movie data and non-sensitive user reviews are stored.  

### 1.2  Product functions  
* List all movies.  
* Show details with poster and description.  
* Register / log-in / log-out.  
* Add **one** review per user & movie.  
* Edit or delete own review.  
* Search by title.  
* (Future) Ask ChatGPT for a quick film summary.  

### 1.3  User characteristics  
The main audience is casual movie enthusiasts who want a simple place to browse films
and share opinions. The site is readable at English B1-B2 level and follows WCAG AA
contrast guidelines for accessibility.

### 1.4  Limitations  
* **Security**  No personal data beyond login credentials; CSRF is always enabled.  
* **Connectivity**  The app needs internet only for package install; core features work
  offline in local deployments.  
* **Scope**  Only movies and text reviews—no ratings, genres, or payments in this
  release.  
* **Performance**  Designed for ≤ 50 concurrent users with < 1 s median page load.  

---

## 2  References  

| # | Source | Short note |
|---|--------|------------|
|1 | **Django Generic Views** – docs.djangoproject.com | Base for `ListView` / `DetailView` |
|2 | **Bootstrap 5 Components** – getbootstrap.com | UI styling |
|3 | **ISO/IEC/IEEE 29148** | Requirements-engineering guidance |
|4 | **WCAG 2.1 – Contrast AA** | Accessibility target |
|5 | **OpenAI Chat Completions API** | Planned AI add-on |
|6 | **AWS S3 – Getting Started** | Future media storage |
|7 | **Pillow ≥ 10.0 Docs** | Required by `ImageField` |
|8 | **PEP 8 Style Guide** | Coding conventions |
|9 | **Django CSRF Protection** | Built-in security |
|10| **GitHub Markdown / Wiki Syntax** | Documentation format |

---

## 3  Specific Requirements  

> The requirements follow ISO/IEC/IEEE 29148.  
> **Functional (FR)**, **Usability (UR)**, **Logical Data (LDR)**, and **Design
> Constraints (DC)** are in separate tables for easy traceability.

### 3.1  Functional Requirements (FR) – MoSCoW Prioritisation  

| Code | Requirement | Priority |
|------|-------------|----------|
|FR1  | The system **shall show** a clear error message when a login attempt fails. | Should Have |
|FR2  | The system **shall display** the most recent reviews on the home page. | Could Have |
|FR3  | A logged-in user **shall mark** a movie as favourite. | Could Have |
|FR4  | After any change, the system **shall refresh** the list of reviews without a full page reload. | Could Have |
|FR5  | The site **shall include** an “About the Developers” information section. | Could Have |
|FR6  | New visitors **shall register** an account (sign-up). | Should Have |
|FR9  | A logged-in user **shall update** (edit) an existing review stored in the database. | Could Have |
|FR10 | The app **shall list** all movies available in the catalogue. | Must Have |
|FR11 | The system **shall provide** a basic registration page with minimal required fields. | Should Have |
|FR14 | A logged-in user **shall create** a new textual review for a selected movie. | Should Have |
|FR15 | Users **shall log in** with their credentials. | Should Have |
|FR16 | Users **shall log out** and end their session. | Could Have |
|FR17 | Visitors **shall search** for movies by exact or partial name. | Must Have |
|FR18 | Visitors **could search** for movies using semantic similarity (AI-based). | Could Have |
|FR19 | *Reading a credit card from a physical POS terminal* – **out of scope**. | Won’t Have |

*(Numbers follow the original MoSCoW board; skipped numbers are unused.)*

### 3.2  Usability Requirements (UR)  

| Code | Requirement | Metric |
|------|-------------|--------|
|UR-01| Pages **shall load** in < 1 s on a 10 Mbps connection. | Lighthouse ≥ 90 |
|UR-02| Colour contrast **shall meet** WCAG AA ≥ 4.5 : 1. | Automated audit pass |
|UR-03| All buttons **shall include** `aria-label` attributes. | axe DevTools 0 violations |
|UR-04| Site **shall be** fully usable on 360 × 640 px screens. | No horizontal scroll |
|UR-05| Forms **shall focus** the first invalid field on error. | User test success |

### 3.3  Logical Database Requirements (LDR)  

| Code | Requirement |
|------|-------------|
|LDR-01| A **Movie** has *id*, *title*, *description*, *image_path*, *url*. |
|LDR-02| A **Review** stores *id*, *movie_id (FK)*, *user_id (FK)*, *text*, *created_at*. |
|LDR-03| `Movie.title` **shall be unique** and indexed. |
|LDR-04| One user **may write** max 1 review per movie (`unique_together`). |
|LDR-05| Images **shall not exceed** 2 MB; larger uploads are rejected. |

### 3.4  Design Constraints (DC)  

| Code | Constraint |
|------|------------|
|DC-01| Code **shall follow** PEP 8 and use pre-commit hooks. |
|DC-02| CSRF middleware **shall stay** enabled site-wide. |
|DC-03| Licence **shall be** MIT to encourage reuse. |
|DC-04| Only open-source packages **may be** added without prior approval. |
|DC-05| Deployment **shall run** on any Python 3.12 container (Docker/VM). |

---

## 4  Video  

*URL will be added here (5 – 7 min; all members appear).*

---

## 5  Project Management  

* Requirements are tracked as GitHub Issues and linked to commits.  
* Weekly progress reports are recorded in `/wiki/Weeklies/`.  
* Retrospectives follow a *Continue / Start / Stop* format in `/wiki/Retrospectives.md`.  
* Additional deliverables (diagrams, code reviews) are stored as separate wiki pages.  

---
