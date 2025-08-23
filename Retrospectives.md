# Retrospectives

> Captures what went well, what needs improvement, and next steps after each deliverable or sprint. This retro focuses on **planning and documentation** for **Deliverable 1**.

---

## Retro D1 — Project Definition  
**Date:** 18/08/2025  
**Scope:** Product definition, initial requirements (FR/US/LDR/DC), and video script.  
**Related pages:**  
- [Deliverable 1 – Project Definition](https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki/Deliverables)  
- [Activities (team, MoSCoW, spec)](https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki/Activities)  
- [Weeklies (weekly evidence)](https://github.com/paolavallejo/MovieReviews_PI1_20252/wiki/Weeklies)

### 1) Quick Evidence  
- Scope and features posted in the wiki.  
- FR/US/LDR/DC with MoSCoW tags and drafts.  
- Video script (4 min) and team roles defined.

### 2) What Went Well  
- Lean scope (Django 5 + Bootstrap 5; focus on reviews & search).  
- MoSCoW priorities published.  
- Video deliverable ready for early demo.

### 3) Areas to Improve   
- **Standards & DoD**  
  - Add acceptance criteria per item.  
  - Define team-wide Definition of Done (DoD) visible in wiki 
- **Naming & style**  
  - Use `snake_case` (e.g., `created_at`, `watch_again`) and consistent labels (FR/US/LDR/DC).  
- **Traceability**  
  - Link each FR/US to its Issue/PR and wiki section.  

### 4) Actions (Start / Stop / Continue)  
**Start**  
- Create acceptance criteria per item + checklist (e.g., tests, CSRF, docs). *All. Due:* 22/08 
- Define branching strategy (e.g., GitHub Flow) & commit rules (Conventional Commits). *José. Due:* 20/08
- Make traceability matrix (FR/US ↔ Issue/PR ↔ View/Model/Test). *Paola. Due:* 22/08.

**Stop**  
- Including out-of-domain items (e.g., FR19) in active backlog. *PO. Due:* Immediate.

**Continue**  
- Keeping documentation light, clear, and evolving (Deliverables, Activities, Weeklies). *All. Ongoing.*

### 5) Communication & Best Practices  
- **Async daily standups**: post in a “Standup” Issue—Yesterday / Today / Blockers.  
- **Small PRs** (<300 LOC), include DoD checklist, request reviewers.  
- **Naming conventions:**  
  - Branches: `feature/...`, `fix/...`, `docs/...` (GitHub Flow).  
  - Commits: Conventional Commits (e.g., `feat(review): ...`, `fix(auth): ...`)

### 6) Documentation Standards  
- **Requirement templates**: include description, priority, acceptance criteria, risks, links.  
- **Definition of Done page**: checklist visible for each delivery

---
