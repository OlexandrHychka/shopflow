# Spec Delta

## MODIFIED Requirements

### Requirement: CAT-001
The API SHALL store at least 20 seeded products at first start. Each product has a SKU, a name, a description and a price in EUR.

#### Scenario: First start with an empty catalog
- **WHEN** the API starts with an empty catalog
- **THEN** the API stores at least 20 seeded products, each with a SKU, a name, a description and a price in EUR

#### Scenario: First start stores the planned data set
- **WHEN** the API starts with an empty catalog
- **THEN** the catalog contains exactly the 24 products of `contracts/seed/products.json`

#### Scenario: Seed keeps the minimum of 20 products
- **WHEN** the API starts with an empty catalog
- **THEN** the catalog holds 24 products, which satisfies the minimum of 20 (CAT-001)

#### Scenario: Seeded price format
- **WHEN** a client reads a seeded product
- **THEN** the price is `{ "amount": <integer>, "currency": "EUR" }` with an amount of at least 0 (Q-08)

#### Scenario: Second start does not duplicate products
- **WHEN** the API starts a second time on a catalog that already holds the seeds
- **THEN** the catalog still holds 24 products and each SKU occurs once (Q-16)

#### Scenario: Second start does not overwrite a changed product
- **WHEN** an administrator changes the price of a seeded product and the API starts again
- **THEN** the changed price stays, because the seed inserts missing rows and updates nothing (Q-16)

#### Scenario: Second start does not remove a product
- **WHEN** the API starts a second time
- **THEN** every SKU of `contracts/seed/products.json` is still present

### Requirement: CAT-002
WHEN a client requests `GET /products`, the API SHALL return a page of products. The default page size is 10.

#### Scenario: Request without a page size
- **WHEN** a client requests `GET /products` without a page size
- **THEN** the API returns a page of 10 products

#### Scenario: First page of the seeded catalog
- **WHEN** a client requests `GET /products` without a search and without parameters
- **THEN** the API returns HTTP 200 with `page: 1`, `pageSize: 10`, `total: 24`, `totalPages: 3` and the SKUs `SKU-0001` to `SKU-0010` in ascending order

#### Scenario: Last page of the seeded catalog
- **WHEN** a client requests `GET /products?page=3`
- **THEN** the API returns HTTP 200 with 4 items, the SKUs `SKU-0021`, `SKU-0022`, `SKU-0023-A` and `SKU-0023A`, and `total: 24`; the pair is in byte order, so `SKU-0023-A` comes before `SKU-0023A`

#### Scenario: Page beyond the last page
- **WHEN** a client requests `GET /products?page=4`
- **THEN** the API returns HTTP 200 with `items: []`, `total: 24` and `totalPages: 3` (Q-24)

#### Scenario: Page zero
- **WHEN** a client requests `GET /products?page=0`
- **THEN** the API returns HTTP 400 with `pointer: "page"`, `code: out_of_range` and `source: query` (Q-24)

#### Scenario: Negative page
- **WHEN** a client requests `GET /products?page=-1`
- **THEN** the API returns HTTP 400 with `pointer: "page"` and `code: out_of_range`

#### Scenario: Page at the maximum
- **WHEN** a client requests `GET /products?page=100000`
- **THEN** the API returns HTTP 200 with `items: []` and `total: 24`, because the page is inside the allowed range (Q-24)

#### Scenario: Page above the maximum
- **WHEN** a client requests `GET /products?page=100001`
- **THEN** the API returns HTTP 400 with `pointer: "page"` and `code: out_of_range` (Q-24)

#### Scenario: Smallest page size
- **WHEN** a client requests `GET /products?pageSize=1`
- **THEN** the API returns HTTP 200 with 1 item, `pageSize: 1` and `totalPages: 24`

#### Scenario: Largest page size
- **WHEN** a client requests `GET /products?pageSize=100`
- **THEN** the API returns HTTP 200 with all 24 items in one page and `totalPages: 1` (Q-04)

#### Scenario: Page size zero
- **WHEN** a client requests `GET /products?pageSize=0`
- **THEN** the API returns HTTP 400 with `pointer: "pageSize"`, `code: out_of_range` and `source: query` (Q-04)

#### Scenario: Page size of 101
- **WHEN** a client requests `GET /products?pageSize=101`
- **THEN** the API returns HTTP 400 with `pointer: "pageSize"` and `code: out_of_range` (Q-04)

#### Scenario: Non-integer page size
- **WHEN** a client requests `GET /products?pageSize=abc`
- **THEN** the API returns HTTP 400 with `pointer: "pageSize"`, `code: invalid_format` and `source: query` (Q-25)

#### Scenario: Fractional page size
- **WHEN** a client requests `GET /products?pageSize=1.5`
- **THEN** the API returns HTTP 400 with `pointer: "pageSize"` and `code: invalid_format`

#### Scenario: Empty page size
- **WHEN** a client sends `GET /products?pageSize=` with an empty value
- **THEN** the API returns HTTP 400 with `pointer: "pageSize"` and `code: invalid_format`, because an empty value is not an integer

#### Scenario: Non-integer page
- **WHEN** a client requests `GET /products?page=abc`
- **THEN** the API returns HTTP 400 with `pointer: "page"` and `code: invalid_format`

#### Scenario: Empty page
- **WHEN** a client sends `GET /products?page=` with an empty value
- **THEN** the API returns HTTP 400 with `pointer: "page"` and `code: invalid_format`

#### Scenario: Sort order across pages
- **WHEN** a client reads page 1, page 2 and page 3 of `GET /products`
- **THEN** the 24 SKUs are in ascending byte order (like `ORDER BY sku COLLATE "C"`) and not in the order of the database locale, with no duplicate and no gap, so `SKU-0023-A` comes before `SKU-0023A` (Q-05)

