# Test data: product catalogue

The catalogue tests need a data set that is planned, not accidental. This file
defines the 24 seeded products and explains why each special product exists.
The QA owner owns this data. The agent loads it. Loading is out of scope here
and belongs to `catalog-api`.

- Data: `contracts/seed/products.json` (24 products, one JSON array).
- Contract: `contracts/openapi/api.yaml`, schemas `Product` and `Money`.
- Related requirements: CAT-001..CAT-004, WEB-004, WEB-006, WEB-010.
- Search and sort rules: `Search` and `Page` parameters, `ProductPage`.

## 1. Contract constraints

| Field            | Rule                                                                | Source                     |
| ---------------- | ------------------------------------------------------------------- | -------------------------- |
| `sku`            | `^[A-Z0-9]+(-[A-Z0-9]+)*$`, 3 to 32 characters, unique              | `Product.sku` (Q-07)       |
| `name`           | 1 to 200 characters                                                 | `Product.name`             |
| `description`    | up to 2000 characters, may be empty                                 | `Product.description`      |
| `price.amount`   | integer, at least 0, in cents                                       | `Money.amount` (Q-08)      |
| `price.currency` | `EUR` only                                                          | `Money.currency`           |
| Search `q`       | literal substring of `name`, case-insensitive, up to 100 characters | `Search` (CAT-003, Q-06)   |
| Sort             | `sku` ascending                                                     | `ProductPage` (Q-05)       |
| Page size        | default 10, maximum 100                                             | `PageSize` (CAT-002, Q-04) |

The search uses the name only. The description never affects a search result.
Therefore a description is free text for transport and layout tests.

## 2. Validation

The file validates against the `Product` schema of the contract. The validator
reads the schema from `api.yaml`, so no schema copy can drift. Run it from a
scratch directory:

```sh
mkdir -p /tmp/seed-validate && cd /tmp/seed-validate
npm init -y >/dev/null && npm i yaml ajv >/dev/null
cat > validate.mjs <<'EOF'
import { readFileSync } from 'node:fs';
import YAML from 'yaml';
import Ajv from 'ajv';

const root = process.argv[2] ?? '.';
const spec = YAML.parse(readFileSync(`${root}/contracts/openapi/api.yaml`, 'utf8'));
const products = JSON.parse(readFileSync(`${root}/contracts/seed/products.json`, 'utf8'));

const ajv = new Ajv({ strict: false, allErrors: true });
ajv.addSchema({ components: spec.components }, 'https://shopflow.example/api.yaml');
const validate = ajv.getSchema('https://shopflow.example/api.yaml#/components/schemas/Product');

let bad = 0;
for (const product of products) {
  if (!validate(product)) {
    bad += 1;
    console.error(product.sku, validate.errors);
  }
}
console.log(`${products.length - bad}/${products.length} valid`);
process.exit(bad === 0 ? 0 : 1);
EOF
node validate.mjs /path/to/shopflow
```

Recorded result on 12 December 2026:

- `24/24 valid`, exit code 0, no schema error.
- 24 SKUs, all unique.
- The file is already in `sku` ascending order.
- Longest name: 200 characters (the maximum). Longest description: 1998.
- Default page size 10 gives pages of 10, 10 and 4.

## 3. The data set

`amount` is in cents. "Why" states the test the product supports.

