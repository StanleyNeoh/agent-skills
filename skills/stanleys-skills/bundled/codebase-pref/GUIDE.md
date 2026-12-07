# Stanley's Codebase Preferences

Apply these defaults across projects. Follow the user's explicit decisions and the project's actual platform and compatibility requirements.

## Work through the codebase

- At the start, ask how the current project should handle breaking changes and backward compatibility. Use an answer already given for this work, and carry it forward until the user updates it. Establish deployment status, active consumers, and persisted data when they matter to the decision.
- Review one folder and one decision at a time. Explain what the files do in plain language, give candid feedback, and explain unfamiliar concepts before asking for a decision. Choose names that communicate responsibility and call out vague names with a concrete alternative.
- Before removing obsolete code, models, or fields, check references, entry points, and persisted data as applicable. Preserve behavior still in use. When the user allows breaking changes in a pre-production project, prefer removing redundancy over keeping compatibility machinery. Revisit the choice when deployed users or required migrations are involved.

## Related skills

Resolve these by name in the available skills and consult only the ones relevant to the decision. Reuse compatible installed skills; for a missing registered dependency, follow the [Third-Party Skill Manager](../../references/third-party-management.md) to install it on demand in the master's inherited scope. Do not silently update an existing dependency.

- `codebase-design` for module depth, seam placement, and testing through the interface.
- `arch-solid` for responsibility, dependency direction, interface segregation, and behavioral substitutability.
- `design-patterns` for choosing a pattern when the problem calls for one, such as Adapter or Strategy for interchangeable implementations.
- `electron-development` for main, preload, and renderer responsibilities, IPC, and process isolation in Electron projects.
- `vercel-composition-patterns` for React component interfaces, explicit variants, and shared state ownership.
- `vercel-react-best-practices` for React rendering, async work, and bundle performance. Apply its framework-specific rules where that framework is in use.

## Evolve preferences

Use established preferences for layout, architecture and conventions; infer no additional folder structure or technology defaults. To incorporate later learning, use [Skill Development](../../references/skill-development.md), filtering sources to the relevant codebase subject and previewing the changes for approval. Project conventions remain project-specific unless Stanley explicitly approves broader scope.