#### Scenario: Sort order is stable between requests
- **WHEN** a client sends the same `GET /products?page=2` request twice
- **THEN** both responses contain the same SKUs in the same order (Q-05)

### Requirement: CAT-003
WHEN a client sends a search text, the API SHALL return only the products whose name contains that text.

#### Scenario: Search by name
- **WHEN** a client sends a search text with `GET /products`
- **THEN** the API returns only the products whose name contains that text

#### Scenario: Search ignores case
- **WHEN** a client sends `q=cable` and then `q=CABLE`
- **THEN** both requests return the same 5 products: `SKU-0002`, `SKU-0013`, `SKU-0014`, `SKU-0020` and `SKU-0021` (Q-06)

#### Scenario: Search text with surrounding spaces
- **WHEN** a client sends `q=%20usb%20` with leading and trailing spaces
- **THEN** the API trims the text and returns the 12 products whose name contains `usb` (Q-06)

#### Scenario: Empty search text
- **WHEN** a client sends `q=` with an empty value
- **THEN** the API applies no filter and returns `total: 24`, because an empty search text is not a filter (Q-06)

#### Scenario: Search text at the maximum length
- **WHEN** a client sends a search text of exactly 100 characters that matches no product
- **THEN** the API returns HTTP 200 with `items: []` and `total: 0`

#### Scenario: Search text above the maximum length
- **WHEN** a client sends a search text of 101 characters
- **THEN** the API returns HTTP 400 with `pointer: "q"`, `code: too_long` and `source: query` (Q-19, Q-25)

#### Scenario: Percent sign is a literal character
- **WHEN** a client sends `q=%25`
- **THEN** the API returns exactly 1 product, `SKU-0015`, and not all 24 products (Q-06)

#### Scenario: Underscore is a literal character
- **WHEN** a client sends `q=_`
- **THEN** the API returns exactly 1 product, `SKU-0016`, and not all 24 products (Q-06)

#### Scenario: Unicode search text
- **WHEN** a client sends `q=Навушники`, with the exact case of the name `Навушники Бездротові` in `contracts/seed/products.json`
- **THEN** the API returns exactly 1 product, `SKU-0017`, because phase 1 guarantees case-insensitive matching for ASCII only

#### Scenario: Search matches no product
- **WHEN** a client sends `q=zzz`
- **THEN** the API returns HTTP 200 with `items: []`, `total: 0` and `totalPages: 0`

#### Scenario: Search matches exactly one product
- **WHEN** a client sends `q=sleeve`
- **THEN** the API returns exactly 1 product, `SKU-0014`, with `totalPages: 1`

#### Scenario: Search matches more than one page
- **WHEN** a client sends `q=usb`
- **THEN** the API returns `total: 12` and `totalPages: 2`, the first page has 10 items and the second page has 2 items

#### Scenario: Search does not match the description
- **WHEN** a client sends `q=vinyl`, a word that occurs only in the description of `SKU-0018`
- **THEN** the API returns `total: 0`, because the search matches the name only (Q-06)

#### Scenario: Search is a literal substring and not a word match
- **WHEN** a client sends `q=phone`
- **THEN** the API returns 4 products and includes `SKU-0005` `USB Microphone`, because `phone` is a substring of `Microphone`

#### Scenario: Search uses the data set of the contract
- **WHEN** a test asserts a search result count
- **THEN** the expected count follows from the 24 names in `contracts/seed/products.json`

### Requirement: CAT-004
IF a SKU does not exist, THEN the API SHALL return HTTP 404 for `GET /products/{sku}`.

#### Scenario: Unknown SKU
- **WHEN** a client requests `GET /products/{sku}` with a SKU that does not exist
- **THEN** the API returns HTTP 404

#### Scenario: Known SKU
- **WHEN** a client requests `GET /products/SKU-0001`
- **THEN** the API returns HTTP 200 with `name: "Phone Case"`, `description: "A hard case for a phone."` and `price: { "amount": 1999, "currency": "EUR" }`

#### Scenario: SKU in lower case
- **WHEN** a client requests `GET /products/sku-0001`
- **THEN** the API returns HTTP 404, because the lookup is exact and the stored SKU is upper-case (Q-07, Q-27)

#### Scenario: SKU with surrounding spaces
- **WHEN** a client requests `GET /products/%20SKU-0001%20`
- **THEN** the API returns HTTP 404, because the lookup does not trim the path value

#### Scenario: SKU that does not match the pattern
- **WHEN** a client requests `GET /products/abc!`
- **THEN** the API returns HTTP 404 and not HTTP 400, because the path parameter has no pattern (Q-27)

#### Scenario: SKUs that differ only by hyphen position
- **WHEN** a client requests `GET /products/SKU-0023-A` and then `GET /products/SKU-0023A`
- **THEN** the first response is `Phone Stand Mini` and the second response is `Phone Stand`

#### Scenario: Product with a zero price
- **WHEN** a client requests `GET /products/SKU-0018`
- **THEN** the API returns HTTP 200 with `price: { "amount": 0, "currency": "EUR" }`

#### Scenario: Product with a very large price
- **WHEN** a client requests `GET /products/SKU-0019`
- **THEN** the API returns HTTP 200 with `price: { "amount": 999999999, "currency": "EUR" }`

#### Scenario: Not-found body
- **WHEN** a client requests an unknown SKU
- **THEN** the API returns `type: "https://shopflow.example/problems/not-found"` and no `errors` array

#### Scenario: Detail data comes from the seed file
- **WHEN** a test requests a seeded SKU
- **THEN** the expected name, description and price follow from `contracts/seed/products.json`
