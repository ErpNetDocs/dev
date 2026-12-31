# Advanced Domain examples

These JavaScript fragments extend the [basic Domain examples](basic-domain.md) with object initializers, query filters, and [grouping and aggregation](#grouping-and-aggregation). Obtain placeholder objects such as `customerType` and `person` from the relevant [execution context](../concepts/execution-context-and-results.md) or retrieve them by ID before using them. Each `fetch` value is deliberately small; adjust it only after checking the expected result set.

Use attribute and reference names from the [Domain Model reference](https://docs.erp.net/model/entities/index.html). Check the records a `query()` returns before updating or deleting them. A misspelled field can leave out a filter condition. See [Queries and filters](../domain-model/queries.md#references-nulls-and-custom-properties).

## Object initializers

The step-by-step version creates related entities and then assigns them:

```js
const customerType = Domain.Crm.Sales.CustomerTypesRepository.createNew();
customerType.Name = "VIP";

const person = Domain.General.Contacts.PersonsRepository.createNew();
person.FirstName = "John";
person.LastName = "Doe";

const customer = Domain.Crm.Sales.CustomersRepository.createNew();
customer.Number = "C-VIP";
customer.Active = true;
customer.CustomerType = customerType;
customer.Party = person;
```

An initializer can express the same relationship in one statement:

```js
const customer = Domain.Crm.Sales.CustomersRepository.createNew({
    Number: "C-VIP",
    Active: true,
    CustomerType: Domain.Crm.Sales.CustomerTypesRepository.createNew({
        Name: "VIP"
    }),
    Party: Domain.General.Contacts.PersonsRepository.createNew({
        FirstName: "John",
        LastName: "Doe"
    })
});
```

Both forms create the related records. Do not use either to create a new type or person if an existing record should be reused. Additional fields and validation may be required at commit.

## Equality and combined filters

For a single attribute, a scalar means `equals`:

```js
const byNumber = Domain.Crm.Sales.CustomersRepository.query(
    { number: "C-001" }, { fetch: 10 });

const explicit = Domain.Crm.Sales.CustomersRepository.query(
    { number: { equals: "C-001" } }, { fetch: 10 });
```

Both queries express the same equality condition. Shorthand also works for a Domain reference:

```js
const byType = Domain.Crm.Sales.CustomersRepository.query({
    active: true,
    customerType: customerType
}, { fetch: 20 });

const explicitByType = Domain.Crm.Sales.CustomersRepository.query({
    active: { equals: true },
    customerType: { equals: customerType }
}, { fetch: 20 });
```

Conditions on different attributes are combined in the query. `customerType` above must be a retrieved Domain entity, not its display name or GUID string.

## Supported comparison forms

Comparison names are case-insensitive. The comparisons you can use depend on the attribute type.

| Comparison | Meaning | Example condition |
| --- | --- | --- |
| `equals` | Exact value | `number: { equals: "C-001" }` |
| `in` | Any of the listed customer types | `customerType: { in: [retail, wholesale] }` |
| `greaterThanOrEqual` | Lower inclusive bound | `fromDate: { greaterThanOrEqual: new Date(2025, 6, 1) }` |
| `lessThanOrEqual` | Upper inclusive bound | `thruDate: { lessThanOrEqual: new Date(2025, 6, 31) }` |
| `like` | SQL-style pattern | `number: { like: "C-%" }` |
| `contains` | Substring | `number: { contains: "123" }` |
| `startsWith` | Prefix | `number: { startsWith: "C-" }` |
| `endsWith` | Suffix | `number: { endsWith: "-EU" }` |

Unknown comparison names raise an error. For ranges, use `greaterThanOrEqual` and `lessThanOrEqual`. The shorter forms `greaterThan` and `lessThan` are unsupported.

### A list of values

Use `in` to match any value in a list. Check that the field supports multiple values. For example, the `CustomerType` reference supports this comparison. The customer's `Number` field supports only a single exact value or a pattern.

Here, `retail` and `wholesale` are customer type objects retrieved earlier in the script.

```js
const customers = Domain.Crm.Sales.CustomersRepository.query({
    customerType: { in: [retail, wholesale] }
}, { fetch: 20 });
```

For a text field such as a file's `PurposeCode`, pass strings instead.

```js
const files = Domain.Systems.Core.ObjectFilesRepository.query({
    PurposeCode: { in: ["operator/report", "operator/export"] }
}, { fetch: 20 });
```

If the list comes from another query, [check for an empty list](../domain-model/queries.md#references-nulls-and-custom-properties) before filtering by reference.

For nullable numbers and dates, use the array shorthand on fields that support multiple values. For example, `{ LineNo: [1, 2] }` matches document fulfillments for either line number.

### Date or number range

Supply an array of comparison objects for two conditions on the same attribute:

```js
const startedInEarlyJuly = Domain.Crm.Sales.CustomersRepository.query({
    fromDate: [
        { greaterThanOrEqual: new Date(2025, 6, 1) },
        { lessThanOrEqual: new Date(2025, 6, 10) }
    ]
}, { fetch: 20 });
```

JavaScript date constructor months are zero-based: `6` is July. A scalar date condition is equality, not a range.

### Text patterns

`like` accepts SQL-style `%` wildcards. `contains`, `startsWith`, and `endsWith` express common patterns without wildcards:

```js
const anyPosition = Domain.Crm.Sales.CustomersRepository.query({
    number: { like: "%432%" }
}, { fetch: 20 });

const prefix = Domain.Crm.Sales.CustomersRepository.query({
    number: { startsWith: "C-" }
}, { fetch: 20 });

const suffix = Domain.Crm.Sales.CustomersRepository.query({
    number: { endsWith: "-EU" }
}, { fetch: 20 });

const substring = Domain.Crm.Sales.CustomersRepository.query({
    number: { contains: "VIP" }
}, { fetch: 20 });
```

For `like`, `"C-%"` matches a prefix and `"%432"` matches a suffix. Match behavior can depend on the underlying data source's collation.

## References and custom properties

Query orders related to a retrieved customer:

```js
const customer = Domain.Crm.Sales.CustomersRepository.getById(
    "11111111-1111-4111-8111-111111111111");
if (customer === null)
    throw new Error("Customer not found.");

const orders = Domain.Crm.Sales.SalesOrdersRepository.query({
    customer: { equals: customer }
}, { fetch: 20 });
```

The reference can also be written as `customer: customer`. The value is the Domain entity, not its display text.

A configured custom property can use the `CustomProperty_<Code>` filter name, where supported by the entity and data source:

```js
const matches = Domain.Crm.Sales.CustomersRepository.query({
    CustomProperty_C1: { equals: "target value" }
}, { fetch: 20 });
```

Check the custom property's code in your instance. If the field name is incorrect, `query()` ignores that condition and may return more records than you expect.

## Include null values

For an attribute, `includeNulls: true` includes both the specified value and rows where that attribute has no value:

```js
const directForm = Domain.Crm.Sales.CustomersRepository.query({
    number: { equals: "C-001", includeNulls: true }
}, { fetch: 20 });

const arrayForm = Domain.Crm.Sales.CustomersRepository.query({
    number: [
        { equals: "C-001" },
        { includeNulls: true }
    ]
}, { fetch: 20 });
```

Both forms are supported. A reference filter also supports these two forms, with a Domain entity as its value:

```js
const withPartyOrUnassigned = Domain.Crm.Sales.CustomersRepository.query({
    party: { equals: person, includeNulls: true }
}, { fetch: 20 });

const sameReferenceFilter = Domain.Crm.Sales.CustomersRepository.query({
    party: [
        { equals: person },
        { includeNulls: true }
    ]
}, { fetch: 20 });
```

This query returns customers whose start date falls in July 2025 or is blank.

```js
const julyOrUndated = Domain.Crm.Sales.CustomersRepository.query({
    fromDate: [
        { greaterThanOrEqual: new Date(2025, 6, 1), includeNulls: true },
        { lessThanOrEqual: new Date(2025, 6, 31) }
    ]
}, { fetch: 20 });
```

## Combine the forms

This query combines scalar equality, reference equality, an inclusive date range, nullable reference matching, and a result limit. Assume `customerType` and `person` were retrieved earlier:

```js
const customers = Domain.Crm.Sales.CustomersRepository.query({
    active: true,
    customerType: { equals: customerType },
    fromDate: [
        { greaterThanOrEqual: new Date(2025, 6, 1) },
        { lessThanOrEqual: new Date(2025, 6, 31) }
    ],
    party: { equals: person, includeNulls: true }
}, { fetch: 10 });
```

By default, `query()` returns up to 1,000 records. `fetch` limits the number of records returned. It does not specify their order or provide paging.

## Grouping and aggregation

> [!NOTE]
> Starting with @@name **27.1.2.49**, the Scripting SDK supports grouping and aggregation.

Use [`aggregate()`](../domain-model/grouping.md) to calculate summaries in the database. The following examples show how changing `groupBy` changes what each row represents.

### Count active customers by type

```js
const activeByType = Domain.Crm.Sales.CustomersRepository.aggregate({
    filter: { Active: true },
    groupBy: ["CustomerType"],
    aggregates: {
        CustomerCount: { count: true }
    }
});
```

The filter excludes inactive customers before counting. Each row contains a `CustomerType` reference and a `CustomerCount`. Active customers without a type form a separate group where `CustomerType` is `null`.

### Calculate sales by product and currency

For each product sold in January 2026, calculate the sales amount and the number of different customers who bought it. Group by currency as well so that amounts in different currencies stay separate.

```js
const sales = Domain.Crm.Sales.SalesAnalyticsRepository;
const january = {
    DocumentDate: [
        { greaterThanOrEqual: new Date(2026, 0, 1) },
        { lessThanOrEqual: new Date(2026, 0, 31) }
    ]
};

const byProduct = sales.aggregate({
    filter: january,
    groupBy: ["Product", "DocumentCurrency"],
    aggregates: {
        SalesAmount: { sum: "LineAmount" },
        CustomerCount: { countDistinct: "Customer" }
    }
});
```

Suppose Alice buys EUR 10 of product A and EUR 15 of product B. Bob buys another EUR 20 of product A. The result has two rows.

| Product | DocumentCurrency | SalesAmount | CustomerCount |
| --- | --- | ---: | ---: |
| A | EUR | 30 | 2 |
| B | EUR | 15 | 1 |

The table shows `row.Product.PartNumber` and `row.DocumentCurrency.CurrencySign` for the two reference fields.

### Count customers across all products

Adding the two customer counts gives 3 because Alice bought both products. To count each customer once for the whole month, reuse `sales` and `january` from the previous example and omit `groupBy`.

```js
const totals = sales.aggregate({
    filter: january,
    aggregates: {
        CustomerCount: { countDistinct: "Customer" }
    }
});

const uniqueCustomers = totals[0]?.CustomerCount ?? 0;
```

For the same sales, `uniqueCustomers` is **2**. If no sales match the filter, the expression returns 0.

## Flexible values

For a date attribute, the query layer accepts either a JavaScript `Date` or an ISO date string:

```js
const asDate = Domain.Crm.Sales.CustomersRepository.query({
    fromDate: { equals: new Date(2025, 6, 1) }
}, { fetch: 10 });

const asString = Domain.Crm.Sales.CustomersRepository.query({
    fromDate: { equals: "2025-07-01" }
}, { fetch: 10 });
```

For a multilingual attribute such as a person's first name, a plain string can be assigned using the current language:

```js
person.FirstName = "John";
```

See [Domain special types](../domain-model/special-types.md) when you need explicit translations rather than the current-language value.
