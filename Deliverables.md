<!-- Click each summary to expand/collapse a full deliverable. -->

<details>
  <summary><strong>Deliverable 1 – Movie Reviews (Project Definition)</strong></summary>

# Deliverable 1 – Movie Reviews (Project Definition)

## 1  Introduction  

### 1.1  Product perspective  
Movie Reviews is a lightweight web application where people can publish short opinions
about classic and contemporary films, discover new movies, and follow other users’
recommendations. Movie Reviews is a solution built with Django 5 and
Bootstrap 5.  
The codebase is intentionally compact (≈ 600 LOC) so it can be deployed, audited, and
extended quickly.

* **Deployment context (future)**  Runs in any Python 3.12 container (Docker or local venv).  
* **Interfaces**  HTTP/REST for data; responsive HTML + CSS for users.  
* **External services (future)**  OpenAI (ChatGPT) for smart recommendations.  
* **Resource footprint**  < 200 MB RAM and < 50 MB disk on a small cloud VM.  
* **Data scope**  Only public movie data and non-sensitive user reviews are stored.  

### 1.2  Product functions  
* List all movies.  
* Show details with poster and description.  
* Register / log-in / log-out.  
* Add reviews.  
* Edit or delete own review.  
* Search by title.  
* Search by topic.  

### 1.3  User characteristics  
The main audience is casual movie enthusiasts who want a simple place to browse films
and share opinions. 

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

### 3.1 Functional Requirements (FR)  

| ID   | Requirement (exact wording) | Priority |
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

### 3.2 Usability requirements

| ID    | Requirement |
|------|-------------|
| US-01 | The web app shall be consistent in all its visual structure, using the same style and color palette. |
| US-02 | The web app shall load quickly in any device connected to a stable internet connection. |
| US-03 | The web app should provide clear feedback when actions are taken like add or delete a habit to confirm that the action was successful. |
| US-04 | The web app should control errors giving clear and useful error messages. |
| US-05 | The web app should create a habit within 2 seconds under normal load conditions. |


---

### 3.3 Logical Database Requirements (LDR)

| ID     | Requirement |
|--------|-------------|
| LDR-01 | A **Movie** has **id**, **title** (max_length=100), **description** (max_length=250), **image_path** (upload_to='movie/images/'), **url** (optional). |
| LDR-02 | A **Review** stores **id**, **movie_id (FK → Movie)**, **text** (max_length=100), **created_at** (auto_now_add=True), **watch_again** (boolean). **Do not include user_id for now.** |
| LDR-03 | `Movie.title` **shall be unique** and indexed. |
| LDR-04 | One user **may write** max 1 review per movie (`unique_together` on *(user_id, movie_id)*). **Deferred until user_id is added.** |
| LDR-05 | Images **shall not exceed** 2 MB; larger uploads are rejected at upload/validation time. |

> Nota de estilo (opcional): en Django se recomienda `snake_case` → `created_at`, `watch_again`. Si ya existen campos `date` o `watchAgain`, renómbralos cuando sea conveniente.

### 3.4  Design Constraints (DC)  

| ID | Constraint |
|------|------------|
|DC-01| Code **shall follow** PEP 8 and use pre-commit hooks. |
|DC-02| CSRF middleware **shall stay** enabled site-wide. |
|DC-03| Licence **shall be** MIT to encourage reuse. |
|DC-04| Only open-source packages **may be** added without prior approval. |
|DC-05| Deployment **shall run** on any Python 3.12 container (Docker/VM). |
|DC-06| The site is readable at English B1-B2 level and follows WCAG AA contrast guidelines for accessibility. |

---

## 4  Video  

<!-- ===== wiki/Video-Script-Dialogue.md ===== -->
## MovieReviews – 4-Minute Video Script  

---

## 0:00-0:15 – Opening & Project Name
**Paola:** *Hi, we’re excited to present **MovieReviews*** – a fresh take on discovering great films.  
**José:** *Think of it as the simplest place to browse movies and share bite-sized reviews.*

---

## 0:15-1:00 – Problem / Opportunity / Need
**Paola:** *Movie lovers waste time hopping between cluttered sites that mix ads, spoilers, and endless ratings.*  
**José:** *They just want quick, reliable opinions and an easy way to decide what to watch next.*  
**Paola:** *Our opportunity is clear: give fans a lightweight hub focused on concise, trustworthy reviews.*  

---

## 1:00-1:15 – Team Introduction
**José:** *We’re a two-person team:*  
&nbsp;&nbsp;• *Paola Vallejo – Product & UX*  
&nbsp;&nbsp;• *Jose Duque – Backend & DevOps*  
**Paola:** *Together we keep the codebase lean, the UI clean, and deployments effortless.*

