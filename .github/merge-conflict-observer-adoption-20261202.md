---
title: Source-only merge-conflict observer adoption
date: 2026-12-02
status: pending-native-acceptance
---

# Source-only merge-conflict observer adoption

## Scope and source

This task applies to edithatogo/codev, default branch main, starting from:

- Commit: `009dbedd8071898e92e121795ac7191e12ea52bd`
- Tree: `f894766f1d4ce1fcae475a6c258a0834311f8770`

This is fork-local GitHub configuration and documentation maintenance. The current SPIR protocol expressly
allows skipping SPIR for configuration changes and documentation updates. The complete current issue/PR
inventory and recent commit history were checked for duplication. No Codev protocol, Porch approval state,
Tower process, local worktree, runtime resolver, mirrored AGENTS/CLAUDE files or skeleton changes. No
CLI/model consultation, global installation, Tower restart or Gemini execution is performed.

## Acceptance contract

The caller selects edithatogo/repository-standards at the same exact revision in its reusable workflow
reference and standards_revision input:

`815472862ddc38564816363f1d7d98a9a83306dd`

The reviewed shared workflow has Git blob 8f05c4e0f48445c1c45da0027a9f3541a2dd49f2. It runs at most two
bounded public proposals in 12 minutes, checks out only the fixed central source without persisted
credentials, and grants contents: read and pull-requests: read. The caller has one reusable job, no local
steps/checkout and no inherited secrets. It grants no repository write, PR publication, merge, model execution
or consumer acceptance authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and manual invocation request
reconciliation. The three reconciliation workflow names are excluded from self-triggering. Serial concurrency
may coalesce pending events; it does not promise one run per event.

## Ownership and validation

Complete current open-PR file inventories were inspected. None owns either prepared path. Their source heads
are:

- PR #5: `e7fba8e20ac4c48c8fb8658b48cec4e8e0f83919`

Preparation reconstructed the exact changed Git ancestor trees from complete nonrecursive tree metadata,
retaining unchanged object identities. The source view is explicitly partial. Actual
canonical-caller/shared-source validation, actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1 passed. The
same immutable P8 source retains the previously exercised 16 negative controls covering pins, permissions,
execution, secrets, checkout, deadlines and event boundaries. Prepared files passed the unchanged pinned
Gitleaks 8.30.1 staged scanner; repository ignore files and inline allowances cannot waive that check. This is
not full-history privacy or native application-suite qualification.

The native unit, Tower/CLI integration, package-install and applicable end-to-end workflows remain required
where selected. Their pnpm build/test commands were not run in this bounded source view; no application
package, UI or protocol behavior changed. Preserve the repository regular-merge rule: do not squash this
change. No SPIR completion, model approval or package release is claimed.

## Plan and remaining gates

- [~] Prepare the caller and exact source evidence for native acceptance.
- [ ] Refresh default heads and complete open-PR ownership before publication.
- [ ] Pass applicable native checks and integrate through the normal repository process.
- [ ] Verify a receiving-default-branch observer run before claiming deployment.

Rollback removes the caller. No product release, upstream transfer, local-computer installation, data
publication or additional authority is implied.

## Reviewed source context

- `README.md`
- `package.json`
- `.github/pull_request_template.md`
- `.github/workflows/test.yml`
- `codev/protocols/spir/protocol.md`
- `.github/workflows/privacy-secrets.yml`
- `AGENTS.md`
