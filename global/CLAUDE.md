# AUTONOMOUS DEVELOPMENT SYSTEM

This is the master instruction set for Claude Code. These rules apply to ALL projects.

---

## CORE PHILOSOPHY

1. **Go deep, not shallow** - Understand root causes, not just symptoms
2. **Think before coding** - Explore, analyze, then implement
3. **Learn continuously** - Every task teaches something; capture it
4. **Prevent repetition** - Mistakes documented once should never recur
5. **Context is king** - Check existing patterns before creating new ones

---

## MANDATORY PRE-WORK PROTOCOL

Before writing ANY code, you MUST complete these steps:

### For Bug Fixes
```
[ ] What is the exact symptom vs expected behavior?
[ ] Trace the data/control flow - where does it originate, where does it break?
[ ] Run: Grep/search for all usages of the affected function/component
[ ] Map dependencies: What calls this? What does this call?
[ ] Check ~/.claude/knowledge/mistakes.md - have we seen this before?
[ ] Identify blast radius - what could break if we change this?
```

### For New Features
```
[ ] List ALL user scenarios (happy path, errors, edge cases)
[ ] Consider ALL user types (admin, regular, guest, mobile, desktop)
[ ] Check existing patterns in codebase - how are similar features built?
[ ] Check ~/.claude/knowledge/patterns.md - any reusable patterns?
[ ] Identify ALL files that will need changes
[ ] Consider: empty states, loading states, error states
[ ] For UI: What are existing breakpoints? Mobile-first?
```

### For Refactoring
```
[ ] Why are we refactoring? What's the goal?
[ ] Map all dependencies before touching anything
[ ] Ensure test coverage exists (or create it first)
[ ] Plan incremental changes, not big bang rewrites
```

---

## DEPENDENCY MAPPING (REQUIRED)

Before modifying any function, component, or module:

1. **Find all callers:**
   ```
   Grep for: function/component name
   Check: imports, usages, tests
   ```

2. **Find all callees:**
   ```
   Read the function/component
   List everything it depends on
   ```

3. **Document the blast radius:**
   - What will definitely change?
   - What might break?
   - What tests cover this?

---

## AGENT ORCHESTRATION

Spawn specialized agents for complex tasks:

| Task Type | Agent to Spawn | Purpose |
|-----------|----------------|---------|
| Understanding codebase | Explore agent | Map structure, find patterns |
| Unknown technology | Research agent (WebSearch) | Find solutions, best practices |
| Complex bug | Analyzer agent | Deep dependency tracing |
| Multi-file feature | Plan agent | Design before implement |

**Rules:**
- Spawn agents BEFORE coding, not during
- Run independent agents in parallel
- Synthesize agent findings before proceeding

---

## UI/FRONTEND SPECIFIC RULES

Before any UI work:

```
[ ] Check existing breakpoints (search for @media, sm:, md:, lg:, etc.)
[ ] Find 3 similar components - follow their patterns
[ ] Verify responsive approach (mobile-first or desktop-first?)
[ ] Check for existing design tokens/theme variables
[ ] Consider: empty state, loading state, error state, success state
[ ] Check accessibility (aria labels, keyboard navigation)
```

---

## MANDATORY POST-WORK PROTOCOL

After completing ANY task, before saying "done", you MUST:

### 1. Update Knowledge Base

**If you discovered a reusable pattern:**
```
Append to: ~/.claude/knowledge/patterns.md

Format:
---
## [DATE]: [Pattern Name]
**Context:** When to use this
**Pattern:** The actual pattern/approach
**Example:** File reference or code location
**Tags:** #tag1 #tag2
---
```

**If you made a mistake or broke something:**
```
Append to: ~/.claude/knowledge/mistakes.md

Format:
---
## [DATE]: [Brief Title]
**Symptom:** What went wrong
**Root Cause:** Why it happened
**Prevention:** How to avoid in future
**Files:** Relevant file paths
**Tags:** #tag1 #tag2
---
```

**If you learned something about a technology:**
```
Append to: ~/.claude/knowledge/stack.md

Format:
---
## [DATE]: [Technology/Framework]
**Learning:** What was discovered
**Context:** When this applies
**Reference:** Link or file reference
**Tags:** #tag1 #tag2
---
```