| SKU        | Name                                             | Amount    | Why it exists                                                                                                                                   |
| ---------- | ------------------------------------------------ | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| SKU-0001   | Phone Case                                       | 1999      | The example in `api.yaml` for the list and the detail. Baseline for an exact lookup and for a one-word search.                                  |
| SKU-0002   | USB-C Cable                                      | 1299      | The second example in `api.yaml`. Shares `Cable` with SKU-0014, which writes `cable` in lower case.                                             |
| SKU-0003   | USB-C Charger 65 W                               | 4999      | USB cluster. Name with a digit and a unit, so a multi-token name is in the list.                                                                |
| SKU-0004   | USB Hub 4-Port                                   | 2599      | USB cluster. Hyphen inside a name must not change the search result.                                                                            |
| SKU-0005   | USB Microphone                                   | 7900      | USB cluster. Contains `phone` inside `Microphone`. `q=phone` must return it, because the contract matches a substring and not a word (CAT-003). |
| SKU-0006   | USB Keyboard                                     | 3499      | USB cluster. Plain two-word name.                                                                                                               |
| SKU-0007   | USB Mouse                                        | 1899      | USB cluster. Short name, used for the detail layout with a short title.                                                                         |
| SKU-0008   | USB Webcam                                       | 5900      | USB cluster.                                                                                                                                    |
| SKU-0009   | USB Docking Station                              | 12900     | USB cluster. The highest price in the cluster, for price formatting above 100 EUR.                                                              |
| SKU-0010   | USB Desk Fan                                     | 1499      | USB cluster. The tenth item, so it is the last item of page 1.                                                                                  |
| SKU-0011   | USB Light                                        | 899       | USB cluster. The first item of page 2. Checks the page boundary.                                                                                |
| SKU-0012   | USB Speaker                                      | 4599      | USB cluster.                                                                                                                                    |
| SKU-0013   | USB Extension Cable 3 m                          | 1599      | USB cluster and the last USB item. `q=usb` page 2 has exactly these two items: SKU-0012 and SKU-0013.                                           |
| SKU-0014   | Laptop Sleeve with cable pocket                  | 2999      | Writes `cable` in lower case, so `q=cable` and `q=CABLE` must return the same set. Also the only match for `q=sleeve`.                          |
| SKU-0015   | 100% Cotton T-Shirt                              | 1899      | Contains `%`. `q=%` must return 1 product. An unescaped SQL `LIKE` returns all 24.                                                              |
| SKU-0016   | Desk_Lamp LED                                    | 3499      | Contains `_`. `q=_` must return 1 product. In SQL `LIKE` the underscore matches any one character, so an unescaped query returns all 24.        |
| SKU-0017   | Навушники Бездротові                             | 8999      | Non-ASCII name. Checks UTF-8 transport, the JSON round trip and a case-insensitive search for Cyrillic.                                         |
| SKU-0018   | Free Sticker Pack                                | 0         | Price 0, the contract minimum. The Web UI must show `€0.00` and not hide the price.                                                             |
| SKU-0019   | Diamond Stud Earrings                            | 999999999 | Very large amount (9,999,999.99 EUR). Checks integer transport and the cents-to-text format.                                                    |
| SKU-0020   | Professional Aluminium Laptop Stand … Space Grey | 24900     | Name of exactly 200 characters, the maximum. Checks the list layout, the truncation and the detail page.                                        |
| SKU-0021   | Cable Organiser Set                              | 1299      | Description of 1998 characters, near the maximum of 2000. Checks the payload size and the collapsed text on the detail page.                    |
| SKU-0022   | Wireless Charging Pad                            | 3999      | The only match for `q=pad`. A short term must stay a literal substring.                                                                         |
| SKU-0023-A | Phone Stand Mini                                 | 1499      | Hyphen before the last letter. Sorts before SKU-0023A (section 6).                                                                              |
| SKU-0023A  | Phone Stand                                      | 1799      | The same characters as SKU-0023-A, with the hyphen in another position. The pair checks the exact lookup: one SKU must never return the other.  |

The twelve names SKU-0002..SKU-0013 contain `USB`. This cluster is deliberate:
one common term must produce more than one page. The trade-off is that page 1
without a search holds only accessories. That is acceptable for a test data set.

## 4. Special cases and the test each one supports

| Case from the ticket                     | Product or term                    | Expected result                                                                         |
| ---------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------- |
| Shared substring in different cases      | SKU-0002 `Cable`, SKU-0014 `cable` | `q=cable` and `q=CABLE` both return 5: SKU-0002, SKU-0013, SKU-0014, SKU-0020, SKU-0021 |
| Name with `%`                            | SKU-0015                           | `q=%` returns 1 product, not 24                                                         |
| Name with `_`                            | SKU-0016                           | `q=_` returns 1 product, not 24                                                         |
| Unicode name                             | SKU-0017                           | `q=навушники` returns 1 product. The response is valid UTF-8                            |
| Price 0                                  | SKU-0018                           | `amount: 0` passes the schema. The UI shows `€0.00`                                     |
| Very large price                         | SKU-0019                           | `amount: 999999999` passes the schema and the UI shows `€9,999,999.99`                  |
| Long name near the limit                 | SKU-0020                           | 200 characters pass `maxLength: 200`                                                    |
| Long description near the limit          | SKU-0021                           | 1998 characters pass `maxLength: 2000`                                                  |
| SKUs that differ only by hyphen position | SKU-0023-A, SKU-0023A              | Both are valid and unique. Each lookup returns one product                              |
| Search term with no match                | `q=zzz`                            | 0 items, `total: 0`, `totalPages: 0`                                                    |
| Search term with exactly one match       | `q=sleeve`, `q=pad`                | 1 item, `total: 1`, `totalPages: 1`                                                     |
| Search term with more than one page      | `q=usb`                            | 12 items, `totalPages: 2`, page 1 has 10, page 2 has 2                                  |

