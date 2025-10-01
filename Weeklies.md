<!-- ===== wiki/Weeklies/Weekly-2025-07-28.md ===== -->

# Weekly 1 – 23 Jul 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | Defined team roles and responsibilities | None | Outline functional (FR) and non-functional (NFR) items |
| **José**  | Drafted product vision and project planning; created initial README | None | Gather data to validate problem statement |

---

# Weekly 2 – 30 Jul 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Created GitHub repository and linked equipment file<br>• Prioritized 20 requirements using MoSCoW and assigned sprint numbers | Needed clearer template for requirement specs | Begin Deliverable 1 template |
| **José**  | • Documented the 20 prioritized requirements in the Wiki | Minor merge conflicts in GitHub | Scaffold Django project |

---

# Weekly 3 – 06 Aug 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Advanced Deliverable 1 draft<br>• Implemented core requirement features | GitHub authentication hiccups<br>Database connection errors | **Task 1:** Register Sprint 1 requirements in Backlog (title, detailed description with requirement template, responsible)<br>**Task 2:** Apply workshop concepts to kick-off development<br>**Task 3:** Progress Deliverable 1 template |
| **José**  | • Continued requirement-driven development<br>• Built initial user stories | Workflow errors in CI/CD<br>Model validation issues | **Task 1:** Register Sprint 1 requirements in Backlog<br>**Task 2:** Apply workshop concepts to start coding<br>**Task 3:** Advance Deliverable 1 template and prep review |

---

# Weekly 4 – 13 Aug 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Completed missing code pieces and merged into `main`<br>• Finished Deliverable 1 fixes based on teacher feedback | Merge conflicts during integration<br>Team coordination felt a bit disorganized | • Define Sprint 2 scope and simple goals<br>• List candidate requirements and owners<br>• Draft a short schedule for Sprint 2 |
| **José**  | • Helped finalize modules and assisted with merge<br>• Reviewed Deliverable 1 and applied final edits | Conflicting files from parallel changes<br>Unclear handoffs between teammates | • Create Sprint 2 board with statuses<br>• Prepare requirement templates (title, description, acceptance notes)<br>• Propose owners/dates for each item |

---

# Weekly 5 – 20 Aug 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Took part in Sprint 1 review and closure<br>• Delivered the initial project pitch<br>• Presented personal Sprint 1 requirements<br>• Joined the retrospective with improvement ideas for Sprint 2 | Team communication gaps discussed in the retro | • Start Sprint 2 planning session<br>• Organize Sprint 2 requirements using the template and add to backlog<br>• Assign items and confirm due dates |
| **José**  | • Participated in Sprint 1 review<br>• Supported the pitch and summarized key outcomes<br>• Presented my Sprint 1 requirements<br>• Shared feedback and proposals in the retrospective | Connectivity issues during the retro (traveling)<br>Commitment/communication issues highlighted for follow-up | • Finalize Sprint 2 backlog ordering<br>• Ensure each requirement has owner and acceptance checklist<br>• Send a recap to align the team on responsibilities |

---

# Weekly 6 – 27 Aug 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Initiated Sprint 2 planning<br>• Collected inputs for architecture diagrams | Needed clearer examples for deployment diagram | • Draft first version of **Deployment**, **Component**, and **Data** diagrams<br>• Refine Sprint 2 backlog scope |
| **José**  | • Supported Sprint 2 planning discussions<br>• Organized requirement backlog for Sprint 2 | Some confusion in tool usage for diagramming | • Create initial sketches for **Deployment**, **Component**, and **Data** diagrams<br>• Align with Paola to consolidate diagrams for Deliverable 2 |

---

# Weekly 7 – 03 Sep 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|----------------------------|-----------------------|-----------------------|
| **Paola** | • Finalized first version of **Deployment**, **Component**, and **Data** diagrams<br>• Contributed to coding of assigned requirements | Adjustments needed in diagram consistency | • Validate diagrams with the team and refine details<br>• Advance implementation of Sprint 2 assigned requirements |
| **José**  | • Completed consolidation of diagrams and uploaded them to the Wiki<br>• Started implementation of my assigned requirements | Small delays due to unclear dependencies | • Test and document finalized diagrams<br>• Continue coding Sprint 2 requirements and ensure alignment with backlog |


<!-- ===== wiki/Weeklies/Weekly-2025-09-10.md ===== -->

# Weekly 8 – 10 Sep 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Set up base template with Bootstrap, navbar and footer<br>• Wired home, movie list and movie detail routes<br>• Added basic auth flow (sign up / log in / log out) | Redirects after login needed polish | • Add flash messages and empty states<br>• Seed sample movies for demos |
| **José**  | • Implemented movie listing + detail views and templates<br>• Initial search by title (icontains) | Case-insensitive and partial match checks | • Improve search UX and add pagination |

---

<!-- ===== wiki/Weeklies/Weekly-2025-09-17.md ===== -->

# Weekly 9 – 17 Sep 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Reviews: create/edit/delete restricted to authenticated users<br>• One-review-per-movie rule enforced at view level | Validation message duplicated on retry | • Centralize validation and show friendly alerts |
| **José**  | • Implemented favourites toggle (‘Watch Again’) and badge on list/detail<br>• Search bar in navbar; basic no-results state | Duplicate favourites on rapid clicks | • Debounce/toggle hardening; add success/error toasts |

---

<!-- ===== wiki/Weeklies/Weekly-2025-09-24.md ===== -->

# Weekly 10 – 24 Sep 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Added **News** page (reverse-chron updates) and **About** page (team info)<br>• Registered core models in Admin for data checks | Admin thumbnails for posters pending | • Add lightweight poster preview and filters in Admin |
| **José**  | • Hooked up image handling with Pillow; poster field shown on list/detail<br>• UI polish (cards, buttons, spacing) using Bootstrap 5 | Media path on Windows dev env | • Normalize media/static paths and document in README |

---

<!-- ===== wiki/Weeklies/Weekly-2025-10-01.md ===== -->

# Weekly 11 – 01 Oct 2025

| Member | 1. Work completed last week (incl. 02 Oct fixes) | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------------------------------|------------------------|-----------------------|
| **Paola** | • Protected create/edit/delete review endpoints (login required)<br>• Pagination on movie list; improved empty states<br>• Quick content pass on News timeline | Need a simple smoke test checklist | • Write basic smoke tests (auth, search, favourite, review) |
| **José**  | • Consolidated templates into `base.html` + partials (navbar, messages)<br>• Final pass on favourites toggle + messages<br>• README ‘Quick Start’ verified end-to-end | None | • Add 404/500 pages and small style tweaks |

