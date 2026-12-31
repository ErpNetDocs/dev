---
title: Grouping and aggregation in scripts
description: Count matching records and calculate sales totals by customer and currency with the aggregate() repository method.
---

# Grouping and aggregation

> [!NOTE]
> Starting with @@name **27.1.2.49**, the Scripting SDK supports grouping and aggregation.

Use `aggregate()` to calculate totals, counts, or other summaries in the database. The script receives an **array of summary rows**. You can summarize thousands of records without loading those records into JavaScript.

## Count active customers

To get a single count, specify which records to include in `filter` and give the count a name in `aggregates`.

```js
const counts = Domain.Crm.Sales.CustomersRepository.aggregate({
    filter: { Active: true },
    aggregates: {
        CustomerCount: { count: true }
    }
});

const activeCustomers = counts[0].CustomerCount;
```

With 42 active customers, the result is `[{ CustomerCount: 42 }]`. With no matches, it is `[{ CustomerCount: 0 }]`. In both cases, `counts.length` is 1 because the query returns a single summary row.

## Calculate sales by customer and currency

Suppose you want each customer's sales total for January 2026. In [Sales Analytics](https://docs.erp.net/model/entities/Crm.Sales.SalesAnalytics.html), `LineAmount` is a number and `DocumentCurrency` identifies its currency. Include both `Customer` and `DocumentCurrency` in `groupBy` to keep each customer's EUR and USD totals separate.

```js
const rows = Domain.Crm.Sales.SalesAnalyticsRepository.aggregate({
    filter: {
        DocumentDate: [
            { greaterThanOrEqual: new Date(2026, 0, 1) },
            { lessThanOrEqual: new Date(2026, 0, 31) }
        ]
    },
    groupBy: ["Customer", "DocumentCurrency"],
    aggregates: {
        Total: { sum: "LineAmount" },
        RecordCount: { count: true },
        ProductCount: { countDistinct: "Product" }
    },
    fetch: 50
});
```

The database applies the date filter **before grouping**. Each combination of customer and currency produces one row. Each row has the two fields from `groupBy` and the three names you chose in `aggregates`. If no records match, `rows` is empty.

`Customer` and `DocumentCurrency` are references. Read the customer number and currency code from those objects to prepare the report.

```js
const report = rows.map(row => ({
    CustomerNumber: row.Customer.Number,
    Currency: row.DocumentCurrency.CurrencySign,
    Total: row.Total,
    RecordCount: row.RecordCount,
    ProductCount: row.ProductCount
}));
```

Suppose customer C-001 buys the same product twice in EUR (10 and 25) and once in USD (7). The report contains two rows.

| CustomerNumber | Currency | Total | RecordCount | ProductCount |
| --- | --- | ---: | ---: | ---: |
| C-001 | EUR | 35 | 2 | 1 |
| C-001 | USD | 7 | 1 | 1 |

The EUR row counts both records, but counts the product only once.

## `aggregate(options)` reference

Pass one object to the repository method. Only `aggregates` is required.

| Option | What it controls |
| --- | --- |
| `filter` | Which records to include before grouping. Use the [filter forms supported by `query()`](queries.md#filter-forms). An unknown filter field raises an error. |
| `groupBy` | Which records belong together. List one or more fields on the repository, such as a reference, date, enum, or Boolean. Omit `groupBy` for an overall result. |
| `aggregates` | Which values to calculate. Give each value a unique name and one function, for example `Total: { sum: "LineAmount" }`. |
| `fetch` | The maximum number of summary rows to return. Use a positive integer up to 1,000. The default is 1,000. |

In the sales example, `fetch: 50` returns up to 50 groups. If one group contains 2,000 records, all 2,000 contribute to its total. You cannot use `fetch` to select the 50 largest totals because `aggregate()` does not support sorting.

### Supported functions

| Function | Example | What it calculates |
| --- | --- | --- |
| `count` | `{ count: true }` | Number of records. |
| `countDistinct` | `{ countDistinct: "Product" }` | Number of different products, excluding nulls. |
| `sum` | `{ sum: "LineAmount" }` | Sum of all line amounts. |
| `min` | `{ min: "LineAmount" }` | Smallest line amount. |
| `max` | `{ max: "LineAmount" }` | Largest line amount. |

You can apply only one function to the same field in a single call. To get both the minimum and maximum of `LineAmount`, make two calls.

`sum`, `min`, and `max` accept numeric fields, including [`Amount` and `Quantity`](special-types.md#amounts-and-quantities). For these two types, the result retains the currency or unit. Different currencies or units automatically produce separate rows, even if you omit `groupBy`.

For HTTP requests, see [Grouping and aggregation with OData](../../domain-api/querying-data/grouping.md).
