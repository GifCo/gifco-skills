---
name: quick-task
description: Make a focused implementation change with minimal complexity and targeted verification. Use when the user asks for a quick task with limited testing and no browser or computer-use validation.
---

Keep the implementation simple and focused on the requested outcome. Follow existing patterns and make the smallest coherent change that fully solves the task. Avoid speculative abstractions, unnecessary dependencies, and unrelated refactoring.

Run only specific, targeted tests directly relevant to the code or behavior being changed. Do not run the entire test suite. Do not use computer-use tools, Playwright, or any browser-based testing or validation, including manual browser checks.

Keep the handoff brief: summarize the change, what you verified, and any relevant verification gaps.
