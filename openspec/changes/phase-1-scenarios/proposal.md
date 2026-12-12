Jira: KAN-21 (epic KAN-2)

## Why

The agent-written scenarios restate each requirement. They give one happy path
and no edge case. A test derived from them proves only that the code does what
the code does. The acceptance tests for phase 1 need scenarios that pin the
contract decisions: password length boundaries, email normalization, token
failure modes, page and page-size limits, search escaping and seed idempotency.

This change adds scenarios only. It changes no requirement text, adds no
requirement and writes no test code.

## What Changes

- Modify `AUTH-001` to `AUTH-008`. Add scenarios for the registration status,
  the password and email boundaries, the duplicate address in another case, the
  whitespace password, the Unicode code-point rule, the token lifetime, the
  identical failed-login bodies, the expired token at the exact second, the
  salt uniqueness, the role field and the identity response.
- Modify `CAT-001` to `CAT-004`. Add scenarios for the seed data set and its
  idempotency, the page and page-size boundaries, the invalid and empty query
  values, the sort stability, the search escaping, the Unicode search and the
  exact SKU lookup.
- Refer every data-dependent scenario to `contracts/seed/products.json`.
- Clarify three contract descriptions with the permission of the QA owner: the
  sort order is byte order, a whitespace-only password returns
  `code: invalid_format`, and an empty `page` or `pageSize` value returns
  `code: invalid_format`. The edit changes no schema, path, status code or
  example.
- Record the two ticket items that conflict with an approved answer. See
  `design.md`.

## Capabilities

### Modified Capabilities

- `auth`: scenarios only. Every requirement text stays byte-identical.
- `catalog`: scenarios only. Every requirement text stays byte-identical.

## Impact

- Files added: `openspec/changes/phase-1-scenarios/`.
- Files changed: `contracts/openapi/api.yaml`, description text only. The QA
  owner gave permission for this edit. No schema, path, status code, example or
  version changes.
- Requirements: 12 requirement blocks are repeated with their existing
  scenarios and new scenarios. No requirement ID and no requirement text
  changes.
- Out of scope: `CAT-005`, `CAT-006`, `CAT-007` and the `web` capability. The
  reasons are in `design.md` D-1.
- Downstream: the acceptance tests for auth and catalog use these scenarios.
  The seed ticket supplies the data they refer to.
