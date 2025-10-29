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



<!-- ===== wiki/Weeklies/Weekly-2025-10-08.md ===== -->

# Weekly 12 – 08 Oct 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Drafted **About** page structure and content (FR5)<br>• UI polish on movie cards and spacing<br>• Linked **About** from navbar | Need PO confirmation on team bio and contact lines | • Refine **About** copy and images<br>• Capture screenshots for Deliverable 3 (catalog, detail, news, charts) |
| **José**  | • Verified Done items (FR10, FR17, FR-07, FR-18, FR-11) against acceptance checklist<br>• Minor fixes in charts legends and empty states | Axis labels overlap in small screens | • Add responsive tweaks to charts<br>• Write a short design note for FR20 options (TF-IDF baseline vs. embeddings) |

---

<!-- ===== wiki/Weeklies/Weekly-2025-10-15.md ===== -->

# Weekly 13 – 15 Oct 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Updated **About** visuals and layout (kept FR5 **In Progress**) <br>• Small improvements on News timeline readability | Need photo usage rights confirmation | • Send **About** to PO for review and approvals<br>• Prepare brand shots used in Deliverable 3 |
| **José**  | • Spike for FR20: quick prototype of **semantic search** with TF-IDF + cosine on titles/descriptions (local notebook)<br>• Defined evaluation notes and sample queries | Mixed Spanish/English content affects ranking consistency | • Create `feature/semantic-search` branch (spike code, not enabled)<br>• Draft acceptance criteria and test set for FR20 |

---

<!-- ===== wiki/Weeklies/Weekly-2025-10-22.md ===== -->

# Weekly 14 – 22 Oct 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Applied PO comments on **About** copy and spacing<br>• Collected final UI screenshots (home, detail, news, charts, auth) for the wiki | Time to export consistent resolutions across pages | • Export screenshots at unified width and recheck contrasts |
| **José**  | • Wrapped TF-IDF spike into a small service/helper (behind flag) for FR20<br>• README tweaks (media/static notes) | Package weight concerns if moving to embeddings later | • Document FR20 alternatives (baseline now; embeddings as future work)<br>• Keep FR20 in **Todo** for next sprint scope |

---

<!-- ===== wiki/Weeklies/Weekly-2025-10-29.md ===== -->

# Weekly 15 – 29 Oct 2025

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|------------------------------|------------------------|-----------------------|
| **Paola** | • Inserted screenshots into **Deliverable 3** and checked formatting in the wiki<br>• Final pass on **About** styles (still tracking FR5 as **In Progress** until final sign-off) | Large GIFs for demo exceed size limits | • Replace GIFs with static images or short external video link for the MVP demo |
| **José**  | • Cleaned requirements and verified quick start in README<br>• Minor fix on ‘Watch Again’ feedback messages<br>• Created backlog follow-ups for FR20 sub-tasks | None | • Freeze current MVP for review<br>• Prepare short demo script aligned with Deliverable 3 |


