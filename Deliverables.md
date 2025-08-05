# Deliverable 1 – Movie Reviews (Project Definition)

## 1  Introduction  

Movie Reviews is a lightweight web application where people can publish short opinions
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

### 3.1 Functional Requirements (FR) – MoSCoW Prioritisation  

| Code | Requirement (exact wording) | Priority |
|------|----------------------------|----------|
| FR1  | IF the user enters incorrect credentials during login THEN THE system SHALL display an authentication error message | Must |
| FR2  | WHILE a user is on the movie details page THE system SHALL display the most recent reviews for that movie | Must |
| FR3  | IN CASE the "Watch Again" action IS INCLUDED THE Movie Reviews application SHALL PROVIDE the user WITH THE ABILITY TO mark a movie as a favorite indicating their appreciation for the movie | Must |
| FR4  | AFTER a user submits a new review THE system SHALL update the movie's review list with the new entry | Must |
| FR5  | THE Movie Reviews application COULD display information about its developers | Could |
| FR6  | THE web application SHALL support user authentication including sign-up functionality | Must |
| FR7  | THE system SHOULD display the most recent news first on the news page | Should |
| FR8  | THE web application COULD PROVIDE THE users WITH THE ABILITY TO edit their profile information | Could |
| FR9  | THE Movie Reviews application SHALL update movie reviews in the database | Must |
| FR10 | THE Movie Reviews application SHALL display all movies | Must |
| FR11 | THE Movie Reviews application shall display a basic signup page | Must |
| FR12 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO delete a movie review | Should |
| FR13 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO update a movie review | Should |
| FR14 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO create a movie review | Should |
| FR15 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO login to the application | Must |
| FR16 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO logout from the application | Must |
| FR17 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO search movies by name | Must |
| FR18 | THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO search movies by semantic similarity | Should |
| FR19 | THE Movie Reviews app COULD be able to read a valid credit card from a branch's dataphone | Could |



### 3.2 Non-Functional Requirements (NFR)  

| Code | Category | Requirement | Acceptance Criterion |
|------|----------|-------------|----------------------|
|NFR-01| Performance | **User authentication shall complete within 5 seconds under normal conditions.** | 90 % of login attempts measured over 1 hour are ≤ 5 s round-trip |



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

