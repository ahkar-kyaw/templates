# Code Rules

- Write plain, explicit, idiomatic code. Prefer readability over cleverness or brevity.
- Use the chosen language’s conventional project structure. Group source code by clear responsibility; create additional folders only when needed.
- Keep production source in src/, meaningful tests and fixtures in tests/, current documentation in docs/, archived project material in docs/archives/, and temporary/generated output in build/. Configure tools accordingly.
- Implement the requested behavior without adding speculative features, configuration, extension points, or infrastructure.
- Use direct control flow. Introduce layers, interfaces, wrappers, and dependencies only when they solve a concrete problem.
- Separate reusable calculations, validation, and transformations from input/output when this improves testing or reuse. Do not force architectural layers into simple code.
- Maintain one authoritative implementation of each repeated behavior. Reuse shared calculations, validation, constants, and components rather than maintaining copies. Similar-looking code should share an implementation only when it represents the same concept.
- Use descriptive names, consistent terminology, and structured types. Avoid vague abbreviations and catch-all modules.
- Validate external inputs and preserve meaningful units, dates, versions, and other context. Distinguish missing information from failure.
- Handle errors honestly. Do not swallow failures, fabricate fallback values, or report unsuccessful operations as successful.
- Write comments for maintainers. Explain non-obvious rationale, constraints, contracts, and workarounds; omit obvious code narration.
- Keep conversational monologues, chat references, implementation-session notes, and self-praise out of source code, documentation, logs, and interfaces.
- Keep tutorials and line-by-line explanations in chat or explicitly requested teaching documents.
- For projects with a UI: give each action one primary location, group related controls, and avoid scattered equivalent widgets. Keep copy concise and task-focused.
- Make implemented features functional. Clearly identify demo data and accurately represent incomplete, unavailable, empty, loading, and error states where applicable.
- Remove abandoned code and temporary debug output. Archive superseded documents and retained out-of-scope project material after confirming they are no longer required by active code or documentation.
- Test important outcomes, nontrivial logic, boundaries, failure paths, and regressions. Do not mechanically test every function or mirror implementation details.
- Run checks appropriate to the change. Never weaken checks or suppress diagnostics merely to obtain a passing result.
- Optimize against demonstrated needs and measurements. Do not introduce complexity based on assumed performance benefits.
- Before handoff, review changed code, comments, documentation, and any interface against these rules.
- End each implementation with the result, checks performed, remaining limitations, and a proposed commit message.


# Milestones

- M1: 