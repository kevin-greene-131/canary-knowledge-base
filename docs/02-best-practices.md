# Building Agentic QA Workflows

This document outlines best practices for creating and maintaining automated QA workflows with Canary and how to integrate those workflows into a continuous feedback loop using OpenCode.

## The "Detect-Diagnose-Patch" Loop

Instead of manually triaging failing tests, we aim for a fully automated pipeline:

1. **Detect (Canary):** The scheduled Canary test runs on staging/production and fails. Canary's internal AI immediately flags the failure, captures network/console logs, and writes a preliminary root cause analysis (e.g., "Software Bug" vs "Test Flake").
2. **Diagnose (OpenCode Skill):** An engineer (or an automated trigger) invokes the `canary-issue-resolver` skill. The agent pulls the issue ID, fetches the exact server logs from the environment (e.g., Fly.io), and cross-references the error with the application codebase.
3. **Patch (OpenCode):** The agent generates a definitive Markdown specification detailing exactly what files need to change. If authorized, the agent can directly apply the fix to the codebase and verify the build.

## Writing Resilient Canary Instructions

When authoring plain-text test cases in Canary, keep the following principles in mind to reduce "Agent Confusion" (test flakes):

*   **Be Explicit with Assertions:** Don't just say "verify it worked". Say "Verify that the 'Success' banner appears and the table row count increases by 1."
*   **Target Precise Elements:** If multiple buttons have the same text (e.g., "Edit"), specify the context: "Click the Edit button inside the 'Current Requirements' card."
*   **Handle Async State:** If an action triggers a background save, instruct the agent to wait for the result: "Click Save and wait for the 'Saved' indicator to appear before clicking Next."
*   **Avoid Opening Unnecessary Dialogs:** As seen in past triage, if the agent gets lost, it might start clicking random icons to find missing text. Be specific about the happy path.

## Triaging "Agent Confusion"

When Canary diagnoses an issue as `Agent Confusion (9000% confidence)`, it usually means the application state was healthy, but the DOM structure or test instructions caused the agent to misread the page.

**Standard Fixes:**
1.  **Frontend:** Add `data-testid` attributes to critical actionable elements so the agent can find them deterministically.
2.  **Frontend:** Wrap dynamic state text (e.g., "1 selected") in ARIA-live regions so the agent registers state changes immediately after dialogs close.
3.  **Canary Script:** Update the flow script to be more explicit about what element to click and what intermediate states to wait for.
