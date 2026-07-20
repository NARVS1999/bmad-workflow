# BMad Workflow Guide

## Initial Development (Completed)

✅ PRD → Architecture → UX Design → Epics → Stories → Development

This project was built using the full BMad greenfield workflow:
1. `bmad-prd` — Product requirements document
2. `bmad-ux` — UX design and mockups
3. `bmad-create-architecture` — Technical architecture
4. `bmad-create-epics-and-stories` — Epic and story breakdown
5. `bmad-create-story` — Individual story specifications
6. `bmad-dev-story` — Story implementation

---

## Iterative Development & Maintenance

### Scenario 1: Small Enhancement

**Use when:** UI tweaks, adding filters, minor feature additions that don't change architecture

**Workflow:**
1. `bmad-create-epics-and-stories` — Add new epic or extend existing
2. `bmad-create-story` — Create specific stories
3. `bmad-dev-story` — Implement each story

**Examples:**
- Add search to post list
- Add sorting options
- UI refinements
- Add pagination controls

---

### Scenario 2: Medium Feature

**Use when:** New features requiring backend changes, new database tables, or significant UI additions

**Workflow:**
1. `bmad-prd` (update mode) — Add new feature requirements to existing PRD
2. `bmad-create-architecture` (update mode) — Add tables, endpoints, components
3. `bmad-create-epics-and-stories` — Break down the feature
4. `bmad-create-story` → `bmad-dev-story` — Implement

**Examples:**
- Add comments system
- Add user profiles
- Add notification system
- Add file upload functionality

---

### Scenario 3: Major Feature

**Use when:** Features that fundamentally change the system, require new integrations, or need extensive design work

**Workflow:**
1. `bmad-prd` (new or major update) — Define the feature comprehensively
2. `bmad-ux` — Create mockups for new UI flows
3. `bmad-create-architecture` — Design the technical approach
4. `bmad-create-epics-and-stories` — Break it down
5. `bmad-sprint-planning` — Organize into sprints (optional)
6. `bmad-dev-story` — Implement

**Examples:**
- Add multi-tenancy
- Add payment system
- Add API integrations
- Add real-time features

---

### Scenario 4: Bug Fixes

**Use when:** Fixing defects in existing functionality

**Workflow:**
1. `bmad-create-story` — Create bug fix story with reproduction steps
2. `bmad-dev-story` — Fix it

**Alternative:** Use `bmad-quick-dev` for trivial fixes

**Examples:**
- Fix broken authentication flow
- Fix responsive layout issues
- Fix data validation errors

---

## Key Principles

1. **Documents are living** — Update existing PRD/architecture rather than creating new ones (unless the change is massive)

2. **BMad maintains context** — Each skill reads previous artifacts, so you don't start from scratch

3. **Scale the process** — Small changes need fewer steps; large changes need the full workflow

4. **Epics are additive** — Add Epic 3, Epic 4, etc. as you introduce new feature areas

5. **Fresh context windows** — Run each skill in a fresh context window for best results

---

## Example: Adding Tags Feature

Let's say you want to add a tag system to posts:

```
1. bmad-prd (update)
   — Add FR-15: Tag system
   — Define tag CRUD requirements
   — Define tag filtering for public pages

2. bmad-create-architecture (update)
   — Add tags table
   — Add post_tags pivot table
   — Define API endpoints for tag management
   — Define API endpoints for tag filtering

3. bmad-create-epics-and-stories
   — Create Epic 3: Tag Management
   — Break down into stories

4. bmad-create-story
   — "As admin, I can create/edit/delete tags"
   — "As visitor, I can filter posts by tag"
   — "As visitor, I can see tag counts"

5. bmad-dev-story
   — Implement each story sequentially
```

---

## Current Project Status

### Completed Artifacts

- **PRD:** `docs/prds/prd-simple-cms-2026-07-20/prd.md`
- **Architecture:** `docs/architecture/arch-simplecms-2026-07-20/ARCHITECTURE.md`
- **UX Design:** `docs/ux-designs/ux-simplecms-2026-07-20/DESIGN.md`
- **Experience:** `docs/ux-designs/ux-simplecms-2026-07-20/EXPERIENCE.md`
- **Epics:** `docs/epics.md` (2 epics defined)
- **Mockups:** `docs/prds/prd-simple-cms-2026-07-20/mockups/` (8 interactive pages)

### Current Epics

**Epic 1: Public Content Discovery**
- Visitors can browse published posts and read content
- Includes design system, responsive design, theme toggle

**Epic 2: Admin Content & User Management**
- Admins can create, edit, delete, and publish posts
- User registration, login, role-based access control
- User management interface

### Ready For

Iterative feature additions using the workflows above. When adding new features:
- Reference existing artifacts for context
- Update documents rather than creating new ones
- Add new epics (Epic 3, Epic 4, etc.) as needed

---

## Quick Reference

| Change Type | Workflow | Skills Used |
|-------------|----------|-------------|
| Small enhancement | Stories only | `create-epics-and-stories` → `create-story` → `dev-story` |
| Medium feature | Update PRD + Arch | `prd` → `create-architecture` → `create-epics-and-stories` → `dev-story` |
| Major feature | Full cycle | `prd` → `ux` → `create-architecture` → `create-epics-and-stories` → `dev-story` |
| Bug fix | Direct to story | `create-story` → `dev-story` |

---

## Tips for Success

1. **Be specific in stories** — Include acceptance criteria, edge cases, and technical notes
2. **Update incrementally** — Don't let documents get out of sync with implementation
3. **Test as you go** — Run verification after each story implementation
4. **Use bmad-help** — When unsure of next step, run `bmad-help` for guidance
5. **Keep mockups current** — Update mockups when UI changes significantly
