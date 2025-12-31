# Deep Dependency Analysis

Analyze dependencies for: $ARGUMENTS

## Process

### 1. Find the Target
Locate the function, component, or module specified.

### 2. Map Upstream (Who Calls This?)

```
Search for:
- Direct function/method calls
- Component usage in JSX/templates
- Imports of this module
- Event handlers that trigger this
- API routes that use this
```

Create a list:
```
CALLERS:
- file1.ts:line → calls targetFunction
- file2.tsx:line → uses <TargetComponent>
- ...
```

### 3. Map Downstream (What Does This Call?)

```
Read the target and identify:
- Functions it calls
- Components it renders
- APIs it fetches
- State it modifies
- Side effects it triggers
```

Create a list:
```
DEPENDENCIES:
- calls → helperFunction (from utils.ts)
- renders → <ChildComponent>
- modifies → userState
- ...
```

### 4. Identify Blast Radius

Based on the mapping:
- What MUST change if this changes?
- What MIGHT break if this changes?
- What tests cover this flow?

### 5. Create Dependency Diagram

```
[Caller A] ──→ ┌─────────────┐ ──→ [Dependency 1]
[Caller B] ──→ │   TARGET    │ ──→ [Dependency 2]
[Caller C] ──→ └─────────────┘ ──→ [Dependency 3]
```

### 6. Document in Project Knowledge

If this analysis reveals non-obvious relationships:
→ Append to `.claude/knowledge/dependencies.md`

---

Perform the analysis and report findings.
