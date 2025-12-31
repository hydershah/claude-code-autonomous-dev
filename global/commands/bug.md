# Bug Fix Protocol

Fix bug: $ARGUMENTS

## Phase 1: Understand

### 1.1 Check Knowledge First
- Read `~/.claude/knowledge/mistakes.md` - have we seen this before?
- Read project `.claude/knowledge/` if exists

### 1.2 Define the Bug
- **Symptom:** What is happening?
- **Expected:** What should happen?
- **Reproduction:** Steps to trigger it?

### 1.3 Gather Context
- When did this start happening?
- What changed recently?
- Who is affected?

## Phase 2: Investigate

### 2.1 Locate the Problem
- Trace the data/control flow
- Identify where behavior diverges from expected
- Find the root cause, not just the symptom

### 2.2 Map Dependencies
- What functions/components are involved?
- What calls them? What do they call?
- What's the blast radius of a fix?

### 2.3 Check Test Coverage
- Are there tests for this area?
- Why didn't tests catch this?
- What test would prevent regression?

## Phase 3: Fix

### 3.1 Plan the Fix
- What exactly needs to change?
- Which files will be modified?
- What's the simplest correct fix?

### 3.2 Implement
- Make the minimal change needed
- Don't refactor while fixing (separate concerns)
- Verify fix doesn't break dependencies

### 3.3 Test
- Verify the bug is fixed
- Verify related functionality still works
- Add/update tests to prevent regression

## Phase 4: Learn

### 4.1 Root Cause Analysis
- Why did this bug exist?
- How could it have been prevented?
- What check would have caught it?

### 4.2 Update Knowledge Base
- Add to `~/.claude/knowledge/mistakes.md`:
  - Symptom
  - Root cause
  - Prevention checklist
  - Files involved

### 4.3 Check for Similar Issues
- Could this bug exist elsewhere?
- Should we scan for similar patterns?

---

Proceed with the bug fix protocol.
