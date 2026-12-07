# Installation safety and recovery

Apply these invariants before each Setup, Reconcile/update or Uninstall mutation. A manifest is desired configuration; the per-scope lock is verified runtime ownership evidence. Preserve existing lock schema/unknown fields when compatible. If its format or provenance cannot be interpreted safely, report and stop mutations rather than replacing it.

## Paths and ownership

- Validate unique safe skill/group names: lowercase letters, digits and single internal hyphens, under 64 characters; reject dot segments, separators, absolute paths, Windows reserved names and case-folded collisions. Treat source paths as repository-relative paths; reject absolute/drive/UNC paths, traversal and escapes. A registered path ending in SKILL.md selects its parent directory.
- Inspect each target and ancestor with non-following metadata, including dangling links and reparse points. Validate lexical containment and resolved ancestors against the intended root before writes. Reject redirected ancestors escaping scope; an intentional group-link leaf is allowed only with the validated expected target. Apply the same containment checks to staged source trees and bundled paths; do not copy an upstream symlink that escapes the staged skill or would redirect installed writes.
- Check bundled subskills contain GUIDE.md and other skills SKILL.md. Existing correct compatible items are unowned unless a valid prior lock proves pack creation. Neither historical inventory nor a matching name/fingerprint grants ownership.
- Fingerprint actual regular skill contents deterministically: sorted relative paths, file bytes and node types/link target text. Ignore no potentially modified skill file merely because it is hidden. Keep volatile staging/Git metadata outside the installed skill; record the fingerprint algorithm so comparisons stay meaningful. Inspect links without following them. Preserve items with incompatible or unverifiable fingerprint evidence.

## Journal every mutation

Serialize writers for this scope using an exclusive lock/claim supported by the host; if busy, report and stop rather than overwrite another writer. This is separate from the persistent journal. Re-read the lock and target immediately before each operation.

Before changing a target, atomically write a pending record using a same-directory temporary lock file and atomic replacement. If journaling fails, perform no target mutation. Include operation ID/type, validated scope root and relative target, ownership, expected prior fingerprint or link type/target (or absence), source URL/path/revision, intended result, and status. Journal creation of owned group directories too. Preserve prior records and unknown unrelated fields. Use the host's permissions for all writes.

Recheck preconditions just before applying. For an update, keep a recoverable staged/backup copy until verified; journal backup/replacement paths and validate their containment. Verify resulting fingerprint or link type/target, then atomically mark completion and record the new fingerprint only after success. Retain ownership across runs. If completion recording fails after mutation, keep the pending record and report the uncertain state; do not present the operation as fully completed.

On interruption, retain lock and staging/backup evidence. Inspect each pending operation against recorded before/after states: safely finalize a verified applied result, retry an unchanged precondition or preserve an ambiguous state as a conflict. Report recovery; never infer success or delete a user-modified target. Release only this run's writer claim. An abandoned claim needs verified recovery rather than blind removal.

## Reconcile

Update only pack-installed skills whose current content/type matches their last successful lock fingerprint. Fetch latest default branch on this explicit update, preserving recorded source identity; URL/path changes approved in the registry still require validating the old owned target before replacement. Preserve unowned or modified skills. Install missing desired selections using normal staging. Leave skills removed from the registry installed. Remove obsolete owned group links only when their actual type and target still match the lock; retain changed/dangling conflicting entries for resolution. A dangling link whose own type/target match may be removed without traversing it.

## Uninstall

Validate every lock path against the selected scope, regardless of its recorded ownership. Remove only pack-created group-link leaves with matching type/target, using a link-only deletion method. Remove owned group directories only after verifying they are real, empty directories. Journal and verify these removals as above. Never recursively delete through a link or remove third-party skills, including pack-installed ones; preserve master guides, memory, checkpoints and unrelated locks/directories.

Retain changed/unowned entries and unresolved conflicts in the journal. Remove this scope's persistent lock only after every removable owned artifact is resolved and that final removal is safe; retained third-party skill directories do not become uninstall targets. Report removed links/directories, conflicts and all retained third-party skills. Explain that retaining skills means the scope is not restored fully to its pre-installation state.