A SKU that differs only by case is impossible: the pattern allows upper-case
letters and digits only. Case sensitivity is therefore tested from the request
side and not from the data. `GET /products/sku-0001` must return HTTP 404
(CAT-004, Q-27). The same check applies to `sku-0001` with a trailing space.

## 5. Search expectations

Counts below follow from the names in section 3. They assume the contract rule:
a case-insensitive literal substring of the name.

| `q`         | Matches                                       | Pages at page size 10 |
| ----------- | --------------------------------------------- | --------------------- |
| empty       | 24                                            | 3                     |
| `usb`       | 12                                            | 2                     |
| `USB`       | 12                                            | 2                     |
| `cable`     | 5                                             | 1                     |
| `CABLE`     | 5                                             | 1                     |
| `phone`     | 4 (SKU-0001, SKU-0005, SKU-0023-A, SKU-0023A) | 1                     |
| `sleeve`    | 1                                             | 1                     |
| `pad`       | 1                                             | 1                     |
| `%`         | 1                                             | 1                     |
| `_`         | 1                                             | 1                     |
| `навушники` | 1                                             | 1                     |
| `zzz`       | 0                                             | 0                     |

`q=phone` returns SKU-0005 `USB Microphone`. This is correct for a substring
rule and it is a useful negative check for an implementation that matches whole
words instead.

## 6. Pagination and sort order

The order is `sku` ascending. The comparison is a character-code comparison, not
a numeric one. With 24 products and the default page size 10:

| Page        | Items                                              |
| ----------- | -------------------------------------------------- |
| 1           | SKU-0001 .. SKU-0010 (10)                          |
| 2           | SKU-0011 .. SKU-0020 (10)                          |
| 3           | SKU-0021, SKU-0022, SKU-0023-A, SKU-0023A (4)      |
| 4 and above | empty `items`, `total: 24`, `totalPages: 3` (Q-24) |

Hand check of the order. All SKUs start with `SKU-00`, so the order is the order
of the four digits, and then the tail. SKU-0001..SKU-0022 need no explanation.
The only pair that depends on the comparison rule is:

`SKU-0023-A` against `SKU-0023A`. The strings are equal up to `SKU-0023`. Then
the first string has `-` (U+002D) and the second has `A` (U+0041). The hyphen
sorts first in ASCII, UTF-8 and the C locale. Expected order: `SKU-0023-A` then
`SKU-0023A`.

Risk: a database default collation can ignore the hyphen or place it after the
letter. The API must not depend on the database locale for this pair. The test
uses the order above. If the implementation sorts with the default PostgreSQL
collation, this pair is the only case that can differ, because every other SKU
has the same shape.

## 7. Gaps and limits

- The very large price 999999999 is below the PostgreSQL `integer` maximum
  (2147483647) and below the JavaScript safe-integer limit. It tests transport
  and formatting, not overflow. A true overflow case needs a contract change.
- All prices use EUR. Another currency is out of scope.
- No duplicate names. A duplicate-name case would need a contract decision on
  the tie-break rule, and the current sort key (`sku`) already breaks ties.
- Stock quantities, images and categories are out of scope. Stock belongs to
  the Inventory Service.
- The data set has no product with an empty description, because the contract
  allows it and the UI test does not need it. Add one only with a test that
  needs it.

## 8. Review

- QA owner review of this file: pending.
- The catalogue scenarios and the catalogue acceptance tests refer to the SKUs
  and terms in sections 4 and 5. A change to a name or a price here breaks
  those tests. Treat this file as test code.
