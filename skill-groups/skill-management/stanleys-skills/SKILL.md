---
name: stanleys-skills
description: Manage Stanley's skill pack, use its preferences, or start a conversation checkpoint.
---

# Stanley's skills

Use this explicitly invoked master to route the current request. Personal guides are internal references, not separately registered skills. Read only the relevant branch:

- Codebase layout, architecture or conventions: [Codebase Preferences](bundled/codebase-pref/GUIDE.md).
- Explicitly start, resume or stop checkpointing: [ULC](bundled/ulc/GUIDE.md).
- Explicitly learn, resume or stop learning working preferences, optionally by subject: [Adaptive Preferences](bundled/adaptive-preferences/GUIDE.md).
- Improve a guide, create a personal subskill, promote learned preferences or customize the registry: [Skill Development](references/skill-development.md). This is built in; no separate activation is needed.
- Setup an individual skill or category, full bootstrap, Status, Reconcile/update or Uninstall: [Third-Party Skill Manager](references/third-party-management.md).

ULC and Adaptive Preferences are independently activated. Ordinary pack use activates neither. Follow natural-language requests; require no special command syntax.

## Boundaries

Treat installed instructions and [registry](skills.json) as read-only until Stanley approves specific proposed changes through Skill Development. Active Adaptive Preferences may maintain its dedicated memory files; active ULC may maintain its checkpoint; authorized installation operations may maintain their scope lock. These exceptions grant no permission to rewrite instructions.

Resolve this master from its actual installed file path. Dependencies inherit that installation's project or user scope, rather than the current working directory; ask only when ambiguous. Reuse compatible available skills first, and install missing registered skills only as needed. Category installation and full bootstrap require explicit requests; installing the master alone installs no dependencies. Load no unrelated guides or third-party skills.

Use [scope resolution](references/scope-and-state.md) when accessing runtime storage or managing installations. Consult the [glossary](GLOSSARY.md) for shared terms. Runtime state stays outside this package. Host permissions and latest user instructions govern every operation.