---

## 1:15-2:15 – Proposed Solution / Value Proposal
**José:** *MovieReviews is a service for movie enthusiasts who need to discover and read reviews conveniently. It is called MovieReviews*  
**Paola:** *And is a web app that allows users to search for and access movie reviews. Unlike other movie search plaftforms, our service offers an intutitive and comprehensive interface that makes it easy to find detailed information and critic reviews.* 

---

## 2:15-3:45 – Top 12 Functional Requirements (Rapid-Fire Format)
**Paola (Must haves):**  
1. *Secure sign-up, login, and logout*  
2. *Full movie catalog always visible*  
3. *Search movies by name on the fly*  
4. *Detail page shows the latest reviews first*  
5. *Submit a review and watch it appear instantly*  
6. *Authentication errors display clear feedback*  

**José (Should / Could):**  
7. *Edit or delete your own review*  
8. *Mark favorites with “Watch Again”*  
9. *News page lists updates newest-to-oldest*  
10. *Profile editing (future)*  
11. *Semantic search by similarity (future)*  
12. *Admin dashboard to manage content*  

*(Each item appears as a quick on-screen graphic while spoken.)*

---

## 3:45-4:00 – Call to Action & Closing
**Paola:** *We’re now coding Sprint 1 and inviting early testers.*  
**José:** *Check the repo, star it, and tell us which feature you want next.*  
**Both:** *Thanks for watching – and happy movie hunting with **MovieReviews**!*  

---

</details>

<details>
  <summary><strong>Deliverable 2: Solution Design + Functionality Preview</strong></summary>

# Deliverable 2: Solution Design + Functionality Preview

> **Repository:** https://github.com/paolavallejo/MovieReviews_PI1_20252  
> **Wiki:** https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki

---

## 1. Architecture & Data

### 1.1 Deployment Diagram
**(Insert UML Deployment Diagram here – draw.io/Lucidchart/GenMyModel)**

**Nodes & Technologies**
- **Client (Browser)**: Chrome/Firefox/Edge  
- **Web Server / Reverse Proxy**: Nginx 1.24  
- **App Server**: Gunicorn 21 running **Django 5.2** on **Python 3.12**  
- **Django Project**: `moviereviews` (templates, static via WhiteNoise)  
- **Database**: PostgreSQL 16 (dev: SQLite 3)  
- **OS**: Ubuntu Server 22.04 LTS  
- **CI (optional)**: GitHub Actions (lint/tests)  
- **Storage**: Local media volume (S3-ready)

**Key Connections**
- Client → Nginx (HTTPS)  
- Nginx → Gunicorn/Django (unix socket)  
- Django → PostgreSQL (TCP 5432)

---

### 1.2 Component Diagram
**(Insert UML Component Diagram here – draw.io/Lucidchart/GenMyModel)**

**Modules (brief)**
- **UI (Templates + Static)**: Base layout, partials, forms.  
- **Movie App (`movie/`)**: Models (`Movie`, `Review`, `Favorite`), views, URLs.  
- **Auth & Profiles**: Django `auth` for login/signup; simple profile page.  
- **Search**: Title search (`icontains`) + live JS filter.  
- **Admin**: Manage movies and reviews.  
- **API (future)**: DRF endpoints.  
- **Services**: Pagination, date ordering.

---

### 1.3 Data Model
**(Insert Relational Data Model here – ER/UML)**

**Tables (main fields)**
- **User** *(Django auth)*: `id`, `username`, `email`, `password`, `date_joined`  
- **Movie**: `id`, `title`, `slug`, `year`, `poster`, `synopsis`, `created_at`  
- **Review**: `id`, `movie_id*`, `user_id*`, `rating (1–5)`, `comment`, `created_at`  
- **Favorite**: `id`, `user_id*`, `movie_id*`, `created_at`  
- **News** *(optional)*: `id`, `title`, `body`, `published_at`

**Rules**
- **Review** belongs to one **Movie** and one **User**.  
- **Favorite** unique by `(user_id, movie_id)`.  
- Cascade delete from **Movie** to **Review/Favorite**.

---

## 2. Mockups
**(Insert wireframes/mockups for each view)**

**Views**
- **Home / Catalog** – Movie grid; top search bar; cards show poster/title/year. *(Wireframe here)*  
- **Movie Detail** – Poster, synopsis, average rating; reviews newest-first; add-review form. *(Wireframe here)*  
- **Login / Sign Up** – Simple forms; clear error messages. *(Wireframe here)*  
- **Create/Edit Review** – Star selector (1–5), textarea; submit/cancel. *(Wireframe here)*  
- **Favorites** – User’s saved movies; remove toggle. *(Wireframe here)*  
- **News** – Updates listed newest-to-oldest. *(Wireframe here)*  
- **Profile** – Basic info; user’s reviews. *(Wireframe here)*

