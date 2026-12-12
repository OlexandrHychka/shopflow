# Design

## Context

The change adds scenarios to existing requirements. `openspec/specs/auth` and
`openspec/specs/catalog` hold the requirement text. The decisions of the
contract are in `contracts/openapi/api.yaml` and in the archived
`open-questions.md` (Q-01..Q-29). The seed data is in
`contracts/seed/products.json`.

A MODIFIED requirement replaces the whole requirement block. A block that omits
an existing scenario deletes it. Therefore every block below repeats the
requirement text and the existing scenarios exactly, then adds the new
scenarios.

## D-1: Which requirements are in scope

In scope: `AUTH-001` to `AUTH-008` and `CAT-001` to `CAT-004`. That is 12
requirement blocks.

Out of scope: `CAT-005`, `CAT-006`, `CAT-007` and the `web` capability.

| Requirement | Why it is out of scope |
| --- | --- |
| CAT-005 | It belongs to the Web UI. Phase 1 has no product list and no stock status. The contract `Product` schema has no stock field. |
| CAT-006 | It needs the Inventory Service. That service starts in phase 4. No endpoint and no stock data exist now. |
| CAT-007 | It is the Inventory Service timeout of CAT-006. The same phase 4 dependency applies. |
| `web` capability | The ticket names auth and catalog only. The Web UI tests follow `web-foundation`, `web-auth` and `web-catalog`. |

Reason: a scenario is a commitment. A scenario for a service that does not
exist cannot fail, and it becomes stale before anyone runs it. The ticket's
catalog list also names only products, pagination, search, SKU and seed. The
acceptance criterion "each requirement has a positive, a negative and a boundary
scenario" applies to the requirements that this change modifies.

## D-2: `AUTH-008` and the "no extra field" item

The ticket asks for a scenario where the identity response has no extra field.
That conflicts with two approved sources:

- Q-29 approves a scenario that bans a secret-derived field and does not ban an
  additive field.
- The contract `User` schema says "A later field is additive and allowed by
  NFR-010 (Q-14)". It has no `additionalProperties: false`.

A strict field-set assertion would fail on any additive field and would block a
change that NFR-010 allows. Decision: the new scenario allows an additive field
and requires the three contract fields. A strict field set needs a requirement
change and a contract change. This change does not do that.

## D-3: Boundary scenarios for a closed enum

`AUTH-007` has no numeric threshold. A role is a one-value enum for a new
account. The boundary is therefore the exact value: `CUSTOMER` in upper case.
The change tests it at both points that issue a role (registration and login)
and it tests the rejection of a client-supplied `role` field.

## D-4: Where the failed-login scenarios live

No requirement covers a failed login. Q-11 approves the answer: HTTP 401 with
one generic body. `AUTH-004` is the login requirement, so the scenarios attach
there. The change adds no requirement, because requirement IDs are stable and a
new requirement needs its own proposal. If the QA owner wants a requirement for
failed login, that is a separate change.

## D-5: Data-dependent scenarios

`q` matches the name only (Q-06). Every expected count follows from the 24 names
in `contracts/seed/products.json`:

| Query | Expected | Source in the data set |
| --- | --- | --- |
| `usb` | 12 | SKU-0002 to SKU-0013 |
| `cable` and `CABLE` | 5 | SKU-0002, SKU-0013, SKU-0014, SKU-0020, SKU-0021 |
| `sleeve` | 1 | SKU-0014 |
| `pad` | 1 | SKU-0022 |
| `phone` | 4 | SKU-0001, SKU-0005, SKU-0023-A, SKU-0023A |
| `%` | 1 | SKU-0015 |
| `_` | 1 | SKU-0016 |
| `навушники` | 1 | SKU-0017 |
| `vinyl` | 0 | It occurs only in the description of SKU-0018 |
| `zzz` | 0 | No name contains it |

The pages are 10, 10 and 4. The last page is `SKU-0021`, `SKU-0022`,
`SKU-0023-A`, `SKU-0023A`. The hyphen pair is the only pair whose order depends
on the collation. The expected order is `SKU-0023-A` and then `SKU-0023A`,
because `-` (U+002D) is lower than `A` (U+0041).

The API sorts by `sku` in byte order, like `ORDER BY sku COLLATE "C"`, and not
in the order of the database locale. `catalog-api` must implement this rule.
The contract description of `GET /products` and of `ProductPage` states it.

Case-insensitive matching is guaranteed for ASCII only in phase 1. A scenario
for non-ASCII text uses the exact case of the name in the seed file.

A change to a name in the seed file breaks these scenarios. That is intended.
The scenarios and the seed file are test code.

