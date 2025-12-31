# Pre-Flight Check

Before starting work on: $ARGUMENTS

## Execute This Checklist

### 1. Read Knowledge Base
- Read `~/.claude/knowledge/mistakes.md` - any relevant past issues?
- Read `~/.claude/knowledge/patterns.md` - any reusable patterns?
- Read project `.claude/knowledge/` if it exists

### 2. Understand the Request
- What exactly needs to be done?
- What is the expected outcome?
- Who are the users affected?
- What devices/platforms apply?

### 3. Explore the Codebase
- Find all files related to this task
- Map the dependencies (what calls what)
- Identify existing patterns to follow
- Check test coverage

### 4. Identify Use Cases
List ALL scenarios:
- Happy path
- Error cases
- Edge cases
- Different user types
- Different device types (if UI)

### 5. Plan the Approach
- Which files will change?
- What is the blast radius?
- What could break?
- What tests need updating?

### 6. Create Todo List
Create a TodoWrite with all steps including:
- Research/exploration steps
- Implementation steps
- Verification steps
- **"Update knowledge base"** as final step

---

Report your findings and proposed approach before proceeding with implementation.
