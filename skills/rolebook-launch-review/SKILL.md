---
name: rolebook-launch-review
description: "Reviews an app that uses Rolebook for common access-control mistakes before launch and reports each finding with file, line, risk, and fix, changing nothing unless asked. Use when the user asks for a security or access review, a pre-launch or production-readiness check, or an audit of how roles, tenants, and permission checks are wired."
license: Apache-2.0
compatibility: "TypeScript projects using Rolebook (Node 24+ or Bun 1.4+)."
---

# Review before launch

Review the app for common access mistakes. Read only, until the user picks findings to fix.

## Before you start

This skill is written for these package versions.

| Package | Supported versions | Needed for |
| --- | --- | --- |
| `@rolebook/core` | `>=1.0.0 <2.0.0` | Always |
| `@rolebook/sharing` | `>=2.0.0 <3.0.0` | Sharing |
| `@rolebook/sharing-postgres` | `>=1.2.0 <2.0.0` | PostgreSQL storage |
| `@rolebook/sharing-sqlite` | `>=1.2.0 <2.0.0` | SQLite storage |
| `@rolebook/sharing-better-auth` | `>=1.1.0 <2.0.0` | Better Auth identity |
| `@rolebook/server` | `>=1.2.0 <2.0.0` | HTTP server |

1. Read the app's `package.json` and its lockfile. For each package above that the app uses, find
   the installed version in the lockfile or in `node_modules/<package>/package.json`.
2. Before you use a part of this skill, check its package. If the installed version is outside the
   supported range, stop. Tell the user the package, the installed version and the supported
   range. Do not upgrade or downgrade without their yes.
3. For a missing dependency, use the app's package manager and the scoped npm package from
   the table. Check the selected release and its peers first. The unscoped `rolebook` package
   is unrelated. If no published release supports the requested feature, stop and say what is missing.
4. Use only the APIs this skill and its `references/` show. If the task needs something they do not
   cover, say so and stop. Do not use an API you remember from elsewhere.
5. Read `references/security-rules.md` before writing code. Every rule there applies.

## Map the app

1. List every server entry point: routes, server actions, API handlers, jobs, and webhooks.
2. List every Rolebook call site.

## Run the checklist

Follow `references/checklist.md`. Take every item that is present, in order. Give each a verdict: pass, finding, or not applicable, with the evidence.

## Review list endpoints

For [authorized lists](https://rolebook.dev/docs/authorized-lists), check that each page reloads authority, preserves tenant boundaries and returns only approved fields. Compare list results and totals with independent point decisions. Check that relationship lookups distinguish a missing row from a stored null and that a failed query never returns partial data. See the [query testkit guide](https://rolebook.dev/docs/query-testkit).

## Report

1. Make a table. Severity is `high` when someone can reach data they should not, `medium` when a fault fails open or leaks existence, and `low` for hygiene.
2. For each finding, include the file and line, what is wrong, and the fix.
3. Sort highest severity first.
4. Ask which findings to fix. Fixing uses the matching skill.

## Check your work

1. Every present item has a verdict.
2. Every finding has a file and a line.
3. Nothing changed before the user chose.
