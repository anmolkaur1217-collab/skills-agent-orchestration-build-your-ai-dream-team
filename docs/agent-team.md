# Agent team

I will use the following custom agent team from GitHub Copilot CLI in a Codespace to build Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Definition |
|---|---|---|---|
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist team, creates phases, delegates work with explicit file scopes, and verifies that the integrated dashboard hangs together. It coordinates from GitHub Copilot CLI but does not implement the dashboard itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard's code and runnable application support, including clear, deterministic, testable behavior and the assigned launch configuration. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, information hierarchy, responsive behavior, visual clarity, and the polished Project Pulse dashboard styling. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator will run the Planner first, then coordinate the Designer and Coder in phases so that independent work can proceed in parallel while overlapping or dependent work remains sequential.
