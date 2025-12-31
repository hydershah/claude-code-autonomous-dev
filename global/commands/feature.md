# New Feature Protocol

Implement feature: $ARGUMENTS

## Phase 1: Requirements

### 1.1 Check Knowledge First
- Read `~/.claude/knowledge/patterns.md` - reusable patterns?
- Read project `.claude/knowledge/` if exists

### 1.2 Define the Feature
- **Goal:** What should this feature do?
- **Users:** Who will use it?
- **Value:** Why is it needed?

### 1.3 List All Use Cases
```
Happy Path:
- [ ] User does X, sees Y

Error Cases:
- [ ] When X fails, user sees Z
- [ ] When invalid input, user sees W

Edge Cases:
- [ ] Empty state
- [ ] Maximum values
- [ ] Concurrent operations
- [ ] Slow network
```

### 1.4 Consider All Users
- [ ] Regular users
- [ ] Admin users
- [ ] Guest/anonymous users
- [ ] Mobile users
- [ ] Desktop users

## Phase 2: Design

### 2.1 Explore Existing Patterns
- How are similar features built?
- What components/utilities can we reuse?
- What's the established code style?

### 2.2 Plan the Implementation
- Which files need to be created?
- Which files need to be modified?
- What's the order of implementation?

### 2.3 Identify Dependencies
- What does this feature depend on?
- What will depend on this feature?
- Any shared state or services?

### 2.4 Consider UI (if applicable)
- [ ] Matches existing design patterns?
- [ ] Responsive on all devices?
- [ ] Loading/empty/error states?
- [ ] Accessibility considered?

## Phase 3: Implement

### 3.1 Create Todo List
Use TodoWrite to track:
- All implementation steps
- Verification steps
- "Update knowledge base" as final step

### 3.2 Build Incrementally
- Start with core functionality
- Add error handling
- Add edge case handling
- Add polish/UX improvements

### 3.3 Test Each Step
- Verify each piece works before moving on
- Check against use case list
- Test on different devices if UI

## Phase 4: Verify

### 4.1 Use Case Checklist
Go through ALL use cases identified:
- [ ] Each happy path works
- [ ] Each error case handled
- [ ] Each edge case handled

### 4.2 Dependency Check
- Nothing broken by new feature?
- All integration points work?

### 4.3 UI Check (if applicable)
- [ ] Mobile works
- [ ] Tablet works
- [ ] Desktop works
- [ ] Follows existing patterns

## Phase 5: Learn

### 5.1 Update Knowledge Base
- Patterns discovered → `patterns.md`
- Tech learnings → `stack.md`
- Decisions made → `decisions.md` (project)

---

Proceed with the feature implementation protocol.
