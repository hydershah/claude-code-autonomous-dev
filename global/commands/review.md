# Self-Review Before Commit

Review the changes made before finalizing.

## Checklist

### 1. Requirements Check
- [ ] Does the change meet ALL stated requirements?
- [ ] Are all use cases handled?
- [ ] Are edge cases covered?

### 2. Dependency Check
- [ ] Did we verify all callers of modified code?
- [ ] Did we check all dependencies of modified code?
- [ ] Are there any unintended side effects?

### 3. UI Check (if applicable)
- [ ] Does it work on mobile?
- [ ] Does it work on tablet?
- [ ] Does it work on desktop?
- [ ] Empty state handled?
- [ ] Loading state handled?
- [ ] Error state handled?
- [ ] Follows existing UI patterns?

### 4. Code Quality
- [ ] Follows existing code style?
- [ ] No obvious bugs introduced?
- [ ] No security vulnerabilities?
- [ ] No hardcoded values that should be configurable?

### 5. Test Check
- [ ] Existing tests still pass?
- [ ] New tests added for new functionality?
- [ ] Edge cases tested?

### 6. Knowledge Update
- [ ] Patterns discovered → added to patterns.md?
- [ ] Mistakes made → added to mistakes.md?
- [ ] Stack learnings → added to stack.md?
- [ ] Dependencies found → added to dependencies.md?

---

## Final Verification

Re-read the original request and verify the change satisfies it completely.

If any items are not checked, address them before marking complete.