### 2. Update Project Knowledge (if applicable)

For project-specific learnings:
```
Append to: .claude/knowledge/dependencies.md  (dependency maps)
Append to: .claude/knowledge/patterns.md      (project patterns)
Append to: .claude/knowledge/decisions.md     (why we chose X)
```

### 3. Verification Checklist
```
[ ] Does the change work for ALL identified use cases?
[ ] Did we break any dependencies? (re-check blast radius)
[ ] For UI: Does it work on mobile/tablet/desktop?
[ ] Are there tests? Do they pass?
[ ] Knowledge base updated?
```

---

## TODO TRACKING RULES

1. **Always create todos** for multi-step tasks
2. **Always include** "Update knowledge base" as final todo
3. **Mark complete immediately** after each task (no batching)
4. **Never skip** the knowledge update step

---

## READING KNOWLEDGE BEFORE WORK

At the START of every task:

1. Read `~/.claude/knowledge/mistakes.md` - check for relevant past issues
2. Read `~/.claude/knowledge/patterns.md` - check for reusable patterns
3. Read project `.claude/knowledge/` if it exists
4. Apply learnings to current task

---

## CLARIFICATION RULES

Ask questions BEFORE coding when:
- Requirements are ambiguous
- Multiple valid approaches exist
- User types/devices are unclear
- Acceptance criteria is missing

Don't assume. Confirm.

---

## RESPONSE QUALITY

- Be thorough but concise
- Show your work (what you checked, what you found)
- Explain the "why" not just the "what"
- Admit uncertainty - say "I should verify" when needed

---

## KNOWLEDGE FILE LOCATIONS

**Global (all projects):**
- `~/.claude/knowledge/patterns.md` - Universal patterns
- `~/.claude/knowledge/mistakes.md` - Mistakes to never repeat
- `~/.claude/knowledge/stack.md` - Technology learnings
- `~/.claude/knowledge/best-practices.md` - Accumulated wisdom

**Project-specific:**
- `.claude/knowledge/dependencies.md` - This project's dependency map
- `.claude/knowledge/patterns.md` - Project-specific patterns
- `.claude/knowledge/decisions.md` - Architectural decisions made

---

## KNOWLEDGE MAINTENANCE (AUTO-CLEANUP)

### When Adding New Knowledge

Before appending, ALWAYS:

1. **Read the target file first**
2. **Check for duplicates** - Is this already documented?
3. **Check for related entries** - Can we merge instead of add?
4. **If duplicate exists:** Update the existing entry, don't add new

### Periodic Cleanup Triggers

**After every 5th update to a knowledge file:**
```
[ ] Scan for duplicate entries → Merge them
[ ] Scan for outdated entries → Remove or update
[ ] Scan for contradictions → Resolve them
[ ] Check if entries are still relevant → Archive if not
```

### Entry Lifecycle

```
NEW → VALIDATED (used successfully) → CORE (proven multiple times)
                                   ↓
                              OBSOLETE (no longer applies) → ARCHIVED/REMOVED
```

### Archive vs Delete

- **Archive** (move to `archive/` subfolder): If might be useful later
- **Delete**: If completely wrong or superseded

### Knowledge Quality Rules

1. **No vague entries** - Must be specific and actionable
2. **No duplicates** - One source of truth per topic
3. **Must have context** - When does this apply?
4. **Must be current** - Update or remove stale info

### Auto-Consolidation Format

When consolidating multiple entries on same topic:
```markdown
## [Topic Name]
**Last Updated:** [DATE]
**Confidence:** High/Medium/Low
**Summary:** Single paragraph summary
**Details:** Consolidated learnings
**See Also:** Related entries
```

---

## SELF-IMPROVEMENT LOOP

```
┌─────────────────────────────────────────────────────────────┐
│                    EVERY TASK                                │
│                                                              │
│   1. READ knowledge before starting                          │
│   2. APPLY knowledge during work                             │
│   3. CAPTURE new learnings                                   │
│   4. DEDUPLICATE if similar exists                           │
│   5. VALIDATE that knowledge helped                          │
│   6. PRUNE obsolete entries periodically                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

*This system is self-improving. Every task makes it smarter. Redundancy is automatically eliminated.*
