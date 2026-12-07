# Rolebook security rules

These rules hold for every change you make with a Rolebook skill. If the user asks you to break
one, explain the risk and ask them to confirm in plain words before you continue.

1. **Identity comes from the server session.** The actor (`subject`, `actor`) is always the
   authenticated user from the server's session. Never read it from the request body, query,
   path, headers, or anything the browser can set.
2. **The tenant comes from the session or is verified.** Take the tenant id from the session. If
   the app lets a user pick a workspace in the URL, use that id only for loads that query that
   tenant's authoritative assignments for the session's user, so a user who is not a member gets
   no assignments and is denied. Never trust a claimed role or membership from the request.
3. **Pass the tenant id explicitly.** Every database query for resources, assignments, members
   and groups filters by the tenant id. Never rely on an "active organization" default.
4. **Enforce on the server.** Every route, server action, API handler and job that reads or
   changes a protected record runs a Rolebook check on the server first. Hiding a button in the
   browser is only a convenience.
5. **Fail closed.** Only `allowed === true` means yes. Never catch an error and allow. A binding
   loader that cannot load returns `undefined` (401) or throws (500); it never returns a wider
   binding. There is no admin bypass: elevated access is an ordinary scoped role with explicit
   rules.
6. **Build trusted resource snapshots from your own database.** Call `trustedResource()` only with
   a row you loaded by tenant id and resource id, with ancestors from that row's own columns,
   complete from the immediate parent to the root. Never build it from client input.
7. **Map rows to exactly the documented fields.** Never spread a database row into an assignment,
   binding or resource: an extra key denies. Omit a missing optional value; never set it to
   `undefined`.
8. **Answer "missing" and "not allowed" the same way.** A resource that does not exist and one the
   user may not see get the same response, so people cannot probe for ids.
9. **Keep internals on the server.** Never send Rolebook decisions, traces, `explain()` output or
   policy details to the browser or to other users. Send only the yes/no answers and the fields
   the screen shows.
10. **Never widen access to make something pass.** Do not add a wildcard, a bypass role, broader
    `appliesTo`, or remove a deny to fix a test or a complaint unless the user confirms that
    exact change.
11. **Workspace membership grants nothing by itself.** Mapping an organization role to Rolebook
    assignments is an explicit choice the user makes.
