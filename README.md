# Canary Knowledge Base

Welcome to the Canary Knowledge Base repository. This repository serves as a centralized hub for knowledge sharing, documentation, and tooling integration for Canary QA automated testing.

Our primary focus is integrating **Canary's agentic testing capabilities** with our internal developer workflows and other AI agents (like OpenCode) to create a seamless detect-diagnose-patch pipeline.

## Repository Structure

*   **`/templates/`**: Contains reusable skill templates (e.g., OpenCode skills) that teams can drop into their local repositories to enable automated QA triage.
*   **`/docs/`**: Personal and team documentation on how to write effective Canary flows, best practices for agent instructions, and guides on building robust testing pipelines.

## Getting Started

If you are new to Canary, check out the documentation in the `/docs/` directory.

### Quick Start: OpenCode Integration
If you use OpenCode, you can add the `canary-issue-resolver` skill to your local repository to automatically triage and fix failing tests.

1. Copy the `templates/canary-issue-resolver.md` file.
2. Place it in your repository at `.opencode/skills/canary-issue-resolver/SKILL.md`.
3. Invoke the skill using your agent.

---
*Maintained by the QA and Dev Tooling Team.*
