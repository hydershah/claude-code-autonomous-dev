# MISTAKES - NEVER REPEAT

Documented failures and how to prevent them.

**Update Rules:**
- Every bug caused by oversight → Add here
- Every "I should have checked X" → Add here
- Before adding: Check if same mistake already documented
- Include: Symptom, root cause, prevention steps

---

## Entry Template

```markdown
## [Brief Title]
**Date:** YYYY-MM-DD
**Severity:** Critical/High/Medium/Low
**Category:** #dependency #ui #logic #async #state #integration

**Symptom:**
[What went wrong - the visible problem]

**Root Cause:**
[Why it happened - the actual issue]

**What I Should Have Done:**
[The check/step that would have prevented this]

**Prevention Checklist:**
[ ] Step 1 to check before similar changes
[ ] Step 2 to verify
[ ] Step 3 to confirm

**Files Involved:**
[Relevant file paths for reference]
```

---

## Mistakes Log

<!-- New mistakes will be appended below this line -->

## Error Fallback Allows Bypass
**Date:** 2026-01-01
**Severity:** Critical
**Category:** #security #logic #integration

**Symptom:**
Signers in Israel joined notary session without completing ID verification or adding signature/initials. They bypassed all eligibility gates.

**Root Cause:**
In `requireSigningEligibility.js:282-284`, when the ID verification database lookup fails (timeout, connection error), the code defaults `hasValidId = true` instead of blocking access:
```javascript
} catch (err) {
  hasValidId = true; // WRONG - should fail closed, not open
}
```

**What I Should Have Done:**
- Security gates should ALWAYS fail closed (deny access on error)
- Never use optimistic defaults for security checks
- Add explicit error handling that blocks access when verification fails

**Prevention Checklist:**
- [ ] When writing auth/security middleware, ensure all catch blocks DENY by default
- [ ] Search for patterns like `= true` in catch blocks for security code
- [ ] Add integration tests that simulate DB timeouts and verify access is denied

**Files Involved:**
- backend/middleware/requireSigningEligibility.js:282-284

---

## Mobile UI Gating Too Strict
**Date:** 2026-01-01
**Severity:** High
**Category:** #ui #mobile #logic

**Symptom:**
Mobile users couldn't see the menu to add signature/ID during call. Menu completely invisible on their devices.

**Root Cause:**
The MobileSignerMenu component has overly strict conditions:
```javascript
{isSignerMobileSession && role === 'signer' && (...)}
```
- `isSignerMobileSession` requires viewport < 900px (tablets fail)
- `role === 'signer'` excludes witnesses and other valid roles
- The conditions don't account for real-world device variations

**What I Should Have Done:**
- Test on actual mobile devices with different screen sizes
- Use a more inclusive role check (`['signer', 'witness', 'observer'].includes(role)`)
- Consider using CSS media queries instead of JS viewport checks for critical UI

**Prevention Checklist:**
- [ ] Test mobile UI on tablets in landscape mode
- [ ] Use inclusive checks for role-based UI (array.includes vs exact match)
- [ ] Never assume screen size perfectly maps to device type

**Files Involved:**
- frontend/src/pages/session/UnifiedSession.jsx:2807

---

## Audio Republish Race Condition
**Date:** 2026-01-01
**Severity:** High
**Category:** #async #webrtc #integration

**Symptom:**
In multi-signer sessions, some signers couldn't hear the notary while others could. Resetting didn't reliably fix it. Audio routing was inconsistent.

**Root Cause:**
When multiple participants join simultaneously, the audio republish logic in `useTwilioVideo.js:800-820` uses a fixed 800ms timeout for each participant. This causes:
1. Race conditions when republishes overlap
2. Insufficient time for high-latency participants (overseas) to complete subscription
3. No retry mechanism if republish fails

**What I Should Have Done:**
- Add staggered delays based on participant count
- Implement retry logic for audio republish
- Add explicit audio subscription verification before declaring success

**Prevention Checklist:**
- [ ] For WebRTC operations, always account for high-latency scenarios (300ms+)
- [ ] Use staggered/debounced timers when multiple events can fire rapidly
- [ ] Add retry logic for media track operations
- [ ] Test with simulated network latency (Chrome DevTools throttling)

**Files Involved:**
- frontend/src/hooks/useTwilioVideo.js:800-820

---

## Registration Flow Loses Job Context
**Date:** 2026-01-01
**Severity:** High
**Category:** #frontend #state #integration

