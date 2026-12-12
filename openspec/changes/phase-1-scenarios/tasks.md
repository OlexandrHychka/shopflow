# Tasks: phase-1-scenarios

This change adds scenarios only. Run the commands from the repository root.
The first line of the pull request description is `Jira: KAN-21 (epic KAN-2)`.
No OpenSpec change creates a requirement.

## 1. Delta files

- [x] 1.1 Write `specs/auth/spec.md` with `## MODIFIED Requirements` for AUTH-001 to AUTH-008. Check: `grep -c '^### Requirement:' openspec/changes/phase-1-scenarios/specs/auth/spec.md` prints `8`.
- [x] 1.2 Write `specs/catalog/spec.md` with `## MODIFIED Requirements` for CAT-001 to CAT-004. Check: `grep -c '^### Requirement:' openspec/changes/phase-1-scenarios/specs/catalog/spec.md` prints `4`.
- [x] 1.3 Copy every existing scenario. Check: `grep -c '^#### Scenario:' openspec/specs/auth/spec.md` prints `14` and the delta prints `59`; the catalog main spec prints `7` and the delta prints `51`.
- [x] 1.4 Keep the scenario names of the main spec. Check: the second script in `design.md` D-9 prints `missing scenario: 0`.

## 2. Requirement text is unchanged

- [x] 2.1 Compare the requirement text of every modified requirement against the main spec. Check: the first script in `design.md` D-9 prints `requirement text identical for every modified requirement` and exits 0.
- [x] 2.2 Confirm that no other section exists. Check: `grep -h '^## ' openspec/changes/phase-1-scenarios/specs/*/spec.md` prints `## MODIFIED Requirements` twice and nothing else.
- [x] 2.3 Confirm that no requirement ID is added or removed. Check: `grep -c '^### Requirement:' openspec/specs/auth/spec.md openspec/specs/catalog/spec.md` prints `8` and `7`, and the delta prints `8` and `4`.

## 3. Coverage

- [x] 3.1 Count the scenarios per requirement. Check: `for f in openspec/changes/phase-1-scenarios/specs/*/spec.md; do awk '/^### Requirement: /{id=$3} /^#### Scenario: /{c[id]++} END{for (i in c) print i, c[i]}' "$f" | sort; done` prints the counts in the matrix below.
- [x] 3.2 Confirm at least three scenarios per modified requirement. Check: the smallest count in the matrix is `5` (AUTH-002, AUTH-006, AUTH-007).
- [ ] 3.3 Confirm a positive, a negative and a boundary scenario per requirement. Check: the table below has a `P`, an `N` and a `B` in every row. Review it by hand.
- [x] 3.4 Confirm that data-dependent scenarios name the seed file. Check: `grep -c 'contracts/seed/products.json' openspec/changes/phase-1-scenarios/specs/catalog/spec.md` prints at least `3`.

| Requirement | Scenarios | P | N | B | Boundary cases |
| --- | --- | --- | --- | --- | --- |
| AUTH-001 | 8 | 1 | 1 | 1 | Password 8 and 128, email 254 and 255 |
| AUTH-002 | 5 | 1 | 1 | 1 | Duplicate address in another case and with spaces |
| AUTH-003 | 8 | 1 | 1 | 1 | Password 7, 8, 129, 7 and 8 code points, whitespace |
| AUTH-004 | 9 | 1 | 1 | 1 | Lifetime 3600, password 1 and 129 |
| AUTH-005 | 7 | 1 | 1 | 1 | `exp` at the current second and one second later |
| AUTH-006 | 5 | 1 | 1 | 1 | Hash of a 128-character password |
| AUTH-007 | 5 | 1 | 1 | 1 | Exact enum value at registration and login |
| AUTH-008 | 12 | 1 | 1 | 1 | Normalized email, additive field, expiry |
| CAT-001 | 7 | 1 | 1 | 1 | Minimum of 20 products, 24 stored |
| CAT-002 | 19 | 1 | 1 | 1 | Page 1, 3, 4, 100000, 100001; size 1, 100, 101 |
| CAT-003 | 15 | 1 | 1 | 1 | `q` of 100 and 101 characters; `%` and `_` |
| CAT-004 | 10 | 1 | 1 | 1 | Hyphen pair, price 0 and 999999999 |

## 4. Validation and delivery

- [x] 4.1 Validate the change. Check: `openspec validate phase-1-scenarios --strict` exits 0.
- [x] 4.2 Validate the main specs. Check: `openspec validate --specs --strict` passes.
- [x] 4.3 Check the file scope. The allowed changes are the change folder and description text in `contracts/openapi/api.yaml`. Check: `git diff --name-only origin/main` lists only `contracts/openapi/api.yaml` and paths under `openspec/changes/phase-1-scenarios/`.
- [x] 4.4 Check that the contract changed only in description text. Check: a script reads `origin/main:contracts/openapi/api.yaml` and `contracts/openapi/api.yaml`, removes every `description` key recursively, and asserts that the two results are equal. The script is `/tmp/check-contract-desc.rb` and it is not committed. It prints `contract identical apart from descriptions` and exits 0.
- [ ] 4.5 Open the pull request with the subject `docs(openspec): add auth and catalog scenarios (KAN-21)`.

## 5. QA owner selection

- [ ] 5.1 Select, edit or delete the candidate scenarios. The ticket gives the agent the right to draft only.
- [x] 5.2 Decide the two items of `design.md` D-6. Both are decided: an empty `page` or `pageSize` value returns `code: invalid_format`, and a whitespace-only password returns `code: invalid_format`. Both rules are in the contract.
- [ ] 5.3 Confirm `design.md` D-2. A strict field set for `GET /auth/me` needs a requirement and contract change.
- [ ] 5.4 Confirm `design.md` D-1. CAT-005 to CAT-007 stay unmodified until the Inventory Service and the Web UI exist.