## D-6: Error codes in the THEN lines

The codes follow Q-25:

| Rule | `code` |
| --- | --- |
| A string is shorter than its minimum | `too_short` |
| A string is longer than its maximum | `too_long` |
| A number is outside its range | `out_of_range` |
| A value has a wrong type or a bad format | `invalid_format` |
| The body has a property that the schema does not define | `unknown_field` |

One case is still a judgement call and one case is now decided:

- **Empty query value.** `pageSize=` and `page=` expect `invalid_format`,
  because an empty string is not an integer. The contract does not state this
  case. The QA owner can change it to `required` or to "treat as absent".
- **Whitespace-only password.** Decided: HTTP 400 with `pointer: "/password"`
  and `code: invalid_format` (Q-01, Q-25). The scenario asserts the code. The
  `RegisterRequest.password` description states the rule.

## D-7: Coverage

Every modified requirement has at least one positive, one negative and one
boundary scenario. The counts are in `tasks.md` task 3.2.

## D-8: Risks

- [A scenario fixes a behaviour that the contract does not state] → The two
  cases are named in D-6. The QA owner edits or removes them.
- [A scenario duplicates an existing one] → The existing scenarios are copied
  unchanged. A new scenario has a new name and a new assertion.
- [A data count drifts from the seed file] → The counts come from D-5 and a
  test asserts them. A seed change must update this table.
- [The delta is large] → 110 scenarios across 12 requirements. The QA owner may
  delete a candidate. The requirement text stays the same either way.

## D-9: Check scripts

The first script proves that no requirement text changed. It compares each
block of the delta with the block of the main spec, from the header to the first
scenario.

```sh
cat > /tmp/check-req-text.cjs <<'EOF'
const fs = require('fs');
const parse = (file) => {
  const out = {};
  const parts = fs.readFileSync(file, 'utf8').split(/^### Requirement: /m).slice(1);
  for (const part of parts) {
    const id = part.split('\n')[0].trim();
    const body = part.split(/\n#### Scenario:/)[0];
    out[id] = body.slice(body.indexOf('\n') + 1).trim();
  }
  return out;
};
let bad = 0;
for (const cap of ['auth', 'catalog']) {
  const main = parse(`openspec/specs/${cap}/spec.md`);
  const delta = parse(`openspec/changes/phase-1-scenarios/specs/${cap}/spec.md`);
  for (const [id, text] of Object.entries(delta)) {
    if (!main[id]) { console.log(`NEW requirement in delta: ${id}`); bad += 1; continue; }
    if (main[id] !== text) { console.log(`TEXT CHANGED: ${id}`); bad += 1; }
  }
  for (const id of Object.keys(main)) {
    if (!delta[id]) console.log(`not modified: ${id}`);
  }
}
console.log(bad === 0 ? 'requirement text identical for every modified requirement' : `${bad} problem(s)`);
process.exit(bad === 0 ? 0 : 1);
EOF
node /tmp/check-req-text.cjs
```

The second script proves that the delta keeps every existing scenario. A
MODIFIED block replaces the whole requirement, so a lost scenario name is a lost
test. The script checks the requirements that the change modifies. The first
script reports the requirements that the change leaves unmodified.

```sh
cat > /tmp/check-scenario-names.cjs <<'EOF'
const fs = require('fs');
const names = (file) => {
  const out = {};
  let id = null;
  for (const line of fs.readFileSync(file, 'utf8').split('\n')) {
    const req = line.match(/^### Requirement: (\S+)/);
    if (req) { id = req[1]; out[id] = out[id] ?? []; continue; }
    const sc = line.match(/^#### Scenario: (.+)$/);
    if (sc && id) out[id].push(sc[1].trim());
  }
  return out;
};
let missing = 0;
for (const cap of ['auth', 'catalog']) {
  const main = names(`openspec/specs/${cap}/spec.md`);
  const delta = names(`openspec/changes/phase-1-scenarios/specs/${cap}/spec.md`);
  for (const [id, list] of Object.entries(main)) {
    if (!delta[id]) continue;
    for (const name of list) {
      if (!(delta[id] ?? []).includes(name)) {
        console.log(`missing scenario: ${id} ${name}`);
        missing += 1;
      }
    }
  }
}
console.log(`missing scenario: ${missing}`);
process.exit(missing === 0 ? 0 : 1);
EOF
node /tmp/check-scenario-names.cjs
```

Recorded result on 12 December 2026: both scripts exit 0. The first prints
`requirement text identical for every modified requirement`. The second prints
`missing scenario: 0`.