**Symptom:**
New signers who clicked invitation emails were getting lost after registration. They had to login again, often couldn't remember their new password, and didn't know which job to access.

**Root Cause:**
The ClaimInvitePage extracted `jobId` and `signerId` from the URL (line 16-17) but never sent them to the backend when calling `/api/auth/accept-invite`. The backend already supported these params (auth.js:1370) but never received them:
```javascript
// BEFORE (broken):
body: { token, newPassword: password, name: name.trim() }

// AFTER (fixed):
body: { token, newPassword: password, name: name.trim(), jobId, signerId }
```

Additionally, the sessionToken from the response wasn't being stored, so the user wasn't actually logged in despite account creation succeeding.

**What I Should Have Done:**
- When frontend extracts context from URL, verify ALL context is passed to backend
- Compare similar flows (MagicLoginPage worked correctly) to identify gaps
- Test the full user journey, not just the API call

**Prevention Checklist:**
- [ ] When URL contains context params, trace them through to the backend call
- [ ] If registration/login returns sessionToken, store it immediately
- [ ] Use backend's nextAction for redirects rather than just URL params
- [ ] Compare working similar flows when fixing broken ones

**Files Involved:**
- frontend/src/pages/public/ClaimInvitePage.jsx:44-69

---

## Signer Tag Colors Swap When Adding New Signers
**Date:** 2026-01-01
**Severity:** High
**Category:** #backend #logic #data-integrity

**Symptom:**
When a notary adds a signer or witness to an existing job, all existing tags change colors. For example, if Signer 1 has blue tags and you add Signer 2, the blue tags become green and vice versa. All tagging work must be deleted and redone.

**Root Cause:**
The `color_key` (persistent color assignment) was being assigned to NEW signers by checking for **non-NULL** colorKeys only:
```javascript
// BEFORE (broken):
'SELECT color_key FROM signers WHERE job_id = :jobId AND color_key IS NOT NULL'
```
If existing signers had NULL colorKey (from old data or missed migrations), the query found nothing, so the new signer got `signer1` (blue). Then the frontend fallback logic assigned the old signer to `signer2` (green) - colors swapped!

**What I Should Have Done:**
- When adding a new signer, FIRST backfill any existing signers with NULL colorKey based on their creation order
- Only THEN determine the next available colorKey slot for the new signer
- Handle both snake_case (`color_key`) and camelCase (`colorKey`) column names

**Prevention Checklist:**
- [ ] When querying for "used" values, consider what happens if older records have NULL
- [ ] Always backfill missing data before making decisions based on "what's already used"
- [ ] Test the "add item to existing collection" flow, not just "create new collection"
- [ ] Handle both snake_case and camelCase column naming conventions

**Files Involved:**
- backend/routes/jobs.js:779-826 (add signer endpoint 1)
- backend/routes/jobs.js:5937-5985 (add signer endpoint 2)
- backend/routes/jobs.js:5663-5671 (job creation bulk insert)

---

## Frontend API Methods Missing for Backend Routes
**Date:** 2026-01-01
**Severity:** High
**Category:** #integration #frontend #api

**Symptom:**
InstantJobAlertPanel component calls `GNWAPI.instantAccept()`, `GNWAPI.instantDecline()`, `GNWAPI.instantPending()` but these methods don't exist in apiClient.js. The instant job alert system appears broken because notaries can't accept/decline jobs.

**Root Cause:**
When building the instant job alert system, the backend routes were created at `/api/gnw/instant-alert/*` but the corresponding frontend API client methods were never added to the GNWAPI object in apiClient.js. The component was written assuming the methods existed.

**What I Should Have Done:**
- When creating a new backend API, immediately add the corresponding frontend API methods
- Before committing frontend code that calls API methods, verify those methods exist
- Use TypeScript or at minimum grep for undefined method calls

**Prevention Checklist:**
- [ ] New backend routes → immediately add to frontend apiClient.js
- [ ] Before using `XYZAPI.newMethod()`, verify it exists in apiClient.js
- [ ] Grep for "GNWAPI." (or any API object) usage and verify all methods are defined

**Files Involved:**
- frontend/src/services/apiClient.js:310-325 (GNWAPI object was missing methods)
- frontend/src/components/notary/InstantJobAlertPanel.jsx (uses missing methods)
- backend/routes/gnw.js (has the routes that were never wired)

