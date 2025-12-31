# UNIVERSAL PATTERNS

Reusable patterns discovered across all projects.

**Update Rules:**
- Before adding: Check if pattern already exists
- If similar exists: Merge, don't duplicate
- Include: When to use, example reference, tags

---

## Entry Template

```markdown
## [Pattern Name]
**Last Updated:** YYYY-MM-DD
**Confidence:** High/Medium/Low (based on times used successfully)
**Category:** #frontend #backend #architecture #testing #debugging

**When to Use:**
[Specific situation where this pattern applies]

**The Pattern:**
[Description of the approach]

**Example Reference:**
[File path or code location where this was used]

**Gotchas:**
[Things to watch out for]
```

---

## Patterns

<!-- New patterns will be appended below this line -->

## Auto-Login on Registration
**Last Updated:** 2026-01-01
**Confidence:** High
**Category:** #frontend #backend #auth

**When to Use:**
When a user creates an account via invitation link, they should be automatically logged in without requiring a separate login step.

**The Pattern:**
1. Registration endpoint returns `sessionToken` along with `nextAction` containing redirect info
2. Frontend stores sessionToken immediately after successful registration
3. Use backend's `nextAction.jobId` for redirect (preserves job context)
4. Fallback to URL params if nextAction missing

```javascript
// Frontend pattern (ClaimInvitePage, MagicLoginPage)
const result = await apiRequest('/api/auth/accept-invite', {
  method: 'POST',
  body: { token, newPassword, name, jobId, signerId }  // Pass all context!
});

if (result.sessionToken) {
  sessionStorage.setItem('sessionToken', result.sessionToken);
}

// Redirect using backend's nextAction
const redirectTo = result.nextAction?.jobId
  ? `/jobs/${result.nextAction.jobId}`
  : '/dashboard';
```

**Example Reference:**
- frontend/src/pages/public/ClaimInvitePage.jsx
- frontend/src/pages/public/MagicLoginPage.jsx

**Gotchas:**
- Must pass ALL context params (jobId, signerId) to backend - they won't be preserved otherwise
- Backend uses `determineNextAction()` which needs preferredJobId to route correctly
- Never redirect to `/login` after account creation - user is already logged in!


## SharpNote UI Component Library
**Last Updated:** 2026-01-01
**Confidence:** High
**Category:** #frontend #ui #tailwind #design-system

**When to Use:**
When building new UI features or refactoring existing components in the SharpNote frontend.

**The Pattern:**
Use the shared UI component library at `frontend/src/components/ui/` which implements the SharpNote Style Guide:

```javascript
import {
  Card, CardHeader, CardTitle, CardContent,
  Button, IconButton,
  Badge, StatusBadge,
  Input, Select, FormField,
  Table, TableHeader, TableRow, TableCell,
  Drawer, DrawerSection,
  Alert, EmptyState,
  Accordion, AccordionItem, Section,
  Breadcrumbs, JobBreadcrumbs,
} from '@/components/ui';
```

**Key Design Tokens:**
- Cards: `rounded-xl border border-slate-200 bg-white shadow-sm`
- Buttons: Primary (bg-blue-600), Secondary (border-slate-200), Tertiary (text-slate-700)
- Badges: Neutral/Success/Warning/Danger/Info variants with auto-mapping from status strings
- Spacing: gap-4 (compact), gap-6 (spacious)
- Typography: text-sm for body, text-xs for labels, font-semibold for headings

**Example Reference:**
- Component library: frontend/src/components/ui/
- Title Company Dashboard: frontend/src/components/dashboard/MetricCards.jsx
- Job Details Header: frontend/src/components/job/JobHeader.jsx
- Session signer list: frontend/src/components/session/SignerList.jsx

**Gotchas:**
- Always use Lucide icons (h-4 w-4 for inline, h-5 w-5 for buttons)
- Badge component auto-maps common status strings to variants
- Drawer component handles escape key and body scroll lock automatically
- Use Tailwind classes directly, design tokens are in tailwind.config.js

