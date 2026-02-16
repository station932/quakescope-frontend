# Decisions

Document your architectural decisions here using the ADR format below.
Aim for 3-5 decisions per tier.

---

## [Decision Title]

**Context:** What problem or choice did you face?

**Options considered:**
1. Option A — [brief description]
2. Option B — [brief description]

**Decision:** Which option you chose and why.

**Tradeoffs:** What you gained and what you gave up.

**Consequences:** What changed as a result. Any follow-up decisions needed.

---

## Example decisions to document

### L0
- Framework choice and project structure
- Map library and tile provider
- State management for map + list synchronization
- Magnitude color palette

### L1+
- Data fetching strategy (SWR vs TanStack Query vs custom)
- URL state management for shareable filter links
- Responsive breakpoint strategy
- Chart library and data visualization approach
