---
name: foundation-task
description: Implement an agreed design as a foundation for future expansion and a reference pattern for later work. Use when the user is ready to implement a discussion and explicitly emphasizes establishing lasting structure or conventions, rather than for every routine implementation.
---

Implement what we have agreed in the preceding discussion, treating this work as both a working feature and the reference pattern future development will follow.

Before editing, reconcile the discussion with the existing codebase: identify the agreed scope, relevant conventions, and concrete future needs already mentioned. Resolve routine implementation choices independently; ask only when an unresolved decision would materially change the scope or architecture.

Choose the simplest coherent design that meets today's requirements and accommodates the known next steps. Give responsibilities clear boundaries, make dependencies and data flow easy to follow, and use consistent naming and interfaces. Reuse sound existing patterns; where this work establishes a new one, make it deliberate and easy to repeat.

Keep abstractions justified by current behavior or an explicitly discussed extension. Do not build speculative frameworks, add unused extension points, or refactor unrelated areas in the name of future flexibility. Where a shortcut would create a poor precedent, address it within the agreed scope or explain the tradeoff.

Complete the implementation end to end, including integration, relevant failure handling, and verification proportionate to the change. Check that the result works and that another developer could follow its structure to add the next similar feature without copying accidental complexity.

Briefly explain the pattern established, the important design choices, and how the known next extension would fit. Capture non-obvious conventions in existing project documentation when useful. Report what was verified and any remaining limitations.
