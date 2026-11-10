# Skill 2.1.0 validation — 10 November 2026

CLI baseline: published `create-fsd-architecture@2.8.0`, gitHead
`6496a11077b28d51d42a987bc26c8cbb577ba9ce`. Skill and CLI releases are independent.

Local validation:

- `node --test tests/*.test.mjs`: 15/15 helper, metadata and local-reference checks passed.
- `skill-creator/scripts/quick_validate.py skills/fsd-cli`: valid frontmatter and structure (PyYAML 6.0.3 in an isolated validator environment).
- `skills@1.7.0 add . --list`: discovered fsd-cli.
- `skills@1.7.0 add <source> --skill fsd-cli --agent codex --yes --copy`: project-local copied installation in a disposable Git project; installed metadata reports 2.1.0. No global skill installation was replaced.
- 11 invocations against the installed published CLI passed on macOS/Node 24.13.0: exact version, explain stack/slice total, history outside Git, empty Git history, --limit and --limit= forms, invalid limit, unsupported --dry-run, tour creation, refusal to overwrite, and explicit --force replacement.
- File hashes and Git status before/after read-only reports were unchanged. A fixture with one feature, one entity and app/shared segments reported two slices. History retained app/shared layer activity without ranking segments as slices.

These are executable command-contract checks and instruction/package validation,
not an independent coding-agent exercise or certification of every provider,
framework, backend or migration. Historical v2 exercises remain scoped to the
versions recorded in their original reports. The Node 20 helper runtime remains
separate from the CLI's >=22.12.0 requirement.
