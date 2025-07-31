<!--  ===== wiki/Deliverables.md =====  -->
# Deliverable&nbsp;1 – Movie Reviews

[[TOC]]

## 1  Introduction
Movie Reviews is a **mini-web-app** built with Django, HTML and Bootstrap.  
Its single purpose is to show students the core workflow of modern web-development: MVC patterns, GitHub flow, continuous documentation, and agile weeklies. The code base is tiny on purpose and avoids any sensitive data.

## 2  Project Q & A

| # | Question | Short answer |
|---|----------|--------------|
|1 | **Project Name** | *Movie Reviews* |
|2 | **Team** | Paola Vallejo (Product Owner / Lead Dev) · José Alejandro Duque (Developer) |
|3 | **Purpose** | Provide a super-simple Django example for education, focused on movie reviews |
|4 | **Planned Features** | List movies · View details · Add review · Edit / delete own review · Basic search |
|5 | **Top 5 for demo** | View list · Detail page · Sign-up / log-in · Add review · Delete review |
|6 | **Target English level** | B1 – B2 |
|7 | **Usage scenario** | Students fork, run locally, and practise pull-requests |
|8 | **External deps** | Django 5, Bootstrap 5, Pillow; later AWS (S3) & ChatGPT API |
|9 | **Data sensitivity** | None – demo data only |
|10| **Performance goal** | Page loads < 1 s and handles ±50 concurrent users |
|11| **Current model** | `Movie(title: str[100], description: Text, image: ImageField, url: URL)` |
|12| **Integrity rules** | Title unique · URL optional · Image max 2 MB |
|13| **Usability goals** | Responsive down to 360 px · WCAG AA contrast |
|14| **Other qualities** | KISS code · MIT licence · Easy to deploy |
|15| **References** | Django docs, Bootstrap docs, GitHub wiki guide (see bottom) |
|16| **Demo video** | *TBD – will be linked here* |

## 3  Functional Requirements (user stories)

| ID | As a… | I want to… | So that… | Priority |
|----|-------|-----------|----------|----------|
|F-01| Visitor | browse a list of movies | I can pick one to read | Must |
|F-02| Visitor | open a movie detail page | see full info & reviews | Must |
|F-03| User | sign up and log in | I can add reviews | Must |
|F-04| User | create one review per movie | share my opinion | Must |
|F-05| User | edit or delete *my* review | correct or remove it | Should |
|F-06| Visitor | search by title keyword | find movies faster | Could |

*(The table continues up to F-10; low-priority items are left for later.)*

## 4  Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
|NF-01| Performance | < 1 s TTFB for HTML pages |
|NF-02| Security | CSRF enabled; no hard-coded secrets |
|NF-03| Reliability | 99 % uptime during lab sessions |
|NF-04| Portability | Runs on any Python 3.12 environment |
|NF-05| Maintainability | PEP-8 + pre-commit; max file cyclomatic = 10 |

## 5  Traceability Matrix (excerpt)

| Requirement | Code / Artifact |
|-------------|-----------------|
|F-01&nbsp;List movies | `movies/views.py::MovieListView` |
|F-02&nbsp;Detail view | `movies/views.py::MovieDetailView` |
|F-03&nbsp;Sign-up | `users/views.py::SignUpView` |
|NF-02&nbsp;Security | `settings.py` → `SECURE_*` flags |

## 6  References  
[Django generic views]:contentReference[oaicite:0]{index=0} · [Bootstrap intro]:contentReference[oaicite:1]{index=1} · [GitHub wiki syntax]:contentReference[oaicite:2]{index=2} · [Stand-up 3-questions]:contentReference[oaicite:3]{index=3} · [AWS Free Tier]:contentReference[oaicite:4]{index=4} · [MDN Django tutorial]:contentReference[oaicite:5]{index=5}
