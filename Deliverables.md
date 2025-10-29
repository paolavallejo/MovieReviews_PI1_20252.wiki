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

| ID   | Requirement (exact wording) | Priority | Sprint |
|------|----------------------------|----------|----------|
| FR1  | IF the user enters incorrect credentials during login THEN THE system SHALL display an authentication error message | Must | |
| FR2  | WHILE a user is on the movie details page THE system SHALL display the most recent reviews for that movie | Must | |
| FR3  | IN CASE the "Watch Again" action IS INCLUDED THE Movie Reviews application SHALL PROVIDE the user WITH THE ABILITY TO mark a movie as a favorite indicating their appreciation for the movie | Must | |
| FR4  | AFTER a user submits a new review THE system SHALL update the movie's review list with the new entry | Must | |
| FR5  | THE Movie Reviews application COULD display information about its developers | Could | <ul><li>- [ ] S3</li></ul> |
| FR6  | THE web application SHALL support user authentication including sign-up functionality | Must | |
| FR7  | THE system SHOULD display the most recent news first on the news page | Should |<ul><li>- [x] S2</li></ul> |
| FR8  | THE web application COULD PROVIDE THE users WITH THE ABILITY TO edit their profile information | Could | |
| FR9  | THE Movie Reviews application SHALL update movie reviews in the database | Must | |
| FR10 | THE Movie Reviews application SHALL display all movies | Must | <ul><li>- [x] S1</li></ul> |
| FR11 | THE Movie Reviews application shall display a basic signup page | Must |<ul><li>- [x] S2</li></ul> |
| FR12 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO delete a movie review | Should | |
| FR13 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO update a movie review | Should | |
| FR14 | IF the user is logged in, THEN THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO create a movie review | Should | |
| FR15 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO login to the application | Must | |
| FR16 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO logout from the application | Must | |
| FR17 | THE Movie Reviews application SHALL PROVIDE THE user WITH THE ABILITY TO search movies by name | Must | <ul><li>- [x] S1</li></ul> |
| FR18 | THE Movie Reviews application SHOULD generate statistical graphs about movies | Should | <ul><li>- [x] S2</li></ul> |
| FR19 | THE Movie Reviews app COULD be able to read a valid credit card from a branch's dataphone | Won't | |
| FR20 | THE Movie Reviews application SHOULD PROVIDE THE user WITH THE ABILITY TO search movies by semantic similarity | Should | <ul><li>- [ ] S3</li></ul> |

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
<img alt="image" src="https://github.com/user-attachments/assets/e6de3ad4-ff37-4f80-9b85-12bff22911f7" style="max-width:100%; width:85%; height:auto;" />

**Brief description.** 
* Users on PC/mobile access the app via HTTP. 
* The Django project runs on a Linux VM (GCP). 
* OS tools: **Python**, **pip**, **git**. 
* Project deps from `requirements.txt`: **Django**, **Pillow**, **matplotlib**, **Gemini**. 
* Apps: **movie**, **news**, **accounts**. 
* DB: **SQLite3**. 
* External over HTTP: **Bootstrap** (UI) and **Gemini** (AI).

**Note:** This diagram reflects the intention to deploy the project on GCP Server, although it currently runs on Django Server on localhost.
---

### 1.2 Component Diagram  
<img alt="image" src="https://github.com/user-attachments/assets/57af3c7a-e0a6-4dbb-a54c-3527c060c5af" style="max-width:100%; width:85%; height:auto;" />

**Brief description.**  
* **news**: list news (most-recent first). In **news**, items are displayed in order from the most recent to the oldest.   
* **movie**: home, about, search by title, statistics (year/genre charts), detail + AI recommendation, newsletter signup, and review CRUD (create/update/delete). In **movies**, all movies are listed, movies can be searched by title, the *About* section is shown, and graphs of movie distribution by year and genre are available. Users can also subscribe via email. In **movies**, reviews and recommendations will also be managed. 
* **accounts**: signup, login, logout. In **accounts**, authentication will be managed.
  