---

## 3. Repository

**Links**
- **Repo:** https://github.com/paolavallejo/ MovieReviews_PI1_20252  
- **Wiki:** https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki  
- **PRs:** https://github.com/paolavallejo/MovieReviews_PI1_20252/pulls  
- **Issues:** https://github.com/paolavallejo/MovieReviews_PI1_20252/issues  
- **Actions:** https://github.com/paolavallejo/MovieReviews_PI1_20252/actions

**Branching & PRs**
- Default branch: `main`  
- Work branches: `feature/<short-name>`  
- Pull Requests: required; at least 1 peer review; no direct pushes to `main`

**Commit Convention**
- Prefixes: `feat:`, `fix:`, `docs:`, `chore:`  
- Short, clear, imperative (e.g., `feat: add review form`)

**Quick Repo Map**
- `moviereviews/` (Django project)  
- `movie/` (app: models, views, urls)  
- `templates/`, `static/`, `media/`  
- `requirements.txt`, `manage.py`, `.env.example`, `README.md`

---

## 4. Video

**Add the public link (YouTube/Vimeo) here. Length: 4–5 minutes.**

### MovieReviews – 4–5 Minute Video Script

**0:00–0:15 – Opening & Name**  
**Paola:** *Welcome to **MovieReviews***—*fast movie discovery with trustworthy, short reviews.*

**0:15–0:45 – Problem & Opportunity**  
**José:** *People jump across noisy sites with spoilers and ads. We keep it clean, quick, and reliable.*

**0:45–1:00 – Team**  
**Paola:** *Paola Vallejo – Product & UX.*  
**José:** *José Duque – Backend & DevOps.*

**1:00–2:20 – Solution & Design (Deliverable 2 focus)**  
**José:** *Architecture: Nginx → Gunicorn → Django → PostgreSQL. Static via WhiteNoise.*  
**Paola:** *Components: UI templates, Movie module, Reviews, Auth, and future API. Search is instant; reviews sort newest first.*  
**José:** *Data model: `Movie`, `Review`, `Favorite`, and `User`. Constraints prevent duplicate favorites.*

**2:20–3:30 – Requirements Implemented in this Iteration**  
**Paola (Must):** *Login/Logout; Movie catalog; Search by title; Detail with latest reviews.*  
**José (Should/Could):** *Create review; Edit/Delete own review; Favorites; News list.*

**3:30–4:30 – Evidence Walkthrough (on screen)**  
**José:** *Demo: search ‘Interstellar’ → detail → add review → appears instantly.*  
**Paola:** *Toggle favorite; open Favorites page. Show News sorted by date. Show Admin managing content.*

**4:30–5:00 – Closing**  
**Paola:** *Sprint 2 completed. We’re iterating with feedback.*  
**José:** *Star the repo and tell us the next feature you want.*

---

## 5. Project Management

### 5.1 Weekly Meetings (Stand-ups)
- **Week 1 (Aug 11–17)**  
  - *Did:* Base project, models, initial templates.  
  - *Doing:* Search + detail page.  
  - *Blocks:* Sample data volume (fixed with small fixtures).
- **Week 2 (Aug 18–24)**  
  - *Did:* Reviews CRUD, auth flows, favorites.  
  - *Doing:* News list, UI polish.  
  - *Blocks:* None.
- **Week 3 (Aug 25–31)**  
  - *Did:* Admin setup, validations, smoke tests.  
  - *Doing:* Video, wiki, mockups.  
  - *Blocks:* Timeboxing for mockups.

### 5.2 Sprint Retrospective (D2)
- **Continue:** Short PRs, clear commit messages, pair reviews.  
- **Start:** Small UI tests and lint in CI.  
- **Stop:** Pushing directly to `main`.

### 5.3 Class Deliverables
- Linked in Wiki: Activities, Deliverables, Weeklies, Retrospectives. *(Add links on publish)*

### 5.4 Requirements – Status & Owners (Sprint 2)
- **Must**  
  - Login/Logout – **Done** (José)  
  - Catalog visible – **Done** (Paola)  
  - Search by name – **Done** (José)  
  - Detail with newest reviews – **Done** (Paola)
- **Should/Could**  
  - Create/Edit/Delete own review – **Done** (José)  
  - Favorites – **Done** (Paola)  
  - News list – **Done** (Paola)  
  - Profile edit (future) – **Planned** (Next Sprint)  
  - Semantic search (future) – **Planned** (Next Sprint)  
  - Admin dashboard – **Done** (José)

---

*Universidad EAFIT*

</details>
