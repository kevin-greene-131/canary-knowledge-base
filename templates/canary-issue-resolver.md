Name: Canary Issue Resolver
Description: Triage Canary QA issues, cross-reference with Fly.io server logs, analyze codebase/git history, and generate executable bug-fix specs.
---

# Canary Issue Resolver

Cross-reference Canary-detected issues with Fly.io server logs to identify root causes, check against recent git history to see if the bug was already inadvertently fixed, and output actionable debugging specs.

## Prerequisites
- `canary` CLI installed and authenticated (`canary login`)
- `fly` / `flyctl` CLI installed and authenticated (`fly auth login`)

## Workflow

### 1. Fetch Issues from Canary
List recent open issues to identify targets for investigation:
```bash
canary issues list --status open --format markdown
```

### 2. Get Issue Details
Fetch full diagnostics for the chosen issue:
```bash
canary issues get <issue-id> --format markdown
```
*Pay attention to timestamps, URLs/endpoints, error messages, and HTTP status codes. Determine if the issue applies to `ragtime` (production) or `ragtime-staging` based on the issue tags or URL.*

### 3. Access Fly.io Server Logs
Cross-reference the issue details with server logs from the corresponding Fly.io application.

**For Staging Issues (`ragtime-staging`):**
```bash
# Search logs matching the error text or endpoint
fly logs -a ragtime-staging | grep -i "<error-text-or-path>"
# Or fetch logs from a specific time window
fly logs -a ragtime-staging --since <ISO-timestamp>
```

**For Production Issues (`ragtime`):**
```bash
fly logs -a ragtime | grep -i "<error-text-or-path>"
fly logs -a ragtime --since <ISO-timestamp>
```

### 4. Cross-Reference Code & Git History
- **Code Search:** Use `grep` and `glob` to locate the endpoints, database queries, or UI components mentioned in the Canary issue and Fly logs.
- **Git History Check:** Determine if a recent commit might have already touched this area (meaning the issue was fixed but Canary hasn't cleared it yet):
  ```bash
  git log -n 5 -p <file-path-of-bug>
  # or search commit messages for related keywords
  git log --oneline --grep="<related-keyword>"
  ```

### 5. Analysis & Specification Generation
Correlate the timestamps, errors, code paths, and git history to identify the root cause. 

Once the root cause and required changes are identified, draft a detailed solution and save it as a Markdown specification file in the `specs/bugs/` directory (e.g., `specs/bugs/canary-<issue-id>.md`). 

The spec must contain:
1. **Issue Summary:** What Canary caught vs. what the Fly logs reveal.
2. **Status:** New Bug / Already Fixed in recent commit (link to commit).
3. **Root Cause Analysis:** The code path producing the error.
4. **Implementation Plan:** Explicit file paths and code changes required to resolve it.
5. **Verification Steps:** How to test that the fix worked.