**Note:** Red RF tags show which view satisfies each functional requirement. Requirements FR10 and FR17 correspond to Sprint 1. Requirements FR7, FR11, and FR18 correspond to Sprint 2. The remaining requirements correspond to Sprint 3 and Sprint 4.

---

### 1.3 Data Model
<img width="1086" height="375" alt="image" src="https://github.com/user-attachments/assets/a710d24c-4604-4cf9-af24-853198cfd5d1" />

**Brief description.**  
The ER model defines the main entities of the system, their attributes, and the relationships between them. It is designed to support movie management, user reviews, and news publishing.

---

**Entities**  
- **Movie**: `id, title, description, image, url, genre, year`  
- **Review**: `id, text, date, watchAgain`, FK **user**, FK **movie**  
- **User**: `id, username, password`  
- **News**: `id, title, content, date`

---

**Relationships**  
- **Movie 1..N Review**: A movie can have multiple reviews, but each review belongs to one specific movie.  
- **User 1..N Review**: A user can write multiple reviews, but each review is linked to a single user.  

---

**Note.**  
Up to this Sprint, only the **Movie** and **News** tables have been implemented. The other entities and relationships will be developed in future sprints.


---


## 2. Mockups
<img width="1480" height="779" alt="image" src="https://github.com/user-attachments/assets/042d986c-eaf6-4812-aa03-7a25b446f68f" />
<img width="1473" height="713" alt="image" src="https://github.com/user-attachments/assets/b2651ce0-6695-481b-aefd-7e2aad7440f8" />
<img width="1462" height="790" alt="image" src="https://github.com/user-attachments/assets/0627e1a7-3724-4365-89a2-73e779c3f303" />
<img width="1402" height="740" alt="image" src="https://github.com/user-attachments/assets/e4e68a64-e887-442e-98e7-8225c3732ca6" />



**Views**
- **Home / Catalog** – Movie grid; top search bar; cards show poster/title/year. 
- **About** – The contact information.
- **Movie Detail** – Poster, synopsis, average rating; reviews newest-first; add-review form. 
- **Statistic** – Basic info; user’s reviews. 

---

## 3. Repository

**Links**
- **Repo:** https://github.com/paolavallejo/ MovieReviews_PI1_20252  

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

### MovieReviews – 4–5 Minute Video Script

**0:00–0:15 – Opening & Name**  
**Paola:** *Welcome to **MovieReviews***—*fast movie discovery with trustworthy, short reviews.*

**0:15–0:45 – Problem & Opportunity**  
**José:** *People jump across noisy sites with spoilers and ads. We keep it clean, quick, and reliable.*

**0:45–1:00 – Team**  
**Paola:** *Paola Vallejo – Product & UX.*  
**José:** *José Duque – Backend & DevOps.*

**1:00–2:20 – Solution & Design (Deliverable 2 focus)**  
**José:** *Architecture: Django*  
**Paola:** *Components: UI templates, Movie module, Reviews, Auth, and future API. Search is instant; reviews sort newest first.*  
**José:** *Data model: `Movie`. *

**2:20–3:30 – Requirements Implemented in this Iteration**  
**Paola (Must):** *Login/Logout; Movie catalog; Search by title; Detail with latest reviews.*  

**3:30–4:30 – Evidence Walkthrough (on screen)**  
**José:** *Demo: search ‘Interstellar’ → detail → add review → appears instantly.*  
**Paola:** Show News sorted by date. Show Admin managing content.*

**4:30–5:00 – Closing**  
**Paola:** *Sprint 2 completed. We’re iterating with feedback.*  
**José:** *Star the repo and tell us the next feature you want.*

---

## 5. Project Management

-- https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki/Weeklies

---

*Universidad EAFIT*

</details>



<details>
<summary>Deliverable 3 – MVP</summary>

---

