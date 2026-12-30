# Query Domain entities

Use a repository's `query(filter, options)` method to find records by attribute or reference. By default, `query()` returns up to 1,000 records. For interactive calls, use a specific filter and set a smaller `fetch` limit. You can use literal values as shown below or get them from the script's [execution context](../concepts/execution-context-and-results.md).

```js
const customers = Domain.Crm.Sales.CustomersRepository.query(
    { number: { startsWith: "C-" } },
    { fetch: 10 });
```

The query returns Domain entities. For a managed script's result, select plain values rather than returning entity objects; see [Find customers by number prefix](../examples/managed-scripts/domain-data.md#find-customers-by-number-prefix).

In this example, `customers.length` can never exceed 10. Starting with ERP.net **27.1.2.49**, use [`aggregate()`](grouping.md#count-active-customers) with the same filter to count **all** matching customers.

## Filter forms

Equality can be written in shorthand or explicitly:

```js
const byNumber = Domain.Crm.Sales.CustomersRepository.query({
    number: "C-001"
}, { fetch: 10 });

const active = Domain.Crm.Sales.CustomersRepository.query({
    active: { equals: true }
}, { fetch: 10 });
```

Depending on the attribute, you can use `equals`, `in`, `greaterThanOrEqual`, `lessThanOrEqual`, `like`, `contains`, `startsWith`, and `endsWith`. Comparison names are case-insensitive. This example matches customer numbers that start with `C-`.

```js
const numbered = Domain.Crm.Sales.CustomersRepository.query({
    number: { like: "C-%" }
}, { fetch: 10 });
```

`like` uses SQL-style `%` wildcards. For a date range, supply two conditions for the same attribute:

```js
const customers = Domain.Crm.Sales.CustomersRepository.query({
    fromDate: [
        { greaterThanOrEqual: new Date(2025, 6, 1) },
        { lessThanOrEqual: new Date(2025, 6, 31) }
    ]
}, { fetch: 20 });
```

JavaScript date constructor months are zero-based, so `6` means July. ISO date strings can also be used for suitable date attributes.

## References, nulls, and custom properties

Use an actual Domain object when filtering by a reference:

```js
const customer = Domain.Crm.Sales.CustomersRepository.getById(
    "11111111-1111-4111-8111-111111111111");
if (customer === null)
    throw new Error("Customer not found.");

const orders = Domain.Crm.Sales.SalesOrdersRepository.query({
    customer: { equals: customer }
}, { fetch: 20 });
```

To find orders for any of several customers, pass the customer objects to `in`. This example selects up to ten customers and then retrieves up to twenty orders across those customers.

```js
const selectedCustomers = Domain.Crm.Sales.CustomersRepository.query(
    { number: { startsWith: "C-" } },
    { fetch: 10 }
);

const matchingOrders = selectedCustomers.length === 0
    ? []
    : Domain.Crm.Sales.SalesOrdersRepository.query(
        { customer: { in: selectedCustomers } },
        { fetch: 20 }
    );
```

The empty-list check matters. If you pass an empty list to `query()` for a reference, it skips that condition and can return orders for other customers. If you already have two customer objects, you can also write `customer: [firstCustomer, secondCustomer]`.

Use `includeNulls: true` to include records where the field has no value. The following filter finds customers whose number is either `C-001` or null.

```js
const customers = Domain.Crm.Sales.CustomersRepository.query({
    number: { equals: "C-001", includeNulls: true }
}, { fetch: 20 });
```

The `CustomProperty_<Code>` naming convention can be used for a configured custom property, but support depends on the entity and data source; verify the query in your instance before relying on it.

> [!WARNING]
> Check field names against the [Domain Model reference](https://docs.erp.net/model/entities/index.html). For example, `query({ Actve: true })` ignores the misspelled field and can return inactive customers. `aggregate()` rejects the same filter. Both methods reject unknown comparison names.

`fetch` limits the result size. The order of the returned records is not guaranteed.

For side-by-side examples of shorthand and explicit equality, all supported comparisons, both null-handling forms, references, custom properties, and combined filters, see [Advanced Domain examples](../examples/advanced-domain.md).
