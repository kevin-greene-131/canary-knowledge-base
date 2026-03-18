# Introduction to Canary Automated Testing

Canary is a QA platform that uses an agentic AI to convert plain text test cases into scheduled end-to-end tests on your application.

Instead of writing rigid, brittle test scripts (like traditional Selenium or Cypress scripts), you write instructions as if you were speaking to a human QA tester. The agent clicks through your application, reads the DOM, takes screenshots, evaluates states, and reports errors.

## Key Capabilities

1.  **Plain Text Instructions:** Write tests in natural language.
2.  **Visual and DOM Evaluation:** The agent "sees" the page and can make judgments based on visual state and accessibility trees.
3.  **Self-Healing:** Because it operates on natural language, minor UI changes (like moving a button or changing its color) often won't break the test.
4.  **Deep Diagnostics:** When a test fails, Canary captures:
    *   Network request failures (4xx/5xx).
    *   Console error logs.
    *   Video timelines of the agent's actions.
    *   The agent's internal "thoughts" and reasoning.
    *   An AI-driven root cause analysis (e.g., "Agent Confusion" vs. "Software Bug").

## The CLI Tool

Canary provides a powerful CLI tool for interacting with your test suite and fetching issues.

### Basic Commands

*   `canary login`: Authenticate your CLI.
*   `canary issues list --status open --format markdown`: List all currently open failing test issues.
*   `canary issues get <issue-id> --format markdown`: Fetch deep diagnostics, reproduction steps, and root cause analysis for a specific issue.

## Integrating Canary with Development Workflows

The true power of Canary is unleashed when integrated with developer tooling. By combining Canary's deep diagnostics with server logs and codebase analysis, we can automate the triage and bug-fixing process.

See the `templates/` directory for examples of how to integrate Canary with AI coding agents like OpenCode.