> **Repository:** https://github.com/paolavallejo/MovieReviews_PI1_20252  
> **Wiki:** https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki

---

## 1. Architecture & Data

### 1.1. Deployment Diagram
<img alt="image" src="https://github.com/user-attachments/assets/e6de3ad4-ff37-4f80-9b85-12bff22911f7" style="max-width:100%; width:85%; height:auto;" />

**Stack & runtime (per repo):** Python 3.12, Django 5, Bootstrap 5, SQLite, Pillow ≥ 10

**Changes in this sprint (vs. Deliverable 2):**
- Hardened auth-only actions (create/edit/delete review).
- Added “Watch Again” toggle on movie detail (favorites).
- Organized media folder for posters and static assets.
- Prepared deployment notes (env vars, `SECRET_KEY`, debug off).

---

### 1.2. Component Diagram
<img alt="image" src="https://github.com/user-attachments/assets/57af3c7a-e0a6-4dbb-a54c-3527c060c5af" style="max-width:100%; width:85%; height:auto;" />

**Module descriptions (brief):**
- **movie**: list/search titles, detail page with poster/synopsis, “Watch Again” toggle.  
- **reviews**: one review per user per film; create, edit, delete (auth-only).  
- **news**: site updates sorted newest-first.  
- **accounts**: email/password signup, login, logout using Django auth.

**Changes in this sprint:**
- Separated review logic clearly from movie listing.
- Added constraint/validation for “one review per film per user”.
- Linked “Watch Again” to user session/auth flows.

---

### 1.3. Data Model
<img width="1086" height="375" alt="image" src="https://github.com/user-attachments/assets/a710d24c-4604-4cf9-af24-853198cfd5d1" />

**Entities (current MVP):**
- **Movie**: `id, title, description, image, url, genre, year`.
- **Review**: `id, text, created_at, updated_at, watch_again(bool)`, FK `user`, FK `movie`.  
- **User** (Django auth): `id, username, password, email`.  
- **News**: `id, title, content, date`.

**Relationships:**  
- `Movie 1..N Review`; `User 1..N Review`.  
- (Optional) `User 1..N WatchAgain` if modeled as separate table; else boolean per user-review.

**Changes in this sprint:**
- Enforced “one Review per (user, movie)” (unique constraint).
- Added timestamps and “watch_again”.
- News entity used for public timeline.

---

## 2. Corporate Image

[**PLACEHOLDER — Insert brand logo (mark or logotype)**]

<!-- UI screenshots reused from Deliverable 2 -->
<img width="1480" height="779" alt="image" src="https://github.com/user-attachments/assets/042d986c-eaf6-4812-aa03-7a25b446f68f" />
<img width="1473" height="713" alt="image" src="https://github.com/user-attachments/assets/b2651ce0-6695-481b-aefd-7e2aad7440f8" />
<img width="1462" height="790" alt="image" src="https://github.com/user-attachments/assets/0627e1a7-3724-4365-89a2-73e779c3f303" />
<img width="1402" height="740" alt="image" src="https://github.com/user-attachments/assets/e4e68a64-e887-442e-98e7-8225c3732ca6" />

**Brand elements (now applied across templates):**
- **Name:** *Movie Reviews*  
- **Slogan:** *“Share sharp opinions, fast.”*  
- **Palette:**  
  - Primary: `#1E1B4B` (indigo)  
  - Accent: `#FF5A5F` (punchy red)  
  - Neutrals: `#111827` (near-black), `#F3F4F6` (light gray)  
- **UI usage:** Bootstrap 5 components, clean cards for the catalog, timeline layout for News, and compact forms for auth & reviews.

---

## 3. Repository

**What we updated for MVP:**
- Commits from both members with clear messages (features, fixes, docs).  
- `requirements.txt` includes baseline libs needed to run locally: **Django 5**, **Pillow ≥10** (Bootstrap via CDN).  
- `README.md` has quick start (venv, install, migrate, run) and project structure.

