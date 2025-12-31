# BEST PRACTICES

Accumulated wisdom that applies broadly.

**Update Rules:**
- Practices proven across multiple projects → Add here
- Consolidate related entries periodically
- Remove practices that no longer apply

---

## Development Process

### Before Coding
- Always read relevant knowledge files first
- Map dependencies before modifying
- Check for existing patterns to follow
- Clarify requirements if ambiguous

### During Coding
- One change at a time, verify each
- Keep blast radius small
- Follow existing code style/patterns
- Consider all user types and states

### After Coding
- Update knowledge base with learnings
- Verify against all use cases
- Check for regressions
- Run tests if available

---

## UI/Frontend

### Responsiveness
- Check existing breakpoints before adding new
- Mobile-first or match existing approach
- Test all viewport sizes
- Check 3 similar components for patterns

### State Handling
- Consider: loading, empty, error, success states
- Handle edge cases explicitly
- Don't forget offline/slow network scenarios

---

## Bug Fixing

### Investigation
- Reproduce before fixing
- Find root cause, not just symptom
- Map all code paths involved
- Check recent changes in affected areas

### Implementation
- Fix the cause, not the symptom
- Verify fix doesn't break related functionality
- Add test to prevent regression
- Document what was learned

---

## Architecture

### Dependencies
- Always map before modifying
- Check both directions (callers and callees)
- Consider ripple effects
- Document non-obvious relationships

### Decisions
- Document WHY, not just WHAT
- Consider future maintainability
- Keep it simple until complexity is needed

---

## Entries

<!-- Specific best practices will be appended below this line -->

