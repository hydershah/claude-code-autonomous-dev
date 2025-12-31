# Claude Code Autonomous Development System

A self-improving development framework for Claude Code that automatically learns from every task, prevents repeated mistakes, and maintains a growing knowledge base.

## The Problem

When working with AI coding assistants:
- Bug fixes are often shallow - fixing symptoms, not root causes
- New features miss edge cases and use cases
- Changes break dependencies that weren't mapped
- The same mistakes get repeated across sessions
- Context is lost between conversations

## The Solution

This system creates an **autonomous, self-improving loop**:

```
Work → Learn → Document → Improve → Work Better → Learn More...
```

Every task:
1. **Reads** past knowledge before starting
2. **Applies** learned patterns during work
3. **Captures** new learnings after completion
4. **Deduplicates** and maintains knowledge quality

## What's Included

### Global System (`~/.claude/`)

```
~/.claude/
├── CLAUDE.md                    # Master autonomous rules
├── knowledge/
│   ├── patterns.md              # Reusable patterns discovered
│   ├── mistakes.md              # Mistakes to never repeat
│   ├── stack.md                 # Technology learnings
│   └── best-practices.md        # Accumulated wisdom
└── commands/
    ├── preflight.md             # Pre-work checklist
    ├── learn.md                 # Capture learnings
    ├── analyze.md               # Dependency analysis
    ├── review.md                # Self-review before commit
    ├── bug.md                   # Bug fix protocol
    └── feature.md               # Feature implementation protocol
```

### Project Template (`.claude/`)

```
.claude/
├── CLAUDE.md                    # Project-specific instructions
└── knowledge/
    ├── dependencies.md          # Module/component relationships
    ├── patterns.md              # Project-specific patterns
    └── decisions.md             # Architectural decisions
```

## Installation

### 1. Install Global System

```bash
# Clone this repo
git clone https://github.com/hydershah/claude-code-autonomous-dev.git

# Copy global files to ~/.claude/
cp -r claude-code-autonomous-dev/global/* ~/.claude/
```

### 2. Set Up a Project

```bash
# Copy project template to your project
cp -r claude-code-autonomous-dev/project-template/.claude /path/to/your/project/

# Edit .claude/CLAUDE.md with your project details
```

## Available Commands

| Command | Purpose |
|---------|---------|
| `/preflight [task]` | Run before starting any task - reads knowledge, plans approach |
| `/bug [description]` | Full bug fix protocol with root cause analysis |
| `/feature [description]` | Feature implementation with use case coverage |
| `/analyze [target]` | Deep dependency analysis of function/component |
| `/learn` | Capture and document learnings after work |
| `/review` | Self-review checklist before committing |

## How Auto-Learning Works

### Knowledge Capture

After every task, Claude automatically updates:

**For global learnings:**
- `~/.claude/knowledge/patterns.md` - Reusable approaches
- `~/.claude/knowledge/mistakes.md` - Errors and prevention
- `~/.claude/knowledge/stack.md` - Technology quirks

**For project learnings:**
- `.claude/knowledge/dependencies.md` - Code relationships
- `.claude/knowledge/patterns.md` - Project conventions
- `.claude/knowledge/decisions.md` - Why choices were made

### Knowledge Maintenance

The system automatically:
- Checks for duplicates before adding
- Merges related entries
- Updates outdated information
- Removes obsolete entries

## Key Workflows

### Bug Fix Protocol

```
1. Check knowledge for similar past issues
2. Define symptom vs expected behavior
3. Trace data flow to find root cause
4. Map dependencies (blast radius)
5. Implement minimal fix
6. Verify no regressions
7. Document learnings
```

### Feature Protocol

```
1. Check knowledge for reusable patterns
2. List ALL use cases (happy, error, edge)
3. Consider ALL user types (admin, mobile, etc.)
4. Find existing patterns to follow
5. Plan implementation with dependencies
6. Build incrementally with verification
7. Document patterns and decisions
```

## Configuration

### Global Rules

Edit `~/.claude/CLAUDE.md` to customize:
- Pre-work requirements
- Post-work requirements
- Agent orchestration rules
- UI/frontend specific rules

### Project Rules

Edit `.claude/CLAUDE.md` in your project to specify:
- Tech stack details
- Project structure
- Code style preferences
- Project-specific rules

## Philosophy

1. **Go deep, not shallow** - Understand root causes
2. **Think before coding** - Explore, analyze, then implement
3. **Learn continuously** - Every task teaches something
4. **Prevent repetition** - Document once, remember forever
5. **Context is king** - Check existing patterns first

## Contributing

Contributions welcome! Please:
1. Follow the existing knowledge file formats
2. Add learnings to appropriate files
3. Test commands before submitting

## License

MIT

---

*Built for developers who want AI assistance that actually gets smarter over time.*