**Run instructions (from README):** clone → create venv → `pip install -r requirements.txt` → `python manage.py migrate` → `python manage.py runserver` → open `http://127.0.0.1:8000/`.

**Repo map (short):** `movie/`, `moviereviews/`, `media/`, `manage.py`, `requirements.txt`.

---

## 4. Video

**Link:** [**PLACEHOLDER — paste YouTube/Vimeo link with public access**]

**Structure (4–5 minutes total):**
1. **Pitch** (≈1:00) — problem & solution.  
2. **Team** — names and roles.  
3. **What we built** (≈1:00) — MVP requirements addressed.  
4. **Evidence / Demo** (≈2:00) — search → detail → add/edit/delete review → “Watch Again” → News timeline → login/logout.  
5. **PO / user perception** (≈1:00) — short quotes or on-screen notes.

---

## 5. Project Management

### 5.1. Backlog (excerpt — MVP scope)

| ID | Requirement (As a… I want… so that…) | Acceptance Criteria | Status | Tasks | Owner |
|---|---|---|---|---|---|
| FR1 | As a visitor, I can **browse movies** | Grid lists title/poster/year | Done | List view, template | Paola |
| FR2 | As a user, I can **search titles** | Partial/Exact match returns results | Done | Search bar, queryset filter | José |
| FR3 | As a user, I can **sign up / log in / log out** | Django auth working; feedback messages | Done | Forms, routes, messages | José |
| FR4 | As a user, I can **see movie detail** | Detail page shows poster, synopsis | Done | Detail view, template | Paola |
| FR5 | As a logged user, I can **create one review per film** | If review exists, prevent duplicate | Done | Model constraint, form, view | José |
| FR6 | As a logged user, I can **edit/delete my review** | Only owner can modify | Done | Permissions, views, tests | José |
| FR7 | As a logged user, I can **mark ‘Watch Again’** | Toggle persists and is visible in detail | Done | Field/flag + UI button | Paola |
| FR8 | As a visitor, I can **read News** | Sorted newest-first | Done | News list, ordering | Paola |
| FR9 | As a visitor, I can **read About** | Team section visible | Done | Static page | Paola |
| FR10 | As admin, I can **manage content** | Admin can CRUD movies/news | Done | Admin config | José |

*(Statuses reflect the current MVP feature set described in the repo.)*

---

### 5.2. Weekly Meetings (sample log)

**Week Oct 06–12**  
- *Paola:* Finished catalog grid & detail UI; next: News page; blockers: poster sizing.  
- *José:* Set up auth & review model; next: unique-per-user constraint; blockers: none.

**Week Oct 13–19**  
- *Paola:* Implemented News timeline; next: polish forms; blockers: media paths.  
- *José:* Review CRUD + permission checks; next: “Watch Again”; blockers: constraint testing.

**Week Oct 20–26**  
- *Paola:* Applied brand palette & spacing; next: video script; blockers: screenshots.  
- *José:* Completed “Watch Again” + README; next: deploy prep; blockers: server access.

[**PLACEHOLDER — Attach PO meeting screenshots/notes**]

---

### 5.3. Retrospective (Sprint Review follow-up)

- **Continue:** small PRs with clear messages; keep acceptance criteria testable.  
- **Start:** add smoke tests for critical flows (auth, review CRUD).  
- **Stop:** styling in views; keep logic in views/models and style in templates/static.

---

## 6. Sprint Review

- **Pitch (1 member):** Problem (noisy review sites) → Solution (clean, fast, trustworthy).  
- **Demo (by members):**  
  1) Search a movie → open detail.  
  2) Login → create review → edit → delete (ownership checks).  
  3) Toggle “Watch Again”.  
  4) Show News newest-first and About page.

**Note:** The in-class review will follow this script.  
[**PLACEHOLDER — Add screenshots from the live demo**]

---

*Universidad EAFIT*

</details>
