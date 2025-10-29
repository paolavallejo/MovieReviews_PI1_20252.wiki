# Retrospective — Deliverable 1 (D1)
  
---

## Continue (good practices)
- Weekly meeting + short daily check-in (Yesterday / Today / Blockers) in one place.  
- Keep scope lean and use simple priority tags.  
- Make small, focused changes and ask a teammate to review.  
- Link each change to its requirement.  
- Keep open, respectful communication with stakeholders.

---

## Start (improvements)
- One tracker in the wiki: requirement → owner → due date → status.  
- For every requirement, write a simple ‘done’ checklist (what the user will see working).  
- Add a mapping table: requirement ↔ task ↔ wiki page ↔ screen.  
- Block a weekly hour to put changes together as a team.  
- Share early drafts and confirm expectations before building.  
- Announce risks early (delays, doubts, dependencies).  
- Short Friday demo (2–3 minutes) to show progress.

---

## Stop (bottlenecks)
- Starting work without a clear requirement or ‘done’ checklist.  
- Ignoring dependencies or delaying items others need.  
- Skipping due dates or status updates.  
- Leaving tasks for the last minute or sending huge changes at once.  
- Adding out-of-scope ideas to the active week.




# Retrospective — Deliverable 3 (D3)

---

## Continue (good practices)
- Keep small PRs tied to FR IDs and require one peer review before merge.  
- Reuse Deliverable 2 diagrams/screenshots to maintain visual consistency.  
- Maintain a simple Bootstrap UI with clear empty states and messages.  
- Weekly planning via the board (Todo → In Progress → Done) with short check-ins.  
- Keep `README` Quick Start accurate and tested end-to-end.

---

## Start (improvements)
- Add smoke tests for core flows: auth, search, review CRUD, and **Watch Again**.  
- Enforce and test the unique `(user, movie)` review constraint at model level.  
- Create a mini acceptance checklist per FR in the wiki and link it from the PR.  
- Track image sizes and use a lightweight performance check for heavy assets.  
- Confirm content rights for **About** images before publishing.  
- Prepare FR20 (semantic search) evaluation set + baseline metrics and document trade-offs.  
- Use a short PR template (context → changes → screenshots → how to test).

---

## Stop (bottlenecks)
- Uploading large GIFs to the repo/wiki; use compressed images or an external short video link.  
- Mixing Spanish/English sample data without normalization (hurts search ranking).  
- Starting UI changes without PO-approved screenshots.  
- Late scope changes during the freeze window of demo week.  
- Duplicating diagram assets across pages; keep a single source in `/docs` and reference it.

