# Authorization

For each changed access path, identify the trusted principal, requested action, target resource, tenant and relevant time. Inspect the project's actual permission policy and its enforcement. A logged-in user, hidden button or hard-to-guess ID does not establish object authorization.

| Scenario | Problem to check |
| --- | --- |
| AUTH-01 | Detail lookup validates login but not ticket/workspace membership, including replies and notification links. |
| AUTH-02 | Edit/delete operations omit action-specific roles or target ownership, including cleanup side effects. |
| AUTH-03 | Profile JSON or a reused read serializer allows role, workspace or system-field overwrite. |
| AUTH-04 | An authorized project ID is combined with a foreign file ID without parent-child binding. |
| AUTH-05 | GraphQL/bulk operations validate only some IDs or use a loader/mutation path that ignores per-object authority. |
| AUTH-06 | Ordinary membership is treated as authority to invite users, alter roles or cancel invitations. |
| AUTH-07 | Download signing accepts arbitrary attachment IDs/object keys without checking access before URL issuance. |
| AUTH-08 | Queued exports lose actor/tenant scope or expose status/results after access is revoked under the product's policy. |
| AUTH-09 | WebSocket handshake authentication permits arbitrary room joins or continued unauthorized delivery. |
| AUTH-10 | Cache keys or cache-hit paths omit tenant/role scope and expose another user's response. |

Inspect the relevant data access and side effects, not only the controller guard. Check batch members, child relationships, role-dependent fields, signed links, asynchronous results and cache behavior where the changes reach them. Use existing fixtures/results when available; do not modify data or permissions to conduct this review.

Report the missing principal/action/resource relationship and the concrete data or operation exposed. Do not label an ID as vulnerable merely because it is predictable when authorization is actually enforced.

Reference: [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
